# 02 Status codes and errors (RFC 9457)

**Step 11 of 194** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 2 h


> Information reflects December 2026. Azure first. RFC 9457 obsoletes RFC 7807 (checked).

## 1. Title and learning goals
- Choose accurate HTTP status codes.
- Return machine-readable errors with `application/problem+json`.
- Avoid leaking internals in errors.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[01 Resources and methods](01-Resources-URLs-and-HTTP-Methods.md).

## 4. Why
Clients decide to retry, fix input or give up from the status and error body. Always returning 200 with an error flag breaks monitoring, caches and retry logic.

## 5. What it is
**Plain language.** The status code is the headline; the error body explains.
**Technical definition.** Status classes: 2xx success, 3xx redirect, 4xx client error, 5xx server error. RFC 9457 defines a Problem Details object with `type`, `title`, `status`, `detail`, `instance` plus extensions.

## 6. How it works
Common codes: 200 OK; 201 Created; 202 Accepted (async); 204 No Content; 304 Not Modified; 400 Bad Request (malformed); 401 Unauthorized (not authenticated); 403 Forbidden (authenticated, not allowed); 404 Not Found; 409 Conflict; 412 Precondition Failed; 415 Unsupported Media Type; 422 Unprocessable Content (validation); 429 Too Many Requests; 500 Internal Server Error; 502/503/504 upstream issues.

Error body:
```json
{ "type": "https://api.example.com/problems/seat-unavailable", "title": "Seat unavailable",
  "status": 409, "detail": "Seat A12 was just taken.", "instance": "/orders/42",
  "errors": [{ "field": "seatId", "message": "already held" }] }
```
Send `Content-Type: application/problem+json`.

![Animated diagram: 6. How it works](../images/06-02-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    R[Request] --> A{Authenticated?}
    A -->|no| E1[401]
    A -->|yes| P{Permitted?}
    P -->|no| E2[403 or 404]
    P -->|yes| V{Valid?}
    V -->|no| E3[400 / 422]
    V -->|yes| S{Conflict?}
    S -->|yes| E4[409]
    S -->|no| OK[2xx]
```

</details>

## 7. Need and when to use it
Always. Use 404 instead of 403 when revealing existence is itself a leak.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Error shape support | ASP.NET Core ProblemDetails (`AddProblemDetails`) | Powertools / frameworks | Google API error model (own format) | Spring `ProblemDetail`, RFC 9457 libs |
| Gateway error mapping | APIM `on-error` policy | API Gateway gateway responses | Apigee fault rules | NGINX |

## 9. How to use it (hands-on, Azure first)
1. ASP.NET Core:
```csharp
builder.Services.AddProblemDetails();
app.UseExceptionHandler(); app.UseStatusCodePages();
return Results.Problem(title: "Seat unavailable", statusCode: 409, type: "https://api.example.com/problems/seat-unavailable");
```
2. APIM `on-error` to convert gateway failures into problem+json.
3. Test: each failure path returns the right code and body, with no stack traces.
- AWS: customise Gateway Responses. GCP: Apigee FaultRules.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-02-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    App -->|problem+json| APIM -->|passes through| Client
    App -->|trace id in extension| Logs[(App Insights)]
```

</details>
Include `traceId` so support can find the log entry.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Clients retry only 429/5xx. |
| Security | No stack traces or SQL in errors. |
| Cost | Fewer support tickets. |
| Operations | Metrics by status class. |
| Performance | Early validation fails fast. |

## 12. Security, governance and cost
Uniform errors for login failures (do not reveal which part was wrong). Document error `type` URIs. Log details server-side only.

## 13. Common pitfalls and anti-patterns
- 200 with `{ "error": ... }`.
- 500 for client mistakes.
- 401 vs 403 confusion.
- Inconsistent error shapes per endpoint.
- **Note:** some guides recommend a response envelope; this roadmap advises against wrapping everything. Prefer plain resources for success and problem+json for errors.

## 14. Solution Architect decision lens
**Trade-offs:** detail for developers vs information leakage. **Ask:** Who consumes errors (machines, humans)? **Checklist:** [ ] problem+json [ ] code catalogue [ ] traceId [ ] no internals.

## 15. Glossary
Status code; Problem Details; 4xx/5xx; `Retry-After`; validation error; correlation id.

## 16. Self-check questions and an exercise
1. 401 vs 403?
2. Which codes are retry candidates?
3. Why not 200 for errors?
**Exercise.** Write the error for "email already registered".
**Answers.** 1) Not authenticated vs not allowed. 2) 429, 502, 503, 504 (and timeouts, for idempotent calls). 3) Breaks monitoring and clients. Exercise: 409 with problem+json and type `.../email-in-use`.

## 17. Further reading
- RFC 9457 (rfc-editor.org/rfc/rfc9457).
- RFC 9110 section on status codes.

## 18. Gaps identified and filled
**Also covered:** Decision flow, 404-vs-403, source contradiction note.

---
**Stage 1 checkpoint.** Explain what happens between typing a web address and seeing the page, and estimate requests per second for a small shop.

**Previous:** [Resources, URLs, HTTP methods](01-Resources-URLs-and-HTTP-Methods.md) · **Next:** [Azure landing zones and governance](../01%20Cloud%20Architecture%20Foundations/02-Azure-Landing-Zones-and-Governance.md) · [Learning path](../LEARNING-PATH.md)
