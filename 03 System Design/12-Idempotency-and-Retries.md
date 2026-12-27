# 12 Idempotency and retries (backoff and jitter)

**Step 36 of 219** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Explain idempotency and implement an idempotency-key store.
- Retry safely with exponential backoff and jitter, and know when not to.
- Avoid retry storms.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Message queues](10-Message-Queues-and-Pub-Sub.md), [Rate limiting](11-Backpressure-and-Rate-Limiting.md). Related: Microservices idempotency, API Design retries.

## 4. Why
Networks time out, and a timeout does not tell you whether the work happened. Retrying a payment without protection charges twice. Synchronised retries from many clients can themselves take a recovering service down again.

## 5. What it is
**Plain language.** An idempotent operation gives the same result no matter how many times it is applied. A retry strategy decides how and when to try again.
**Analogy.** Pressing a lift button repeatedly; the lift still comes once.
**Technical definition.** *Idempotent*: f(f(x)) = f(x) in effect. GET, PUT and DELETE are idempotent by HTTP semantics; POST is not unless you add an *idempotency key*. *Exponential backoff* waits base × 2ⁿ; *jitter* randomises the wait.

## 6. How it works
**Idempotency key**
1. Client generates a unique key per logical operation and sends it (`Idempotency-Key` header).
2. Server atomically records key → status before doing work.
3. If the key exists and finished, return the stored response; if in progress, return 409 or wait.
4. Keys expire after a window; store a hash of the request to detect misuse.

**Retries**
1. Retry only transient errors (timeouts, 502/503/504, 429) and only idempotent operations.
2. Use exponential backoff with full jitter, a maximum attempts count and a total deadline.
3. Honour `Retry-After`.
4. Retry at one layer only; nested retries multiply (3 × 3 × 3 = 27 calls).

![Animated diagram: 6. How it works](../images/03-12-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant K as Key store
    C->>S: POST /payments (Idempotency-Key: k1)
    S->>K: insert k1 (atomic)
    S-->>C: timeout (response lost)
    C->>S: retry POST (k1) after backoff+jitter
    S->>K: k1 exists, done
    S-->>C: stored result (no second charge)
```

</details>
*The key turns an unsafe retry into a safe replay.*

## 7. Need and when to use it
**Use** for payments, order creation, message consumers and any write behind a flaky network.
**Do not** retry non-transient errors (400, 401, 404), or retry blindly when the dependency is overloaded; use a circuit breaker ([Circuit breakers, resilience, DR](14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md)).

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Client retry library | Azure SDK built-in retry; Polly / Microsoft.Extensions.Resilience | AWS SDK retry modes (standard/adaptive) | Google client libraries retry | Resilience4j, Polly, tenacity |
| Idempotency store | Cosmos DB/SQL/Redis with unique key; Durable Functions | DynamoDB conditional put; Lambda Powertools idempotency | Firestore/Spanner | any DB with unique constraint |
| Idempotent consumers | Service Bus duplicate detection (time window) | SQS FIFO deduplication | Pub/Sub exactly-once delivery option (verify) | outbox + inbox table |

## 9. How to use it (hands-on, Azure first)
1. Idempotency table:
```sql
CREATE TABLE idempotency (
  key NVARCHAR(100) PRIMARY KEY, request_hash CHAR(64) NOT NULL,
  status VARCHAR(12) NOT NULL, response NVARCHAR(MAX) NULL, created_at DATETIME2 DEFAULT SYSUTCDATETIME());
```
2. Insert-first logic: `INSERT` the key; a duplicate-key error means a replay.
3. Resilience pipeline in .NET (Polly v8 via `Microsoft.Extensions.Http.Resilience`):
```csharp
services.AddHttpClient("pay").AddStandardResilienceHandler(o => {
  o.Retry.MaxRetryAttempts = 3; o.Retry.BackoffType = DelayBackoffType.Exponential; o.Retry.UseJitter = true; });
```
4. Enable Service Bus duplicate detection with a window (queue setting `--enable-duplicate-detection true`).
5. Chaos test: drop responses and verify one charge.
- AWS: Lambda Powertools idempotency. GCP: store keys in Firestore.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-12-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Client: generates key] -->|retry with jitter| API
    API --> K[(Idempotency store)]
    API --> PSP[Payment provider: also given the key]
    Q[Service Bus: duplicate detection] --> Con[Consumer: inbox table]
```

</details>
*Keys at every boundary where a retry or redelivery can happen.*

### Worked failure walkthroughs: retries that help and retries that hurt

**Scenario 1: a retry storm (three layers, three retries each).**
1. A browser calls an API gateway, which calls Orders, which calls Payments. Each layer retries 3 times on failure.
2. Payments becomes slow. One user click creates up to 3 × 3 × 3 = **27** calls to Payments, and every other user is doing the same.
3. Payments cannot recover because the retries keep it overloaded: a *metastable failure*.
4. **Fix.** Retry in **one** layer only (usually the closest to the failing call); add exponential backoff **with jitter**; use a **retry budget** (for example retries may add at most 10% extra traffic); combine with a [circuit breaker](14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md) so retries stop when the dependency is clearly unhealthy.

**Scenario 2: a timeout on a non-idempotent call.** The request may have succeeded. Retrying a `POST` without an idempotency key can duplicate the effect. Either add the key (see [Idempotency and de-duplication](../06%20Integration%20and%20Microservices/11-Idempotency-and-Deduplication-in-Microservices.md)) or do not retry and show "check status".

**Scenario 3: the dependency says "slow down".** HTTP 429 or 503 with a `Retry-After` header means wait *at least* that long. Honouring it keeps you out of the penalty box. Ignoring it makes throttling worse.

**Which errors to retry**

| Response | Retry? | Why |
|---|---|---|
| Network error, connection reset, timeout | Yes if the operation is idempotent | Often transient |
| 408, 429, 502, 503, 504 | Yes, with backoff and `Retry-After` | Transient or overload |
| 500 | Carefully, a few times | Could be a bug that never clears |
| 400, 401, 403, 404, 409, 422 | **No** | The request itself is wrong; retrying cannot help |

**Backoff example.** Waits of about 0.2 s, 0.4 s, 0.8 s, each randomised by ±50% (jitter) so thousands of clients do not retry at the same instant. Stop after a maximum attempts or a total time (for example 10 s), then return a clear error or run a fallback.

![Animated diagram: Animated diagram: retry storm versus controlled retry](../images/03-12-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Bad["Retries at every layer"]
        B1["Browser x3"] --> B2["Gateway x3"] --> B3["Orders x3"] --> B4["Payments overloaded: 27 calls per click"]
    end
    subgraph Good["One retry layer plus breaker"]
        G1["Browser: no retry"] --> G2["Gateway: no retry"] --> G3["Orders: 2 retries, jitter, budget, breaker"] --> G4["Payments protected"]
    end
```

</details>

**What to do when retries are exhausted.** Do not just throw. Choose: return a degraded result; queue the work for later (with an idempotency key); or tell the user the truth ("we could not complete this, you have not been charged") and give a way to check status.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Safe recovery from transient faults. |
| Security | Prevent replay abuse; bind keys to caller and payload. |
| Cost optimization | Avoid duplicate charges and wasted calls. |
| Operational excellence | Metrics on retry counts and duplicates. |
| Performance efficiency | Jitter prevents synchronised spikes. |

## 12. Security, governance and cost
- Scope keys per authenticated caller; reject key reuse with a different payload (422).
- Do not log full request bodies containing card data.
- Cost: store growth; expire keys. Check current pricing.

## 13. Common pitfalls and anti-patterns
- Retrying POST without keys.
- Retry without jitter.
- Retries at every layer.
- Retrying forever; no deadline.
- Storing the key *after* doing the work (race window).

## 14. Solution Architect decision lens
**Trade-offs:** reliability vs extra storage and latency; at-least-once with idempotency vs hard-to-get exactly-once.
**Ask:** Which operations have external side effects? What retry window is acceptable? Who generates keys?
**Checklist:**
- [ ] Idempotency design for each side-effecting operation.
- [ ] Retry policy centrally defined.
- [ ] Total retry budget < caller deadline.
- [ ] Consumers de-duplicate.

## 15. Glossary
- **Idempotent:** repeating has no extra effect.
- **Idempotency key:** client-chosen unique operation id.
- **Exponential backoff / jitter.**
- **Transient fault:** temporary error likely to clear.
- **Retry storm:** synchronised retries overwhelming a service.
- **Inbox/outbox:** tables for de-duplication and reliable publishing.

## 16. Self-check questions and an exercise
1. Which HTTP methods are idempotent by definition?
2. Why add jitter?
3. How does a server detect a replay?
4. Why retry at one layer only?

**Exercise.** Make `POST /orders` retry-safe.

**Answers.** 1) GET, PUT, DELETE (and HEAD, OPTIONS). 2) To de-synchronise clients. 3) The key already exists in the store. 4) Retries multiply across layers. Exercise: require `Idempotency-Key`, unique index, return stored response on replay, expire after 24h (verify business window).

## 17. Further reading
- IETF draft "The Idempotency-Key HTTP Header Field" (verify status).
- Microsoft Learn: [Retry pattern](https://learn.microsoft.com/azure/architecture/patterns/retry), Azure Architecture Center (verify).
- [AWS Builders' Library](https://aws.amazon.com/builders-library/): "Timeouts, retries and backoff with jitter" (verify).

## 18. Gaps identified and filled
**Also covered:** Key store design, retry budgets, nested retry warning, polly sample, security.
**Verify:** Pub/Sub exactly-once feature; IETF draft status.

---
**Previous:** [Backpressure and rate limiting](11-Backpressure-and-Rate-Limiting.md) · **Next:** [Workflows, sagas and outbox](13-Workflows-Sagas-and-Outbox.md) · [Learning path](../LEARNING-PATH.md)
