# 07 Infrastructure as Code: Bicep and Terraform

> Information reflects December 2026. **[Added]** topic. Azure first.

## 1. Title and learning goals
- Explain declarative IaC and idempotence.
- Write a small Bicep and Terraform deployment.
- Choose between them.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[01 Fundamentals](01-Cloud-Fundamentals-and-Shared-Responsibility.md).

## 4. Why
Clicking in the portal cannot be reviewed, repeated or audited. **[Added]** IaC is the basis of landing zones, DR and secure pipelines.

## 5. What it is
**Plain language.** Describing infrastructure in files so it can be created the same way every time.
**Technical definition.** Declarative templates reconciled against the cloud. *Bicep* compiles to ARM templates (Azure only). *Terraform* uses providers and state (multi-cloud).

## 6. How it works
1. Write templates in Git.
2. Validate and preview (`what-if` / `terraform plan`).
3. Review in a pull request.
4. Apply via pipeline using a workload identity.
5. State: Bicep relies on Azure itself; Terraform stores state (remote, locked, encrypted, e.g. Azure Storage backend).

![Animated diagram: 6. How it works](../images/01-07-1.svg)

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
| Native IaC | Bicep / ARM | CloudFormation, CDK | Deployment Manager (check status), Config Connector | n/a |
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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-07-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Mod[Shared modules repo] --> Env1[dev stack] & Env2[prod stack]
    Env2 --> Gate[Approval + what-if review]
```

</details>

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
IaC; declarative; idempotent; drift; state; module; what-if; provider.

## 16. Self-check questions and an exercise
1. What does `what-if` do?
2. Why remote state?
3. Bicep vs Terraform?
**Exercise.** Deploy a storage account with Bicep and tear down.
**Answers.** 1) Previews changes. 2) Sharing, locking, durability. 3) Azure-native vs multi-cloud. Exercise: use commands above, delete the resource group.

## 17. Further reading
- Microsoft Learn: Bicep documentation; Terraform AzureRM docs (verify).

## 18. Gaps identified and filled
**[Added]** Whole document.
