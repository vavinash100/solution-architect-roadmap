# 11 SSO, SAML, OAuth 2.0, OpenID Connect, JWT and API keys: what, why, when and how they differ

**Step 57 of 219** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 4 h


> Information reflects December 2026. Builds on [Authentication and security documents](../TOPICS.md#auth-and-security) in this folder. document written from standards (RFC 6749, RFC 7519, RFC 7636, OpenID Connect Core) and Azure/AWS/GCP practice; I did not web-check vendor details this round, so lifetimes and product names marked "verify" must be confirmed.

## 1. Title and learning goals
- Explain authentication vs authorisation in plain words.
- Tell SSO, SAML, OAuth 2.0, OpenID Connect (OIDC), JWT and API keys apart: what each is, why it exists and when to use it.
- Pick the right method for a web app, SPA, mobile app, API, service-to-service call and partner integration.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Sessions vs JWTs](04-Sessions-vs-JWTs.md) and [OAuth2, OIDC and access control](05-OAuth2-OIDC-and-Access-Control.md) help; none is required.

## 4. Why
These words are mixed up in almost every project: people say 'we use OAuth for login' (OAuth alone does not log anyone in) or 'we use JWT' (a token format, not a login method). Picking the wrong one causes real security holes. Most architecture reviews need you to say in one minute which mechanism a flow uses and why.

## 5. What it is
**The airport analogy (novice).**
- *Authentication (AuthN)* = showing your passport at the desk: 'who are you?'.
- *Authorisation (AuthZ)* = the boarding pass that says which gate and flight you may use: 'what may you do?'.
- *SSO* = one passport check at the airport entrance, then every shop and lounge trusts the stamp.
- *OAuth 2.0* = a valet key: you let an app act for you with limited rights without giving it your house key (password).
- *OpenID Connect (OIDC)* = the passport photo page added on top of the valet key, so the app also learns who you are.
- *JWT* = the format of the paper pass: a signed card anyone can read but nobody can forge.
- *API key* = a badge for a program (not a person): identifies the caller app, nothing more.

**Definitions.**
| Term | What it is | Answers | Typical format |
|---|---|---|---|
| Authentication | Proving identity (password, MFA, passkey, certificate) | Who are you? | n/a |
| Authorisation | Deciding allowed actions (roles, scopes, policies) | What may you do? | n/a |
| SSO | Experience/capability: one sign-in, many apps | Do I sign in again? | Implemented with SAML or OIDC |
| SAML 2.0 | XML-based federation protocol for web SSO (enterprise, older) | Who signed in? | XML assertion |
| OAuth 2.0 | Delegated authorisation framework | What may this app do for me? | Access token (opaque or JWT) |
| OIDC | Identity layer on OAuth 2.0 | Who signed in? | ID token (JWT) |
| JWT | Compact signed token format (RFC 7519) | (a container) | `header.payload.signature` |
| API key | Static secret identifying an application/project | Which app is calling? | Random string |

## 6. How it works
**1. Who talks to whom.** Every modern sign-in has the same actors: the *user*, the *client app*, the *identity provider (IdP, e.g. Microsoft Entra ID)* and the *resource/API*.
![Animated diagram: 6. How it works](../images/04-11-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[User] -->|1. wants to use| App[Client app]
    App -->|2. redirect to sign in| IdP[Identity provider: Entra ID, Okta, Google]
    U -->|3. proves identity: password, MFA, passkey| IdP
    IdP -->|4. gives tokens| App
    App -->|5. calls with access token| API[Resource server / API]
    API -->|6. checks token| API
```

</details>

**2. SSO in one picture.** Sign in once at the IdP; each later app just asks the IdP, which already knows you.
![Animated diagram: 6. How it works](../images/04-11-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant A as App A
    participant B as App B
    participant I as IdP
    U->>A: open App A
    A->>I: redirect: who is this?
    I->>U: sign-in page (first time only)
    U->>I: credentials + MFA
    I->>A: token / assertion
    Note over I: IdP now holds a session cookie
    U->>B: open App B
    B->>I: redirect: who is this?
    I-->>B: already signed in: token, no prompt
```

</details>

**3. OAuth 2.0 authorisation code flow with PKCE (the standard user flow).**
![Animated diagram: 6. How it works](../images/04-11-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant C as Client app
    participant I as Authorisation server (IdP)
    participant R as API
    C->>C: create secret code_verifier, hash it to code_challenge
    C->>I: redirect: client_id, scope, redirect_uri, code_challenge
    U->>I: sign in + consent
    I->>C: redirect back with one-time code
    C->>I: send code + code_verifier
    I-->>C: access token (+ ID token if openid, + refresh token if allowed)
    C->>R: API call with Authorization: Bearer access_token
    R-->>C: data
```

</details>
PKCE (RFC 7636) stops a thief who steals the one-time code from using it: only the real client knows the verifier.

**4. Choosing the OAuth flow ('grant').**
| Situation | Flow | Notes |
|---|---|---|
| Web app, SPA, mobile/desktop app with a user | Authorization Code + PKCE | The default today for all public and confidential clients |
| Service/daemon with no user | Client Credentials | App identity only; prefer managed identity or workload identity federation over secrets |
| TV, CLI, IoT without browser | Device Code | User approves on another device |
| Exchange a user token for a downstream API | On-Behalf-Of / token exchange | Middle-tier API calls another API as the user |
| Obsolete | Implicit, Resource Owner Password | Do not use; OAuth 2.1 drafts remove them (verify status) |

**5. OIDC adds three things to OAuth:** the `openid` scope, an **ID token** (a JWT about the user: `sub`, `iss`, `aud`, `exp`, `nonce`, maybe `name`, `email`) and standard endpoints (`/.well-known/openid-configuration` discovery, `userinfo`, JWKS keys).

**6. JWT structure and validation.**
![Animated diagram: 6. How it works](../images/04-11-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    H[Header: alg RS256, kid] --- P[Payload: iss, sub, aud, exp, iat, scp/roles] --- S[Signature by IdP private key]
    API[API receives JWT] --> V1[Verify signature using IdP public keys JWKS] --> V2[Check iss, aud, exp, nbf] --> V3[Check scopes/roles] --> OK[Allow]
```

</details>
A JWT is signed (integrity), not encrypted by default: anyone can read the payload, so never put secrets in it.

**7. API keys.** A long random string sent in a header (`x-api-key`, not in the URL). It tells the API *which application* is calling so it can meter, rate limit and block it. It does **not** identify a user, cannot express fine-grained permissions, never expires unless you rotate it, and is leaked easily (code, logs, browsers).
![Animated diagram: 6. How it works](../images/04-11-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    App[Client app] -->|x-api-key: ***| GW[API gateway] --> Chk{Key valid + plan allows?}
    Chk -->|yes| Back[Backend] 
    Chk -->|no| R401[401 / 429]
```

</details>

**8. The eight authentication methods side by side (match the proof to the trust boundary).** They are API keys, Basic Auth, Bearer tokens, JWT, OAuth 2.0, OIDC, HMAC and mutual TLS. The rule: pick the *proof* that fits who is calling and how much you trust the network between you.
| # | Method | What the client sends | What it proves | Strength | Weakness / watch-out | Typical use |
|---|---|---|---|---|---|---|
| 1 | API key | Static key every request | Which app is calling | Very simple; easy to meter and rate limit | A leaked key is full access until rotated; no user identity | Identify, rate-limit and meter apps |
| 2 | Basic Auth | `Authorization: Basic base64(user:pass)` | Knows the password | Built into every client | Base64 is *encoding, not encryption*: only safe over HTTPS; password travels on every call | Legacy systems, quick internal tools; avoid for new designs |
| 3 | Bearer token | `Authorization: Bearer <token>` | Holds a token from an earlier login | Log in once, carry a token | Whoever *holds* it wins until expiry: short expiry + deny-list | Most modern APIs (access tokens are bearer tokens) |
| 4 | JWT | A signed token carrying claims (`id`, `role`, `exp`) | Issuer signed these claims | Stateless: verify the signature, no database call | Hard to revoke early (needs state: deny-list/short lifetimes) | Stateless auth at scale |
| 5 | OAuth 2.0 | Access token obtained by delegation | The user allowed this app limited access | Password never leaves home; app acts on your behalf | Complex; several flows to choose from | Delegated access to APIs |
| 6 | OpenID Connect | ID token + access token | Who the user is (ID) and what they may do (access) | Standard login and SSO | Built on OAuth: needs correct validation of `iss`, `aud`, `nonce` | Login, SSO, federation |
| 7 | HMAC signing | Request body/headers + signature made with a shared secret | The sender has the secret *and* the message was not changed | Proves origin and integrity; secret never travels | Both sides must hold the secret; add timestamp + nonce against replay | Webhooks, payment and cloud APIs (for example AWS Signature V4 style) |
| 8 | Mutual TLS (mTLS) | Client certificate during the TLS handshake | Both sides hold certificates from a trusted CA | Strong machine identity in both directions | Operationally heavy: issuing, rotating, revoking certificates | Service-to-service trust, zero-trust, regulated partners |

**Request signing (HMAC) in one picture:**
![Animated diagram: 6. How it works](../images/04-11-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: Both hold the shared secret, it is never sent
    C->>C: signature = HMAC(secret, method + path + timestamp + body)
    C->>S: request + timestamp + signature
    S->>S: recompute HMAC with own copy of the secret
    alt signatures match and timestamp is fresh
        S-->>C: 200 OK
    else mismatch or old timestamp
        S-->>C: 401 Unauthorized
    end
```

</details>
**Mutual TLS in one picture:**
![Animated diagram: 6. How it works](../images/04-11-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant A as Service A (client)
    participant B as Service B (server)
    A->>B: ClientHello
    B-->>A: server certificate (issued by trusted CA)
    A->>A: verify server certificate
    B->>A: request client certificate
    A-->>B: client certificate + proof of private key
    B->>B: verify client certificate against trusted CA
    Note over A,B: Both directions verified: encrypted channel opens
    A->>B: API request over the mutually authenticated channel
```

</details>
**Which of the eight fits which boundary?**
![Animated diagram: 6. How it works](../images/04-11-8.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    Start[Who is calling across which boundary?] --> H{Human user?}
    H -->|yes| U[OIDC for login + OAuth 2.0 access tokens, JWT as format]
    H -->|no| N{How much do you trust the network and the caller?}
    N -->|low trust, external developer| K[API key for identity and quota, plus OAuth if user data]
    N -->|webhook or payment-style integrity needed| M[HMAC signature with timestamp]
    N -->|internal services, zero trust| T[mTLS, or managed identity / workload identity]
    N -->|legacy system only supports it| B[Basic Auth over HTTPS only, plan to replace]
```

</details>

## 7. Need and when to use it
**Decision flow (start here).**
![Animated diagram: 7. Need and when to use it](../images/04-11-9.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    Q1{Is a human user signing in?} -->|yes| Q2{Users from your company or customers?}
    Q1 -->|no, a program calls an API| Q5{Same cloud / managed platform?}
    Q2 -->|workforce| WF[OIDC with Entra ID, SAML only if the app cannot do OIDC, gives SSO]
    Q2 -->|customers or partners| CU[OIDC with customer identity: Entra External ID, Cognito, Identity Platform, Auth0]
    WF & CU --> Q3{Does the app also call APIs for the user?}
    Q3 -->|yes| AC[Authorization Code + PKCE: ID token for login, access token for APIs]
    Q3 -->|no| LOGIN[OIDC login only]
    Q5 -->|yes| MI[Managed identity: no secret at all]
    Q5 -->|no| Q6{Partner or external developer?}
    Q6 -->|enterprise partner| CC[OAuth Client Credentials with certificate or federated credential]
    Q6 -->|public/simple developer API| AK[API key at the gateway for identification + quota, plus OAuth if data is user-specific]
```

</details>
**Use / avoid summary.**
| Mechanism | Use when | Avoid when |
|---|---|---|
| SSO (via OIDC/SAML) | Staff or customers use several apps; you want central MFA, offboarding and audit | Apps must be completely isolated |
| SAML 2.0 | Legacy or packaged enterprise SaaS only supports it | Building new apps, mobile/SPA (XML, heavy) |
| OAuth 2.0 | An app needs limited access to an API on behalf of a user, or app-to-app access | Using it alone for login (no identity) |
| OIDC | You need to know who signed in (login, SSO) | Pure machine-to-machine (no user) |
| JWT | Stateless validation of claims across services | You need instant revocation without extra checks; huge claims; storing secrets |
| API key | Identify and meter an application; low-risk read APIs; internal tooling | Protecting user data, money movement, anything needing user identity or least privilege |
| Session cookie | Classic server-rendered web app on one domain | Mobile/third-party API clients ([Sessions vs JWTs](04-Sessions-vs-JWTs.md)) |
| Basic Auth | Legacy system or quick internal tool, always over HTTPS | Anything new, anything user-facing, anywhere TLS is not guaranteed |
| HMAC request signing | Webhooks, payment and cloud-style APIs where tampering matters | Browsers or public clients (the secret cannot be hidden) |
| Mutual TLS | Service-to-service, zero trust, regulated partners | Many unmanaged clients (certificate handling is heavy) |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Identity provider (OIDC/SAML/SSO) | Microsoft Entra ID (workforce), Entra External ID (customers; Azure AD B2C is closed to new customers) | IAM Identity Center (workforce), Amazon Cognito (customers) | Cloud Identity / Workforce Identity Federation, Identity Platform (customers) | Okta, Auth0, Keycloak, Ping |
| Client libraries | MSAL (JS, .NET, Python, Java, mobile) | Amplify, Cognito SDKs, any OIDC library | Firebase/Identity Platform SDKs, any OIDC library | oidc-client-ts, AppAuth, Spring Security |
| JWT validation at the gateway | API Management `validate-jwt` policy, App Service authentication | API Gateway JWT/Lambda authorizers, ALB OIDC auth | API Gateway, Apigee, Cloud Endpoints, IAP | Envoy jwt_authn, Kong, NGINX |
| Machine identity (no secret) | Managed identities, workload identity federation | IAM roles (instance/task/IRSA) | Service accounts + workload identity | SPIFFE/SPIRE |
| Mutual TLS / client certificates | API Management and Application Gateway client certificate validation; service mesh mTLS on AKS (verify) | API Gateway mutual TLS (custom domains), ALB mutual authentication, App Mesh/service mesh (verify) | Cloud Load Balancing mTLS, Certificate Authority Service, Cloud Service Mesh (verify) | Envoy, Istio, Linkerd, SPIFFE/SPIRE |
| HMAC request signing | Implemented in code or APIM policy; storage account SAS tokens are a related signed-URL mechanism | Signature Version 4 on AWS APIs (built in) | Signed URLs / HMAC keys for Cloud Storage (verify) | Webhook signatures (Stripe, GitHub style) |
| API keys | API Management subscription keys (identify caller, rate limit) | API Gateway API keys + usage plans (for metering, not authentication) | API keys (restrictable by API/referrer), Apigee API products | Kong key-auth |

**Choose Azure** when workforce identity is already Entra ID: you get SSO, Conditional Access and managed identities together. **Choose AWS** (Cognito/IAM Identity Center) for AWS-native apps, but note Cognito's customer-identity features differ from Entra External ID. **Choose GCP** (IAP, Identity Platform) when apps sit behind Google's global load balancer. Keep OIDC/OAuth standards in code so providers can change.

## 9. How to use it (hands-on, Azure first)
1. **Register a web app in Entra ID** (portal → Entra ID → App registrations → New): set the redirect URI to `https://localhost:5001/signin-oidc` (lab only), choose single-tenant, note `<tenant-id>` and `<client-id>` (placeholders).
2. **Add login with OIDC** (any language; MSAL or a middleware library) using Authorization Code + PKCE. Do not use the implicit flow.
3. **Protect an API:** register the API, expose a scope such as `orders.read`, require it in code and at the gateway:
```xml
<!-- API Management inbound policy sketch (verify names) -->
<validate-jwt header-name="Authorization" failed-validation-httpcode="401">
  <openid-config url="https://login.microsoftonline.com/<tenant-id>/v2.0/.well-known/openid-configuration" />
  <audiences><audience><api-client-id></audience></audiences>
  <required-claims><claim name="scp" match="any" separator=" "><value>orders.read</value></claim></required-claims>
</validate-jwt>
```
4. **Service to service:** give the calling app a managed identity and call the API with a token for the API's audience; no secrets.
5. **API key (only where justified):** in API Management create a Product requiring a subscription, give each partner their own key, set rate limits, rotate yearly.
6. **Test:** decode a token at jwt.ms (never paste production tokens into unknown sites) and check `aud`, `iss`, `exp`, `scp`.
- AWS: Cognito user pool + app client (code + PKCE), API Gateway JWT authoriser. GCP: Identity Platform + API Gateway/Apigee JWT verification.

## 10. Architecture patterns and a reference scenario
**Reference scenario: customer web portal with partner API.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-11-10.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Cust[Customers] -->|OIDC login, code + PKCE| SPA[Web app]
    Staff[Staff] -->|SSO via Entra ID + MFA| Admin[Admin portal]
    SPA -->|access token aud=orders-api| GW[API gateway: validate-jwt, rate limits]
    Partner[Partner system] -->|client credentials with certificate + API key for metering| GW
    GW --> Orders[Orders API] -->|managed identity| DB[(Database)]
    IdP[Entra ID + External ID] -.issues tokens.-> SPA & Admin & Partner
```

</details>
Pattern notes: browsers talk to a *backend-for-frontend* or use PKCE with short-lived tokens; every API validates tokens itself (defence in depth) even behind a gateway.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Identity provider outage is a dependency: cache JWKS keys, keep break-glass accounts, plan token lifetimes. |
| Security | Short-lived tokens, PKCE, MFA, least-privilege scopes, no implicit flow, no secrets in front ends. |
| Cost Optimization | IdP licences, per-authentication or monthly-active-user pricing for customer identity (check current pricing). |
| Operational Excellence | Central policy (Conditional Access), audit logs of sign-ins, key and certificate rotation runbooks. |
| Performance Efficiency | Validate JWTs locally with cached keys (no call to the IdP per request). |

## 12. Security, governance and cost
Validate `iss`, `aud`, `exp`, signature and algorithm (reject `none`); never accept ID tokens as API credentials; store API keys hashed, send them in headers, scope and rotate them; require TLS everywhere; apply rate limits and anomaly alerts; log sign-ins and token failures without logging tokens.

## 13. Common pitfalls and anti-patterns
- Saying 'OAuth login' when no identity layer (OIDC) is used.
- Using an ID token to call an API.
- Using API keys as the only protection for user data.
- Trusting the JWT payload without verifying the signature, issuer and audience.
- Long-lived tokens in local storage of a browser.
- Different apps each running their own password database instead of SSO.

## 14. Solution Architect decision lens
**Trade-offs:** security and user experience vs implementation effort: SSO and OIDC cost setup time but remove password sprawl; API keys are easy but weak. **Stakeholder questions:** Who are the callers (staff, customers, partners, machines)? What data do APIs expose? What must be revocable instantly? Which apps can only speak SAML? **Checklist:** [ ] one IdP for each population [ ] code + PKCE for user flows [ ] managed identity for services [ ] token validation at API and gateway [ ] API keys only for identification and metering [ ] lifetimes and rotation defined.

## 15. Glossary
- **Authentication:** proving who you are.
- **Authorisation:** deciding what you may do.
- **IdP:** the system that signs people in, such as Entra ID.
- **SSO:** single sign-on: sign in once and use many applications.
- **SAML assertion:** the signed XML document that says who signed in.
- **OAuth 2.0:** the standard for letting an application act with limited rights.
- **OIDC:** OpenID Connect: the standard for signing people in, built on OAuth 2.0.
- **Access token:** shows an API what the caller may do.
- **ID token:** tells the application who signed in.
- **Scope:** the limits of a right: what a token or an assignment covers.
- **Claim:** one fact inside a token, such as the user's id.
- **Audience (`aud`):** who the token is meant for; an API must refuse tokens made for others.
- **Issuer (`iss`):** who made the token.
- **JWT:** JSON Web Token: a signed text with facts about the caller.
- **JWKS:** the public keys that are used to check token signatures.
- **PKCE:** a one-time secret that protects the sign-in code from being stolen.
- **Client credentials:** the way a service signs in as itself, with no user.
- **API key:** a secret text that identifies the calling application, not the user.
- **Bearer token:** whoever holds it can use it, like cash.
- **Consent:** agreeing that an application may use certain rights.

## 16. Self-check questions and an exercise
1. Is OAuth 2.0 an authentication protocol? Why or why not?
2. Why must an API reject an ID token?
3. SAML or OIDC for a new mobile app?
4. Why is an API key not enough to protect a customer's order history?
5. What makes a JWT trustworthy?
6. Which flow does a nightly batch job without a user use?

**Exercise.** A company has an HR portal (SAML only), a new React app, a mobile app and a partner integration. Draw which mechanism each uses and where tokens are validated.

**Answers.** 1) No: OAuth authorises access; OIDC adds authentication. 2) It is meant for the client app (audience = the client), not the API, and mixing them lets tokens be replayed against wrong services. 3) OIDC with Authorization Code + PKCE; SAML is XML-based and awkward on mobile. 4) A key identifies an app, not the user, cannot limit data per user and is easily leaked. 5) A valid signature from a trusted issuer, correct audience, unexpired, plus required claims. 6) Client Credentials (or better, a managed identity). Exercise: HR portal → SAML via Entra enterprise app (SSO); React and mobile → OIDC code + PKCE; partner → client credentials with certificate (+ API key for metering); tokens validated by gateway and APIs.

## 17. Further reading
- [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) (OAuth 2.0), [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) (PKCE), [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) (JWT), OpenID Connect Core 1.0 ([openid.net](https://openid.net))
- Microsoft identity platform documentation ([learn.microsoft.com/entra/identity-platform](https://learn.microsoft.com/entra/identity-platform), verify)
- OAuth 2.1 draft status ([oauth.net/2.1](https://oauth.net/2.1), verify)

## 18. Gaps identified and filled
**Also covered:** SSO/SAML, the decision flows, HMAC replay protection (timestamp and nonce), novice analogies and sequence diagrams, cloud mapping. Source nuance: the grid shows 'Bearer tokens' and 'JWT' as separate methods; here a JWT is the *format* and bearer is how it is *carried*, so a JWT access token is both.

**Audience note:** version 2.0 access tokens carry the API client ID in `aud`; see [Token issuance and access control](13-Token-Issuance-Scopes-Audience-and-API-Access-Control.md) and [Protocols compared](14-Auth-Protocols-Compared.md).

**See also:** [worked example](../06%20Integration%20and%20Microservices/15-Microservices-on-App-Service-Gateway-APIM-and-Service-to-Service-Auth.md) for managed identity, app roles, APIM and Front Door on App Service.

---
**Previous:** [API architecture styles: SOAP, REST, GraphQL, gRPC, WebSocket, Webhook](10-API-Architecture-Styles-SOAP-REST-GraphQL-gRPC-WebSocket-Webhook.md) · **Next:** [Tokens: access, ID, refresh and silent authentication](12-Tokens-Access-ID-Refresh-and-Silent-Authentication.md) · [Learning path](../LEARNING-PATH.md)
