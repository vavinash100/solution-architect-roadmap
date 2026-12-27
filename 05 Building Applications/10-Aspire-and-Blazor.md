# 10 Aspire and Blazor: composing distributed .NET applications and choosing a web UI model

**Step 70 of 204** · [Stage 5: Building applications](../LEARNING-PATH.md#stage-5-building-applications) · about 5 h


> Information reflects December 2026. **Web-checked (Dec 2026):** Aspire is now branded **Aspire**, not ".NET Aspire", and Microsoft describes it as a code-first orchestration and observability layer for distributed applications, centred on an app model that defines services, resources and connections. Its versioning has decoupled from .NET majors: 13.x shipped through 2026 and 17.0.0 was published on 18 November 2026. Aspire 13.2 (March 2026) added writing the app host in TypeScript, and 13.4 added Python, Java and Go app hosts. Some 13.5.x package versions carry a high-severity vulnerability advisory, so pin a current version. Blazor render modes were introduced in .NET 8 and are web-checked below. Template options and API names marked "verify" were not checked.

## 1. Title and learning goals
- Explain what Aspire is and is not, and decide whether it belongs in a project.
- Use the app model for local orchestration, service discovery, integrations and deployment, and know where its responsibility ends.
- Choose a Blazor render mode per component and understand what each costs at run time.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[ASP.NET Core application architecture](02-ASP-NET-Core-Application-Architecture.md) and [Resilience and observability](09-Resilience-Observability-and-Configuration-on-Azure.md).

## 4. Why
Two things in the modern .NET stack change how a solution is shaped: **Aspire**, which turns 'which services and dependencies does this system have?' into code, and **Blazor render modes**, which turn a single hosting decision into a per-component one. Both are recent enough that older guidance is actively misleading, and both are asked about in Microsoft-focused interviews and design reviews.

## 5. What it is
**Part A: Aspire.**

**Film-set analogy (novice).** Running a distributed system locally used to mean starting each actor by hand: a database container here, two APIs there, a cache, a message broker, each with its own connection string. Aspire is the **call sheet**: one file says who is in the scene and how they are connected, and one command starts everything, wires the connection strings and opens a dashboard showing what is happening.

**What it actually is [Web-checked].** A code-first orchestration and observability layer for distributed applications. At the centre is the **app model**: a single source of truth describing the application's services, resources and connections. It provides:
| Piece | What it does |
|---|---|
| **App host** | The project that declares the app model and runs it locally |
| **Integrations** | NuGet packages for common dependencies such as PostgreSQL, Redis and Service Bus, with standardised configuration, health checks and telemetry |
| **Service discovery** | Resolves logical names to endpoints, so code refers to `catalog` rather than a port |
| **Dashboard** | Live view of resources, logs, traces, metrics and environment at development time |
| **Service defaults** | A shared project that wires OpenTelemetry, health checks, resilience and service discovery identically in every service |
| **Deployment** | Generates a manifest that tooling turns into Azure Container Apps, Kubernetes or Docker Compose deployments (verify current targets) |

**What it is not.** It is not a runtime, not a service mesh, and not a hosting platform: your services still run on Container Apps, AKS or anywhere else. It is not required for microservices, and it is not a replacement for infrastructure as code in production.

**What changed, and why older material misleads [Web-checked].** The product dropped the ".NET" prefix and is now simply **Aspire**. Version numbers decoupled from .NET majors, running through 13.x in 2026 and reaching 17.0.0 in November 2026, so a tutorial referring to "Aspire 9" is describing a much older product. The app host is no longer C#-only: TypeScript app hosts arrived in 13.2, with Python, Java and Go following in 13.4, which positions Aspire as an orchestration layer for polyglot systems rather than a .NET-only tool.

**Part B: Blazor.**

**Blazor is C# running in the browser or on the server, rendering components.** Since .NET 8 the hosting decision became a **render mode** set per component or per application [Web-checked].
| Render mode | Where it runs | Interactive | How it works |
|---|---|---|---|
| **Static Server** | Server | No | Static server-side rendering: plain HTML, form posts, fastest first load, best for search engines |
| **Interactive Server** | Server | Yes | Interactive server-side rendering over a SignalR connection carrying events and updates |
| **Interactive WebAssembly** | Browser | Yes | The .NET runtime and your code are downloaded and run client-side |
| **Interactive Auto** | Server, then browser | Yes | Starts with Interactive Server while the bundle downloads, then uses WebAssembly on later visits |

The **Blazor Web App** template supports static and interactive rendering in one project; components using Interactive WebAssembly or Interactive Auto must live in the `.Client` project. A separate **Blazor WebAssembly Standalone App** template produces a client application that can be deployed as a static site.

## 6. How it works
**1. The Aspire app model.**
![Animated diagram: 6. How it works](../images/05-10-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    AH[App host project: the app model in code] --> PG[(PostgreSQL container)]
    AH --> RD[(Redis container)]
    AH --> API[Catalog API project]
    AH --> Web[Web front end project]
    AH --> Wk[Worker project]
    API -.references.-> PG
    API -.references.-> RD
    Web -.references.-> API
    Wk -.references.-> PG
    AH --> Dash[Dashboard: logs, traces, metrics, environment]
    SD[Service defaults project] -.referenced by every service.-> API & Web & Wk
```

</details>
```csharp
var builder = DistributedApplication.CreateBuilder(args);

var db    = builder.AddPostgres("pg").AddDatabase("catalogdb");
var cache = builder.AddRedis("cache");

var api = builder.AddProject<Projects.Catalog_Api>("catalog")
                 .WithReference(db)
                 .WithReference(cache);

builder.AddProject<Projects.Web>("web").WithReference(api);

builder.Build().Run();   // verify API names against the current Aspire version
```
The important mechanic is `WithReference`: it injects the connection information and registers the name for service discovery, so the consuming code asks for `https+http://catalog` instead of a hard-coded address. Nobody edits a connection string, and nobody has a different one.

**2. What one command replaces.**
![Animated diagram: 6. How it works](../images/05-10-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph Before[Without an app model]
        B1[Start the database container] --> B2[Start Redis] --> B3[Set six connection strings] --> B4[Run three projects in order] --> B5[Hope the ports match the README]
    end
    subgraph After[With the app model]
        A1[One run command] --> A2[Everything starts, wired, with a dashboard]
    end
```

</details>
The real value is not the typing saved: it is that the system's composition is in version control and cannot drift from the README.

**3. Where Aspire stops and production begins.**
![Animated diagram: 6. How it works](../images/05-10-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Dev[Development: app host runs everything locally] --> Man[Aspire publishes a manifest describing services and resources]
    Man --> Gen{Target}
    Gen -->|Azure| ACA[Azure Container Apps via the Azure Developer CLI or generated Bicep]
    Gen -->|Kubernetes| K8s[Kubernetes manifests or Helm]
    Gen -->|Containers| DC[Docker Compose]
    ACA & K8s & DC --> Real[Production infrastructure that your platform team still owns: networking, identity, policy, scaling, cost]
```

</details>
Treat generated infrastructure as a starting point to be reviewed and brought under your own infrastructure-as-code discipline, not as the final article ([IaC: Bicep and Terraform](../02%20Core%20Azure/06-Infrastructure-as-Code-Bicep-and-Terraform.md)).

**4. Service defaults: the part worth copying even without Aspire.**
![Animated diagram: 6. How it works](../images/05-10-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    SD2[ServiceDefaults project] --> T1[OpenTelemetry traces, metrics and logs]
    SD2 --> T2[Health check endpoints: live and ready]
    SD2 --> T3[Standard resilience handler on HTTP clients]
    SD2 --> T4[Service discovery configuration]
    T1 & T2 & T3 & T4 --> Every[Every service calls one method and inherits all of it]
```

</details>
This pattern is the answer to 'why does each of our twelve services do observability differently?'. You can build the same shared library by hand; Aspire simply makes it the default.

**5. Choosing a Blazor render mode.**
![Animated diagram: 6. How it works](../images/05-10-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[A page or component] --> Q1{Does it need interactivity at all?}
    Q1 -->|no: content, forms, listings| SS[Static Server: fastest first load, search-engine friendly, no connection held]
    Q1 -->|yes| Q2{Must it work offline, or run heavy client-side computation?}
    Q2 -->|yes| WA[Interactive WebAssembly]
    Q2 -->|no| Q3{Is a persistent server connection per user acceptable at your scale?}
    Q3 -->|yes: internal or line-of-business applications| IS[Interactive Server: smallest download, server-side data access, lowest complexity]
    Q3 -->|no: large public audience| Q4{Is a slower first interactive load acceptable?}
    Q4 -->|no| AU[Interactive Auto: server first, then WebAssembly on later visits]
    Q4 -->|yes| WA
```

</details>
**6. What each mode costs at run time.**
![Animated diagram: 6. How it works](../images/05-10-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph IServer[Interactive Server]
        I1[Tiny download] --> I2[SignalR connection per user] --> I3[Every event is a round trip] --> I4[Server memory and connections scale with users, and latency is felt directly]
    end
    subgraph IWasm[Interactive WebAssembly]
        W1[Runtime and assemblies downloaded on first visit] --> W2[Runs in the browser] --> W3[No server state] --> W4[Needs an API for data, and the code is visible to the client]
    end
    subgraph IAuto[Interactive Auto]
        A1[Server for the first visit] --> A2[WebAssembly downloads in the background] --> A3[Later visits run client-side] --> A4[Both models must work, so both must be built and tested]
    end
```

</details>
The trade-off to state plainly in a design review: **Interactive Server trades scale and latency sensitivity for simplicity**; **Interactive WebAssembly trades first-load time and an extra API surface for scale and offline capability**; **Interactive Auto gets most of both and costs you two execution models to support.**

**7. Where Blazor fits against the alternatives.**
| Situation | Reasonable choice |
|---|---|
| Internal line-of-business application, C# team, modest user count | Blazor Interactive Server |
| Public site with content and occasional interactivity | Static Server with islands of interactivity |
| Public application at scale, or offline capability needed | Interactive WebAssembly or Auto |
| Front-end-heavy consumer product with a specialist front-end team | A JavaScript or TypeScript framework calling your ASP.NET Core API |
| Mobile and desktop from the same code | MAUI, or Blazor Hybrid inside MAUI |
Blazor's argument is one language and shared models across the stack. It is a weaker argument when the organisation already has front-end specialists and a component library in another framework.

## 7. Need and when to use it
**Use Aspire** when a solution has several services and dependencies, when local development setup is a recurring cost, or when you want consistent telemetry and health wiring across services. **Skip it** for a single service with one database, where it adds a moving part for little gain. **Use its service-defaults pattern regardless**, because the problem it solves exists in every estate. **Use Static Server rendering by default** in Blazor and add interactivity only where a component needs it. **Avoid** Interactive Server for a large public audience without modelling connection count and server memory, Interactive WebAssembly where first-load time is critical and the payload is large, and Aspire-generated infrastructure going to production unreviewed.

**Questions to settle before adopting Aspire.**
| Question | Why it matters |
|---|---|
| Does the team already have a working local setup? | If Docker Compose works well, the gain is smaller |
| Who owns production infrastructure? | Aspire generates a starting point, not a governed deployment |
| Which version will you pin? | Versioning moves fast and some 13.5.x packages carry a high-severity advisory |
| Are any services not .NET? | Since 13.4 the app host can be TypeScript, Python, Java or Go, which may change the answer |
| Will the dashboard be used beyond development? | There is a standalone dashboard story: verify current support before depending on it |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Local orchestration of a distributed application | Aspire app host | Docker Compose, Finch, LocalStack for AWS services | Docker Compose, Cloud Code, emulators | Docker Compose, Tilt, Skaffold, DevSpace, Dapr multi-app run |
| Consistent cross-cutting wiring | Aspire service defaults | A shared internal library | A shared internal library | Spring Boot starters, NestJS modules |
| Service discovery | Aspire service discovery in development; platform DNS in production | Cloud Map, ECS service discovery | Cloud Run and GKE service DNS | Consul, Kubernetes services, Dapr |
| Deployment generation | Aspire manifest with the Azure Developer CLI, Bicep, Kubernetes or Compose output | Copilot CLI, CDK, Compose | Cloud Code, Skaffold | Helm, Kustomize, Pulumi |
| Web UI in the Microsoft stack | Blazor: Static Server, Interactive Server, WebAssembly, Auto; Razor Pages and MVC | Any framework on the same API | Same | React, Angular, Vue, Svelte, HTMX |
| Real-time UI transport | SignalR, used by Interactive Server rendering | API Gateway WebSocket, AppSync | Firebase listeners | Socket.IO, Pusher, Ably |
| Hybrid and native client | Blazor Hybrid in MAUI, MAUI | React Native, Flutter | Flutter | Electron, Tauri, Capacitor |
| Static hosting for a client application | Azure Static Web Apps, Blob static website behind Front Door | S3 and CloudFront, Amplify Hosting | Firebase Hosting, Cloud Storage with a load balancer | Netlify, Vercel, Cloudflare Pages |

**Choose Aspire** when the development-time composition problem is real and the team is comfortable pinning a fast-moving dependency; **choose Docker Compose** when the setup is stable and simple, and lift the service-defaults idea into a shared library either way. **Choose Blazor** when the team is C# and the application is line-of-business or content-led; **choose a JavaScript framework** when the front end is the product and you have the specialists. On AWS or GCP, both Aspire and Blazor work: Aspire can target Kubernetes or Compose, and a Blazor WebAssembly application is a static site on any provider.

## 9. How to use it (hands-on, Azure first)
**Part A: Aspire**
1. **Install the Aspire CLI** from `aspire.dev` and create a starter solution; note the app host and service-defaults projects. Pin a current version and check the package advisories before you commit.
2. **Run it** and open the dashboard: find the logs, the trace for a request that crosses two services, and the environment variables injected into each.
3. **Add a dependency:** add Redis and a database to the app model with `WithReference`, and confirm the consuming service never sees a hand-written connection string.
4. **Break service discovery on purpose:** hard-code a port in one service, then move it back to the logical name, to see what the model buys.
5. **Read the service defaults project** line by line. This is the part to keep even if you drop Aspire.
6. **Publish:** generate the deployment output for Azure Container Apps, read the generated infrastructure, and list what you would change before it went near production: networking, identity, scaling, policy, tags.
7. **Polyglot check:** if any service is not .NET, try a TypeScript or Python app host (verify availability in your pinned version).

**Part B: Blazor**
8. **Create a Blazor Web App** with the Auto render mode and look at the two projects the template produces.
9. **Set render modes per component:** leave a listing page static, make one component Interactive Server, make another Interactive WebAssembly, and observe in the browser's network tab what is downloaded for each.
10. **Feel the trade-off:** throttle the network and reload. The WebAssembly component's first load is the cost you are weighing; the Interactive Server component's every click is the other.
11. **Scale test:** load-test the Interactive Server page with a few hundred concurrent users and watch server memory and connection count. This is the number to bring to the design review.
12. **Disconnection behaviour:** stop the server briefly and watch the reconnect modal in an Interactive Server page, then decide whether that experience is acceptable for your users.
13. **Deploy the WebAssembly standalone variant** to Static Web Apps or blob static hosting behind Front Door, and compare operational cost with the server-rendered variant.
- AWS: Compose or Tilt locally, the Blazor WebAssembly build on S3 and CloudFront. GCP: Compose locally, the client build on Cloud Storage behind a load balancer.

## 10. Architecture patterns and a reference scenario
**Reference scenario: an Aspire-composed system with a Blazor front end.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/05-10-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Dev[Development time]
        AH2[App host: app model in code] --> All[All services and dependencies start together with the dashboard]
    end
    subgraph Prod[Production on Azure]
        FD2[Front Door with WAF] --> WebUI[Blazor Web App on Container Apps]
        WebUI -->|static pages| SSR[Static Server rendering]
        WebUI -->|interactive islands| Auto2[Interactive Auto components in the Client project]
        WebUI --> APIg[API Management]
        APIg --> Cat[Catalog API on Container Apps]
        APIg --> Ord[Orders API on Container Apps]
        Ord --> SB2[(Service Bus)]
        SB2 --> Wk2[Worker on Container Apps]
        Cat & Ord & Wk2 --> SQL2[(Azure SQL, managed identity)]
        Cat --> Rds[(Managed Redis)]
        Cat & Ord & Wk2 & WebUI -.service defaults.-> OTel3[OpenTelemetry to Application Insights]
    end
    Dev -.manifest, reviewed and merged into the platform's Bicep.-> Prod
```

</details>
Patterns: *app model as the single source of composition truth*; *service defaults as a shared library*; *static rendering by default with interactive islands*; *the generated manifest as a draft, not the deployment*; *logical service names instead of addresses everywhere*.

### Worked failure walkthrough: the page that forgot everything
1. **What happened.** The shop's new pages used Blazor Interactive Server. People on the train filled in a long form, went through a tunnel, and everything was gone.
2. **Why.** In this mode, the state lives on the **server**, connected through an open line. If the line is broken for too long, the server throws the state away.
3. **Signal.** Many forms are started and few are finished, mostly on phones.
4. **Contain.** Save a draft every few seconds, and load it again after a reconnect.
5. **Fix.** For the public shop: static pages, with interactivity in the browser (WebAssembly) only where it is needed. Interactive Server stays for the internal tool in the office, where the network is stable.
6. **Prevent.** Choose the render mode by asking: how good is the user's connection, and how many people are there at the same time? Test with the network switched off for 30 seconds.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Aspire is a development-time and generation-time tool: production reliability still comes from the platform, so do not let a generated deployment skip zone redundancy, health probes or scaling rules. For Blazor Interactive Server, plan for reconnection, server affinity and what a user sees when the circuit drops. |
| Security | Review generated infrastructure before it reaches an environment; pin Aspire versions and check advisories, since some 13.5.x packages carry a high-severity vulnerability; remember that WebAssembly code is delivered to the browser, so no secret and no server-only logic may live in it. |
| Cost Optimization | Interactive Server costs server memory and a connection per user, so user count drives hosting cost; WebAssembly shifts that cost to bandwidth on first load and to the API tier. Model both for your audience. Check current pricing. |
| Operational Excellence | Service defaults give identical telemetry, health and resilience across services, which is the operational payoff; keep the app model in version control as living documentation of the system's composition. |
| Performance Efficiency | Static rendering is the fastest first load; Interactive Server adds a round trip per interaction; WebAssembly adds a download once and then runs locally. Choose per component rather than per application. |

## 12. Security, governance and cost
Nothing secret may be in a Blazor WebAssembly application: the assemblies are downloaded and readable, so authorisation decisions and data filtering stay on the server, and the client calls an API that enforces them. For Interactive Server, the circuit runs on the server, so authorisation is server-side by default, but the connection still needs authentication at establishment and re-evaluation when a token expires ([Tokens: access, ID, refresh and silent authentication](../04%20APIs%20Identity%20and%20Security/11-Tokens-Access-ID-Refresh-and-Silent-Authentication.md)). For Aspire, pin versions and scan packages, review generated infrastructure for public exposure and missing private networking, and keep development-time dashboards off production networks unless you have deliberately secured them.

## 13. Common pitfalls and anti-patterns
- Following a tutorial written for ".NET Aspire 9" against a current 17.x release.
- Leaving an Aspire package on a version with a published high-severity advisory.
- Treating generated infrastructure as production-ready.
- Adopting Aspire for a single service with one database.
- Choosing Interactive Server for a large public audience without modelling connections and memory.
- Putting a secret or a licence key in a WebAssembly application.
- Making every component interactive when static rendering would do.
- Choosing Interactive Auto without accepting that two execution models must both be built and tested.
- Assuming Blazor removes the need for an API: WebAssembly needs one.

## 14. Solution Architect decision lens
**Trade-offs:** composition clarity and development speed against another fast-moving dependency, and for the UI, simplicity against scale: the Blazor render-mode decision is really a decision about where state and latency live. **Stakeholder questions:** How many services and dependencies does a developer have to start today, and how long does that take? Who owns the production deployment, and will they accept generated infrastructure? How many concurrent users will the interactive pages have? Does anything need to work offline? Does the team have front-end specialists, and in which framework? **Checklist:** [ ] Aspire adoption justified by the composition problem, not by novelty [ ] version pinned and advisories checked [ ] service defaults in a shared library [ ] generated infrastructure reviewed against the platform standard [ ] render mode chosen per component [ ] Interactive Server connection and memory modelled at peak [ ] no secrets or server-only logic in WebAssembly [ ] reconnection experience designed [ ] first-load budget agreed for WebAssembly pages.

## 15. Glossary
- **Aspire:** Microsoft's tools for building and running applications with several parts.
- **App model:** the description of those parts and their connections.
- **App host:** the project that starts them all.
- **Integration:** a ready-made package for one service, such as Redis.
- **Service discovery:** finding the address of a service by its name.
- **Service defaults:** shared settings for health checks, telemetry and retries.
- **Dashboard:** the page that shows logs, traces and state.
- **Manifest:** a file that describes what must be deployed.
- **Azure Developer CLI:** the `azd` tool, which creates resources and deploys an application together.
- **Blazor:** building web pages with C#.
- **Razor component:** a piece of user interface written in HTML and C#.
- **Render mode:** where a component runs: on the server or in the browser.
- **Static Server rendering:** the server sends finished HTML with no live connection.
- **Interactive Server:** the page runs on the server and updates over a live connection.
- **SignalR circuit:** the live connection and state of one visitor.
- **Interactive WebAssembly:** the page runs in the browser.
- **Interactive Auto:** starts on the server and later runs in the browser.
- **Blazor Web App template:** the usual starting project.
- **Client project:** the part that is sent to the browser.
- **Blazor WebAssembly Standalone:** an application that runs only in the browser and is hosted as files.
- **Blazor Hybrid:** Blazor inside a desktop or mobile application.
- **Prerendering:** sending HTML first, before the page becomes interactive.
- **Reconnect modal:** the message shown when the live connection is lost.

## 16. Self-check questions and an exercise
1. What is Aspire's app model, and what problem does it solve?
2. Name three things service defaults wire up, and why that matters across twelve services.
3. Where does Aspire's responsibility end in a production deployment?
4. Why is a tutorial about ".NET Aspire 9" likely to mislead today?
5. List the four Blazor render modes and say where each runs.
6. What does Interactive Server cost at scale, and why?
7. Why can a Blazor WebAssembly application hold no secrets?
8. When is Interactive Auto worth its extra complexity?

**Exercise.** Design the composition and UI for a system with four services, a database, a cache and a message broker, serving 300 internal users and a public content site. Decide whether to adopt Aspire and justify it, choose render modes for both audiences, and list what you would review before the generated infrastructure reached production.

**Answers.** 1) A code-first single source of truth describing the application's services, resources and connections; it removes drift between the real composition and the documentation, and makes local startup one command. 2) OpenTelemetry, health check endpoints, resilience handlers and service discovery; across twelve services it is the difference between uniform operability and twelve different approaches. 3) At generating a manifest and a deployment starting point: networking, identity, policy, scaling and cost remain the platform team's responsibility. 4) The product dropped the ".NET" prefix and its versioning decoupled from .NET majors, running through 13.x and reaching 17.x by November 2026, so the APIs and tooling described will differ. 5) Static Server on the server with no interactivity, Interactive Server on the server over a SignalR connection, Interactive WebAssembly in the browser, Interactive Auto on the server first and then in the browser on later visits. 6) A persistent connection and server memory per user, plus a network round trip for each interaction, so cost and latency scale with the audience. 7) The assemblies are downloaded to the browser and can be read, so anything secret is exposed. 8) When first-load time matters for new visitors but returning users justify client-side execution, and the team accepts building and testing both models. Exercise: 300 internal users plus a public site is a reasonable Aspire case given four services and three dependencies; internal application on Interactive Server for simplicity at that user count, public site on Static Server with interactive islands and Interactive Auto only where needed; before production, review networking and private endpoints, managed identity instead of connection strings, zone redundancy, scaling rules, health probes, tags and policy compliance.

## 17. Further reading
- Aspire documentation and the Aspire CLI at [aspire.dev](https://aspire.dev) (web-checked)
- Aspire release announcements on the Microsoft developer blogs (web-checked for 13.2 and 13.4)
- [learn.microsoft.com/aspnet/core/blazor/components/render-modes](https://learn.microsoft.com/aspnet/core/blazor/components/render-modes) (web-checked)
- [learn.microsoft.com/aspnet/core/blazor/project-structure](https://learn.microsoft.com/aspnet/core/blazor/project-structure) and tooling (web-checked)
- Azure Static Web Apps documentation for hosting a client application (verify)

## 18. Gaps identified and filled
**Also covered:** what Aspire is and is not with its December 2026 branding, versioning and polyglot app-host changes, the app model and service discovery, service defaults as a portable pattern, the boundary between generated and governed infrastructure, all four Blazor render modes with their runtime costs, a per-component decision flow, the security consequences of client-side execution, and where Blazor sits against JavaScript frameworks.

---
**Previous:** [Production readiness: resilience, observability, configuration, secrets, feature flags](09-Resilience-Observability-and-Configuration-on-Azure.md) · **Next:** [Front-end foundations: browser, TypeScript, SPA and SSR](11-Front-End-Foundations-for-Architects.md) · [Learning path](../LEARNING-PATH.md)
