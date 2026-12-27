# 01 Azure landing zones and governance

**Step 12 of 204** · [Stage 2: Core Azure](../LEARNING-PATH.md#stage-2-core-azure) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Explain a landing zone and the platform vs application split.
- Use management groups, Azure Policy and RBAC for guardrails.
- Plan subscriptions for growth.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Fundamentals](../01%20Start%20Here/01-Cloud-Fundamentals-and-Shared-Responsibility.md).

## 4. Why
Without guardrails each team invents its own network, security and naming, producing sprawl, cost surprises and audit failures. A landing zone is the "city planning" done once.

## 5. What it is
**Plain language.** A pre-built, governed foundation in which workloads are placed.
**Technical definition.** An environment with management group hierarchy, subscriptions (platform: connectivity, identity, management; landing zones: online/corp workloads), policy, RBAC, hub networking and logging, aligned to the Cloud Adoption Framework.

## 6. How it works
1. Management groups: root → Platform (connectivity, identity, management) and Landing zones (corp, online), plus Sandbox and Decommissioned.
2. Azure Policy assigned at management groups (allowed regions, required tags, deny public IPs, require diagnostics).
3. RBAC with groups, least privilege, PIM for elevation.
4. Subscription vending: automated creation of new subscriptions with baseline policy and network.
5. Central logging (Log Analytics) and security (Defender for Cloud).

![Animated diagram: 6. How it works](../images/02-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Root[Tenant root MG] --> Plat[Platform MG] & LZ[Landing zones MG] & Sand[Sandbox MG]
    Plat --> Conn[Connectivity sub: hub network] & Ident[Identity sub] & Mgmt[Management sub: logs]
    LZ --> Corp[Corp MG: private apps] & Online[Online MG: internet apps]
```

</details>

## 7. Need and when to use it
Use from the second workload onward or for any regulated organisation. A small team can start with a simplified version.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Landing zone | Azure landing zone accelerators (Bicep/Terraform) | AWS Control Tower, Landing Zone Accelerator | Google Cloud setup / Cloud Foundation Toolkit | Terraform modules |
| Guardrails | Azure Policy | SCPs, Config | Organization Policy | OPA |
| Access | RBAC, PIM | IAM, Identity Center | IAM | n/a |

## 9. How to use it (hands-on, Azure first)
1. Create a management group: `az account management-group create --name mg-platform`.
2. Assign a built-in policy (allowed locations):
```bash
az policy assignment create --name allowed-locations --scope /providers/Microsoft.Management/managementGroups/mg-platform \
  --policy <builtin-allowed-locations-definition-id> --params '{"listOfAllowedLocations":{"value":["westeurope","northeurope"]}}'
```
3. Prefer deploying the Azure landing zone accelerator (verify current version and docs).
4. Enable Defender for Cloud and a central Log Analytics workspace.
- AWS: Control Tower. GCP: org policies.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/02-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Dev[App team] -->|request| Vend[Subscription vending pipeline] --> New[New sub: policies, network peering, logging, RBAC]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Standard network and DR patterns. |
| Security | Policy-enforced baselines. |
| Cost | Tags, budgets per subscription. |
| Operations | Central logging and automation. |
| Performance | Consistent regions. |

## 12. Security, governance and cost
Break-glass accounts, PIM, policy exemptions with expiry and owner, cost allocation by tag/subscription.

## 13. Common pitfalls and anti-patterns
- Policies applied in "deny" without a trial in audit mode.
- Everyone owner of the subscription.
- Landing zone built once and never updated.
- Over-complex hierarchy.

## 14. Solution Architect decision lens
**Trade-offs:** autonomy vs control. **Ask:** Regulatory constraints? Teams and ownership? Connectivity to on-premises? **Checklist:** [ ] hierarchy [ ] policies in audit then deny [ ] RBAC [ ] vending [ ] logging.

## 15. Glossary
Landing zone; management group; Azure Policy; initiative; RBAC; PIM; CAF; subscription vending.

## 16. Self-check questions and an exercise
1. Where assign org-wide policy?
2. Why audit mode first?
3. What does vending automate?
**Exercise.** Design management groups for a bank with dev, test, prod.
**Answers.** 1) Root or top management group. 2) See impact before blocking. 3) Consistent new subscriptions. Exercise: separate prod/non-prod landing zones with stricter policy on prod.

## 17. Further reading
- Microsoft Learn: Cloud Adoption Framework, Azure landing zones (verify).
- Azure Verified Modules (aka.ms/avm, verify).

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Status codes and errors](../01%20Start%20Here/11-Status-Codes-and-Errors.md) · **Next:** [Azure networking fundamentals](02-Azure-Networking-Fundamentals.md) · [Learning path](../LEARNING-PATH.md)
