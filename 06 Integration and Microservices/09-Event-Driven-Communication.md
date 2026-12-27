# 09 Event-driven communication

**Step 87 of 219** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Tell commands, events and queries apart.
- Design events and schemas that evolve safely.
- Choose Service Bus, Event Grid or Event Hubs.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Messaging](../03%20System%20Design/10-Message-Queues-and-Pub-Sub.md); [Foundations](05-Microservices-Foundations-and-Decomposition.md).

## 4. Why
Synchronous chains couple services in time: if one is down, callers fail. Events let services react without knowing each other. Events also create an audit trail and let new consumers join without changing the producer.

## 5. What it is
**Plain language.** A service announces "something happened", and interested services respond on their own.
**Analogy.** A newsroom bulletin vs phoning each reader.
**Technical definition.** An *event* is an immutable fact (OrderConfirmed). A *command* asks for an action. Events are published to a broker; consumers subscribe. Patterns: event notification, event-carried state transfer, event sourcing.

## 6. How it works
1. Producer commits state, writes the event to the outbox, relay publishes (see [Workflows, sagas and outbox](../03%20System%20Design/13-Workflows-Sagas-and-Outbox.md)).
2. Broker fans out to subscriptions.
3. Consumers process idempotently and may emit further events.
4. Schemas are versioned (add optional fields; never repurpose); use CloudEvents envelope.

![Animated diagram: 6. How it works](../images/06-09-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    O[Orders] -->|OrderConfirmed| B{{Broker}}
    B --> I[Inventory]
    B --> N[Notifications]
    B --> A[Analytics]
```

</details>
*Producer unaware of consumers.*

## 7. Need and when to use it
**Use** for reactions, integration, fan-out and audit. **Avoid** for requests needing an immediate answer, and avoid "event ping-pong" chains that hide the business flow (use orchestration).

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Business messaging | Service Bus | SNS/SQS | Pub/Sub | RabbitMQ |
| Reactive events | Event Grid | EventBridge | Eventarc | NATS |
| Streaming | Event Hubs | Kinesis/MSK | Pub/Sub, Kafka | Kafka |
| Schema registry | Event Hubs Schema Registry (verify) | Glue Schema Registry | Pub/Sub schemas | Confluent Schema Registry |

## 9. How to use it (hands-on, Azure first)
1. Define an event contract (CloudEvents JSON):
```json
{ "specversion": "1.0", "type": "com.example.order.confirmed.v1", "source": "/orders",
  "id": "<uuid>", "time": "2027-01-10T10:00:00Z", "data": { "orderId": "<id>", "seatIds": ["<id>"] } }
```
2. Create a Service Bus topic with two subscriptions (see step 34).
3. Consumer uses an inbox table keyed by `id`.
4. Monitor subscription backlog and DLQ.
- AWS: EventBridge bus + rules. GCP: Pub/Sub topic + subscriptions.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-09-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Orders --> SB{{Service Bus topic: orders.v1}}
    SB --> S1[Sub: inventory] --> Inv
    SB --> S2[Sub: email] --> Mail
    SB --> S3[Sub: analytics] --> EH[Event Hubs] --> Lake[(Data lake)]
```

</details>

### Worked failure walkthroughs: events go wrong

**Scenario 1: a poison message blocks an order consumer (Azure Service Bus).**
1. `OrderPlaced` arrives with a field the consumer cannot parse (for example a new enum value).
2. The consumer throws. With peek-lock, the message lock expires and the message is **redelivered**. The delivery count rises each time.
3. When the count reaches the queue's *max delivery count* (default 10, verify), Service Bus moves the message to the **dead-letter queue** (DLQ), so the main queue flows again.
4. **What you do:** an alert fires on DLQ depth above 0. Read the message and its dead-letter reason, fix the consumer (or the producer), deploy, then **resubmit** the message to the main queue. Messages are not lost, but they *are* parked until you act.

![Animated diagram: Animated diagram: poison message to dead-letter queue](../images/06-09-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    P["Producer"] --> Q["Orders queue"]
    Q --> C["Consumer"]
    C -->|"throws, lock expires"| Q
    Q -->|"delivery count reaches max"| D["Dead-letter queue"]
    D --> A["Alert on DLQ depth"]
    A --> F["Fix code, then resubmit"]
    F --> Q
```

</details>

**Scenario 2: the consumer is down for two hours.** Messages wait in the queue or topic subscription (until time-to-live expires). When the consumer returns it processes the backlog. Watch for: a flood that overloads the database (use a concurrency limit and scale out on queue length, for example with KEDA on Container Apps), and messages that expired (set time-to-live longer than your longest outage, and decide whether expired messages go to the DLQ).

**Scenario 3: duplicates.** Brokers guarantee *at-least-once* delivery. A consumer that crashed after doing the work but before completing the message sees it again. Keep a `ProcessedMessages` table (message id as unique key) and skip repeats. Service Bus duplicate detection can drop duplicates **at the sender** inside a time window, but does not replace consumer idempotency.

**Scenario 4: out-of-order events.** `OrderCancelled` arrives before `OrderPlaced`. Options: Service Bus **sessions** (ordering per session id, for example per order id); carry a version number and ignore events older than the stored version; or park early events briefly and retry.

**Scenario 5: the event contract changes.** A producer renames a field and consumers break. Make changes backward compatible (add optional fields, never reuse or remove), version event types (`OrderPlaced.v2`), and keep the old version until all consumers move. Test with consumer-driven contract tests.

**Scenario 6: Event Grid delivery fails.** Event Grid retries with backoff for a limited time, then drops the event or writes it to a **dead-letter destination** (a Storage container) if you configured one. Always configure it; otherwise failed events vanish after the retry window (verify current retry limits).

| Failure | Detect | Immediate action | Long-term fix |
|---|---|---|---|
| Poison message | DLQ depth alert | Inspect, fix, resubmit | Schema validation, contract tests |
| Consumer outage | Queue age and depth | Scale out, restart | Autoscale on queue length, health probes |
| Duplicate | Rare double side effects | Dedupe table | Idempotent handlers |
| Out of order | State errors | Sessions or versioning | Design events as facts with versions |
| Lost event | Missing downstream data | Reconcile from source | Outbox pattern |
| Broker outage | Publish errors | Outbox buffers; fail over to paired namespace if geo-DR enabled (verify) | Geo-disaster recovery, runbook |

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Absorbs consumer outages. |
| Security | Per-topic RBAC; avoid sensitive data in events. |
| Cost | Pay per operation/throughput. |
| Operations | Need tracing across events. |
| Performance | Parallel consumers. |

## 12. Security, governance and cost
Treat event schemas as public contracts; govern with a catalogue; encrypt; minimise personal data. Check current pricing.

## 13. Common pitfalls and anti-patterns
- Events that are commands in disguise.
- Breaking schema changes.
- No ownership of topics.
- Debugging without correlation ids.

## 14. Solution Architect decision lens
**Trade-offs:** decoupling vs observability difficulty; eventual consistency. **Ask:** Who owns the schema? Replay needed? Ordering? **Checklist:** [ ] contracts versioned [ ] idempotent consumers [ ] DLQ [ ] trace propagation.

## 15. Glossary
- **Event:** a fact: something happened.
- **Command:** a request to do something.
- **CloudEvents:** a standard format for describing events.
- **Event sourcing:** storing every change as an event, and working out the current state from them.
- **Event-carried state transfer:** events that carry the data that others need.
- **Fan-out:** one message leads to many pieces of work.
- **Schema evolution:** changing a data format without breaking readers.

## 16. Self-check questions and an exercise
1. Event vs command?
2. Safe schema change?
3. Why include an id?
**Exercise.** Define events for a ride-booking app.
**Answers.** 1) Fact that happened vs request to do something. 2) Add optional fields. 3) De-duplication. Exercise: RideRequested, DriverAssigned, RideCompleted.

## 17. Further reading
- [cloudevents.io](https://cloudevents.io) specification (verify).
- Microsoft Learn: [Event-driven architecture style](https://learn.microsoft.com/azure/architecture/guide/architecture-styles/event-driven) (verify).

## 18. Gaps identified and filled
**Also covered:** Event types, CloudEvents, schema rules, service selection.

---
**Previous:** [Circuit breaker and bulkheads](08-Circuit-Breaker-and-Bulkheads.md) · **Next:** [Data ownership, saga and CQRS](10-Data-Ownership-Saga-and-CQRS.md) · [Learning path](../LEARNING-PATH.md)
