# 13 Workflows, sagas and the outbox

**Step 37 of 218** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Model a multi-step business process with compensations.
- Use the transactional outbox to publish events reliably.
- Choose orchestration or choreography.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Transactions](07-Transactions-and-Concurrency.md), [Messaging](10-Message-Queues-and-Pub-Sub.md), [Idempotency](12-Idempotency-and-Retries.md).

## 4. Why
A purchase touches inventory, payment and notification. There is no single transaction across them, and a crash between steps leaves half-finished orders. "Publish to the queue after commit" can still lose the event if the process dies between the two.

## 5. What it is
**Plain language.** A saga breaks a long process into local steps; if one fails, earlier steps are undone by compensating actions.
**Analogy.** Booking a trip: flight, hotel, car. If the car fails, cancel the hotel and flight.
**Technical definition.** *Saga*: sequence of local transactions with compensations. *Orchestration*: a coordinator directs steps. *Choreography*: services react to each other's events. *Transactional outbox*: write the event to an outbox table in the same transaction as the state change; a relay publishes it.

## 6. How it works
1. Define steps, owners and compensations (reserve seat ↔ release seat; charge ↔ refund).
2. Persist saga state (pending, paid, confirmed, cancelled).
3. Each step is idempotent; retries and timeouts are defined.
4. Events leave through the outbox; consumers use an inbox for de-duplication.
5. Handle the late-arrival case (payment succeeds after the hold expired): refund or re-validate.

![Animated diagram: 6. How it works](../images/03-13-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A[Reserve seat] --> B[Charge payment] --> C[Confirm order] --> D[Send ticket]
    B -.fail.-> X1[Release seat]
    C -.fail.-> X2[Refund + release seat]
```

</details>
*Forward steps on top; compensations undo earlier work.*

## 7. Need and when to use it
**Use** for cross-service business processes, long-running flows, and approvals.
**Do not** use sagas inside one database (use a transaction), and avoid pure choreography for complex flows with many branches.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| Orchestration | Durable Functions, Logic Apps | Step Functions | Workflows | Temporal, Camunda, MassTransit sagas |
| Event routing | Service Bus, Event Grid | SNS/SQS, EventBridge | Pub/Sub, Eventarc | Kafka |
| Outbox relay / CDC | Azure SQL change tracking, Cosmos DB change feed, Debezium | DynamoDB Streams, DMS | Datastream | Debezium |

**Choose Durable Functions** for code-first orchestration in .NET/Python/JS; **Logic Apps** for low-code integration; **Temporal** for very long-running portable workflows.

## 9. How to use it (hands-on, Azure first)
1. Outbox in the same transaction:
```sql
BEGIN TRAN;
UPDATE seat SET state='SOLD' WHERE id=@id AND state='HELD';
INSERT INTO outbox(id, type, payload, created_at) VALUES (NEWID(), 'OrderConfirmed', @json, SYSUTCDATETIME());
COMMIT;
```
2. Relay worker: read unsent rows, publish to Service Bus with `MessageId = outbox.id` (duplicate detection on), mark sent.
3. Orchestrator (Durable Functions, C#):
```csharp
[Function("OrderSaga")] public static async Task Run([OrchestrationTrigger] TaskOrchestrationContext ctx) {
  var o = ctx.GetInput<Order>();
  await ctx.CallActivityAsync("ReserveSeat", o);
  try { await ctx.CallActivityAsync("Charge", o); await ctx.CallActivityAsync("Confirm", o); }
  catch { await ctx.CallActivityAsync("ReleaseSeat", o); throw; } }
```
4. Test failure injection at each step.
- AWS: Step Functions with Catch states. GCP: Workflows with try/except.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-13-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant O as Orders
    participant I as Inventory
    participant P as Payments
    O->>I: reserve (command)
    I-->>O: reserved
    O->>P: charge (idempotency key)
    P-->>O: failed
    O->>I: release (compensation)
    O->>O: mark cancelled
```

</details>
*Orchestration keeps the process visible in one place.*

### Worked failure walkthroughs: saga recovery and the outbox

**1. The dual-write problem (why the outbox exists).** Orders saves the order to its database, then publishes `OrderPlaced` to Service Bus. The two are separate systems, so one can succeed without the other.
1. Database commit succeeds, the process crashes before publishing. The order exists but nobody hears about it: payment is never requested. This is a **lost event**.
2. Reverse order (publish first, then commit fails): a message announces an order that does not exist. This is a **phantom event**.

**Fix: transactional outbox.** In the *same local transaction* write the order row **and** a row in an `Outbox` table. A separate relay reads unsent rows, publishes them, then marks them sent.

![Animated diagram: Animated diagram: outbox relay with a crash](../images/03-13-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant A as Orders API
    participant D as Orders DB
    participant R as Outbox relay
    participant B as Service Bus
    A->>D: one transaction: insert order and outbox row
    D-->>A: committed
    R->>D: read unsent rows
    R->>B: publish OrderPlaced
    B-->>R: accepted
    Note over A,B: crash before marking sent
    R->>D: restart: read unsent rows again
    R->>B: publish OrderPlaced again (duplicate)
    Note over R,B: consumer ignores duplicate using message id
    R->>D: mark row sent
```

</details>

2. **Relay crashes after publishing but before marking sent.** On restart it publishes the same row again. This is a **duplicate**, which is acceptable because the outbox guarantees *at-least-once* delivery. Consumers must dedupe by message id (see [Idempotency and retries](12-Idempotency-and-Retries.md)).
3. **Broker is down for an hour.** Rows pile up in the table; the relay retries with backoff; nothing is lost. Alert when the oldest unsent row is older than a threshold.
4. **Poison row (cannot be serialised).** Move it to an error status after N attempts and alert, so it does not block the rows behind it.

**2. Saga recovery rules (what to do when a step fails)**

| What failed | Kind | Action |
|---|---|---|
| Step returns a business "no" (declined, out of stock) | Business | Compensate previous steps now; end saga as cancelled |
| Step times out or returns 5xx | Technical | Retry with backoff and jitter up to a limit, then compensate |
| Compensation fails | Technical | Retry until it succeeds; after a long limit, `NeedsAttention` and human task |
| Orchestrator or host crashes | Infrastructure | Resume from persisted state; steps must be idempotent |
| Message delivered twice | Messaging | Ignore using processed-message table or idempotency key |
| Message arrives out of order | Messaging | Check saga state; discard stale events or use sessions for ordering |
| No reply ever | Liveness | Deadline timer, then timeout path |

**3. Choreography versus orchestration failure behaviour.**
- *Orchestration* (a central coordinator): the failure path is in one place, easy to see and monitor, but the coordinator must be highly available.
- *Choreography* (services react to events): no central point, but compensation logic is spread out and "why is order 42 stuck?" needs distributed tracing. Use correlation ids on every event.

**Practical test.** Kill the orchestrator process between "charge" and "create shipment". Expected: after restart the saga continues at "create shipment" and no second charge occurs.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Recoverable processes with durable state. |
| Security | Authorise each step; protect saga state. |
| Cost optimization | Orchestration cost per step; avoid chatty flows. |
| Operational excellence | Visibility of stuck sagas; manual repair tools. |
| Performance efficiency | Async steps free request threads. |

## 12. Security, governance and cost
- Compensations must be authorised and audited (refunds are sensitive).
- Keep personal data out of event payloads where possible.
- Cost: orchestration executions and storage. Check current pricing.

## 13. Common pitfalls and anti-patterns
- No compensation for a step with side effects.
- Treating a compensation as a perfect undo (an email cannot be unsent).
- Publishing events outside the transaction.
- Choreography spaghetti with unclear ownership.
- No timeout, so sagas hang forever.

## 14. Solution Architect decision lens
**Trade-offs:** orchestration (visibility, central coupling) vs choreography (autonomy, hard to follow); eventual consistency visible to users.
**Ask:** What can be compensated? What is the user told while pending? What is the maximum duration?
**Checklist:**
- [ ] Steps, compensations, timeouts defined.
- [ ] Outbox used for every published event.
- [ ] Idempotent steps.
- [ ] Stuck-saga alert and repair path.

## 15. Glossary
- **Saga, compensation:** a chain of local transactions; compensation is the step that undoes one of them.
- **Orchestration / choreography:** one coordinator gives the orders, or each service reacts to events by itself.
- **Outbox / inbox:** the outbox saves messages together with the data; the inbox remembers which messages were already handled.
- **CDC (change data capture):** reading each change from a database as it happens.
- **Eventual consistency:** copies agree after a short time, not at once.
- **Two-phase commit (2PC):** all parts first promise and then commit together; rarely used across services.

## 16. Self-check questions and an exercise
1. Why not use 2PC across services?
2. What problem does the outbox solve?
3. Give a compensation for "send email".
4. When prefer orchestration?

**Exercise.** Design the saga for cancelling a flight booking with refunds.

**Answers.** 1) Locks, coupling and availability costs; many services lack support. 2) Lost or phantom events between commit and publish. 3) Send a correction email; it cannot be undone. 4) Many steps, branching, need for visibility. Exercise: cancel booking → release seats → refund (idempotent) → notify; handle refund failure with retry and manual queue.

## 17. Further reading
- Microsoft Learn: [Saga distributed transactions pattern](https://learn.microsoft.com/azure/architecture/patterns/saga) (verify URL).
- Microservices.io: Transactional outbox ([microservices.io/patterns/data/transactional-outbox.html](https://microservices.io/patterns/data/transactional-outbox.html), verify).
- [Durable Functions documentation](https://learn.microsoft.com/azure/azure-functions/durable/durable-functions-overview), Microsoft Learn (verify).

## 18. Gaps identified and filled
**Also covered:** Outbox/inbox, compensation limits, orchestration tooling, late-payment case.
**Verify:** Durable Functions API names.

---
**Previous:** [Idempotency and retries](12-Idempotency-and-Retries.md) · **Next:** [Circuit breakers, resilience, DR](14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md) · [Learning path](../LEARNING-PATH.md)
