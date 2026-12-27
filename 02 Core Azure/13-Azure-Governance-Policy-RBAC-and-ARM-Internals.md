# 13 Azure governance in depth: management groups, Azure Policy, RBAC, and how Resource Manager actually works

**Step 24 of 219** · [Stage 2: Core Azure](../LEARNING-PATH.md#stage-2-core-azure) · about 5 h


> Information reflects December 2026. Written from the Azure Resource Manager, Azure Policy and RBAC models, which are stable; policy aliases, built-in definitions, preview features and portal names change and are marked "verify". No prices or limits are stated. Deepens [Landing zones and governance](01-Azure-Landing-Zones-and-Governance.md).

## 1. Title and learning goals
- Explain the Azure Resource Manager model: scopes, resource providers, declarative deployment and idempotency.
- Design an Azure RBAC model with custom roles, and know where RBAC ends and Entra ID roles begin.
- Write and roll out Azure Policy safely, including initiatives, exemptions and remediation, and connect it to a landing-zone design.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Landing zones and governance](01-Azure-Landing-Zones-and-Governance.md) and [Infrastructure as code](06-Infrastructure-as-Code-Bicep-and-Terraform.md).

## 4. Why
Governance is what stops an Azure estate becoming an unmanageable sprawl, and it is the part of the architect's job that scales: a policy written once applies to every future subscription. It is also where architects are most often vague. Knowing the ARM model precisely is what lets you reason about scope, inheritance and why a deployment behaved the way it did.

## 5. What it is
**Council analogy (novice).** *Management groups* are the national, regional and local tiers of government. *Subscriptions* are towns, *resource groups* are streets, *resources* are houses. *Azure Policy* is planning law: it applies downward and you cannot build something it forbids. *RBAC* is who holds the keys to which building. The two are different questions: policy says what may exist, RBAC says who may touch it.

**The scope hierarchy.**
| Scope | What it is | What you attach here |
|---|---|---|
| Tenant root management group | The top of the tree, one per Entra ID tenant | Organisation-wide policy that must never be bypassed |
| Management group | A grouping of subscriptions, up to six levels deep below the root (verify) | Policy, RBAC, cost views |
| Subscription | A billing and quota boundary, and the usual unit of isolation | Policy, RBAC, budgets, quotas |
| Resource group | A lifecycle container inside one subscription and one region for its metadata | Policy, RBAC, locks, deployment |
| Resource | The individual service instance | RBAC, locks, tags |

RBAC and Policy both **inherit downward** and cannot be broken by a child scope. An RBAC assignment at a management group applies to every resource beneath it, which is why over-assigning at the top is the most common governance mistake.

**Azure Resource Manager (ARM).** Every create, read, update and delete in Azure goes through ARM, which authenticates the caller, authorises against RBAC, evaluates Policy, and hands the request to the **resource provider** that owns the resource type (for example `Microsoft.Storage`, `Microsoft.Compute`). Providers must be registered in a subscription before their types can be used, which is a classic first-deployment failure. Deployments are **declarative** and **idempotent**: you describe the desired state and resubmitting the same template converges rather than duplicating.

**Deployment modes and stacks.**
| Concept | Meaning |
|---|---|
| Incremental mode | Default: resources in the template are created or updated; anything else in the resource group is left alone |
| Complete mode | Resources in the resource group that are not in the template are **deleted**: powerful and dangerous |
| What-if | A preview of changes before deploying; the habit that prevents most accidents |
| Deployment stack | Groups resources as one managed unit with a deny setting and a defined behaviour for resources removed from the definition, giving true lifecycle management (verify current scope support) |

**Azure RBAC.** An assignment is three things: **security principal** (user, group, service principal, managed identity) plus **role definition** (a set of `Actions`, `NotActions`, `DataActions`, `NotDataActions`) plus **scope**. Effective permission is the union of all assignments, minus any **deny assignment** (which Azure itself creates, for example for managed applications; you cannot usually author them). Built-in roles cover most needs; write a **custom role** when a built-in one grants more than the job requires.

**Two different role systems.** *Azure RBAC* governs Azure resources through ARM. *Entra ID roles* (Global Administrator, User Administrator and so on) govern the directory: users, groups, applications, Conditional Access. A Global Administrator is not automatically an Azure resource owner, though they can elevate themselves to User Access Administrator at the root scope, which is a control worth auditing.

**Azure Policy.** A definition holds a condition and an **effect**.
| Effect | What it does | Typical use |
|---|---|---|
| `Audit` | Logs non-compliance, changes nothing | Start here, always |
| `Deny` | Blocks the request at ARM | Region restrictions, forbidden SKUs, public IPs |
| `Append` | Adds fields to the request | Add a required tag value |
| `Modify` | Adds, updates or removes properties or tags, with remediation for existing resources | Enforce tags, enforce TLS settings |
| `DeployIfNotExists` | Deploys a related resource when missing | Diagnostic settings to Log Analytics, Defender plans |
| `AuditIfNotExists` | Audits when a related resource is missing | Check every VM has an agent |
| `Manual` | Attestation by a human for process controls | Compliance frameworks (verify) |
| `Disabled` | Turns the assignment off without deleting it | Troubleshooting |

An **initiative** (policy set) bundles definitions so you assign one thing, not forty: regulatory compliance initiatives work this way. **Exemptions** record a justified, time-bound exception with an expiry; **exclusions** remove a scope from an assignment entirely. Prefer exemptions, because they expire and are auditable.

## 6. How it works
**1. How a deployment is actually processed.**
![Animated diagram: 6. How it works](../images/02-13-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant Dev as Pipeline or CLI
    participant ARM as Azure Resource Manager
    participant Entra as Entra ID
    participant Pol as Policy engine
    participant RP as Resource provider
    Dev->>Entra: get a token for the ARM audience
    Entra-->>Dev: access token
    Dev->>ARM: PUT resource definition with the token
    ARM->>ARM: authenticate, then authorise against RBAC at every scope
    ARM->>Pol: evaluate policy: deny, modify, append
    alt denied
        Pol-->>Dev: 403 with the policy name and definition id
    else allowed
        Pol-->>ARM: allow, possibly with a modified request
        ARM->>RP: forward to the registered resource provider
        RP-->>ARM: provisioning state
        ARM-->>Dev: deployment result, idempotent on resubmission
    end
```

</details>
When a deployment fails with a policy error, the message names the assignment and definition: that is where to look, not in the template.

**2. Scope inheritance.**
![Animated diagram: 6. How it works](../images/02-13-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Root[Tenant root management group: deny disallowed regions, require tags] --> Plat[Platform management group]
    Root --> LZ[Landing zones management group]
    Root --> Sbx[Sandbox management group: relaxed policy, hard budget cap]
    Plat --> Ident[Identity subscription]
    Plat --> Conn[Connectivity subscription]
    Plat --> Mgmt[Management subscription]
    LZ --> Corp[Corp management group: no public endpoints]
    LZ --> Online[Online management group: public endpoints allowed with WAF]
    Corp --> S1[Subscription: payroll]
    Online --> S2[Subscription: public website]
    S1 --> RG1[Resource group: payroll-prod]
    RG1 --> R1[Resources]
```

</details>
Everything assigned at the root reaches every resource. Design the tree by *policy difference*, not by org chart: two business units with identical rules do not need separate management groups.

**3. Rolling out a policy without breaking production.**
![Animated diagram: 6. How it works](../images/02-13-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    W[Write definition] --> T[Test at a sandbox scope with effect Audit]
    T --> M[Measure: how many existing resources are non-compliant?]
    M --> E{Acceptable blast radius?}
    E -->|no| F[Fix or narrow the definition, or add exemptions with expiry]
    F --> M
    E -->|yes| D[Switch effect to Deny or DeployIfNotExists at a narrow scope]
    D --> R[Remediation task for existing resources]
    R --> X[Expand scope upward, one tier at a time]
    X --> Mon[Monitor the compliance dashboard and exemption expiries]
```

</details>
Never assign a new `Deny` at the tenant root first. The order above is the difference between governance and an outage.

**4. A policy definition, read line by line.**
```json
{
  "properties": {
    "displayName": "Allowed locations for resources",
    "mode": "Indexed",
    "parameters": {
      "allowedLocations": { "type": "Array", "defaultValue": [ "westeurope", "northeurope" ] }
    },
    "policyRule": {
      "if": {
        "allOf": [
          { "field": "location", "notIn": "[parameters('allowedLocations')]" },
          { "field": "location", "notEquals": "global" }
        ]
      },
      "then": { "effect": "deny" }
    }
  }
}
```
`mode` of `Indexed` evaluates only resource types that support tags and location, which avoids false failures on types that have neither; `All` evaluates everything including resource groups. The `global` exclusion matters because some resource types report that location.

**5. Designing the RBAC model.**
![Animated diagram: 6. How it works](../images/02-13-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Who needs access?] --> G[Assign to Entra ID groups, never to individuals]
    G --> Q1{Standing access, or only when needed?}
    Q1 -->|only when needed| PIM[Privileged Identity Management: eligible, time-bound, approval and justification]
    Q1 -->|standing, low privilege| Scope{Smallest scope that works?}
    Scope --> RG[Resource group where possible]
    Scope --> Sub[Subscription if the role genuinely spans it]
    Scope --> MG[Management group only for platform roles]
    RG & Sub & MG --> Role{Does a built-in role fit without over-granting?}
    Role -->|yes| Built[Use the built-in role]
    Role -->|no| Custom[Custom role: start from the built-in JSON, remove actions, set assignableScopes narrowly]
    Built & Custom --> Rev[Access reviews on a schedule]
```

</details>
**6. Tags, locks and the things people forget.**
| Control | What it does | Watch out for |
|---|---|---|
| Tags | Metadata for cost allocation, ownership and automation | Not inherited automatically: use `Modify` policy with remediation to inherit from the resource group |
| Resource locks | `CanNotDelete` or `ReadOnly` at any scope | `ReadOnly` breaks many management operations; locks also block legitimate pipeline runs |
| Resource Graph | KQL across every resource in the tenant | The fastest way to answer 'where is X deployed?' |
| Quotas | Per subscription and region | A silent cause of failed scale-out; raise them before launch |
| Subscription vending | Automated creation of a subscription with policy, RBAC, networking and budgets applied | The practical output of a landing-zone design |

```kusto
// Resource Graph: every public IP in the tenant with its owner tag
Resources
| where type =~ 'microsoft.network/publicipaddresses'
| project name, resourceGroup, subscriptionId, location, owner = tags['owner']
| order by subscriptionId asc
```

## 7. Need and when to use it
**Use management groups** when more than a handful of subscriptions share rules; a single-subscription estate does not need a deep tree. **Use Policy** for rules that must hold for every future resource, and **pipeline checks** for rules that only need to hold for resources you deploy; the difference matters because the portal and the CLI bypass your pipeline but never bypass Policy. **Use custom roles** sparingly: each one is a maintenance burden, and a built-in role plus a narrower scope is usually better. **Use PIM** for anything above Contributor on production. **Avoid** `Deny` as a first effect, Complete-mode deployments outside a well-understood pipeline, Owner at management-group scope, and locks without a documented removal process.

**Policy or pipeline, decided.**
| Rule | Where it belongs |
|---|---|
| No resources outside approved regions | Policy, `Deny` |
| Every resource has an owner tag | Policy, `Modify` with remediation |
| Diagnostic settings go to the central workspace | Policy, `DeployIfNotExists` |
| Naming convention | Pipeline linting, because Policy on names is brittle |
| Module versions and Bicep style | Pipeline |
| No storage account allows public blob access | Policy, `Deny` |
| Cost estimate under a threshold before merge | Pipeline, with a budget as the backstop |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Organisation hierarchy | Management groups, subscriptions, resource groups | Organizations, organizational units, accounts | Organization, folders, projects | n/a |
| Preventive policy | Azure Policy with Deny, Modify, DeployIfNotExists | Service Control Policies plus AWS Config rules and conformance packs | Organization Policy constraints plus Policy Controller | Open Policy Agent, Kyverno, Sentinel |
| Access control | Azure RBAC with custom roles and PIM; separate Entra ID roles for the directory | IAM policies, permission boundaries, IAM Identity Center | IAM roles and conditions, Policy Intelligence | Keycloak, Okta for identity; OPA for authorisation |
| Just-in-time elevation | Entra ID Privileged Identity Management | IAM Identity Center with temporary elevated access (verify) | Privileged Access Manager (verify) | CyberArk, Teleport, sudo-style brokers |
| Estate inventory and query | Azure Resource Graph with KQL | AWS Config, Resource Explorer | Cloud Asset Inventory | Steampipe, CMDB tools |
| Declarative deployment | Bicep, ARM templates, deployment stacks, Terraform | CloudFormation, CDK, Terraform | Deployment Manager (verify), Terraform, Config Connector | Pulumi, Crossplane |
| Compliance reporting | Policy compliance dashboard, regulatory compliance initiatives, Defender for Cloud | Security Hub, Audit Manager | Security Command Center, Assured Workloads | Vanta, Drata, OSCAL tooling |
| Account or subscription provisioning | Subscription vending with Bicep or Terraform, Azure Landing Zones accelerators | Control Tower Account Factory | Project factory with Terraform | Custom pipelines |

**Choose Azure's model** when the estate is Azure: Policy's `DeployIfNotExists` has no clean AWS equivalent, and Management Groups plus Policy give preventive and corrective control in one engine. **Choose AWS** SCPs for hard guardrails plus Config for detection, remembering they are two systems. **Choose GCP** Organization Policy for simple, strong constraints and Policy Controller for the rest. If you run multi-cloud, keep the *intent* (an approved-regions rule) in a single register and implement it natively in each cloud rather than chasing a universal policy engine.

## 9. How to use it (hands-on, Azure first)
1. **Build the tree:** create a management group hierarchy with a platform group, a landing-zones group with corp and online children, and a sandbox group. Move a test subscription into sandbox.
2. **Audit first:** assign the built-in allowed-locations policy at the sandbox scope with effect `Audit`, deploy a resource in a disallowed region and find it on the compliance dashboard.
3. **Switch to deny:** change the effect, try the same deployment, and read the error carefully: note that it names the assignment and definition id.
4. **Write a custom definition** that denies storage accounts allowing public blob access, test it, then add a time-bound exemption for one resource group with a justification and an expiry date.
5. **Tag inheritance:** assign a `Modify` policy that inherits the `owner` tag from the resource group, then run a remediation task against existing resources and confirm the change.
6. **DeployIfNotExists:** assign a policy that sends diagnostic settings to a central Log Analytics workspace, give the policy assignment a managed identity with the right role, and watch it remediate.
7. **Custom role:** export a built-in role definition, remove the actions your team does not need, set `assignableScopes` to one subscription, create it, and assign it to a group.
8. **PIM:** make a group eligible rather than active for Contributor on a production subscription, activate it with justification, and review the audit log.
9. **What-if and stacks:** run `az deployment group what-if` against a change, then deploy the same resources as a deployment stack with a deny setting, and try to delete a managed resource directly.
10. **Query the estate:** use Resource Graph to list every resource missing the `owner` tag across all subscriptions.
```bash
az policy assignment create --name allowed-locations \
  --scope /providers/Microsoft.Management/managementGroups/<mg-id> \
  --policy <policy-definition-id> --params '{"allowedLocations":{"value":["westeurope"]}}'   # verify flags
```
- AWS: an SCP denying regions plus a Config conformance pack. GCP: an Organization Policy constraint on resource locations.

## 10. Architecture patterns and a reference scenario
**Reference scenario: enterprise landing zone governance.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/02-13-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Root[Tenant root: allowed regions, required tags, no classic resources] --> Plat[Platform]
    Root --> LZ[Landing zones]
    Root --> Decom[Decommissioned: deny all new resources]
    Root --> Sand[Sandbox: budget cap, auto-delete after 30 days]
    Plat --> Id[Identity] & Conn[Connectivity] & Mgmt[Management]
    LZ --> Corp[Corp: deny public IP, require Private Endpoint]
    LZ --> Onl[Online: allow public with mandatory WAF]
    Mgmt --> LA[(Central Log Analytics workspace)]
    Corp & Onl -.DeployIfNotExists.-> LA
    Vend[Subscription vending pipeline] --> Corp
    Vend --> Onl
    Vend --> Steps[Applies: policy inheritance, RBAC groups, networking peering, budget, tags]
    PIM[PIM for all privileged roles] -.-> Corp & Onl & Plat
```

</details>
Patterns: *policy-driven landing zones*, *subscription vending*, *central logging enforced by policy rather than by request*, *groups not individuals*, *eligible not standing access*, *exemptions with expiry as the pressure valve*, *Resource Graph as the single source of inventory truth*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Governance itself must not be a single point of failure: test policy changes in a sandbox scope, keep exemptions time-bound, and document how to disable an assignment quickly if it blocks an incident fix. |
| Security | Least privilege through groups and PIM, deny the dangerous by policy rather than by convention, enforce diagnostic settings centrally, audit role assignments and Global Administrator elevation to root scope, and review access on a schedule. |
| Cost Optimization | Policy enforces cost controls indirectly: allowed SKUs, allowed regions, required budget tags, and auto-shutdown on non-production. Combine with budgets and Advisor. Check current pricing for any service a policy deploys. |
| Operational Excellence | Everything as code: definitions, initiatives, assignments, role definitions and the management-group tree. Compliance dashboards reviewed monthly; exemption expiry alerts; named owners for each initiative. |
| Performance Efficiency | Policy evaluation adds negligible latency to deployments but a badly scoped `DeployIfNotExists` can create a storm of remediation tasks: scope and schedule remediation deliberately. |

## 12. Security, governance and cost
Keep Owner assignments rare, time-bound and alerted on. Audit the Global Administrator setting that allows elevation to User Access Administrator at root scope, and alert when it is used. Give policy assignment managed identities only the roles their remediation needs. Treat `assignableScopes` on custom roles as a blast-radius control. Remember that `NotActions` subtracts but does not deny: a second assignment can restore the permission, so use deny assignments or separate scopes for true prohibition. Log every policy change and role assignment to a central workspace and alert on changes at management-group scope.

## 13. Common pitfalls and anti-patterns
- Assigning `Deny` at the tenant root before measuring the impact.
- Owner or Contributor at management-group scope for convenience.
- Assuming tags are inherited from the resource group: they are not.
- Using exclusions instead of exemptions, so exceptions never expire.
- Complete-mode deployment against a shared resource group.
- Building the management-group tree to match the org chart rather than policy differences.
- Forgetting resource-provider registration in a new subscription.
- Locks left in place that block incident response.
- Custom roles multiplying because nobody reviewed the built-in catalogue.

## 14. Solution Architect decision lens
**Trade-offs:** control against friction: every guardrail you add prevents a class of mistake and slows a class of legitimate work, so each one should name the risk it removes. **Stakeholder questions:** Which rules must be true for every future resource, not just the ones we deploy? Who may approve an exception, and for how long? What is the smallest scope at which this role is useful? How will we know we are compliant without asking anyone? **Checklist:** [ ] management-group tree reflects policy differences [ ] policies rolled out audit-first [ ] exemptions time-bound with owners [ ] RBAC through groups at the smallest useful scope [ ] PIM for privileged roles [ ] custom roles justified [ ] tags enforced by policy with remediation [ ] diagnostic settings enforced centrally [ ] everything as code [ ] inventory queryable in Resource Graph.

## 15. Glossary
- **Management group:** a container for subscriptions that share rules.
- **Subscription:** a boundary for billing, limits and access in Azure.
- **Resource group:** a container for resources that live and die together.
- **Scope:** the limits of a right: what a token or an assignment covers.
- **Inheritance:** settings on a higher level also apply below it.
- **Azure Resource Manager:** the service that handles every request to create or change something in Azure.
- **Resource provider:** the part of Azure behind one kind of resource, such as `Microsoft.Storage`.
- **Idempotency:** the property that repeating an action adds nothing new.
- **Incremental and complete mode:** incremental adds and changes; complete also deletes what is not in the template.
- **What-if:** a preview of the changes a deployment would make.
- **Deployment stack:** a group of resources managed as one, which can be protected from changes.
- **Role definition:** the list of actions that a role allows.
- **Actions and NotActions:** what a role may manage, and the exceptions taken out of that list.
- **DataActions:** what a role may do with the data itself, such as reading blobs.
- **Deny assignment:** a block that wins over any role; Azure creates these, not you.
- **Custom role:** a role you define when no built-in role fits.
- **AssignableScopes:** the places where a custom role may be used.
- **Entra ID role versus Azure role:** the first manages the directory (users, applications); the second manages Azure resources.
- **PIM:** Privileged Identity Management: administrator rights that you switch on only for a limited time.
- **Policy definition:** one rule about how resources must look.
- **Effect:** what a policy does: audit, deny, change or deploy.
- **Initiative:** a set of policies assigned together.
- **Exemption:** a recorded exception to a policy, best with an end date.
- **Exclusion:** a scope that an assignment skips.
- **Remediation task:** the job that corrects existing resources.
- **Policy mode:** decides which kinds of resources a policy checks.
- **Resource Graph:** a fast way to query all your resources.
- **Subscription vending:** creating new subscriptions automatically, with the rules already applied.
- **Resource lock:** protects a resource from being deleted or changed.

## 16. Self-check questions and an exercise
1. What is the difference between an Entra ID role and an Azure RBAC role?
2. Name the policy effects you would use to enforce a tag, block a region and create a missing diagnostic setting.
3. Why roll a policy out with `Audit` before `Deny`?
4. What does `Indexed` policy mode do and why does it matter?
5. Why is an exemption better than an exclusion?
6. What is the danger of complete-mode deployment?
7. Where would you enforce a naming convention, and why not in Policy?
8. How would you find every untagged resource across 60 subscriptions?

**Exercise.** Design the governance for an organisation moving from 3 to 60 subscriptions: the management-group tree, the first six policies with their effects and rollout order, the RBAC groups and roles, and the exception process. State what you would deliberately not control.

**Answers.** 1) Entra ID roles govern the directory, Azure RBAC governs resources through ARM; a Global Administrator is not automatically an Azure Owner. 2) `Modify` for the tag, `Deny` for the region, `DeployIfNotExists` for the diagnostic setting. 3) To measure the blast radius against existing resources before blocking anything. 4) It evaluates only resource types that support tags and location, avoiding false non-compliance on types that have neither. 5) Exemptions carry a justification and an expiry date and are auditable; exclusions are permanent and silent. 6) It deletes resources in the resource group that are absent from the template. 7) In the pipeline: name rules are brittle in Policy and failures appear late and confusingly. 8) Azure Resource Graph with a KQL query filtering on the missing tag. Exercise: a root with platform, landing zones (corp and online), sandbox and decommissioned; policies in order: allowed regions (audit then deny), required tags (modify), diagnostic settings (DeployIfNotExists), allowed SKUs, deny public blob access, require Private Endpoint in corp; RBAC through groups with PIM for anything above Reader on production; exceptions by exemption with a named approver and a 90-day expiry; deliberately uncontrolled: sandbox, apart from budget and lifetime.

## 17. Further reading
- Azure Policy documentation: definition structure, effects, initiatives and remediation ([learn.microsoft.com/azure/governance/policy](https://learn.microsoft.com/azure/governance/policy), verify)
- Azure RBAC documentation and built-in roles reference ([learn.microsoft.com/azure/role-based-access-control](https://learn.microsoft.com/azure/role-based-access-control), verify)
- Azure Resource Manager overview and deployment modes ([learn.microsoft.com/azure/azure-resource-manager](https://learn.microsoft.com/azure/azure-resource-manager), verify)
- Cloud Adoption Framework: Azure landing zones and subscription vending ([learn.microsoft.com/azure/cloud-adoption-framework](https://learn.microsoft.com/azure/cloud-adoption-framework), verify)
- Azure Resource Graph query language reference (verify)

## 18. Gaps identified and filled
**Also covered:** the ARM request path, scopes and inheritance, deployment modes and stacks, the RBAC model with custom roles and deny assignments, the full Policy effect catalogue with a safe rollout method, a worked definition, tags, locks, quotas, Resource Graph, subscription vending, and the policy-versus-pipeline decision.

---
**Stage 2 checkpoint.** Deploy a small web app and database from Bicep with a managed identity, a budget alert and a one-page decision record.

**Previous:** [The Solution Architect role and enterprise architecture (TOGAF)](12-Solution-Architect-Role-and-Enterprise-Architecture.md) · **Next:** [Caching, eviction and CDNs](../03%20System%20Design/01-Caching-Eviction-and-CDNs.md) · [Learning path](../LEARNING-PATH.md)
