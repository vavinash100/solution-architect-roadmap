# 10 Data ownership, saga and CQRS

**Step 88 of 218** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Apply database-per-service and avoid shared tables.
- Run a business transaction across services with a saga.
- Use CQRS read models for cross-service queries.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Events](09-Event-Driven-Communication.md); [Sagas](../03%20System%20Design/13-Workflows-Sagas-and-Outbox.md).

## 4. Why
No single transaction spans services, so failures mid-flow need a recovery plan. Cross-service queries (join orders and customers) cannot use SQL joins any more.

## 5. What it is
**Plain language.** Each service keeps its own data; multi-step processes use compensating steps; read-optimised copies answer cross-service questions.
**Technical definition.** *Database per service*: private schema/instance. *Saga*: local transactions plus compensations. *CQRS*: separate write model and read model(s), updated by events.

## 6. How it works
1. Only the owner writes its data; others use APIs or events.
2. Saga (choreography or orchestration) coordinates the workflow; steps idempotent.
3. Read model: consume events and maintain a denormalised view (for example `OrderSummary` in Cosmos DB or Azure AI Search).
4. Accept eventual consistency in views; show "processing" states.

![Animated diagram: 6. How it works](../images/06-10-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Cmd[Command] --> W[Orders write model] -->|events| B{{Broker}}
    B --> R[(Read model: OrderSummary)]
    Q[Query] --> R
```

</details>

## 7. Need and when to use it
**Use** CQRS when reads and writes differ greatly or need cross-service joins. **Avoid** CQRS for simple CRUD; avoid sagas where one database transaction suffices.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Orchestration | Durable Functions, Logic Apps | Step Functions | Workflows | Temporal, MassTransit |
| Read store | Cosmos DB, Azure AI Search, SQL | DynamoDB, OpenSearch | Firestore, BigQuery | Elasticsearch |
| Change capture | Cosmos change feed, SQL CT | DynamoDB Streams | Datastream | Debezium |

## 9. How to use it (hands-on, Azure first)
1. Create separate databases per service with separate identities.
2. Implement the saga using Durable Functions (step 37 sample).
3. Build a projector function: on `OrderConfirmed`, upsert into Cosmos `order-summaries` keyed by `orderId`.
4. Test replay: delete the read model, rebuild from events.
- AWS: Step Functions + DynamoDB Streams. GCP: Workflows + Firestore.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-10-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Orders --> OD[(Orders DB)]
    Pay --> PD[(Payments DB)]
    Orders -->|events| SB{{Service Bus}}
    Pay -->|events| SB
    SB --> Proj[Projector] --> RM[(Cosmos read model)]
    API[BFF / query API] --> RM
```

</details>

### Worked failure walkthroughs: the order saga

**Setup.** Placing an order takes three local transactions in three services: **1** Inventory reserves stock, **2** Payments charges the card, **3** Shipping books a courier. There is no cross-service database transaction, so each step has a *compensation* (an action that undoes it): release stock, refund, cancel booking.

| Step | Action | Compensation |
|---|---|---|
| 1 | Reserve stock | Release stock |
| 2 | Charge payment | Refund payment |
| 3 | Create shipment | Cancel shipment |

**Scenario A: payment is declined (business failure).**
1. Stock reserved (step 1 done).
2. Payments answers "declined". This is a normal business outcome, not an outage: **do not retry**.
3. Saga runs compensation for step 1: release stock.
4. Order becomes `Cancelled: payment declined`. The customer is told.

**Scenario B: shipping is down after the card was charged.**
1. Steps 1 and 2 succeeded.
2. Shipping times out. The saga **retries** with backoff (3 tries over a few minutes), because a timeout is a *technical* failure and may clear.
3. Still failing. The saga gives up and compensates in **reverse order**: refund (step 2), then release stock (step 1).
4. Order becomes `Cancelled: could not ship`. The customer receives the refund notification.

![Animated diagram: Animated diagram: order saga with failed shipping](../images/06-10-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant S as Saga orchestrator
    participant I as Inventory
    participant P as Payments
    participant H as Shipping
    S->>I: 1 reserve stock
    I-->>S: ok
    S->>P: 2 charge card
    P-->>S: ok
    S->>H: 3 create shipment
    H--xS: timeout, retry 3 times, still failing
    Note over S,H: Compensate in reverse order
    S->>P: refund payment
    P-->>S: refunded
    S->>I: release stock
    I-->>S: released
    Note over S,H: Order cancelled: could not ship
```

</details>

**Scenario C: a compensation fails (the refund call errors).**
1. Compensations must be **idempotent and retried until they succeed**, because the saga has already committed to undoing the order.
2. Retry the refund with backoff for hours if needed.
3. If it still fails, put the saga in `NeedsAttention`, raise an alert and create a manual task for support. Never silently drop it.

**Scenario D: the orchestrator crashes mid-saga.** A durable orchestrator (Durable Functions, Temporal, MassTransit saga state machine) stores state after each step. When the host restarts, it **resumes** from the last recorded step. Steps must therefore be idempotent, because a step may run twice (for example the charge was sent but the "ok" was not recorded).

**Scenario E: a step never answers.** Give every saga a **deadline**. When it passes (for example 30 minutes), mark the saga timed out and start compensation, or escalate. Without a deadline, stock stays reserved forever.

**Durable Functions sketch (C#, verify API).**
```csharp
[Function("OrderSaga")]
public static async Task Run([OrchestrationTrigger] TaskOrchestrationContext ctx)
{
    var o = ctx.GetInput<Order>();
    var done = new Stack<string>();                      // compensations to run, newest first
    try
    {
        await ctx.CallActivityAsync("ReserveStock", o);     done.Push("ReleaseStock");
        await ctx.CallActivityAsync("ChargePayment", o);    done.Push("RefundPayment");
        await ctx.CallActivityAsync("CreateShipment", o,
            new TaskOptions(new TaskRetryOptions(new RetryPolicy(3, TimeSpan.FromSeconds(30)))));
    }
    catch (TaskFailedException)
    {
        while (done.Count > 0)
            await ctx.CallActivityAsync(done.Pop(), o,
                new TaskOptions(new TaskRetryOptions(new RetryPolicy(10, TimeSpan.FromMinutes(1)))));
        await ctx.CallActivityAsync("MarkCancelled", o);
    }
}
```

**Rules to remember**

| Rule | Why |
|---|---|
| Separate *business* failures (declined) from *technical* failures (timeout) | Business failures compensate at once; technical ones are retried first |
| Compensate in reverse order | Later steps may depend on earlier ones |
| Every step and every compensation is idempotent | Messages and restarts cause repeats |
| Compensation is *semantic*, not a rollback | A sent email cannot be unsent: send a correction |
| Persist saga state; set a deadline | Crash recovery and no stuck orders |
| Expose a "pending" state to users | They see `Processing`, not a wrong final answer |
| Monitor sagas by state and age | Alert on `NeedsAttention` and on sagas older than the deadline |

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Isolated data failures; sagas recover. |
| Security | Separate credentials per DB. |
| Cost | More databases; right-size. |
| Operations | Rebuildable projections need tooling. |
| Performance | Reads served from optimised views. |

## 12. Security, governance and cost
Minimise duplicated personal data in read models; apply retention to projections; audit compensations.

## 13. Common pitfalls and anti-patterns
- Shared database "just for reporting".
- Dual writes without outbox.
- Saga steps without compensation.
- Treating the read model as source of truth.

## 14. Solution Architect decision lens
**Trade-offs:** autonomy vs complexity; fresh vs eventually consistent reads. **Ask:** Which queries cross services? Acceptable staleness? **Checklist:** [ ] owner per dataset [ ] saga defined [ ] projections rebuildable [ ] stale UX handled.

## 15. Glossary
- **Database per service:** each service owns its data, and nobody else touches it.
- **Saga:** a chain of local transactions, each with a way to undo it.
- **Compensation:** a new action that undoes an earlier one, such as a refund.
- **CQRS:** separate models for writing and for reading.
- **Projection:** reading only the columns you need, or a view made for reading.
- **Eventual consistency:** copies agree after a short time, not at once.
- **Polyglot persistence:** different kinds of databases for different needs.

## 16. Self-check questions and an exercise
1. Why no shared tables?
2. What is a compensation?
3. When is CQRS overkill?
**Exercise.** Design a read model for "customer's orders with payment status".
**Answers.** 1) Coupling. 2) An action that undoes an earlier step's effect. 3) Simple CRUD. Exercise: consume OrderConfirmed and PaymentSettled, upsert one document per order.

## 17. Further reading
- Microsoft Learn: [CQRS pattern](https://learn.microsoft.com/azure/architecture/patterns/cqrs); [Saga pattern](https://learn.microsoft.com/azure/architecture/patterns/saga) (verify).
- [microservices.io](https://microservices.io) patterns: Database per service (verify).

## 18. Gaps identified and filled
**Also covered:** Database-per-service, CQRS, projection rebuild.

---
**Previous:** [Event-driven communication](09-Event-Driven-Communication.md) · **Next:** [Idempotency and de-duplication](11-Idempotency-and-Deduplication-in-Microservices.md) · [Learning path](../LEARNING-PATH.md)
