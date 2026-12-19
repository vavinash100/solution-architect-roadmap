# 11 Well-Architected Framework and disaster recovery

> Information reflects December 2026. **[Added]** topic. Builds on [System Design 16](../05%20System%20Design%20Concepts/16-Circuit-Breakers-Resilience-and-Disaster-Recovery.md). Every document in this roadmap uses the five pillars below.

## 1. Title and learning goals
- Apply the five Well-Architected pillars to a design review.
- Define RPO, RTO and choose a DR strategy.
- Run a game day.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[01 Fundamentals](01-Cloud-Fundamentals-and-Shared-Responsibility.md).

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

![Animated diagram: 6. How it works](../images/01-11-1.svg)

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-11-2.svg)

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
Pillar; RPO; RTO; BCP; failover; failback; warm standby; pilot light; game day; SLA; composite SLA.

## 16. Self-check questions and an exercise
1. RPO vs RTO?
2. When active-active?
3. Why game days?
**Exercise.** Choose a DR strategy for a payroll system run monthly.
**Answers.** 1) Data loss vs downtime. 2) Near-zero RTO needed and budget allows. 3) Prove recovery works. Exercise: backup/restore or pilot light, since downtime tolerance is hours.

## 17. Further reading
- Microsoft Learn: Azure Well-Architected Framework (learn.microsoft.com/azure/well-architected, verify); AWS and Google equivalents.

## 18. Gaps identified and filled
**[Added]** Whole document.
