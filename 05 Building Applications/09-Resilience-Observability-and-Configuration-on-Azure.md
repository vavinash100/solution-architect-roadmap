# 09 Making .NET production-ready on Azure: resilience, observability, configuration, secrets and feature flags

**Step 72 of 219** · [Stage 5: Building applications](../LEARNING-PATH.md#stage-5-building-applications) · about 5 h


> Information reflects December 2026. **Web-checked (Dec 2026):** Microsoft.Extensions.Http.Resilience and Microsoft.Extensions.Resilience are built on Polly v8, developed with the Polly community; Microsoft.Extensions.Http.Resilience is the successor to Microsoft.Extensions.Http.Polly and is recommended for new projects; AddStandardResilienceHandler stacks several strategies in order (overall timeout, retry, rate limiter, circuit breaker, attempt timeout), and AddStandardHedgingHandler adds hedging. Package versions and option names change: verify before use. No prices are stated.

## 1. Title and learning goals
- Add resilience to outbound calls with the standard resilience handler, and know what each strategy does and when it hurts.
- Instrument an application with OpenTelemetry into Application Insights, and know what to log, trace and measure.
- Load configuration from App Configuration and Key Vault with a managed identity, and use feature flags safely.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[ASP.NET Core application architecture](02-ASP-NET-Core-Application-Architecture.md); [Azure Monitor](07-Azure-Monitor-and-Observability-in-Practice.md) and [Circuit breakers and resilience](../03%20System%20Design/14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md).

## 4. Why
An application that works in testing becomes a production system when it survives a slow dependency, explains itself when something fails, and can be reconfigured without a redeployment. These three capabilities are usually added late, under pressure, and inconsistently across services; wiring them once in a shared library is one of the highest-value things an architect can standardise.

## 5. What it is
**Three separate concerns, often confused.**
| Concern | Question it answers | Mechanism |
|---|---|---|
| Resilience | What happens when a dependency is slow or failing? | Timeouts, retries, circuit breakers, rate limiters, hedging, fallbacks |
| Observability | What is happening, and why did that request fail? | Logs, metrics, traces, with correlation |
| Configuration | How do we change behaviour without redeploying? | Configuration providers, feature flags, secrets |

**The resilience strategies [Web-checked].** The standard resilience handler stacks these, and a request passes through them in order.
| Strategy | What it does | The cost if misused |
|---|---|---|
| **Overall timeout** | Caps the total time including all retries | Too long and callers queue; too short and legitimate slow calls fail |
| **Retry** | Repeats a failed attempt with backoff and jitter | Retrying a non-idempotent call duplicates work; retrying an overloaded dependency makes it worse |
| **Rate limiter** (bulkhead) | Caps concurrent calls so one dependency cannot consume all the threads | Set too low it becomes the bottleneck |
| **Circuit breaker** | After repeated failures, fails fast for a period instead of calling | Too sensitive and it opens on normal noise |
| **Attempt timeout** | Caps a single attempt | Must be shorter than the overall timeout or it never fires |
| **Hedging** | Sends a second request if the first is slow, takes the first answer | Multiplies load; only for idempotent, latency-critical reads |
| **Fallback** | Returns a degraded answer | Hides failures if you do not also alert |

The rule that holds them together: **retry only what is safe to repeat.** A retried `POST` without an idempotency key creates two orders ([Idempotency and retries](../03%20System%20Design/12-Idempotency-and-Retries.md)).

**The three telemetry signals.**
| Signal | What it is | Keep in mind |
|---|---|---|
| **Logs** | Structured events with properties | Expensive at volume; sample and set levels per category |
| **Metrics** | Numbers aggregated over time | Cheap, always on, the basis of alerts and dashboards |
| **Traces** | A tree of spans across services for one operation | The thing that answers 'where did the time go?' |
All three are produced by **OpenTelemetry** in modern .NET, which is vendor-neutral: the same instrumentation can export to Application Insights or anywhere else.

**Configuration sources, layered.** `appsettings.json`, environment-specific files, environment variables, command line, and then the Azure providers: **App Configuration** for centralised settings and feature flags, and **Key Vault** for secrets, often referenced from App Configuration so there is one place to look. All of it reached with a **managed identity**, so the application holds no credential of any kind.

## 6. How it works
**1. Resilience in one picture.**
![Animated diagram: 6. How it works](../images/05-09-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Call[Outbound call] --> OT[Overall timeout]
    OT --> RL[Rate limiter: cap concurrency]
    RL --> CB{Circuit breaker open?}
    CB -->|open| Fast[Fail fast, no call made]
    CB -->|closed| RT[Retry loop with backoff and jitter]
    RT --> AT[Attempt timeout]
    AT --> Dep[Dependency]
    Dep -->|success| Ret[Return]
    Dep -->|transient failure| RT
    RT -->|attempts exhausted| Err[Error, and the breaker counts it]
```

</details>
```csharp
builder.Services.AddHttpClient<CatalogClient>(c => c.BaseAddress = new Uri(baseUrl))
    .AddStandardResilienceHandler();   // verify current option names before customising
```
One line gives timeout, retry, rate limiting and circuit breaking with defaults. Customise only with evidence, because every number you change is a number you then own.

**2. Why jitter matters.**
![Animated diagram: 6. How it works](../images/05-09-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph NoJ[Retry without jitter]
        A1[100 clients fail at once] --> A2[All wait exactly 2 seconds] --> A3[All retry at the same instant] --> A4[Dependency knocked over again]
    end
    subgraph WithJ[Retry with jitter]
        B1[100 clients fail at once] --> B2[Each waits a randomised interval] --> B3[Retries spread out] --> B4[Dependency recovers]
    end
```

</details>
**3. Where resilience belongs, and where it does not.**
![Animated diagram: 6. How it works](../images/05-09-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    Q[An outbound call] --> A{Is it idempotent?}
    A -->|no| B[Do not retry blindly: add an idempotency key first, or retry only on connection failures where you know nothing was sent]
    A -->|yes| C{Is the dependency shared and under load?}
    C -->|yes| D[Retry with backoff and jitter, plus a circuit breaker, and a conservative concurrency cap]
    C -->|no| E[Retry with backoff and jitter]
    Q --> F{Is it a database call?}
    F -->|yes| G[Use the provider's execution strategy, not an HTTP resilience handler]
    Q --> H{Is it a message consumer?}
    H -->|yes| I[Let the broker redeliver and dead-letter, rather than retrying forever in process]
```

</details>
A common mistake is stacking retries at several layers: the client retries three times, the gateway retries three times, the service retries three times, and one failure becomes twenty-seven calls. Decide which layer owns retry, and make the others fail fast.

**4. Observability wiring.**
![Animated diagram: 6. How it works](../images/05-09-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    App[ASP.NET Core application] --> OTel[OpenTelemetry SDK]
    OTel --> Tr[Traces: incoming requests, outgoing HTTP, database calls]
    OTel --> Me[Metrics: request rate, duration, errors, custom counters]
    OTel --> Lo[Logs: structured, with the trace identifier attached]
    Tr & Me & Lo --> Exp[Exporter: Azure Monitor, or OTLP to another backend]
    Exp --> AI[Application Insights and Log Analytics]
    AI --> Dash[Dashboards, alerts, application map, end-to-end transaction view]
```

</details>
```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(t => t.AddAspNetCoreInstrumentation().AddHttpClientInstrumentation())
    .WithMetrics(m => m.AddAspNetCoreInstrumentation().AddRuntimeInstrumentation())
    .UseAzureMonitor();   // verify current package and method names
```
**5. One request across services.**
![Animated diagram: 6. How it works](../images/05-09-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Orders API
    participant B as Inventory API
    participant D as Database
    C->>A: POST /orders with traceparent header
    A->>A: span: handle request, trace id 4bf9...
    A->>B: GET /stock, traceparent propagated
    B->>B: span: child of the orders span
    B->>D: SELECT, span recorded
    D-->>B: rows
    B-->>A: response
    A-->>C: 201
    Note over A,D: one trace identifier joins every span, every log line and the exception
```

</details>
The practical payoff: a support ticket carries one identifier, and one query returns the whole story. Put the trace identifier in the error response and in every log line.

**6. What to log, and what not to.**
| Do | Do not |
|---|---|
| Structured properties, not interpolated strings | Personal data, tokens, secrets, full request bodies |
| The trace identifier on every entry | A log line per loop iteration |
| Business events worth counting | `Information` level for everything in production |
| Exceptions once, at the boundary that handles them | The same exception logged at four levels on the way up |

**7. Configuration and secrets with no credentials.**
![Animated diagram: 6. How it works](../images/05-09-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    App2[Application with a managed identity] --> AC[Azure App Configuration]
    AC --> Set[Settings, labelled per environment]
    AC --> FF[Feature flags]
    AC -.Key Vault references.-> KV[(Key Vault)]
    App2 -.direct for secrets if preferred.-> KV
    KV --> Sec[Secrets, certificates, keys]
    AC --> Refresh[Sentinel key change triggers a refresh without restart]
```

</details>
Use labels for environments so one store serves all of them. Use a sentinel key so a single change signals the application to reload, instead of polling every key. Cache aggressively: configuration providers that call out on every read become a dependency on the hot path.

**8. Feature flags, used properly.**
![Animated diagram: 6. How it works](../images/05-09-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    F[New behaviour behind a flag] --> R[Release: deploy with the flag off]
    R --> T[Enable for internal users by filter]
    T --> P[Percentage rollout, watching error rate and latency]
    P --> Full[100 percent]
    Full --> Clean[Remove the flag and the old branch within an agreed window]
    P -->|problem| Off[Turn off: no redeployment, seconds to recover]
```

</details>
Flags separate *deploy* from *release*, which is what makes a rollback instant. The discipline that is always missed: **remove the flag afterwards.** A codebase with a hundred stale flags has a hundred untested combinations.

## 7. Need and when to use it
**Use the standard resilience handler** on every outbound HTTP call, with defaults until you have evidence. **Use the database provider's execution strategy** for database calls rather than an HTTP handler. **Use the broker's redelivery and dead-lettering** for message consumers. **Use OpenTelemetry** from the first commit, not after the first incident. **Use App Configuration and Key Vault** with a managed identity rather than environment variables holding secrets. **Use feature flags** for risky changes and gradual rollout. **Avoid** retries at more than one layer, hedging on anything that writes, logging personal data, a configuration provider on the hot path, and flags that outlive their purpose.

**Setting the numbers.**
| Setting | Starting point | How to refine |
|---|---|---|
| Attempt timeout | Shorter than the dependency's 99th percentile plus headroom | Measure, do not guess |
| Overall timeout | Below the caller's own timeout, so you fail before they do | Work inward from the user-facing budget |
| Retry count | Two or three attempts | More adds load, rarely helps |
| Backoff | Exponential with jitter | Always jitter |
| Circuit breaker | Open on a failure ratio over a sampling window | Too sensitive trips on normal noise |
| Concurrency cap | Enough for peak, less than the dependency can take | Watch the dependency's saturation metric |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| HTTP resilience | Microsoft.Extensions.Http.Resilience on Polly v8; Microsoft.Extensions.Http.Polly for older Polly | Same libraries; AWS SDK retry configuration for AWS calls | Same; Google Cloud client library retries | Polly directly, resilience4j for Java |
| Telemetry instrumentation | OpenTelemetry with the Azure Monitor exporter; the classic Application Insights SDK on older applications | OpenTelemetry with the X-Ray or ADOT collector | OpenTelemetry with Cloud Trace and Cloud Monitoring | OpenTelemetry to Jaeger, Grafana Tempo, Datadog, Honeycomb |
| Telemetry backend | Application Insights and Log Analytics | CloudWatch and X-Ray | Cloud Operations suite | Grafana stack, Datadog, New Relic, Elastic |
| Centralised configuration | Azure App Configuration | AppConfig, Parameter Store | Runtime Configuration (verify) | Consul, etcd, Spring Cloud Config |
| Secrets | Azure Key Vault with managed identity, Managed HSM | Secrets Manager, Parameter Store with KMS | Secret Manager | HashiCorp Vault |
| Feature flags | App Configuration feature management with Microsoft.FeatureManagement | AppConfig feature flags | Firebase Remote Config (verify) | LaunchDarkly, Unleash, Flagsmith |
| Health and readiness | ASP.NET Core health checks with platform probes | ALB and ECS health checks | Cloud Run and GKE probes | Kubernetes probes |
| Distributed context | W3C traceparent propagation, built in | Same | Same | Same |

**Choose OpenTelemetry** regardless of backend: it keeps the instrumentation portable and the backend replaceable, which is the one observability decision that is expensive to reverse. **Choose Application Insights** when the estate is Azure, for the application map and end-to-end transaction view. **Choose App Configuration plus Key Vault** over environment variables once more than one service shares settings. **Choose a dedicated flag product** only when you need targeting and experimentation beyond what App Configuration's filters provide.

## 9. How to use it (hands-on, Azure first)

> **Update, December 2026:** for new ASP.NET Core apps Microsoft now recommends the Microsoft OpenTelemetry Distro (`Microsoft.OpenTelemetry`). Existing `UseAzureMonitor()` setups keep working. See [Logging, OpenTelemetry and tools](08-Logging-OpenTelemetry-and-Observability-Tooling.md).
1. **Add resilience and prove it.** Add `AddStandardResilienceHandler` to a typed client, point it at a test endpoint you can make slow and fail, and watch retries and the breaker in the logs.
2. **Break it deliberately:** remove the jitter, start 100 concurrent clients against a dependency you have made fail, and watch the synchronised retry storm. Restore jitter and repeat.
3. **Stacked retries:** add retry at the client, the gateway and the service, then count the actual calls for one failure. Decide which layer owns it and remove the others.
4. **Non-idempotent retry:** retry a `POST` that creates an order and confirm you get duplicates. Then add an idempotency key and repeat.
5. **Instrument with OpenTelemetry:** add ASP.NET Core, HttpClient and runtime instrumentation and export to Application Insights. Call an endpoint that fans out to two services and read the end-to-end transaction view.
6. **Correlate:** include the trace identifier in the problem-details response and in every log entry, then take a trace identifier from a response and find every related log line with one query.
7. **Custom metric:** add a counter for a business event, chart it, and set an alert.
8. **Configuration without secrets:** move settings to App Configuration with environment labels and secrets to Key Vault, connect with a managed identity, and confirm the application has no connection string or password anywhere.
9. **Refresh without restart:** add a sentinel key, change a setting, and watch the application pick it up.
10. **Feature flag rollout:** release a change behind a flag, enable it for 10 percent, watch the error rate, then turn it off and confirm recovery without a deployment. Add a calendar reminder to remove the flag.
- AWS: the same instrumentation exported to ADOT and X-Ray, with AppConfig and Secrets Manager. GCP: Cloud Trace and Secret Manager.

## 10. Architecture patterns and a reference scenario
**Reference scenario: a service that behaves well under failure.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/05-09-8.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    User --> FD[Front Door] --> API[ASP.NET Core service]
    API --> Cfg[Configuration: App Configuration with labels, Key Vault references, managed identity]
    API --> Flags[Feature flags with percentage filters]
    API --> HC[Health: live and ready]
    API -->|typed HttpClient with the standard resilience handler| Dep1[Downstream service]
    API -->|execution strategy for transient faults| DB[(Azure SQL)]
    API -->|publish| SB[(Service Bus with dead-letter queue)]
    API --> OTel2[OpenTelemetry: traces, metrics, logs with trace identifiers]
    OTel2 --> AI2[Application Insights]
    AI2 --> Al[Alerts: error rate, latency at the 95th percentile, dependency failures, breaker opens]
    AI2 --> Map[Application map and end-to-end transactions]
```

</details>
Patterns: *one shared service-defaults library* that wires resilience, telemetry, health and configuration identically in every service; *retry owned by exactly one layer*; *trace identifier surfaced to the user*; *deploy separated from release by flags*; *alerts on symptoms users feel, not on every exception*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Timeouts and circuit breakers on every outbound call; retry only idempotent work; the broker owns redelivery for messages; graceful degradation with a fallback where a degraded answer beats an error; test the failure paths, not only the happy path. |
| Security | No secrets in configuration files or environment variables: Key Vault through a managed identity; never log tokens, personal data or full bodies; restrict who can change a feature flag in production, because a flag is a production change. |
| Cost Optimization | Telemetry volume is a real cost: sample traces, set log levels per category, keep metrics as the always-on signal, and set retention deliberately. Check current pricing for Application Insights and Log Analytics. |
| Operational Excellence | Standardise the wiring in a shared library so every service behaves the same; alert on symptoms with runbook links; remove stale feature flags on a schedule; review resilience settings after each incident. |
| Performance Efficiency | Resilience adds latency by design: budget the overall timeout inward from the user-facing target, keep attempt timeouts short, and make sure a concurrency cap is not quietly the bottleneck. |

## 12. Security, governance and cost
Reach configuration and secrets with a managed identity so nothing is stored. Give the identity read access only to the settings it needs. Treat a feature flag change as a production change: audit it, restrict it, and alert on it. Keep personal data and tokens out of telemetry, and review what the instrumentation captures by default, including query strings and headers. Sample rather than disable telemetry, so a security investigation still has evidence. Do not return internal exception detail in responses; return a trace identifier and keep the detail in the backend.

## 13. Common pitfalls and anti-patterns
- Retries at several layers multiplying one failure into many calls.
- Retrying non-idempotent operations and creating duplicates.
- Retry without jitter, synchronising clients into a thundering herd.
- A circuit breaker tuned so tightly it opens on normal noise.
- Hedging on a write path.
- Adding observability after the first incident rather than before.
- Logging personal data or tokens.
- A configuration provider called on every request.
- Feature flags that are never removed.
- Alerting on every exception, so nobody reads the alerts.

## 14. Solution Architect decision lens
**Trade-offs:** robustness against latency, cost and complexity: every resilience strategy and every telemetry signal has a price, and the goal is a small set of well-chosen defaults applied consistently rather than bespoke settings per service. **Stakeholder questions:** Which layer owns retry? Is every retried operation safe to repeat? What is the user-facing latency budget, and do the timeouts fit inside it? Can we trace one request end to end today? What can be changed without a deployment, and who may change it? What does telemetry cost per month? **Checklist:** [ ] standard resilience handler on outbound calls [ ] execution strategy for the database [ ] retry owned by one layer [ ] idempotency where retries can duplicate [ ] OpenTelemetry traces, metrics and logs with correlation [ ] trace identifier surfaced in errors [ ] secrets in Key Vault via managed identity [ ] configuration refresh without restart [ ] feature flags with a removal date [ ] alerts on user-visible symptoms with runbooks.

## 15. Glossary
- **Resilience strategy:** one way to handle failure, such as a retry or a timeout.
- **Standard resilience handler:** the ready-made set of strategies for HTTP calls in .NET.
- **Hedging:** sending a second request when the first is slow, and using the faster answer.
- **Bulkhead and concurrency limiter:** a limit on parallel calls, so that one problem cannot use everything.
- **Circuit breaker states:** closed (calls pass), open (calls are stopped) and half-open (a test call is allowed).
- **Exponential backoff:** waiting longer after each failed attempt.
- **Jitter:** randomness in the waiting time.
- **Thundering herd:** many clients returning at the same moment.
- **Idempotency key:** a unique value that lets the server recognise a repeated request.
- **Execution strategy:** automatic retries for short database failures.
- **OpenTelemetry:** the open standard for metrics, logs and traces.
- **Span and trace:** one timed step, and the whole path of a request.
- **Traceparent and W3C trace context:** the standard header that passes the trace id on.
- **Exporter:** sends telemetry to a certain tool.
- **OTLP:** the protocol that OpenTelemetry uses to send data.
- **Structured logging:** log entries with named fields in place of plain text.
- **Log level and category:** how serious an entry is, and where it came from.
- **Sampling:** keeping only a part of the data to save cost.
- **Application Insights application map:** a picture of your services and the calls between them.
- **App Configuration label:** a version of a setting, for example per environment.
- **Sentinel key:** one setting that you change last, to tell applications to reload.
- **Key Vault reference:** a setting that points to a secret instead of holding it.
- **Managed identity:** an identity that Azure creates and looks after for your application, with no password to store.
- **Feature flag and filter:** a switch for a feature, and the rule that decides who gets it.
- **Progressive rollout:** giving a feature to more and more users.

## 16. Self-check questions and an exercise
1. Name the strategies in the standard resilience handler and the order a request passes through them.
2. Why does retry need jitter?
3. What goes wrong when three layers each retry three times?
4. Which calls should use the database execution strategy rather than an HTTP resilience handler?
5. What are the three telemetry signals, and which is cheapest to keep always on?
6. Why put the trace identifier in the error response?
7. What is a sentinel key in App Configuration for?
8. What separates deployment from release, and why does that make rollback faster?

**Exercise.** Design the production-readiness wiring for a new service: resilience settings with the reasoning behind each number, the telemetry you would emit and the three alerts you would create, the configuration and secret sources, and the feature-flag policy including removal.

**Answers.** 1) Overall timeout, retry, rate limiter, circuit breaker, attempt timeout. 2) Without it, clients that failed together retry together and knock the recovering dependency over again. 3) One failure becomes up to twenty-seven calls, amplifying load on an already failing dependency. 4) Database calls: the provider's execution strategy understands which errors are transient and how to handle transactions. 5) Logs, metrics and traces; metrics are cheapest and should be always on. 6) So a user or support ticket carries an identifier that finds the whole story in one query, without exposing internal detail. 7) A single key whose change signals the application to reload configuration, instead of polling every key. 8) Feature flags: the code ships disabled and is released by a flag change, so a rollback is a flag toggle measured in seconds rather than a redeployment. Exercise: start from defaults with the overall timeout set inside the user-facing budget, two retries with jitter, breaker on a failure ratio, concurrency cap below the dependency's capacity; emit request rate, duration and error metrics plus traces and structured logs with trace identifiers; alert on error rate, 95th-percentile latency and breaker opens, each with a runbook; settings in App Configuration with labels and secrets in Key Vault via managed identity; flags created with an owner and a removal date, reviewed monthly.

## 17. Further reading
- [learn.microsoft.com/dotnet/core/resilience/http-resilience](https://learn.microsoft.com/dotnet/core/resilience/http-resilience) (web-checked)
- Building resilient cloud services with .NET on the .NET blog (web-checked)
- OpenTelemetry in .NET and the Azure Monitor OpenTelemetry distro (learn.microsoft.com, verify)
- Azure App Configuration and feature management documentation (verify)
- Azure Key Vault configuration provider for .NET (verify)

## 18. Gaps identified and filled
**Also covered:** the standard resilience handler and each strategy with its failure mode, jitter and layered-retry analysis, where resilience does not belong, OpenTelemetry wiring and trace correlation, logging rules, App Configuration and Key Vault with managed identity, refresh without restart, and feature-flag rollout with removal discipline.

---
**Previous:** [Logging, OpenTelemetry and observability tools](08-Logging-OpenTelemetry-and-Observability-Tooling.md) · **Next:** [Aspire and Blazor: composing distributed applications and choosing a web UI model](10-Aspire-and-Blazor.md) · [Learning path](../LEARNING-PATH.md)
