# 05 Event-driven communication

> Information reflects December 2026. Azure first. Source: card 6/10.

## 1. Title and learning goals
- Tell commands, events and queries apart.
- Design events and schemas that evolve safely.
- Choose Service Bus, Event Grid or Event Hubs.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[System Design 12 Messaging](../05%20System%20Design%20Concepts/12-Message-Queues-and-Pub-Sub.md); [01 Foundations](01-Microservices-Foundations-and-Decomposition.md).

## 4. Why
[From source] Synchronous chains couple services in time: if one is down, callers fail. Events let services react without knowing each other. **[Added]** Events also create an audit trail and let new consumers join without changing the producer.

## 5. What it is
**Plain language.** A service announces "something happened", and interested services respond on their own.
**Analogy.** A newsroom bulletin vs phoning each reader.
**Technical definition.** An *event* is an immutable fact (OrderConfirmed). A *command* asks for an action. Events are published to a broker; consumers subscribe. Patterns: event notification, event-carried state transfer, event sourcing.

## 6. How it works
1. Producer commits state, writes the event to the outbox, relay publishes (see [System Design 15](../05%20System%20Design%20Concepts/15-Workflows-Sagas-and-Outbox.md)).
2. Broker fans out to subscriptions.
3. Consumers process idempotently and may emit further events.
4. Schemas are versioned (add optional fields; never repurpose); use CloudEvents envelope.

![Animated diagram: 6. How it works](../images/08-05-1.svg)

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
2. Create a Service Bus topic with two subscriptions (see System Design 12).
3. Consumer uses an inbox table keyed by `id`.
4. Monitor subscription backlog and DLQ.
- AWS: EventBridge bus + rules. GCP: Pub/Sub topic + subscriptions.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Orders --> SB{{Service Bus topic: orders.v1}}
    SB --> S1[Sub: inventory] --> Inv
    SB --> S2[Sub: email] --> Mail
    SB --> S3[Sub: analytics] --> EH[Event Hubs] --> Lake[(Data lake)]
```

</details>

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
Event; command; CloudEvents; event sourcing; event-carried state transfer; fan-out; schema evolution.

## 16. Self-check questions and an exercise
1. Event vs command?
2. Safe schema change?
3. Why include an id?
**Exercise.** Define events for a ride-booking app.
**Answers.** 1) Fact that happened vs request to do something. 2) Add optional fields. 3) De-duplication. Exercise: RideRequested, DriverAssigned, RideCompleted.

## 17. Further reading
- cloudevents.io specification (verify).
- Microsoft Learn: Event-driven architecture style (verify).

## 18. Gaps identified and filled
**[From source]** Card 6/10. **[Added]** Event types, CloudEvents, schema rules, service selection.
