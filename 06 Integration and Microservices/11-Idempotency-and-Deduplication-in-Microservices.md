# 11 Idempotency and de-duplication in microservices

**Step 85 of 204** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 2 h


> Information reflects December 2026. Azure first. Companion to [Idempotency and retries](../03%20System%20Design/12-Idempotency-and-Retries.md); this document focuses on service boundaries.

## 1. Title and learning goals
- Make handlers and consumers safe under redelivery.
- Implement an inbox and an idempotency store.
- Choose keys and expiry.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Events](09-Event-Driven-Communication.md); [Saga](10-Data-Ownership-Saga-and-CQRS.md).

## 4. Why
Networks and brokers deliver at least once; duplicates will arrive. Each service must defend itself; you cannot assume callers behave.

## 5. What it is
**Plain language.** Processing the same message twice has the same result as once.
**Technical definition.** An *idempotency store* records processed keys; an *inbox* table does so for messages; a natural idempotent operation (set state to X) needs no store.

## 6. How it works
1. Derive a key: client-supplied `Idempotency-Key` for APIs; `messageId` for events.
2. In one transaction: insert the key (unique), apply the change; commit.
3. On duplicate key: skip and return the earlier result.
4. Expire keys after the maximum redelivery/retry window.

![Animated diagram: 6. How it works](../images/06-11-1.svg)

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-11-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    SB{{Service Bus}} --> W[Worker]
    W --> DB[(Service DB: inbox + business tables)]
    W --> Ext[Email provider: provider idempotency key]
```

</details>

### Worked failure walkthrough: the double charge that did not happen

**Scenario.** A mobile app sends `POST /payments` for 50.00. The request reaches the server and the card is charged, but the response is lost because the phone's connection drops. The app sees a timeout and retries. Without idempotency the customer pays twice.

**With an idempotency key**
1. The app generates a unique key (a GUID) **once per user action** and sends it as `Idempotency-Key: 7c9e...` on every attempt of that action.
2. Server receives attempt 1: inserts a row `(key, request hash, status = InProgress)` in a table with a **unique constraint on the key**. The insert succeeds, so it proceeds to charge the card, then saves the response and sets `status = Completed`.
3. Attempt 2 (the retry) arrives with the same key. The insert hits the unique constraint, so the server reads the stored record and **returns the saved response** (same status code and body). No second charge.

![Animated diagram: Animated diagram: retry with idempotency key](../images/06-11-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Payments API
    participant T as Idempotency table
    participant G as Card gateway
    C->>S: POST payment, key K
    S->>T: insert K, InProgress
    S->>G: charge 50.00
    G-->>S: ok
    S->>T: store response, Completed
    S--xC: response lost
    C->>S: retry POST payment, key K
    S->>T: key K exists, Completed
    S-->>C: same saved response, no new charge
```

</details>

**Edge cases and what to do**

| Case | What happens | Correct behaviour |
|---|---|---|
| Retry arrives while the first is still running | Row is `InProgress` | Return 409 Conflict (or wait briefly), client retries later |
| Same key, **different** body | Client bug or misuse | Return 422 and do not process |
| Server crashes after charging but before saving the response | Row stays `InProgress` | Pass the key to the gateway too (most payment gateways accept an idempotency key), so a repeat call returns the earlier result; a recovery job reconciles stale `InProgress` rows |
| Key expires | Old key reused later | Keep keys for a defined window (for example 24 hours); reject keys older than that |
| Message consumer receives the same message twice | Duplicate side effects | Table `ProcessedMessages(messageId)`; insert and handle in the **same transaction** as the business change |
| Operation naturally idempotent (`PUT` replacing a resource, `DELETE`) | Safe to repeat | No key required, but still return consistent results |

**SQL sketch.**
```sql
CREATE TABLE IdempotencyKeys (
  KeyValue    nvarchar(100) PRIMARY KEY,
  RequestHash char(64)      NOT NULL,
  Status      tinyint       NOT NULL,        -- 0 InProgress, 1 Completed
  ResponseJson nvarchar(max) NULL,
  CreatedAt   datetime2     NOT NULL DEFAULT sysutcdatetime()
);
-- INSERT fails with a duplicate-key error if the key exists: that is the signal to replay.
```

**Rule of thumb.** Retries are only safe on idempotent operations. Make `POST` operations idempotent with a key *before* you add retries, or the retry policy becomes a double-charge generator.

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
- **Idempotent:** doing it again leaves the same result as doing it once.
- **Inbox:** a table that remembers which messages were already handled.
- **Outbox:** a table that saves messages in the same transaction as the data, to be sent afterwards.
- **Idempotency key:** a unique value that lets the server recognise a repeated request.
- **Exactly-once effect:** a message may arrive twice, but its result happens once.
- **At-least-once:** a message may arrive more than once, but is not lost.

## 16. Self-check questions and an exercise
1. Why must the key insert and business change be one transaction?
2. Is exactly-once delivery real?
3. How long keep keys?
**Exercise.** Make `ChargeCustomer` consumer duplicate-safe.
**Answers.** 1) Otherwise crash between them breaks safety. 2) Only as an effect via idempotency, not delivery. 3) At least the maximum retry/redelivery window. Exercise: inbox row + provider idempotency key.

## 17. Further reading
- [microservices.io](https://microservices.io): Idempotent consumer (verify).
- Microsoft Learn: [Service Bus duplicate detection](https://learn.microsoft.com/azure/service-bus-messaging/duplicate-detection) (verify).

## 18. Gaps identified and filled
**Also covered:** Inbox pattern, Redis caution, tests.

---
**Previous:** [Data ownership, saga and CQRS](10-Data-Ownership-Saga-and-CQRS.md) · **Next:** [Azure API Management: policies, tiers, products and the AI gateway](12-Azure-API-Management-Deep-Dive.md) · [Learning path](../LEARNING-PATH.md)
