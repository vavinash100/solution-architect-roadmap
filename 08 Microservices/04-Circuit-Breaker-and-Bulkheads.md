# 04 Circuit breaker and bulkheads

> Information reflects December 2026. Azure first. Source: card 4/10 (its diagram mislabels it "Circuit Balancer"; correct name: circuit breaker).

## 1. Title and learning goals
- Stop cascading failure between services.
- Configure thresholds, cool-down and fallbacks.
- Combine breaker, timeout, retry and bulkhead in the right order.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[System Design 16 Resilience](../05%20System%20Design%20Concepts/16-Circuit-Breakers-Resilience-and-Disaster-Recovery.md), [System Design 14 Retries](../05%20System%20Design%20Concepts/14-Idempotency-and-Retries.md).

## 4. Why
[From source] When Payments is slow, Orders threads pile up waiting, and then Orders fails too. **[Added]** A "failing fast" service gives users clearer behaviour and lets the dependency recover.

## 5. What it is
**Plain language.** A switch that stops calling a failing service for a while.
**Analogy.** An electrical fuse.
**Technical definition.** A state machine (closed, open, half-open) wrapping remote calls, based on failure ratio or slow-call ratio. *Bulkhead* limits concurrent calls per dependency.

## 6. How it works
1. Wrap each remote call: outer timeout → retry (limited, jittered) → breaker → bulkhead.
2. When failure ratio exceeds threshold over a window, open the breaker for a cool-down.
3. While open, return fallback (cached value, default, "try later").
4. Half-open: allow probes; success closes.
5. Emit metrics on state changes.

![Animated diagram: 6. How it works](../images/08-04-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    O[Orders] --> B{Breaker}
    B -->|closed| P[Payments]
    B -->|open| F[Fallback response]
    P -.errors/timeouts.-> B
```

</details>
*The breaker sits in the caller, not in the failing service.*

## 7. Need and when to use it
**Use** on every network call to a non-critical or fragile dependency. **Do not** use as a substitute for fixing capacity, or hide errors silently: fallbacks must be intentional business behaviour.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| In-process | Microsoft.Extensions.Resilience/Polly | Resilience4j | same | Resilience4j, Polly |
| Mesh | Istio outlier detection, Dapr resiliency | App Mesh (verify) | Cloud Service Mesh | Envoy, Linkerd |
| Gateway-level | APIM `retry`/backend circuit breaker policy | API Gateway timeouts | Apigee | Kong |

## 9. How to use it (hands-on, Azure first)
1. .NET config as in System Design 16 (`AddStandardResilienceHandler`).
2. Dapr resiliency policy (YAML):
```yaml
apiVersion: dapr.io/v1alpha1
kind: Resiliency
metadata: { name: orders-resiliency }
spec:
  policies:
    circuitBreakers:
      paymentsCB: { maxRequests: 1, interval: 30s, timeout: 15s, trip: consecutiveFailures > 5 }
  targets:
    apps:
      payments: { circuitBreaker: paymentsCB }
```
(verify current schema.)
3. Test: make Payments return 500; observe breaker open and fallback.
- AWS: Resilience4j in the service. GCP: Envoy outlier detection via mesh.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-04-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant U as User
    participant O as Orders
    participant P as Payments
    U->>O: checkout
    O->>P: charge (timeout 2s)
    P--xO: error x5
    Note over O: breaker OPEN
    U->>O: checkout
    O-->>U: "Payments unavailable, try again" (fast)
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Prevents cascades. |
| Security | Limits resource exhaustion attacks. |
| Cost | Avoids wasted threads/retries. |
| Operations | Alerts on open breakers. |
| Performance | Fast failure beats long waits. |

## 12. Security, governance and cost
Do not leak internal error details in fallbacks. Standardise settings in a shared library. Cost negligible; monitoring needed.

## 13. Common pitfalls and anti-patterns
- Thresholds too sensitive, causing flapping.
- Retries inside every layer.
- No fallback and no alert.
- Treating 4xx errors as failures.

## 14. Solution Architect decision lens
**Trade-offs:** availability vs consistency of behaviour (fallbacks); sensitivity vs flapping. **Ask:** What is the acceptable degraded experience? **Checklist:** [ ] timeouts [ ] breaker config documented [ ] fallbacks reviewed [ ] alerts.

## 15. Glossary
Circuit breaker; half-open; bulkhead; fallback; timeout; outlier detection.

## 16. Self-check questions and an exercise
1. Which states does a breaker have?
2. Why combine with a bulkhead?
3. Should 400 errors trip it?
**Exercise.** Design a fallback for a recommendations service outage.
**Answers.** 1) Closed, open, half-open. 2) Limit concurrency per dependency. 3) No, they are caller mistakes. Exercise: show popular items from cache.

## 17. Further reading
- Microsoft Learn: Circuit Breaker pattern (verify). 
- Dapr docs: Resiliency (docs.dapr.io, verify).

## 18. Gaps identified and filled
**[From source]** Card 4/10 and diagram typo corrected. **[Added]** Layer order, Dapr sample, fallback guidance.
