# Scenario questions: data, integration and migration

**Step 191 of 204** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 2 h


> Information reflects December 2026. All 7 scenarios are realistic practice situations written for this roadmap. They are not collected from any company's interviews. Answers list what to cover; they are not the only correct answer.

## 1. Title and learning goals
- Answer 7 situation-based questions on data platforms, integration, hybrid, migration and compliance.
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

![Animated diagram: answering a scenario question](../images/12-07-1.svg)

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
### Scenario 1: Reports are killing production

**Situation.** Heavy month-end reports run against the order database and slow checkout.

**Question.** What do you do now and later?

<details><summary>What a strong answer covers</summary>

- Now: move reports to a read replica and tune the worst queries.
- Later: feed an analytics store by change data capture.
- Agree how fresh each report must be.
- Keep transactional and analytical models separate.

**Follow-up:** Finance finds the numbers differ from the live system. Why?<br>**Answer:** Replication lag and different cut-off times; show the as-of time and reconcile.

**Weak answer:** Scales the database up for month end forever.

**Study:** [Data and Integration Architecture: Data Platform and Analytics Architecture](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/01-Data-Platform-and-Analytics-Architecture.md)

</details>

### Scenario 2: Two systems, two truths

**Situation.** The CRM and the billing system hold different addresses for the same customer.

**Question.** How do you resolve this?

<details><summary>What a strong answer covers</summary>

- Name one system of record per field.
- Publish changes from it; others consume.
- Clean existing data with agreed matching rules.
- Monitor for drift and assign a data owner.

**Follow-up:** Both teams claim ownership. Now what?<br>**Answer:** Escalate with the business process: whoever creates and is accountable for the data owns it.

**Weak answer:** Builds two-way sync with last write wins.

**Study:** [Data and Integration Architecture: Integration Architecture Patterns](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/03-Integration-Architecture-Patterns.md)

</details>

### Scenario 3: The nightly file that sometimes repeats

**Situation.** A supplier sends a CSV each night. Occasionally it arrives twice, half written or with bad rows.

**Question.** Design a robust load.

<details><summary>What a strong answer covers</summary>

- Process only complete files, using a marker or size and checksum.
- Record file identity so a repeat is ignored.
- Load to staging, validate, then merge by business key.
- Quarantine bad rows and report them to the supplier.

**Follow-up:** The job dies halfway. What happens on rerun?<br>**Answer:** It resumes or restarts safely because the merge is idempotent.

**Weak answer:** Inserts straight into production tables.

**Study:** [Data and Integration Architecture: Streaming and Real Time Data Architecture](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/02-Streaming-and-Real-Time-Data-Architecture.md)

</details>

### Scenario 4: Move a data centre in nine months

**Situation.** A lease ends in nine months. There are 200 servers and little documentation.

**Question.** How do you plan it?

<details><summary>What a strong answer covers</summary>

- Discover servers and dependencies with tooling, not interviews alone.
- Choose a strategy per application: rehost, replatform, refactor, replace, retain or retire.
- Move in waves, easy and low risk first, with landing zone and network ready before them.
- Rehost most to meet the date and modernise later.

**Follow-up:** An old system has no owner and no source code. What do you do?<br>**Answer:** Check whether it is still used; isolate and rehost if needed, and record the risk and a replacement plan.

**Weak answer:** Plans to refactor everything first.

**Study:** [Migration and Platform Topics: Cloud Migration and Modernisation](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/08-Cloud-Migration-and-Modernisation.md)

</details>

### Scenario 5: Cut over a 2 TB database

**Situation.** The business allows 30 minutes of downtime to move a large SQL Server database to Azure.

**Question.** Plan the cutover.

<details><summary>What a strong answer covers</summary>

- Online migration that copies in the background and replicates changes.
- Rehearse with production-sized data and time each step.
- Stop writes, wait for lag to reach zero, switch, run smoke tests.
- Set a go or no-go time and a tested way back.

**Follow-up:** New writes reached Azure before you decided to roll back. Problem?<br>**Answer:** Yes: switching back loses them unless reverse replication or replay exists.

**Weak answer:** Takes a backup and restores it during the window.

**Study:** [Migration and Platform Topics: Cloud Migration and Modernisation](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/08-Cloud-Migration-and-Modernisation.md)

</details>

### Scenario 6: Delete my data

**Situation.** A European customer asks for erasure. Their data is in the database, logs, backups, a data lake and an event stream.

**Question.** How do you handle it?

<details><summary>What a strong answer covers</summary>

- Keep a data map so you know where personal data lives.
- Delete or anonymise in primary and derived stores; check legal retention duties.
- For immutable stores, encrypt per person and destroy the key, or expire by retention.
- Record that it was done; involve the privacy officer.

**Follow-up:** Must backups be edited?<br>**Answer:** Usually they expire by schedule with controls so restored data is erased again; confirm with legal.

**Weak answer:** Deletes one database row.

**Study:** [Migration and Platform Topics: Compliance Privacy and Data Residency](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/09-Compliance-Privacy-and-Data-Residency.md)

</details>

### Scenario 7: Factory with a bad connection

**Situation.** A plant must keep recording machine data and stopping unsafe conditions when the internet drops.

**Question.** What runs where?

<details><summary>What a strong answer covers</summary>

- Time-critical decisions at the edge.
- Buffer and forward data when the link returns.
- Central model training, fleet management and analytics in the cloud.
- Device identity, secure updates and staged rollout.

**Follow-up:** The buffer fills during a three-day outage. What is kept?<br>**Answer:** Decide in advance: safety events first, aggregate or drop high-rate samples.

**Weak answer:** Sends every safety decision to the cloud.

**Study:** [Data and Integration Architecture: Hybrid Edge and IoT Architecture](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/07-Hybrid-Edge-and-IoT-Architecture.md)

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

**Answers.** 1) Compare your question with the situation and the expected points for "Reports are killing production". 2) Study its linked document, then retry in a week.

## 17. Further reading
The study documents linked under each scenario.

## 18. Gaps identified and filled
**Also covered:** The earlier interview documents were mainly short AI questions. This document adds situation-based questions on data platforms, integration, hybrid, migration and compliance.

---
**Previous:** [Scenario questions: .NET, containers and front end](06-Scenarios-DotNET-Containers-and-Front-End.md) · **Next:** [Scenario questions: production AI, RAG, agents and MCP](08-Scenarios-Production-AI-RAG-and-Agents.md) · [Learning path](../LEARNING-PATH.md)
