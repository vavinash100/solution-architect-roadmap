# 16 Web attack vectors and defences

**Step 62 of 218** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Recognise the common web attacks and their root causes.
- Apply the standard defence for each.
- Configure security headers, CORS and CSP.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Sessions](04-Sessions-vs-JWTs.md); [Authentication, authorisation, API security](06-Authentication-Authorization-and-API-Security.md).

## 4. Why
The same few bug classes cause most web breaches. Each has a well-known structural fix; patching individual endpoints is not enough.

## 5. What it is
**Plain language.** Ways attackers abuse inputs, browsers and trust.
**Technical definition.** *SQL injection*: input changes query structure. *XSS*: attacker script runs in a victim's browser. *CSRF*: a browser sends an unintended authenticated request. *CORS*: browser rule for cross-origin reads. *SSRF*: server fetches attacker URLs. *IDOR/BOLA*: access via guessed ids.

**One idea behind most of these attacks:** the system mixes up **data** and **commands**. A name typed into a form is data. If the database runs it, it became a command (SQL injection). If the browser runs it, it became a script (XSS). The lasting fix is to keep the two apart, not to search for "bad words".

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

![Animated diagram: 6. How it works](../images/04-16-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    In[Untrusted input] --> V[Validate] --> E[Encode on output] --> Out[HTML/SQL/Shell]
    In --> P[Parameterise queries]
    Browser --> H[Headers: CSP, HSTS, SameSite]
```

</details>

### Walk through it: three attacks with the shop
**SQL injection.** The search box builds a query from text. A visitor types `' OR '1'='1`.
```text
SELECT * FROM products WHERE name = '' OR '1'='1'
```
The condition is now always true, and the whole table comes back. With a **parameter** the database receives the query and the value separately, so it searches for a product with that strange name and finds none.

**Cross-site scripting (XSS).** A customer writes a review: `Nice pen <script>...</script>`. If the page shows it unchanged, the script runs for **every** visitor, with their session. *Defence:* encode output, so that `<` is shown as a character. React, Angular and Razor do this by default. The danger is in the exceptions: `dangerouslySetInnerHTML`, `bypassSecurityTrustHtml` and `Html.Raw`. Add a Content Security Policy as a second layer.

**Cross-site request forgery (CSRF).** Asha is signed in to the shop. In another tab she opens a page with a hidden form that sends `POST /profile/email` to the shop. Her browser adds the shop's cookie by itself. *Defence:* `SameSite` cookies and an anti-forgery token that the other page cannot know.

**CORS is not a protection for your API.** It is a rule that browsers follow. A script or `curl` ignores it. Use it to decide which **websites** may read your answers, and use tokens to decide **who** may call.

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-16-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U --> FD[Front Door WAF + headers] --> App[App: encoding, parameterised SQL]
    App --> DB[(DB: least privilege user)]
    App --> Egress[Egress proxy]
```

</details>

### Worked failure walkthrough: the review that stole sessions
1. **What happened.** Reviews could contain simple HTML, so that people could write bold text. The filter removed `<script>`.
2. **The attack** used an image instead: `<img src=x onerror="...">`. No `script` tag was needed.
3. **Signal.** Several customers reported orders that they had not placed. All of them had looked at the same pen.
4. **Contain.** Hide all reviews. End all sessions, so that stolen cookies become useless.
5. **Fix.** Store the text as it is, and encode it when it is shown. If some HTML must be allowed, use a well-known cleaning library with a short list of **allowed** tags, and never a list of forbidden ones.
6. **Prevent.** `HttpOnly` cookies, a Content Security Policy that forbids inline scripts, and a test that posts `<img src=x onerror=alert(1)>` and checks that it is shown as text.

**A second failure: the firewall that was only watching.** The WAF had been in *Detection* mode since its trial, two years ago. It had recorded the attack perfectly, and stopped nothing. **Check the mode today.**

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
- **SQLi:** SQL injection: input that becomes a database command.
- **XSS:** an attacker's script runs in your page.
- **CSP:** a header that says which scripts a page may run.
- **CSRF:** another site makes your browser send a request you did not want.
- **CORS:** browser rules about which other sites may read your API's answers.
- **SSRF:** tricking a server into calling an address that the attacker chooses.
- **IDOR:** a caller changes an id in the address and sees someone else's data.
- **HSTS:** tells browsers to use only HTTPS for your site.
- **Clickjacking:** a hidden page on top makes you click something else.
- **WAF:** a firewall that filters harmful web requests.

## 16. Self-check questions and an exercise
1. Why parameterise rather than escape?
2. What does SameSite do?
3. Why can CORS `*` with credentials be dangerous?
**Exercise.** Harden a login form.
**Answers.** 1) The data is never parsed as code. 2) Limits cross-site cookie sending. 3) It can let malicious sites read authenticated responses. Exercise: parameterised queries, rate limit, secure cookie flags, CSRF token, generic errors, MFA.

## 17. Further reading
- OWASP Top 10 and Cheat Sheet Series ([owasp.org](https://owasp.org)).
- MDN: Content Security Policy ([developer.mozilla.org](https://developer.mozilla.org)).
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/): SQL injection, XSS and CSRF prevention (verify).

## 18. Gaps identified and filled
**Also covered:** Defence table, WAF modes, CORS config.

---
**Previous:** [Service and API security](15-Service-and-API-Security.md) · **Next:** [Hybrid and external identity: Entra Connect, B2B, External ID, devices](17-Hybrid-and-External-Identity-Entra-Connect-B2B-and-Devices.md) · [Learning path](../LEARNING-PATH.md)
