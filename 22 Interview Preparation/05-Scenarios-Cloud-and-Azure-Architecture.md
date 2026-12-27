# Scenario questions: cloud and Azure architecture

**Step 177 of 194** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 3 h


> Information reflects December 2026. All 10 scenarios are realistic practice situations written for this roadmap. They are not collected from any company's interviews. Answers list what to cover; they are not the only correct answer.

## 1. Title and learning goals
- Answer 10 situation-based questions on cloud foundations, networking, resilience, cost and multi-cloud.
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

![Animated diagram: answering a scenario question](../images/22-05-1.svg)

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
### Scenario 1: The region goes down

**Situation.** An order system runs in one Azure region with Azure SQL, App Service and Blob Storage. The business says it must survive a regional outage, losing at most five minutes of orders and being back within one hour.

**Question.** How do you design it, and what do you tell the business it costs them?

<details><summary>What a strong answer covers</summary>

- Restate the targets as RPO 5 minutes and RTO 1 hour, and confirm they apply to all features or only order taking.
- Warm standby in a paired or second region: IaC-deployed app tier, SQL failover group, geo-redundant storage, Front Door for routing.
- Say that asynchronous replication can lose the latest writes, so RPO is a target to monitor, not a guarantee.
- Write a failover runbook, decide who triggers it, and rehearse it; an untested plan does not meet an RTO.

**Follow-up:** The database failed over but users still see errors. Why?<br>**Answer:** Connection strings pointing at the old server instead of the failover group listener, secrets or private DNS missing in the second region, or dependencies that were never replicated.

**Weak answer:** Says 'we will use geo-redundancy' with no RPO, RTO or test.

**Study:** [01 Cloud Architecture Foundations: Multi Region Architecture](../01%20Cloud%20Architecture%20Foundations/21-Multi-Region-Architecture.md)

</details>

### Scenario 2: The bill doubled

**Situation.** Monthly Azure spend doubled in one quarter. Traffic rose only 10%. Finance wants an answer this week.

**Question.** What do you do first?

<details><summary>What a strong answer covers</summary>

- Use Cost Management to group by resource, service and tag, and find what changed and when.
- Match the date to deployments: verbose logging, a new replica, oversized compute, orphaned disks, data egress or a runaway job.
- Fix the cause first, then add budgets, alerts, tagging policy and an owner per cost centre.
- Only then discuss reservations or savings plans, for load that is stable.

**Follow-up:** Log ingestion is the biggest new line. What now?<br>**Answer:** Find the noisiest tables and sources, reduce log level, sample traces, set retention by need and keep security audit logs intact.

**Weak answer:** Buys reservations before understanding the increase.

**Study:** [01 Cloud Architecture Foundations: Cost Management and FinOps](../01%20Cloud%20Architecture%20Foundations/10-Cost-Management-and-FinOps.md)

</details>

### Scenario 3: Private only, please

**Situation.** A bank says no database or storage account may be reachable from the public internet, but the web application must stay public.

**Question.** Draw the network and name the parts that usually go wrong.

<details><summary>What a strong answer covers</summary>

- Public entry through Front Door or Application Gateway with WAF; app tier integrated with a virtual network.
- Private endpoints for data services and public network access disabled.
- Private DNS zones linked to the right networks, so service names resolve to private addresses.
- Build agents and operators also need a private path, for example self-hosted agents and Bastion or VPN.

**Follow-up:** It works from the portal team but the app times out. First check?<br>**Answer:** Name resolution from inside the app: if it returns a public address, the private DNS zone or link is missing.

**Weak answer:** Adds private endpoints and forgets DNS.

**Study:** [01 Cloud Architecture Foundations: Azure Networking Fundamentals](../01%20Cloud%20Architecture%20Foundations/03-Azure-Networking-Fundamentals.md)

</details>

### Scenario 4: Which messaging service?

**Situation.** An IoT fleet sends continuous telemetry, orders must be processed exactly in sequence per customer, and several teams want to react when a file lands in storage.

**Question.** Which Azure service for each, and why not one for all three?

<details><summary>What a strong answer covers</summary>

- Telemetry stream: Event Hubs, built for high-volume ingestion and replay.
- Ordered business commands: Service Bus with sessions, plus dead-letter handling.
- File-created notifications: Event Grid, which pushes discrete events to subscribers.
- Each consumer must still be idempotent, because delivery can repeat.

**Follow-up:** A message keeps failing and blocks a customer's session. What happens next?<br>**Answer:** After the delivery limit it goes to the dead-letter queue and later messages carry on, which can break the business order; alert, decide whether to hold that customer, then fix and replay.

**Weak answer:** Picks one broker because the team already knows it.

**Study:** [01 Cloud Architecture Foundations: Azure Messaging and Eventing Event Grid Event Hubs Service Bus](../01%20Cloud%20Architecture%20Foundations/14-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md)

</details>

### Scenario 5: The hot partition

**Situation.** A Cosmos DB container partitioned by country is throttling, although total provisioned throughput looks sufficient. One country is 70% of traffic.

**Question.** Explain what is happening and how you fix it without downtime.

<details><summary>What a strong answer covers</summary>

- Throughput is split across physical partitions, so one busy key hits its share while others sit idle.
- Short term: retries with back-off, autoscale and reducing expensive cross-partition queries.
- Long term: a higher-cardinality key that matches the main query, such as customer ID or a hierarchical key.
- Copy into a new container, keep it in step with the change feed, then switch reads and writes.

**Follow-up:** How do you choose the new key?<br>**Answer:** From the access patterns: it should spread writes and let the most frequent queries stay inside one partition.

**Weak answer:** Only raises throughput.

**Study:** [02 Azure Platform Deep Dives: Azure Cosmos DB Deep Dive](../02%20Azure%20Platform%20Deep%20Dives/02-Azure-Cosmos-DB-Deep-Dive.md)

</details>

### Scenario 6: Release without the 2 a.m. window

**Situation.** A team deploys monthly at night with an hour of downtime. Product wants weekly releases during the day.

**Question.** What changes do you introduce, in what order?

<details><summary>What a strong answer covers</summary>

- Make the pipeline repeatable and add automated tests and a health endpoint.
- Use deployment slots or blue-green, then canary for riskier changes.
- Split database changes into expand, migrate and contract so old and new code both work.
- Define rollback triggers from error rate and latency, and use feature flags to separate deploy from release.

**Follow-up:** A slot swap succeeded but production now reads the staging database. Why?<br>**Answer:** The connection setting was not marked as a deployment slot setting, so it moved with the code.

**Weak answer:** Says 'blue-green' and ignores the database.

**Study:** [01 Cloud Architecture Foundations: Deployment Strategies in Depth Rolling Blue Green Canary and More](../01%20Cloud%20Architecture%20Foundations/19-Deployment-Strategies-in-Depth-Rolling-Blue-Green-Canary-and-More.md)

</details>

### Scenario 7: An API for partners

**Situation.** Forty partner companies will call your APIs. Each needs its own limits, and one partner's bug must not take the service down.

**Question.** What sits in front of the APIs?

<details><summary>What a strong answer covers</summary>

- API Management: products and subscriptions per partner, Entra ID or certificate based authentication for real identity.
- Rate limits and quotas keyed by partner, with clear 429 responses and Retry-After.
- WAF and global entry in front if needed; back ends reachable only through the gateway.
- Per-partner dashboards, versioning and a published deprecation policy.

**Follow-up:** Is a subscription key enough security?<br>**Answer:** No. It identifies a caller for metering; use OAuth client credentials or mutual TLS for authentication.

**Weak answer:** Puts the limit inside each service only.

**Study:** [02 Azure Platform Deep Dives: Azure API Management Deep Dive](../02%20Azure%20Platform%20Deep%20Dives/05-Azure-API-Management-Deep-Dive.md)

</details>

### Scenario 8: Azure team, AWS acquisition

**Situation.** Your company runs on Azure and has bought a firm that runs on AWS. Leadership asks you to move everything to Azure within a year.

**Question.** How do you answer?

<details><summary>What a strong answer covers</summary>

- Ask why: cost, skills, contracts, compliance or integration.
- Inventory the acquired estate and classify each system: keep, move, replace or retire.
- Integrate identity and networking first; migrate where there is a business case.
- Present options with effort and risk, not a single promise.

**Follow-up:** They insist on a date. What do you commit to?<br>**Answer:** A first wave with measurable results and a decision point, with the remainder dependent on what assessment finds.

**Weak answer:** Agrees immediately, or refuses without options.

**Study:** [13 AWS for Solution Architects: Azure AWS GCP Service Map and Choosing a Cloud](../13%20AWS%20for%20Solution%20Architects/03-Azure-AWS-GCP-Service-Map-and-Choosing-a-Cloud.md)

</details>

### Scenario 9: Function cold starts

**Situation.** A payment callback runs on Azure Functions. The provider times out on the first call after quiet periods.

**Question.** What are your options?

<details><summary>What a strong answer covers</summary>

- Confirm with telemetry that the delay is startup and not a slow dependency.
- Use a hosting plan that keeps instances ready, and trim startup work and dependencies.
- Better design: accept the callback quickly, put it on a queue and process it separately.
- Make processing idempotent, since the provider will retry.

**Follow-up:** Why not just ping it every minute?<br>**Answer:** It is fragile and does not cover scale-out to new instances.

**Weak answer:** Moves to Kubernetes to fix a startup delay.

**Study:** [02 Azure Platform Deep Dives: Azure Functions and Durable Functions Deep Dive](../02%20Azure%20Platform%20Deep%20Dives/03-Azure-Functions-and-Durable-Functions-Deep-Dive.md)

</details>

### Scenario 10: Forty subscriptions, no rules

**Situation.** Teams create Azure resources freely. There are public storage accounts, untagged resources and no one knows who owns what.

**Question.** How do you bring order without stopping delivery?

<details><summary>What a strong answer covers</summary>

- Management group structure and landing zones with a small set of baseline policies.
- Start policies in audit mode, fix what exists, then enforce with deny.
- Role assignments to groups, least privilege, just-in-time elevation for admins.
- Give teams a paved path (templates, pipelines) so the compliant way is the easy way.

**Follow-up:** A deny policy just broke a production release. What did you miss?<br>**Answer:** A staged rollout: audit results were not reviewed, and there was no exemption process with an expiry.

**Weak answer:** Locks everything down on day one.

**Study:** [01 Cloud Architecture Foundations: Azure Landing Zones and Governance](../01%20Cloud%20Architecture%20Foundations/02-Azure-Landing-Zones-and-Governance.md)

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

**Answers.** 1) Compare your question with the situation and the expected points for "The region goes down". 2) Study its linked document, then retry in a week.

## 17. Further reading
The study documents linked under each scenario.

## 18. Gaps identified and filled
**Also covered:** The earlier interview documents were mainly short AI questions. This document adds situation-based questions on cloud foundations, networking, resilience, cost and multi-cloud.

---
**Previous:** [Solution Architect interview preparation](../21%20Solution%20Architect%20Practice/07-Solution-Architect-Interview-Preparation.md) · **Next:** [Scenario questions: system design, APIs and microservices](06-Scenarios-System-Design-APIs-and-Microservices.md) · [Learning path](../LEARNING-PATH.md)
