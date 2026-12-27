# Scenario questions: .NET, containers and front end

**Step 190 of 204** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 2 h


> Information reflects December 2026. All 8 scenarios are realistic practice situations written for this roadmap. They are not collected from any company's interviews. Answers list what to cover; they are not the only correct answer.

## 1. Title and learning goals
- Answer 8 situation-based questions on .NET applications, data access, Kubernetes and web front ends.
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

![Animated diagram: answering a scenario question](../images/22-08-1.svg)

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
### Scenario 1: Fine in test, frozen at peak

**Situation.** An ASP.NET Core API stops responding under load while CPU stays low.

**Question.** What do you suspect and how do you confirm it?

<details><summary>What a strong answer covers</summary>

- Thread pool starvation from blocking on async code (.Result or .Wait).
- Confirm with runtime counters: growing thread pool queue and thread count.
- Make the call chain async end to end.
- Add load tests so it shows before release.

**Follow-up:** Why is CPU low?<br>**Answer:** Threads are waiting, not working.

**Weak answer:** Adds more instances without finding the block.

**Study:** [03 DotNET on Azure: ASP NET Core Application Architecture](../03%20DotNET%20on%20Azure/02-ASP-NET-Core-Application-Architecture.md)

</details>

### Scenario 2: Outbound calls fail randomly

**Situation.** An App Service calling a partner API starts failing to open connections during busy periods.

**Question.** Explain and fix.

<details><summary>What a strong answer covers</summary>

- Likely outbound port (SNAT) exhaustion from creating a new HttpClient per request.
- Reuse connections with IHttpClientFactory or a shared client.
- Add timeouts and resilience policies.
- At higher scale use a NAT gateway, or private endpoints for Azure services.

**Follow-up:** How would you have seen it earlier?<br>**Answer:** Dependency failure telemetry and the platform's connection diagnostics, with alerts.

**Weak answer:** Restarts the app on a schedule.

**Study:** [03 DotNET on Azure: Resilience Observability and Configuration on Azure](../03%20DotNET%20on%20Azure/04-Resilience-Observability-and-Configuration-on-Azure.md)

</details>

### Scenario 3: One page, 500 queries

**Situation.** An order list page takes eight seconds; the database shows hundreds of small queries per request.

**Question.** What is this and how do you fix it?

<details><summary>What a strong answer covers</summary>

- The N+1 problem, often from lazy loading inside a loop.
- Project only needed fields, or load related data in one query.
- Use no-tracking reads and paginate.
- Check the generated SQL and add the right index.

**Follow-up:** Include made it slower. Why?<br>**Answer:** Several collections in one join multiply rows; split the query or project.

**Weak answer:** Caches the slow page and leaves it.

**Study:** [03 DotNET on Azure: Data Access with EF Core and Dapper](../03%20DotNET%20on%20Azure/03-Data-Access-with-EF-Core-and-Dapper.md)

</details>

### Scenario 4: The pod keeps restarting

**Situation.** A new release on AKS is in CrashLoopBackOff.

**Question.** Show your debugging order.

<details><summary>What a strong answer covers</summary>

- Describe the pod for events and the last exit reason.
- Read the previous container's logs.
- Check configuration and secrets, image, resource limits (exit code 137 often means out of memory) and probes.
- Roll back first if users are affected.

**Follow-up:** Logs are clean but it restarts every minute. Why?<br>**Answer:** A liveness probe that is too strict or starts too early; use a startup probe.

**Weak answer:** Deletes the pod repeatedly.

**Study:** [09 Containers and Kubernetes: Kubernetes Architecture Pods and Workload Controllers](../09%20Containers%20and%20Kubernetes/02-Kubernetes-Architecture-Pods-and-Workload-Controllers.md)

</details>

### Scenario 5: Do we need Kubernetes?

**Situation.** A team of five has four web APIs and one background worker. They ask for AKS.

**Question.** What do you advise?

<details><summary>What a strong answer covers</summary>

- Ask what they need that App Service or Container Apps cannot give.
- For this size, a managed app platform usually means less to operate.
- AKS fits when they need the Kubernetes API, special scheduling or many services with a platform team.
- Keep containers so a later move stays possible.

**Follow-up:** They want it for their CVs. How do you handle that?<br>**Answer:** Acknowledge it, offer a lab, and decide production on operating cost and risk.

**Weak answer:** Says yes because it is popular.

**Study:** [01 Cloud Architecture Foundations: Compute Choices](../01%20Cloud%20Architecture%20Foundations/05-Compute-Choices.md)

</details>

### Scenario 6: Secrets in the cluster

**Situation.** Database passwords sit in Kubernetes Secrets committed to Git.

**Question.** What is the better design?

<details><summary>What a strong answer covers</summary>

- Base64 is encoding, not encryption.
- Rotate what was committed.
- Workload identity so pods need no password where the service supports it.
- Otherwise Key Vault with the secrets store driver, and RBAC on the cluster.

**Follow-up:** GitOps needs everything in Git. How?<br>**Answer:** Commit references to secrets, not their values.

**Weak answer:** Says base64 protects them.

**Study:** [09 Containers and Kubernetes: Kubernetes Services Ingress Configuration and Scaling](../09%20Containers%20and%20Kubernetes/03-Kubernetes-Services-Ingress-Configuration-and-Scaling.md)

</details>

### Scenario 7: The slow first screen

**Situation.** A React internal portal takes nine seconds to show anything on branch office connections.

**Question.** How do you improve it?

<details><summary>What a strong answer covers</summary>

- Measure first: bundle size, waterfalls, slow APIs.
- Split code by route, lazy load heavy libraries, compress and serve from a CDN.
- Fetch in parallel and show the shell early; consider server rendering if content needs it.
- Set a performance budget in the pipeline.

**Follow-up:** The bundle is small but it is still slow. Then?<br>**Answer:** Look at API latency and chains of dependent requests.

**Weak answer:** Rewrites it in another framework.

**Study:** [04 Engineering Fundamentals: React Essentials for Architects](../04%20Engineering%20Fundamentals/06-React-Essentials-for-Architects.md)

</details>

### Scenario 8: React or Angular?

**Situation.** Three teams start a long-lived enterprise product and argue over the framework.

**Question.** How do you decide?

<details><summary>What a strong answer covers</summary>

- Skills in the teams and the hiring market matter most.
- Angular gives more built-in structure; React gives more choice and needs agreed conventions.
- Decide the shared parts: design system, routing, state, testing.
- Record the decision and its reasons.

**Follow-up:** Should each team pick its own with micro front ends?<br>**Answer:** Only if independent release is a real need; it costs consistency and download size.

**Weak answer:** Answers from personal preference.

**Study:** [04 Engineering Fundamentals: Angular Essentials for Architects](../04%20Engineering%20Fundamentals/07-Angular-Essentials-for-Architects.md)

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

**Answers.** 1) Compare your question with the situation and the expected points for "Fine in test, frozen at peak". 2) Study its linked document, then retry in a week.

## 17. Further reading
The study documents linked under each scenario.

## 18. Gaps identified and filled
**Also covered:** The earlier interview documents were mainly short AI questions. This document adds situation-based questions on .NET applications, data access, Kubernetes and web front ends.

---
**Previous:** [Scenario questions: identity, security and DevSecOps](07-Scenarios-Identity-Security-and-DevSecOps.md) · **Next:** [Scenario questions: data, integration and migration](09-Scenarios-Data-Integration-and-Migration.md) · [Learning path](../LEARNING-PATH.md)
