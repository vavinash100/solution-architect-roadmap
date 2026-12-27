# 04 Serverless and event-driven architecture on Azure

**Step 112 of 204** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 3 h


> Information reflects December 2026. Azure first; verify product names and features, which change often.

## 1. Title and learning goals
- Design with Functions, Event Grid, Service Bus, Durable Functions and Container Apps jobs.
- Explain cold start, concurrency and cost model.
- Know when serverless is the wrong choice.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[compute](../02%20Core%20Azure/04-Compute-Choices.md); [Message queues and pub/sub](../03%20System%20Design/10-Message-Queues-and-Pub-Sub.md).

## 4. Why
Pay-per-use and scale-to-zero reduce idle cost and operations for spiky or event-driven workloads.

## 5. What it is
**Plain language.** Code that runs only when something happens, with the platform managing servers.
**Technical definition.** *Functions-as-a-service* with triggers and bindings; *Event Grid* (reactive discrete events); *Service Bus* (reliable messaging); *Event Hubs* (streams); *Durable Functions* (stateful orchestration); *Container Apps* scale rules (KEDA) and jobs.

## 6. How it works
![Animated diagram: 6. How it works](../images/08-04-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Blob[Blob created] -->|Event Grid| F1[Function: validate] --> SB[Service Bus queue] --> F2[Function: process] --> DB[(Cosmos DB)]
    F2 --> DF[Durable orchestration: approvals, retries]
    HTTP[HTTP request] --> APIM --> F3[Function API]
```

</details>
1. Event source emits an event.
2. Trigger starts a function instance (scale controller adds instances with load).
3. Function is stateless; state lives in storage/DB.
4. Failures retry; poison messages go to dead-letter.
5. Durable Functions model long workflows (fan-out/fan-in, human approval, timers).

## 7. Need and when to use it
Use for spiky, event-driven, glue and background tasks. **Avoid** for long-running CPU-heavy jobs, steady high-throughput services (cost), or when strict low latency cannot tolerate cold starts without mitigation.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Functions | Azure Functions (Flex Consumption, Premium; verify plans) | Lambda | Cloud Run functions, Cloud Run | OpenFaaS, Knative |
| Workflow state | Durable Functions, Logic Apps | Step Functions | Workflows | Temporal |
| Event routing | Event Grid | EventBridge | Eventarc | CloudEvents + Knative |
| Serverless containers | Container Apps (scale to zero, jobs) | Fargate, Amazon ECS Express Mode | Cloud Run | Knative |

Choose Functions for glue and triggers; Container Apps for HTTP services with containers and custom runtimes; Durable Functions for orchestrations.

## 9. How to use it (hands-on, Azure first)
1. `func init` (Python/TypeScript/.NET) and create a Service Bus-triggered function.
2. Use managed identity connection (`ServiceBusConnection__fullyQualifiedNamespace`) instead of connection strings.
3. Configure retry policy and `maxConcurrentCalls`.
4. Deploy with Bicep; add Application Insights.
5. Load-test and observe scaling and cold-start latency; consider always-ready instances if needed (verify plan features).
```bash
func new --template "Azure Service Bus Queue trigger" --name ProcessOrder
```

## 10. Architecture patterns and a reference scenario
Order processing:
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-04-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Web --> API[Function API] --> Q[Service Bus queue] --> Wk[Worker functions scale on queue length] --> DB[(Cosmos/SQL)]
    Wk -->|failure| DLQ[Dead-letter] --> Ops[Alert + replay tool]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Idempotent handlers, DLQ, retries. |
| Security | Managed identity, private endpoints. |
| Cost Optimization | Per-execution cost vs always-on; cap max instances (check pricing). |
| Operational Excellence | Tracing across triggers. |
| Performance Efficiency | Concurrency and cold-start tuning. |

## 12. Security, governance and cost
Function keys are not strong auth: use Entra ID/APIM; least-privilege identities per function app.

## 13. Common pitfalls and anti-patterns
- Functions calling functions synchronously in chains.
- Unbounded scale hammering downstream databases.
- Storing state in memory.
- Ignoring poison messages.

## 14. Solution Architect decision lens
**Trade-offs:** cost at low vs high volume; control vs operations. **Stakeholder questions:** Traffic shape? Latency tolerance? Downstream limits? **Checklist:** [ ] idempotent [ ] max scale [ ] DLQ [ ] identity [ ] cost model at peak.

## 15. Glossary
- **Trigger:** what starts the code.
- **Binding:** a declared connection to data that the platform handles for you.
- **Cold start:** the delay when code runs for the first time after being idle.
- **Scale controller:** decides how many instances are needed.
- **Durable orchestration:** a long workflow that survives restarts.
- **Fan-out/fan-in:** doing parts at the same time, then collecting the results.
- **Dead-letter:** the place for messages that could not be handled.
- **KEDA:** a tool that scales containers by events, such as the length of a queue.

## 16. Self-check questions and an exercise
1. Event Grid vs Service Bus?
2. What is a cold start?
3. Why cap max instances?

**Exercise.** Design an image-processing pipeline triggered by uploads.

**Answers.** 1) Reactive notifications vs reliable commands/queues with sessions and DLQ. 2) Delay when a new instance starts. 3) Protect downstream systems and cost. Exercise: Blob event → Event Grid → queue → worker function → thumbnails → metadata in Cosmos; DLQ for failures.

## 17. Further reading
- Azure Functions documentation (verify)
- Azure Architecture Center: event-driven architecture style

## 18. Gaps identified and filled

**See also:** [Event Grid, Event Hubs, Service Bus](../06%20Integration%20and%20Microservices/01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md) and [real-time](../06%20Integration%20and%20Microservices/14-Real-Time-Communication-Simplex-Duplex-SSE-and-WebSockets.md).

---
**Previous:** [Integration architecture patterns (iPaaS, ESB, API-led, B2B)](03-Integration-Architecture-Patterns.md) · **Next:** [Multi-tenant SaaS architecture](05-Multi-Tenant-SaaS-Architecture.md) · [Learning path](../LEARNING-PATH.md)
