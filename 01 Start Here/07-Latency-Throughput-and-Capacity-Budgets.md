# 07 Latency, throughput and capacity budgets

**Step 7 of 204** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 3 h


> Information reflects December 2026. Check current pricing and service limits before you rely on them. Azure is the primary reference; AWS and Google Cloud (GCP) equivalents are given where they help.

## 1. Title and learning goals

After this document you will be able to:

- Tell latency (how long one request takes) apart from throughput (how many requests the system handles per second).
- Turn a daily traffic figure into request rates, in-flight work and a rough capacity budget.
- Choose the right percentile (p95 and p99 rather than the average) when you set a target.
- Name the Azure services you would use to measure these numbers.

## 2. Level path

- **Novice:** sections 3–5 and the glossary. Stop here if you need the vocabulary.
- **Practitioner:** sections 6–9 and 12. You can size a service and set latency targets.
- **Architect:** sections 10–15. You can defend a capacity plan to stakeholders and weigh cost against headroom.

## 3. Prerequisites
**Read first:** [Requirements and trade-offs](06-Requirements-and-Trade-offs.md). **Later, to go deeper:** [Networking and the request path](09-Networking-and-the-Request-Path.md) (step 9).

## 4. Why

Teams often say "make the system faster" and then optimise the wrong thing. A system can respond quickly to one user and still fail when many users arrive at once, or it can handle many requests while each one feels slow. Without separate measures for speed and volume, you cannot tell which part of the system to fix, and you cannot tell whether a change helped. A "fast" average can also hide a slow minority of users who abandon checkout.

## 5. What it is

**Plain language.** Latency is how long one request waits. Throughput is how many requests finish in each second.

**Analogy.** A highway: the speed limit is latency, and the number of lanes is throughput. A fast car on a single-lane road still moves few cars per hour.

**Technical definition.** Latency is the elapsed time from when a client sends a request to when it receives the complete response, usually reported as percentiles. Throughput is the rate of successful completions per unit of time, for example requests per second. Little's Law links the two: in a stable system, average concurrency equals throughput multiplied by average time in the system. Little's Law is a useful check, not a guarantee.

## 6. How it works

Latency is the sum of several parts along the request path: network time, queueing, application work and calls to dependencies. Throughput depends on how many requests the slowest shared resource can serve at once.

![Animated diagram: 6. How it works](../images/01-07-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Client] -->|network time| LB[Load balancer]
    LB -->|queue wait| APP[App instance]
    APP -->|app work| APP
    APP -->|dependency call| DB[(Database)]
    DB -->|response| APP
    APP -->|response| C
```

</details>

*One request's latency is the sum of its parts along this path. Each part has its own budget.*

Two rules to remember:
- Use a rough calculation to find the likely bottleneck. For example, 1 million requests a day divided by 86,400 seconds is about 11.6 requests per second. A hypothetical 10× peak is about 116 requests per second, and the real burst shape still needs measuring.
- Separate browsing, checkout and background work, because each uses different resources.

Worked example of Little's Law: 1,000 requests per second with an average time in system of 0.2 seconds means about 200 requests are in flight on average. If that dependency slows to 0.5 seconds, the same 1,000 requests per second means about 500 requests in flight. Your connection pools and queues must be sized for that growth, or requests start to wait.

## 7. Need and when to use it

**Typical uses**
- Setting service-level objectives (SLOs) for user-facing latency (see [Observability and SLOs](../03%20System%20Design/17-Observability-and-SLOs.md), to be written).
- Sizing a new service before you buy or reserve capacity.
- Explaining why a change to a slow database query improves the user experience more than adding servers.

**When not to use it**
- For a small internal tool with a few users, a simple average and a single load test are enough. Full percentile analysis is more than the problem needs.
- Do not add capacity from a single calculation. Confirm it with a load test.

## 8. Alternatives comparison

The table compares managed services for measuring latency, throughput and load. Names are as of December 2026. Verify them against each provider's current documentation.

| Capability | Azure | AWS | GCP | Other or open-source |
|---|---|---|---|---|
| Application latency and percentiles | Azure Monitor Application Insights | Amazon CloudWatch (with X-Ray for traces) | Cloud Monitoring (with Cloud Trace) | OpenTelemetry with Prometheus and Grafana |
| Managed load testing | Azure Load Testing | Distributed Load Testing on AWS (solution) | No single managed equivalent listed here; verify current options | k6, JMeter, Locust, Gatling |
| Request traces across services | Application Insights distributed tracing | AWS X-Ray | Cloud Trace | Jaeger, Zipkin, OpenTelemetry |
| Log-based query of latency | Log Analytics (KQL) | CloudWatch Logs Insights | Cloud Logging (Log Analytics) | Loki, Elasticsearch |

**Choose Azure when** your workloads already run on Microsoft tooling and you want Application Insights and Azure Load Testing in one place.

**Choose AWS when** your platform is AWS-native and you already use CloudWatch and X-Ray.

**Choose GCP when** your services run on Google Kubernetes Engine (GKE) or on Cloud Run, and you want Cloud Monitoring and Cloud Trace built in.

**Choose open-source when** you need the same test scripts to run in any cloud, or you want to avoid per-test charges. Check the cost of running your own load generators.

## 9. How to use it (hands-on, Azure first)

The example measures p95 latency for an API and runs a short load test. Use placeholder names only.

**Step 1: Turn on telemetry (Azure Portal).**
1. Open your Application Insights resource, for example `appi-demo-weu`.
2. Confirm your app sends requests telemetry through the SDK or OpenTelemetry exporter.
- AWS: enable X-Ray tracing in the service and send CloudWatch metrics.
- GCP: enable Cloud Trace and Cloud Monitoring on the service.

**Step 2: Query percentiles (Azure CLI and KQL).**

```bash
az monitor app-insights query \
  --app appi-demo-weu \
  --resource-group rg-demo-weu \
  --analytics-query "requests | where timestamp > ago(1h) | summarize p50=percentile(duration,50), p95=percentile(duration,95), p99=percentile(duration,99), rps=count()/3600.0 by bin(timestamp, 5m)"
```

- AWS equivalent: use CloudWatch Logs Insights or a metric query for p95 on the load balancer's `TargetResponseTime`.
- GCP equivalent: use the Cloud Monitoring query language for request-latency distributions.

**Step 3: Run a short load test (Azure Load Testing).**
1. Create an Azure Load Testing resource, `alt-demo-weu`.
2. Upload a JMeter test file that calls a read endpoint at a fixed rate.
3. Set pass or fail criteria on p95 response time, for example `p95 < 300 ms`.
- AWS equivalent: deploy the Distributed Load Testing solution and point it at the endpoint.
- GCP equivalent: run k6 or JMeter in Compute Engine or GKE, then compare with Cloud Monitoring.

**Step 4: Record the budget.** Write the target as a table, for example `p95 < 300 ms at 150 requests per second`. Keep this in the repository next to the test.

**Step 5: Automate.** Run the load test in the release pipeline against a staging environment. Do not run it against production without approval.

> Avoid secrets in test files. Use Azure Key Vault references or managed identities for any credentials the test needs.

## 10. Architecture patterns and a reference scenario
**Scenario:** an event-ticketing API serves 1 million page views a day. Browsing is read-heavy and checkout is write-heavy.

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-07-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U[Users] --> FD[Azure Front Door]
    FD --> APIM[API Management]
    APIM --> AKS[AKS: browse service]
    APIM --> AKS2[AKS: checkout service]
    AKS --> CACHE[(Azure Managed Redis)]
    AKS --> DB[(Azure SQL Database)]
    AKS2 --> DB
    AKS -.telemetry.-> AI[Application Insights]
    AKS2 -.telemetry.-> AI
```

</details>

*Browsing reads from a cache. Checkout writes to the database. Telemetry flows to Application Insights so the team can track each path's percentiles separately.*

Sizing steps for this scenario:
1. Convert the daily traffic to a rate: 1,000,000 ÷ 86,400 ≈ 11.6 requests per second on average.
2. Apply a peak factor that you measure, not one you guess. A 10× figure is only hypothetical.
3. Set the p95 target per path. Browsing might allow 300 ms and checkout 800 ms.
4. Size the pool and queue so that concurrency stays under the budget at peak.

### Worked failure walkthrough: a fine average and angry customers
1. **What happened.** The dashboard showed an average of 300 ms. Even so, complaints about a slow checkout came every day.
2. **Look at the percentiles.** p50 is 120 ms, p95 is 900 ms, and **p99 is 9 seconds**. One in a hundred waits nine seconds.
3. **It is worse than it sounds.** One purchase needs 20 calls. The chance that at least one of them is among the slowest one percent is 1 − 0.99²⁰, or about **18 percent**. So almost every fifth purchase meets a slow call.
4. **Find.** The slow calls all belong to customers with very many old orders. For them, a query reads thousands of rows.
5. **Fix.** Add an index, and load the old orders only when someone wants to see them.
6. **Prevent.** Set the target and the alert on p95 and p99, never on the average.

## 11. Well-Architected view

The base is the Azure Well-Architected Framework (WAF) pillars. AWS and Google Cloud equivalents are noted.

- **Reliability.** Percentile targets show when a dependency is slow before it fails. Azure: Azure Well-Architected Framework, reliability pillar. AWS: Reliability pillar. GCP: Reliability pillar.
- **Security.** Load tests must not expose real data or credentials. Azure: WAF security pillar. AWS: Security pillar. GCP: Security pillar.
- **Cost optimisation.** Headroom costs money, so size to a measured peak plus a margin. Azure: WAF cost pillar. AWS: Cost optimization pillar. GCP: Cost optimization pillar.
- **Performance efficiency.** Latency budgets drive design choices, such as caching and query tuning. Azure: WAF performance pillar. AWS: Performance efficiency pillar. GCP: Performance efficiency pillar.
- **Operational excellence.** Dashboards and alerts on p95 and p99 make problems visible early. Azure: WAF operational excellence pillar. AWS: Operational excellence pillar. GCP: Operational excellence pillar.

## 12. Security, governance and cost

**Controls**
- Use managed identities (Azure) or IAM roles (AWS, GCP) for telemetry writers and load-test runners.
- Restrict who can read telemetry, because request logs can contain personal data. Azure: Azure RBAC on the Application Insights resource. AWS: IAM policies on CloudWatch. GCP: IAM on Cloud Monitoring and Cloud Logging.
- Do not put tokens in load-test scripts. Use Azure Key Vault, AWS Secrets Manager or Google Secret Manager.

**Cost drivers**
- Telemetry ingestion volume (Application Insights, CloudWatch, Cloud Logging). Sampling and retention settings change the bill.
- Load-test runtime and the size of the test generators.
- Headroom: the reserved capacity that sits idle to absorb peaks.

**Cost tip.** Sample high-volume traces (Application Insights adaptive sampling is one option; verify the current setting) and keep metrics for longer than raw logs. Check current pricing for each provider.

## 13. Common pitfalls and anti-patterns

- **Averages only.** A mean of 120 ms can hide a p99 of 4 seconds. Always report p95 and p99 with the sample size.
- **Adding percentiles from different services.** The end-to-end p99 cannot be calculated by adding the p99 of each service. Measure the full request distribution instead.
- **Testing with a cold cache.** The first minutes after a deploy look worse than normal. Warm the cache before you measure, and test a cold start separately.
- **Ignoring connection limits.** A slow dependency fills the connection pool even when requests per second stay flat. See [Connection pooling](../03%20System%20Design/06-Indexing-and-Connection-Pooling.md).
- **One traffic number.** Capacity is a budget, not a single number. Include bursts, cold caches and the loss of one node.

## 14. Solution Architect decision lens

**Trade-offs**
- Lower latency often costs more capacity or more complex caching.
- Higher throughput can increase tail latency, because queues grow when the system runs close to its limit.

**Questions for stakeholders**
1. What is the target for a single request, and at which percentile?
2. What is the expected daily volume and the peak factor?
3. Which user journeys are most important (browse, search, checkout)?
4. What happens if the system is slow for ten minutes? Is that acceptable?
5. What is the monthly budget for headroom?

**Decision checklist**
- [ ] Latency target written per user journey, with percentile and window.
- [ ] Throughput estimate from real or realistic traffic.
- [ ] Concurrency estimate checked with Little's Law.
- [ ] Load test pass criteria set and automated.
- [ ] Headroom sized to the measured peak, with a cost figure agreed.

## 15. Glossary

- **Latency:** the time one request takes, from send to complete response.
- **Throughput:** the number of requests completed per unit of time.
- **Percentile (p95, p99):** the value below which 95% or 99% of requests fall.
- **Tail latency:** the slowest requests, usually p99 and above.
- **Concurrency:** the number of requests in progress at the same time.
- **Little's Law:** average concurrency = throughput × average time in system.
- **SLO (service-level objective):** a measurable target, such as "99.9% of checkouts succeed over 28 days."
- **Headroom:** spare capacity kept free to absorb peaks and failures.
- **APM (application performance monitoring):** tools that record latency, errors and traces for an application.

## 16. Self-check questions and an exercise

**Questions**
1. Why is the average latency a poor target for a checkout service?
2. A service handles 500 requests per second with an average time of 0.4 seconds. About how many requests are in flight?
3. Name two differences between latency and throughput, with a real example of each.

**Exercise.** Your browse API handles 2 million page views a day, with a peak of 6× the average. Write a latency budget for p95 and a throughput estimate for the peak. Name the Azure service you would use to show p95 on a dashboard.

**Answers**
1. The average can hide slow requests. Users who wait longest are the ones who abandon checkout, and p95 or p99 shows them.
2. About 200 requests (500 × 0.4 = 200), by Little's Law.
3. Latency is how long one request takes, for example 300 ms for a page load. Throughput is how many requests complete per second, for example 500 per second for the whole service.
4. **Exercise answer:** 2,000,000 ÷ 86,400 ≈ 23 requests per second on average. A 6× peak is about 139 requests per second. Set a p95 target such as 300 ms and measure it. Use Application Insights (Azure Monitor) with a dashboard tile for `percentile(duration, 95)`. Confirm with Azure Load Testing before you rely on the number.

## 17. Further reading

- Microsoft Learn: [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/), performance efficiency pillar (verify the current URL on [learn.microsoft.com](https://learn.microsoft.com)).
- Microsoft Learn: [Application Insights overview](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview) (verify the current URL).
- Microsoft Learn: [Azure Load Testing overview](https://learn.microsoft.com/azure/app-testing/load-testing/overview-what-is-azure-load-testing) (verify the current URL).
- AWS: Well-Architected Framework, Performance efficiency pillar (verify the current URL on [docs.aws.amazon.com](https://docs.aws.amazon.com)).
- AWS: Distributed Load Testing on AWS solution (verify the current URL).
- Google Cloud: Architecture Framework, Performance optimization (verify the current URL on [cloud.google.com](https://cloud.google.com)).
- Google Cloud: Cloud Trace documentation (verify the current URL).
- Little's Law: standard operations research reference (verify the chosen source).

## 18. Gaps identified and filled

- Little's Law, its formula, and a worked example with a slower dependency (section 5 and 6).
- Explicit "what it is not" limits for when to use this analysis (section 7). Why: a novice may over-engineer small systems.
- Azure, AWS and GCP service mapping, with CLI and KQL examples (sections 8–9).
- Reference architecture for an event-ticketing API (section 10).
- Well-Architected pillar mapping (section 11).
- Security, cost drivers and a cost tip (section 12).
- Pitfalls list, decision lens, glossary, self-check and exercise (sections 13–16).
- Further reading, with "verify" marks on every link I am not certain of (section 17).

**Items to verify before exam or client use:** the Azure CLI command in section 9 (check `az monitor app-insights query` against your installed CLI version), the Azure Load Testing and Distributed Load Testing names and their current status, and all URLs in section 17.

---
**Previous:** [Requirements and trade-offs](06-Requirements-and-Trade-offs.md) · **Next:** [Scalability and load balancing](08-Scalability-and-Load-Balancing.md) · [Learning path](../LEARNING-PATH.md)
