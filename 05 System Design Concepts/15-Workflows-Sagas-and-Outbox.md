# 15 Workflows, sagas and the outbox

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Model a multi-step business process with compensations.
- Use the transactional outbox to publish events reliably.
- Choose orchestration or choreography.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[09 Transactions](09-Transactions-and-Concurrency.md), [12 Messaging](12-Message-Queues-and-Pub-Sub.md), [14 Idempotency](14-Idempotency-and-Retries.md).

## 4. Why
[From source] A purchase touches inventory, payment and notification. There is no single transaction across them, and a crash between steps leaves half-finished orders. **[Added]** "Publish to the queue after commit" can still lose the event if the process dies between the two.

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

![Animated diagram: 6. How it works](../images/05-15-1.svg)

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/05-15-2.svg)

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
- **Saga, compensation.**
- **Orchestration / choreography.**
- **Outbox / inbox.**
- **CDC (change data capture).**
- **Eventual consistency.**
- **Two-phase commit (2PC):** atomic commit across resources; rarely used across services.

## 16. Self-check questions and an exercise
1. Why not use 2PC across services?
2. What problem does the outbox solve?
3. Give a compensation for "send email".
4. When prefer orchestration?

**Exercise.** Design the saga for cancelling a flight booking with refunds.

**Answers.** 1) Locks, coupling and availability costs; many services lack support. 2) Lost or phantom events between commit and publish. 3) Send a correction email; it cannot be undone. 4) Many steps, branching, need for visibility. Exercise: cancel booking → release seats → refund (idempotent) → notify; handle refund failure with retry and manual queue.

## 17. Further reading
- Microsoft Learn: Saga distributed transactions pattern (verify URL).
- Microservices.io: Transactional outbox (microservices.io/patterns/data/transactional-outbox.html, verify).
- Durable Functions documentation, Microsoft Learn (verify).

## 18. Gaps identified and filled
**[From source]** Saga card (8/10) and workflows page (PDF 15).
**[Added]** Outbox/inbox, compensation limits, orchestration tooling, late-payment case.
**Verify:** Durable Functions API names.
