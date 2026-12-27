# 04 Azure Logic Apps deep dive: workflows, connectors, hosting and error handling

**Step 82 of 219** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 4 h


> Information reflects December 2026. **Web-checked (Dec 2026):** the Consumption and Standard comparison, stateful and stateless workflows, hybrid deployment, retry policies, run-after settings, and Recurrence and Sliding Window behaviour, all on Microsoft Learn. Connector lists, limits, preview status and regional availability change: verify before you design to them. No prices are stated.

## 1. Title and learning goals
- Explain triggers, actions, connectors and run history, and build a workflow with error handling.
- Choose between Consumption, Standard and Standard hybrid.
- Decide when Logic Apps fits better than Azure Functions, Durable Functions or Power Automate.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Messaging and eventing](01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md) and [Functions and Durable Functions](02-Azure-Functions-and-Durable-Functions-Deep-Dive.md) help.

## 4. Why
Much enterprise work is joining systems that already exist: a CRM, an ERP, email, files, a queue. Writing and maintaining code for each connection is slow. Logic Apps gives you ready-made connectors, retries and a record of every run, so the effort goes into the business steps.

## 5. What it is
**Assembly-line analogy (novice).** A parcel enters a line (the *trigger*). Each station does one job to it (an *action*). A logbook records what every station saw and did (*run history*). You design the line on a screen instead of building each machine.

| Term | Meaning |
|---|---|
| Workflow | A trigger followed by actions, stored as a JSON definition |
| Trigger | What starts a run: a request, a schedule, a queue message, a new email or file |
| Action | One step: call an API, transform data, branch, loop, wait |
| Connector | A packaged integration with a system. *Built-in* connectors run inside the Logic Apps runtime; *managed* connectors are hosted by Azure and use a connection resource |
| Run history | The inputs, outputs and status of each step of each run |
| Stateful workflow | Saves state to storage, so it can run long and survive restarts |
| Stateless workflow | Keeps state in memory; faster, short, no automatic recovery |

**Hosting options.**
| | Consumption | Standard | Standard (hybrid) |
|---|---|---|---|
| Runs in | Shared, multitenant service | Single tenant, or App Service Environment v3 | Your own infrastructure, on Azure Container Apps extensions |
| Workflows per logic app | One | Many, stateful and stateless | Many |
| Billing model | Per execution | Hosting plan, plus storage for stateful workflows | Hybrid pricing |
| Private networking | No direct virtual-network integration | Virtual-network integration and private endpoints | Your network |
| Data location | Replicated to the paired region | Stays in the deployment region | Local |
| Deployment | ARM or Bicep templates | App artefacts deployed separately from infrastructure | As Standard (verify) |

## 6. How it works
**1. One run.**
![Animated diagram: A workflow run](../images/06-04-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Q[(Service Bus)] --> T[Trigger] --> X[Transform] --> C[CRM API]
    C --> A{Large order?}
    A -->|yes| H[Wait for approval]
    T -.-> R[(Run history)]
```
</details>

A **polling trigger** asks a source "anything new?" on a schedule. A **push trigger** is called by the source. Push reacts faster and does not spend executions on empty checks.

**2. Choosing hosting.**
![Animated diagram: Consumption or Standard](../images/06-04-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    N[New workflow] --> P{Private network access or many workflows?}
    P -->|no| C[Consumption]
    P -->|yes| S[Standard]
    N --> O{Must run on your own infrastructure?}
    O -->|yes| H[Standard hybrid]
```
</details>

Pick the workflow type carefully: **stateful or stateless is chosen at creation**. Stateless workflows suit short, high-volume, small-message work, and accept push triggers only, so they cannot use the Recurrence trigger.

**3. Failure handling.**
![Animated diagram: Retry then catch](../images/06-04-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A[Action] --> API[Partner API]
    API -->|408, 429, 5xx, timeout| A
    API -->|success| OK[Continue]
    A -->|retries used up| C[Catch scope] --> P[(Parked item and alert)]
```
</details>

- **Retry policy** on an action: `default`, `none`, `fixed` or `exponential`. For most operations the default is exponential with up to 4 retries. Retries apply to timeouts and to 408, 429 and 5xx responses.
- **Run after:** by default an action runs only if the one before it `Succeeded`. You can also run it after `Failed`, `Skipped` or `TimedOut`.
- **Scope:** group actions, then add a handler that runs after the scope fails. This is your try and catch. `@result('ScopeName')` returns what happened inside it.

**Worked failure walkthrough: the CRM is down for twenty minutes.**
| Step | What happens | What you do about it |
|---|---|---|
| 1 | The action gets 503 and retries | Keep the retry policy; the default window is short |
| 2 | Retries run out and the action fails | The catch scope runs |
| 3 | The order would be lost if the message were already completed | Use peek-lock and complete the message only after success, or park it in a dead-letter or retry queue |
| 4 | The CRM recovers | Resubmit failed runs, or replay the parked messages |
| 5 | A retried create may have succeeded the first time | Send a business key, and look up or upsert instead of blind insert |

## 7. Need and when to use it
**Use Logic Apps** for connector-heavy integration, business processes with approvals, B2B exchanges, file and email handling, and scheduled data movement between SaaS systems. **Avoid it** for heavy computation, very high-volume per-event processing where code is cheaper to run, low-latency request paths, and logic that developers need to unit test line by line.

**Logic Apps and its neighbours.**
| Choose | When |
|---|---|
| Logic Apps | Developers or integration teams join systems, mostly by configuration |
| Azure Functions | The work is custom code reacting to events |
| Durable Functions | A long-running workflow that you want written and tested as code |
| Power Automate | Business users automate their own Microsoft 365 work |
| Data Factory | Bulk data movement and pipelines |

They combine well: a workflow calls a function for the one step that needs real code.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Low-code workflow with connectors | Logic Apps | Step Functions with service integrations; AppFlow for SaaS data | Application Integration, Workflows | n8n, Zapier, Make, MuleSoft, Boomi |
| Code-first durable workflow | Durable Functions | Step Functions, Lambda durable functions (verify) | Workflows | Temporal |
| Business-user automation | Power Automate | (verify) | AppSheet automation | Zapier |

## 9. How to use it (hands-on, Azure first)
A small workflow: every weekday at 08:00, call an API and post a message only if it fails.

```json
{
  "definition": {
    "$schema": "https://schema.management.azure.com/providers/Microsoft.Logic/schemas/2016-06-01/workflowdefinition.json#",
    "contentVersion": "1.0.0.0",
    "triggers": {
      "Weekday_morning": {
        "type": "Recurrence",
        "recurrence": {
          "frequency": "Week",
          "interval": 1,
          "timeZone": "India Standard Time",
          "schedule": { "weekDays": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"], "hours": [8], "minutes": [0] }
        }
      }
    },
    "actions": {
      "Check_health": {
        "type": "Http",
        "inputs": {
          "method": "GET",
          "uri": "https://api.example.com/health",
          "retryPolicy": { "type": "exponential", "count": 3, "interval": "PT10S" }
        }
      },
      "Tell_the_team": {
        "type": "Http",
        "inputs": { "method": "POST", "uri": "https://hooks.example.com/<your-webhook>", "body": { "text": "Health check failed" } },
        "runAfter": { "Check_health": ["Failed", "TimedOut"] }
      }
    },
    "outputs": {}
  }
}
```

Deploy it as a Consumption logic app (the `logic` CLI extension; verify current syntax):

```bash
az logic workflow create --resource-group rg-demo --name la-health --location centralindia --definition workflow.json
```

Then: 1) run it from the portal and open the run history; 2) point the URI at a path that fails and watch the second action run; 3) replace any key with a managed identity; 4) turn on **secure inputs and outputs** for actions that carry secrets; 5) send diagnostics to Log Analytics and alert on failed runs.

A handled failure can still leave the run marked `Succeeded`, because the last branch succeeded. Add a **Terminate** action with status Failed when the run should count as failed.

## 10. Architecture patterns and a reference scenario
- **Broker then workflow:** producers write to Service Bus; the workflow consumes at its own pace and dead-letters what it cannot process.
- **Thin workflow, coded steps:** orchestration in Logic Apps, rules and heavy transforms in Functions.
- **API front door:** publish the request trigger through [API Management](12-Azure-API-Management-Deep-Dive.md) so callers never see the signed trigger URL.
- **Agent loop:** workflows can call a language model in an agent loop with connectors as tools. The Consumption agentic capability was marked preview when checked: verify status.

**Reference scenario: order intake.** A web shop sends orders to a Service Bus queue. A Standard logic app reads each one, validates it, creates the record in the CRM using a business key, waits for a manager's approval above a threshold with a timeout, then writes to the ERP through a private endpoint. Failures go to a dead-letter queue with the run ID, and an alert links to the run.

## 11. Well-Architected view
- **Reliability:** explicit retry policies, catch scopes, idempotent creates, dead-lettering, and a tested replay procedure.
- **Security:** managed identity, private endpoints, secure inputs and outputs, restricted access to run history.
- **Cost:** in Consumption, every trigger check and action counts, so avoid fast polling and large loops. In Standard, you pay for the plan whether it is busy or not, plus storage.
- **Operations:** workflows in source control, deployed by pipeline, with per-environment parameters.
- **Performance:** limit or raise loop concurrency deliberately; use stateless only where losing an in-flight run is acceptable.

## 12. Security, governance and cost
Prefer managed identity to stored keys. Treat the request trigger URL as a secret, or protect it with Microsoft Entra ID authorization. Control which connectors teams may use with Azure Policy. Run history holds real business data: decide who can read it and how long it is kept. Check current pricing for your expected number of runs and actions.

## 13. Common pitfalls and anti-patterns
| Pitfall | Why it hurts | Better |
|---|---|---|
| One giant workflow | Hard to test, read and redeploy | Small workflows joined by queues or child workflows |
| Business rules buried in expressions | No tests, hard to review | Move rules into a function or a rules service |
| Secrets typed into actions | Visible in definitions and run history | Managed identity and Key Vault |
| Polling every few seconds | Cost with no work done | Push triggers |
| Completing a queue message before the work is done | Lost data | Peek-lock and complete last |
| Assuming Recurrence catches up | Missed runs are skipped | Sliding Window, or a watermark in your data |

## 14. Solution Architect decision lens
Ask: who will maintain it, developers or an integration team? How many systems have ready connectors? Does it need private networking? What volume, and what does that cost in each model? What happens to a message when step three fails? How is it tested and promoted between environments?

## 15. Glossary
- **Workflow:** a set of steps that leads to a result.
- **Trigger:** what starts the code.
- **Action:** one step in a workflow.
- **Connector (built-in and managed):** a ready-made link to another system.
- **Connection:** the saved sign-in to that system.
- **Run history:** the record of every run and its steps.
- **Stateful:** each step is saved and can be looked at later.
- **Stateless:** nothing is remembered between calls.
- **Run after:** decides whether a step runs after success, failure or a timeout.
- **Scope:** the limits of a right: what a token or an assignment covers.
- **Retry policy:** how often, and how long apart, to try again.
- **Recurrence:** a trigger that repeats; missed runs are skipped.
- **Sliding Window:** a trigger that also makes up for missed periods.
- **Consumption:** you pay per run.
- **Standard:** you pay for reserved capacity, with more control.
- **Hybrid deployment:** the workflow runs in your own environment.
- **iPaaS (integration platform as a service):** a cloud service that connects applications.

## 16. Self-check questions and an exercise
1. Which hosting option do you need for private-endpoint access with many workflows?
2. Why can a stateless workflow not use the Recurrence trigger?
3. A workflow was disabled for two days. Which trigger type processes the missed intervals?
4. Which responses does a retry policy act on?
5. How do you build try and catch?
6. When would you choose Functions instead?

**Exercise.** Design a workflow that imports a supplier's daily file into a database, tolerates a one-hour database outage, and never imports a row twice.

**Answers.** 1) Standard. 2) Stateless workflows accept push triggers only. 3) Sliding Window; Recurrence skips them. 4) Timeouts and 408, 429 and 5xx. 5) A scope plus a handler configured to run after it fails. 6) When the work is mainly custom code. Exercise: trigger on file arrival; record the file name and hash; upsert rows on a business key; on failure keep the file in place and replay from a queue; alert when no file has arrived by a set time.

## 17. Further reading
- [Consumption and Standard compared](https://learn.microsoft.com/azure/logic-apps/single-tenant-overview-compare)
- [Error and exception handling](https://learn.microsoft.com/azure/logic-apps/error-exception-handling)
- [Recurring schedules](https://learn.microsoft.com/azure/logic-apps/concepts-schedule-automated-recurring-tasks-workflows)

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Scheduled and background jobs: timer triggers, Quartz.NET, Hangfire and alternatives](03-Scheduled-and-Background-Jobs.md) · **Next:** [Foundations and decomposition](05-Microservices-Foundations-and-Decomposition.md) · [Learning path](../LEARNING-PATH.md)
