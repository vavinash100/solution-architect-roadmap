# 16 Security and trust boundaries

**Step 40 of 218** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Azure first. Deep dives live in the Auth And Security, API Design and DevSecOps topics.

## 1. Title and learning goals
You will be able to:
- Draw trust boundaries and say what must be verified at each crossing.
- Apply least privilege, defence in depth and zero trust.
- Place authentication, authorisation, secrets and audit in the design.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Networking](../01%20Start%20Here/09-Networking-and-the-Request-Path.md), [Application architecture](02-Application-Architecture-and-Boundaries.md).

## 4. Why
Security is a design property, not a late patch. Each boundary (internet to edge, edge to app, app to data, app to third party) is where attackers probe. Breaches commonly come from over-privileged identities, leaked secrets and missing authorisation checks rather than from exotic cryptography flaws.

## 5. What it is
**Plain language.** A trust boundary is a line where data passes between parts that do not trust each other equally.
**Analogy.** Airport security: check at each zone, and staff only get access to areas they need.
**Technical definition.** *Authentication* proves who you are; *authorisation* decides what you may do; *least privilege* grants only needed rights; *defence in depth* layers controls; *zero trust* verifies explicitly and assumes breach.

## 6. How it works
1. Draw the data-flow diagram and mark boundaries.
2. At each crossing: authenticate, authorise, validate input, encrypt in transit, log.
3. Identities: users via OIDC (Entra ID), services via managed identities; avoid shared secrets.
4. Data: classify, encrypt at rest, restrict by network and role.
5. Threat model with STRIDE; list top risks; assign controls and owners.

![Animated diagram: 6. How it works](../images/03-16-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Internet -->|WAF, TLS| Edge[Edge]
    Edge -->|JWT validated| API[API]
    API -->|managed identity| DB[(Database)]
    API -->|signed, allow-listed| Ext[Third-party API]
    subgraph TrustZone1[Public zone]
      Internet
    end
    subgraph TrustZone2[Private zone]
      API
      DB
    end
```

</details>
*Every arrow crossing a zone needs authentication, authorisation and logging.*

## 7. Need and when to use it
**Use** from day one on every system; deepen with data sensitivity.
**Do not** treat the internal network as trusted, or rely on one control (a WAF) for everything.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| Identity | Microsoft Entra ID | IAM, IAM Identity Center, Cognito | Cloud Identity, IAM | Keycloak, Auth0, Okta |
| Workload identity | Managed identities | IAM roles | Workload identity / service accounts | SPIFFE/SPIRE |
| Secrets and keys | Key Vault, Managed HSM | Secrets Manager, KMS | Secret Manager, Cloud KMS | HashiCorp Vault |
| Edge protection | Front Door WAF, DDoS Protection | WAF, Shield | Cloud Armor | ModSecurity, Cloudflare |
| Posture and threat detection | Defender for Cloud, Microsoft Sentinel | Security Hub, GuardDuty | Security Command Center | Wazuh, Falco |

## 9. How to use it (hands-on, Azure first)
1. Give the app a managed identity and grant a role on the database (no password):
```bash
az containerapp identity assign -g rg-demo-weu -n ca-orders --system-assigned
az role assignment create --assignee <principal-id> --role "Key Vault Secrets User" \
  --scope /subscriptions/<sub-id>/resourceGroups/rg-demo-weu/providers/Microsoft.KeyVault/vaults/kv-demo
```
2. Store secrets in Key Vault with RBAC authorisation; reference them from Container Apps.
3. Enable Defender for Cloud plans appropriate to your resources (check current plan names).
4. Apply Azure Policy: deny public network access for storage and databases.
5. Threat-model the checkout flow using the Microsoft Threat Modeling Tool or a whiteboard with STRIDE.
- AWS: IAM roles for tasks + Secrets Manager. GCP: service accounts with Workload Identity.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-16-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U[User] -->|OIDC login| Entra[Entra ID]
    U --> FD[Front Door WAF]
    FD --> APIM[APIM: validate JWT, rate limit]
    APIM --> App[App: authorise per resource]
    App -->|managed identity| KV[Key Vault]
    App -->|private endpoint| SQL[(SQL)]
    App --> LA[Log Analytics: audit trail]
```

</details>
*Identity at the front, managed identity behind, private data path, audit at the side.*

### Worked failure walkthrough: "it is only the test system"
1. **What happened.** For a realistic test, someone copied the real customer data into the test environment. Ten people had access, with one shared password.
2. **Signal.** A security researcher writes: "Your test database is open on the internet."
3. **Why.** The protection was attached to the *name* of the environment, and not to the **data**. Real data is real data everywhere.
4. **Contain.** Close the access, replace the password, look at the logs, and tell the person responsible for data protection.
5. **Fix.** Invented data for tests. If real data is really needed: remove names, addresses and numbers *before* copying.
6. **Prevent.** A rule that blocks public databases in **every** subscription, including test. On the drawing of the system, each copy of personal data gets the same trust boundary as the original.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Security incidents are outages; plan recovery from compromise. |
| Security | The pillar: identity, network, data, detection. |
| Cost optimization | Fix early; breaches and rework cost more. |
| Operational excellence | Automate policy and secret rotation. |
| Performance efficiency | Edge filtering saves origin capacity. |

## 12. Security, governance and cost
- Governance: Azure Policy, management groups, RBAC reviews, privileged identity management (PIM).
- Compliance mapping (ISO 27001, SOC 2, GDPR) belongs in design records.
- Cost: Defender plans, WAF, Sentinel ingestion. Check current pricing; scope plans to risk.

## 13. Common pitfalls and anti-patterns
- Authentication without authorisation (IDOR/BOLA).
- Secrets in code or pipelines.
- Wildcard roles; `Owner` for apps.
- Public databases "temporarily".
- Logging tokens or personal data.

## 14. Solution Architect decision lens
**Trade-offs:** friction for users vs protection; central control vs team autonomy.
**Ask:** What data is most sensitive? Who are the attackers? What regulations apply? Who approves exceptions?
**Checklist:**
- [ ] Trust boundaries drawn.
- [ ] Identity strategy for users and workloads.
- [ ] Secrets managed and rotated.
- [ ] Least-privilege roles reviewed.
- [ ] Logging and alerting on security events.

## 15. Glossary
- **Trust boundary. AuthN / AuthZ. Least privilege. Defence in depth. Zero trust:** the line between areas of different trust; who you are and what you may do; only the rights you need; several layers of protection; check every request.
- **STRIDE:** Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege; a memory aid for finding threats.
- **Managed identity. RBAC. WAF:** an identity with no password to store; rights given through roles; a firewall that filters web requests.

## 16. Self-check questions and an exercise
1. Authentication vs authorisation?
2. Why prefer managed identities?
3. Name one control at each of three boundaries.
4. What does STRIDE help you find?

**Exercise.** Mark trust boundaries on the ticketing diagram and list one threat per boundary.

**Answers.** 1) Who you are vs what you may do. 2) No stored secret to leak or rotate. 3) Edge: WAF; API: JWT validation; data: private endpoint. 4) Categories of threats per element. Exercise sample: client→edge (bot abuse), edge→API (token forgery), API→DB (over-privileged role).

## 17. Further reading
- Microsoft Learn: [Zero Trust guidance](https://learn.microsoft.com/security/zero-trust/); Azure security best practices (verify URLs).
- OWASP: Top 10, ASVS ([owasp.org](https://owasp.org)).
- NIST SP 800-207 Zero Trust Architecture.

## 18. Gaps identified and filled
**Also covered:** Workload identity, policy governance, STRIDE, tooling map, pitfalls.
**Verify:** Defender plan names; cross-topic links.

---
**Previous:** [Architectural patterns](15-Architectural-Patterns.md) · **Next:** [Observability and SLOs](17-Observability-and-SLOs.md) · [Learning path](../LEARNING-PATH.md)
