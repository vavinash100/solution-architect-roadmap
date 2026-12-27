# 06 Infrastructure as Code: Bicep and Terraform

**Step 17 of 218** · [Stage 2: Core Azure](../LEARNING-PATH.md#stage-2-core-azure) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Explain declarative IaC and idempotence.
- Write a small Bicep and Terraform deployment.
- Choose between them.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Fundamentals](../01%20Start%20Here/01-Cloud-Fundamentals-and-Shared-Responsibility.md).

## 4. Why
Clicking in the portal cannot be reviewed, repeated or audited. IaC is the basis of landing zones, DR and secure pipelines.

## 5. What it is
**Plain language.** Describing infrastructure in files so it can be created the same way every time.
**Technical definition.** Declarative templates reconciled against the cloud. *Bicep* compiles to ARM templates (Azure only). *Terraform* uses providers and state (multi-cloud).

## 6. How it works
1. Write templates in Git.
2. Validate and preview (`what-if` / `terraform plan`).
3. Review in a pull request.
4. Apply via pipeline using a workload identity.
5. State: Bicep relies on Azure itself; Terraform stores state (remote, locked, encrypted, e.g. Azure Storage backend).

![Animated diagram: 6. How it works](../images/02-06-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Git[Git PR] --> Plan[what-if / plan] --> Review[Review + policy checks] --> Apply[Apply via pipeline OIDC] --> Azure
    Apply --> State[(Terraform state, remote)]
```

</details>

## 7. Need and when to use it
Use always beyond experiments. Bicep for Azure-only teams; Terraform for multi-cloud or existing Terraform skills.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Native IaC | Bicep / ARM | CloudFormation, CDK | Infrastructure Manager (Terraform based), Config Connector | n/a |
| Multi-cloud | Terraform, OpenTofu | Terraform | Terraform | Pulumi (general languages) |
| Reusable modules | Azure Verified Modules (verify) | CDK constructs | Cloud Foundation Toolkit | Terraform registry |

## 9. How to use it (hands-on, Azure first)
Bicep:
```bicep
param location string = resourceGroup().location
param name string
resource st 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: name
  location: location
  sku: { name: 'Standard_ZRS' }
  kind: 'StorageV2'
  properties: { minimumTlsVersion: 'TLS1_2', allowBlobPublicAccess: false }
}
```
```bash
az deployment group what-if -g rg-app -f main.bicep -p name=<uniquename>
az deployment group create -g rg-app -f main.bicep -p name=<uniquename>
```
Terraform (sketch): `provider "azurerm" { features {} }`, a `azurerm_storage_account` resource, then `terraform init && terraform plan && terraform apply`. API versions shown are examples (verify latest).

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/02-06-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Mod[Shared modules repo] --> Env1[dev stack] & Env2[prod stack]
    Env2 --> Gate[Approval + what-if review]
```

</details>

### Worked failure walkthroughs: when infrastructure as code goes wrong

**Scenario 1: someone changed a resource by hand (drift).**
1. The IaC says a storage account allows only private access. During an incident an engineer enables public access in the portal to "test something" and forgets.
2. The next pipeline run shows a **plan** that wants to change the setting back, or a scheduled drift check (`what-if` for Bicep, `terraform plan` for Terraform) reports a difference.
3. **What to do:** decide which side is right. If the manual change was a mistake, re-apply the code. If it was needed, put the change into the code through a pull request, then apply. Prevent repeats with Azure Policy (deny public access) and by limiting who can change production in the portal.

**Scenario 2: the apply fails halfway.** A deployment creates a virtual network, a subnet and a private endpoint, and fails on the third step because the subnet name is wrong.
- **Bicep/ARM:** deployments are declarative and incremental: fix the template and **run it again**; resources already created are left as they are. Use the deployment's error details to see which resource failed.
- **Terraform:** state records what was created. Fix the code and run `apply` again; Terraform only creates what is missing. Do not delete the state to "start over": that orphans real resources.
- Lesson: always run plan or what-if first and review it; keep changes small so a failure is easy to understand.

**Scenario 3: the Terraform state is locked or lost.**
- *Locked* (a pipeline crashed while holding the lock on the remote state): confirm nobody else is running, then use the backend's unlock command. Never force an unlock while another run may be active.
- *Lost or corrupted:* restore from the state storage's versioning or soft delete (enable both on the storage container from the start). As a last resort, rebuild with `terraform import`, which is slow, so avoid getting there.

**Scenario 4: a secret leaked into code or state.** State files can contain secret values. Store state in a private, encrypted backend with tight access; keep secrets in Key Vault and reference them; if one leaked, **rotate it first**, then clean up.

**Scenario 5: a change would destroy a database.** The plan shows `-/+ destroy and then create replacement` for a production database because a property forces replacement. Stop. Use lifecycle protections (`prevent_destroy` in Terraform, resource locks in Azure), and plan a migration instead.

![Animated diagram: Animated diagram: safe infrastructure change flow](../images/02-06-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    PR["Pull request with IaC change"] --> V["Validate and lint"]
    V --> P["Plan or what-if"]
    P --> R{"Review: any destroy or replace?"}
    R -->|"yes"| S["Stop, redesign, take backup"]
    R -->|"no"| A["Apply to test, then production"]
    A --> D["Scheduled drift check"]
    D -->|"drift found"| F["Fix code or revert change"]
```

</details>

| Failure | Signal | Action |
|---|---|---|
| Drift | Plan shows unexpected diff | Decide source of truth, fix through a pull request |
| Partial apply | Deployment error on one resource | Fix and re-run, do not delete state |
| State locked | "Error acquiring the state lock" | Verify no run is active, then unlock |
| State lost | Plan wants to create everything | Restore from versioned storage, else import |
| Secret in state | Scanner alert | Rotate, restrict state access |
| Destructive plan | `destroy` in plan output | Stop, add locks, plan a migration |

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Repeatable rebuilds support DR. |
| Security | Reviewed, policy-checked changes. |
| Cost | Tags and budgets in code. |
| Operations | Drift detection. |
| Performance | Consistent sizing. |

## 12. Security, governance and cost
No secrets in templates; use Key Vault references; protect state; scan IaC (e.g. Checkov, Trivy, verify) in pipeline.

## 13. Common pitfalls and anti-patterns
- Portal changes causing drift.
- One giant state file.
- Local state.
- Secrets in parameters files.

## 14. Solution Architect decision lens
**Trade-offs:** native depth vs multi-cloud. **Ask:** Team skills? Multi-cloud plans? **Checklist:** [ ] modules [ ] remote state [ ] preview in PR [ ] policy scan [ ] OIDC identity.

## 15. Glossary
- **IaC:** infrastructure as code: describing cloud resources in files kept in Git.
- **Declarative:** you describe the result you want, and the tool finds the steps.
- **Idempotent:** doing it again leaves the same result as doing it once.
- **Drift:** a difference between the real environment and its definition in code.
- **State:** Terraform's record of what it has created.
- **Module:** a reusable building block of code.
- **What-if:** a preview of the changes a deployment would make.
- **Provider:** the plug-in that lets a tool talk to one platform.

## 16. Self-check questions and an exercise
1. What does `what-if` do?
2. Why remote state?
3. Bicep vs Terraform?
**Exercise.** Deploy a storage account with Bicep and tear down.
**Answers.** 1) Previews changes. 2) Sharing, locking, durability. 3) Azure-native vs multi-cloud. Exercise: use commands above, delete the resource group.

## 17. Further reading
- Microsoft Learn: [Bicep documentation](https://learn.microsoft.com/azure/azure-resource-manager/bicep/); [Terraform AzureRM docs](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs) (verify).

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Storage and data services](05-Storage-and-Data-Services-Choices.md) · **Next:** [CI/CD and deployment strategies](07-CI-CD-and-Deployment-Strategies.md) · [Learning path](../LEARNING-PATH.md)
