# 08 Idempotency and de-duplication in microservices

> Information reflects December 2026. Azure first. Source: card 10/10 (idempotency store). Companion to [System Design 14](../05%20System%20Design%20Concepts/14-Idempotency-and-Retries.md); this document focuses on service boundaries.

## 1. Title and learning goals
- Make handlers and consumers safe under redelivery.
- Implement an inbox and an idempotency store.
- Choose keys and expiry.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[05 Events](05-Event-Driven-Communication.md); [06 Saga](06-Data-Ownership-Saga-and-CQRS.md).

## 4. Why
[From source] Networks and brokers deliver at least once; duplicates will arrive. **[Added]** Each service must defend itself; you cannot assume callers behave.

## 5. What it is
**Plain language.** Processing the same message twice has the same result as once.
**Technical definition.** An *idempotency store* records processed keys; an *inbox* table does so for messages; a natural idempotent operation (set state to X) needs no store.

## 6. How it works
1. Derive a key: client-supplied `Idempotency-Key` for APIs; `messageId` for events.
2. In one transaction: insert the key (unique), apply the change; commit.
3. On duplicate key: skip and return the earlier result.
4. Expire keys after the maximum redelivery/retry window.

![Animated diagram: 6. How it works](../images/08-08-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    M[Message id=42] --> C{Key in store?}
    C -->|no| H[Handle + insert key, one transaction]
    C -->|yes| S[Skip / return stored result]
```

</details>

## 7. Need and when to use it
**Use** for any handler with side effects (payments, emails, stock changes). **Skip** for naturally idempotent updates (PUT whole resource).

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Broker de-dup | Service Bus duplicate detection | SQS FIFO dedup ID | Pub/Sub exactly-once (regional; verify) | Kafka idempotent producer |
| Store | SQL/Cosmos unique key, Redis `SET NX` | DynamoDB conditional put | Firestore/Spanner | any DB |
| Library | MassTransit/NServiceBus inbox | Lambda Powertools | n/a | Debezium outbox patterns |

## 9. How to use it (hands-on, Azure first)
1. Inbox table:
```sql
CREATE TABLE inbox (message_id UNIQUEIDENTIFIER PRIMARY KEY, processed_at DATETIME2 NOT NULL);
```
2. Handler: `BEGIN TRAN; INSERT inbox; <business change>; COMMIT;` and catch the unique violation.
3. Redis variant: `SET key value NX EX 86400` for lightweight de-duplication (not for money without a durable record).
4. Test: send each message twice in parallel; assert one effect.
- AWS: DynamoDB conditional put. GCP: Firestore transactions.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-08-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    SB{{Service Bus}} --> W[Worker]
    W --> DB[(Service DB: inbox + business tables)]
    W --> Ext[Email provider: provider idempotency key]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Safe retries and redelivery. |
| Security | Prevents replay abuse. |
| Cost | Stops duplicate charges/sends. |
| Operations | Metric: duplicate rate. |
| Performance | Extra write per message. |

## 12. Security, governance and cost
Scope keys per caller; expire stored responses (may contain personal data). Storage cost small.

## 13. Common pitfalls and anti-patterns
- Check-then-act without a unique constraint.
- Storing the key outside the business transaction.
- Keys that expire before redelivery windows end.
- Trusting broker "exactly once" as end-to-end.

## 14. Solution Architect decision lens
**Trade-offs:** durability vs speed of store; key window size. **Ask:** Max redelivery window? External side effects? **Checklist:** [ ] key defined per handler [ ] unique constraint [ ] expiry [ ] duplicate test.

## 15. Glossary
Idempotent; inbox; outbox; idempotency key; exactly-once effect; at-least-once.

## 16. Self-check questions and an exercise
1. Why must the key insert and business change be one transaction?
2. Is exactly-once delivery real?
3. How long keep keys?
**Exercise.** Make `ChargeCustomer` consumer duplicate-safe.
**Answers.** 1) Otherwise crash between them breaks safety. 2) Only as an effect via idempotency, not delivery. 3) At least the maximum retry/redelivery window. Exercise: inbox row + provider idempotency key.

## 17. Further reading
- microservices.io: Idempotent consumer (verify).
- Microsoft Learn: Service Bus duplicate detection (verify).

## 18. Gaps identified and filled
**[From source]** Card 10/10. **[Added]** Inbox pattern, Redis caution, tests.
