# 11 Front-end foundations for architects: browser, TypeScript, SPA, SSR and APIs

**Step 71 of 204** · [Stage 5: Building applications](../LEARNING-PATH.md#stage-5-building-applications) · about 3 h


> Information reflects December 2026.

## 1. Title and learning goals
- Explain what happens between typing a URL and seeing a usable page.
- Tell apart single-page, server-rendered and static sites.
- Read basic TypeScript and know what a front end needs from an API.

## 2. Level path
Beginner: sections 4 to 7. Then [React](12-React-Essentials-for-Architects.md), [Angular](13-Angular-Essentials-for-Architects.md) and [Front-end architecture](14-Front-End-Architecture-Decisions.md).

## 3. Prerequisites
Basic HTTP ([API Design](../TOPICS.md#api-design)).

## 4. Why
The front end decides how fast the product feels, how sign-in works and which APIs you need. An architect does not need to write every component, but must be able to judge these choices.

## 5. What it is

| Piece | Job | Analogy (a shop) |
|---|---|---|
| **HTML** | Structure and meaning | Walls and shelves |
| **CSS** (Cascading Style Sheets) | Appearance and layout | Paint and signs |
| **JavaScript** | Behaviour | Staff who respond to customers |
| **TypeScript** | JavaScript with types, checked before it runs | A written job description |
| **DOM** (Document Object Model) | The browser's live tree of the page | The shop floor as it is now |
| **React, Angular** | Keep the DOM in step with your data | A manager who rearranges shelves when stock changes |

## 6. How it works
![Animated: how a single-page app loads and gets data](../images/05-11-1.svg)

1. The browser resolves the name (DNS) and opens a secure connection (TLS).
2. A content delivery network (CDN) returns HTML, then JavaScript and CSS.
3. JavaScript starts and builds the screen.
4. The app calls your APIs for data, usually as JSON.
5. When data changes, the framework updates only the affected parts of the DOM.

### Where is the page built?
![Animated: client, server and static rendering](../images/05-11-2.svg)

| Style | Built where and when | Good for | Cost |
|---|---|---|---|
| **CSR** (client-side rendering, the classic single-page app) | In the browser | Internal tools, dashboards behind sign-in | Slower first view on weak devices |
| **SSR** (server-side rendering) | On a server, per request | Public pages that change often and need search visibility | You run and scale a server |
| **SSG** (static site generation) | At build time | Documentation, marketing | Rebuild to change content |
| **Hydration** | The browser attaches behaviour to server-made HTML | Needed for SSR and SSG to become interactive | Extra JavaScript work |

### TypeScript in two minutes
```typescript
// the shape of the data the API returns
interface Order {
  id: string;
  total: number;
  status: 'open' | 'paid' | 'cancelled';
}

// the compiler rejects a wrong status before anyone runs the code
function openTotal(orders: Order[]): number {
  return orders.filter(o => o.status === 'open').reduce((sum, o) => sum + o.total, 0);
}

// async work: waiting for the network without freezing the page
async function loadOrders(signal?: AbortSignal): Promise<Order[]> {
  const res = await fetch('/api/orders', { signal });
  if (!res.ok) throw new Error(`Orders failed: ${res.status}`);   // fetch does not throw on 404 or 500
  return res.json() as Promise<Order[]>;                          // a promise to the compiler, not a runtime check
}
```
Types disappear when the code runs. Data from outside still needs runtime validation.

## 7. Need and when to use it
A server-rendered page with a little JavaScript is enough for simple forms and content. Use React or Angular when the screen holds real state: filters, live updates, multi-step work.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Static hosting with CDN | Static Web Apps; Storage static website with Front Door | Amplify; S3 with CloudFront | Firebase Hosting; Cloud Storage with Cloud CDN | Vercel, Netlify, Cloudflare |
| SSR hosting | App Service, Container Apps | Amplify, Amazon ECS Express Mode or ECS | Cloud Run, App Hosting | Vercel |
| Framework choice | React, Angular, Blazor | same | same | Vue, Svelte |

## 9. How to use it (hands-on)
1. Install Node.js (a long-term support release).
2. Open any site, then the browser's developer tools.
3. **Network** tab: find the first HTML file, the JavaScript bundles and the API calls.
4. **Elements** tab: change some text and watch the DOM change.
5. **Lighthouse** tab: run an audit and note the three largest problems.

## 10. Architecture patterns and a reference scenario
**Scenario.** An order portal: a single-page app on Static Web Apps, APIs behind API Management, sign-in with Entra ID. Static files are cached at the edge; only data calls reach your services.

### Worked failure walkthrough: the page works locally and fails in Azure
1. **Symptom:** the console shows a CORS (Cross-Origin Resource Sharing) error.
2. **Cause:** the page and the API are on different origins and the API does not allow the page's origin. A development proxy hid this.
3. **Find:** in the Network tab, the preflight `OPTIONS` request lacks `Access-Control-Allow-Origin`.
4. **Fix:** allow the exact origin at the gateway, or serve both under one domain through Front Door.
5. **Prevent:** a test environment with the same origins as production. CORS is a browser rule, not a security control for your API.

## 11. Well-Architected view

| Pillar | Point |
|---|---|
| Performance Efficiency | Small bundles, caching, compression, image sizes |
| Reliability | Show loading, empty and error states; retry safe reads |
| Security | HTTPS, Content Security Policy, no secrets in the browser |
| Cost Optimization | Static hosting is cheap to run; check current pricing |
| Operational Excellence | Preview environments, automated tests, real-user monitoring |

## 12. Security, governance and cost
Everything sent to the browser can be read by the user. Validate and authorise on the server. Keep dependencies patched; the front end usually has the most third-party packages.

## 13. Common pitfalls and anti-patterns
- API keys in front-end code.
- Trusting client-side validation.
- No error or loading state.
- One very large JavaScript bundle.

## 14. Solution Architect decision lens
**Ask:** Public or internal? Search visibility needed? Which devices and networks? Who maintains it? **Checklist:** [ ] rendering style [ ] hosting [ ] sign-in [ ] API shape [ ] performance budget [ ] accessibility target.

## 15. Glossary
- **CDN:** content delivery network: servers near users that keep copies.
- **CORS:** browser rules about which other sites may read your API's answers.
- **CSR:** client-side rendering: the browser builds the page.
- **SSR:** server-side rendering: the server builds the page for each request.
- **SSG:** static site generation: pages are built once, in advance.
- **SPA (single-page application):** a website that loads once and then changes itself.
- **DOM:** the browser's tree of page elements.
- **Hydration:** making server-sent HTML interactive in the browser.
- **Bundle:** the JavaScript file sent to the browser.

## 16. Self-check questions and an exercise
1. Why does `fetch` need an `res.ok` check?
2. Which rendering style suits a public product page?
3. Is a TypeScript type a runtime check?

**Exercise.** Choose a rendering style for an HR self-service portal and justify it.

**Answers.** 1) It rejects only on network failure. 2) SSR or SSG. 3) No. **Exercise:** client-side rendering behind sign-in: no search need, repeat users, cheap static hosting.

## 17. Further reading
- [developer.mozilla.org](https://developer.mozilla.org) (MDN Web Docs)
- [typescriptlang.org](https://typescriptlang.org)
- [web.dev](https://web.dev) (performance and Core Web Vitals)

## 18. Gaps identified and filled
**Also covered:** this whole document.

---
**Previous:** [Aspire and Blazor: composing distributed applications and choosing a web UI model](10-Aspire-and-Blazor.md) · **Next:** [React essentials](12-React-Essentials-for-Architects.md) · [Learning path](../LEARNING-PATH.md)
