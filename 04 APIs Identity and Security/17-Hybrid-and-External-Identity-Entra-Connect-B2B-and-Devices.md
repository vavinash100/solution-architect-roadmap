# 17 Hybrid and external identity: Entra Connect, cloud sync, authentication methods, B2B, External ID and device identity

**Step 63 of 218** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 5 h


> Information reflects December 2026. **Web-checked (Dec 2026):** Microsoft Learn's Entra Connect to cloud sync decision guide and hybrid authentication guidance; Microsoft recommends enabling password hash synchronisation whatever the chosen authentication method, and cloud sync supports password hash synchronisation and password writeback but not advanced sync rules or AD FS configuration. Third-party sources report a phased retirement of Entra Connect Sync beginning in 2026: treat any date as **verify** against Microsoft Learn before planning to it. Companion to [Identity, Entra ID and RBAC](../02%20Core%20Azure/03-Identity-Entra-ID-and-RBAC.md) and [SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md).

## 1. Title and learning goals
- Explain how on-premises Active Directory and Entra ID are connected, and choose between Entra Connect Sync and cloud sync.
- Choose an authentication method: password hash synchronisation, pass-through authentication or federation, and know why Microsoft recommends enabling password hash synchronisation regardless.
- Design for guests and customers with B2B collaboration and External ID, and understand device identity and its effect on Conditional Access.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Identity, Entra ID and RBAC](../02%20Core%20Azure/03-Identity-Entra-ID-and-RBAC.md) and [SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md).

## 4. Why
Almost every Microsoft enterprise is hybrid: an Active Directory forest that predates the cloud, plus Entra ID. Where accounts come from, how passwords are checked and which device is trusted decide what Conditional Access can enforce and what breaks when the datacentre is unreachable. Architects are asked about this at every migration, and the answers are often repeated from memory rather than from the current guidance.

## 5. What it is
**Passport-office analogy (novice).** On-premises *Active Directory (AD DS)* is the old local registry of citizens. *Entra ID* is the new national passport office. *Synchronisation* copies the register to the passport office. The *authentication method* decides who actually checks the password: the passport office using a copy of the fingerprint (password hash sync), a phone call back to the local registry (pass-through authentication), or handing the whole check to a third party (federation).

**AD DS and Entra ID are not the same thing.**
| | Active Directory Domain Services | Microsoft Entra ID |
|---|---|---|
| Protocols | Kerberos, NTLM, LDAP, Group Policy | OAuth 2.0, OIDC, SAML, SCIM, Microsoft Graph |
| Structure | Forests, domains, organisational units | A flat tenant with groups and administrative units |
| Manages | Domain-joined Windows servers and PCs | Cloud applications, SaaS, modern devices |
| Policy | Group Policy | Conditional Access and Intune |
Entra ID is not a cloud-hosted domain controller. If you need Kerberos or LDAP in Azure, that is **Microsoft Entra Domain Services**, a separate managed domain, or domain controllers you run on VMs.

**Two synchronisation engines [Web-checked].**
| | **Entra Connect Sync** | **Entra Cloud Sync** |
|---|---|---|
| What it is | A full synchronisation engine installed on a Windows server | Lightweight provisioning agents, configured in the cloud |
| Configuration | On the server | In the Entra admin centre, multitenant service |
| Password hash sync | Yes | Yes, full parity |
| Password writeback for self-service password reset | Yes | Yes |
| Pass-through authentication | Configured with sync | Works, but configured separately; PTA and seamless single sign-on keep working after a migration |
| AD FS federation setup | Yes | Separate tooling required |
| Advanced sync rules | Yes, a full rule engine | No: an expression builder for basic attribute customisation |
| Disconnected forests | Complex: multiple instances or configuration | Handled natively through the multitenant architecture, with dedicated agents per forest |
| On-demand provisioning for testing | No | Yes |
| Exchange hybrid attributes | Yes | Yes |

Microsoft's direction of travel is towards cloud sync, and third-party sources report a phased retirement of Connect Sync beginning in 2026. **Verify the current statement and dates on Microsoft Learn before building a plan around them.** The practical architectural test is the feature list above: if you depend on advanced sync rules, certain device synchronisation scenarios or AD FS configuration through the same tool, you are still on Connect Sync today.

**Three authentication methods [Web-checked].**
| Method | Who validates the password | Dependency on your datacentre | Notes |
|---|---|---|---|
| **Password hash synchronisation (PHS)** | Entra ID, using a synchronised hash | None at sign-in time | Least effort to deploy and maintain; highly available as a cloud service; the hash is a hash of the AD hash, sent over an encrypted channel, and the sync agent never sees the plaintext password; the process runs every two minutes |
| **Pass-through authentication (PTA)** | On-premises AD, through lightweight agents | Agents, networking and domain controllers must be healthy | Keeps password validation on-premises; deploy several agents for availability |
| **Federation (AD FS or third party)** | The federation service | The largest on-premises footprint: proxies in a perimeter network and internal federation servers | Use when you need smart cards, third-party multi-factor authentication or certificate-based scenarios the cloud cannot yet cover |

Microsoft recommends **enabling password hash synchronisation whatever method you choose**: some premium features such as Identity Protection and Entra Domain Services require it, and it gives you a fallback if PTA agents or the federation service fail. Changing method needs planning and testing; **staged rollout** lets you move a pilot group from federation to cloud authentication without a tenant-wide cutover.

**External identity.**
| Need | Service | Model |
|---|---|---|
| Partner staff using your apps with their own work account | **B2B collaboration** | A guest object in your tenant; they authenticate in their home tenant; you control access with Conditional Access, entitlement management and access reviews |
| Customers or consumers signing up to your product | **Microsoft Entra External ID** | A separate customer tenant with sign-up flows, social and local accounts, branding and custom attributes (Azure AD B2C is the earlier generation: closed to new customers since 1 May 2025, supported until at least May 2030) |
| Another organisation's tenant trusting yours or vice versa | **Cross-tenant access settings** | Inbound and outbound trust for multi-factor authentication claims, device claims and B2B direct connect |

**Device identity.** A device can be *Entra registered* (personal, bring your own), *Entra joined* (cloud-only corporate), or *Entra hybrid joined* (domain-joined and also registered in Entra ID, the common transitional state). Device state is what lets Conditional Access say 'only from a compliant device', and Intune is what decides compliance.

## 6. How it works
**1. The hybrid identity picture.**
![Animated diagram: 6. How it works](../images/04-17-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph OnPrem[On-premises]
        AD[(Active Directory Domain Services)]
        Agent[Cloud sync agents or Entra Connect server]
        AD --> Agent
        PTA[PTA agents, if used]
        ADFS[AD FS farm plus proxy, if used]
    end
    Agent -->|users, groups, attributes, password hashes| Entra[Microsoft Entra ID tenant]
    Entra --> M365[Microsoft 365]
    Entra --> Azure[Azure resources via RBAC]
    Entra --> SaaS[SaaS applications via SAML or OIDC]
    Entra --> Apps[Your own applications]
    User[User signs in] --> Entra
    Entra -.PHS: validated in the cloud.-> Entra
    Entra -.PTA: ask the agent.-> PTA --> AD
    Entra -.Federation: redirect.-> ADFS --> AD
```

</details>
**2. Choosing the synchronisation engine.**
![Animated diagram: 6. How it works](../images/04-17-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Need to synchronise AD to Entra ID] --> Q1{Do you need advanced sync rules, or AD FS configuration from the same tool?}
    Q1 -->|yes| CS[Entra Connect Sync, kept current]
    Q1 -->|no| Q2{Multiple disconnected forests, or a merger with several directories?}
    Q2 -->|yes| CL[Cloud sync: multitenant architecture handles this natively]
    Q2 -->|no| Q3{Do you depend on device synchronisation for hybrid join in a way cloud sync does not yet cover?}
    Q3 -->|yes, verify current support| CS
    Q3 -->|no| CL
    CL --> Note[Cloud sync is the strategic direction: verify retirement dates for Connect Sync on Microsoft Learn]
```

</details>
**3. Choosing the authentication method.**
![Animated diagram: 6. How it works](../images/04-17-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    A[Who should validate passwords?] --> Q1{Do you have a hard requirement that passwords are never validated in the cloud?}
    Q1 -->|no| PHS[Password hash synchronisation: least effort, no datacentre dependency at sign-in]
    Q1 -->|yes, policy or regulator| Q2{Do you need smart cards, third-party MFA at sign-in or certificate-based authentication the cloud cannot cover?}
    Q2 -->|no| PTA[Pass-through authentication with several agents]
    Q2 -->|yes| FED[Federation with AD FS or a third party]
    PTA --> Also[Also enable PHS as a fallback and for premium features]
    FED --> Also
```

</details>
**4. What happens when the datacentre is unreachable.**
![Animated diagram: 6. How it works](../images/04-17-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Out[On-premises outage] --> P1{Method?}
    P1 -->|PHS| OK[Cloud sign-in keeps working: hashes are already in Entra ID]
    P1 -->|PTA without PHS| Fail[Cloud sign-in fails: no agent to ask]
    P1 -->|Federation without PHS| Fail2[Cloud sign-in fails: the federation service is unreachable]
    P1 -->|PTA or federation with PHS enabled| Fallback[Switch to cloud authentication and keep working]
```

</details>
This diagram is the single strongest argument for enabling password hash synchronisation even when it is not your primary method.

**5. Guests and customers.**
![Animated diagram: 6. How it works](../images/04-17-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Yours[Your tenant]
        App[Your application]
        CA[Conditional Access]
        EM[Entitlement management: access packages with expiry and approval]
        AR[Access reviews]
    end
    Partner[Partner employee] -->|B2B guest, authenticates in their own tenant| App
    Partner -.trust settings decide whether their MFA and device claims are accepted.-> CA
    EM --> Partner
    AR -.periodic recertification.-> Partner
    Customer[Consumer] -->|sign-up or social login| Ext[External ID customer tenant]
    Ext --> App
```

</details>
**6. Device identity and Conditional Access.**
![Animated diagram: 6. How it works](../images/04-17-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    Dev[Device] --> T{Ownership and state}
    T -->|personal| Reg[Entra registered]
    T -->|corporate, cloud-only| Join[Entra joined]
    T -->|corporate, domain-joined too| Hyb[Entra hybrid joined]
    Reg & Join & Hyb --> Int[Intune evaluates compliance: encryption, patch level, antivirus]
    Int --> CAx[Conditional Access policy]
    CAx --> Allow[Grant: require compliant device and multi-factor authentication]
    CAx --> Block[Block or require more, by risk, location and application]
```

</details>
**7. A migration order that works.**
![Animated diagram: 6. How it works](../images/04-17-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    S1[1 Inventory: forests, UPN suffixes, duplicate and orphaned accounts] --> S2[2 Clean up before syncing, not after]
    S2 --> S3[3 Enable password hash synchronisation first, even if federated]
    S3 --> S4[4 Pilot with staged rollout for a small group]
    S4 --> S5[5 Move groups in waves, measuring sign-in logs]
    S5 --> S6[6 Retire the federation farm once no user depends on it]
    S6 --> S7[7 Move devices to hybrid join, then to Entra join for new builds]
```

</details>

## 7. Need and when to use it
**Use cloud sync** for new deployments, mergers with disconnected forests, and anywhere you do not need advanced sync rules; **use Connect Sync** where those features or specific device scenarios still require it, and keep it current. **Use password hash synchronisation** as the default, and enable it even when PTA or federation is primary. **Use pass-through authentication** when policy demands on-premises validation but you do not need federation's extra capability. **Use federation** only for requirements the cloud genuinely cannot meet, and plan its retirement. **Use B2B** for partners, not shared accounts; **use External ID** for customers, never your corporate tenant. **Avoid** creating accounts for partners in your own directory, synchronising service and privileged accounts to the cloud without thought, and leaving guests without an expiry.

**Decisions that come back to bite.**
| Decision | Consequence later |
|---|---|
| Non-routable UPN suffix such as `.local` | Users sign in with a different name in the cloud than on-premises; fix before synchronising |
| Synchronising the on-premises Domain Admins group | Privileged on-premises accounts become cloud attack surface; exclude them |
| No source of authority decision | Attribute edits fight between AD and Entra ID |
| Guests with no expiry | A directory full of partners who left years ago |
| Federation kept for inertia | A fragile on-premises dependency on the critical sign-in path |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Directory synchronisation | Entra Cloud Sync, Entra Connect Sync | AWS Directory Service, AD Connector, IAM Identity Center with an external IdP | Google Cloud Directory Sync, Workforce Identity Federation | Okta AD agent, Ping, SailPoint |
| Workforce identity provider | Microsoft Entra ID | IAM Identity Center federated to an IdP | Cloud Identity | Okta, Ping, Keycloak |
| Customer identity | Microsoft Entra External ID (Azure AD B2C closed to new customers on 1 May 2025) | Amazon Cognito | Identity Platform, Firebase Authentication | Auth0, Okta CIC, Keycloak |
| Partner and guest access | B2B collaboration, cross-tenant access settings, entitlement management | IAM Identity Center external identities, Cognito federation | Cloud Identity external identities | Okta Org2Org, SAML federation |
| Managed domain services for Kerberos and LDAP | Microsoft Entra Domain Services, or domain controllers on VMs | AWS Managed Microsoft AD | Managed Service for Microsoft Active Directory | Samba, self-managed domain controllers |
| Device management and compliance | Microsoft Intune with Entra device identity | Systems Manager plus a third-party MDM | Endpoint management partners, BeyondCorp device trust | Workspace ONE, Jamf |
| Identity governance | Entra ID Governance: access packages, access reviews, lifecycle workflows | IAM Access Analyzer, manual reviews | Policy Intelligence, recommender | SailPoint, Saviynt, Omada |
| Just-in-time privileged access | Privileged Identity Management | Temporary elevated access (verify) | Privileged Access Manager (verify) | CyberArk, Teleport |

**Choose Entra ID** as the workforce identity provider whenever Microsoft 365 is in use: a second identity provider in front of it adds a failure point and usually duplicates Conditional Access. **Choose a third-party identity provider** (Okta, Ping) only where a genuine multi-directory or multi-cloud requirement exists, and federate it to Entra ID rather than replacing it. **Choose External ID** over your corporate tenant for customers, so consumer accounts never live beside employee accounts. **Choose AWS IAM Identity Center or Google Cloud Identity** federated to Entra ID when workloads span clouds: keep one source of truth for people.

## 9. How to use it (hands-on, Azure first)
1. **Inventory first:** list forests, UPN suffixes, duplicate `userPrincipalName` and `proxyAddresses` values, and disabled or stale accounts. Run the readiness tooling before touching anything (verify current tool names).
2. **Deploy cloud sync** in a lab: install a provisioning agent, scope it to one organisational unit, configure attribute mapping with the expression builder, and use on-demand provisioning to test a single user before enabling the schedule.
3. **Enable password hash synchronisation** and verify a changed on-premises password works in the cloud within a few minutes.
4. **Test the outage case:** stop the sync agent and the PTA agent if present, then confirm cloud sign-in still works with password hash synchronisation enabled. This is the drill that justifies the design.
5. **Staged rollout:** move one pilot group from federated to cloud authentication and watch the sign-in logs show the change in method.
6. **Guest lifecycle:** invite a guest from another tenant, put the access behind an access package with an approver and a 90-day expiry, then run an access review and confirm removal.
7. **Cross-tenant settings:** configure inbound trust so the partner's multi-factor authentication claim is accepted rather than challenging the guest again.
8. **Device identity:** Entra-join a test device, enrol it in Intune, mark a compliance policy, and write a Conditional Access policy requiring a compliant device for one application. Test from a non-compliant device.
9. **Write the runbook:** what to do if the sync agent fails, if password hash synchronisation stops, and how to switch authentication method in an emergency.
- AWS: AD Connector or IAM Identity Center federated to Entra ID. GCP: Workforce Identity Federation with Entra ID as the provider.

## 10. Architecture patterns and a reference scenario
**Reference scenario: enterprise with a legacy forest and partners.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-17-8.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph DC[Datacentre]
        AD[(AD forest: 12,000 users)]
        A1[Cloud sync agent 1]
        A2[Cloud sync agent 2 for availability]
        AD --> A1 & A2
    end
    A1 & A2 -->|scoped organisational units, PHS enabled| E[Entra ID tenant]
    E --> CA[Conditional Access: require MFA, compliant device, block legacy authentication]
    CA --> M365[Microsoft 365] & AzureR[Azure RBAC] & LOB[Line-of-business apps]
    Part[Partner staff] -->|B2B guest| Pack[Access package: approval plus 90-day expiry] --> LOB
    Cust[Customers] --> Ext[External ID tenant with sign-up flows] --> Portal[Customer portal]
    E --> PIM[PIM for privileged roles]
    E --> Gov[Access reviews and lifecycle workflows for joiners, movers and leavers]
    AD -.excluded from sync.-> Priv[On-premises privileged accounts and service accounts]
```

</details>
Patterns: *cloud authentication as the default with on-premises as the source of records*; *separate tenants for employees and customers*; *guests through access packages, never ad-hoc invitations*; *privileged accounts not synchronised*; *Conditional Access as the enforcement point*; *device compliance as a signal, not an afterthought*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Deploy at least two sync and PTA agents; enable password hash synchronisation as a fallback; test sign-in during a simulated on-premises outage; keep break-glass cloud-only accounts excluded from Conditional Access and monitored. |
| Security | Block legacy authentication, require multi-factor authentication and compliant devices, do not synchronise privileged on-premises accounts, use PIM for directory roles, review guests on a schedule, and watch sign-in risk with Identity Protection. |
| Cost Optimization | Licence tiers gate features such as Conditional Access, Identity Protection, entitlement management and lifecycle workflows: confirm which tier each design decision assumes before promising it. Check current licensing. |
| Operational Excellence | Sync scope, attribute mapping and Conditional Access policies as code or at least in version-controlled documentation; alert on sync failures and on changes to Conditional Access; named owner for the identity platform. |
| Performance Efficiency | Password hash synchronisation removes an on-premises round trip from every sign-in; federation adds one and makes sign-in latency depend on your datacentre. |

## 12. Security, governance and cost
Keep at least two break-glass accounts: cloud-only, excluded from Conditional Access, with long unique passwords in physical escrow, alerted on use. Do not synchronise on-premises Domain Admins or service accounts into Entra ID. Treat the sync server and its agents as tier-zero assets, equal in sensitivity to a domain controller. Disable legacy authentication protocols, which bypass multi-factor authentication. Set guest access restrictions so guests cannot enumerate your directory, and give every guest an expiry through entitlement management. Audit cross-tenant access settings: inbound trust for multi-factor authentication claims means you are trusting another organisation's controls.

## 13. Common pitfalls and anti-patterns
- Pass-through authentication or federation with password hash synchronisation disabled, creating a single on-premises dependency for all cloud sign-in.
- Non-routable UPN suffixes discovered after the first sync.
- Synchronising privileged on-premises accounts.
- One sync agent and no monitoring, so synchronisation stops silently.
- Guests invited ad hoc with no expiry or review.
- Customers in the employee tenant.
- Assuming Entra ID can replace a domain controller for Kerberos or LDAP.
- No break-glass accounts, or break-glass accounts caught by a Conditional Access policy.

## 14. Solution Architect decision lens
**Trade-offs:** resilience and simplicity against control: every component you keep on-premises in the sign-in path is a component that can take your cloud down, so the question is always whether the control is worth the dependency. **Stakeholder questions:** Where is the source of truth for identity, and will it still be in three years? What must keep working if the datacentre is unreachable? Who are the non-employees, and who owns their lifecycle? Which licence tier are we assuming? What is the break-glass plan? **Checklist:** [ ] sync engine chosen on features, not habit [ ] password hash synchronisation enabled whatever the method [ ] outage drill performed [ ] privileged accounts excluded from sync [ ] break-glass accounts in place and tested [ ] guests through access packages with expiry [ ] customers in a separate tenant [ ] device identity and compliance feeding Conditional Access [ ] legacy authentication blocked [ ] licence assumptions confirmed.

## 15. Glossary
- **AD DS:** Active Directory Domain Services: the classic Windows directory in your own network.
- **Entra ID:** Microsoft's cloud directory for users and applications.
- **Entra Domain Services:** a managed Windows domain in Azure, for older applications.
- **Entra Connect Sync:** the server that copies accounts from your directory to Entra ID.
- **Entra Cloud Sync:** a lighter way to copy accounts, configured in the cloud.
- **Provisioning agent:** the small program that Cloud Sync uses in your network.
- **Password hash synchronisation:** a hash of the password hash is copied, so that sign-in works in the cloud.
- **Pass-through authentication:** the password is checked by your own servers.
- **Federation:** trusting another organisation's identity system.
- **AD FS:** Microsoft's older server for federated sign-in.
- **Seamless single sign-on:** office computers are signed in without a prompt.
- **Staged rollout:** moving groups of users to a new sign-in method step by step.
- **UPN suffix:** the part after the @ in a sign-in name.
- **Source of authority:** the directory in which an account may be changed.
- **Password writeback:** a password changed in the cloud is copied back to your directory.
- **B2B collaboration:** guests from other organisations use their own account in your tenant.
- **External ID:** Entra's service for customer and partner sign-in.
- **Cross-tenant access settings:** rules about which other organisations you trust, and how far.
- **Entitlement management:** packages of access that people can request, with approval and an end date.
- **Access package:** a bundle of rights that a person can request.
- **Access review:** a regular check of who still needs access.
- **Lifecycle workflow:** automatic steps when someone joins, moves or leaves.
- **Entra registered, joined and hybrid joined:** a personal device, a company device in the cloud directory, or a company device in both directories.
- **Conditional Access:** rules that decide whether a sign-in is allowed, for example only with multifactor authentication.
- **Intune compliance:** a check that a device meets your security rules.
- **Break-glass account:** an administrator account used only in an emergency.
- **Legacy authentication:** old sign-in methods that cannot use multifactor authentication.

## 16. Self-check questions and an exercise
1. Why does Microsoft recommend enabling password hash synchronisation even when federation is the primary method?
2. Name three things Entra Connect Sync does that cloud sync does not.
3. What happens to cloud sign-in during an on-premises outage under each of the three authentication methods?
4. When do you still need Entra Domain Services or domain controllers on VMs?
5. What is the difference between B2B collaboration and External ID?
6. Why should privileged on-premises accounts not be synchronised?
7. What is a break-glass account and what makes it work?
8. What does Entra hybrid join give you that Entra registered does not?

**Exercise.** A company is merging with another that has its own AD forest and AD FS. Design the target identity architecture: sync engine, authentication method, migration order, guest and customer handling, device strategy and the controls you would insist on before go-live.

**Answers.** 1) Some premium features require it, and it provides a fallback if the on-premises agents or federation service fail. 2) Advanced sync rules, AD FS configuration from the same tool, and certain device synchronisation scenarios: verify the current feature list. 3) Password hash synchronisation keeps working; pass-through authentication and federation fail unless password hash synchronisation is enabled as a fallback. 4) When applications need Kerberos or LDAP, which Entra ID does not provide. 5) B2B brings a partner's existing work account into your tenant as a guest; External ID is a separate customer tenant with sign-up flows for consumers. 6) It extends on-premises privilege into the cloud and widens the blast radius of a compromise. 7) A cloud-only emergency account excluded from Conditional Access, with escrowed credentials and alerting on use. 8) Device compliance signals from a domain-joined corporate device, so Conditional Access can require a managed device. Exercise: cloud sync with agents in both datacentres and scoped organisational units; password hash synchronisation enabled immediately in both forests; staged rollout off AD FS group by group, retire the farm last; partners through access packages with expiry, customers in an External ID tenant; devices hybrid-joined now and Entra-joined for new builds; before go-live insist on break-glass accounts, blocked legacy authentication, multi-factor authentication for all administrators, and a tested outage drill.

## 17. Further reading
- [learn.microsoft.com/entra/identity/hybrid/cloud-sync/connect-to-cloud-sync-decision-guide](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/connect-to-cloud-sync-decision-guide) (web-checked)
- [learn.microsoft.com/entra/identity/hybrid/connect/choose-ad-authn](https://learn.microsoft.com/entra/identity/hybrid/connect/choose-ad-authn) (web-checked)
- Microsoft Entra B2B collaboration and External ID documentation ([learn.microsoft.com/entra/external-id](https://learn.microsoft.com/entra/external-id), verify)
- Microsoft Entra ID Governance: entitlement management, access reviews, lifecycle workflows (verify)
- Microsoft Entra device identity documentation (verify)

## 18. Gaps identified and filled
**Also covered:** the AD DS and Entra ID distinction, both sync engines with their feature differences, all three authentication methods with the outage analysis, staged rollout, B2B and External ID, cross-tenant access, identity governance, device identity, the migration order and the pre-go-live control list.

---
**Stage 4 checkpoint.** Draw the sign-in and token flow for a web app that calls two APIs, and name the audience and scope of each token.

**Previous:** [Web attack vectors and defences](16-Web-Attack-Vectors-and-Defences.md) · **Next:** [The .NET platform for architects: runtimes, versions, project types, hosting](../05%20Building%20Applications/01-NET-Platform-Fundamentals-for-Architects.md) · [Learning path](../LEARNING-PATH.md)
