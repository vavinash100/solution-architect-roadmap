# 07 Azure Monitor and observability in practice

**Step 70 of 219** · [Stage 5: Building applications](../LEARNING-PATH.md#stage-5-building-applications) · about 3 h


> Information reflects December 2026. Concepts in [Observability and SLOs](../03%20System%20Design/17-Observability-and-SLOs.md).

## 1. Title and learning goals
- Set up logs, metrics and traces in Azure.
- Write basic KQL.
- Create alerts tied to SLOs.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Observability and SLOs](../03%20System%20Design/17-Observability-and-SLOs.md).

## 4. Why
You cannot operate what you cannot see; alerts must reflect user impact.

## 5. What it is
**Plain language.** Collecting and querying evidence of how the system behaves.
**Technical definition.** *Azure Monitor* platform: metrics, Log Analytics workspaces (KQL), Application Insights (APM, distributed tracing), alerts, workbooks, with OpenTelemetry-based instrumentation.

## 6. How it works
1. Resources send diagnostic settings to a Log Analytics workspace.
2. Apps use OpenTelemetry (Azure Monitor distro) to send traces, metrics, logs to Application Insights.
3. KQL queries; workbooks and dashboards visualise.
4. Alert rules (metric, log, availability) route via action groups.
5. SLO burn-rate alerts replace noisy threshold alerts.

![Animated diagram: 6. How it works](../images/05-07-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    App[App + OpenTelemetry] --> AI[Application Insights]
    Res[Azure resources: diagnostic settings] --> LAW[Log Analytics workspace]
    AI --> LAW --> KQL[KQL / workbooks]
    LAW --> Alert[Alert rules] --> AG[Action group: email, Teams, pager]
```

</details>

## 7. Need and when to use it
Every production workload. Central workspace per environment/region by policy.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Metrics/logs | Azure Monitor, Log Analytics | CloudWatch | Cloud Monitoring/Logging | Prometheus, Loki, Datadog |
| APM/traces | Application Insights | X-Ray | Cloud Trace | Jaeger, Tempo |
| Instrumentation | OpenTelemetry | OpenTelemetry (ADOT) | OpenTelemetry | OpenTelemetry |
| Security analytics | Sentinel | Security Lake | Chronicle | Splunk |

## 9. How to use it (hands-on, Azure first)

> **Update, December 2026:** for new ASP.NET Core apps Microsoft now recommends the Microsoft OpenTelemetry Distro (`Microsoft.OpenTelemetry`). Existing `UseAzureMonitor()` setups keep working. See [Logging, OpenTelemetry and tools](08-Logging-OpenTelemetry-and-Observability-Tooling.md).
```bash
az monitor log-analytics workspace create -g rg-ops -n law-prod-weu
az monitor diagnostic-settings create --name to-law --resource <resource-id> --workspace <workspace-id> --logs '[{"categoryGroup":"allLogs","enabled":true}]'
```
KQL example:
```kusto
requests
| where timestamp > ago(1h)
| summarize failed = countif(success == false), total = count() by bin(timestamp, 5m)
| extend errorRate = todouble(failed) / total
```
Create an alert on error rate; document what action to take (runbook link).
- AWS: CloudWatch Logs Insights. GCP: Logs Explorer.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/05-07-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Svc1 & Svc2 --> OTel[OpenTelemetry] --> AI[Application Insights] --> Map[Application map + trace correlation]
    AI --> SLO[Burn-rate alert] --> Oncall[On-call]
```

</details>

### Worked failure walkthrough: from alert to root cause

**Scenario.** At 14:02 an alert fires: "Checkout API failed requests above 5% for 5 minutes". You have Application Insights (traces), Log Analytics (logs) and Azure Monitor metrics.

**Investigation, step by step**
1. **Scope it.** Is it everyone or some users? Open the application map or failures blade: which operation and which dependency show the failures? Result: `POST /checkout` is failing and its dependency `payments-api` shows slow calls.
2. **Pick one failed request** and open its end-to-end transaction trace (follow the operation id across services). You see the call to Payments took 29 s and timed out.
3. **Look at the dependency.** Payments metrics show database CPU at 100% starting 13:55.
4. **Correlate with change.** The activity log shows a deployment to Payments at 13:52. Strong suspect.
5. **Act.** Roll back the Payments release (see [deployment strategies](../02%20Core%20Azure/07-CI-CD-and-Deployment-Strategies.md)). Confirm the failure rate falls and the alert resolves.
6. **Afterwards.** Write a short post-incident review: what was detected and how fast, what was missing (for example a database CPU alert), and the follow-up tasks.

**A KQL starting point (verify table names for your setup).**
```kusto
requests
| where timestamp > ago(30m)
| summarize failed = countif(success == false), total = count() by bin(timestamp, 5m), name
| extend failureRate = todouble(failed) / total
| order by timestamp desc
```

![Animated diagram: Animated diagram: alert to root cause](../images/05-07-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    A["Alert: failed requests above 5 percent"] --> B["Scope: which operation, which users"]
    B --> C["Open a failed trace across services"]
    C --> D["Find the slow or failing dependency"]
    D --> E["Check dependency metrics and recent changes"]
    E --> F{"Recent deployment?"}
    F -->|"yes"| G["Roll back"]
    F -->|"no"| H["Scale or fix the resource, escalate"]
    G --> I["Confirm recovery, write review"]
    H --> I
```

</details>

**When monitoring itself fails**

| Problem | Effect | Fix |
|---|---|---|
| No alert fired | Users report the incident first | Alert on symptoms users feel (failures, latency), not only on CPU |
| Alert storm | Real signal hidden | Group alerts, set thresholds from data, use action groups with severity levels |
| No correlation ids | Cannot follow a request across services | Propagate trace context (W3C `traceparent`); use Application Insights or OpenTelemetry |
| Logs too expensive | Pressure to turn logging off | Sample traces, filter noisy logs, set retention per table |
| Telemetry lost during the outage | Blind when needed most | Send to a workspace in a different failure domain; keep platform metrics as backup |

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Detect and recover quickly. |
| Security | Audit logs; protect log access. |
| Cost | Ingestion volume drives cost: sample, filter, tier (check pricing). |
| Operations | Core. |
| Performance | Find bottlenecks via traces. |

## 12. Security, governance and cost
Do not log secrets or personal data; retention by policy; RBAC on workspaces.

## 13. Common pitfalls and anti-patterns
- Alerting on CPU only.
- Verbose debug logs in production.
- No correlation IDs.
- Alerts without runbooks.

## 14. Solution Architect decision lens
**Trade-offs:** detail vs ingestion cost. **Ask:** What are the SLOs? Who is on call? **Checklist:** [ ] diagnostics on [ ] tracing [ ] SLO alerts [ ] retention [ ] runbooks.

## 15. Glossary
- **Metric:** a number measured over time.
- **Log:** a record of something that happened.
- **Trace:** the path of one request through all services.
- **KQL:** Kusto Query Language: the query language for Azure logs.
- **Workspace:** the place where logs are collected and queried.
- **Diagnostic setting:** sends a resource's logs to a place you choose.
- **Action group:** who is told, and how, when an alert fires.
- **Burn rate:** how fast the error budget is being used up.
- **OpenTelemetry:** the open standard for metrics, logs and traces.

## 16. Self-check questions and an exercise
1. What is KQL?
2. Why SLO alerts?
3. What drives cost?
**Exercise.** Write a query for slow requests (>1 s).
**Answers.** 1) Kusto Query Language. 2) They reflect user impact. 3) Data ingested and retained. Exercise: `requests | where duration > 1000 | summarize count() by name`.

## 17. Further reading
- Microsoft Learn: [Azure Monitor overview](https://learn.microsoft.com/azure/azure-monitor/fundamentals/overview); Application Insights OpenTelemetry (verify).

## 18. Gaps identified and filled

**See also:** [Production readiness: resilience, observability, configuration, secrets, feature flags](09-Resilience-Observability-and-Configuration-on-Azure.md) for the OpenTelemetry wiring inside a .NET application.

---
**Previous:** [Azure Cosmos DB: partitioning, request units, consistency, change feed](06-Azure-Cosmos-DB-Deep-Dive.md) · **Next:** [Logging, OpenTelemetry and observability tools](08-Logging-OpenTelemetry-and-Observability-Tooling.md) · [Learning path](../LEARNING-PATH.md)
