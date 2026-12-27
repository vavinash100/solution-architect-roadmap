# 03 The Azure identity platform: Entra ID, applications, managed identities, Conditional Access and RBAC in practice

**Step 14 of 219** · [Stage 2: Core Azure](../LEARNING-PATH.md#stage-2-core-azure) · about 5 h


> Information reflects December 2026. Azure feature names, SKU capabilities and limits change: items marked "verify" were not checked against live documentation this round. No prices or limits are stated. RBAC design, custom roles and Policy are covered in depth in [Governance](13-Azure-Governance-Policy-RBAC-and-ARM-Internals.md); hybrid and external identity in [Hybrid and external identity: Entra Connect, B2B, External ID, devices](../04%20APIs%20Identity%20and%20Security/17-Hybrid-and-External-Identity-Entra-Connect-B2B-and-Devices.md).

## 1. Title and learning goals
- Describe the Entra ID object model: tenants, users, groups, administrative units, applications and service principals.
- Use managed identities and workload identity federation so that no application holds a secret.
- Design Conditional Access, privileged access and the authentication methods for an organisation, and know which licence tier each assumes.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
**Read first:** [Cloud fundamentals and shared responsibility](../01%20Start%20Here/01-Cloud-Fundamentals-and-Shared-Responsibility.md). **Later, to go deeper:** [SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](../04%20APIs%20Identity%20and%20Security/11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) (step 57).

## 4. Why
Identity is the control plane of a cloud estate: it decides who may do what, and it is the path most breaches take. For a Microsoft-focused architect it is also the layer that connects Azure to Microsoft 365, to SaaS applications and to partners, so decisions here reach far beyond Azure resources.

## 5. What it is
**Building-pass analogy (novice).** *Entra ID* is the pass office. A *user* is an employee pass; a *group* is a department; a *service principal* is a pass issued to a machine; a *managed identity* is a pass the building issues and renews automatically, so nobody has to carry a key. *Conditional Access* is the rule at the door: this pass, from this device, in this country, after a second check. *Azure RBAC* decides which rooms the pass opens.

**The object model.**
| Object | What it is | Notes |
|---|---|---|
| Tenant | One instance of Entra ID: the boundary of your directory | An Azure subscription trusts exactly one tenant at a time |
| User | A person: cloud-only, synchronised from Active Directory, or a guest | Guests come from B2B ([Hybrid and external identity: Entra Connect, B2B, External ID, devices](../04%20APIs%20Identity%20and%20Security/17-Hybrid-and-External-Identity-Entra-Connect-B2B-and-Devices.md)) |
| Group | Security or Microsoft 365, assigned or dynamic (membership by rule) | Assign access to groups, never to individuals |
| Administrative unit | A slice of the directory for delegated administration | Lets a regional team manage only their users |
| **Application registration** | The definition of an application: redirect URIs, exposed scopes, app roles, certificates and secrets | Lives in the tenant where the application is developed |
| **Service principal (enterprise application)** | The local instance of that application in a tenant, which holds the permissions and assignments | One registration can have a service principal in many tenants |
| **Managed identity** | A service principal that Azure creates and whose credentials Azure rotates | System-assigned (tied to one resource) or user-assigned (shared by several) |
| Workload identity federation | Lets an external workload, for example a GitHub Actions run or a Kubernetes service account, get a token without a stored secret | Removes the last long-lived secret from pipelines |

**The permission model for applications.** Two kinds, often confused:
| | Delegated permissions | Application permissions |
|---|---|---|
| Acting as | The signed-in user, limited by what that user can do | The application itself, with no user |
| Consent | User or administrator | Administrator only |
| Typical use | A web application reading the signed-in user's mail | A background job reading all mailboxes |
| Risk | Bounded by the user | Unbounded: treat as privileged |

**Authentication methods, strongest first.** Passkeys and FIDO2 security keys; Windows Hello for Business; certificate-based authentication; the Authenticator app with number matching; then, far behind, SMS and voice, which are phishable and should be retired. **Legacy authentication protocols bypass multi-factor authentication entirely and should be blocked.**

**Licence tiers.** Many of the controls below assume a paid tier: Conditional Access and group-based licensing generally need P1; Identity Protection, PIM, access reviews and entitlement management generally need P2 or the Governance add-on. **Verify the current mapping before promising a control in a design**, because the packaging changes.

## 6. How it works
**1. How an application gets a token and reaches a resource.**
![Animated diagram: 6. How it works](../images/02-03-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant App as Web application
    participant E as Entra ID
    participant CA as Conditional Access
    participant API as Azure resource or API
    U->>App: open the application
    App->>E: redirect: authorization code with PKCE
    E->>U: sign-in, then the authentication method required
    E->>CA: evaluate: user, device, location, risk, application
    CA-->>E: grant, grant with conditions, or block
    E-->>App: ID token and access token
    App->>API: call with the access token
    API->>API: validate issuer, audience, expiry, scopes or app roles
    API-->>App: result
```

</details>
**2. Managed identity: the same picture with no secret anywhere.**
![Animated diagram: 6. How it works](../images/02-03-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant W as Workload: App Service, Container App, VM, Function
    participant IMDS as Local token endpoint
    participant E as Entra ID
    participant KV as Key Vault
    W->>IMDS: request a token for the Key Vault audience
    IMDS->>E: authenticate using the platform-managed credential
    E-->>IMDS: access token, short lived
    IMDS-->>W: token
    W->>KV: read secret with the token
    KV->>KV: check the Azure RBAC role assignment for this identity
    KV-->>W: secret value
```

</details>
Nothing is stored, nothing is rotated by hand, and nothing leaks in a configuration file. **System-assigned** identities are created and deleted with the resource, which suits a single workload; **user-assigned** identities are independent objects that several resources can share, which suits a fleet and avoids re-granting roles on every redeployment.

**3. Workload identity federation, for pipelines and Kubernetes.**
![Animated diagram: 6. How it works](../images/02-03-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    GH[GitHub Actions run] -->|OIDC token with subject claim for the repo, branch or environment| E[Entra ID]
    E --> Fed{Federated credential matches the issuer, subject and audience?}
    Fed -->|yes| T[Short-lived access token]
    Fed -->|no| D[Denied]
    T --> Az[Deploy to Azure with RBAC permissions]
    K8s[Kubernetes service account] -->|projected token| E
```

</details>
This is how a deployment pipeline stops holding a client secret. Scope the federated credential narrowly, to a specific repository and environment, because the subject claim is the whole security boundary.

**4. Designing Conditional Access.** Think in terms of a small number of policies that compose, not one policy per request.
![Animated diagram: 6. How it works](../images/02-03-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Sign-in attempt] --> P0[Baseline: block legacy authentication for everyone]
    P0 --> P1[All users: require multi-factor authentication for all cloud applications]
    P1 --> P2[Administrators: require phishing-resistant methods, no exclusions except break-glass]
    P2 --> P3[Sensitive applications: require a compliant or hybrid-joined device]
    P3 --> P4[Risk-based: if sign-in risk is high, block or require secure password change]
    P4 --> P5[Guests: require multi-factor authentication, restrict to named applications]
    P5 --> P6[Locations: block countries where you have no staff, as a cheap signal]
    P6 --> BG[Break-glass accounts excluded from all of the above, alerted on use]
```

</details>
Rules for staying out of trouble: always exclude the break-glass accounts; use report-only mode first and read the sign-in logs; have a named owner; and keep an emergency procedure for disabling a policy, because a bad Conditional Access policy can lock out the people who would fix it.

**5. Privileged access.**
![Animated diagram: 6. How it works](../images/02-03-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Person[Administrator] --> Grp[Role-assignable group]
    Grp --> PIM[Privileged Identity Management: eligible, not active]
    PIM --> Act[Activate: justification, approval, time limit, multi-factor authentication]
    Act --> Role[Role active for the window only]
    Role --> Audit[Audit log and alert]
    Act -.alternative for the highest risk.-> PAW[Privileged access workstation]
```

</details>
Apply it to both Entra ID roles (Global Administrator and friends) and Azure RBAC roles (Owner, Contributor on production). Standing privilege is the thing you are removing.

**6. Entra ID roles versus Azure RBAC, once more, because it is the most common confusion.**
![Animated diagram: 6. How it works](../images/02-03-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Dir[Directory plane: Entra ID roles]
        GA[Global Administrator] --- UA[User Administrator] --- AA[Application Administrator]
        Dir1[Manages users, groups, applications, Conditional Access, licences]
    end
    subgraph Res[Resource plane: Azure RBAC]
        Own[Owner] --- Con[Contributor] --- Read[Reader] --- Cust[Custom roles]
        Res1[Manages subscriptions, resource groups and resources through Azure Resource Manager]
    end
    Dir -.a Global Administrator can elevate to User Access Administrator at root scope: audit and alert on this.-> Res
```

</details>
**7. Application and consent hygiene.** Every enterprise application a user consents to can read something. Set user consent to a restricted set, require an admin consent workflow, review consented permissions regularly, and watch for applications with application-level Microsoft Graph permissions, which act without a user and are a favoured persistence mechanism in real attacks.

## 7. Need and when to use it
**Use groups for every human assignment**, dynamic where the rule is reliable. **Use managed identities for every Azure workload**, and workload identity federation for everything outside Azure. **Use Conditional Access** as the primary access control, not network location alone. **Use PIM** for anything above Reader on production and for every Entra ID role. **Use administrative units** when administration is delegated regionally. **Avoid** client secrets (prefer certificates, and prefer no credential at all), standing Owner, user consent to arbitrary applications, SMS as a second factor where a stronger method is available, and a design that assumes a licence tier you have not confirmed.

**What to use for each kind of caller.**
| Caller | Identity to use |
|---|---|
| Azure resource calling an Azure service | System-assigned managed identity |
| A fleet of resources sharing permissions | User-assigned managed identity |
| GitHub Actions or Azure Pipelines deploying to Azure | Workload identity federation |
| Kubernetes workload | Workload identity federation with the cluster's OIDC issuer |
| A partner's system calling your API | Application registration with a certificate, plus app roles |
| A daemon reading all users' data in Microsoft Graph | Application permissions, administrator consent, treated as privileged |
| A user-facing web application | Delegated permissions, authorization code with PKCE |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Workforce identity provider | Microsoft Entra ID | IAM Identity Center with an external provider | Cloud Identity | Okta, Ping, Keycloak |
| Resource authorisation | Azure RBAC with ABAC conditions and custom roles | IAM policies, permission boundaries, SCPs | IAM roles with conditions | Open Policy Agent for application-level authorisation |
| Workload identity without secrets | Managed identities, workload identity federation | IAM roles for service accounts and instance profiles, OIDC federation | Workload Identity Federation, service accounts | SPIFFE and SPIRE, HashiCorp Vault |
| Policy at sign-in | Conditional Access | IAM policy conditions, IAM Identity Center session policies | Context-Aware Access, BeyondCorp Enterprise | Okta adaptive policies |
| Risk detection | Entra ID Protection | GuardDuty for credential misuse signals | Security Command Center | Okta ThreatInsight |
| Just-in-time elevation | Privileged Identity Management | Temporary elevated access (verify) | Privileged Access Manager (verify) | CyberArk, Teleport |
| Access reviews and entitlements | Entra ID Governance: access packages, access reviews, lifecycle workflows | IAM Access Analyzer plus manual processes | Policy Intelligence, recommender | SailPoint, Saviynt |
| Secret storage when a credential is unavoidable | Azure Key Vault, Managed HSM | Secrets Manager, KMS | Secret Manager, Cloud KMS | HashiCorp Vault |

**Choose Entra ID** as the single workforce identity provider in any Microsoft estate: putting another provider in front of it duplicates Conditional Access and adds a failure point. **Choose a third party** only where a genuine multi-directory requirement exists, and federate rather than replace. For multi-cloud, federate AWS IAM Identity Center and Google Cloud to Entra ID so there is one joiner, mover and leaver process. For application authorisation beyond coarse roles, keep the decision in the application or in a policy engine rather than inventing hundreds of app roles.

## 9. How to use it (hands-on, Azure first)
1. **Groups and assignment:** create a security group, assign it Reader at a resource group scope, and confirm a member inherits the access. Then try the same assignment at subscription scope and compare the blast radius.
2. **Managed identity end to end:** enable a system-assigned identity on a web application, grant it the Key Vault Secrets User role on one vault, and read a secret from code with no connection string. Placeholders: `<vault-name>`, `<app-name>`.
```bash
az webapp identity assign -g rg-app -n <app-name>
az role assignment create --assignee-object-id <identity-object-id> \
  --assignee-principal-type ServicePrincipal --role "Key Vault Secrets User" \
  --scope /subscriptions/<sub-id>/resourceGroups/rg-app/providers/Microsoft.KeyVault/vaults/<vault-name>
```
3. **User-assigned identity:** create one, attach it to two resources, and observe that the role assignment is made once.
4. **Workload identity federation:** configure a federated credential on an application registration for a specific GitHub repository and environment, then run a deployment with no secret in the repository. Change the branch and watch it fail: that is the boundary working.
5. **Application permissions:** register an application, add a delegated Microsoft Graph permission and an application permission, and note which one needs administrator consent.
6. **Conditional Access in report-only:** create a policy requiring multi-factor authentication for one application, leave it report-only for a day, read the sign-in logs' policy results, then enable it.
7. **Break-glass:** create two cloud-only emergency accounts, exclude them from all Conditional Access policies, store the credentials physically, and set an alert on their sign-in.
8. **PIM:** make a group eligible rather than active for Contributor on a production subscription; activate with justification and review the audit entry.
9. **Consent hygiene:** list enterprise applications with application-level Graph permissions and review who consented and when.
10. **Clean up:** find and disable application registrations with secrets expiring in the next 60 days, and replace them with certificates or federation.
- AWS: IAM role with an OIDC trust policy for GitHub. GCP: Workload Identity Federation with the same pipeline.

## 10. Architecture patterns and a reference scenario
**Reference scenario: a secretless enterprise estate.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/02-03-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    People[Employees] --> Grp[Entra ID groups, dynamic where possible]
    Grp --> CA[Conditional Access: MFA, compliant device, block legacy authentication]
    CA --> M365[Microsoft 365] & Apps[SaaS and line-of-business applications] & Portal[Azure portal]
    Admins[Administrators] --> PIM[PIM eligible roles with approval]
    PIM --> AzR[Azure RBAC at the smallest useful scope]
    Pipe[CI/CD pipeline] -->|workload identity federation, no secret| SP[Application registration]
    SP --> Deploy[Deploy to subscriptions]
    App1[App Service] -->|system-assigned identity| KV[(Key Vault)]
    App2[Container Apps fleet] -->|user-assigned identity| SQL[(Azure SQL with Entra authentication)]
    Fn[Functions] -->|identity-based connection| SB[(Service Bus)]
    All[Everything] --> Logs[Sign-in and audit logs to Log Analytics and Sentinel]
    BG[Two break-glass accounts, excluded and alerted] -.-> Portal
```

</details>
Patterns: *no secrets anywhere*; *groups not individuals*; *eligible not standing*; *Conditional Access as the perimeter*; *identity-based connections for data services*; *sign-in logs as a security telemetry source*; *break-glass as the recovery path*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Break-glass accounts excluded from Conditional Access and tested quarterly; Conditional Access changes made in report-only first; an owner and a rollback procedure for every policy; remember that the identity provider is a dependency for everything. |
| Security | This is the pillar: phishing-resistant methods for administrators, legacy authentication blocked, no standing privilege, no long-lived secrets, consent restricted, application permissions treated as privileged, sign-in risk monitored. |
| Cost Optimization | Conditional Access, Identity Protection, PIM, access reviews and entitlement management sit in paid tiers: confirm the tier before designing around them, and count guests and service accounts in the licence model. Check current licensing. |
| Operational Excellence | Policies and group assignments documented or managed as code; access reviews on a schedule; alerts on privileged role activation, break-glass sign-in and new application consents; joiner, mover and leaver automation. |
| Performance Efficiency | Token caching in client libraries removes most authentication latency; a managed identity call adds a local token request, not a network round trip to a secret store on every call. |

## 12. Security, governance and cost
Treat Global Administrator as the crown jewel: few holders, all eligible rather than active, all on phishing-resistant authentication, ideally on a privileged access workstation. Audit the setting that lets a Global Administrator elevate to User Access Administrator at the root scope. Block legacy authentication, because it bypasses multi-factor authentication. Replace client secrets with certificates, and certificates with federation. Restrict user consent and require an admin consent workflow. Monitor for new service principals, new federated credentials and new application permissions, which are how an attacker persists. Send sign-in and audit logs to a workspace with retention that matches your investigation needs.

## 13. Common pitfalls and anti-patterns
- Confusing Entra ID roles with Azure RBAC roles, and assuming a Global Administrator can see Azure resources.
- Assigning roles to individuals, so leavers keep access.
- Long-lived client secrets in application settings and pipelines.
- No break-glass accounts, or break-glass accounts caught by a Conditional Access policy.
- Conditional Access enabled without report-only testing, locking out administrators.
- Application permissions granted because a delegated permission was harder to make work.
- Designing around PIM or access reviews without confirming the licence tier.
- SMS as the standard second factor when stronger methods are available.
- User-assigned identities proliferating with no naming convention or owner.

## 14. Solution Architect decision lens
**Trade-offs:** security against friction and licence cost: every control removes a class of attack and adds a step for legitimate users, so each should be justified by the risk it removes and the tier it requires. **Stakeholder questions:** Who are the administrators and what do they actually need? Which workloads still hold a secret, and what would it take to remove it? What is the break-glass path? Which licence tier are we assuming, and has anyone confirmed it? How will a leaver lose access, and in how long? **Checklist:** [ ] all human access through groups [ ] managed identity or federation for every workload [ ] no long-lived secrets [ ] Conditional Access baseline including blocked legacy authentication [ ] phishing-resistant methods for administrators [ ] PIM for privileged roles [ ] break-glass accounts tested [ ] consent restricted and reviewed [ ] sign-in and audit logs collected [ ] licence tier confirmed.

## 15. Glossary
- **Tenant:** one organisation's own space, separated from all others.
- **User:** an account for a person.
- **Group:** a set of accounts that receive the same rights.
- **Dynamic group:** a group whose members are chosen by a rule, such as department.
- **Administrative unit:** a part of the directory that a local administrator may manage.
- **Application registration:** the definition of your application in Entra ID.
- **Service principal:** the identity that an application uses in one tenant.
- **Enterprise application:** the place in Entra ID where you manage an application's access in your tenant.
- **Managed identity, system-assigned and user-assigned:** an identity that Azure manages, with no password to store. System-assigned belongs to one resource; user-assigned can be shared.
- **Workload identity federation:** trusting tokens from another system, such as GitHub, instead of storing a secret.
- **Federated credential:** the setting that says which outside identity is trusted.
- **Delegated and application permissions:** rights used on behalf of a signed-in user, against rights the application has by itself.
- **Consent:** agreeing that an application may use certain rights.
- **App role:** a role defined by your application, such as "Approver".
- **Scope:** the limits of a right: what a token or an assignment covers.
- **Conditional Access:** rules that decide whether a sign-in is allowed, for example only with multifactor authentication.
- **Report-only mode:** a rule that records what it would have done, without blocking anyone.
- **Identity Protection:** detects risky accounts and sign-ins.
- **Sign-in risk:** how likely it is that a sign-in is not by the real person.
- **Privileged Identity Management:** administrator rights that you switch on only for a limited time.
- **Eligible and active:** eligible means you may switch a role on; active means it is on now.
- **Break-glass account:** an administrator account used only in an emergency.
- **Legacy authentication:** old sign-in methods that cannot use multifactor authentication.
- **Phishing-resistant authentication:** sign-in methods that a fake website cannot steal, such as passkeys.
- **Passkey:** a sign-in key kept on your device, used in place of a password.
- **FIDO2:** the open standard behind security keys and passkeys.
- **Access review:** a regular check of who still needs access.
- **Entitlement management:** packages of access that people can request, with approval and an end date.

## 16. Self-check questions and an exercise
1. What is the difference between an application registration and a service principal?
2. When would you choose a user-assigned managed identity over a system-assigned one?
3. What does workload identity federation remove, and what becomes the security boundary instead?
4. Why must break-glass accounts be excluded from Conditional Access?
5. What is the difference between delegated and application permissions, and which is riskier?
6. Which Entra ID setting lets a Global Administrator reach Azure resources, and why audit it?
7. Why block legacy authentication before anything else?
8. Name two controls that usually require a paid licence tier.

**Exercise.** Design the identity layer for a 2,000-person company adopting Azure: the administrative model, the Conditional Access baseline, how every workload and pipeline authenticates without a secret, the privileged access approach, and the monitoring. State which licence tier each control assumes and what you would do if that tier were refused.

**Answers.** 1) The registration is the application's definition in its home tenant; the service principal is the instance in a tenant that holds permissions and assignments. 2) When several resources share the same permissions, or when you want the identity and its role assignments to survive redeployment of the resource. 3) It removes the stored client secret; the federated credential's issuer, subject and audience claims become the boundary, so scope them to a specific repository, branch or environment. 4) So a misconfigured or failing policy cannot lock out the only accounts able to fix it. 5) Delegated acts as the signed-in user and is bounded by that user's rights; application permissions act with no user and are unbounded, so they are riskier and need administrator consent. 6) The setting that allows elevation to User Access Administrator at the root scope; it converts directory privilege into full resource privilege. 7) Legacy protocols bypass multi-factor authentication entirely, so every other control is weakened while they remain. 8) Conditional Access, and PIM or access reviews: verify the current tier mapping. Exercise: groups with dynamic membership from HR attributes; Conditional Access baseline of blocked legacy authentication, multi-factor authentication for all, compliant device for sensitive applications, phishing-resistant for administrators; managed identities for Azure workloads and federation for pipelines; PIM for all privileged roles with approval; sign-in and audit logs to Sentinel with alerts on privileged activation and new consents; if the higher tier is refused, keep what P1 allows, compensate with tighter standing assignments, manual quarterly reviews and stronger alerting, and record the accepted risk.

## 17. Further reading
- Microsoft Entra ID documentation: application model, service principals and managed identities ([learn.microsoft.com/entra](https://learn.microsoft.com/entra), verify)
- Managed identities for Azure resources ([learn.microsoft.com/entra/identity/managed-identities-azure-resources](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources), verify)
- Workload identity federation ([learn.microsoft.com/entra/workload-id](https://learn.microsoft.com/entra/workload-id), verify)
- Conditional Access documentation and recommended policies (verify)
- Azure RBAC overview and built-in roles ([learn.microsoft.com/azure/role-based-access-control](https://learn.microsoft.com/azure/role-based-access-control), verify)

## 18. Gaps identified and filled
**Also covered:** the full object model including administrative units and the application registration versus service principal distinction, managed identity token flow, workload identity federation, the delegated versus application permission model, authentication method strength, Conditional Access design with report-only and break-glass practice, privileged access, consent hygiene, licence-tier caveats, and a secretless reference architecture.

---
**Previous:** [Azure networking fundamentals](02-Azure-Networking-Fundamentals.md) · **Next:** [Compute choices](04-Compute-Choices.md) · [Learning path](../LEARNING-PATH.md)
