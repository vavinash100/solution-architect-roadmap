# 09 Cloud migration and modernisation

**Step 121 of 218** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Apply the "6 Rs" to an application portfolio.
- Plan a migration in waves.
- Use Azure Migrate and related tools.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Cloud fundamentals and shared responsibility](../01%20Start%20Here/01-Cloud-Fundamentals-and-Shared-Responsibility.md), [Azure landing zones and governance](../02%20Core%20Azure/01-Azure-Landing-Zones-and-Governance.md), [Compute choices](../02%20Core%20Azure/04-Compute-Choices.md).

## 4. Why
Most real Solution Architect work is moving or modernising existing systems, which come with dependencies, licences and deadlines.

## 5. What it is
**Plain language.** Deciding, per application, whether to move it as is, tweak it, rebuild it, replace it or retire it.
**Technical definition.** Strategies: *Rehost* (lift and shift), *Replatform* (minor changes, e.g. database to managed service), *Refactor/Re-architect*, *Repurchase* (SaaS), *Retire*, *Retain*. (Some frameworks add *Relocate*.)

## 6. How it works
1. Discover: inventory servers, apps, dependencies, owners, data classification.
2. Assess: readiness, cost, risk, licences, performance baselines.
3. Decide strategy per app; group into waves by dependency and risk.
4. Prepare landing zone, connectivity, identity.
5. Migrate (replicate, test, cut over), with rollback plan.
6. Optimise after migration (rightsize, modernise, FinOps).

![Animated diagram: 6. How it works](../images/08-09-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Disc[Discover] --> Asm[Assess] --> Dec{Strategy}
    Dec --> Rehost & Replat[Replatform] & Refac[Refactor] & Retire & Retain
    Rehost & Replat & Refac --> Wave[Waves] --> Cut[Cutover] --> Opt[Optimise]
```

</details>

## 7. Need and when to use it
Rehost when deadlines dominate (datacentre exit); replatform for quick wins; refactor where business value justifies. **Avoid** refactoring everything first.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Discovery/assessment | Azure Migrate | Application Discovery Service, Migration Hub | Migration Center | Movere-like tools (verify) |
| Server migration | Azure Migrate, Site Recovery | Application Migration Service | Migrate to Virtual Machines | Veeam |
| Database migration | Azure Database Migration Service | DMS | Database Migration Service | native tools |
| Licence benefits | Azure Hybrid Benefit (check terms) | License Included/BYOL | BYOL | n/a |

## 9. How to use it (hands-on, Azure first)
1. Create an Azure Migrate project in the portal; deploy the appliance to discover servers.
2. Review dependency analysis and the assessment report (sizing, readiness).
3. Replicate a test VM; run a test migration into an isolated VNet; validate.
4. Plan cutover: freeze window, DNS TTL lowered in advance, rollback criteria.
5. After migration, enable monitoring and backup, then rightsize.
- AWS: Application Migration Service. GCP: Migrate to Virtual Machines.

## 10. Architecture patterns and a reference scenario
Strangler fig for a legacy monolith:
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-09-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Users --> Facade[API gateway / proxy]
    Facade -->|old routes| Mono[Legacy monolith]
    Facade -->|new routes| New[New services]
    Mono -.data sync.-> NewDB[(New DB)]
```

</details>

### Worked failure walkthroughs: a migration cutover

**Scenario.** Migrate an on-premises order system (web app plus SQL Server) to Azure over a weekend, using database replication and a DNS switch.

**Plan with failure points**
1. **Before cutover:** replicate the database to Azure (for example with Azure Database Migration Service or log shipping, verify the tool for your source), lower DNS time-to-live to a few minutes, freeze changes, take a backup, agree the **rollback deadline** (the point after which rolling back loses data).
2. **Cutover:** stop writes on-premises, let replication catch up to zero lag, promote the Azure database, point the app, switch DNS.
3. **Validate:** smoke tests, a few real orders, check integrations (payment gateway, email, file shares).
4. **Decision point:** go or no-go, using criteria written in advance.

**What can fail and what to do**

| Failure | When found | Action |
|---|---|---|
| Replication lag will not reach zero | During cutover | Extend the window or abort before switching writes |
| An integration still points to the old IP (firewall rule missing) | Validation | Fix the rule; if not fixable inside the window, roll back |
| Performance much worse in Azure (latency to an on-premises dependency) | Validation | Check chatty calls to the old data centre; add caching or move the dependency; roll back if business impact |
| Data mismatch (row counts, checksums differ) | Validation | Stop; compare, fix, or roll back |
| Problem found two days later | After rollback deadline | You cannot simply go back: fix forward, or replay changes from Azure to on-premises if you planned reverse replication |

**Rollback plan.** Keep the on-premises system intact and read-only for an agreed period. Before the rollback deadline: switch DNS back and re-enable writes on-premises. After it: roll forward. Rehearse the whole cutover in a test run and time each step.

![Animated diagram: Animated diagram: cutover with go or no-go](../images/08-09-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    A["Replicate database to Azure"] --> B["Freeze changes and stop writes"]
    B --> C["Replication lag is zero?"]
    C -->|"no"| X["Abort, keep on-premises live"]
    C -->|"yes"| D["Promote Azure database, switch DNS"]
    D --> E["Smoke tests and integration checks"]
    E --> F{"Go or no-go"}
    F -->|"go"| G["Keep old system read-only for agreed period"]
    F -->|"no-go before deadline"| H["Switch DNS back, re-enable on-premises writes"]
```

</details>

**Common migration failures**
- Underestimated dependencies: run dependency discovery and ask each owning team; do not trust old diagrams.
- Licences or hardware assumptions found late.
- Cutover attempted in one big step for a large estate: use waves, starting with low-risk systems.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Rollback plans, parallel run. |
| Security | Do not carry insecure legacy settings across. |
| Cost | Rehost may cost more until optimised; use assessments. |
| Operations | Update runbooks, monitoring. |
| Performance | Baseline before and after. |

## 12. Security, governance and cost
Data transfer security; licence compliance; migration identities removed after use; track cost during dual-running.

## 13. Common pitfalls and anti-patterns
- Moving without dependency mapping.
- Big-bang cutover.
- Forgetting licences, certificates, firewall rules.
- Never optimising after rehost.

## 14. Solution Architect decision lens
**Trade-offs:** speed vs modernisation value. **Ask:** What is the deadline driver? Which apps are critical? **Checklist:** [ ] inventory [ ] strategy per app [ ] waves [ ] rollback [ ] post-migration optimisation.

## 15. Glossary
- **Rehost:** move it as it is.
- **Replatform:** move it with small changes, such as a managed database.
- **Refactor:** change the code to use the cloud well.
- **Repurchase:** replace it with a finished product.
- **Retire:** switch it off.
- **Retain:** leave it where it is for now.
- **Wave:** a group of systems that move together.
- **Cutover:** the moment when users switch to the new system.
- **Strangler fig:** replacing an old system piece by piece until nothing is left of it.
- **Azure Migrate:** the Azure tools for finding, assessing and moving systems.

## 16. Self-check questions and an exercise
1. Which R for a datacentre-exit deadline?
2. What is a strangler fig?
3. Why lower DNS TTL?
**Exercise.** Classify five applications.
**Answers.** 1) Rehost. 2) Gradually replacing parts behind a facade. 3) Faster traffic switch at cutover. Exercise: justify each with value, risk and effort.

## 17. Further reading
- In this roadmap: [Azure VMware Solution](10-Azure-VMware-Solution.md) (step 122), [SAP on Azure](11-SAP-on-Azure.md) (step 123), [High-performance computing on Azure](12-High-Performance-Computing-on-Azure.md) (step 124).
- [Microsoft Cloud Adoption Framework: Migrate](https://learn.microsoft.com/azure/cloud-adoption-framework/migrate/) (verify); AWS "6 Rs" paper (verify).

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Hybrid, edge and IoT architecture](08-Hybrid-Edge-and-IoT-Architecture.md) · **Next:** [Azure VMware Solution](10-Azure-VMware-Solution.md) · [Learning path](../LEARNING-PATH.md)
