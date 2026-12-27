# 08 Versioning, webhooks and documentation

**Step 54 of 218** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Evolve APIs without breaking clients.
- Design secure, reliable webhooks.
- Keep documentation executable and current.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Resources, URLs, HTTP methods](../01%20Start%20Here/10-Resources-URLs-and-HTTP-Methods.md), [Reliability, caching, async, bulk](07-Reliability-Caching-Async-and-Bulk.md).

## 4. Why
Clients upgrade slowly; breaking them costs trust. Webhooks push events out to systems you do not control. Docs that drift from reality are worse than none.

## 5. What it is
**Plain language.** Rules for changing an API safely, notifying clients of events, and describing the API.
**Technical definition.** *Breaking change*: removing/renaming fields, changing types or semantics. *Versioning*: URL (`/v2`), header or media type. *Webhook*: HTTP callback sent by the provider; signed with HMAC.

**Analogy.** An API is a promise, like a power socket. The company can rebuild the power station behind it, and nobody notices. If it changes the shape of the socket, every device in the country stops working.

## 6. How it works
1. Prefer additive changes; tolerate unknown fields in clients.
2. Version only for breaking changes; support old version with a deprecation policy (`Deprecation`, `Sunset` headers; announce dates).
3. Webhooks: sign payloads (`X-Signature: t=...,v1=HMAC`), include timestamp and event id; consumer verifies, responds 2xx quickly, processes async.
4. Provider retries with backoff, uses event ids for de-duplication, offers replay and a delivery log.
5. Docs: OpenAPI as the source; examples; changelog; SDKs; contract tests.

![Animated diagram: 6. How it works](../images/04-08-1.svg)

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

### Walk through it: is this change breaking?
The shop's API returns `{"id":"42","status":"paid","total":"450.00"}`.

| Change | Breaking? | Why |
|---|---|---|
| Add a field `currency` | No | Well-written clients ignore unknown fields |
| Rename `total` to `amount` | **Yes** | Clients read `total` |
| New status `"refunded"` | **Often** | A client that knows three statuses may crash on a fourth |
| `total` becomes a number | **Yes** | The type changed |
| Make an optional input required | **Yes** | Old calls are now refused |
| Answer in 3 seconds instead of 0.2 | Not on paper | In practice, clients time out |

**Do it without a new version, if you can.** To rename `total`: send **both** fields, tell the clients, watch who still reads the old one, and remove it months later.

### Webhooks: do not call us, we will call you
A delivery company wants to know when an order is ready. It could ask every minute (*polling*), and most answers would be "nothing new". With a **webhook** the shop calls **their** address when something happens. Four rules make this safe:

1. **Sign it,** so that the receiver knows it is really from the shop.
2. **Add a time and an id,** so that an old message cannot be used again and a repeated one is recognised.
3. **The receiver answers fast** with 202, puts the message in a queue, and works on it later.
4. **The sender tries again** for hours if there is no answer, and offers a list of failed deliveries.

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-08-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Spec[OpenAPI] --> Tests[Contract tests]
    Spec --> Portal[Developer portal]
    Events[Domain events] --> Disp[Webhook dispatcher] --> Sub[Subscriber URLs]
    Disp --> Log[(Delivery log + replay)]
```

</details>

### Worked failure walkthrough: the webhook that arrived twice
1. **What happened.** The receiver needed 40 seconds to handle "order ready". The sender gave up after 30 and sent it again.
2. **Signal.** Two vans came for the same parcel, always for large orders.
3. **Why.** The work was done inside the call, and nobody checked the event id.
4. **Fix at the receiver.** Save the event id in a table with a unique key. If it is already there, answer 200 and do nothing. Answer first, and work later.
5. **Fix at the sender.** Always send the same id for the same event, and document that events **can** arrive twice and in a different order.
6. **Prevent.** In the test environment, send every event twice on purpose.

**A second failure: version 1 that never dies.** Nobody knew who still used it, so nobody dared to turn it off. **Fix:** give every client its own key from the start, count calls per version, and switch the old version off for an hour as an announced test before the final date.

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
- **Breaking change:** a change that makes existing callers fail.
- **Deprecation:** a warning that something will be removed.
- **Sunset:** the date when it stops working.
- **HMAC:** a signature made with a shared secret.
- **Webhook:** another system calls your address when something happens.
- **Replay:** sending an old, valid message again.
- **Contract test:** a test that both sides still agree on the interface.
- **Developer portal:** a website where developers find and try APIs.

## 16. Self-check questions and an exercise
1. Is adding an optional field breaking?
2. Why include timestamps in signatures?
3. What should a webhook receiver return quickly?
**Exercise.** Plan retiring `v1` in 12 months.
**Answers.** 1) Usually no. 2) Prevent replay. 3) 2xx, then process asynchronously. Exercise: announce, add Sunset header, track usage per client, contact top clients, block after the date.

## 17. Further reading
- [RFC 8594](https://www.rfc-editor.org/rfc/rfc8594) (Sunset header); [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745) (Deprecation header) (verify numbers).
- Stripe/GitHub webhook docs as examples (verify).
- [RFC 8594: the Sunset HTTP header](https://www.rfc-editor.org/rfc/rfc8594) and [Standard Webhooks](https://www.standardwebhooks.com/) (verify).

## 18. Gaps identified and filled
**Also covered:** Deprecation headers, HMAC code, SSRF on subscriber URLs.

---
**Previous:** [Reliability, caching, async, bulk](07-Reliability-Caching-Async-and-Bulk.md) · **Next:** [REST vs GraphQL vs gRPC](09-REST-vs-GraphQL-vs-gRPC.md) · [Learning path](../LEARNING-PATH.md)
