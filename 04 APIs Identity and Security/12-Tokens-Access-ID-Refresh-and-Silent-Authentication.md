# 12 Tokens explained: access token, ID token, refresh token and silent authentication

**Step 58 of 218** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 3 h


> Information reflects December 2026. Builds on [Authentication and security documents](../TOPICS.md#auth-and-security) in this folder. document written from standards (RFC 6749, RFC 7519, RFC 7636, OpenID Connect Core) and Azure/AWS/GCP practice; I did not web-check vendor details this round, so lifetimes and product names marked "verify" must be confirmed.

## 1. Title and learning goals
- Say what each token is for, who receives it and how long it lives.
- Explain refresh token rotation and how silent authentication works (and breaks).
- Store and handle tokens safely in web, mobile and server apps.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[SSO, SAML, OAuth, OIDC, JWT and API keys](11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md).

## 4. Why
Most real incidents come from token handling: ID tokens sent to APIs, refresh tokens stolen from browser storage, users kicked out every hour, or silent sign-in broken by browser privacy features.

## 5. What it is
**Hotel analogy (novice).**
- **ID token** = your name badge at check-in: tells the *hotel app* who you are. You do not use it to open room doors.
- **Access token** = the room key card: short-lived, opens specific doors (APIs) and nothing else; the door lock (API) checks it.
- **Refresh token** = the reception's promise to cut you a new key card when yours expires, without asking for your passport again. Very valuable, kept at reception (secure storage), never handed around.
- **Silent authentication** = reception recognises you from earlier today and gives you a new key without a queue.

| Token | Purpose | Audience (`aud`) | Sent to | Lifetime (typical) | Format |
|---|---|---|---|---|---|
| ID token | Prove who signed in (OIDC) | The client app | Nobody: read by the client | Short (about an hour; verify) | JWT |
| Access token | Call an API with limited rights | The API (resource) | The API in `Authorization: Bearer` | Short: minutes to about an hour; configurable (verify) | JWT or opaque |
| Refresh token | Get new access (and ID) tokens | The authorisation server | Only the token endpoint | Long: days to months, often sliding; policy-controlled (verify) | Opaque |

## 6. How it works
**1. Token lifecycle.**
![Animated diagram: 6. How it works](../images/04-12-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Login[Interactive sign-in + MFA] --> T[ID token + access token + refresh token]
    T --> Use[Access token used on API calls]
    Use -->|expired or 401| Ref[Use refresh token at token endpoint]
    Ref -->|valid| New[New access token + new refresh token: rotation]
    New --> Use
    Ref -->|expired, revoked or policy change| Login
```

</details>
**2. Refresh token flow.**
![Animated diagram: 6. How it works](../images/04-12-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant C as Client app
    participant I as IdP token endpoint
    participant R as API
    C->>R: call with access token (expired)
    R-->>C: 401 invalid_token / expired
    C->>I: grant_type=refresh_token + refresh_token + client_id
    I-->>C: new access token + new refresh token (old one now invalid)
    C->>R: retry with new access token
    R-->>C: 200 data
```

</details>
**Rotation and reuse detection:** every refresh returns a *new* refresh token and invalidates the old one. If an old one is presented again, the IdP assumes theft and revokes the whole family: the real user must sign in again, the thief is locked out.

**3. Silent authentication: ways to renew without a login screen.**
| Technique | How it works | Works for | Weakness |
|---|---|---|---|
| Refresh token grant | Back-channel call to token endpoint | Web server apps, mobile, SPAs with rotation | Token must be stored safely |
| Hidden iframe with `prompt=none` | Browser silently calls `/authorize` with the IdP's session cookie; returns code or error | Older SPAs | Breaks when browsers block third-party cookies (Safari ITP, Chrome and Firefox privacy features) |
| Client library helper (`acquireTokenSilent`, `ssoSilent` in MSAL) | Tries cache → refresh token → iframe, then falls back to interactive | Apps using MSAL | Must handle fallback |
| Service tokens (client credentials / managed identity) | App gets its own token on demand | Servers, jobs | Not a user token |

Failure codes to handle: `login_required` (no IdP session), `interaction_required` (MFA or Conditional Access prompt needed), `consent_required` (new scope). Treat them as 'show the sign-in UI', not as errors.
![Animated diagram: 6. How it works](../images/04-12-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    Need[Need a token] --> Cache{Valid access token in cache?}
    Cache -->|yes| Use[Use it]
    Cache -->|no| RT{Refresh token available and valid?}
    RT -->|yes| Silent[Silent renewal: no UI]
    RT -->|no| Frame{Session cookie + iframe allowed?}
    Frame -->|yes| Silent
    Frame -->|no| Inter[Interactive sign-in: popup or redirect]
    Silent -->|interaction_required| Inter
```

</details>

**4. Where to keep tokens.**
| Client type | Recommended storage | Avoid |
|---|---|---|
| Server-side web app | Server session (encrypted cache); browser gets only an `HttpOnly; Secure; SameSite` cookie | Sending tokens to the browser |
| SPA | Backend-for-frontend (BFF) holding tokens, or short-lived tokens in memory with rotating refresh tokens | Long-lived refresh tokens in `localStorage` |
| Mobile/desktop | OS secure storage (Keychain, Keystore, DPAPI) via the auth library | Plain files, shared prefs |
| Service | Not stored: request on demand; managed identity | Secrets in code or config |

**5. Revocation reality.** A signed JWT access token stays valid until `exp`. To cut access sooner: short lifetimes, revoke the refresh token, use *Continuous Access Evaluation* where the IdP supports it (Entra: verify), or keep a deny-list for critical APIs.

## 7. Need and when to use it
Use **access tokens** for every API call; **ID tokens** only inside the client to learn the user; **refresh tokens** only for apps that must stay signed in (request `offline_access`) and can protect them; **silent authentication** for any app with a session longer than one token lifetime. **Avoid** refresh tokens in public clients that cannot store them safely, and avoid very long access-token lifetimes as a substitute for refresh.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Client library with silent renewal | MSAL (`acquireTokenSilent`, `ssoSilent`) | Amplify/Cognito SDK token refresh, AppAuth | Firebase/Identity Platform SDK, AppAuth | oidc-client-ts, AppAuth |
| Token lifetime and revocation controls | Entra token lifetime/session policies, Continuous Access Evaluation (verify), revoke sessions | Cognito token validity settings and global sign-out | Identity Platform session cookies, revoke refresh tokens | Keycloak/Okta session and token settings |
| Backend-for-frontend / app-level auth | App Service authentication (Easy Auth), Container Apps authentication, YARP BFF | ALB OIDC authentication action, Cognito hosted UI | Identity-Aware Proxy (IAP) | oauth2-proxy, Duende BFF |
| Server-side token cache | MSAL token cache backed by Redis/Cosmos | ElastiCache/DynamoDB | Memorystore/Firestore | Redis |

With Entra ID use MSAL everywhere so renewal, caching and fallback are built in; with Cognito use the maintained SDKs; for GCP-fronted web apps IAP can remove token handling from the app entirely.

## 9. How to use it (hands-on, Azure first)
1. **Inspect tokens.** Sign in to a test app and copy a *test-tenant* access token; decode it locally (for example with a small script) and list `iss`, `aud`, `exp`, `scp`. Compare with the ID token: different `aud`.
2. **Silent renewal in a SPA** (MSAL.js sketch, verify API names):
```javascript
try {
  const r = await msal.acquireTokenSilent({ scopes: ['api://<api-client-id>/orders.read'], account });
  callApi(r.accessToken);
} catch (e) {
  if (e.errorCode === 'interaction_required' || e.errorCode === 'login_required') {
    const r = await msal.acquireTokenPopup({ scopes: ['api://<api-client-id>/orders.read'] });
    callApi(r.accessToken);
  } else throw e;
}
```
3. **Server-side API validation:** accept only access tokens whose `aud` is your API; reject ID tokens.
4. **Test expiry:** set a short test lifetime, wait, confirm the app renews silently and falls back to a prompt when the refresh token is revoked.
5. **Test privacy browsers:** confirm silent sign-in still works with third-party cookie blocking (a BFF or refresh-token flow does; hidden iframes may not).
6. **Revocation drill:** revoke a user's sessions in the IdP and measure how long until each API stops accepting their access token.

## 10. Architecture patterns and a reference scenario
**Reference scenario: SPA + BFF + API.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-12-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Browser[Browser SPA] <-->|HttpOnly session cookie only| BFF[Backend-for-frontend]
    BFF <-->|code + PKCE, refresh token stored server-side| IdP[Entra ID]
    BFF -->|access token aud=orders-api| API[Orders API]
    API -->|on-behalf-of, aud=inventory-api| Inv[Inventory API]
```

</details>
The browser never sees an access or refresh token, so cross-site scripting cannot steal them; the BFF renews silently on the user's behalf.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Handle IdP unavailability: tolerate expired-token grace in non-critical paths, retry with backoff, cached keys. |
| Security | Short access tokens, refresh rotation, secure storage, reuse detection, CAE. |
| Cost Optimization | Token endpoint calls are cheap but count against IdP throttling: cache tokens until shortly before expiry. |
| Operational Excellence | Sign-in and refresh failure dashboards; alert on spikes of `invalid_grant`. |
| Performance Efficiency | Cache tokens per user and scope; avoid fetching a token per request. |

## 12. Security, governance and cost
Treat refresh tokens like passwords; encrypt token caches; never log tokens; bind sessions to device where supported (verify); require re-authentication for sensitive actions (step-up); limit scopes; set `SameSite`, `HttpOnly`, `Secure` on cookies; protect the redirect URIs (exact match).

## 13. Common pitfalls and anti-patterns
- Sending the ID token to an API.
- Storing refresh tokens in `localStorage`.
- Silent sign-in only via hidden iframes (breaks under third-party cookie blocking).
- Treating `interaction_required` as an outage.
- Very long access-token lifetimes to avoid 'annoying' logins.
- Ignoring refresh token expiry and revocation in design (users suddenly logged out).

## 14. Solution Architect decision lens
**Trade-offs:** security vs user friction: shorter tokens and step-up improve safety but need smooth silent renewal. **Stakeholder questions:** How long should a session last? What must be revocable within minutes? Which clients can store secrets safely? Do we need offline access? **Checklist:** [ ] token roles clear (ID vs access vs refresh) [ ] storage per client [ ] rotation on [ ] silent flow + interactive fallback [ ] revocation plan and time-to-revoke known [ ] step-up for sensitive actions.

## 15. Glossary
- **Access token:** shows an API what the caller may do.
- **ID token:** tells the application who signed in.
- **Refresh token:** a long-lived token used to get new access tokens.
- **`offline_access`:** the scope that asks for a refresh token.
- **Audience:** who the token is meant for; an API must refuse tokens made for others.
- **Scope:** the limits of a right: what a token or an assignment covers.
- **Rotation:** replacing a key or token regularly.
- **Reuse detection:** noticing that an old refresh token is used again, a sign of theft.
- **Silent authentication:** getting a new token without showing a sign-in page.
- **`prompt=none`:** asks the identity provider to answer without showing any page.
- **Session cookie:** the cookie that connects the browser with its session.
- **BFF:** a small server made for one user interface; it also keeps tokens out of the browser.
- **Step-up authentication:** asking for stronger proof before a sensitive action.
- **Continuous Access Evaluation:** cutting off access within minutes when something changes, such as a disabled account.
- **On-behalf-of:** an API exchanges the user's token for a new one, to call the next API for that user.
- **Revocation:** making a token or session useless before it ends.

## 16. Self-check questions and an exercise
1. Which token proves who the user is, and who should read it?
2. What does the API check on an access token?
3. Why rotate refresh tokens?
4. Why did silent sign-in stop working in Safari for an old SPA?
5. How do you sign out a user quickly if their access tokens are JWTs?
6. Where should a SPA keep its tokens?

**Exercise.** Design the token strategy for a banking SPA: lifetimes, storage, silent renewal, step-up for payments and revocation.

**Answers.** 1) ID token; read by the client app. 2) Signature, issuer, audience, expiry, scopes/roles. 3) A stolen token can be used once at most before reuse is detected. 4) Hidden iframe flows rely on third-party cookies that Safari blocks; use refresh tokens or a BFF. 5) Revoke the refresh token and session, keep access tokens short, and use CAE or a deny-list for critical APIs. 6) Ideally server-side in a BFF; otherwise short-lived in memory with rotating refresh tokens, never `localStorage` for long-lived tokens. Exercise: BFF holds tokens; access token about 10–15 minutes; rotating refresh; step-up MFA before payment; revoke on risk event; measure time-to-revoke.

## 17. Further reading
- OpenID Connect Core 1.0 ([openid.net](https://openid.net)), section on `prompt=none`
- OAuth 2.0 Security Best Current Practice ([RFC 9700](https://www.rfc-editor.org/rfc/rfc9700), verify number) and OAuth for Browser-Based Apps draft
- MSAL documentation: acquiring tokens silently (learn.microsoft.com, verify)

## 18. Gaps identified and filled
**Also covered:** token roles, refresh rotation, silent authentication techniques and failure modes, storage guidance, BFF pattern.

---
**Previous:** [SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) · **Next:** [Token issuance, scopes, audience and API access control](13-Token-Issuance-Scopes-Audience-and-API-Access-Control.md) · [Learning path](../LEARNING-PATH.md)
