# 15 Service and API security (zero trust, mTLS, secrets)

**Step 61 of 219** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Apply zero-trust principles to service-to-service calls.
- Use mTLS, workload identity and signed requests.
- Manage the secrets lifecycle.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
**Read first:** [OAuth 2.0, OIDC, access control](05-OAuth2-OIDC-and-Access-Control.md). **Later, to go deeper:** [Service mesh](../07%20Containers%20Delivery%20and%20DevSecOps/06-Service-Mesh.md) (step 100).

## 4. Why
Internal networks are not safe; attackers move laterally using stolen credentials. Long-lived shared secrets are the most common weak point.

## 5. What it is
**Plain language.** Every call proves identity and is checked, even inside your network; secrets are short-lived and managed.
**Technical definition.** *Zero trust*: verify explicitly, least privilege, assume breach. *mTLS*: both sides present certificates. *HMAC signing*: shared-secret signature over a request. *Workload identity*: platform-issued identity without stored secrets.

**Analogy.** An office building. The old way: a strong front door, and inside every room is open. One stolen badge is enough. **Zero trust:** every room checks your badge, the badge opens only the rooms you need, and it expires tonight.

## 6. How it works
1. Identify workloads with managed identities/SPIFFE IDs.
2. Authenticate callers (mTLS or tokens); authorise per call (policy).
3. Sign webhooks and machine-to-machine requests where tokens are not possible (HMAC + timestamp + nonce).
4. Secrets: store in Key Vault, fetch at runtime via identity, rotate automatically, scan repos for leaks, avoid env-file sprawl.
5. Segment networks: private endpoints, NSGs, egress allow-lists.

![Animated diagram: 6. How it works](../images/04-15-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A[Service A: identity] -->|mTLS + token| B[Service B]
    A -->|managed identity| KV[Key Vault]
    B --> PDP[Authorize: A may call /orders/read]
```

</details>

### Walk through it: remove a password from the shop
The orders service connects to its database with a password in a settings file. Four people know it, it is in two old backups, and it has not changed for three years.

1. **Give the service an identity.** Turn on the managed identity of the web app. Azure now knows this app, and there is no password.
2. **Give the identity a small right** in the database: read and write in the `orders` schema, nothing else.
```sql
CREATE USER [app-orders-prod] FROM EXTERNAL PROVIDER;
GRANT SELECT, INSERT, UPDATE ON SCHEMA::orders TO [app-orders-prod];
```
3. **Change the connection string** so that it contains no secret:
```text
Server=tcp:<server>.database.windows.net;Database=shop;Authentication=Active Directory Default;
```
4. **Test in development,** then in production, beside the old way.
5. **Delete the old login.** This is the step that people forget. Until it is done, nothing is safer.

**What if a password cannot be avoided,** for example for a partner's system? Keep it in Key Vault, read it with the identity, and replace it on a schedule.

| Connection | Best choice |
|---|---|
| Azure service to Azure service | Managed identity |
| GitHub to Azure | Federated identity, no stored secret |
| Service to service in a cluster | mTLS from the mesh, plus a rule about who may call |
| Another company calls you | Token with a scope, or a signed request |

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-15-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    CA[Container App: managed identity] --> SQL[(SQL: Entra auth)]
    CA --> KV[Key Vault]
    CA -->|private endpoint| ST[(Storage)]
    KV -->|SecretNearExpiry| EG[Event Grid] --> Fn[Rotation function]
```

</details>

### Worked failure walkthrough: the certificate that expired on Sunday
1. **What happened.** The internal services used mTLS with certificates that lasted one year. Someone had created them by hand.
2. **Signal.** On Sunday at 00:00 every internal call failed at the same second. The websites were up and could do nothing.
3. **Find it fast.** Everything failing at an exact hour is typical of an expired certificate. `openssl s_client -connect host:443 | openssl x509 -noout -dates` shows the dates.
4. **Contain.** Create a new certificate and restart the services. Do **not** switch off the check "for now": that tends to stay.
5. **Prevent.** Short-lived certificates that are renewed automatically, and an alert 30 days before any certificate ends. Short is safer than long here: what is renewed every day cannot be forgotten.

**A second failure: one identity for all.** Ten services shared one identity "to keep it simple". A weakness in the newsletter service opened the payment data. **Fix:** one identity per service, each with only its own rights.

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
- **Zero trust:** trust nothing because of its location; check every request.
- **mTLS:** both sides of a connection show a certificate.
- **HMAC:** a signature made with a shared secret.
- **SPIFFE:** a standard for giving identities to services.
- **Managed identity:** an identity that Azure creates and looks after for your application, with no password to store.
- **Secret rotation:** replacing secrets regularly, best without manual work.
- **Lateral movement:** an attacker moves from one system to the next.
- **Segmentation:** dividing a network, so that a problem stays in one part.

## 16. Self-check questions and an exercise
1. Authentication vs authorisation in mTLS?
2. Why per-service identities?
3. How does HMAC stop tampering?
**Exercise.** Remove a database password from an app.
**Answers.** 1) mTLS proves identity; policy still decides access. 2) Limits blast radius. 3) Signature changes if the body changes. Exercise: grant the managed identity a SQL role and use token auth.

## 17. Further reading
- NIST SP 800-207; Microsoft [Zero Trust guidance](https://learn.microsoft.com/security/zero-trust/) (verify).
- OWASP Secrets Management cheat sheet.
- [Managed identities for Azure resources](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview) (Microsoft Learn, verify).

## 18. Gaps identified and filled
**Also covered:** Rotation automation, identity-per-service, scanning.

**See also:** [methods compared, including HMAC signing and mutual TLS](11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) and [gateways](../06%20Integration%20and%20Microservices/13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md).

---
**Previous:** [Authentication protocols compared](14-Auth-Protocols-Compared.md) · **Next:** [Web attack vectors and defences](16-Web-Attack-Vectors-and-Defences.md) · [Learning path](../LEARNING-PATH.md)
