# 19 Multi-region architecture: active-passive, active-active and failover

**Step 90 of 204** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 5 h


> Information reflects December 2026. Azure first. Service behaviour around regions changes: check the reliability guide for each service. No prices or limits are stated.

## 1. Title and learning goals
- Decide whether a second region is needed at all.
- Set recovery point (RPO) and recovery time (RTO) objectives.
- Choose active-passive or active-active.
- Handle data replication and write conflicts.
- Run and test a failover.

## 2. Level path
- **Novice:** sections 4 to 6 and 15. **Practitioner:** 7 to 9, 13 and 16. **Architect:** 10 to 14.

## 3. Prerequisites
[Well-Architected and disaster recovery](11-Well-Architected-Framework-and-Disaster-Recovery.md) and [traffic management](13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md).

## 4. Why
Availability zones protect against a datacentre failing inside a region. They do not protect against a whole region or a region-wide service problem, and they do not put your application near users on another continent. A second region can do both, at the price of money and complexity.

## 5. What it is
**Plain language.** Running, or being ready to run, your system in two places far apart.

| Strategy | Second region holds | Recovery | Relative cost |
|---|---|---|---|
| Backup and restore | Copies of data only | Hours or more | Lowest |
| Pilot light | Data replicating, little compute | Tens of minutes to hours | Low |
| Warm standby | A small working copy | Minutes | Medium |
| Active-passive (hot) | Full copy, idle | Minutes | High |
| Active-active | Full copy, serving users | Seconds to minutes | Highest |

The times are typical shapes, not promises. Yours come from a timed drill.

## 6. How it works
![RPO and RTO: what you lose and how long you are down](../images/01-19-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    l["Last copied write"]
    f["Disaster"]
    d["Detect and decide"]
    r["Service restored"]
    l -->|"1 RPO"| f
    f -->|"2"| d
    d -->|"3 RTO"| r
```

</details>

![Active-passive: one region serves, one waits](../images/01-19-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    u["Users"]
    fd["Front Door"]
    a["Region A: live"]
    b["Region B: standby"]
    da["Database primary"]
    db["Database replica"]
    u -->|"1"| fd
    fd -->|"2"| a
    a -->|"3"| da
    da -.->|"4"| db
    fd -.->|"5 probe fails"| a
    fd -->|"6 failover"| b
```

</details>

![Active-active: both regions serve](../images/01-19-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    u1["Users, Europe"]
    u2["Users, Asia"]
    fd["Front Door"]
    a["Region A"]
    b["Region B"]
    da["Data copy A"]
    db["Data copy B"]
    u1 -->|"1"| fd
    u2 -->|"2"| fd
    fd -->|"3"| a
    fd -->|"4"| b
    a -->|"5 write"| da
    b -->|"6 write"| db
    da -.->|"7 sync"| db
```

</details>

### Data is the hard part
| Store | Multi-region behaviour | Watch for |
|---|---|---|
| Azure SQL | Failover groups replicate asynchronously to a secondary; one writable primary | A forced failover can lose recent writes; use the group listener name |
| Cosmos DB | Several read regions; [multi-region writes](https://learn.microsoft.com/en-us/azure/cosmos-db/multi-region-writes) optional | Conflicts: [last write wins by default, or a custom policy](https://learn.microsoft.com/en-us/azure/well-architected/mission-critical/mission-critical-data-platform); strong consistency is not available with multi-region writes |
| Storage | Geo-redundant options replicate asynchronously | Failover behaviour differs by redundancy option |
| Key Vault, Container Registry, App Configuration | Replication options differ | Check each: do not assume |
| Queues (Service Bus) | Geo-disaster recovery or geo-replication by tier | Know whether messages, or only metadata, are copied |

**Conflict rules.** Decide per type of data. Give each record a home region where you can. Make events append-only. For money and stock, keep a single writer. Make every handler [idempotent](../05%20System%20Design%20Concepts/14-Idempotency-and-Retries.md), because failover causes repeats.

## 7. Need and when to use it
| Use multi-region when | Stay in one zone-redundant region when |
|---|---|
| The business cannot accept a region-long outage | A few hours of rare downtime is acceptable |
| A regulator or contract requires a second location | The team cannot operate and test two regions |
| Users are far apart and latency matters | Data must stay in one region and no permitted second exists |

Work out the cost of an hour of downtime and compare it with the cost of running and testing the design.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Global HTTP routing | Front Door | CloudFront with Route 53 or Global Accelerator | Global external Application Load Balancer | Cloudflare |
| DNS routing | Traffic Manager | Route 53 | Cloud DNS routing policies | NS1 |
| Multi-region writes database | Cosmos DB | DynamoDB global tables | Spanner | CockroachDB, YugabyteDB |
| Relational replica | SQL failover groups | Aurora Global Database | Cloud SQL cross-region replicas | PostgreSQL replication |
| Fault testing | Chaos Studio | Fault Injection Service | Verify current options | Chaos Mesh |

Front Door probes backends and moves traffic without waiting for DNS caches to expire. Traffic Manager [only answers DNS queries](https://learn.microsoft.com/en-us/azure/networking/design-guide/multi-region), so clients keep the old address until it expires, but it works for any protocol.

## 9. How to use it (hands-on, Azure first)
1. Define the whole region as code, so the second region is a parameter.
```bicep
param regions array = ['westeurope', 'northeurope']
module stamp 'stamp.bicep' = [for (region, i) in regions: {
  name: 'stamp-${region}'
  params: { location: region, priority: i + 1 }
}]
```
2. Create a SQL failover group (the secondary server must already exist).
```bash
az sql failover-group create --name <fog-name> --resource-group <rg> \
  --server <primary-server> --partner-server <secondary-server> \
  --add-db <database> --failover-policy Manual
```
3. Point the application at the listener, `<fog-name>.database.windows.net`, not at a server.
4. Add both regions as Front Door origins with priority 1 and 2 and a health probe on an endpoint that checks real dependencies.
5. Run a drill and time each step.
```bash
az sql failover-group set-primary --name <fog-name> \
  --resource-group <rg> --server <secondary-server>
```
These commands are sketches that have not been run here: check them against current documentation and try them outside production first.

## 10. Architecture patterns and a reference scenario
**Patterns:** deployment stamps (one complete copy per region); home region per tenant; read local, write global; queue and replay.

**Reference scenario.** A booking system needs recovery within 30 minutes and accepts a few seconds of lost writes. Front Door sends users to West Europe. North Europe runs a smaller warm copy. SQL uses a failover group with manual policy, so a person decides. Images use geo-redundant storage. The pipeline deploys both regions every release, so they never drift.

### Failure walkthrough: the primary region fails
![Failure drill: losing a region](../images/01-19-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    m["Alert: health model"]
    i["Incident lead"]
    d["1 Promote data"]
    a["2 Scale up app"]
    t["3 Shift traffic"]
    v["4 Verify"]
    m -->|"1"| i
    i -->|"2 declare"| d
    d -->|"3"| a
    a -->|"4"| t
    t -->|"5"| v
```

</details>

| Step | What happens | What to do |
|---|---|---|
| Detect | Probes and alerts fail for many services at once | Check Azure Service Health and your own health model |
| Decide | Failover may lose data and is hard to reverse | A named person decides, against agreed criteria |
| Fail over | Promote data, scale compute, move traffic | Follow the written order |
| Verify | Things look up but a dependency is still in the old region | Test sign-in, checkout and background jobs |
| Fail back | Old region returns with older data | Re-seed from the new primary; reconcile lost writes; choose a quiet time |

## 11. Well-Architected view
| Pillar | Effect of a second region |
|---|---|
| Reliability | Higher, only if failover is tested |
| Security | Two places to patch, monitor and give keys to |
| Cost Optimization | Extra compute, data copies and transfer; size standby to need |
| Operational Excellence | Deploy both together; rehearse |
| Performance Efficiency | Users served nearby; cross-region calls are slow |

## 12. Security, governance and cost
- Check data residency before choosing the second region.
- Replicate secrets and keys, and confirm the standby identity has the same access.
- Keep policy and monitoring identical through code.
- Paired regions are one option; some services let you choose any region. Check capacity and feature availability in the region you pick.

## 13. Common pitfalls and anti-patterns
- **A standby never tested.**
- **Hidden single-region dependencies:** identity, DNS, a key vault, a third-party API, the build system.
- **Automatic database failover on a brief blip,** then data to reconcile.
- **Health probe that only returns OK.** Traffic stays on a broken region.
- **No capacity in the second region** when everyone fails over at once.
- **Active-active without a conflict rule.**
- **No failback plan.**

## 14. Solution Architect decision lens
**Trade-off:** less downtime and data loss against cost, complexity and consistency.

**Ask:** What are RPO and RTO per capability, and who agreed them? Who may declare failover? Which dependencies exist in only one place? When was the last drill?

**Checklist:** [ ] objectives agreed [ ] strategy matches them [ ] data rule per store [ ] both regions from code [ ] runbook [ ] drill timed [ ] failback written.

## 15. Glossary
- **RPO:** how much recent data you may lose, measured in time.
- **RTO:** how long you may be down.
- **Availability zone:** separate datacentres within a region.
- **Failover / failback:** move to the second region / move back.
- **Stamp:** a complete repeatable copy of the system.
- **Asynchronous replication:** the copy lags behind the original.

## 16. Self-check questions and an exercise
1. Do availability zones protect against a region failure?
2. Why can a failover lose data?
3. What is the main extra problem in active-active?
4. Why time a drill?

**Exercise.** An internal tool may be down for a working day and lose up to an hour of data. Choose a strategy.

**Answers.** 1) No. 2) Asynchronous replication: recent writes may not have arrived. 3) Concurrent writes that conflict. 4) To learn the real RTO, including human steps. Exercise: backup and restore, or pilot light, with zone redundancy in one region, infrastructure as code and a tested restore. Active-active would be waste.

## 17. Further reading
- [Azure services that support multiple regions](https://learn.microsoft.com/en-us/azure/reliability/regions-multiregion-support)
- [Designing for redundancy (Well-Architected)](https://learn.microsoft.com/en-us/azure/well-architected/reliability/highly-available-multi-region-design)
- [Reliability in Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/reliability/reliability-cosmos-db)

## 18. Gaps identified and filled
**Also covered:** Disaster recovery was covered briefly in several places; this brings multi-region design together.

---
**Stage 6 checkpoint.** Design an order flow with a queue, an outbox and a compensation step, and show the message that arrives twice.

**Previous:** [Microservices on App Service: Application Gateway, Front Door, APIM and service-to-service auth](../08%20Microservices/09-Microservices-on-App-Service-Gateway-APIM-and-Service-to-Service-Auth.md) · **Next:** [Kubernetes architecture, pods and workload controllers](../09%20Containers%20and%20Kubernetes/02-Kubernetes-Architecture-Pods-and-Workload-Controllers.md) · [Learning path](../LEARNING-PATH.md)
