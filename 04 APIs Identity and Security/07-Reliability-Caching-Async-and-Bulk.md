# 07 Reliability: retries, caching, async jobs, bulk and uploads

**Step 53 of 219** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Make write endpoints retry-safe.
- Use HTTP caching and conditional requests (ETag, If-Match).
- Design async jobs, bulk operations and large uploads.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Resources, URLs, HTTP methods](../01%20Start%20Here/10-Resources-URLs-and-HTTP-Methods.md), [Status codes and errors](../01%20Start%20Here/11-Status-Codes-and-Errors.md); [Idempotency](../03%20System%20Design/12-Idempotency-and-Retries.md).

## 4. Why
Networks fail, clients retry, and large or slow work cannot fit one request. Without conditional updates, two editors silently overwrite each other (lost update).

## 5. What it is
**Plain language.** Rules for repeating requests safely, reusing responses, handling long tasks and big data.
**Technical definition.** *ETag*: version identifier of a representation. `If-None-Match` revalidates; `If-Match` makes updates conditional (412 on mismatch). *Async request-reply*: return 202 + status URL. *Presigned upload*: client uploads directly to object storage.

## 6. How it works
1. POST with `Idempotency-Key`; PUT/DELETE naturally idempotent.
2. GET returns `ETag` and `Cache-Control`; client sends `If-None-Match` → 304.
3. PUT/PATCH require `If-Match: "<etag>"`; mismatch → 412 (or 409).
4. Long work: `POST /reports` → `202 Accepted`, `Location: /reports/jobs/9`; poll `GET` returns `status: running|succeeded|failed` with `Retry-After`; or a webhook.
5. Bulk: `POST /orders:batch` returns per-item results (207-style body or 200 with item statuses); cap batch size.
6. Uploads: request a presigned URL, upload to Blob directly, then confirm.

![Animated diagram: 6. How it works](../images/04-07-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    Client->>API: POST /reports
    API-->>Client: 202 Location /jobs/9
    API->>Worker: queue job
    Client->>API: GET /jobs/9
    API-->>Client: 200 running (Retry-After 5)
    Client->>API: GET /jobs/9
    API-->>Client: 200 succeeded, result URL
```

</details>

## 7. Need and when to use it
Use async when work exceeds a few seconds; bulk when clients send many items; presigned uploads for files above small sizes.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Direct upload | Blob SAS / user delegation SAS | S3 presigned URLs | Cloud Storage signed URLs | tus protocol |
| Async work | Durable Functions, Service Bus, Container Apps jobs | Step Functions, SQS | Cloud Tasks, Workflows | Celery |
| HTTP caching | Front Door, APIM cache | CloudFront | Cloud CDN | Varnish |

## 9. How to use it (hands-on, Azure first)
1. ETag in ASP.NET Core: set `ETag` from a rowversion; on PUT compare `If-Match`.
2. User delegation SAS for upload (prefer over account-key SAS), short expiry (minutes), write-only to one blob path.
3. Job endpoint backed by a table row `jobs(id,status,result_url)` and a Service Bus worker.
4. Test: kill the worker mid-job; confirm retry and a single result.
- AWS: S3 presigned PUT. GCP: signed URL v4.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-07-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C --> API --> SB{{Queue}} --> W[Worker] --> Blob[(Blob result)]
    C -->|SAS URL| Blob
    API --> Jobs[(Jobs table)]
```

</details>

### Worked failure walkthroughs: caching, async work and bulk calls

**Scenario 1: cache stampede.** A popular product page is cached for 5 minutes. When the entry expires, 2,000 concurrent requests all miss and all hit the database, which slows or falls over.
- **Fix:** let only one request rebuild the value (a lock or "single flight"), add random jitter to expiry times, or use *stale-while-revalidate* (serve the old value while one request refreshes it).

**Scenario 2: the cache is down.** Redis becomes unreachable.
- **Fix:** treat the cache as optional. Catch the error, read from the database, log it, and protect the database with a rate limit or breaker. Do not let a cache outage become an application outage.

**Scenario 3: stale data after an update.** The price changed but users still see the old one. Decide per data type: short time-to-live for prices, explicit invalidation on change, or versioned keys.

**Scenario 4: a long job behind an API.** Generating a report takes 2 minutes and the client times out at 30 s.
1. `POST /reports` returns **202 Accepted** with a `Location: /reports/42` status URL.
2. The work runs on a queue consumer.
3. The client polls `GET /reports/42` (`status: running`, then `succeeded` with a result link) or receives a webhook.
4. If the worker crashes, the message returns to the queue and another worker retries; the job id makes the retry idempotent.

![Animated diagram: Animated diagram: asynchronous request reply](../images/04-07-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant Q as Queue
    participant W as Worker
    C->>A: POST /reports
    A->>Q: enqueue job 42
    A-->>C: 202 Accepted, status URL
    Q->>W: job 42
    W-->>Q: worker crashes, message returns
    Q->>W: redelivered to another worker
    C->>A: GET /reports/42
    A-->>C: status running
    W->>A: job 42 done
    C->>A: GET /reports/42
    A-->>C: succeeded, result link
```

</details>

**Scenario 5: a bulk request partly fails.** A client sends 100 items; 3 are invalid.
- **Do not** fail all 100 or pretend all succeeded. Return per-item results (for example HTTP 207 Multi-Status, or 200 with a results array of `{id, status, error}`), make items independently retryable, and let the client resend only the failed ones. Use an idempotency key per item or per batch.

| Failure | Response |
|---|---|
| Cache stampede | Single flight, jitter, stale-while-revalidate |
| Cache outage | Fall back to source, protect it |
| Slow operation | 202 plus status endpoint or webhook |
| Partial bulk failure | Per-item results, retry only failures |
| Client retries a slow call | Idempotency key |

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Safe retries; resumable work. |
| Security | Short-lived, narrow SAS; scan uploads for malware. |
| Cost | Offload bandwidth from API. |
| Operations | Job dashboards. |
| Performance | Caching and 304 responses. |

## 12. Security, governance and cost
Validate content type and size; malware scanning (Defender for Storage; check plan); never trust file names. Storage egress costs: check pricing.

## 13. Common pitfalls and anti-patterns
- Long synchronous requests hitting gateway timeouts.
- Caching private responses publicly.
- Updates without `If-Match`.
- Long-lived SAS tokens.
- Unbounded batch sizes.

## 14. Solution Architect decision lens
**Trade-offs:** polling simplicity vs webhooks; strong ETag validation vs overhead. **Ask:** Max file size? Typical job duration? **Checklist:** [ ] idempotency keys [ ] ETags [ ] job lifecycle [ ] upload scanning [ ] batch caps.

## 15. Glossary
- **ETag:** a version stamp for a resource.
- **Conditional request:** "do this only if nothing has changed since I looked".
- **202 Accepted:** the work has started and will finish later.
- **Presigned/SAS URL:** a link that lets the client upload or download directly for a short time.
- **Request-reply:** the caller starts the work and comes back later for the result.
- **Bulk endpoint:** one call that handles many items.
- **412:** Precondition Failed: the item has changed since you read it.

## 16. Self-check questions and an exercise
1. What does 412 mean?
2. Why use 202 for reports?
3. Why upload directly to storage?
**Exercise.** Design an "export my data" endpoint.
**Answers.** 1) Precondition failed, often ETag mismatch. 2) Work is not finished; give a status URL. 3) Avoids API bandwidth and timeouts. Exercise: POST creates job; 202; worker builds zip; status endpoint returns signed download URL expiring soon.

## 17. Further reading
- [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) (conditional requests); [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111) (caching).
- Microsoft Learn: [Asynchronous Request-Reply pattern](https://learn.microsoft.com/azure/architecture/patterns/async-request-reply) (verify).

## 18. Gaps identified and filled
**Also covered:** Presigned upload security, scanning, job design.

---
**Previous:** [Authentication, authorisation, API security](06-Authentication-Authorization-and-API-Security.md) · **Next:** [Versioning, webhooks, docs](08-Versioning-Webhooks-and-Documentation.md) · [Learning path](../LEARNING-PATH.md)
