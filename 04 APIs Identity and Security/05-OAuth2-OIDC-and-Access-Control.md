# 05 OAuth 2.0, OpenID Connect and access control (RBAC/ABAC)

**Step 51 of 218** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Distinguish OAuth 2.0 (authorisation) from OIDC (authentication).
- Use the authorisation code flow with PKCE.
- Choose RBAC, ABAC or relationship-based access control.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Sessions vs JWTs](04-Sessions-vs-JWTs.md).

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

![Animated diagram: 6. How it works](../images/04-05-1.svg)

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

### Walk through it: "Sign in with Microsoft" in the shop
Asha opens the shop and clicks *Sign in*.

1. The shop creates a random secret, the **verifier**. It keeps it and sends only its fingerprint, the **challenge**, along with the browser to Microsoft.
2. Asha types her password **on Microsoft's page**. The shop never sees it.
3. Microsoft sends the browser back with a short **code**. The code alone is worth nothing.
4. The shop's server sends the code **and the verifier** to Microsoft. Only the program that started the sign-in can know the verifier.
5. Microsoft returns two tokens. The **ID token** is for the shop: "this is Asha". The **access token** is for the orders API: "may read orders for Asha".
6. The shop calls the API with the access token.

**Why so many steps?** Because the browser is a public place. A stolen code is useless without the verifier. That is what PKCE adds.

**Which flow for which caller?**

| Caller | Flow | User present? |
|---|---|---|
| Website or mobile application | Authorization code with PKCE | Yes |
| Night job or another service | Client credentials, best with a managed identity | No |
| API that calls another API for the user | On-behalf-of | Yes, earlier |
| Television or command line | Device code (block it where you do not need it: it is used in phishing) | Yes, on another device |

**RBAC or ABAC?** "Managers may approve refunds" is a role. "Managers may approve refunds **under 500 in their own region**" also needs facts about the amount and the region. Start with roles, and add rules on attributes where roles would multiply.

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
3. Validate in the API (see [Sessions vs JWTs](04-Sessions-vs-JWTs.md)) and enforce roles: `[Authorize(Roles="Admin")]` or policy `RequireClaim("scp","orders.read")`.
4. For service-to-service, use managed identity and client credentials against Entra ID.
5. Conditional Access: require MFA and compliant devices for admins.
- AWS: Cognito user pool app client with PKCE. GCP: Identity Platform OIDC.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    SPA -->|auth code + PKCE| Entra
    SPA -->|access token scp=orders.read| APIM --> API
    API --> PDP[Policy decision: role + attributes]
    Job[Batch job: managed identity] -->|client credentials| Entra
```

</details>

### Worked failure walkthrough: the API that accepted the wrong token
1. **What happened.** A developer sent the **ID token** to the orders API, because it was at hand. The API accepted it, because it checked only the signature.
2. **Why this is dangerous.** Any application in the same tenant can receive ID tokens for Asha. Each of them could now call the orders API as Asha.
3. **Signal.** A security test shows that a token with the audience `loyalty-app` opens the orders API.
4. **Fix.** The API must check `aud`, and refuse every token that was not made for it. It must also check the scope or role.
5. **Prevent.** Two automatic tests: a token for another audience gets 401, and a token without the scope gets 403.

**A second failure: the role `Admin` for everything.** Support needed to see one report and received `Admin`. Half a year later, 40 people could delete orders. **Fix:** small roles named after a task, such as `Orders.Refund`, given to groups, and reviewed every quarter.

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
- **OAuth 2.0:** the standard for letting an application act with limited rights.
- **OIDC:** OpenID Connect: the standard for signing people in, built on OAuth 2.0.
- **Scope:** the limits of a right: what a token or an assignment covers.
- **ID token:** tells the application who signed in.
- **Access token:** shows an API what the caller may do.
- **PKCE:** a one-time secret that protects the sign-in code from being stolen.
- **Client credentials:** the way a service signs in as itself, with no user.
- **RBAC:** role-based access control: rights are given through roles, not person by person.
- **ABAC:** attribute-based access control: decisions use facts such as department or time.
- **Consent:** agreeing that an application may use certain rights.

## 16. Self-check questions and an exercise
1. OAuth vs OIDC?
2. What does PKCE prevent?
3. When does RBAC fall short?
**Exercise.** Model access: "managers approve refunds under 500".
**Answers.** 1) Authorisation vs authentication layer. 2) Authorisation code interception. 3) When rules depend on attributes/context. Exercise: role Manager plus attribute rule amount < 500 in policy.

## 17. Further reading
- [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749), [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) (PKCE); OAuth 2.1 draft (verify status).
- [openid.net/specs/openid-connect-core-1_0.html](https://openid.net/specs/openid-connect-core-1_0.html).
- [Microsoft identity platform and OAuth 2.0 authorization code flow](https://learn.microsoft.com/entra/identity-platform/v2-oauth2-auth-code-flow) (Microsoft Learn, verify).

## 18. Gaps identified and filled
**Also covered:** Flow diagram, Entra setup, policy engines.

**See also:** [SSO, SAML, OAuth, OIDC, JWT and API keys](11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) (all methods compared) and [Tokens and silent authentication](12-Tokens-Access-ID-Refresh-and-Silent-Authentication.md).

---
**Previous:** [Sessions vs JWTs](04-Sessions-vs-JWTs.md) · **Next:** [Authentication, authorisation, API security](06-Authentication-Authorization-and-API-Security.md) · [Learning path](../LEARNING-PATH.md)
