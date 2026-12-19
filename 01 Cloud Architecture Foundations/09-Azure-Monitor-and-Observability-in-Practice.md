# 09 Azure Monitor and observability in practice

> Information reflects December 2026. **[Added]** topic. Concepts in [System Design 18](../05%20System%20Design%20Concepts/18-Observability-and-SLOs.md).

## 1. Title and learning goals
- Set up logs, metrics and traces in Azure.
- Write basic KQL.
- Create alerts tied to SLOs.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[System Design 18](../05%20System%20Design%20Concepts/18-Observability-and-SLOs.md).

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

![Animated diagram: 6. How it works](../images/01-09-1.svg)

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-09-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Svc1 & Svc2 --> OTel[OpenTelemetry] --> AI[Application Insights] --> Map[Application map + trace correlation]
    AI --> SLO[Burn-rate alert] --> Oncall[On-call]
```

</details>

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
Metric; log; trace; KQL; workspace; diagnostic setting; action group; burn rate; OpenTelemetry.

## 16. Self-check questions and an exercise
1. What is KQL?
2. Why SLO alerts?
3. What drives cost?
**Exercise.** Write a query for slow requests (>1 s).
**Answers.** 1) Kusto Query Language. 2) They reflect user impact. 3) Data ingested and retained. Exercise: `requests | where duration > 1000 | summarize count() by name`.

## 17. Further reading
- Microsoft Learn: Azure Monitor overview; Application Insights OpenTelemetry (verify).

## 18. Gaps identified and filled
**[Added]** Whole document.

**See also:** [DotNET on Azure 04](../03%20DotNET%20on%20Azure/04-Resilience-Observability-and-Configuration-on-Azure.md) for the OpenTelemetry wiring inside a .NET application.
