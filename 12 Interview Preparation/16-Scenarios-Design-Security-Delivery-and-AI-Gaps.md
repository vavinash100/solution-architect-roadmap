# Scenario questions: design, security, delivery and AI topics

**Step 214 of 218** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 4 h


> Information reflects December 2026. All 19 scenarios are realistic practice situations written for this roadmap. They are not collected from any company's interviews. Answers list what to cover; they are not the only correct answer.

## 1. Title and learning goals
- Answer 19 situation-based questions on capacity and data design, API styles, cryptography and sign-in, service networking, delivery practice and agent platforms.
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

![Animated diagram: answering a scenario question](../images/12-16-1.svg)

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
### Scenario 1: Estimate before you design

**Situation.** A notification service must reach ten million users within 15 minutes.

**Question.** Do the arithmetic aloud.

<details><summary>What a strong answer covers</summary>

- That is about 11,000 sends per second on average; allow for peaks and retries.
- Estimate message size, queue throughput, provider limits and worker count.
- State assumptions and what you would measure.

**Follow-up:** What usually limits it?<br>**Answer:** The external push or email provider's rate, so queue and pace.

**Weak answer:** Chooses a technology without numbers.

**Study:** [System Design Concepts: Latency Throughput and Capacity Budgets](../01%20Start%20Here/07-Latency-Throughput-and-Capacity-Budgets.md)

</details>

### Scenario 2: I saved it but it vanished

**Situation.** A user updates a profile, reloads and sees the old value.

**Question.** Why, and what options?

<details><summary>What a strong answer covers</summary>

- The read went to a lagging replica.
- Read your own writes from the primary for a short time, or use session consistency.
- Decide which screens can be stale.

**Follow-up:** What does a network partition force you to choose?<br>**Answer:** Between answering with possibly stale data and refusing until consistency is possible.

**Weak answer:** Turns off all replicas.

**Study:** [System Design Concepts: Replication CAP and Eventual Consistency](../03%20System%20Design/08-Replication-CAP-and-Eventual-Consistency.md)

</details>

### Scenario 3: The database is at its limit

**Situation.** Writes have outgrown the largest single database server.

**Question.** Before and after sharding?

<details><summary>What a strong answer covers</summary>

- First tune queries, indexes, caching and archiving.
- Choose a shard key from access patterns; plan routing and resharding.
- Cross-shard queries and transactions become hard.

**Follow-up:** Why consistent hashing?<br>**Answer:** Adding a node moves only part of the keys.

**Weak answer:** Shards by date so all writes hit one shard.

**Study:** [System Design Concepts: Sharding Partitioning and Consistent Hashing](../03%20System%20Design/09-Sharding-Partitioning-and-Consistent-Hashing.md)

</details>

### Scenario 4: Lost update on stock

**Situation.** Two warehouse users edit the same quantity and one change disappears.

**Question.** Fix it.

<details><summary>What a strong answer covers</summary>

- Optimistic concurrency with a version column and a clear conflict message.
- Or an atomic increment or decrement instead of overwrite.
- Use pessimistic locks only for short, high-conflict work.

**Follow-up:** The app runs out of database connections at peak. Why?<br>**Answer:** Connections held too long or not returned; fix that before raising the pool.

**Weak answer:** Says the database handles it automatically.

**Study:** [System Design Concepts: Transactions and Concurrency](../03%20System%20Design/07-Transactions-and-Concurrency.md)

</details>

### Scenario 5: A producer faster than consumers

**Situation.** A queue grows all day and never drains.

**Question.** What do you do?

<details><summary>What a strong answer covers</summary>

- Measure arrival and processing rates and the age of the oldest message.
- Scale consumers if the downstream can take it, and make processing cheaper.
- Apply backpressure or rate limits to producers; define what may be dropped.

**Follow-up:** Where do poison messages go?<br>**Answer:** To a dead-letter queue after limited retries, with an alert.

**Weak answer:** Makes the queue bigger.

**Study:** [System Design Concepts: Backpressure and Rate Limiting](../03%20System%20Design/11-Backpressure-and-Rate-Limiting.md)

</details>

### Scenario 6: REST, GraphQL or gRPC?

**Situation.** You have public partners, a mobile app and chatty internal services.

**Question.** What do you use where?

<details><summary>What a strong answer covers</summary>

- REST for partners: simple and widely understood.
- GraphQL if mobile needs flexible shapes, with cost limits.
- gRPC between internal services for typed contracts and streaming.

**Follow-up:** Can a browser call gRPC directly?<br>**Answer:** Not plain gRPC; it needs gRPC-Web or a translating gateway.

**Weak answer:** Picks one for everything.

**Study:** [API Design: REST vs GraphQL vs gRPC](../04%20APIs%20Identity%20and%20Security/09-REST-vs-GraphQL-vs-gRPC.md)

</details>

### Scenario 7: Errors that help nobody

**Situation.** An API returns 200 with an error text in the body.

**Question.** What do you change?

<details><summary>What a strong answer covers</summary>

- Use status codes that match the outcome.
- A consistent error body such as problem details, with a trace ID.
- Never return stack traces; version the change so clients are not broken.

**Follow-up:** 401 or 403?<br>**Answer:** 401 when the caller is not authenticated, 403 when authenticated but not allowed.

**Weak answer:** Returns 500 for everything.

**Study:** [API Design: Status Codes and Errors](../01%20Start%20Here/11-Status-Codes-and-Errors.md)

</details>

### Scenario 8: The password table leaked

**Situation.** An old system stored passwords as unsalted fast hashes.

**Question.** What now and what design?

<details><summary>What a strong answer covers</summary>

- Treat passwords as exposed and force resets.
- Use a slow, salted password hash such as Argon2id, bcrypt or PBKDF2.
- Better still, delegate sign-in to an identity provider with multi-factor authentication.

**Follow-up:** Why not encrypt passwords?<br>**Answer:** Encryption can be reversed by whoever gets the key; you never need the original.

**Weak answer:** Switches to a faster hash.

**Study:** [Auth And Security: Hashing Encryption and Key Management](../04%20APIs%20Identity%20and%20Security/02-Hashing-Encryption-and-Key-Management.md)

</details>

### Scenario 9: Rotate the encryption key

**Situation.** Policy requires yearly key rotation on terabytes of data.

**Question.** How without re-encrypting everything?

<details><summary>What a strong answer covers</summary>

- Envelope encryption: data keys encrypt data, a key in Key Vault encrypts the data keys.
- Rotate the top key and re-wrap data keys.
- Keep old versions available until nothing uses them.

**Follow-up:** What if the key is deleted?<br>**Answer:** The data is unreadable, so enable soft delete and purge protection.

**Weak answer:** Stores the key next to the data.

**Study:** [Auth And Security: Hashing Encryption and Key Management](../04%20APIs%20Identity%20and%20Security/02-Hashing-Encryption-and-Key-Management.md)

</details>

### Scenario 10: Enterprise customer wants their login

**Situation.** A new customer requires employees to sign in with their own identity provider using SAML.

**Question.** How do you support it?

<details><summary>What a strong answer covers</summary>

- Federate through your identity platform so the application handles one protocol.
- Map their claims to your users and roles; handle joiners and leavers.
- Test certificate expiry and sign-out.

**Follow-up:** SAML or OpenID Connect for a new mobile app?<br>**Answer:** OpenID Connect with PKCE.

**Weak answer:** Builds SAML parsing by hand.

**Study:** [Auth And Security: SSO SAML OAuth2 OIDC JWT and API Keys Explained](../04%20APIs%20Identity%20and%20Security/11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md)

</details>

### Scenario 11: Do we need a service mesh?

**Situation.** Thirty services need encrypted service-to-service traffic and better visibility.

**Question.** What do you weigh?

<details><summary>What a strong answer covers</summary>

- A mesh gives mutual TLS, traffic control and telemetry without code changes.
- It adds resources, latency and operational skill.
- Check whether the platform already offers enough.

**Follow-up:** How do services find each other without it?<br>**Answer:** Platform DNS and service objects, or a registry.

**Weak answer:** Installs it because large companies do.

**Study:** [Microservices: Service Mesh](../07%20Containers%20Delivery%20and%20DevSecOps/06-Service-Mesh.md)

</details>

### Scenario 12: Tests pass, production fails

**Situation.** Coverage is high but releases still break integrations.

**Question.** What is wrong with the strategy?

<details><summary>What a strong answer covers</summary>

- Mocks may not match the real contracts.
- Add contract tests and a few integration tests with real dependencies.
- Keep end-to-end tests few and reliable; learn from each escaped defect.

**Follow-up:** What does DAST add to SAST?<br>**Answer:** It tests the running application and finds configuration and runtime problems.

**Weak answer:** Raises the coverage target.

**Study:** [DevSecOps: Testing Strategy](../07%20Containers%20Delivery%20and%20DevSecOps/10-Testing-Strategy.md)

</details>

### Scenario 13: Security found at the end

**Situation.** A penetration test a week before launch finds design flaws.

**Question.** How do you change the lifecycle?

<details><summary>What a strong answer covers</summary>

- Threat model during design.
- Security requirements, automated checks in pull requests and pipeline.
- Named owner and risk acceptance with dates.

**Follow-up:** What is the role of NIST SSDF?<br>**Answer:** A list of secure development practices to check your process against.

**Weak answer:** Schedules the test two weeks earlier only.

**Study:** [DevSecOps: Secure SDLC and NIST SSDF](../07%20Containers%20Delivery%20and%20DevSecOps/17-Secure-SDLC-and-NIST-SSDF.md)

</details>

### Scenario 14: Trusted because it is inside

**Situation.** An attacker who got one laptop moved freely across the network.

**Question.** What would zero trust change?

<details><summary>What a strong answer covers</summary>

- Verify identity and device for every access.
- Least privilege, segmentation and private access to services.
- Log and detect; assume breach.

**Follow-up:** Is it a product you buy?<br>**Answer:** No. It is a set of principles applied step by step.

**Weak answer:** Buys a stronger firewall only.

**Study:** [Data and Integration Architecture: Zero Trust Security Architecture](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/07-Zero-Trust-Security-Architecture.md)

</details>

### Scenario 15: Every team builds its own pipeline

**Situation.** Twelve teams have twelve ways to deploy and audits take weeks.

**Question.** What do you introduce?

<details><summary>What a strong answer covers</summary>

- A small platform team offering templates as a paved path.
- Self-service with guardrails built in.
- Treat it as a product: ask users and measure adoption and lead time.

**Follow-up:** Should it be mandatory?<br>**Answer:** Make the standard way the easiest; require only what compliance needs.

**Weak answer:** Writes a policy document.

**Study:** [Data and Integration Architecture: Platform Engineering and Internal Developer Platforms](../07%20Containers%20Delivery%20and%20DevSecOps/18-Platform-Engineering-and-Internal-Developer-Platforms.md)

</details>

### Scenario 16: A poisoned dataset

**Situation.** A fraud model starts approving a specific pattern after retraining.

**Question.** How do you investigate and protect?

<details><summary>What a strong answer covers</summary>

- Roll back to the previous model.
- Trace data lineage and recent changes to training data.
- Validate data, control who can write it and test for known attack patterns before release.

**Follow-up:** What about a downloaded open model?<br>**Answer:** Verify the source, pin a version and prefer safe file formats.

**Weak answer:** Retrains on the same data.

**Study:** [AI Security: Data Poisoning and Model Supply Chain](../09%20AI%20Foundations%20and%20RAG/18-Data-Poisoning-and-Model-Supply-Chain.md)

</details>

### Scenario 17: One agent or several?

**Situation.** A team proposes five agents to answer support tickets.

**Question.** How do you judge it?

<details><summary>What a strong answer covers</summary>

- Start with one agent or a fixed workflow and measure.
- Split only for distinct tools, permissions or expertise.
- Count the cost: more calls, latency and harder debugging.

**Follow-up:** How do you stop agents arguing forever?<br>**Answer:** A coordinator with step limits and a clear finishing condition.

**Weak answer:** Says more agents are smarter.

**Study:** [Agentic AI and Frameworks: Multi Agent Systems](../10%20Agents%20and%20AI%20Architecture/05-Multi-Agent-Systems.md)

</details>

### Scenario 18: Which agent framework?

**Situation.** A .NET team must add tool calling and approvals to an existing app.

**Question.** What do you consider?

<details><summary>What a strong answer covers</summary>

- Microsoft Agent Framework or Semantic Kernel fit .NET; LangGraph is common in Python.
- Need for saved state, human approval and tracing.
- Keep business logic behind your own interfaces so it can be swapped.

**Follow-up:** Would you use a managed service instead?<br>**Answer:** Possibly Microsoft Foundry, weighing control against less to operate.

**Weak answer:** Chooses by popularity.

**Study:** [Agentic AI and Frameworks: Semantic Kernel and Microsoft Agent Framework](../10%20Agents%20and%20AI%20Architecture/08-Semantic-Kernel-and-Microsoft-Agent-Framework.md)

</details>

### Scenario 19: From notebook to product

**Situation.** A data scientist's prototype must become a supported AI feature in three months.

**Question.** Lay out the lifecycle.

<details><summary>What a strong answer covers</summary>

- Define the task, success measures and risks.
- Build evaluation data, version prompts and models, add pipeline and monitoring.
- Stage the release with feedback and an owner after launch.

**Follow-up:** What is different from normal software?<br>**Answer:** Output varies and quality can change without a code change, so evaluate continuously.

**Weak answer:** Wraps the notebook in an API.

**Study:** [AI Solution Architecture: AI Development Lifecycle AIDLC](../10%20Agents%20and%20AI%20Architecture/28-AI-Development-Lifecycle-AIDLC.md)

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

**Answers.** 1) Compare your question with the situation and the expected points for "Estimate before you design". 2) Study its linked document, then retry in a week.

## 17. Further reading
The study documents linked under each scenario.

## 18. Gaps identified and filled
**Also covered:** The earlier interview documents were mainly short AI questions. This document adds situation-based questions on capacity and data design, API styles, cryptography and sign-in, service networking, delivery practice and agent platforms.

---
**Previous:** [Scenario questions: platform, data and engineering fundamentals](15-Scenarios-Platform-Data-and-Engineering-Fundamentals.md) · **Next:** [AI engineering, ML and deep learning interview questions](17-AI-Engineering-ML-and-Deep-Learning-Questions.md) · [Learning path](../LEARNING-PATH.md)
