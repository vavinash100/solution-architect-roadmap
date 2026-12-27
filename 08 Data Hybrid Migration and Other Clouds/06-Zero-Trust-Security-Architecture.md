# 06 Zero Trust security architecture

**Step 114 of 204** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 4 h


> Information reflects December 2026. Azure first; verify product names and features, which change often.

## 1. Title and learning goals
- State Zero Trust principles and pillars.
- Design identity, device, network, data and workload controls.
- Build a Zero Trust roadmap for an organisation.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Auth And Security README](../TOPICS.md#auth-and-security); [networking](../02%20Core%20Azure/02-Azure-Networking-Fundamentals.md); [identity](../02%20Core%20Azure/03-Identity-Entra-ID-and-RBAC.md).

## 4. Why
Perimeter security fails once attackers are inside or users work from anywhere. Architects must produce a coherent security architecture, not isolated tools.

## 5. What it is
**Plain language.** Never trust a request just because it comes from 'inside the network': check who, what device, what for, every time.
**Technical definition.** Principles: *verify explicitly*, *use least privilege* (just-in-time/just-enough access), *assume breach* (segment, monitor, limit blast radius). Reference: NIST SP 800-207. Pillars in Microsoft's model: identities, endpoints, applications, data, infrastructure, network.

**Analogy.** A castle and a hotel. The castle has a thick wall, and everyone inside is trusted. One spy is enough. In a modern hotel, your card opens your room and the gym, not other rooms, and only until Friday. **Zero trust turns the castle into a hotel.**

## 6. How it works
![Animated diagram: 6. How it works](../images/08-06-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    User[User + device] --> PEP[Policy enforcement: Conditional Access, MFA, device compliance] --> App[App / API]
    PEP --> PDP[Policy decision: risk signals, identity protection]
    App --> Seg[Microsegmented network + Private Link]
    App --> Data[Data: labels, encryption, DLP]
    All[Logs] --> SIEM[Sentinel: detect + respond]
```

</details>
1. Strong identity: phishing-resistant MFA, risk-based Conditional Access.
2. Device health required for sensitive apps.
3. App access via identity-aware proxy/ZTNA rather than VPN to the whole network.
4. Microsegmentation, private endpoints, firewall egress control.
5. Data classification, encryption, DLP.
6. Continuous monitoring and automated response.

### Walk through it: Meera from accounting works at home
She opens the invoice system on her laptop at 21:00.

| Question | Answer | Result |
|---|---|---|
| Who? | Meera, with a passkey | Good |
| Which device? | Company laptop, encrypted, up to date | Good |
| Is this normal? | Usual city, unusual time | A little more care |
| What does she want? | Invoices, which is her job | Allowed |
| Payment data of all customers? | Not her job | Refused |

Now the same sign-in comes from an unknown device in another country, five minutes later. The password is right. The answer is still no.

**Where to start?** Zero trust is a direction, not a product. A good order for most companies:
1. Multifactor sign-in for everyone, and passkeys for administrators.
2. Turn off old sign-in methods that cannot do this.
3. Administrator rights only for a few hours at a time.
4. No public addresses for databases and management.
5. Give each application its own identity and small rights.
6. Watch the logs, and practise an incident.

The first three cost little and stop many common attacks.

## 7. Need and when to use it
Adopt as the design principle for all new systems; migrate legacy gradually. **Avoid** treating it as a product to buy.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Identity + access policy | Entra ID, Conditional Access, PIM | IAM Identity Center, IAM | Cloud Identity, BeyondCorp Enterprise | Okta, Ping |
| ZTNA / app access | Entra Private Access/Application Proxy (verify) | Verified Access | IAP, BeyondCorp | Zscaler, Cloudflare Access |
| SIEM/XDR | Sentinel, Defender XDR | Security Lake, GuardDuty | Chronicle, SCC | Splunk, Elastic |
| Data protection | Purview, Key Vault | Macie, KMS | Sensitive Data Protection, KMS | Vault, DLP tools |

Use the identity provider you already run as the policy centre; integrate cloud-native detection with your SIEM.

## 9. How to use it (hands-on, Azure first)
1. Inventory: identities, apps, data stores, network paths.
2. Enforce MFA for all, phishing-resistant for admins; block legacy authentication.
3. Conditional Access: require compliant device for admin portals; sign-in risk policies.
4. Replace public endpoints with private endpoints; add NSG deny-by-default.
5. Workloads: managed identities, no secrets in code ([Secrets management](../07%20Containers%20Delivery%20and%20DevSecOps/13-Secrets-Management.md)).
6. Send logs to Sentinel; create analytics rules and automated playbooks.
7. Run a tabletop incident exercise.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-06-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Int[Internet] --> FD[Front Door + WAF] --> App[App in spoke VNet]
    App -->|private endpoint| Data[(Data services)]
    Admin[Admins] -->|PIM + Bastion| App
    Logs --> Sentinel
```

</details>

### Worked failure walkthrough: from one laptop to everything
1. **08:55.** An employee opens a false invoice. The attacker controls the laptop.
2. **09:40.** The office network is flat. From the laptop, every server can be reached.
3. **10:15.** On an old server, an administrator's password is stored in a script.
4. **13:00.** The attacker is an administrator, switches off the backups and encrypts everything.

**Where would zero trust have stopped it?**

| Step | Protection |
|---|---|
| Laptop | Device check: this device is no longer healthy, so it gets no access |
| Network | The laptop can reach the applications, not the servers |
| Password in a script | Managed identities, and rights only for hours |
| Backups | Backups that nobody can delete, with a separate administrator |

No single layer is perfect. Here **any one** of the four would have made the damage much smaller. That is what *assume breach* means: plan for the day when one layer fails.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Break-glass accounts; tested recovery. |
| Security | Core pillar. |
| Cost Optimization | Licences and logging volume (check pricing); prioritise by risk. |
| Operational Excellence | Policy as code, automation of response. |
| Performance Efficiency | Latency of inspection paths. |

## 12. Security, governance and cost
Governance: policy exceptions with expiry and owners; metrics (MFA coverage, privileged standing access, mean time to detect/respond).

## 13. Common pitfalls and anti-patterns
- Buying tools without policy design.
- MFA with weak methods (SMS only).
- Flat internal network.
- No incident exercises.

## 14. Solution Architect decision lens
**Trade-offs:** security vs usability vs cost; big-bang vs staged adoption. **Stakeholder questions:** Crown-jewel data? User/device mix? Regulatory drivers? **Checklist:** [ ] identity first [ ] device posture [ ] segmentation [ ] data protection [ ] detection and response [ ] roadmap.

## 15. Glossary
- **Zero Trust:** trust nothing because of its location; check every request.
- **PEP/PDP:** the point that enforces a decision, and the point that makes it.
- **Conditional Access:** rules that decide whether a sign-in is allowed, for example only with multifactor authentication.
- **ZTNA:** zero trust network access: access to one application, not to the whole network.
- **Microsegmentation:** very small network zones, down to one workload.
- **PIM:** Privileged Identity Management: administrator rights that you switch on only for a limited time.
- **DLP:** data loss prevention: stopping sensitive data from leaving.
- **SIEM:** collects security logs and finds attacks in them.
- **XDR:** finds and connects attacks across devices, identities, email and cloud.
- **Blast radius:** how much is affected when one thing fails.

## 16. Self-check questions and an exercise
1. Three Zero Trust principles?
2. Why segment networks?
3. What replaces broad VPN access?

**Exercise.** Draft a 12-month Zero Trust roadmap in three phases.

**Answers.** 1) Verify explicitly, least privilege, assume breach. 2) Limit lateral movement and blast radius. 3) Per-application identity-aware access (ZTNA). Exercise: phase 1 identity and MFA; phase 2 devices, privileged access, logging; phase 3 segmentation, data protection, automation.

## 17. Further reading
- NIST SP 800-207
- Microsoft Zero Trust guidance (verify)

- [Zero Trust guidance center](https://learn.microsoft.com/security/zero-trust/zero-trust-overview) (Microsoft Learn, verify) and [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) (NIST, verify).

## 18. Gaps identified and filled
**Also covered:** ties the Auth, DevSecOps and Cloud documents into one architecture.

---
**Previous:** [Multi-tenant SaaS architecture](05-Multi-Tenant-SaaS-Architecture.md) · **Next:** [Hybrid, edge and IoT architecture](07-Hybrid-Edge-and-IoT-Architecture.md) · [Learning path](../LEARNING-PATH.md)
