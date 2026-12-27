# 14 Front-end architecture decisions: sign-in, BFF, performance, accessibility and hosting

**Step 74 of 204** · [Stage 5: Building applications](../LEARNING-PATH.md#stage-5-building-applications) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
Make and defend the front-end decisions that a Solution Architect is asked about.

## 2. Level path
Architect. Read after steps 71 to 73.

## 3. Prerequisites
[React](12-React-Essentials-for-Architects.md) or [Angular](13-Angular-Essentials-for-Architects.md); [Tokens: access, ID, refresh and silent authentication](../04%20APIs%20Identity%20and%20Security/11-Tokens-Access-ID-Refresh-and-Silent-Authentication.md).

## 4. Why
Framework choice gets the attention. Sign-in, API shape, speed and ownership cause most of the later cost.

## 5. What it is

| Decision | Options |
|---|---|
| Rendering | CSR, SSR, SSG, mixed |
| Token handling | In the browser, or in a backend-for-frontend |
| API shape | Call services directly, through a gateway, or through a BFF |
| Team split | One application, modular monolith, micro-frontends |
| Hosting | Static, or a running server |

**BFF (backend for frontend):** a small server you own that serves one front end, holds the tokens and combines calls.

## 6. How it works
![Animated: a backend-for-frontend keeps tokens out of the browser](../images/05-14-1.svg)

1. The user signs in; the BFF completes the flow with Entra ID.
2. The browser receives only a session cookie (`HttpOnly`, `Secure`, `SameSite`).
3. The browser calls the BFF.
4. The BFF attaches an access token and calls the APIs.
5. It returns just the data the screen needs.

Cookies bring cross-site request forgery (CSRF) risk, so use anti-forgery protection for requests that change data.

### In short: offline-first, PWA and localisation
- **Progressive web app (PWA):** a website that can be installed and work offline using a *service worker*. Choose it when you need reach and only light device features.
- **Native or cross-platform app** (.NET MAUI, React Native, Flutter): choose it for heavy device use, background work or store presence.
- **Offline-first:** save to a local database, show the result at once, and send changes from a queue when the network returns. Give each change a unique id so that a resend is harmless. Decide the conflict rule early: last write wins, merge, or ask the user.
- **Localisation:** keep text out of code, store times in UTC, format dates, numbers and money by locale, allow text to grow, and support right-to-left scripts if needed. This is much harder to add later.

## 7. Need and when to use it

| Situation | Choose |
|---|---|
| Internal tool, low risk | SPA with Authorization Code and PKCE |
| Money, health or personal data | BFF |
| One screen needs many services | BFF or an aggregating API |
| Several independent teams, one portal | Modular application first; micro-frontends only if release independence is essential |
| Public content that must be found | SSR or SSG |

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Static front end | Static Web Apps | Amplify, S3 with CloudFront | Firebase Hosting | Cloudflare Pages |
| BFF | Container Apps, App Service, Functions (.NET with YARP) | Lambda, Amazon ECS Express Mode | Cloud Run | Any server framework |
| Edge and firewall | Front Door with WAF | CloudFront with AWS WAF | Cloud CDN with Cloud Armor | Cloudflare |
| Real-user monitoring | Application Insights | CloudWatch RUM | Firebase Performance | Sentry, Datadog |

## 9. How to use it (hands-on, Azure first)
1. Deploy a build to Static Web Apps from a repository; use the preview environment on each pull request.
2. Set routes and security headers in `staticwebapp.config.json`:
```json
{
  "navigationFallback": { "rewrite": "/index.html", "exclude": ["/assets/*"] },
  "globalHeaders": {
    "Content-Security-Policy": "default-src 'self'; connect-src 'self' https://login.microsoftonline.com; frame-ancestors 'none'",
    "X-Content-Type-Options": "nosniff",
    "Referrer-Policy": "strict-origin-when-cross-origin"
  }
}
```
Test the policy against your own scripts, styles and API hosts before enforcing it.

3. Set a performance budget using **Core Web Vitals**:

| Measure | Meaning | "Good" |
|---|---|---|
| LCP (Largest Contentful Paint) | Main content visible | within 2.5 s |
| INP (Interaction to Next Paint) | Response to a tap or key | within 200 ms |
| CLS (Cumulative Layout Shift) | Page jumping | 0.1 or less |

4. Check accessibility against **WCAG** (Web Content Accessibility Guidelines) 2.2 level AA: keyboard use, contrast, labels, focus order. Automated tools find only part of it, so test by hand too.

## 10. Architecture patterns and a reference scenario
**Scenario.** A customer portal. Front Door with a web application firewall, a React build cached at the edge, a .NET BFF on Container Apps, APIs behind API Management, traces joined from browser to database with OpenTelemetry.

### Worked failure walkthrough: users see a blank page after a release
1. **Symptom:** errors loading a `.js` file, only for people with the tab already open.
2. **Cause:** the old page asks for a file that the new release removed.
3. **Find:** browser errors report 404 for a hashed file name.
4. **Fix:** keep the previous release's files for a while; on a load failure, offer a reload.
5. **Prevent:** cache hashed files for a long time and `index.html` not at all.

## 11. Well-Architected view

| Pillar | Point |
|---|---|
| Security | BFF for sensitive data, Content Security Policy, dependency scanning |
| Reliability | Degrade by feature; the page works when one API is down |
| Performance Efficiency | Edge caching, code splitting, image formats |
| Operational Excellence | Real-user monitoring, feature flags, quick rollback |
| Cost Optimization | A BFF is another service to run; use it where it earns its keep |

## 12. Security, governance and cost
Name an owner for the design system, the browser support list, dependency updates and the accessibility target. Third-party scripts run with your page's rights; review each one. Check current pricing for hosting plans.

## 13. Common pitfalls and anti-patterns
- Long-lived tokens in `localStorage`.
- Micro-frontends for a single team.
- A BFF that grows business logic.
- Performance measured only on a developer's laptop.

## 14. Solution Architect decision lens
**Ask:** How sensitive is the data? Which markets and devices? What is the legal accessibility duty? How many teams release? **Checklist:** [ ] rendering [ ] token handling [ ] gateway or BFF [ ] performance budget [ ] accessibility [ ] monitoring [ ] rollback.

## 15. Glossary
- **BFF:** a small server made for one user interface; it also keeps tokens out of the browser.
- **CSRF:** another site makes your browser send a request you did not want.
- **CSP (Content Security Policy):** a header that says which scripts a page may run.
- **XSS (cross-site scripting):** an attacker's script runs in your page.
- **PKCE:** a one-time secret that protects the sign-in code from being stolen.
- **Micro-frontend:** a part of a website owned and released by one team.
- **Design system:** shared components, colours and rules for the user interface.
- **WAF:** a firewall that filters harmful web requests.

## 16. Self-check questions and an exercise
1. What does the browser hold when a BFF is used?
2. Why not cache `index.html` for a year?
3. When are micro-frontends justified?

**Exercise.** Design the front end for a loan application portal used on phones.

**Answers.** 1) A session cookie, not tokens. 2) Users would not receive new releases. 3) When teams must release independently and the cost is accepted. **Exercise:** SSR or a light SPA, BFF, step-up authentication before submission, saved drafts, a performance budget on a mid-range phone, WCAG 2.2 AA.

## 17. Further reading
- Microsoft Learn: [Azure Static Web Apps configuration](https://learn.microsoft.com/azure/static-web-apps/configuration) (verify)
- [web.dev/vitals](https://web.dev/vitals)
- [w3.org/WAI/standards-guidelines/wcag](https://w3.org/WAI/standards-guidelines/wcag)

## 18. Gaps identified and filled
**Also covered:** this whole document.

---
**Stage 5 checkpoint.** Build a small API with health checks, tracing and one retry policy, and break the database on purpose.

**Previous:** [Angular essentials](13-Angular-Essentials-for-Architects.md) · **Next:** [Azure messaging and eventing: Event Grid, Event Hubs, Service Bus](../06%20Integration%20and%20Microservices/01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md) · [Learning path](../LEARNING-PATH.md)
