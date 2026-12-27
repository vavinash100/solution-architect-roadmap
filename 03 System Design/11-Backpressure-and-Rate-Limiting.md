# 11 Backpressure and rate limiting

**Step 34 of 204** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Explain backpressure and apply it with bounded queues and load shedding.
- Choose a rate-limiting algorithm and key.
- Return correct 429 responses and configure limits at the gateway.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Message queues](10-Message-Queues-and-Pub-Sub.md), [Scalability](../01%20Start%20Here/08-Scalability-and-Load-Balancing.md).

## 4. Why
When producers outpace consumers, queues and memory grow until the system fails. Limits protect shared capacity from one noisy caller. Autoscaling alone cannot absorb a sudden 50× burst, and unbounded queues just move the failure later.

## 5. What it is
**Plain language.** Backpressure tells fast producers to slow down. Rate limiting caps how many requests a caller may make.
**Analogy.** A motorway ramp meter, and a nightclub door that lets in a fixed number per minute.
**Technical definition.** *Backpressure* propagates capacity limits upstream (bounded buffers, blocking, credit-based flow). *Load shedding* rejects work deliberately. *Rate limiting* algorithms: fixed window, sliding window, token bucket, leaky bucket.

## 6. How it works
1. Bound every queue and thread pool.
2. When full, reject quickly (503/429) rather than queue forever.
3. Apply limits per identity (API key, user, tenant, IP) and per cost class (writes stricter than reads).
4. Token bucket: tokens refill at rate r up to capacity b; each request takes a token; allows bursts up to b.
5. Return `429 Too Many Requests` with `Retry-After`; clients back off (see [Idempotency and retries](12-Idempotency-and-Retries.md)).
6. Prioritise: protect login and payment over search.

![Animated diagram: 6. How it works](../images/03-11-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Client] --> G[Gateway: token bucket per key]
    G -->|token available| S[Service]
    G -->|bucket empty| X[429 + Retry-After]
    S --> Q[(Bounded queue)]
    Q -->|full| Y[503 shed load]
```

</details>
*Limits at the edge, bounds inside.*

## 7. Need and when to use it
**Use** on public APIs, shared tenants, expensive endpoints, login/OTP endpoints and internal calls to fragile dependencies.
**Do not** rely on limits alone as security (see WAF/DDoS) or set identical limits for all endpoints.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Gateway rate limit | API Management `rate-limit` / `rate-limit-by-key`, `quota` policies | API Gateway usage plans; WAF rate rules | Apigee quotas/spike arrest; Cloud Armor rate limiting | NGINX `limit_req`, Envoy, Kong |
| Edge rate limiting | Front Door WAF rate limit rules | CloudFront + WAF | Cloud Armor | Cloudflare |
| In-app limiter | .NET `RateLimiter` middleware | same | same | Resilience4j, Bucket4j |

**Choose APIM policies** for per-subscription or per-user limits; **WAF** for abusive IP traffic.

## 9. How to use it (hands-on, Azure first)
1. APIM inbound policy:
```xml
<inbound>
  <rate-limit-by-key calls="100" renewal-period="60"
      counter-key="@(context.Request.Headers.GetValueOrDefault("Authorization","").AsJwt()?.Subject)" />
  <set-header name="Retry-After" exists-action="override"><value>30</value></set-header>
</inbound>
```
(Verify the policy for your tier; `Retry-After` is best set on the 429 path.)
2. In ASP.NET Core:
```csharp
builder.Services.AddRateLimiter(o => o.AddTokenBucketLimiter("api", l => {
  l.TokenLimit = 50; l.TokensPerPeriod = 10; l.ReplenishmentPeriod = TimeSpan.FromSeconds(1); l.QueueLimit = 0; }));
```
3. Test with Azure Load Testing: exceed the limit and confirm 429 with correct headers.
4. Dashboard: count of 429 by caller.
- AWS: usage plans with throttling. GCP: Apigee spike arrest.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-11-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    FD[Front Door WAF: IP rate rule] --> APIM[APIM: per-user limit]
    APIM --> App[App: bulkhead per dependency]
    App --> PAY[Payment provider: concurrency cap]
```

</details>
*Layered protection: edge, gateway, application, dependency.*

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Prevents overload cascades. |
| Security | Slows brute force and scraping. |
| Cost optimization | Caps runaway usage costs. |
| Operational excellence | Clear 429 metrics; per-tenant visibility. |
| Performance efficiency | Fair shares keep latency stable. |

## 12. Security, governance and cost
- Never trust a client-supplied identity for the limit key without authentication.
- Document limits publicly in API docs.
- Distributed counters cost time; check APIM tier and policy cost. Check current pricing.

## 13. Common pitfalls and anti-patterns
- Unbounded queues.
- A per-instance limit when you have many instances (limit multiplies).
- Limiting by IP only (shared NATs, mobile networks).
- Clients that retry immediately on 429.
- No headers, so clients cannot adapt.

## 14. Solution Architect decision lens
**Trade-offs:** fairness and protection vs rejected legitimate traffic; precision vs counter cost.
**Ask:** Which callers are critical? What burst is legitimate? What is the failure mode of the dependency?
**Checklist:**
- [ ] Limit key and algorithm chosen.
- [ ] Bounded queues and timeouts.
- [ ] 429 with Retry-After.
- [ ] Different limits for cost classes.
- [ ] Alert on sustained throttling.

## 15. Glossary
- **Backpressure:** signal to slow producers.
- **Load shedding:** dropping excess work on purpose.
- **Token bucket / leaky bucket / sliding window.**
- **Burst:** short spike above the average rate.
- **429:** Too Many Requests. **Retry-After:** header telling when to retry.
- **Bulkhead:** isolated resource pool per dependency.

## 16. Self-check questions and an exercise
1. Why is an unbounded queue dangerous?
2. Token bucket vs fixed window: main advantage?
3. What should a client do on 429?
4. Why does per-instance limiting fail at scale?

**Exercise.** Set limits for a public search API and a payment API.

**Answers.** 1) Memory and latency grow until failure. 2) Allows controlled bursts without boundary spikes. 3) Wait per Retry-After, with backoff and jitter. 4) The effective limit is limit × instances. Exercise: search 300/min/user with bursts; payments 10/min/user, strict, idempotency keys.

## 17. Further reading
- Microsoft Learn: [API Management rate-limit policies](https://learn.microsoft.com/azure/api-management/rate-limit-policy) (verify).
- [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585) (429 status code).
- Microsoft Learn: [Rate limiting middleware in ASP.NET Core](https://learn.microsoft.com/aspnet/core/performance/rate-limit) (verify).

## 18. Gaps identified and filled
**Also covered:** Algorithms, bulkheads, layered limits, policy sample, 429 behaviour.
**Verify:** APIM policy syntax and tier support.

---
**Previous:** [Message queues and pub/sub](10-Message-Queues-and-Pub-Sub.md) · **Next:** [Idempotency and retries](12-Idempotency-and-Retries.md) · [Learning path](../LEARNING-PATH.md)
