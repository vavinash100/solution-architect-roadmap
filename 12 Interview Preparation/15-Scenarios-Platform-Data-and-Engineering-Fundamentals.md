# Scenario questions: platform, data and engineering fundamentals

**Step 213 of 218** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 4 h


> Information reflects December 2026. All 14 scenarios are realistic practice situations written for this roadmap. They are not collected from any company's interviews. Answers list what to cover; they are not the only correct answer.

## 1. Title and learning goals
- Answer 14 situation-based questions on infrastructure as code, observability, Azure data and compute services, AWS basics, licensing and engineering fundamentals.
- Ask about constraints before proposing a design.
- Give a recommendation, its trade-off and how it can fail.

## 2. Level path
- **Novice:** read each situation, then open the answer. **Practitioner:** answer aloud first. **Architect:** add cost, operations and an alternative.

## 3. Prerequisites
The study document linked under each scenario.

## 4. Why
Definition questions test memory. Scenario questions test judgement: what you ask, what you do first and what you give up.

## 5. What it is
**Plain language.** A short story about a system with a problem or a goal, followed by the question an interviewer would ask.
**Technical definition.** Situation, question, expected points, follow-up, a sign of a weak answer and a study link.

## 6. How it works
1. Read the situation and restate it in your own words.
2. Ask about users, scale, limits and what must not happen.
3. Offer two options and recommend one.
4. Say what it costs and how it fails.
5. Invite the follow-up.

![Animated diagram: answering a scenario question](../images/12-15-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    S[Read the situation] --> C[Ask about constraints] --> O[Offer options] --> R[Recommend and give the trade-off] --> F[Say how it can fail]
    F -.follow-up.-> C
```

</details>

## 7. Need and when to use it
Use after studying the linked topics, and again a week later. Do not memorise the bullets.

## 8. Alternatives comparison
When a scenario uses Azure names, be ready with these equivalents.

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Managed web apps | App Service, Container Apps | Elastic Beanstalk, ECS on Fargate | Cloud Run | Docker on a VM |
| Messaging | Service Bus, Event Hubs, Event Grid | SQS, SNS, Kinesis, EventBridge | Pub/Sub, Eventarc | RabbitMQ, Kafka |
| API gateway | API Management | API Gateway | Apigee, API Gateway | Kong |
| Identity | Microsoft Entra ID | IAM, Cognito | Cloud IAM, Identity Platform | Keycloak |

## 9. How to use it (hands-on, Azure first)
1. Set a timer for five minutes per scenario.
2. Draw the design before speaking about products.
3. Build a small lab for one scenario you struggled with and break it on purpose. Delete the resources afterwards.

## 10. Architecture patterns and a reference scenario
### Scenario 1: Someone changed it in the portal

**Situation.** A Terraform plan wants to undo a firewall rule added by hand during an incident.

**Question.** What do you do?

<details><summary>What a strong answer covers</summary>

- Do not apply blindly; find out why it was changed.
- Add the rule to code through review, then apply.
- Detect drift on a schedule and limit manual write access, with a break-glass path.

**Follow-up:** Why does state need a remote backend?<br>**Answer:** So the team shares one copy, with locking and restricted access, because state can hold sensitive values.

**Weak answer:** Applies and overwrites the fix.

**Study:** [Cloud Architecture Foundations: Infrastructure as Code Bicep and Terraform](../02%20Core%20Azure/06-Infrastructure-as-Code-Bicep-and-Terraform.md)

</details>

### Scenario 2: Logs everywhere, no answers

**Situation.** A request crosses six services and takes 12 seconds. Each team says its logs look fine.

**Question.** How do you find the time?

<details><summary>What a strong answer covers</summary>

- Distributed tracing with one trace ID propagated through HTTP and messages.
- OpenTelemetry instrumentation, exported to Application Insights or another backend.
- Look at the longest span, then logs for that trace only.

**Follow-up:** Metrics, logs and traces: which for what?<br>**Answer:** Metrics show that something is wrong, traces show where, logs show why.

**Weak answer:** Adds more log lines to every service.

**Study:** [Cloud Architecture Foundations: Logging OpenTelemetry and Observability Tooling](../05%20Building%20Applications/08-Logging-OpenTelemetry-and-Observability-Tooling.md)

</details>

### Scenario 3: Alert fatigue

**Situation.** On-call gets 200 alerts a night and missed a real outage.

**Question.** Redesign alerting.

<details><summary>What a strong answer covers</summary>

- Agree service level objectives from the user's view.
- Page on fast use of the error budget and user-facing symptoms; ticket the rest.
- Give every alert an owner and a runbook; delete those nobody acts on.

**Follow-up:** What is an error budget for?<br>**Answer:** It decides when to slow releases and work on reliability.

**Weak answer:** Raises every threshold.

**Study:** [System Design Concepts: Observability and SLOs](../03%20System%20Design/17-Observability-and-SLOs.md)

</details>

### Scenario 4: SQL Database or Managed Instance?

**Situation.** An application uses SQL Agent jobs and cross-database queries and must move to Azure.

**Question.** What do you choose?

<details><summary>What a strong answer covers</summary>

- Managed Instance keeps instance-level features such as these.
- SQL Database is simpler if the jobs and queries can be redesigned.
- Run a compatibility assessment before deciding.

**Follow-up:** And SQL Server on a VM?<br>**Answer:** When you need operating system access or unsupported features, at the price of patching it yourself.

**Weak answer:** Picks the cheapest without checking features.

**Study:** [Azure Platform Deep Dives: Azure SQL Database and Managed Instance Deep Dive](../05%20Building%20Applications/04-Azure-SQL-Database-and-Managed-Instance-Deep-Dive.md)

</details>

### Scenario 5: A three-day approval

**Situation.** A process waits for a manager, then calls three systems, and must survive restarts.

**Question.** How do you build it on Azure?

<details><summary>What a strong answer covers</summary>

- Durable Functions or Logic Apps, which persist progress.
- Wait for an external event with a timer for escalation.
- Activities are idempotent because they can run again.

**Follow-up:** Why must a Durable orchestrator be deterministic?<br>**Answer:** It is replayed from history, so random values or current time must come from the framework.

**Weak answer:** Sleeps in a normal function.

**Study:** [Azure Platform Deep Dives: Azure Functions and Durable Functions Deep Dive](../06%20Integration%20and%20Microservices/02-Azure-Functions-and-Durable-Functions-Deep-Dive.md)

</details>

### Scenario 6: Contractors need the desktop

**Situation.** Two hundred contractors need a controlled Windows environment from their own laptops.

**Question.** What do you propose?

<details><summary>What a strong answer covers</summary>

- Azure Virtual Desktop with multi-session hosts, or Windows 365 for fixed personal Cloud PCs.
- Conditional access and multi-factor authentication; restrict copy and download.
- Plan profiles, image updates and scaling to working hours.

**Follow-up:** Which is easier to budget?<br>**Answer:** Windows 365 has a per-user fixed price model; AVD cost follows usage.

**Weak answer:** Opens RDP to the internet.

**Study:** [Azure Platform Deep Dives: Azure Virtual Desktop and Windows 365](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/19-Azure-Virtual-Desktop-and-Windows-365.md)

</details>

### Scenario 7: The bucket was public

**Situation.** An audit finds customer exports readable by anyone in an S3 bucket.

**Question.** Contain and prevent.

<details><summary>What a strong answer covers</summary>

- Block public access at account and bucket level and check access logs.
- Share through short-lived presigned URLs.
- Encrypt, use least-privilege roles and continuous configuration checks.

**Follow-up:** Why should an EC2 app use a role and not access keys?<br>**Answer:** A role gives temporary credentials that are rotated automatically.

**Weak answer:** Renames the bucket.

**Study:** [AWS for Solution Architects: Amazon S3 Storage Security and Cost](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/21-Amazon-S3-Storage-Security-and-Cost.md)

</details>

### Scenario 8: Same design, other cloud

**Situation.** You know Azure; the interviewer asks you to design the web tier and database on AWS.

**Question.** How do you answer?

<details><summary>What a strong answer covers</summary>

- Map by need: VPC, load balancer, compute across zones, managed database.
- Say the equivalents and where they differ, such as subnets being tied to one zone.
- Be open about depth and how you would confirm details.

**Follow-up:** Where does identity differ most?<br>**Answer:** AWS uses IAM roles and policies per account; Entra ID plus RBAC is organised differently.

**Weak answer:** Claims they are identical.

**Study:** [AWS for Solution Architects: AWS Global Infrastructure IAM EC2 and VPC](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/20-AWS-Global-Infrastructure-IAM-EC2-and-VPC.md)

</details>

### Scenario 9: Licences we already own

**Situation.** A customer with Windows Server and SQL Server licences says Azure looks expensive.

**Question.** What do you check?

<details><summary>What a strong answer covers</summary>

- Azure Hybrid Benefit eligibility under their agreement.
- Commitment discounts for steady load and dev/test pricing for non-production.
- Confirm terms with a licensing specialist and current documentation.

**Follow-up:** Do you quote a saving?<br>**Answer:** Only as an estimate with assumptions, checked against current pricing.

**Weak answer:** Promises a percentage from memory.

**Study:** [Solution Architect Practice: Microsoft Licensing Agreements and Commercial Models](../11%20Architect%20Practice%20and%20Capstones/04-Microsoft-Licensing-Agreements-and-Commercial-Models.md)

</details>

### Scenario 10: The script that works on my machine

**Situation.** A Python data job fails in the pipeline with import errors.

**Question.** How do you make it repeatable?

<details><summary>What a strong answer covers</summary>

- Use a virtual environment and pinned dependencies with a lock file.
- Run the same container image locally and in the pipeline.
- Read configuration from environment; keep secrets out of code.

**Follow-up:** The job runs out of memory on a large file. What now?<br>**Answer:** Process it in chunks or as a stream.

**Weak answer:** Installs packages by hand on the server.

**Study:** [Engineering Fundamentals: Python for Cloud and AI Engineers](../01%20Start%20Here/03-Python-for-Cloud-and-AI-Engineers.md)

</details>

### Scenario 11: The query that got slow

**Situation.** A query was fast for a year and now takes 20 seconds.

**Question.** How do you investigate?

<details><summary>What a strong answer covers</summary>

- Read the execution plan and compare rows examined with rows returned.
- Check missing or unused indexes, stale statistics and functions on indexed columns.
- Test the change on production-like data.

**Follow-up:** Why not index every column?<br>**Answer:** Each index slows writes and uses space.

**Weak answer:** Adds a bigger database first.

**Study:** [Engineering Fundamentals: SQL and Relational Databases MySQL](../01%20Start%20Here/04-SQL-and-Relational-Databases-MySQL.md)

</details>

### Scenario 12: Autocomplete at scale

**Situation.** Suggest product names as users type, within a fraction of a second.

**Question.** Which structure and why?

<details><summary>What a strong answer covers</summary>

- A prefix structure such as a trie, or a search service with prefix support.
- Keep the top suggestions per prefix, ranked by popularity.
- Debounce in the client and cache common prefixes.

**Follow-up:** When is a hash map not enough?<br>**Answer:** It finds exact keys, not prefixes or ranges.

**Weak answer:** Runs a contains search on every keystroke.

**Study:** [Engineering Fundamentals: Data Structures and Algorithms for Architects](../01%20Start%20Here/05-Data-Structures-and-Algorithms-for-Architects.md)

</details>

### Scenario 13: A bad commit is in main

**Situation.** A release broke because of yesterday's merge, and others have pulled since.

**Question.** What do you do?

<details><summary>What a strong answer covers</summary>

- Revert with a new commit; do not rewrite shared history.
- Redeploy and then fix forward on a branch.
- Add branch protection, required checks and smaller pull requests.

**Follow-up:** When is rebase fine?<br>**Answer:** On your own branch that nobody else uses.

**Weak answer:** Force-pushes main.

**Study:** [Engineering Fundamentals: Git and Collaboration Workflows](../01%20Start%20Here/02-Git-and-Collaboration-Workflows.md)

</details>

### Scenario 14: Many services on developer laptops

**Situation.** New developers take two days to run eight services locally.

**Question.** How can Aspire or a similar tool help?

<details><summary>What a strong answer covers</summary>

- Declare services and dependencies in one place and start them together.
- Built-in service discovery and telemetry for local runs.
- It helps development; production deployment still needs design.

**Follow-up:** Would you choose Blazor for the front end?<br>**Answer:** If the team is strong in .NET and its hosting model fits the users' network and devices.

**Weak answer:** Writes a long wiki page instead.

**Study:** [DotNET on Azure: Aspire and Blazor](../05%20Building%20Applications/10-Aspire-and-Blazor.md)

</details>

## 11. Well-Architected view
| Pillar | What to mention in any answer |
|---|---|
| Reliability | What fails, what the user sees, how it recovers. |
| Security | Who can do what, and what is untrusted. |
| Cost Optimization | The main cost driver (check current pricing). |
| Operational Excellence | How you deploy, monitor and roll back. |
| Performance Efficiency | The first bottleneck as load grows. |

## 12. Security, governance and cost
Never use real customer data or confidential details of an employer in an answer.

## 13. Common pitfalls and anti-patterns
- Naming products before asking about the need.
- One design with no alternative.
- No mention of failure, cost or operations.
- Claiming experience you do not have. Say how you would find out.

## 14. Solution Architect decision lens
Interviewers listen for what you would ask, what you would do first and what you would deliberately not do.

## 15. Glossary
- **RPO:** how much recent data may be lost. **RTO:** how quickly service must return.
- **Idempotent:** safe to run more than once with the same result.
- **Trade-off:** what you give up to get something else.

## 16. Self-check questions and an exercise
1. Which constraint would you ask about first in scenario 1?
2. Which scenario could you not answer without notes?

**Exercise.** Change one constraint in scenario 1 (ten times the users, half the budget or a stricter regulation) and answer again.

**Answers.** 1) Compare your question with the situation and the expected points for "Someone changed it in the portal". 2) Study its linked document, then retry in a week.

## 17. Further reading
The study documents linked under each scenario.

## 18. Gaps identified and filled
**Also covered:** The earlier interview documents were mainly short AI questions. This document adds situation-based questions on infrastructure as code, observability, Azure data and compute services, AWS basics, licensing and engineering fundamentals.

---
**Previous:** [Real-time case study: photo sharing app (Instagram style)](14-Real-Time-Case-Study-Photo-Sharing.md) · **Next:** [Scenario questions: design, security, delivery and AI topics](16-Scenarios-Design-Security-Delivery-and-AI-Gaps.md) · [Learning path](../LEARNING-PATH.md)
