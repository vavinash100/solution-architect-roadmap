# 03 Scheduled and background jobs: timer triggers, Quartz.NET, Hangfire and the alternatives

**Step 81 of 219** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 4 h


> Information reflects December 2026. **Web-checked (Dec 2026):** Azure Functions timer trigger, Logic Apps Recurrence and Sliding Window, Container Apps jobs, Hangfire licensing, and the Quartz.NET release lines and clustering. Other products are described from general knowledge: verify before you design to them. No prices are stated.

## 1. Title and learning goals
- Name the options for running work on a schedule, on Azure, in .NET and elsewhere, and choose between them.
- Read and write cron expressions, and handle time zones, missed runs and overlapping runs.
- Make a job safe to run twice.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Functions and Durable Functions](02-Azure-Functions-and-Durable-Functions-Deep-Dive.md) and [Idempotency and retries](../03%20System%20Design/12-Idempotency-and-Retries.md) help.

## 4. Why
Almost every system has work that no user asks for directly: nightly reconciliation, reminder emails, cleanup, report generation, token refresh, data sync. These jobs fail quietly. Nobody notices until a report is missing or a customer gets the same email twice.

## 5. What it is
**Alarm-clock analogy (novice).** A scheduler is an alarm clock that starts a task. The hard questions are: what if the clock was unplugged at alarm time, what if two clocks ring, and what if the task is still running when it rings again.

**Three kinds of "later".**
| Kind | Example | Good fit |
|---|---|---|
| Recurring | Every day at 02:00 | Cron-style schedulers |
| Delayed, one-off | Cancel this order in 30 minutes if unpaid | Scheduled queue messages, durable timers, delayed jobs |
| Background now | Send the email after the API has replied | A queue and a worker |

**Cron expressions** describe a schedule as fields. Products differ in how many fields they use, which is a common source of mistakes.
| Meaning | Five fields (minute hour day month weekday) | Six fields, seconds first |
|---|---|---|
| Every 5 minutes | `*/5 * * * *` | `0 */5 * * * *` |
| Daily at 02:00 | `0 2 * * *` | `0 0 2 * * *` |
| Weekdays at 09:30 | `30 9 * * 1-5` | `0 30 9 * * 1-5` |
| First of the month, midnight | `0 0 1 * *` | `0 0 0 1 * *` |

- **Five fields:** Unix cron, Kubernetes, Container Apps jobs, Hangfire by default.
- **Six fields with seconds:** Azure Functions (NCRONTAB).
- **Quartz** has its own six or seven fields and uses `?` in one of the two day fields, for example `0 0 2 * * ?` for 02:00 daily.

## 6. How it works
**1. The five parts.**
![Animated diagram: Parts of a scheduler](../images/06-03-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    S[Schedule] --> C[Clock] --> L[(Lock)] --> W[Worker] --> H[(History)] --> O[Operator]
```
</details>

**2. More than one instance.**
![Animated diagram: Two instances, one run](../images/06-03-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant A as Instance A
    participant L as Shared lease
    participant B as Instance B
    A->>L: claim nightly-report 02:00
    L-->>A: granted
    B->>L: claim nightly-report 02:00
    L-->>B: refused
    Note over A: only A sends the report
```
</details>

**3. The four questions for every job.**
| Question | Choices |
|---|---|
| A run was missed (app down). Then what? | Skip it, run once now, or run every missed one |
| The last run is still going. Then what? | Skip, queue behind it, or run in parallel |
| The run failed. Then what? | Retry with back-off, then alert and park |
| It ran twice. Then what? | Nothing bad, because the job is idempotent (safe to repeat) |

No scheduler can promise exactly once: a worker can finish the work and crash before recording it. Use a business key, an upsert, or a "sent" marker.

**Time zones.** Store and compute in UTC. When the business means local time, say so explicitly and name the zone. With daylight saving, some local times happen twice or never, so avoid the hours around the change.

## 7. Need and when to use it
![Animated diagram: Where should the job live](../images/06-03-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    J[Scheduled job] -->|short code| F[Functions timer]
    J -->|long or heavy batch| C[Container Apps job]
    J -->|connect SaaS systems| L[Logic Apps]
    J -->|needs the app's code and data| H[Hangfire or Quartz.NET]
```
</details>

## 8. Alternatives comparison
**A. Azure platform services.**
| Option | What it is | Choose when | Watch out for |
|---|---|---|---|
| Functions **timer trigger** | A function on an NCRONTAB schedule | Short jobs, serverless | No automatic retry without a retry policy; time zone setting not available on Flex Consumption |
| **Durable Functions** timers | Waits inside a workflow | "Wait 3 days, then check" | Orchestrator code must be deterministic |
| **Logic Apps** Recurrence / Sliding Window | Scheduled workflow | SaaS connectors, little code | Recurrence skips missed runs |
| **Container Apps jobs** | A container that runs to completion on a cron schedule | Long or heavy work, any language | Cron is evaluated in UTC |
| **App Service WebJobs** | Background program hosted with a web app, CRON in `settings.job` | You already run App Service | Needs Always On for schedules (verify) |
| **Service Bus scheduled messages** | A message that becomes visible at a set time | One delayed action per order or user | Not a recurring scheduler |
| **Azure Automation** runbooks | Scheduled PowerShell or Python | Operations tasks such as stopping test VMs | Not for application business logic |
| **Data Factory** triggers | Schedule, tumbling window or event triggers for pipelines | Data movement and back-fill | For data pipelines only |
| **Azure SQL elastic jobs**; SQL Agent on Managed Instance | Scheduled T-SQL | Database maintenance | Keep business logic out of the database |
| **GitHub Actions / Azure Pipelines** schedules | Cron for build and repository work | Nightly builds and scans | Start times can be delayed; not for production business jobs |

The old **Azure Scheduler** service is retired: use Logic Apps or Functions instead.

**B. .NET libraries (run inside your application).**
| Option | Storage | Strengths | Watch out for |
|---|---|---|---|
| `BackgroundService` with `PeriodicTimer` | None | Built in, simple | Every instance runs it; nothing survives a restart |
| **Coravel** | In memory | Small, readable scheduling and queuing | No persistent queue |
| **Quartz.NET** | In memory, or a database (ADO.NET job store) | Rich calendars and triggers, misfire rules, clustering | More setup; clustering needs the database store. 4.x is current and targets .NET 10; 3.x is still maintained |
| **Hangfire** | SQL Server, Redis and others | Persistent jobs, retries, delayed and recurring, dashboard | Open-source core is LGPL; Pro add-ons are commercial. Protect the dashboard |
| **TickerQ** | Entity Framework Core | Source-generated, cron and one-off jobs, dashboard | Newer, so check maturity for your case |

**C. Other clouds and platforms.**
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Managed cron | Functions timer, Logic Apps | EventBridge Scheduler | Cloud Scheduler | cron, Windows Task Scheduler |
| Run a container to completion | Container Apps jobs | ECS scheduled tasks, AWS Batch | Cloud Run jobs | Kubernetes CronJob |
| Delayed message | Service Bus scheduled messages | SQS delay (short delays), EventBridge Scheduler one-off | Cloud Tasks | RabbitMQ delayed delivery |
| Multi-step scheduled pipeline | Data Factory, Durable Functions | Step Functions, Managed Airflow | Cloud Composer, Workflows | Apache Airflow, Temporal |

**Kubernetes CronJob settings that matter:** `concurrencyPolicy` (`Allow`, `Forbid`, `Replace`), `startingDeadlineSeconds`, and `timeZone`.

## 9. How to use it (hands-on, Azure first)
**Azure Functions timer (C#, isolated worker).** The schedule comes from the setting `ReconcileSchedule`, for example `0 0 2 * * *`.

```csharp
public class Reconcile(ILogger<Reconcile> log)
{
    [Function("NightlyReconcile")]
    public async Task Run([TimerTrigger("%ReconcileSchedule%")] TimerInfo timer, CancellationToken ct)
    {
        if (timer.IsPastDue) log.LogWarning("Running late: a scheduled time was missed");
        await Task.CompletedTask;   // do the work, keyed by business date
    }
}
```

What to know about timer triggers:
- Only one instance runs a given timer, coordinated through the function app's storage account, and it does not start again while the previous run is still going.
- The default zone is UTC. `WEBSITE_TIME_ZONE` works on Windows plans and on Linux Premium and Dedicated, but **not** on Linux Consumption or Flex Consumption. There, write the schedule in UTC: 02:00 in India is `0 30 20 * * *`.
- Avoid `RunOnStartup` in production: it also fires on restarts and scale-out.
- Apps that share one storage account and host ID can block each other's timers.

**Container Apps job.**
```bash
az containerapp job create --name nightly-report --resource-group rg-demo --environment env-demo \
  --trigger-type Schedule --cron-expression "30 20 * * *" \
  --replica-timeout 1800 --replica-retry-limit 2 --parallelism 1 --replica-completion-count 1 \
  --image <your-registry>/report:1.0
```

**Hangfire (ASP.NET Core, 1.8 line).**
```csharp
builder.Services.AddHangfire(c => c.UseSqlServerStorage(builder.Configuration.GetConnectionString("Jobs")));
builder.Services.AddHangfireServer();
var app = builder.Build();

var jobs = app.Services.GetRequiredService<IRecurringJobManager>();
jobs.AddOrUpdate<ReportJob>("nightly-report", j => j.RunAsync(), "0 2 * * *",
    new RecurringJobOptions { TimeZone = TimeZoneInfo.FindSystemTimeZoneById("Asia/Kolkata") });

// one-off, delayed
app.Services.GetRequiredService<IBackgroundJobClient>()
    .Schedule<OrderJob>(j => j.CancelIfUnpaid(1234), TimeSpan.FromMinutes(30));
app.Run();
```

**Quartz.NET (ASP.NET Core, written for the 3.x line; check the migration guide for 4.x).**
```csharp
builder.Services.AddQuartz(q =>
{
    var key = new JobKey("nightly-report");
    q.AddJob<ReportQuartzJob>(o => o.WithIdentity(key));
    q.AddTrigger(t => t.ForJob(key).WithCronSchedule("0 0 2 * * ?"));
});
builder.Services.AddQuartzHostedService(o => o.WaitForJobsToComplete = true);

[DisallowConcurrentExecution]
public class ReportQuartzJob : IJob
{
    public Task Execute(IJobExecutionContext context) => Task.CompletedTask;
}
```
Without a database job store and clustering enabled, each instance runs its own copy of this schedule.

**The idea behind the lock, runnable in Python.**
```python
"""Two app instances, one schedule: claim each occurrence once, and catch up after an outage."""
import sqlite3
from datetime import datetime, timedelta, timezone

db = sqlite3.connect(":memory:")
db.execute("create table runs (job text, due text, owner text, primary key (job, due))")


def claim(job, due, owner):
    """Return True for the one caller that inserts the (job, due) row first."""
    try:
        with db:
            db.execute("insert into runs values (?, ?, ?)", (job, due.isoformat(), owner))
        return True
    except sqlite3.IntegrityError:
        return False


def due_times(last_run, now, every, catch_up):
    """Occurrences after last_run up to now. catch_up: 'all', 'latest' or 'none'."""
    found, t = [], last_run + every
    while t <= now:
        found.append(t)
        t += every
    if catch_up == "latest":
        return found[-1:]
    if catch_up == "none":
        # only an occurrence that is due right now (within one minute)
        return [d for d in found if now - d < timedelta(minutes=1)]
    return found


last = datetime(2026, 12, 20, 2, 0, tzinfo=timezone.utc)
now = datetime(2026, 12, 23, 9, 0, tzinfo=timezone.utc)   # app was down for three days

for policy in ("all", "latest", "none"):
    days = [d.strftime("%d %b") for d in due_times(last, now, timedelta(days=1), policy)]
    print(f"catch_up={policy:<6} -> {days}")

due = datetime(2026, 12, 23, 2, 0, tzinfo=timezone.utc)
for instance in ("instance-A", "instance-B"):
    print(instance, "runs the report" if claim("nightly-report", due, instance) else "skips")
```

Output:
```text
catch_up=all    -> ['21 Dec', '22 Dec', '23 Dec']
catch_up=latest -> ['23 Dec']
catch_up=none   -> []
instance-A runs the report
instance-B skips
```

This sketch records that a run was claimed, not that it finished. A real version adds a lease expiry and a status, so another instance can take over after a crash.

## 10. Architecture patterns and a reference scenario
- **Scheduler enqueues, workers process:** the timer only finds what is due and puts one message per item on a queue. Retries and scale then happen per item.
- **Scheduled message instead of sweeping:** send a Service Bus message timed for the deadline instead of scanning a table every minute.
- **Watermark:** store how far processing got, so a missed run is covered by the next one.
- **Dead man's switch:** alert when a success signal has *not* arrived by a set time. Failure alerts cannot see a job that never started.

**Reference scenario: a shop.** An unpaid order gets a scheduled Service Bus message for 30 minutes later; the consumer cancels it only if still unpaid. At 02:00 a Functions timer enqueues one reconciliation message per store, and queue-triggered functions process them. A Container Apps job builds the large monthly report. An alert fires if reconciliation has not reported success by 04:00.

### Worked failure walkthrough: the job that ran three times
1. **What happened.** At 07:00 every customer received the newsletter three times.
2. **Why.** The timer was inside the web application. On Sunday the application had been scaled to three copies, and each copy has its own timer.
3. **Signal.** Complaints, and three log entries at the same second from three different machines.
4. **Contain.** Stop the job. Do **not** send an apology with the same job.
5. **Fix.** The schedule belongs outside the web application: a timer function, or a job in Container Apps. In addition, the work itself is protected: before sending, save "newsletter 52, customer 7" with a unique key. If it exists, skip it.
6. **Prevent.** For each job, three questions: What if it runs twice? What if it does **not** run? What if it is still running when the next one starts? For the second question you need an alert that rings when the success message is *missing*.

## 11. Well-Architected view
- **Reliability:** persistent schedule, lock with expiry, retries with back-off, idempotent work, a stated catch-up rule.
- **Security:** managed identity for the job; lock down job dashboards; no secrets in job arguments, which are often stored and shown.
- **Cost:** always-on hosting for one nightly job is usually wasteful; a serverless timer or job fits better.
- **Operations:** run history, duration trend, missed-run alert, and a safe way to run a job by hand.
- **Performance:** spread start times; many jobs at exactly 00:00 compete for the same database.

## 12. Security, governance and cost
Keep an inventory of scheduled jobs with an owner for each. Give each job only the access it needs. Put schedules in configuration under source control, so a change is reviewed. Check current pricing and licence terms, including for commercial add-ons.

## 13. Common pitfalls and anti-patterns
| Pitfall | Why it hurts | Better |
|---|---|---|
| `Task.Delay` loop in a web app | Runs on every instance, lost on restart | A scheduler with shared state |
| Library scheduler in an app that sleeps or scales to zero | Nothing wakes it at 02:00 | Keep it always running, or use a platform trigger |
| Wrong number of cron fields | Runs far more or less often than meant | Test the next few occurrences |
| Assuming local time | Runs hours early or late | Name the zone, or use UTC |
| One job that does everything for hours | One failure loses all progress | One message per item, with checkpoints |
| Only alerting on failure | A job that never starts is silent | Alert on missing success |
| Passing whole objects as job arguments | Stale data and broken deserialization after releases | Pass an ID and read fresh |

## 14. Solution Architect decision lens
Ask: how long does it run, and how often? What happens if it is missed, or runs twice? Does it need the application's own code and database? Who watches it? How many instances run? Is the answer "cron", or is it really a queue or a workflow?

## 15. Glossary
- **Cron:** a short text that describes a schedule.
- **NCRONTAB:** the cron format of Azure Functions, with a field for seconds.
- **Trigger:** what starts the code.
- **Misfire (a run that could not start on time):** usually because the system was down.
- **Catch-up or back-fill:** running the work for periods that were missed.
- **Lease (a lock that expires):** if its owner dies, another can take over.
- **Leader election:** choosing one instance to do the work.
- **Idempotent:** doing it again leaves the same result as doing it once.
- **Delayed job:** work that starts after a waiting time.
- **Recurring job:** work that repeats on a schedule.
- **Dead-letter queue:** the place for messages that could not be handled.
- **Watermark:** a mark that says up to where data has been processed.

## 16. Self-check questions and an exercise
1. Your app scales to three instances and uses `PeriodicTimer`. How often does the job run?
2. What does `0 */5 * * * *` mean in Azure Functions?
3. On Flex Consumption, how do you run at 06:00 India time?
4. Which fits "cancel if unpaid after 30 minutes": a cron job or a scheduled message?
5. What does Quartz.NET need for clustering?
6. Why is "exactly once" the wrong assumption?

**Exercise.** Design reminder emails at 09:00 in each customer's local time, with no duplicates, for customers in several time zones.

**Answers.** 1) Three times, once per instance. 2) Every five minutes. 3) `0 30 0 * * *`, in UTC. 4) A scheduled message. 5) A database job store with clustering enabled. 6) A crash between doing the work and recording it causes a repeat. Exercise: run every 15 minutes; select customers whose local time has passed 09:00 and who have no reminder row for that local date; insert the row with a unique key on customer and date before queueing; the email worker is idempotent on that key; alert if no batch succeeds for an hour.

## 17. Further reading
- [Timer trigger for Azure Functions](https://learn.microsoft.com/azure/azure-functions/functions-bindings-timer)
- [Jobs in Azure Container Apps](https://learn.microsoft.com/azure/container-apps/jobs)
- [Hangfire: recurring tasks](https://docs.hangfire.io/en/latest/background-methods/performing-recurrent-tasks.html)
- [Quartz.NET documentation](https://www.quartz-scheduler.net/documentation/)

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Azure Functions and Durable Functions: hosting plans and orchestration patterns](02-Azure-Functions-and-Durable-Functions-Deep-Dive.md) · **Next:** [Azure Logic Apps: workflows, connectors, hosting and error handling](04-Azure-Logic-Apps-Deep-Dive.md) · [Learning path](../LEARNING-PATH.md)
