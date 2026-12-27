# 08 Circuit breaker and bulkheads

**Step 86 of 219** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Stop cascading failure between services.
- Configure thresholds, cool-down and fallbacks.
- Combine breaker, timeout, retry and bulkhead in the right order.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Resilience](../03%20System%20Design/14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md), [Retries](../03%20System%20Design/12-Idempotency-and-Retries.md).

## 4. Why
When Payments is slow, Orders threads pile up waiting, and then Orders fails too. A "failing fast" service gives users clearer behaviour and lets the dependency recover.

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

![Animated diagram: 6. How it works](../images/06-08-1.svg)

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
| Mesh | Istio outlier detection, Dapr resiliency | VPC Lattice, Envoy on EKS | Cloud Service Mesh | Envoy, Linkerd |
| Gateway-level | APIM `retry`/backend circuit breaker policy | API Gateway timeouts | Apigee | Kong |

## 9. How to use it (hands-on, Azure first)
1. .NET config as in step 38 (`AddStandardResilienceHandler`).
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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-08-2.svg)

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

### Worked failure walkthrough: Payments gets slow during a sale

**Setup.** Checkout (Orders service) calls Payments. Payments' database starts to slow down; calls go from 200 ms to 25 s. Nothing is "down", which is the dangerous case.

**Settings used in this example (illustrative, tune from your own data).** Timeout 2 s; at most 2 retries with jittered backoff, only for idempotent calls; breaker opens when 50% of at least 20 calls in a 30 s window fail or are slow; stays open 15 s; bulkhead of 20 concurrent Payments calls.

**What happens, step by step**
1. **t = 0 s.** Payments slows. Each Orders request waits for its 2 s timeout, then fails.
2. **t = 0–10 s.** Without protection, 200 requests per second would each hold a thread for 25 s, Orders runs out of threads, and *Orders* stops answering even for browsing. With protection, the **bulkhead** caps Payments calls at 20 at once, so the other threads still serve the catalogue.
3. **t = 10 s.** Failure ratio passes 50% over 20+ calls. The breaker **opens**. Calls now fail in microseconds instead of 2 s, and Payments receives no traffic, so it can recover.
4. **While open (15 s).** Orders runs the **fallback**. A payment *cannot be faked*, so the fallback is a business decision: accept the order as `PendingPayment`, store the charge command in a queue (with an idempotency key), and tell the customer "we will confirm by email". For a read call (for example "show recommendations") the fallback is a cached or default list.
5. **t = 25 s.** The breaker goes **half-open** and lets 1–3 probe calls through. If they succeed, it closes. If any fail, it re-opens for another 15 s.
6. **Recovery.** Payments recovers; the queued charges are processed with their idempotency keys, so a charge that had actually succeeded before the timeout is not applied twice. Orders moves `PendingPayment` orders to `Paid` or sends "payment failed, please retry".

![Animated diagram: Animated diagram: breaker states during the incident](../images/06-08-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : failure ratio over 50 percent in window
    Open --> HalfOpen : after 15 s cool-down
    HalfOpen --> Closed : probe calls succeed
    HalfOpen --> Open : a probe fails
    Closed : Closed - calls pass, failures counted
    Open : Open - fail fast, run fallback
    HalfOpen : Half-open - few probe calls
```

</details>

**.NET sketch (verify package version).**
```csharp
builder.Services.AddHttpClient<PaymentsClient>(c => c.BaseAddress = new("https://payments.internal"))
    .AddStandardResilienceHandler(o =>
    {
        o.AttemptTimeout.Timeout = TimeSpan.FromSeconds(2);
        o.Retry.MaxRetryAttempts = 2;                 // only safe because charge has an idempotency key
        o.CircuitBreaker.FailureRatio = 0.5;
        o.CircuitBreaker.MinimumThroughput = 20;
        o.CircuitBreaker.SamplingDuration = TimeSpan.FromSeconds(30);
        o.CircuitBreaker.BreakDuration = TimeSpan.FromSeconds(15);
    });
// in the caller: catch BrokenCircuitException / TimeoutRejectedException and run the business fallback
```

**Failure table: what to do**

| Situation | Symptom | Right response | Wrong response |
|---|---|---|---|
| Dependency slow, not failing | Threads pile up, latency rises | Timeout plus slow-call ratio in the breaker; bulkhead | Raise the timeout |
| Breaker flaps open and closed every few seconds | Alert noise, uneven user experience | Raise minimum throughput, lengthen break, use a longer sampling window | Remove the breaker |
| Fallback cannot be correct (money, stock) | Users see errors | Accept and queue the work, show a pending state, reconcile later | Return fake success |
| Retries multiply load | Dependency never recovers | Retry only idempotent calls, jitter, retry budget, retries in **one** layer only | Retry in client, SDK and gateway |
| One tenant's bad calls open the breaker for all | Healthy tenants blocked | Breaker per dependency *and* partition (tenant or region) where it matters | One global breaker |
| 4xx errors counted as failures | Breaker opens on bad input | Count only 5xx, timeouts and network errors | Count everything |
| Breaker open for a long time | Pending orders grow | Alert on open state; run the manual runbook: check Payments health, drain the queue after recovery | Wait and hope |

**Test it (chaos exercise).** In staging, make Payments return 500 for 60 s. Expected: Orders p95 latency stays flat, a breaker-open metric fires, orders become `PendingPayment`, and after Payments is restored they all settle with no double charge.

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
- **Circuit breaker:** stops calling a service that keeps failing.
- **Half-open:** the state in which a circuit breaker lets a test call through.
- **Bulkhead:** separate resources for each part, so that one failure cannot sink everything.
- **Fallback:** a simpler answer when the real one is not available.
- **Timeout:** how long to wait before giving up.
- **Outlier detection:** removing an instance that fails more often than the others.

## 16. Self-check questions and an exercise
1. Which states does a breaker have?
2. Why combine with a bulkhead?
3. Should 400 errors trip it?
**Exercise.** Design a fallback for a recommendations service outage.
**Answers.** 1) Closed, open, half-open. 2) Limit concurrency per dependency. 3) No, they are caller mistakes. Exercise: show popular items from cache.

## 17. Further reading
- Microsoft Learn: [Circuit Breaker pattern](https://learn.microsoft.com/azure/architecture/patterns/circuit-breaker) (verify). 
- Dapr docs: Resiliency ([docs.dapr.io](https://docs.dapr.io), verify).

## 18. Gaps identified and filled
**Also covered:** Layer order, Dapr sample, fallback guidance.

---
**Previous:** [Service discovery and load balancing](07-Service-Discovery-and-Load-Balancing.md) · **Next:** [Event-driven communication](09-Event-Driven-Communication.md) · [Learning path](../LEARNING-PATH.md)
