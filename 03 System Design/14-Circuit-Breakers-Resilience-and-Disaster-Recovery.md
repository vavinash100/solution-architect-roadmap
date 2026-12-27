# 14 Circuit breakers, resilience and disaster recovery

**Step 38 of 219** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Apply timeouts, circuit breakers, bulkheads and fallbacks.
- Define RTO and RPO and choose a DR strategy to match.
- Plan failure testing and recovery drills.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Replication](08-Replication-CAP-and-Eventual-Consistency.md), [Idempotency and retries](12-Idempotency-and-Retries.md).

## 4. Why
Every dependency fails eventually. A slow dependency is worse than a dead one because it ties up threads and cascades failure upstream. Backups that were never restored are hopes, not plans.

## 5. What it is
**Plain language.** Resilience is staying useful when parts fail. A circuit breaker stops calling something that is failing, like a fuse. Disaster recovery (DR) restores service after a major loss.
**Analogy.** A fuse trips to protect the house; a fire drill proves the exits work.
**Technical definition.** The *circuit breaker* has states closed → open (fail fast) → half-open (probe). *Bulkhead* isolates resource pools. *RTO* (recovery time objective) is the target time to restore; *RPO* (recovery point objective) is the maximum tolerable data loss.

## 6. How it works
**Breaker**
1. Closed: calls pass; failures are counted in a window.
2. Over the threshold → open: fail immediately (or return a fallback) for a cool-down.
3. Half-open: allow a few probes; success closes, failure re-opens.

**Resilience set:** timeout on every call; limited retries with jitter; breaker; bulkhead; fallback (cached or degraded response); health checks.

**DR strategies (cost vs speed):** backup and restore → pilot light → warm standby → active-active.

![Animated diagram: 6. How it works](../images/03-14-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failures > threshold
    Open --> HalfOpen: cool-down elapsed
    HalfOpen --> Closed: probes succeed
    HalfOpen --> Open: probe fails
```

</details>
*Open fails fast; half-open tests recovery.*

## 7. Need and when to use it
**Use** around every remote dependency, and DR planning for every production system tied to a business RTO/RPO.
**Do not** over-engineer active-active for a tool the business can lose for a day; do not mislabel a breaker as a load balancer (it is sometimes mislabelled "Circuit Balancer").

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Client resilience library | Microsoft.Extensions.Resilience / Polly | Resilience4j, SDK retries | same | Resilience4j, Hystrix (legacy) |
| Mesh-level breaking | Istio-based service mesh add-on for AKS, Dapr resiliency policies | ECS Service Connect, VPC Lattice, Istio | Cloud Service Mesh | Istio, Linkerd, Envoy |
| Backup | Azure Backup, SQL automated backups, Blob soft delete | AWS Backup | Backup and DR Service | Velero |
| Cross-region DR | Azure Site Recovery, failover groups, Front Door | Elastic Disaster Recovery, Route 53 ARC | Cloud DR, multi-region LB | custom |
| Chaos testing | Azure Chaos Studio | AWS Fault Injection Service | (use Litmus/Chaos Mesh) | Chaos Mesh, Litmus |

AWS ended support for App Mesh on 30 September 2026: use ECS Service Connect or VPC Lattice.

## 9. How to use it (hands-on, Azure first)
1. Add a breaker with the standard handler (.NET):
```csharp
services.AddHttpClient("inventory").AddStandardResilienceHandler(o => {
  o.CircuitBreaker.FailureRatio = 0.5; o.CircuitBreaker.MinimumThroughput = 20;
  o.CircuitBreaker.SamplingDuration = TimeSpan.FromSeconds(30);
  o.CircuitBreaker.BreakDuration = TimeSpan.FromSeconds(15);
  o.AttemptTimeout.Timeout = TimeSpan.FromSeconds(2); });
```
2. Set RTO/RPO with the business, then choose: RPO 1 hour/RTO 4 hours → geo-redundant backup; RPO minutes/RTO minutes → failover group + warm standby.
3. Verify a restore: restore the latest SQL backup to a new server monthly and run smoke tests.
4. Run a chaos experiment in Azure Chaos Studio (for example, block outbound to a dependency) and observe the breaker opening.
5. Alert on breaker-open count and failover events.
- AWS: AWS Backup plan and Fault Injection Service. GCP: Backup and DR plus manual failure drills.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-14-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    FD[Front Door: health probes] --> R1[Region 1 active]
    FD -.failover.-> R2[Region 2 warm standby]
    R1 --> SQL1[(SQL primary)]
    SQL1 -->|async geo-replication| SQL2[(SQL secondary)]
    R1 --> PAY[Payments API: breaker + timeout + fallback 'pay later']
```

</details>
*Warm standby with a degrade-gracefully path.*

### Worked failure walkthroughs: dependency failure and region failure

**Scenario 1: a dependency is slow (breaker plus fallback).** See the full timeline in [Circuit breaker and bulkheads](../06%20Integration%20and%20Microservices/08-Circuit-Breaker-and-Bulkheads.md). In short: timeout → bulkhead caps concurrency → breaker opens on failure ratio → fallback returns cached or queued results → half-open probes → recovery.

**Scenario 2: the whole region fails (disaster recovery).** The business requirement is RTO 30 minutes and RPO 5 minutes (recovery time objective: how long you can be down; recovery point objective: how much data you can lose).
1. **Detect.** Azure Service Health and your own synthetic probes show the primary region failing. Decision-maker declares a disaster (do not auto-fail-over on a blip).
2. **Traffic.** Azure Front Door or Traffic Manager health probes already stop sending users to the dead region; the secondary region serves them.
3. **Data.** Promote the database replica: Azure SQL *failover group* or Cosmos DB multi-region writes/automatic failover. Because replication is asynchronous, the last few seconds of writes may be lost: that is the RPO you accepted.
4. **Dependencies.** Confirm secrets (Key Vault in the secondary region), DNS, queues and identity work from the secondary.
5. **Verify** with a smoke test, then communicate status.
6. **Fail back** later in a planned window, after the primary is healthy and data is re-synchronised.

![Animated diagram: Animated diagram: region failover](../images/03-14-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U["Users"] --> FD["Front Door with health probes"]
    FD -->|"normal"| R1["Region 1 app"]
    FD -.->|"after failure"| R2["Region 2 app"]
    R1 --> DB1[("Primary database")]
    DB1 -.->|"async replication"| DB2[("Secondary database")]
    R2 -.->|"after promotion"| DB2
```

</details>

**Choosing a DR strategy**

| Strategy | Typical RTO | Cost | Use when |
|---|---|---|---|
| Backup and restore | Hours | Lowest | Internal tools, tolerable downtime |
| Pilot light (data replicated, compute off) | Tens of minutes to hours | Low | Moderate criticality |
| Warm standby (small copy running) | Minutes | Medium | Customer-facing apps |
| Active-active (both serve) | Near zero | Highest | Critical systems; needs data conflict design |

**Failure table**

| Failure | Detection | Action |
|---|---|---|
| Dependency slow | p95 latency, breaker metric | Breaker, fallback, scale the dependency |
| Zone failure | Platform health | Zone-redundant services keep running; check capacity |
| Region failure | Health probes, Service Health | Declare DR, promote replica, follow runbook |
| Bad deployment | Error rate after release | Roll back or swap slot; see [deployment strategies](../07%20Containers%20Delivery%20and%20DevSecOps/07-Deployment-Strategies-in-Depth-Rolling-Blue-Green-Canary-and-More.md) |
| Data corruption | Integrity checks, user reports | Point-in-time restore to a new database, validate, switch |

**Test it.** Run a game day twice a year: simulate regional failure in a non-production copy, time the real RTO, record RPO, fix the runbook. An untested DR plan is a hope, not a plan.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Core of the pillar: redundancy, failure isolation, tested recovery. |
| Security | DR environments need identical security; protect backups (immutability). |
| Cost optimization | Match DR tier to RTO/RPO value. |
| Operational excellence | Runbooks, drills, post-incident reviews. |
| Performance efficiency | Fail fast frees capacity. |

## 12. Security, governance and cost
- Immutable or soft-delete backups against ransomware; separate credentials.
- Region pairs and residency constraints for replicas.
- Cost: standby capacity and replication traffic scale with strategy. Check current pricing.

## 13. Common pitfalls and anti-patterns
- No timeout, so one slow call blocks everything.
- Breakers without fallbacks or alerts.
- Retry + breaker misordered, causing hidden storms.
- DR plan never exercised; restore never tested.
- Shared dependency (DNS, identity) forgotten in the DR design.

## 14. Solution Architect decision lens
**Trade-offs:** availability vs cost; fallback quality vs complexity; DR speed vs standby spend.
**Ask:** Cost of one hour of downtime? RTO/RPO per tier? Which dependencies are critical? Regulatory needs?
**Checklist:**
- [ ] Timeouts everywhere.
- [ ] Breakers on remote calls with alerts.
- [ ] RTO/RPO agreed and mapped to a strategy.
- [ ] Restore test and DR drill dated.
- [ ] Runbooks current.

## 15. Glossary
- **Circuit breaker:** fail-fast guard with closed/open/half-open states.
- **Bulkhead:** resource isolation. **Fallback:** degraded alternative.
- **RTO / RPO.**
- **Pilot light / warm standby / active-active.**
- **Chaos engineering:** deliberate failure experiments.
- **Blast radius:** scope of impact of a failure.

## 16. Self-check questions and an exercise
1. What happens in half-open state?
2. RPO of 5 minutes: which replication type?
3. Why is a slow dependency dangerous?
4. What proves a backup works?

**Exercise.** Choose a DR strategy for a ticketing site with RTO 30 min and RPO 5 min.

**Answers.** 1) A few probes test recovery. 2) Asynchronous geo-replication with low lag (or synchronous within zones); monitor lag. 3) It ties up resources and cascades. 4) A tested restore. Exercise: warm standby region, failover group, Front Door failover, quarterly drill.

## 17. Further reading
- In this roadmap: [Chaos engineering and fault injection](20-Chaos-Engineering-and-Fault-Injection.md) (step 44).
- Microsoft Learn: [Circuit Breaker pattern](https://learn.microsoft.com/azure/architecture/patterns/circuit-breaker); Reliability pillar (verify URLs).
- Microsoft Learn: [Azure Chaos Studio overview](https://learn.microsoft.com/azure/chaos-studio/chaos-studio-overview) (verify).
- Michael Nygard, *Release It!* (book).

## 18. Gaps identified and filled
**Also covered:** Strategy ladder, chaos, backup immutability, library config.
**Verify:** Chaos Studio fault names.

**See also:** [Production readiness: resilience, observability, configuration, secrets, feature flags](../05%20Building%20Applications/09-Resilience-Observability-and-Configuration-on-Azure.md) for the standard resilience handler in .NET.

---
**Previous:** [Workflows, sagas and outbox](13-Workflows-Sagas-and-Outbox.md) · **Next:** [Architectural patterns](15-Architectural-Patterns.md) · [Learning path](../LEARNING-PATH.md)
