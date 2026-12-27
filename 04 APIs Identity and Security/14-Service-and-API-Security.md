# 14 Service and API security (zero trust, mTLS, secrets)

**Step 58 of 204** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Apply zero-trust principles to service-to-service calls.
- Use mTLS, workload identity and signed requests.
- Manage the secrets lifecycle.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
**Read first:** [OAuth 2.0, OIDC, access control](04-OAuth2-OIDC-and-Access-Control.md). **Later, to go deeper:** [Service mesh](../07%20Containers%20Delivery%20and%20DevSecOps/06-Service-Mesh.md) (step 96).

## 4. Why
Internal networks are not safe; attackers move laterally using stolen credentials. Long-lived shared secrets are the most common weak point.

## 5. What it is
**Plain language.** Every call proves identity and is checked, even inside your network; secrets are short-lived and managed.
**Technical definition.** *Zero trust*: verify explicitly, least privilege, assume breach. *mTLS*: both sides present certificates. *HMAC signing*: shared-secret signature over a request. *Workload identity*: platform-issued identity without stored secrets.

## 6. How it works
1. Identify workloads with managed identities/SPIFFE IDs.
2. Authenticate callers (mTLS or tokens); authorise per call (policy).
3. Sign webhooks and machine-to-machine requests where tokens are not possible (HMAC + timestamp + nonce).
4. Secrets: store in Key Vault, fetch at runtime via identity, rotate automatically, scan repos for leaks, avoid env-file sprawl.
5. Segment networks: private endpoints, NSGs, egress allow-lists.

![Animated diagram: 6. How it works](../images/04-14-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A[Service A: identity] -->|mTLS + token| B[Service B]
    A -->|managed identity| KV[Key Vault]
    B --> PDP[Authorize: A may call /orders/read]
```

</details>

## 7. Need and when to use it
Always for production; mTLS via mesh or platform where many services exist. **Avoid** static shared passwords and "internal = trusted".

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Workload identity | Managed identities, workload identity federation | IAM roles, IRSA | Workload Identity Federation | SPIFFE/SPIRE |
| mTLS | Istio add-on, Container Apps mTLS (verify), APIM client certs | VPC Lattice | Cloud Service Mesh | Linkerd |
| Secrets | Key Vault | Secrets Manager | Secret Manager | Vault |
| Private connectivity | Private Link | PrivateLink | Private Service Connect | n/a |

## 9. How to use it (hands-on, Azure first)
1. Replace connection-string passwords with managed identity (SQL: `Authentication=Active Directory Default`).
2. Key Vault references in Container Apps/App Service settings.
3. Enable secret scanning (GitHub secret protection; Defender for DevOps, verify).
4. Rotation: Event Grid on Key Vault `SecretNearExpiry` triggers a function.
5. Test: remove the secret from the pipeline variables; the app must still start.
- AWS: IAM roles for tasks. GCP: Workload Identity.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-14-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    CA[Container App: managed identity] --> SQL[(SQL: Entra auth)]
    CA --> KV[Key Vault]
    CA -->|private endpoint| ST[(Storage)]
    KV -->|SecretNearExpiry| EG[Event Grid] --> Fn[Rotation function]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Expired certificates cause outages; automate renewal. |
| Security | Core. |
| Cost | Mesh/HSM cost. |
| Operations | Rotation and audit pipelines. |
| Performance | mTLS handshake overhead (connection reuse). |

## 12. Security, governance and cost
Policy: no shared keys on storage (disable key auth); audit identities and role assignments; secret scanning in CI.

## 13. Common pitfalls and anti-patterns
- Secrets in environment files and images.
- One identity for all services.
- Certificates with no renewal.
- Skipping authorisation because "mTLS passed".

## 14. Solution Architect decision lens
**Trade-offs:** mesh overhead vs uniform mTLS. **Ask:** Compliance? Number of services? Who rotates? **Checklist:** [ ] identity per service [ ] no static secrets [ ] rotation [ ] segmentation [ ] audit.

## 15. Glossary
Zero trust; mTLS; HMAC; SPIFFE; managed identity; secret rotation; lateral movement; segmentation.

## 16. Self-check questions and an exercise
1. Authentication vs authorisation in mTLS?
2. Why per-service identities?
3. How does HMAC stop tampering?
**Exercise.** Remove a database password from an app.
**Answers.** 1) mTLS proves identity; policy still decides access. 2) Limits blast radius. 3) Signature changes if the body changes. Exercise: grant the managed identity a SQL role and use token auth.

## 17. Further reading
- NIST SP 800-207; Microsoft Zero Trust guidance (verify).
- OWASP Secrets Management cheat sheet.

## 18. Gaps identified and filled
**Also covered:** Rotation automation, identity-per-service, scanning.

**See also:** [methods compared, including HMAC signing and mutual TLS](10-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) and [gateways](../06%20Integration%20and%20Microservices/13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md).

---
**Previous:** [Authentication protocols compared](13-Auth-Protocols-Compared.md) · **Next:** [Web attack vectors and defences](15-Web-Attack-Vectors-and-Defences.md) · [Learning path](../LEARNING-PATH.md)
