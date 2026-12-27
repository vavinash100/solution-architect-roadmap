# 17 Observability and SLOs

**Step 41 of 219** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Use logs, metrics and traces together to explain behaviour.
- Define SLIs, SLOs and error budgets.
- Alert on symptoms, and instrument with OpenTelemetry.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Requirements](../01%20Start%20Here/06-Requirements-and-Trade-offs.md), [Latency](../01%20Start%20Here/07-Latency-Throughput-and-Capacity-Budgets.md).

## 4. Why
You cannot operate what you cannot see. Averages hide pain, and dashboards without objectives cannot say whether users are happy. Alert noise trains people to ignore alerts.

## 5. What it is
**Plain language.** Observability lets you ask new questions about a running system without shipping new code. An SLO states how reliable the service should be.
**Analogy.** A car dashboard (metrics), the flight recorder (logs) and a route map of one journey (trace).
**Technical definition.** *Metrics*: numeric time series. *Logs*: event records. *Traces*: a request's path as spans. *SLI*: measured indicator. *SLO*: target for an SLI. *Error budget*: allowed failure (1 − SLO).

## 6. How it works
1. Instrument with OpenTelemetry; propagate trace context (W3C `traceparent`).
2. Emit structured logs with trace IDs; avoid personal data.
3. Define SLIs from the user's view: successful checkouts / valid checkouts; p95 latency.
4. Set SLOs with a window (28 days): 99.9% success ⇒ about 43 minutes of budget (calculate for your window).
5. Alert on burn rate (budget consumption speed), not raw CPU.
6. Review: when the budget is spent, slow feature work and fix reliability.

![Animated diagram: 6. How it works](../images/03-17-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    App[App with OpenTelemetry] --> OTel[OTel Collector / Azure Monitor agent]
    OTel --> AI[(Application Insights / Log Analytics)]
    AI --> Dash[Workbooks: SLO view]
    AI --> Alert[Alerts: burn rate] --> OnCall[On-call]
```

</details>
*Telemetry flows to one store, and alerts follow objectives.*

## 7. Need and when to use it
**Use** on every production service; start with the golden signals (latency, traffic, errors, saturation).
**Do not** collect everything forever (cost) or alert on every metric.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| APM and traces | Application Insights (Azure Monitor) | CloudWatch Application Signals, X-Ray (verify) | Cloud Trace | Jaeger, Tempo |
| Metrics | Azure Monitor Metrics, Managed Prometheus | CloudWatch, Amazon Managed Prometheus | Cloud Monitoring, Managed Service for Prometheus | Prometheus |
| Logs | Log Analytics (KQL) | CloudWatch Logs | Cloud Logging | Loki, Elasticsearch |
| Dashboards | Workbooks, Managed Grafana | CloudWatch dashboards, Managed Grafana | Cloud Monitoring dashboards | Grafana |
| Instrumentation | OpenTelemetry (Azure Monitor distro) | AWS Distro for OpenTelemetry | OpenTelemetry | OpenTelemetry |

**Choose Azure Monitor** when you run on Azure; adopt OpenTelemetry to stay portable.

## 9. How to use it (hands-on, Azure first)

> **Update, December 2026:** for new ASP.NET Core apps Microsoft now recommends the Microsoft OpenTelemetry Distro (`Microsoft.OpenTelemetry`). Existing `UseAzureMonitor()` setups keep working. See [Logging, OpenTelemetry and tools](../05%20Building%20Applications/08-Logging-OpenTelemetry-and-Observability-Tooling.md).
1. Create a workspace and Application Insights (workspace-based):
```bash
az monitor log-analytics workspace create -g rg-demo-weu -n log-demo
az monitor app-insights component create -g rg-demo-weu -a appi-demo -l westeurope \
  --workspace /subscriptions/<sub-id>/resourceGroups/rg-demo-weu/providers/Microsoft.OperationalInsights/workspaces/log-demo
```
(requires the `application-insights` CLI extension; verify.)
2. Add the Azure Monitor OpenTelemetry distro to the app (.NET: `Azure.Monitor.OpenTelemetry.AspNetCore`, `builder.Services.AddOpenTelemetry().UseAzureMonitor();`).
3. KQL for the success SLI:
```kusto
requests
| where timestamp > ago(28d) and name == "POST /checkout"
| summarize good = countif(success == true), total = count()
| extend sli = todouble(good) / total
```
4. Create a burn-rate alert (log search alert) comparing the 1-hour error rate to the budget.
5. Build a workbook with SLI, budget remaining and top failing dependencies.
- AWS: CloudWatch alarms + X-Ray. GCP: Cloud Monitoring SLO service.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-17-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Web --> API --> SQL
    Web -.traceparent.-> API -.traceparent.-> SQL
    API --> AI[(Application Insights)]
    SQL --> LA[(Log Analytics)]
    AI --> SLO[SLO workbook]
    SLO --> Page[Page on burn rate > 14x for 1h]
```

</details>
*Trace context ties the three tiers into one story.*

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | SLOs drive reliability work; detect failure quickly. |
| Security | Audit logs and anomaly detection; protect log data. |
| Cost optimization | Sample traces; set retention tiers. |
| Operational excellence | Core: runbooks, dashboards, post-incident learning. |
| Performance efficiency | Find bottlenecks with traces. |

## 12. Security, governance and cost
- Redact personal data from logs; restrict workspace access with RBAC.
- Retention policy per data class.
- Cost: ingestion volume dominates; use sampling, daily caps and basic logs tiers (check current options and pricing).

## 13. Common pitfalls and anti-patterns
- Averages instead of percentiles.
- Alert on causes (CPU) rather than symptoms (errors, latency).
- Unstructured logs without correlation IDs.
- High-cardinality metric labels exploding cost.
- No SLO owner or review cadence.

## 14. Solution Architect decision lens
**Trade-offs:** detail vs cost; precision of SLO vs effort; sampling vs fidelity.
**Ask:** What does the user feel? What is an acceptable failure rate? Who gets paged and why?
**Checklist:**
- [ ] Golden signals dashboarded.
- [ ] SLIs from user journeys; SLO window set.
- [ ] Burn-rate alerts; runbook links.
- [ ] Trace propagation across services.
- [ ] Retention and cost cap.

## 15. Glossary
- **Observability, telemetry.** **Metric, log, trace, span.**
- **SLI / SLO / SLA.** **Error budget, burn rate.**
- **Golden signals:** latency, traffic, errors, saturation.
- **Cardinality:** number of distinct label values.
- **OpenTelemetry (OTel).**

## 16. Self-check questions and an exercise
1. Why use p95/p99 rather than the average?
2. What is an error budget for 99.9% over 30 days?
3. What does a trace show that logs do not?
4. Why alert on burn rate?

**Exercise.** Define an SLI and SLO for ticket search.

**Answers.** 1) Averages hide slow tails. 2) 0.1% of 43,200 minutes ≈ 43 minutes. 3) The cross-service path and timing of one request. 4) It reflects user impact and speed of budget loss, reducing noise. Exercise: SLI "searches returning within 300 ms", SLO 99% over 28 days.

## 17. Further reading
- Google SRE Book, chapter on SLOs ([sre.google/sre-book](https://sre.google/sre-book)).
- Microsoft Learn: [Azure Monitor and Application Insights OpenTelemetry](https://learn.microsoft.com/azure/azure-monitor/app/opentelemetry-overview) (verify).
- [opentelemetry.io](https://opentelemetry.io) documentation.

## 18. Gaps identified and filled
**Also covered:** Burn-rate alerting, OTel, KQL SLI, cost controls.
**Verify:** CLI extension requirement; log tier names.

---
**Previous:** [Security and trust boundaries](16-Security-and-Trust-Boundaries.md) · **Next:** [Error budgets and site reliability](18-Error-Budgets-and-Site-Reliability.md) · [Learning path](../LEARNING-PATH.md)
