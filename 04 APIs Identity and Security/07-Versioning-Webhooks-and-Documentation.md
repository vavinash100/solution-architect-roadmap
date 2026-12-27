# 07 Versioning, webhooks and documentation

**Step 51 of 204** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Evolve APIs without breaking clients.
- Design secure, reliable webhooks.
- Keep documentation executable and current.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Resources, URLs, HTTP methods](../01%20Start%20Here/10-Resources-URLs-and-HTTP-Methods.md), [Reliability, caching, async, bulk](06-Reliability-Caching-Async-and-Bulk.md).

## 4. Why
Clients upgrade slowly; breaking them costs trust. Webhooks push events out to systems you do not control. Docs that drift from reality are worse than none.

## 5. What it is
**Plain language.** Rules for changing an API safely, notifying clients of events, and describing the API.
**Technical definition.** *Breaking change*: removing/renaming fields, changing types or semantics. *Versioning*: URL (`/v2`), header or media type. *Webhook*: HTTP callback sent by the provider; signed with HMAC.

## 6. How it works
1. Prefer additive changes; tolerate unknown fields in clients.
2. Version only for breaking changes; support old version with a deprecation policy (`Deprecation`, `Sunset` headers; announce dates).
3. Webhooks: sign payloads (`X-Signature: t=...,v1=HMAC`), include timestamp and event id; consumer verifies, responds 2xx quickly, processes async.
4. Provider retries with backoff, uses event ids for de-duplication, offers replay and a delivery log.
5. Docs: OpenAPI as the source; examples; changelog; SDKs; contract tests.

![Animated diagram: 6. How it works](../images/04-07-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant P as Provider
    participant S as Subscriber
    P->>S: POST /hook (signed, event id)
    S->>S: verify HMAC + timestamp
    S-->>P: 200 (queue work)
    P->>S: retry later if no 2xx
```

</details>

## 7. Need and when to use it
Versioning for public/long-lived APIs; webhooks when polling is wasteful. **Avoid** webhooks for critical data without a reconciliation endpoint.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| API versions | APIM versions and revisions | API Gateway stages | Apigee revisions | Kong |
| Outbound webhooks | Event Grid webhook delivery (with validation handshake), Service Bus + functions | EventBridge API destinations | Pub/Sub push | Svix, Hookdeck |
| Docs portal | APIM developer portal, API Center | API Gateway docs | Apigee portal | Redocly, Swagger UI |

## 9. How to use it (hands-on, Azure first)
1. APIM: create a version set, add `v1`, `v2`; use revisions for non-breaking edits.
2. Add `Deprecation` and `Sunset` headers via outbound policy.
3. HMAC verification (C#):
```csharp
var expected = Convert.ToHexString(HMACSHA256.HashData(secretBytes, Encoding.UTF8.GetBytes($"{timestamp}.{body}")));
if (!CryptographicOperations.FixedTimeEquals(Convert.FromHexString(sig), Convert.FromHexString(expected))) return Results.Unauthorized();
```
Reject timestamps older than a few minutes. Keep secrets in Key Vault.
4. Contract tests (Schemathesis or Dredd, verify) in CI.
- AWS: EventBridge API destinations. GCP: Pub/Sub push endpoint.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-07-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Spec[OpenAPI] --> Tests[Contract tests]
    Spec --> Portal[Developer portal]
    Events[Domain events] --> Disp[Webhook dispatcher] --> Sub[Subscriber URLs]
    Disp --> Log[(Delivery log + replay)]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Retries and replay for webhooks. |
| Security | Signatures, replay protection, SSRF guard on subscriber URLs. |
| Cost | Lower support from clear docs. |
| Operations | Deprecation metrics by client. |
| Performance | Push avoids polling. |

## 12. Security, governance and cost
Validate subscriber URLs (HTTPS, no private IPs); rotate signing secrets with overlap; log without secrets.

## 13. Common pitfalls and anti-patterns
- Breaking changes without notice.
- Many versions kept forever.
- Unsigned webhooks.
- Slow webhook handlers causing timeouts.
- Docs separate from code.

## 14. Solution Architect decision lens
**Trade-offs:** version proliferation vs client stability. **Ask:** Who are consumers? Support window? **Checklist:** [ ] deprecation policy [ ] additive-first [ ] signed webhooks [ ] OpenAPI in CI.

## 15. Glossary
Breaking change; deprecation; sunset; HMAC; webhook; replay; contract test; developer portal.

## 16. Self-check questions and an exercise
1. Is adding an optional field breaking?
2. Why include timestamps in signatures?
3. What should a webhook receiver return quickly?
**Exercise.** Plan retiring `v1` in 12 months.
**Answers.** 1) Usually no. 2) Prevent replay. 3) 2xx, then process asynchronously. Exercise: announce, add Sunset header, track usage per client, contact top clients, block after the date.

## 17. Further reading
- RFC 8594 (Sunset header); RFC 9745 (Deprecation header) (verify numbers).
- Stripe/GitHub webhook docs as examples (verify).

## 18. Gaps identified and filled
**Also covered:** Deprecation headers, HMAC code, SSRF on subscriber URLs.

---
**Previous:** [Reliability, caching, async, bulk](06-Reliability-Caching-Async-and-Bulk.md) · **Next:** [REST vs GraphQL vs gRPC](08-REST-vs-GraphQL-vs-gRPC.md) · [Learning path](../LEARNING-PATH.md)
