# 02 Azure Functions and Durable Functions deep dive: hosting plans, triggers, cold starts and orchestration patterns

**Step 80 of 219** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 5 h


> Information reflects December 2026. **Web-checked (Dec 2026):** Azure Functions hosting options on Microsoft Learn: five options (Consumption, Flex Consumption, Premium, Dedicated, Container Apps); Flex Consumption is generally available and Linux-based; Microsoft now labels the classic Consumption plan a legacy plan and directs new serverless apps to Flex Consumption. Timeout defaults and maximums, instance limits and regional availability change: verify before you design to them. No prices are stated. Deepens the Functions row in [Compute choices](../02%20Core%20Azure/04-Compute-Choices.md).

## 1. Title and learning goals
- Choose a Functions hosting plan from requirements, not habit, and know why the classic Consumption plan is now the legacy option.
- Explain triggers, bindings, scaling behaviour and cold start, and design around them.
- Use Durable Functions for the five orchestration patterns, and know when a different service fits better.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Compute choices](../02%20Core%20Azure/04-Compute-Choices.md); [Messaging and eventing](01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md) helps.

## 4. Why
Functions is the default glue of an Azure estate: it reacts to events, runs schedules and fills the gaps between services. The hosting plan decides cold start, networking, timeout and cost, and most teams pick it once and never revisit it. The plan landscape changed: Flex Consumption is now the recommended serverless plan, which makes older guidance misleading.

## 5. What it is
**Vending-machine analogy (novice).** A function is a vending machine: something triggers it (a coin, a button), it does one thing, and it goes back to sleep. The *hosting plan* decides whether the machine is always plugged in (fast, costs money all the time) or switched on when someone walks up (cheap, takes a moment to warm up).

**Core concepts.**
| Term | Meaning |
|---|---|
| Function app | The deployment and scaling unit: one or more functions sharing a plan, settings and identity |
| Trigger | What starts a function: HTTP, timer, queue, Service Bus, Event Hubs, Event Grid, Blob, Cosmos DB change feed, Durable |
| Input and output binding | Declarative connection to a service, so you do not write client code for simple reads and writes |
| Scale controller | The platform component that watches the trigger source and adds or removes instances |
| Cold start | The delay when a request arrives and no warm instance exists |
| Storage account | Every function app needs one for state, triggers and logs |

**Hosting options [Web-checked].** There are now five.
| Option | Scale to zero | Networking | Timeout | Notes |
|---|---|---|---|---|
| **Consumption** (legacy) | Yes | No virtual-network integration | Default 5 minutes, maximum 10 | Microsoft labels it legacy and directs new serverless apps to Flex Consumption |
| **Flex Consumption** | Yes | Virtual-network integration supported | Default 30 minutes, effectively unbounded maximum | Linux, code only (no containers); per-function scaling; a regional memory limit applies per subscription; the recommended serverless plan |
| **Premium** | No (keeps warm instances) | Virtual network | Default 30 minutes, effectively unbounded | No cold start, enhanced performance, Linux or Windows, containers supported |
| **Dedicated (App Service plan)** | No | Virtual network | Default 30 minutes, unbounded | Runs on Basic, Standard, Premium or Isolated App Service plans; reuse spare capacity; App Service Environment for isolation. Free and Shared tiers are not supported |
| **Container Apps** | Yes | Virtual network | Default 30 minutes | Containerised functions beside other microservices ([Azure Container Apps deep dive](../07%20Containers%20Delivery%20and%20DevSecOps/04-Azure-Container-Apps-Deep-Dive.md)) |

**Two deadlines to act on** ([Microsoft Learn](https://learn.microsoft.com/azure/azure-functions/functions-versions)):

- **.NET in-process model:** support ended on 10 November 2026. Move any remaining in-process app to the isolated worker model.
- **Linux Consumption plan:** retires on 30 September 2028, and .NET 10 or later already needs a move to Flex Consumption first. Windows Consumption apps are not currently affected.

Flex Consumption adds the two things Consumption lacked: virtual-network integration and a way to reduce cold start without jumping to Premium. One constraint to know: it currently allows one app per plan, and each region in a subscription has a memory ceiling for Flex Consumption instances (verify current numbers).

**Durable Functions.** An extension that lets a function keep state across calls, restarts and waits, using an *orchestrator* function that is replayed from an append-only history. Three function types: **orchestrator** (the workflow, which must be deterministic), **activity** (the unit of work), and **entity** (a small stateful object, like an actor).

## 6. How it works
**1. Choosing a hosting plan.**
![Animated diagram: 6. How it works](../images/06-02-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[New function app] --> Q1{Must it reach private resources over a virtual network?}
    Q1 -->|yes| Q2{Can it tolerate any cold start?}
    Q1 -->|no| Q3{Traffic is spiky with real idle time?}
    Q2 -->|yes| FX[Flex Consumption]
    Q2 -->|no, latency critical| PR[Premium: always-warm instances]
    Q3 -->|yes| FX
    Q3 -->|no, near-constant load| Q4{Already paying for an App Service plan with spare capacity?}
    Q4 -->|yes| DED[Dedicated App Service plan]
    Q4 -->|no| PR
    S --> Q5{Shipping as a container beside other microservices?}
    Q5 -->|yes| CA[Container Apps hosting]
```

</details>
**2. How scaling actually works.**
![Animated diagram: 6. How it works](../images/06-02-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Src[Trigger source: queue depth, event lag, HTTP requests] --> SC[Scale controller]
    SC -->|add instances| I1[Instance 1]
    SC --> I2[Instance 2]
    SC --> I3[Instance 3]
    SC -.no work for a while.-> Zero[Scale to zero on Consumption, Flex and Container Apps]
    I1 --> Note[Each instance runs many concurrent executions, so instances are not requests]
```

</details>
Flex Consumption scales **per function** rather than per app, so a busy HTTP function does not drag a quiet timer function with it.

**3. Cold start, and what to do about it.**
![Animated diagram: 6. How it works](../images/06-02-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    R[Request arrives] --> W{Warm instance available?}
    W -->|yes| Fast[Milliseconds: handler runs]
    W -->|no| C1[Allocate instance]
    C1 --> C2[Download and mount application package]
    C2 --> C3[Start language worker runtime]
    C3 --> C4[Run application startup and dependency injection]
    C4 --> C5[Execute function]
    C5 --> Slow[Hundreds of milliseconds to several seconds]
```

</details>
Levers, cheapest first: trim dependencies and package size; avoid heavy work in startup; use a compiled or isolated worker model suited to the language; set Flex Consumption always-ready instances or Premium pre-warmed instances; keep connections in static clients rather than creating them per invocation.

**4. Triggers and bindings in one picture.**
![Animated diagram: 6. How it works](../images/06-02-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Q[Service Bus queue] -->|trigger| F[Function]
    B[(Blob Storage)] -->|input binding| F
    F -->|output binding| C[(Cosmos DB)]
    F -->|output binding| EG[Event Grid]
    T[Timer schedule] -->|trigger| F2[Nightly function]
    H[HTTP request] -->|trigger| F3[API function]
```

</details>
Bindings remove boilerplate but hide retry and batching behaviour: know the trigger's own semantics (Service Bus peek-lock, Event Hubs checkpointing, Blob polling versus Event Grid for blobs) before relying on them.

**5. Durable Functions: how replay works.**
![Animated diagram: 6. How it works](../images/06-02-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant H as History in storage
    participant A as Activity function
    O->>A: call ActivityA
    Note over O: orchestrator unloads from memory while waiting
    A-->>H: result written to history
    H->>O: replay from the start, now with ActivityA's result known
    O->>A: call ActivityB
    A-->>H: result written
    H->>O: replay again, both results known
    O->>O: finish and return
```

</details>
Because the orchestrator is replayed, its code must be **deterministic**: no `DateTime.Now`, no random numbers, no direct I/O, no unordered parallelism. Use the durable context's equivalents instead.

**6. The five orchestration patterns.**
![Animated diagram: 6. How it works](../images/06-02-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph P1[1 Function chaining]
        A1[Activity A] --> B1[Activity B] --> C1[Activity C]
    end
    subgraph P2[2 Fan-out, fan-in]
        S2[Orchestrator] --> W1[Worker 1]
        S2 --> W2[Worker 2]
        S2 --> W3[Worker 3]
        W1 & W2 & W3 --> Agg[Aggregate results]
    end
    subgraph P3[3 Async HTTP API]
        Req[POST starts work] --> St[202 Accepted plus status URL]
        St --> Poll[Client polls until complete]
    end
    subgraph P4[4 Monitor]
        M1[Check status] --> M2{Done?}
        M2 -->|no| M3[Durable timer: sleep, then check again]
        M3 --> M1
        M2 -->|yes| M4[Finish]
    end
    subgraph P5[5 Human interaction]
        H1[Request approval] --> H2[Wait for external event or timeout]
        H2 -->|approved| H3[Continue]
        H2 -->|timed out| H4[Escalate or cancel]
    end
```

</details>
A sixth, **aggregator**, uses durable entities to collect events into a single stateful object, for example a running total per device.

## 7. Need and when to use it
**Use Functions** for: event reactions, scheduled jobs, lightweight APIs, glue between services, file processing, and fan-out work. **Use Durable Functions** when a workflow needs to survive restarts, wait for hours or days, coordinate parallel work or wait for a human. **Avoid** Functions for: long CPU-bound jobs (use Container Apps jobs or Batch); anything needing a persistent connection or complex startup; high-throughput APIs where a container gives better control; and workflows better served by Logic Apps (connector-heavy integration) or Durable Task Scheduler/Temporal-style engines (verify current Azure options).

**Functions, Logic Apps, Container Apps jobs and Data Factory.**
| Need | Service |
|---|---|
| Code reacting to an event, milliseconds to minutes | Functions |
| Code workflow with waits, retries and state | Durable Functions |
| Low-code integration with hundreds of SaaS connectors, approvals | Logic Apps |
| Containerised batch work, scheduled or event-driven | Container Apps jobs |
| Data movement and ETL at scale | Data Factory or Fabric pipelines |
| Long-running scientific or rendering jobs | Azure Batch |

Deeper reading: [Logic Apps](04-Azure-Logic-Apps-Deep-Dive.md) and [Scheduled and background jobs](03-Scheduled-and-Background-Jobs.md), which covers timer triggers and cron expressions.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Serverless functions | Azure Functions: Consumption, Flex Consumption, Premium, Dedicated, Container Apps hosting | AWS Lambda with provisioned concurrency and SnapStart | Cloud Run functions | Knative, OpenFaaS, Fission |
| Durable workflow in code | Durable Functions, Durable Task Scheduler (verify) | Step Functions | Workflows | Temporal, Cadence, Camunda |
| Low-code workflow | Logic Apps Standard and Consumption, Power Automate | Step Functions with connectors, AppFlow | Application Integration, Workflows | n8n, Zapier, Make |
| Event triggers | Event Grid, Service Bus, Event Hubs, Blob, Cosmos DB change feed, Timer | EventBridge, SQS, SNS, Kinesis, S3, DynamoDB Streams | Eventarc, Pub/Sub, Cloud Storage triggers, Firestore triggers | Kafka, NATS, KEDA scalers |
| Keeping functions warm | Flex Consumption always-ready instances, Premium pre-warmed instances | Provisioned concurrency, SnapStart | Minimum instances on Cloud Run | Always-on containers |
| Private networking for functions | Flex Consumption, Premium and Dedicated virtual-network integration, Private Endpoint | Lambda in a VPC | VPC connector, Direct VPC egress | Any container platform in a private network |

**Choose Azure Functions** when the estate is Azure and the work is event-shaped: the trigger and binding catalogue is the real advantage. **Choose Lambda** for the same shape on AWS; its provisioned concurrency is the equivalent of Premium's warm instances. **Choose Cloud Run** on GCP, which blurs the line between functions and containers. **Choose Durable Functions** over Step Functions or Temporal when the team wants workflows expressed in ordinary code rather than a separate definition language, and accept the determinism rules that come with replay.

## 9. How to use it (hands-on, Azure first)
1. **Create a Flex Consumption function app** with an HTTP trigger. Placeholders only: `<app-name>`, `<storage-account>`. Call it cold, then warm, and record both latencies.
```bash
az functionapp create --name <app-name> --resource-group <rg> \
  --storage-account <storage-account> --flexconsumption-location <region> \
  --runtime dotnet-isolated --runtime-version 10 \
  --instance-memory 2048 --maximum-instance-count 100   # verify flags against current CLI
```
2. **Measure cold start** before and after trimming dependencies and moving client creation into a static field.
3. **Queue trigger with backpressure:** add a Service Bus trigger, push 10,000 messages, and watch instances scale. Then set a lower maximum instance count and watch the queue drain more slowly: this is how you protect a fragile downstream system.
4. **Private networking:** enable virtual-network integration, add a Private Endpoint for the storage account and a database, and confirm the function still runs.
5. **Identity:** replace every connection string with a managed identity and the identity-based connection settings for the trigger (verify setting names).
6. **Durable chaining:** build an orchestrator that calls three activities in sequence and returns a combined result.
7. **Durable fan-out:** process 100 items in parallel and aggregate, then compare wall-clock time with the sequential version.
8. **Durable human approval:** start an orchestration that waits for an external event with a 24-hour durable timer, then raise the event from a second function and from a timeout path.
9. **Break determinism on purpose:** put `DateTime.Now` in an orchestrator, run it, and observe the inconsistent behaviour. Then fix it with the durable context's current time.
10. **Observe:** send traces to Application Insights, find a replay in the end-to-end transaction view, and set an alert on function failures and on queue age.
- AWS: Lambda with SQS trigger plus Step Functions for the workflow. GCP: Cloud Run functions with Pub/Sub plus Workflows.

## 10. Architecture patterns and a reference scenario
**Reference scenario: document intake pipeline.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-02-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Up[User uploads a document] --> Blob[(Blob Storage)]
    Blob -->|BlobCreated| EG[Event Grid]
    EG --> Start[HTTP or Event Grid triggered starter function]
    Start --> Orch[Durable orchestrator]
    Orch --> A1[Activity: extract text with Document Intelligence]
    Orch --> A2[Activity: classify]
    Orch --> A3[Activity: index into Azure AI Search]
    Orch --> Appr{Needs human approval?}
    Appr -->|yes| Wait[Wait for external event, 48-hour durable timer]
    Wait -->|approved| A4[Activity: publish]
    Wait -->|timeout| Esc[Activity: escalate]
    Appr -->|no| A4
    A4 --> SB[Service Bus: downstream systems]
    Orch -.status endpoint.-> Client[Client polls the async HTTP API]
```

</details>
Patterns: *async HTTP API with 202 and a status URL*; *fan-out, fan-in for per-page work*; *human interaction with a timeout*; *claim check* so large files stay in Blob and only pointers move; *idempotent activities* because at-least-once delivery means retries ([Idempotency and retries](../03%20System%20Design/12-Idempotency-and-Retries.md)).

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Design for at-least-once execution: make activities idempotent, set retry policies on bindings and activities, cap maximum instances so a downstream system is not flooded, and use dead-letter queues for poison messages. |
| Security | Managed identity and identity-based connections instead of connection strings, virtual-network integration with Private Endpoints, function keys treated as secrets and rotated, HTTP functions behind API Management or Front Door, no secrets in app settings when Key Vault references exist. |
| Cost Optimization | Consumption and Flex Consumption bill per execution and resource use so idle costs little; Premium and Dedicated bill for reserved instances; warm instances buy latency with money. Check current pricing. |
| Operational Excellence | Application Insights end-to-end tracing, alerts on failure rate and on trigger lag or queue age, infrastructure as code for the app and its settings, deployment slots for safe releases, and a documented determinism rule for orchestrators. |
| Performance Efficiency | Cut cold start with small packages and lazy startup; reuse clients in static fields; batch where the trigger supports it; set host concurrency settings deliberately rather than leaving defaults. |

## 12. Security, governance and cost
Use identity-based connections for triggers and bindings so no storage or Service Bus keys sit in configuration. Protect HTTP functions with Entra ID validation at API Management or with Easy Auth rather than function keys alone. Restrict the function app's outbound traffic with virtual-network integration and its inbound traffic with Private Endpoints or access restrictions. Remember that the function app's storage account holds the application package and Durable history: lock it down and enable soft delete. Review durable orchestration inputs, which are persisted to storage and may contain personal data.

## 13. Common pitfalls and anti-patterns
- Picking the classic Consumption plan for a new app now that it is the legacy option.
- Discovering too late that Consumption cannot reach a private network.
- Non-deterministic code in an orchestrator, producing behaviour that only breaks under load.
- Long synchronous HTTP functions that exceed the plan timeout.
- Creating a database or HTTP client on every invocation and exhausting connections.
- Unbounded scale-out that overwhelms a downstream database.
- Assuming a function runs exactly once.
- Putting a whole business workflow in one function instead of an orchestration.

## 14. Solution Architect decision lens
**Trade-offs:** operational simplicity and elastic cost against control over latency and runtime: serverless removes servers but introduces cold start, timeouts and scale-out effects on everything downstream. **Stakeholder questions:** Is the work event-shaped? What is the acceptable first-request latency? Does it need private networking? How long can one execution run? What does the downstream system tolerate? Does the workflow need durable state or human waits? **Checklist:** [ ] hosting plan chosen against networking, latency, timeout and cost [ ] triggers understood including their retry semantics [ ] activities idempotent [ ] maximum instance count set to protect downstream [ ] identity-based connections [ ] determinism rules documented for orchestrators [ ] tracing and alerts [ ] cold-start budget measured.

## 15. Glossary
- **Function app:** the group in which your functions are deployed.
- **Trigger:** what starts the code.
- **Input and output binding:** a declared connection to data that the platform handles for you.
- **Scale controller:** decides how many instances are needed.
- **Cold start:** the delay when code runs for the first time after being idle.
- **Always-ready and pre-warmed instances:** instances kept running to avoid cold starts.
- **Flex Consumption:** the newer serverless plan with fast scaling and network integration.
- **Premium plan:** a plan with warm instances and more power.
- **App Service Environment:** App Service on hardware reserved for you, inside your network.
- **Durable Functions:** long-running workflows written as code.
- **Orchestrator, activity and entity functions:** the plan, the steps, and small pieces of state.
- **Replay:** sending an old, valid message again.
- **Determinism:** the same input must always give the same steps.
- **Durable timer:** a wait that survives a restart.
- **External event:** a signal from outside, such as an approval.
- **Fan-out and fan-in:** doing parts at the same time, then collecting the results.
- **Async HTTP API pattern:** start the work, answer 202, and let the client ask for the status.
- **Poison message:** a message that fails every time.
- **Identity-based connection:** connecting with an identity instead of a connection string.

## 16. Self-check questions and an exercise
1. Which hosting plan does Microsoft now recommend for new serverless function apps, and why?
2. Name two things Flex Consumption gives you that the classic Consumption plan does not.
3. Why must orchestrator code be deterministic?
4. Which Durable pattern fits an approval that must time out after two days?
5. How do you stop a function app from overwhelming a small database?
6. What is the first thing to try when cold start is too slow?
7. When would you choose Logic Apps instead of Functions?

**Exercise.** Design the processing for a system that receives 50,000 invoices a day in bursts, extracts fields, requires human approval over a threshold, and must reach a database on a private network. Choose the plan, triggers, orchestration pattern, limits and failure handling, and say what you would measure in the first week.

**Answers.** 1) Flex Consumption: it keeps pay-per-use and scale to zero while adding virtual-network integration and faster scaling; the classic Consumption plan is now labelled legacy. 2) Virtual-network integration and per-function scaling, plus a way to keep instances ready without moving to Premium. 3) It is replayed from history, so any non-deterministic value would change between replays and corrupt the workflow state. 4) Human interaction, using a durable timer alongside the external-event wait. 5) Set a maximum instance count and use a queue in front, so load is buffered rather than amplified. 6) Reduce package size and move work out of startup, reusing clients in static fields. 7) When the work is mostly connecting SaaS systems, with approvals and connectors rather than custom code. Exercise: Flex Consumption with virtual-network integration; Event Grid blob events into a Durable orchestration; fan-out per invoice page; human-interaction pattern with a timeout for the approval threshold; maximum instance count tuned to the database; dead-letter queue and alerting; measure cold start, queue age, failure rate and per-invoice cost.

## 17. Further reading
- [learn.microsoft.com/azure/azure-functions/functions-scale](https://learn.microsoft.com/azure/azure-functions/functions-scale) (web-checked)
- [learn.microsoft.com/azure/azure-functions/flex-consumption-plan](https://learn.microsoft.com/azure/azure-functions/flex-consumption-plan) (web-checked)
- [learn.microsoft.com/azure/azure-functions/dedicated-plan](https://learn.microsoft.com/azure/azure-functions/dedicated-plan) (web-checked)
- Durable Functions overview and application patterns ([learn.microsoft.com/azure/azure-functions/durable](https://learn.microsoft.com/azure/azure-functions/durable), verify)
- Azure Functions performance and reliability guidance (verify)

## 18. Gaps identified and filled
**Also covered:** all five hosting options with the Flex Consumption change, scaling and cold-start mechanics with remedies, trigger and binding semantics, Durable Functions replay model, the five orchestration patterns plus aggregator, private networking, identity-based connections, and a reference pipeline.

**See also:** [The .NET platform for architects: runtimes, versions, project types, hosting](../05%20Building%20Applications/01-NET-Platform-Fundamentals-for-Architects.md) for the isolated worker model and deployment shapes.

---
**Previous:** [Azure messaging and eventing: Event Grid, Event Hubs, Service Bus](01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md) · **Next:** [Scheduled and background jobs: timer triggers, Quartz.NET, Hangfire and alternatives](03-Scheduled-and-Background-Jobs.md) · [Learning path](../LEARNING-PATH.md)
