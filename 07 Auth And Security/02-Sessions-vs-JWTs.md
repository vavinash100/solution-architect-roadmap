# 02 Sessions vs JWTs

**Step 47 of 204** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Compare server-side sessions and JSON Web Tokens.
- Choose cookie flags and token lifetimes.
- Handle revocation and refresh.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[01 Hashing and encryption](01-Hashing-Encryption-and-Key-Management.md).

## 4. Why
HTTP is stateless; after login you must remember the user. Both approaches have trade-offs. "JWT everywhere" often brings revocation problems.

## 5. What it is
**Plain language.** A session is a ticket number held by the server; a JWT is a signed ticket carrying the details.
**Technical definition.** *Session*: random id in a cookie mapping to server state (Redis/DB). *JWT*: header.payload.signature, verified by key; claims include `sub`, `exp`, `aud`, `iss`.

## 6. How it works
Sessions: login → server creates session, sets cookie (`HttpOnly; Secure; SameSite=Lax/Strict`) → each request looks up state → logout deletes it (instant revocation).
JWT: login → issuer signs access token (short, 5–15 min) + refresh token (rotating, server-tracked) → resource server verifies signature, `exp`, `aud`, `iss` → revoke via short life, denylist or token introspection.
Validate the algorithm explicitly (never accept `none`; do not let the token choose).

![Animated diagram: 6. How it works](../images/07-02-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph Session
      C1[Cookie: sid] --> S1[Server] --> Store[(Session store)]
    end
    subgraph JWT
      C2[Bearer token] --> S2[Verify signature + claims]
    end
```

</details>

## 7. Need and when to use it
Sessions: server-rendered web apps, need instant logout. JWT: APIs, service-to-service, distributed validation. Often combine: session cookie for the browser, tokens between services.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Session store | Managed Redis, SQL | ElastiCache, DynamoDB | Memorystore | Redis |
| Token issuer | Entra ID, Entra External ID (verify) | Cognito | Identity Platform | Keycloak, Auth0 |
| Built-in app auth | App Service/Container Apps authentication ("Easy Auth") | ALB OIDC auth | IAP | oauth2-proxy |

## 9. How to use it (hands-on, Azure first)
1. ASP.NET Core cookie auth: `HttpOnly`, `Secure`, `SameSite=Lax`, sliding expiry, `AddDistributedMemoryCache` replaced by Redis for scale-out.
2. API validation:
```csharp
builder.Services.AddAuthentication().AddJwtBearer(o => { o.Authority = "https://login.microsoftonline.com/<tenant-id>/v2.0"; o.Audience = "api://<app-id>"; });
```
3. Refresh-token rotation: new refresh token each use; detect reuse and revoke the family.
4. Never store tokens in `localStorage` for sensitive apps; prefer HttpOnly cookies or a BFF.
- AWS: Cognito. GCP: Identity Platform.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-02-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Browser -->|session cookie| BFF[BFF server]
    BFF -->|access token| API1 & API2
    BFF --> Redis[(Session + token store)]
    BFF --> IdP[Entra ID]
```

</details>
The BFF keeps tokens out of the browser.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Session store must be highly available. |
| Security | Flags, rotation, short lifetimes. |
| Cost | Session store cost vs stateless verification. |
| Operations | Revocation tooling. |
| Performance | JWT avoids lookups. |

## 12. Security, governance and cost
Do not put secrets or sensitive PII in JWT payloads (readable). Rotate signing keys (JWKS). Log token reuse.

## 13. Common pitfalls and anti-patterns
- Long-lived JWTs with no revocation.
- Accepting unsigned or wrong-algorithm tokens.
- Tokens in localStorage on XSS-prone apps.
- Missing `aud`/`iss` validation.
- Session fixation (not rotating id at login).

## 14. Solution Architect decision lens
**Trade-offs:** instant control vs stateless scale. **Ask:** Logout/revocation need? Clients (browser, mobile, services)? **Checklist:** [ ] lifetimes [ ] cookie flags [ ] refresh rotation [ ] key rotation.

## 15. Glossary
Session; cookie flags; JWT; claim; JWKS; refresh token; revocation; BFF; session fixation.

## 16. Self-check questions and an exercise
1. Why short access tokens?
2. What does HttpOnly do?
3. How to revoke a JWT?
**Exercise.** Choose between sessions and JWTs for a bank web app.
**Answers.** 1) Limits damage and avoids revocation needs. 2) Blocks JavaScript reading the cookie. 3) Short expiry, denylist, introspection, or session binding. Exercise: server-side sessions via BFF with short-lived tokens behind.

## 17. Further reading
- RFC 7519 (JWT); RFC 8725 (JWT best current practices) (rfc-editor.org).
- OWASP Session Management cheat sheet.

## 18. Gaps identified and filled
**Also covered:** BFF pattern, refresh rotation, algorithm checks.

**See also:** [06 SSO, SAML, OAuth, OIDC, JWT and API keys](06-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) and [07 Tokens and silent authentication](07-Tokens-Access-ID-Refresh-and-Silent-Authentication.md).

---
**Previous:** [Hashing, encryption, key management](01-Hashing-Encryption-and-Key-Management.md) · **Next:** [OAuth 2.0, OIDC, access control](03-OAuth2-OIDC-and-Access-Control.md) · [Learning path](../LEARNING-PATH.md)
