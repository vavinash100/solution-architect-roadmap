# 10 Well-Architected Framework and disaster recovery

**Step 21 of 218** · [Stage 2: Core Azure](../LEARNING-PATH.md#stage-2-core-azure) · about 3 h


> Information reflects December 2026. Builds on [Circuit breakers, resilience, DR](../03%20System%20Design/14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md). Every document in this roadmap uses the five pillars below.

## 1. Title and learning goals
- Apply the five Well-Architected pillars to a design review.
- Define RPO, RTO and choose a DR strategy.
- Run a game day.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Fundamentals](../01%20Start%20Here/01-Cloud-Fundamentals-and-Shared-Responsibility.md).

## 4. Why
Frameworks give a shared checklist so reviews are consistent and trade-offs are explicit.

## 5. What it is
**Plain language.** A set of questions that stop you forgetting something important.
**Technical definition.** Azure Well-Architected Framework pillars: Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency. AWS has the same plus Sustainability; GCP's Architecture Framework has a similar set (verify current pillar list).
DR: *RPO* (acceptable data loss), *RTO* (acceptable downtime), *BCP* (business continuity plan).

## 6. How it works
DR strategies, from cheapest to fastest:
| Strategy | Description | RTO | Cost |
|---|---|---|---|
| Backup and restore | Restore in another region | hours–days | lowest |
| Pilot light | Minimal core running | tens of minutes–hours | low |
| Warm standby | Scaled-down copy | minutes | medium |
| Active-active | Both serve traffic | seconds–minutes | highest |

![Animated diagram: 6. How it works](../images/02-10-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Users --> FD[Front Door] --> R1[Region A: active]
    FD -.failover.-> R2[Region B: warm standby]
    DB1[(Primary DB)] -->|geo-replication| DB2[(Secondary DB)]
```

</details>

## 7. Need and when to use it
Review every significant design against the pillars; pick DR by business RTO/RPO, not by default.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Review tool | Azure Well-Architected Review, Advisor | AWS Well-Architected Tool | Architecture Framework | n/a |
| Backup/DR | Azure Backup, Site Recovery | AWS Backup, Elastic Disaster Recovery | Backup and DR | Veeam |
| Traffic failover | Front Door, Traffic Manager | Route 53, Global Accelerator | Cloud Load Balancing | n/a |
| Chaos testing | Azure Chaos Studio | Fault Injection Service | n/a (verify) | Chaos Mesh |

## 9. How to use it (hands-on, Azure first)
1. Run the Well-Architected Review for a workload (portal/assessment) and record findings as backlog items.
2. Define RPO/RTO per business function with stakeholders.
3. Enable zone redundancy; configure Azure Backup vault; test a restore.
4. Configure SQL failover group (verify syntax); Front Door health probes.
5. Run a game day using Chaos Studio or by disabling a dependency in staging.
- AWS: Backup + Route 53 failover. GCP: multi-region Cloud SQL replicas.

## 10. Architecture patterns and a reference scenario
Ticketing system: RTO 15 min, RPO 1 min → warm standby with geo-replicated database and traffic routing.
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/02-10-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph A[Region A]
      AppA[App] --> DBA[(SQL primary)]
    end
    subgraph B[Region B]
      AppB[App scaled down] --> DBB[(SQL secondary)]
    end
    DBA -->|async replication| DBB
```

</details>

### Worked failure walkthrough: a region outage and a bad release

**Scenario 1: the primary region becomes unavailable.** Targets agreed with the business: RTO 1 hour, RPO 15 minutes.
1. **Prepared in advance:** a warm standby in the paired or chosen secondary region, database replication, infrastructure defined as code (see [IaC](06-Infrastructure-as-Code-Bicep-and-Terraform.md)), a written runbook with named owners.
2. **Detect:** Azure Service Health alert plus failed synthetic probes. The incident lead declares disaster.
3. **Fail over:** promote the database replica; scale the standby to production size; make sure Front Door or Traffic Manager routes to it.
4. **Validate:** run a smoke test; check queues, secrets and identity in the new region.
5. **Communicate:** status page, internal channel.
6. **Afterwards:** fail back in a planned window; write a post-incident review; update the runbook.

**Scenario 2: a bad release raises errors.** Detect through alerts on error rate and latency after deployment → roll back (swap the slot back, or redeploy the previous version) → investigate in staging. Prevention: canary or blue-green deployment, health-gated rollout (see [CI/CD and deployment strategies](07-CI-CD-and-Deployment-Strategies.md)).

**Scenario 3: accidental deletion or data corruption.** Replication copies the mistake to the replica, so DR failover does not help. Use point-in-time restore or backups to a **new** resource, validate, then switch. Protect with resource locks, soft delete and purge protection, and immutable backups.

| Failure | RTO and RPO driver | Mitigation |
|---|---|---|
| Single VM or instance | Minutes | Scale sets, health probes |
| Datacentre (zone) | Minutes | Zone-redundant services |
| Region | Chosen strategy (backup, pilot light, warm, active-active) | Replication, failover runbook, game day |
| Human error or corruption | Restore time | Backups, soft delete, locks, change control |
| Bad deployment | Rollback time | Canary, slots, automated rollback |

![Animated diagram: Animated diagram: disaster decision flow](../images/02-10-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    A["Alert: users failing"] --> B{"Region platform issue?"}
    B -->|"yes"| C["Declare disaster"]
    B -->|"no, bad release"| R["Roll back release"]
    C --> D["Promote database replica"]
    D --> E["Route traffic to secondary"]
    E --> F["Smoke test"]
    F --> G["Communicate and monitor"]
    R --> G
```

</details>

**Practise:** schedule a game day, time each step, and record actual RTO and RPO against the targets.

## 11. Well-Architected view
| Pillar | Key questions |
|---|---|
| Reliability | Targets, redundancy, failure modes, recovery tested? |
| Security | Identity, network, data, detection? |
| Cost Optimization | Allocation, rightsizing, waste? |
| Operational Excellence | IaC, CI/CD, monitoring, runbooks? |
| Performance Efficiency | Scaling, caching, load tests? |

## 12. Security, governance and cost
DR copies need the same security; backups encrypted and immutable; DR cost approved by the business.

## 13. Common pitfalls and anti-patterns
- Stating "99.99%" without dependency maths.
- DR never tested.
- Treating frameworks as one-off audits.
- Same-region backups only.

## 14. Solution Architect decision lens
**Trade-offs:** cost vs RTO/RPO. **Ask:** What does an hour of downtime cost? Which functions are critical? **Checklist:** [ ] RPO/RTO agreed [ ] strategy [ ] tested restore [ ] failover runbook [ ] review scheduled.

## 15. Glossary
- **Pillar:** one of the five areas of the Well-Architected Framework.
- **RPO:** how much recent data you can afford to lose, measured in time.
- **RTO:** how long the service may be down.
- **BCP:** business continuity plan: how the organisation keeps working during a disaster.
- **Failover:** switching to the standby.
- **Failback:** returning to the original site after recovery.
- **Warm standby:** a smaller running copy, ready to be scaled up.
- **Pilot light:** only the core, such as data copies, is kept running elsewhere.
- **Game day:** a planned exercise in which you break something on purpose and practise the recovery.
- **SLA:** service level agreement: the provider's promise, with a credit if it is missed.
- **Composite SLA:** the combined availability of parts that depend on each other; always lower than each one.

## 16. Self-check questions and an exercise
1. RPO vs RTO?
2. When active-active?
3. Why game days?
**Exercise.** Choose a DR strategy for a payroll system run monthly.
**Answers.** 1) Data loss vs downtime. 2) Near-zero RTO needed and budget allows. 3) Prove recovery works. Exercise: backup/restore or pilot light, since downtime tolerance is hours.

## 17. Further reading
- Microsoft Learn: [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/) ([learn.microsoft.com/azure/well-architected](https://learn.microsoft.com/azure/well-architected), verify); AWS and Google equivalents.

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Sustainable architecture and cost data with FOCUS](09-Sustainable-Architecture-and-Cost-Data-with-FOCUS.md) · **Next:** [Architecture documentation and stakeholder skills](11-Architecture-Documentation-and-Stakeholder-Skills.md) · [Learning path](../LEARNING-PATH.md)
