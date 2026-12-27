# 04 Sessions vs JWTs

**Step 50 of 219** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Compare server-side sessions and JSON Web Tokens.
- Choose cookie flags and token lifetimes.
- Handle revocation and refresh.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Hashing and encryption](02-Hashing-Encryption-and-Key-Management.md).

## 4. Why
HTTP is stateless; after login you must remember the user. Both approaches have trade-offs. "JWT everywhere" often brings revocation problems.

## 5. What it is
**Plain language.** A session is a ticket number held by the server; a JWT is a signed ticket carrying the details.
**Technical definition.** *Session*: random id in a cookie mapping to server state (Redis/DB). *JWT*: header.payload.signature, verified by key; claims include `sub`, `exp`, `aud`, `iss`.

**Analogy.** Two ways to run a cloakroom.
- **Session:** you get ticket number 47. The staff look up number 47 in their book. They can cross it out at any time.
- **JWT:** you get a signed letter: "This is Asha, she may enter until 15:00." The staff only check the signature. That is fast, and no book is needed. But if you throw Asha out at 14:00, her letter is still valid until 15:00.

That is the whole trade-off: **a session is easy to stop, and a JWT is easy to check.**

## 6. How it works
Sessions: login → server creates session, sets cookie (`HttpOnly; Secure; SameSite=Lax/Strict`) → each request looks up state → logout deletes it (instant revocation).
JWT: login → issuer signs access token (short, 5–15 min) + refresh token (rotating, server-tracked) → resource server verifies signature, `exp`, `aud`, `iss` → revoke via short life, denylist or token introspection.
Validate the algorithm explicitly (never accept `none`; do not let the token choose).

![Animated diagram: 6. How it works](../images/04-04-1.svg)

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

### Walk through it: what is inside a JWT?
A JWT has three parts, separated by dots: header, payload and signature. The first two are only encoded, **not encrypted**. Anyone who holds the token can read this:
```json
{
  "iss": "https://login.microsoftonline.com/<tenant-id>/v2.0",
  "aud": "api://orders",
  "sub": "asha-id",
  "scp": "orders.read",
  "exp": 1798372800
}
```
The API asks five questions, in this order:

| Question | Field | If the answer is no |
|---|---|---|
| Did the right issuer sign it? | Signature and `iss` | 401 |
| Is it meant for **me**? | `aud` | 401 |
| Is it still valid? | `exp` | 401 |
| Does it allow this action? | `scp` or `roles` | 403 |
| May this person see **this** order? | Your own data | 403 or 404 |

Many APIs forget the last question. The token cannot answer it.

**Which one should I choose?**

| Situation | Choice |
|---|---|
| A normal website with its own server | Session cookie |
| A browser application that calls several APIs | A BFF: a session for the browser, tokens kept on the server |
| Service to service | A short-lived token |
| A mobile application | Tokens in the phone's secure storage |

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-04-2.svg)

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

### Worked failure walkthrough: the employee who could not be locked out
1. **What happened.** The shop used JWTs that were valid for 24 hours. An employee left after an argument at 10:00, and the account was disabled at 10:05.
2. **Signal.** At 16:00 the logs showed that the same person was still changing prices.
3. **Why.** The API only checks the signature and the expiry time. It never asked whether the account still exists.
4. **Contain.** Add the token's id to a block list that every API checks, or replace the signing key. The second signs out **everyone**, but it always works.
5. **Fix.** Access tokens live for 5 to 15 minutes. The refresh token is kept on the server and can be deleted. Now "locked out" takes minutes.
6. **Prevent.** Test it: disable a test account and measure how long it still works. Write the number down.

**A second failure: tokens in `localStorage`.** A harmless-looking chat widget was hacked, and its script read every token on the page. **Fix:** keep tokens out of JavaScript's reach, with `HttpOnly` cookies or a BFF.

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
- **Session:** what the server remembers about a signed-in visitor.
- **Cookie flags:** settings such as `HttpOnly`, `Secure` and `SameSite` that protect a cookie.
- **JWT:** JSON Web Token: a signed text with facts about the caller.
- **Claim:** one fact inside a token, such as the user's id.
- **JWKS:** the public keys that are used to check token signatures.
- **Refresh token:** a long-lived token used to get new access tokens.
- **Revocation:** making a token or session useless before it ends.
- **BFF:** a small server made for one user interface; it also keeps tokens out of the browser.
- **Session fixation:** an attacker makes you sign in with a session id that they already know.

## 16. Self-check questions and an exercise
1. Why short access tokens?
2. What does HttpOnly do?
3. How to revoke a JWT?
**Exercise.** Choose between sessions and JWTs for a bank web app.
**Answers.** 1) Limits damage and avoids revocation needs. 2) Blocks JavaScript reading the cookie. 3) Short expiry, denylist, introspection, or session binding. Exercise: server-side sessions via BFF with short-lived tokens behind.

## 17. Further reading
- [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) (JWT); [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725) (JWT best current practices) ([rfc-editor.org](https://rfc-editor.org)).
- OWASP Session Management cheat sheet.
- [RFC 8725: JSON Web Token best current practices](https://www.rfc-editor.org/rfc/rfc8725) and the [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) (verify).

## 18. Gaps identified and filled
**Also covered:** BFF pattern, refresh rotation, algorithm checks.

**See also:** [SSO, SAML, OAuth, OIDC, JWT and API keys](11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) and [Tokens and silent authentication](12-Tokens-Access-ID-Refresh-and-Silent-Authentication.md).

---
**Previous:** [Post-quantum readiness and crypto agility](03-Post-Quantum-Readiness-and-Crypto-Agility.md) · **Next:** [OAuth 2.0, OIDC, access control](05-OAuth2-OIDC-and-Access-Control.md) · [Learning path](../LEARNING-PATH.md)
