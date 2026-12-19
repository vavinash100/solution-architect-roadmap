# 05 Reliability: retries, caching, async jobs, bulk and uploads

> Information reflects December 2026. Azure first. Sources: pages 8–9 and carousel.

## 1. Title and learning goals
- Make write endpoints retry-safe.
- Use HTTP caching and conditional requests (ETag, If-Match).
- Design async jobs, bulk operations and large uploads.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[01](01-Resources-URLs-and-HTTP-Methods.md), [02](02-Status-Codes-and-Errors.md); [System Design 14 Idempotency](../05%20System%20Design%20Concepts/14-Idempotency-and-Retries.md).

## 4. Why
[From source] Networks fail, clients retry, and large or slow work cannot fit one request. **[Added]** Without conditional updates, two editors silently overwrite each other (lost update).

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

![Animated diagram: 6. How it works](../images/06-05-1.svg)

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C --> API --> SB{{Queue}} --> W[Worker] --> Blob[(Blob result)]
    C -->|SAS URL| Blob
    API --> Jobs[(Jobs table)]
```

</details>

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
ETag; conditional request; 202 Accepted; presigned/SAS URL; request-reply; bulk endpoint; 412.

## 16. Self-check questions and an exercise
1. What does 412 mean?
2. Why use 202 for reports?
3. Why upload directly to storage?
**Exercise.** Design an "export my data" endpoint.
**Answers.** 1) Precondition failed, often ETag mismatch. 2) Work is not finished; give a status URL. 3) Avoids API bandwidth and timeouts. Exercise: POST creates job; 202; worker builds zip; status endpoint returns signed download URL expiring soon.

## 17. Further reading
- RFC 9110 (conditional requests); RFC 9111 (caching).
- Microsoft Learn: Asynchronous Request-Reply pattern (verify).

## 18. Gaps identified and filled
**[From source]** Pages 8–9. **[Added]** Presigned upload security, scanning, job design.
