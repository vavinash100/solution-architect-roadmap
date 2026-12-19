# 06 Data ownership, saga and CQRS

> Information reflects December 2026. Azure first. Source: saga card 8/10; database-per-service and CQRS **[Added]** (probably the missing 5/10 and 7/10 topics).

## 1. Title and learning goals
- Apply database-per-service and avoid shared tables.
- Run a business transaction across services with a saga.
- Use CQRS read models for cross-service queries.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[05 Events](05-Event-Driven-Communication.md); [System Design 15 Sagas](../05%20System%20Design%20Concepts/15-Workflows-Sagas-and-Outbox.md).

## 4. Why
[From source] No single transaction spans services, so failures mid-flow need a recovery plan. **[Added]** Cross-service queries (join orders and customers) cannot use SQL joins any more.

## 5. What it is
**Plain language.** Each service keeps its own data; multi-step processes use compensating steps; read-optimised copies answer cross-service questions.
**Technical definition.** *Database per service*: private schema/instance. *Saga*: local transactions plus compensations. *CQRS*: separate write model and read model(s), updated by events.

## 6. How it works
1. Only the owner writes its data; others use APIs or events.
2. Saga (choreography or orchestration) coordinates the workflow; steps idempotent.
3. Read model: consume events and maintain a denormalised view (for example `OrderSummary` in Cosmos DB or Azure AI Search).
4. Accept eventual consistency in views; show "processing" states.

![Animated diagram: 6. How it works](../images/08-06-1.svg)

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
2. Implement the saga using Durable Functions (System Design 15 sample).
3. Build a projector function: on `OrderConfirmed`, upsert into Cosmos `order-summaries` keyed by `orderId`.
4. Test replay: delete the read model, rebuild from events.
- AWS: Step Functions + DynamoDB Streams. GCP: Workflows + Firestore.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-06-2.svg)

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
Database per service; saga; compensation; CQRS; projection; eventual consistency; polyglot persistence.

## 16. Self-check questions and an exercise
1. Why no shared tables?
2. What is a compensation?
3. When is CQRS overkill?
**Exercise.** Design a read model for "customer's orders with payment status".
**Answers.** 1) Coupling. 2) An action that undoes an earlier step's effect. 3) Simple CRUD. Exercise: consume OrderConfirmed and PaymentSettled, upsert one document per order.

## 17. Further reading
- Microsoft Learn: CQRS pattern; Saga pattern (verify).
- microservices.io patterns: Database per service (verify).

## 18. Gaps identified and filled
**[From source]** Saga card 8/10. **[Added]** Database-per-service, CQRS, projection rebuild.
