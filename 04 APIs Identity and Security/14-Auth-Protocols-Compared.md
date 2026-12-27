# 14 Authentication and authorisation compared: OAuth 2.0, OpenID Connect, SAML and the rest

**Step 60 of 218** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 2 h


> Information reflects December 2026. This is the summary page for the Auth And Security section.

## 1. Title and learning goals
Pick the right protocol in a design review and say why.

## 2. Level path
Beginner: sections 5 and 6. Architect: sections 7, 10 and 14.

## 3. Prerequisites
Documents [SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md), [Tokens: access, ID, refresh and silent authentication](12-Tokens-Access-ID-Refresh-and-Silent-Authentication.md) and [Token issuance, scopes, audience and API access control](13-Token-Issuance-Scopes-Audience-and-API-Access-Control.md).

## 4. Why
These names are often compared as if they were rivals. They solve different problems and are usually combined.

## 5. What it is

| Name | Kind | Question it answers | Format |
|---|---|---|---|
| **OAuth 2.0** (2.1 is a draft that tightens it) | Authorisation framework | May this app call this API? | Access token (often a JWT) |
| **OpenID Connect (OIDC)** | Sign-in layer on OAuth 2.0 | Who signed in? | ID token (JWT) |
| **SAML 2.0** | Federation and single sign-on | Who signed in, and which attributes? | Signed XML assertion |
| **WS-Federation** | Older Microsoft-era federation | Who signed in? | XML |
| **JWT** | Token format, not a protocol | n/a | Signed JSON |
| **API key** | Shared secret naming a calling app | Which app or subscription is this? | Opaque string |
| **mTLS** | Both sides present certificates | Which machine or service is connecting? | X.509 |
| **Managed identity / workload federation** | Credential-free identity for code | Which workload is this? | Leads to an OAuth token |
| **SCIM** | Account provisioning | Which accounts should exist? | REST and JSON |
| **FIDO2 / passkeys** | Phishing-resistant user authentication | Is it really this person's device? | Public-key signature |
| **LDAP / Kerberos** | Directory and on-premises network sign-in | Who is this inside the network? | Tickets, directory entries |

## 6. How it works
![Animated: SAML and OIDC sign-in side by side](../images/04-14-1.svg)

Both SAML and OIDC send the user to the identity provider and bring back a signed statement. SAML returns **XML posted through the browser**. OIDC returns a **code** that the application swaps for tokens.

### OAuth 2.0 compared with OIDC and SAML

| Point | OAuth 2.0 | OpenID Connect | SAML 2.0 |
|---|---|---|---|
| Main job | Access to APIs | Sign-in (plus API access through OAuth) | Sign-in and single sign-on |
| Result | Access token | ID token and access token | Assertion |
| Audience of the result | The API | The client app | The service provider |
| Mobile and single-page apps | Yes | Yes | Awkward |
| API calls | Designed for it | Uses OAuth's access token | Not designed for it |
| Typical user today | APIs, agents, services | New web and mobile apps | Enterprise SaaS and older line-of-business apps |

### OAuth flows: which one

| Flow | Use for | Status |
|---|---|---|
| Authorization code + PKCE | Web, mobile, single-page apps | Use |
| Client credentials | Service to service | Use |
| On-behalf-of / token exchange | API calling an API for a user | Use |
| Device code | TVs and command-line tools with no browser | Use only when needed; restrict it, as it is abused in phishing |
| Refresh token | Renew access without a new sign-in | Use with rotation |
| Implicit | Old single-page apps | Do not use |
| Resource owner password | App collects the password | Do not use |

## 7. Need and when to use it

| Your situation | Choose |
|---|---|
| New web or mobile application needs sign-in | OIDC with code + PKCE |
| Buy a SaaS product that only speaks SAML | SAML through Entra enterprise applications |
| Application calls an API for a user | OAuth 2.0 delegated scopes |
| Service calls a service | Managed identity or client credentials |
| Partner calls your API | Client credentials with certificate; an API key only to add metering |
| Very sensitive service traffic | Token **and** mTLS |
| Create and remove accounts in SaaS automatically | SCIM |
| Stop password phishing | Passkeys or FIDO2 security keys |
| Legacy Windows application | Kerberos, then modernise or publish through Entra application proxy |

**Do not** use an API key to identify a user, an ID token to call an API, or plain OAuth to decide who a user is.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Workforce identity and SSO | Entra ID | IAM Identity Center | Cloud Identity | Okta, Ping |
| Customer identity | Entra External ID | Cognito | Identity Platform | Auth0, Keycloak |
| Workload identity | Managed identity | IAM roles | Service accounts | SPIFFE |
| API keys and metering | API Management subscriptions | API Gateway usage plans | Apigee, API keys | Kong |

## 9. How to use it (hands-on, Azure first)
1. List your applications and mark each as sign-in, API access or both.
2. For each, note what it supports: OIDC, SAML, or neither.
3. Register OIDC apps under **App registrations**; add SAML apps under **Enterprise applications**.
4. Turn on SCIM provisioning where the SaaS supports it.
5. Apply Conditional Access and phishing-resistant methods to administrators first.

## 10. Architecture patterns and a reference scenario
**Scenario.** Staff use a new React portal (OIDC), a purchased HR product (SAML) and a nightly job (managed identity). The portal calls APIs with access tokens (OAuth). SCIM creates HR accounts. One identity provider, one place to disable a leaver.

### Worked failure walkthrough: Monday morning, nobody can sign in
1. **What happened.** At 00:00 on Monday, 2,000 employees could no longer open the HR system. Everything else worked.
2. **Signal.** The error says "invalid signature". Only applications that use **SAML** are affected.
3. **Why.** The certificate with which the identity provider signs had expired. With OIDC, applications fetch new keys by themselves. With SAML, someone must install the new certificate on both sides.
4. **Contain.** Create a new certificate, give it to the HR provider, and use the emergency account until then.
5. **Fix.** Add the new certificate *beside* the old one some weeks before the end, if the application allows two.
6. **Prevent.** A list of all SAML applications with their end dates, an alert 60 days before, and an owner for each. For new applications, prefer OIDC.

## 11. Well-Architected view

| Pillar | Point |
|---|---|
| Security | Standard protocols, no passwords in your apps, phishing-resistant methods |
| Reliability | The identity provider is critical; keep emergency access accounts |
| Operational Excellence | Track certificate and secret expiry, SAML signing certificates above all |
| Cost Optimization | Check current pricing for premium identity features |

## 12. Security, governance and cost
Validate issuer, audience, signature and lifetime in every protocol. Use exact redirect URIs. Record an owner for every application registration.

## 13. Common pitfalls and anti-patterns
- "We use JWT for authentication": JWT is only a format.
- An expired SAML certificate locking everyone out.
- Building your own identity server without a team to run it.
- One shared app registration for many applications.

## 14. Solution Architect decision lens
**Ask:** Who is the caller (person, app, device)? Is it signing in or calling an API? What does the existing product support? How are leavers removed? **Checklist:** [ ] protocol per app [ ] flow per client [ ] no implicit or password flow [ ] provisioning [ ] certificate expiry alerts.

## 15. Glossary
- **IdP (identity provider):** the system that signs people in, such as Entra ID.
- **SP (service provider):** the application that trusts the identity provider, in SAML words.
- **RP (relying party):** the application that trusts the identity provider.
- **Assertion:** a signed statement about who signed in.
- **PKCE:** a one-time secret that protects the sign-in code from being stolen.
- **SSO:** single sign-on: sign in once and use many applications.
- **SCIM:** a standard for creating and removing accounts automatically.
- **FIDO2:** the open standard behind security keys and passkeys.
- **mTLS:** both sides of a connection show a certificate.
- **Federation:** trusting another organisation's identity system.

## 16. Self-check questions and an exercise
1. Is OAuth 2.0 a sign-in protocol?
2. When would you still choose SAML?
3. What does SCIM do that SSO does not?

**Exercise.** A partner's staff must sign in to your app with their own accounts. Design it.

**Answers.** 1) No; OIDC adds sign-in. 2) When the product or partner supports only SAML. 3) It creates, updates and removes accounts. **Exercise:** federate the partner's identity provider through Entra External ID or B2B collaboration, OIDC to your app, authorise by your own roles, and agree how access is removed.

## 17. Further reading
- [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749), [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636), [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519); OpenID Connect Core; SAML 2.0 (OASIS)
- OAuth 2.0 Security Best Current Practice ([RFC 9700](https://www.rfc-editor.org/rfc/rfc9700))

## 18. Gaps identified and filled
**Also covered:** one comparison, flow choice, SCIM, passkeys, mTLS, workload identity and legacy protocols.

---
**Previous:** [Token issuance, scopes, audience and API access control](13-Token-Issuance-Scopes-Audience-and-API-Access-Control.md) · **Next:** [Service and API security](15-Service-and-API-Security.md) · [Learning path](../LEARNING-PATH.md)
