# 01 Cloud fundamentals and the shared responsibility model

**Step 1 of 204** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Explain IaaS, PaaS, SaaS and serverless, and who manages what.
- Describe regions, availability zones and the Azure resource hierarchy.
- Apply the shared responsibility model.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
None.

## 4. Why
Every later decision (networking, security, cost) depends on knowing what the provider does and what you must do. Most cloud incidents are customer-side misconfiguration.

## 5. What it is
**Plain language.** Renting computing from a provider instead of owning datacentres.
**Analogy.** Renting a flat (SaaS: furnished hotel room; PaaS: unfurnished flat with utilities; IaaS: plot with a building shell).
**Technical definition.** *IaaS* (VMs, networks), *PaaS* (managed runtimes/databases), *SaaS* (finished apps), *serverless* (event-driven, pay-per-use). *Region*: geographic area; *availability zone*: isolated datacentre within a region; *region pair*: paired regions for some recovery scenarios (check current docs).

## 6. How it works
Azure hierarchy: **Tenant (Entra ID) → Management groups → Subscriptions → Resource groups → Resources**.
Shared responsibility: the provider secures the physical layer and host; you always own identities, data, and configuration; the rest shifts with the service model.

| Layer | IaaS | PaaS | SaaS |
|---|---|---|---|
| Data, identities, access | You | You | You |
| Application | You | You | Provider |
| OS and patching | You | Provider | Provider |
| Physical datacentre | Provider | Provider | Provider |

![Animated diagram: 6. How it works](../images/01-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    T[Entra tenant] --> MG[Management groups] --> Sub[Subscriptions] --> RG[Resource groups] --> R[Resources]
    R --> Reg[Region] --> AZ[Availability zones]
```

</details>

## 7. Need and when to use it
Foundation for all work. Choose the highest-level service that meets requirements (SaaS > PaaS > IaaS) to reduce your operational duty.

## 8. Alternatives comparison
| Concept | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Account hierarchy | Tenant, management group, subscription | Organization, OU, account | Organization, folder, project | n/a |
| Zones | Availability zones | Availability zones | Zones | n/a |
| Serverless | Functions, Container Apps | Lambda | Cloud Functions/Run | Knative |
| Free tier / learning | Azure free account (check current offer) | AWS Free Tier | GCP free tier | local emulators |

## 9. How to use it (hands-on, Azure first)
```bash
az login
az account show
az group create -n rg-learn-weu -l westeurope
az group list -o table
az group delete -n rg-learn-weu --yes --no-wait   # clean up after practice
```
Tag resources: `--tags owner=<name> env=learn`. Set a budget alert before experimenting (see [Cost management and FinOps](../02%20Core%20Azure/08-Cost-Management-and-FinOps.md)).
- AWS: `aws sts get-caller-identity`. GCP: `gcloud config list`.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Prod[Prod subscription] --> RG1[rg-app-prod-weu]
    NonProd[Non-prod subscription] --> RG2[rg-app-dev-weu]
```

</details>
Separate production and non-production subscriptions for blast-radius and cost clarity.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Zones and regions are the building blocks. |
| Security | Shared responsibility decides your controls. |
| Cost | PaaS shifts effort, not always price. |
| Operations | Hierarchy enables governance. |
| Performance | Region choice affects latency. |

## 12. Security, governance and cost
Protect the root of the tenant (MFA, break-glass accounts); use RBAC at the right scope; delete practice resources.

## 13. Common pitfalls and anti-patterns
- Assuming "the cloud is secure by default".
- One subscription for everything.
- Leaving practice resources running.
- Choosing IaaS by habit.

## 14. Solution Architect decision lens
**Trade-offs:** control vs operational burden. **Ask:** Which regions (latency, residency)? Who operates it? **Checklist:** [ ] service model chosen [ ] regions chosen [ ] hierarchy designed [ ] responsibility matrix.

## 15. Glossary
IaaS; PaaS; SaaS; serverless; region; availability zone; tenant; subscription; resource group; shared responsibility.

## 16. Self-check questions and an exercise
1. Who patches the OS in PaaS?
2. What do you always own?
3. What is a resource group?
**Exercise.** Draw the hierarchy for a company with prod and dev.
**Answers.** 1) The provider. 2) Data, identities, configuration. 3) A logical container for related resources. Exercise: tenant → management groups (prod, non-prod) → subscriptions → RGs.

## 17. Further reading
- Microsoft Learn: AZ-900 learning path (verify).
- Microsoft Learn: Shared responsibility in the cloud (verify).

## 18. Gaps identified and filled
**Also covered:** prerequisite for the Solution Architect path.

---
**Next:** [Git and collaboration workflows](02-Git-and-Collaboration-Workflows.md) · [Learning path](../LEARNING-PATH.md)
