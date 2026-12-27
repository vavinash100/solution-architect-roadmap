# 02 ASP.NET Core application architecture: hosting, dependency injection, configuration, minimal APIs and Entra ID

**Step 62 of 204** · [Stage 5: Building applications](../LEARNING-PATH.md#stage-5-building-applications) · about 5 h


> Information reflects December 2026. **Web-checked (Dec 2026):** the .NET support policy. A major version ships every November and is designated LTS or STS at release; LTS gets three years of patches, STS two; even-numbered versions are LTS. .NET 10 shipped 11 November 2025 as LTS, supported to 14 November 2028. .NET 8 and .NET 9 both reached end of support on 10 November 2026. Patches arrive monthly on the second Tuesday. Library versions and feature details marked "verify" were not checked. Template defaults and package names marked "verify" were not checked. No prices are stated.

## 1. Title and learning goals
- Describe the ASP.NET Core host, the middleware pipeline and dependency injection, and the mistakes each invites.
- Choose between minimal APIs and controllers, and structure a solution so the architecture survives growth.
- Secure an API with Entra ID, expose health and telemetry, and document it with OpenAPI.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[.NET platform fundamentals](01-NET-Platform-Fundamentals-for-Architects.md) and [Resources, URLs, HTTP methods](../01%20Start%20Here/10-Resources-URLs-and-HTTP-Methods.md).

## 4. Why
ASP.NET Core is where most .NET business logic is exposed, and three of its mechanisms (the middleware pipeline, dependency injection lifetimes and configuration precedence) cause a disproportionate share of production incidents. They are also the things an architect is expected to spot in a code review without reading every line.

## 5. What it is
**Assembly-line analogy (novice).** A request enters a line of stations (*middleware*): one checks identity, one logs, one compresses. Each station can handle the request itself or pass it on, and each sees the response on the way back out. *Dependency injection* is the stockroom that hands each station the tools it asked for, and the *lifetime* decides whether a tool is new each time, shared for one request, or shared forever.

**The host.** A modern application builds a host, registers services, builds the application, adds middleware, and runs. The host owns configuration, logging, dependency injection and the lifetime of background services.
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IOrderService, OrderService>();   // registration
var app = builder.Build();
app.UseAuthentication();                                      // pipeline
app.UseAuthorization();
app.MapGet("/orders/{id}", (int id, IOrderService svc) => svc.Get(id));
app.Run();
```
**Dependency injection lifetimes, and the trap.**
| Lifetime | One instance per | Use for |
|---|---|---|
| `Transient` | Every request for the service | Cheap, stateless helpers |
| `Scoped` | HTTP request (or a manually created scope) | Anything per-request: a `DbContext`, a unit of work, request context |
| `Singleton` | Application lifetime | Caches, configuration holders, expensive clients that are thread-safe |

**The captive dependency.** Injecting a `Scoped` service into a `Singleton` captures the first request's instance for the life of the application. With a `DbContext` this produces data from the wrong request, concurrency exceptions and a connection that never returns to the pool. The symptom appears under load and never in testing. Validate scopes in development so the host throws at start-up instead.

**Minimal APIs or controllers?**
| | Minimal APIs | Controllers |
|---|---|---|
| Shape | Endpoints mapped directly, grouped by route | Classes with attributes and conventions |
| Strength | Less ceremony, lower overhead, clear per-endpoint wiring | Familiar structure, filters, model binding conventions, mature for large surfaces |
| Weakness | Needs discipline to stay organised past a few dozen endpoints | More ceremony for small services |
| Use when | Small to medium services, high-throughput endpoints, Native AOT targets | Large API surfaces, teams already productive with the pattern |
Both are first-class. The decision that matters more is whether the endpoint layer stays thin.

**Configuration sources and precedence.** Sources are layered, and later sources win: `appsettings.json`, then `appsettings.{Environment}.json`, then user secrets in development, then environment variables, then command-line arguments, plus anything you add such as Key Vault or App Configuration. Most 'it works locally' incidents are a precedence surprise. Bind configuration to typed classes with the options pattern and validate at start-up, so a missing setting fails the deployment rather than the first request.

## 6. How it works
**1. The request pipeline.**
![Animated diagram: 6. How it works](../images/05-02-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    R[Request] --> M1[Exception handler]
    M1 --> M2[HSTS and HTTPS redirection]
    M2 --> M3[Routing]
    M3 --> M4[CORS]
    M4 --> M5[Authentication: who are you?]
    M5 --> M6[Authorization: may you?]
    M6 --> M7[Rate limiting]
    M7 --> E[Endpoint: your handler]
    E --> Out[Response travels back out through the same middleware in reverse]
```

</details>
Order is behaviour, not style. Authentication must precede authorization; routing must precede both; the exception handler must be first to catch anything after it. A middleware added after the endpoint mapping never runs for that endpoint.

**2. How a service is resolved.**
![Animated diagram: 6. How it works](../images/05-02-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant Req as Incoming request
    participant Scope as Request scope
    participant DI as Service provider
    participant H as Endpoint handler
    Req->>Scope: a scope is created for this request
    Scope->>DI: resolve IOrderService
    DI->>DI: OrderService is Scoped, so create one for this scope
    DI->>DI: its DbContext is Scoped, so the same instance is reused within the request
    DI-->>H: hand over the instance
    H-->>Req: response
    Scope->>DI: scope disposed, scoped instances disposed with it
```

</details>
**3. Structuring a solution so it survives growth.**
![Animated diagram: 6. How it works](../images/05-02-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Api[Api project: thin]
        EP[Endpoints or controllers] --> Val[Validation and mapping to commands]
    end
    subgraph App[Application project]
        UC[Use cases: orchestration, transactions, authorisation decisions]
    end
    subgraph Dom[Domain project]
        En[Entities, value objects, domain rules: no framework references]
    end
    subgraph Inf[Infrastructure project]
        Db[EF Core DbContext and repositories] 
        Ext[HTTP clients, message publishers, blob access]
    end
    Api --> App --> Dom
    Inf --> Dom
    App -.depends on interfaces, not implementations.-> Inf
```

</details>
The rule that carries the weight: **dependencies point inward**, and the domain references no framework. Whether you call it clean, hexagonal or onion architecture matters less than keeping the arrow directions honest. For a small service, two projects are enough; do not build four for a single endpoint.

**4. Securing an API with Entra ID.**
![Animated diagram: 6. How it works](../images/05-02-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant C as Client application
    participant E as Entra ID
    participant A as Your API
    C->>E: authorization code with PKCE, or client credentials
    E-->>C: access token with aud = your API, and scp or roles
    C->>A: Authorization: Bearer token
    A->>A: JwtBearer middleware validates signature, issuer, audience, expiry using cached signing keys
    A->>A: authorization policy checks the required scope or app role
    A-->>C: 200, or 401 if the token fails, or 403 if the policy fails
```

</details>
```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApi(builder.Configuration.GetSection("AzureAd"));   // verify package and method names

builder.Services.AddAuthorization(options =>
    options.AddPolicy("OrdersRead", p => p.RequireClaim("scp", "orders.read")));
```
The distinction to teach the team: **401 means the token was not valid; 403 means it was valid but insufficient.** Conflating them makes support calls much longer. Background and service-to-service callers use app roles rather than scopes, because there is no user. See [SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](../04%20APIs%20Identity%20and%20Security/10-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) and [Tokens: access, ID, refresh and silent authentication](../04%20APIs%20Identity%20and%20Security/11-Tokens-Access-ID-Refresh-and-Silent-Authentication.md).

**5. Cross-cutting concerns worth wiring from day one.**
| Concern | Mechanism |
|---|---|
| Validation | Validate at the edge, return `ProblemDetails` on failure ([Status codes and errors](../01%20Start%20Here/11-Status-Codes-and-Errors.md)) |
| Error handling | One exception-handling middleware producing RFC 9457 problem details; never leak stack traces |
| Health | `MapHealthChecks` with a liveness endpoint that checks nothing external and a readiness endpoint that checks dependencies |
| Rate limiting | The built-in rate limiting middleware, as a safety net behind the gateway's own limits |
| Versioning | Decide before the first consumer exists ([Versioning, webhooks, docs](../04%20APIs%20Identity%20and%20Security/07-Versioning-Webhooks-and-Documentation.md)) |
| Documentation | Generate OpenAPI from the code and publish it; keep it in the pipeline so it cannot drift |
| Background work | `IHostedService` or `BackgroundService` for in-process work; a queue and a separate worker for anything that must survive a restart |

**6. Liveness and readiness, which are not the same.**
![Animated diagram: 6. How it works](../images/05-02-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    L[Liveness probe] --> LQ{Is the process healthy in itself?}
    LQ -->|checks nothing external| LA[If it fails, restart the instance]
    R[Readiness probe] --> RQ{Can it serve traffic right now?}
    RQ -->|checks database, queue, downstream| RA[If it fails, stop sending traffic but do not restart]
```

</details>
A liveness probe that checks the database will restart every instance when the database has a bad minute, turning a dependency blip into an outage.

## 7. Need and when to use it
**Use minimal APIs** for new small and medium services and anywhere Native AOT is a goal; **use controllers** for large API surfaces or where the team is already fluent. **Use layered projects** when the domain has real rules; **use one project** for a small service, and split later. **Use background services in-process** for light periodic work; **use a queue and a worker** for anything that must not be lost. **Avoid** business logic in endpoint handlers, a `Singleton` that holds anything per-request, a liveness probe that touches a dependency, and configuration that is read directly instead of bound and validated.

**Signals that the endpoint layer has stopped being thin.**
| Signal | Consequence |
|---|---|
| Database queries in the handler | No place to test the rule, and no transaction boundary |
| Business conditions expressed as HTTP status codes | The rules cannot be reused by a worker or a message handler |
| The same logic copied into a controller and a background service | They drift, and one of them is wrong |
| Handlers longer than a screen | Nobody will read them in a review |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Web framework | ASP.NET Core minimal APIs and controllers | Same ASP.NET Core; or Spring Boot, Express, FastAPI | Same | Spring Boot, NestJS, FastAPI, Go net/http |
| Dependency injection container | Built-in Microsoft.Extensions.DependencyInjection | Same, or Spring, Guice | Same | Autofac, Lamar, Scrutor for extensions |
| API authentication | Microsoft.Identity.Web with Entra ID; JwtBearer with any OIDC provider | Cognito with JwtBearer; API Gateway authorisers | Identity Platform, IAP | Auth0, Okta, Keycloak |
| API documentation | OpenAPI generation built into the SDK (verify current package), Swagger UI or Scalar | Same, plus API Gateway export | Same, plus Apigee portal | Redoc, Stoplight |
| Validation | Data annotations, minimal API validation (verify), FluentValidation | Same | Same | FluentValidation |
| Object mapping | Manual mapping, Mapperly source generator, AutoMapper (verify licensing changes) | Same | Same | MapStruct for Java |
| Rate limiting | Built-in rate limiting middleware, plus API Management policies | API Gateway throttling, WAF rate rules | Apigee quotas, Cloud Armor | Kong, Envoy, Redis-based limiters |
| Health checks | Microsoft.Extensions.Diagnostics.HealthChecks with the AspNetCore.HealthChecks community packages | ALB and ECS health checks | Cloud Run and GKE probes | Kubernetes probes |
| Background processing | BackgroundService, Azure Functions, Container Apps jobs | Lambda, ECS scheduled tasks | Cloud Run jobs, Cloud Scheduler | Hangfire, Quartz.NET, Temporal |

**Choose ASP.NET Core with Entra ID** when the organisation's identity is already Microsoft: `Microsoft.Identity.Web` removes most of the token-validation code and keeps Conditional Access in play. **Choose a generic OIDC setup** when the identity provider is Auth0, Okta or Keycloak: the middleware is the same, only the configuration differs. Keep the authorisation decision in policies rather than scattered `if` statements, so a provider change does not reach into business code.

## 9. How to use it (hands-on, Azure first)
1. **Build an API and read the pipeline.** Create a minimal API, add the authentication, authorization and rate-limiting middleware, then deliberately move `UseAuthentication` after `UseAuthorization` and observe the failure. Put it back.
2. **Reproduce a captive dependency:** register a `Singleton` that takes a `Scoped` dependency, run with scope validation off, and watch it misbehave under parallel requests. Then enable validation and see the host refuse to start.
```csharp
builder.Host.UseDefaultServiceProvider((ctx, o) => {
    o.ValidateScopes = true;      // on by default in Development
    o.ValidateOnBuild = true;     // fail at start-up, not at first request
});
```
3. **Options pattern with validation:** bind a configuration section to a class, add data annotations, call `ValidateOnStart`, then remove a required setting and confirm the application fails to start rather than failing a request later.
4. **Configuration precedence:** set the same key in `appsettings.json`, an environment variable and a command-line argument, and print which wins.
5. **Protect it with Entra ID:** register the API and a client application, expose a scope, require it in a policy, and call the API with and without the scope to see 401 against 403.
6. **Health checks:** add a liveness endpoint that returns healthy unconditionally and a readiness endpoint that checks the database, then stop the database and confirm the instance stops receiving traffic without being restarted.
7. **ProblemDetails:** add exception-handling middleware returning RFC 9457 problem details, and confirm no stack trace reaches the client in production configuration.
8. **OpenAPI in the pipeline:** generate the document at build time and fail the build if it changes without a version bump.
9. **Rate limiting:** add a fixed-window limiter, exceed it, and confirm a 429 with `Retry-After`.
- AWS: the same application behind API Gateway with a JWT authoriser. GCP: the same behind Apigee or API Gateway.

## 10. Architecture patterns and a reference scenario
**Reference scenario: a production ASP.NET Core service.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/05-02-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Client[Clients] --> FD[Front Door with WAF]
    FD --> APIM[API Management: validate-jwt, quotas, versioning]
    APIM --> App[ASP.NET Core on Container Apps]
    App --> Mw[Pipeline: exception handler, routing, authentication, authorization, rate limiting]
    Mw --> EP2[Thin endpoints]
    EP2 --> UC2[Use cases in the application layer]
    UC2 --> Dom2[Domain rules]
    UC2 --> Repo[(EF Core against Azure SQL, managed identity)]
    UC2 --> Http[Typed HttpClient with the standard resilience handler]
    UC2 --> Pub[Publish events to Service Bus]
    App --> HC[Health: live and ready endpoints]
    App --> OT[OpenTelemetry to Application Insights]
    App --> Cfg[Configuration: App Configuration plus Key Vault references, bound and validated at start-up]
```

</details>
Patterns: *thin endpoints, rich application layer*; *policy-based authorisation*; *options pattern with start-up validation*; *problem details for every error*; *separate liveness and readiness*; *defence in depth, with the API validating tokens even behind a gateway that already did*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Separate liveness and readiness; fail fast at start-up on bad configuration; graceful shutdown so in-flight requests finish; timeouts on every outbound call; rate limiting as a safety net. |
| Security | Validate tokens in the API even behind a gateway; policies rather than scattered checks; no stack traces in responses; secrets from Key Vault through configuration providers, never in appsettings; HTTPS and HSTS; CORS restricted to known origins. |
| Cost Optimization | The framework is free; cost comes from the hosting plan and from inefficiency such as synchronous blocking that forces more instances. Check current pricing for the hosting choice. |
| Operational Excellence | Structured logging with correlation identifiers, OpenAPI generated in the pipeline, configuration validated at start-up, consistent solution structure across services so engineers can move between them. |
| Performance Efficiency | Keep handlers thin and asynchronous end to end; reuse typed HttpClients rather than creating them per call; prefer streaming for large payloads; measure with a warm process. |

## 12. Security, governance and cost
Validate the token in the API itself, not only at the gateway, because an internal caller may bypass the gateway. Use policies and app roles rather than checking claims inline. Return problem details without internal detail. Keep CORS narrow and never reflect arbitrary origins. Put secrets in Key Vault and reach them with a managed identity through a configuration provider, so no secret appears in a file or an environment variable. Apply the built-in rate limiter as a backstop. Review the middleware order in code review: a security middleware in the wrong place is silently ineffective.

## 13. Common pitfalls and anti-patterns
- Middleware in the wrong order, so authentication or CORS never applies.
- A `Scoped` service captured by a `Singleton`, producing cross-request data bugs under load.
- Business logic in endpoint handlers, so nothing can be unit tested or reused.
- Configuration read ad hoc instead of bound and validated, so a missing setting fails at the first request in production.
- A liveness probe that checks the database, turning a dependency blip into a restart storm.
- Stack traces returned to clients.
- `DbContext` registered as a `Singleton`.
- Four projects and five abstractions for a service with three endpoints.

## 14. Solution Architect decision lens
**Trade-offs:** structure against speed: layering pays for itself when the domain has real rules, and costs for a service that only forwards data, so match the structure to the complexity rather than to a template. **Stakeholder questions:** Where do the business rules live, and can they be tested without HTTP? Is the token validated at the service as well as the gateway? What fails at start-up and what fails at the first request? Which probe does what? Can a new engineer find the use cases in a minute? **Checklist:** [ ] middleware order reviewed [ ] service lifetimes correct and scope validation on [ ] endpoints thin [ ] options bound and validated at start-up [ ] authorisation in policies [ ] problem details for errors [ ] liveness and readiness separated [ ] OpenAPI generated in the pipeline [ ] rate limiting present [ ] secrets from Key Vault through configuration.

## 15. Glossary
- **Host builder:** the code that sets up an application before it starts.
- **Middleware:** a step that every request passes through.
- **Pipeline order:** the order of those steps, which changes the behaviour.
- **Terminal middleware:** a step that answers and passes nothing on.
- **Dependency injection:** parts receive what they need from outside instead of creating it.
- **Transient, scoped, singleton:** a new object every time, one per request, or one for the whole application.
- **Captive dependency:** a long-lived object holds a short-lived one for too long.
- **Scope validation:** a check that finds captive dependencies at start.
- **Options pattern:** settings read into typed classes.
- **ValidateOnStart:** settings are checked at start, not at first use.
- **Configuration provider and precedence:** a source of settings, and the order in which later sources win.
- **Minimal API:** a short way to write HTTP APIs in ASP.NET Core.
- **Endpoint routing:** matching an address to the code that answers it.
- **Filter:** code that runs around one endpoint.
- **Model binding:** turning a request into typed values.
- **ProblemDetails and RFC 9457:** the standard JSON format for errors.
- **JwtBearer:** the ASP.NET Core part that checks access tokens.
- **Microsoft.Identity.Web:** Microsoft's library for using Entra ID in web applications.
- **Scope versus app role:** a scope is used with a signed-in user; an app role also works for services.
- **Authorization policy:** a named rule that decides who may pass.
- **Health check:** an address that reports whether the application works.
- **Liveness and readiness:** "restart me if this fails" against "send me no traffic yet".
- **BackgroundService:** the .NET class for work that runs beside requests.
- **Graceful shutdown:** finishing current work before stopping.
- **Rate limiting middleware:** limits how many requests a caller may send.

## 16. Self-check questions and an exercise
1. Why does middleware order matter, and give one example where the wrong order silently removes a control.
2. What is a captive dependency and how do you make the application fail fast on one?
3. Which dependency injection lifetime should a `DbContext` have, and why?
4. What is the difference between a 401 and a 403 response?
5. Why should a liveness probe not check the database?
6. What does the options pattern with start-up validation prevent?
7. When would you choose controllers over minimal APIs?
8. Why validate the access token in the API when the gateway already did?

**Exercise.** Review a service where the handler opens a database connection, catches all exceptions and returns 500 with the message, registers the `DbContext` as a singleton, checks `User.IsInRole` inline, and has one `/health` endpoint used for both probes. List the problems in priority order and write the target design.

**Answers.** 1) Each middleware can short-circuit or modify the request, so a control placed after the endpoint mapping never runs; placing authentication after authorization means authorization sees no identity. 2) A scoped service captured by a singleton, which then reuses one request's instance forever; enable scope validation and validate on build so the host throws at start-up. 3) Scoped, because it is a unit of work per request and is neither thread-safe nor intended to outlive the request. 4) 401 means the request was not authenticated or the token was invalid; 403 means it was authenticated but lacks the required permission. 5) Because a dependency failure would restart every instance, converting a brief outage in the dependency into a full outage. 6) A missing or invalid setting failing at the first production request rather than at deployment. 7) For a large API surface, or where filters and model-binding conventions are already serving the team well. 8) Because internal callers can reach the service without passing the gateway, and defence in depth assumes one layer will be bypassed. Exercise: priority order is the singleton `DbContext` (data corruption under load), the inline role check (not testable, not policy-driven), the shared health endpoint (restart storms), the catch-all returning internal messages (information disclosure), and the data access in the handler (untestable); the target is a scoped `DbContext`, authorisation policies, separate live and ready endpoints, exception middleware producing problem details, and use cases in an application layer.

## 17. Further reading
- ASP.NET Core fundamentals: middleware, dependency injection and configuration ([learn.microsoft.com/aspnet/core/fundamentals](https://learn.microsoft.com/aspnet/core/fundamentals), verify)
- Minimal APIs overview ([learn.microsoft.com/aspnet/core/fundamentals/minimal-apis](https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis), verify)
- Microsoft.Identity.Web documentation for protecting web APIs (verify)
- Health checks in ASP.NET Core (verify)
- [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) Problem Details for HTTP APIs

## 18. Gaps identified and filled
**Also covered:** the host and pipeline model with ordering consequences, dependency injection lifetimes and the captive dependency failure, minimal APIs against controllers, solution structure with dependency direction, Entra ID protection with the 401 and 403 distinction, configuration precedence and the options pattern, health probe separation, and a production reference architecture.

**See also:** [Design patterns and principles](03-Design-Patterns-and-Principles.md) for the patterns behind middleware, dependency injection and the options pattern.

---
**Previous:** [The .NET platform for architects: runtimes, versions, project types, hosting](01-NET-Platform-Fundamentals-for-Architects.md) · **Next:** [Design patterns and principles](03-Design-Patterns-and-Principles.md) · [Learning path](../LEARNING-PATH.md)
