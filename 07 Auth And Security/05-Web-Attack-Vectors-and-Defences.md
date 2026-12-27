# 05 Web attack vectors and defences

**Step 59 of 204** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Recognise the common web attacks and their root causes.
- Apply the standard defence for each.
- Configure security headers, CORS and CSP.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[02 Sessions](02-Sessions-vs-JWTs.md); [API Design 04](../06%20API%20Design/04-Authentication-Authorization-and-API-Security.md).

## 4. Why
The same few bug classes cause most web breaches. Each has a well-known structural fix; patching individual endpoints is not enough.

## 5. What it is
**Plain language.** Ways attackers abuse inputs, browsers and trust.
**Technical definition.** *SQL injection*: input changes query structure. *XSS*: attacker script runs in a victim's browser. *CSRF*: a browser sends an unintended authenticated request. *CORS*: browser rule for cross-origin reads. *SSRF*: server fetches attacker URLs. *IDOR/BOLA*: access via guessed ids.

## 6. How it works
| Attack | Root cause | Defence |
|---|---|---|
| SQLi | String-built queries | Parameterised queries/ORM, least-privilege DB user |
| XSS | Unencoded output | Context-aware output encoding, CSP, sanitise HTML, HttpOnly cookies |
| CSRF | Cookies sent automatically | SameSite cookies, anti-forgery tokens, check Origin |
| CORS misconfig | `*` with credentials | Explicit allow-list of origins |
| SSRF | Server-side fetch | Allow-list, block internal ranges and metadata IP, no redirects |
| IDOR | Missing object check | Authorise per object; opaque ids |
| Clickjacking | Framing | `frame-ancestors` CSP / `X-Frame-Options` |
Security headers: `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`.

![Animated diagram: 6. How it works](../images/07-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    In[Untrusted input] --> V[Validate] --> E[Encode on output] --> Out[HTML/SQL/Shell]
    In --> P[Parameterise queries]
    Browser --> H[Headers: CSP, HSTS, SameSite]
```

</details>

## 7. Need and when to use it
All web apps and APIs. Layer defences: code fix first, WAF as a safety net.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| WAF | Front Door WAF, Application Gateway WAF (OWASP/DRS rule sets) | AWS WAF | Cloud Armor | ModSecurity, Cloudflare |
| DAST | OWASP ZAP in pipeline | same | same | Burp, ZAP |
| Header tooling | Front Door rules engine, APIM policies | CloudFront response headers policy | Cloud CDN headers | NGINX |

## 9. How to use it (hands-on, Azure first)
1. Parameterised query:
```csharp
cmd.CommandText = "SELECT * FROM users WHERE email=@e"; cmd.Parameters.AddWithValue("@e", email);
```
2. Enable WAF in Prevention mode on Front Door after a Detection-mode trial.
3. Add headers in Front Door rules engine: HSTS, nosniff, referrer-policy, CSP (start with report-only).
4. CORS in ASP.NET Core: `WithOrigins("https://app.example.com").AllowCredentials()`.
5. Run ZAP baseline scan against staging (see DevSecOps).
- AWS: WAF managed rule groups. GCP: Cloud Armor preconfigured WAF rules.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U --> FD[Front Door WAF + headers] --> App[App: encoding, parameterised SQL]
    App --> DB[(DB: least privilege user)]
    App --> Egress[Egress proxy]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Injection can destroy data. |
| Security | Core. |
| Cost | WAF rule costs vs breach cost. |
| Operations | WAF log tuning; false positives. |
| Performance | Header and rule overhead is small. |

## 12. Security, governance and cost
Regular scans; track findings to closure; patch frameworks; CSP reports to a collector.

## 13. Common pitfalls and anti-patterns
- Blacklist filtering instead of encoding/parameterisation.
- `Access-Control-Allow-Origin: *` with credentials.
- Disabling the WAF on first false positive instead of tuning.
- Rendering user HTML without sanitising.

## 14. Solution Architect decision lens
**Trade-offs:** strict CSP vs developer friction. **Ask:** Third-party scripts? Legacy code? **Checklist:** [ ] parameterised data access [ ] output encoding [ ] CSRF defence [ ] headers [ ] WAF [ ] scans.

## 15. Glossary
SQLi; XSS; CSP; CSRF; CORS; SSRF; IDOR; HSTS; clickjacking; WAF.

## 16. Self-check questions and an exercise
1. Why parameterise rather than escape?
2. What does SameSite do?
3. Why can CORS `*` with credentials be dangerous?
**Exercise.** Harden a login form.
**Answers.** 1) The data is never parsed as code. 2) Limits cross-site cookie sending. 3) It can let malicious sites read authenticated responses. Exercise: parameterised queries, rate limit, secure cookie flags, CSRF token, generic errors, MFA.

## 17. Further reading
- OWASP Top 10 and Cheat Sheet Series (owasp.org).
- MDN: Content Security Policy (developer.mozilla.org).

## 18. Gaps identified and filled
**Also covered:** Defence table, WAF modes, CORS config.

---
**Previous:** [Service and API security](04-Service-and-API-Security.md) · **Next:** [Hybrid and external identity: Entra Connect, B2B, External ID, devices](../01%20Cloud%20Architecture%20Foundations/16-Hybrid-and-External-Identity-Entra-Connect-B2B-and-Devices.md) · [Learning path](../LEARNING-PATH.md)
