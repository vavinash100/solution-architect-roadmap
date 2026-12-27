# 08 Logging, OpenTelemetry and observability tools: what each one is and which you need

**Step 71 of 218** · [Stage 5: Building applications](../LEARNING-PATH.md#stage-5-building-applications) · about 4 h


> Information reflects December 2026. .NET and Azure first. Keys and endpoints are placeholders.

## 1. Title and learning goals
- Separate the four layers: logging API, logging library, telemetry standard, backend.
- Explain Serilog, NLog, log4net, OpenTelemetry, Elasticsearch, Application Insights and CloudWatch.
- Wire a .NET service so that changing the backend does not mean rewriting code.

## 2. Level path
Beginner: sections 4 to 6. Intermediate: section 9. Architect: sections 8, 10 and 14.

## 3. Prerequisites
[Azure Monitor in practice](07-Azure-Monitor-and-Observability-in-Practice.md); [Observability and SLOs](../03%20System%20Design/17-Observability-and-SLOs.md).

## 4. Why
"Do we use Serilog, OpenTelemetry or Application Insights?" is not an either-or question. Usually all three can be used together, each doing a different job.

## 5. What it is

**Analogy.** A hospital. The nurse writes notes (**logging API**), with a preferred pen and form (**library**). A standard chart layout means any hospital can read them (**OpenTelemetry**). The records room stores and searches them (**backend**).

| Signal | Answers | Example |
|---|---|---|
| **Log** | What happened? | "Payment declined for order 1001" |
| **Metric** | How much, how often? | 2 percent errors, 95th percentile latency |
| **Trace** | Where did the time go across services? | gateway, orders, payments, database |

| Layer | Job | Examples |
|---|---|---|
| 1. Logging API | What your code calls | `ILogger` (.NET), SLF4J (Java) |
| 2. Logging library | Formats, enriches, routes | Serilog, NLog, log4net, built-in providers |
| 3. Telemetry standard | Vendor-neutral collect and send | OpenTelemetry (API, SDK, OTLP, Collector) |
| 4. Backend | Store, search, chart, alert | Azure Monitor, CloudWatch, Elastic, Grafana, Datadog, Splunk |

## 6. How it works
![Animated: from a log line in code to an alert](../images/05-08-1.svg)

### The logging libraries

| Library | What it is | Choose when | Watch |
|---|---|---|---|
| **ILogger** (Microsoft.Extensions.Logging) | Built-in abstraction and simple providers | Always: write your code against it | Built-in providers have few destinations |
| **Serilog** | Structured logging with many "sinks" and enrichers | New .NET services wanting rich structured output | Manage sink packages; flush on shutdown |
| **NLog** | Mature, configuration-driven, fast | Teams who like XML or JSON routing rules | Configuration can grow complex |
| **log4net** | Apache's long-standing .NET logger (Java's log4j ported) | Existing applications already using it | Older design; structured logging is weaker |

The 2021 "Log4Shell" flaw was in Java's **log4j**, not in log4net. Keep any logging library patched.

### OpenTelemetry (OTel)
An open standard from the Cloud Native Computing Foundation (CNCF). It is **not** a database or a dashboard.

| Part | Role |
|---|---|
| API and SDK | Create traces, metrics and logs in your language |
| Instrumentation libraries | Automatic telemetry for ASP.NET Core, HTTP, SQL and more |
| Semantic conventions | Agreed names such as `http.request.method` |
| OTLP | The protocol that carries the data |
| Collector | Optional service that receives, filters, samples and forwards |

**Trace context:** the W3C `traceparent` header carries the trace ID from service to service, so one search shows the whole request.

![Animated: one request traced across services](../images/05-08-2.svg)

### Elasticsearch, Elastic and ELK
**Elasticsearch** is a search and analytics engine. **Logstash** and **Beats** or Elastic Agent collect; **Kibana** shows. Together: the ELK or Elastic Stack. Elasticsearch and Kibana source is offered under AGPL, SSPL or the Elastic License. **OpenSearch** is the Apache-licensed fork, offered by AWS as a managed service. Elastic accepts OpenTelemetry data and ships its own distributions of it.

### Application Insights, CloudWatch and Google Cloud Observability
- **Application Insights** is the application performance monitoring (APM) part of Azure Monitor. Data is stored in a Log Analytics workspace and queried with KQL (Kusto Query Language).
- **Amazon CloudWatch** holds AWS logs, metrics and alarms; **X-Ray** and Application Signals add tracing and APM. The X-Ray SDKs and daemon are in maintenance mode, with end of support on 25 February 2027, and AWS directs new work to OpenTelemetry.
- **Google Cloud Observability** provides Cloud Logging, Monitoring and Trace.

## 7. Need and when to use it

**Do I need Application Insights or CloudWatch if I use OpenTelemetry?** You need *a* backend. OpenTelemetry produces and moves data; something must keep it, search it and raise alerts.

| Question | Answer |
|---|---|
| Is OpenTelemetry a replacement for Application Insights? | No. It replaces the proprietary *collection SDK*, not the storage and analysis |
| Is Serilog a replacement for OpenTelemetry? | No. Serilog can *feed* OpenTelemetry |
| Do I need Elasticsearch? | Only if you choose Elastic as the backend, or need its search for other reasons |
| Can I send to two backends? | Yes, with a Collector. You pay for both |

| Situation | Sensible choice |
|---|---|
| All on Azure | ILogger, OpenTelemetry, Application Insights |
| All on AWS | ILogger, OpenTelemetry (ADOT), CloudWatch |
| Several clouds or on-premises | OpenTelemetry, Collector, one central backend (Grafana stack, Elastic, Datadog or similar) |
| Existing log4net application | Keep it, add an OpenTelemetry bridge or forward its files; migrate later |
| Local development | Aspire dashboard or Seq |

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Logs | Log Analytics | CloudWatch Logs | Cloud Logging | Elastic, Loki, Splunk |
| Metrics | Azure Monitor metrics, managed Prometheus | CloudWatch, managed Prometheus | Cloud Monitoring | Prometheus, Mimir |
| Traces and APM | Application Insights | X-Ray, Application Signals | Cloud Trace | Jaeger, Tempo, Datadog, New Relic |
| Dashboards | Workbooks, Azure Managed Grafana | CloudWatch, Amazon Managed Grafana | Cloud Monitoring | Grafana, Kibana |
| Instrumentation | Microsoft OpenTelemetry Distro | AWS Distro for OpenTelemetry | OpenTelemetry | OpenTelemetry |

## 9. How to use it (hands-on, Azure first)

### 9.1 Log the right way with ILogger
```csharp
// Good: named fields you can search
logger.LogWarning("Payment declined for order {OrderId} with reason {Reason}", orderId, reason);

// Bad: one opaque string
logger.LogWarning($"Payment declined for order {orderId}: {reason}");
```

### 9.2 Application Insights through OpenTelemetry (new ASP.NET Core apps)
```bash
dotnet add package Microsoft.OpenTelemetry
```
```csharp
using Microsoft.OpenTelemetry;

var builder = WebApplication.CreateBuilder(args);
builder.UseMicrosoftOpenTelemetry(o => o.Exporters = ExportTarget.AzureMonitor);
var app = builder.Build();
app.Run();
```
Set `APPLICATIONINSIGHTS_CONNECTION_STRING` in the environment.

| Your current setup | What to do |
|---|---|
| Already on `Azure.Monitor.OpenTelemetry.AspNetCore` (`UseAzureMonitor()`) | It keeps working; no action needed |
| Application Insights .NET SDK 2.x | Move to 3.x (built on OpenTelemetry) or to the distro |
| SDK 3.x | Do not add a distro as well |

### 9.3 Vendor-neutral setup (any backend)
```bash
dotnet add package OpenTelemetry.Extensions.Hosting
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Instrumentation.Http
```
```csharp
using System.Diagnostics;
using System.Diagnostics.Metrics;
using OpenTelemetry;
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

builder.Logging.AddOpenTelemetry(o => { o.IncludeScopes = true; o.IncludeFormattedMessage = true; });

builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("orders-api"))
    .WithTracing(t => t.AddAspNetCoreInstrumentation().AddHttpClientInstrumentation().AddSource("Orders"))
    .WithMetrics(m => m.AddAspNetCoreInstrumentation().AddHttpClientInstrumentation().AddMeter("Orders"))
    .UseOtlpExporter();   // endpoint from OTEL_EXPORTER_OTLP_ENDPOINT

// your own spans and metrics
static class Telemetry
{
    public static readonly ActivitySource Source = new("Orders");
    public static readonly Counter<long> Placed = new Meter("Orders").CreateCounter<long>("orders.placed");
}

// inside a handler
using var activity = Telemetry.Source.StartActivity("ReserveStock");
activity?.SetTag("order.id", orderId);
Telemetry.Placed.Add(1);
```
The type declaration must go after the top-level statements or in its own file.

### 9.4 Serilog feeding OpenTelemetry
```bash
dotnet add package Serilog.AspNetCore
dotnet add package Serilog.Sinks.OpenTelemetry
```
```csharp
using Serilog;

builder.Services.AddSerilog(cfg => cfg
    .ReadFrom.Configuration(builder.Configuration)
    .Enrich.FromLogContext()
    .WriteTo.Console()
    .WriteTo.OpenTelemetry(o => o.Endpoint = "http://otel-collector:4317"));
```
Your code still calls `ILogger`. Send logs by **one** route, or you store and pay for each line twice.

### 9.5 NLog and log4net
```csharp
// NLog (package NLog.Web.AspNetCore)
builder.Logging.ClearProviders();
builder.Host.UseNLog();
```
```xml
<!-- log4net: log4net.config -->
<log4net>
  <appender name="console" type="log4net.Appender.ConsoleAppender">
    <layout type="log4net.Layout.PatternLayout" value="%date %level %logger %message%newline" />
  </appender>
  <root><level value="INFO" /><appender-ref ref="console" /></root>
</log4net>
```
In containers, write to standard output and let the platform collect it.

### 9.6 A Collector that filters and fans out
```yaml
receivers:
  otlp:
    protocols: { grpc: { endpoint: 0.0.0.0:4317 }, http: { endpoint: 0.0.0.0:4318 } }
processors:
  memory_limiter: { check_interval: 1s, limit_mib: 400 }
  batch: {}
exporters:
  azuremonitor: { connection_string: "${env:APPLICATIONINSIGHTS_CONNECTION_STRING}" }
  otlphttp/elastic: { endpoint: "${env:ELASTIC_OTLP_ENDPOINT}", headers: { Authorization: "ApiKey ${env:ELASTIC_API_KEY}" } }
service:
  pipelines:
    traces:  { receivers: [otlp], processors: [memory_limiter, batch], exporters: [azuremonitor] }
    logs:    { receivers: [otlp], processors: [memory_limiter, batch], exporters: [azuremonitor, otlphttp/elastic] }
    metrics: { receivers: [otlp], processors: [memory_limiter, batch], exporters: [azuremonitor] }
```
The Azure Monitor exporter is part of the Collector "contrib" distribution. Check the component names for your Collector version.

### 9.7 Find a failing request (KQL, Application Insights)
```kusto
requests
| where timestamp > ago(1h) and success == false
| take 1
| project operation_Id
| join kind=inner (union requests, dependencies, traces, exceptions) on operation_Id
| order by timestamp asc
```

## 10. Architecture patterns and a reference scenario
**Scenario.** Ten services on Azure Container Apps and one legacy log4net application on a virtual machine. All new services use ILogger and OpenTelemetry to Application Insights. The legacy files are collected by the Azure Monitor Agent. One workspace, one correlation ID, alerts on user-visible symptoms.

### Worked failure walkthrough: the trace stops half way
1. **Symptom:** the trace shows gateway and orders, then nothing for payments.
2. **Cause:** orders sends a queue message without trace context, or payments has no instrumentation.
3. **Find:** payments logs carry a different trace ID at the same time.
4. **Fix:** use instrumented messaging clients, or copy `traceparent` into message properties and restore it in the consumer.
5. **Prevent:** an integration test that asserts one trace ID across all hops.

## 11. Well-Architected view

| Pillar | Point |
|---|---|
| Reliability | Telemetry must never take the app down: batch, buffer, drop rather than block |
| Security | No secrets or personal data in logs; restrict who can query |
| Cost Optimization | Sample traces, set log levels, set retention; check current pricing |
| Operational Excellence | Alerts with runbooks, dashboards as code |
| Performance Efficiency | Asynchronous sinks; avoid debug logging on hot paths |

## 12. Security, governance and cost
Ingestion volume is usually the main bill. Decide per environment: log level, sampling rate, retention, and who may turn on verbose logging. Mask tokens, passwords and card numbers before they leave the process.

## 13. Common pitfalls and anti-patterns
- Three logging frameworks in one service.
- String interpolation instead of named fields.
- High-cardinality metric labels such as user ID.
- Logging everything, then sampling away the errors.
- Dashboards nobody looks at and alerts nobody owns.

## 14. Solution Architect decision lens
**Decide in this order:** 1) code against `ILogger`; 2) instrument with OpenTelemetry; 3) pick the backend by where you run and who operates it; 4) add a Collector when you need filtering or more than one destination. **Ask:** How long must logs be kept? Who is on call? What does a month cost at peak? **Checklist:** [ ] structured logs [ ] trace propagation [ ] sampling [ ] retention [ ] redaction [ ] alerts.

## 15. Glossary
- **APM:** application performance monitoring.
- **OTel:** the open standard for metrics, logs and traces.
- **OTLP:** the protocol that OpenTelemetry uses to send data.
- **Collector:** a service that receives, changes and forwards telemetry.
- **Sink:** the place that logs are written to.
- **Enricher:** adds fields to every log entry.
- **Span:** one timed step inside a trace.
- **Trace ID:** the value that connects all steps of one request.
- **Sampling:** keeping only a part of the data to save cost.
- **Cardinality:** how many different values a label has; high numbers are expensive.
- **KQL:** Kusto Query Language: the query language for Azure logs.
- **ELK:** Elasticsearch, Logstash and Kibana: a popular set of log tools.
- **ADOT (AWS Distro for OpenTelemetry):** AWS's supported version of OpenTelemetry.

## 16. Self-check questions and an exercise
1. Which layer is Serilog?
2. Does OpenTelemetry store data?
3. Name one reason to run a Collector.

**Exercise.** A team uses log4net on virtual machines and is moving to containers. Plan it.

**Answers.** 1) Logging library. 2) No. 3) Filtering, sampling, redaction or more than one destination. **Exercise:** move calls behind `ILogger`, send output to standard output, add OpenTelemetry for traces and metrics, run both for a release, compare, then remove log4net.

## 17. Further reading
- [opentelemetry.io](https://opentelemetry.io) documentation
- Microsoft Learn: enable OpenTelemetry in Application Insights
- [serilog.net](https://serilog.net); [nlog-project.org](https://nlog-project.org); [logging.apache.org/log4net](https://logging.apache.org/log4net)
- AWS: X-Ray SDK and daemon end-of-support timeline

## 18. Gaps identified and filled
**Also covered:** the four layers, logging libraries, OpenTelemetry parts, Elastic, cross-cloud backends, decision table and code. The code has not been compiled or run here; check current package versions.

---
**Previous:** [Azure Monitor and observability](07-Azure-Monitor-and-Observability-in-Practice.md) · **Next:** [Production readiness: resilience, observability, configuration, secrets, feature flags](09-Resilience-Observability-and-Configuration-on-Azure.md) · [Learning path](../LEARNING-PATH.md)
