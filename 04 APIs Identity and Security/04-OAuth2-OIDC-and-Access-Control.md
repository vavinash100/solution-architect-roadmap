# 04 OAuth 2.0, OpenID Connect and access control (RBAC/ABAC)

**Step 48 of 204** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Distinguish OAuth 2.0 (authorisation) from OIDC (authentication).
- Use the authorisation code flow with PKCE.
- Choose RBAC, ABAC or relationship-based access control.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Sessions vs JWTs](03-Sessions-vs-JWTs.md).

## 4. Why
Apps need delegated access without sharing passwords, and consistent permission models. Misusing the implicit flow or skipping PKCE is a common vulnerability.

## 5. What it is
**Plain language.** OAuth lets an app act with limited permission on your behalf; OIDC adds "who logged in"; RBAC/ABAC decide what that user may do.
**Analogy.** A hotel key card with limited floors (scopes); ID check at reception (OIDC).
**Technical definition.** OAuth 2.0 issues access tokens with scopes; OIDC adds an ID token (JWT) and `userinfo`. *PKCE* binds the code to the client via a verifier/challenge. *RBAC*: permissions by role. *ABAC*: policies on attributes (user, resource, context).

## 6. How it works
Authorization code + PKCE:
1. App generates `code_verifier`, sends `code_challenge` to the authorisation endpoint.
2. User signs in at the IdP; app receives a code.
3. App exchanges code + verifier for tokens.
4. App calls the API with the access token; API validates and authorises.
Use client credentials flow for service-to-service. Avoid implicit and password grants. OAuth 2.1 consolidates these rules.

![Animated diagram: 6. How it works](../images/04-04-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant U as User
    participant A as App
    participant I as IdP (Entra ID)
    participant R as API
    A->>I: authorize + code_challenge
    I->>U: sign in
    I-->>A: code
    A->>I: code + code_verifier
    I-->>A: ID token + access token
    A->>R: Bearer access token
```

</details>

## 7. Need and when to use it
Use OIDC for login, OAuth scopes for API access, RBAC for coarse roles, ABAC/policy for context rules (tenant, amount, time). **Do not** use ID tokens as API access tokens.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Workforce IdP | Entra ID | IAM Identity Center | Cloud Identity | Okta |
| Customer IdP | Entra External ID (verify naming) | Cognito | Identity Platform | Auth0, Keycloak |
| Fine-grained policy | OPA, custom; Azure ABAC conditions for storage | Verified Permissions (Cedar) | IAM Conditions | OPA, OpenFGA, Cerbos |

## 9. How to use it (hands-on, Azure first)
1. Register an app in Entra ID (portal: App registrations); add redirect URI; for SPAs use auth code + PKCE with MSAL.
2. Expose an API with scopes and app roles.
3. Validate in the API (see [Sessions vs JWTs](03-Sessions-vs-JWTs.md)) and enforce roles: `[Authorize(Roles="Admin")]` or policy `RequireClaim("scp","orders.read")`.
4. For service-to-service, use managed identity and client credentials against Entra ID.
5. Conditional Access: require MFA and compliant devices for admins.
- AWS: Cognito user pool app client with PKCE. GCP: Identity Platform OIDC.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-04-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    SPA -->|auth code + PKCE| Entra
    SPA -->|access token scp=orders.read| APIM --> API
    API --> PDP[Policy decision: role + attributes]
    Job[Batch job: managed identity] -->|client credentials| Entra
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | IdP availability is a dependency. |
| Security | MFA, least-privilege scopes. |
| Cost | Per-user IdP pricing for external identities: check. |
| Operations | Access reviews and lifecycle. |
| Performance | Cache keys and tokens. |

## 12. Security, governance and cost
Review app permissions; avoid wildcard scopes; consent policies; PIM for privileged roles; periodic access reviews.

## 13. Common pitfalls and anti-patterns
- Implicit flow; missing PKCE or `state`/`nonce`.
- Over-broad scopes.
- Role explosion in RBAC.
- Trusting client-side role checks.
- Using ID tokens for APIs.

## 14. Solution Architect decision lens
**Trade-offs:** simplicity of RBAC vs expressiveness of ABAC. **Ask:** Tenancy model? Partner access? Regulatory audit? **Checklist:** [ ] flows chosen [ ] scopes designed [ ] policy model [ ] MFA [ ] access reviews.

## 15. Glossary
OAuth 2.0; OIDC; scope; ID token; access token; PKCE; client credentials; RBAC; ABAC; consent.

## 16. Self-check questions and an exercise
1. OAuth vs OIDC?
2. What does PKCE prevent?
3. When does RBAC fall short?
**Exercise.** Model access: "managers approve refunds under 500".
**Answers.** 1) Authorisation vs authentication layer. 2) Authorisation code interception. 3) When rules depend on attributes/context. Exercise: role Manager plus attribute rule amount < 500 in policy.

## 17. Further reading
- RFC 6749, RFC 7636 (PKCE); OAuth 2.1 draft (verify status).
- openid.net/specs/openid-connect-core-1_0.html.

## 18. Gaps identified and filled
**Also covered:** Flow diagram, Entra setup, policy engines.

**See also:** [SSO, SAML, OAuth, OIDC, JWT and API keys](10-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) (all methods compared) and [Tokens and silent authentication](11-Tokens-Access-ID-Refresh-and-Silent-Authentication.md).

---
**Previous:** [Sessions vs JWTs](03-Sessions-vs-JWTs.md) · **Next:** [Authentication, authorisation, API security](05-Authentication-Authorization-and-API-Security.md) · [Learning path](../LEARNING-PATH.md)
