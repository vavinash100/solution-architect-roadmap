# Scenario questions: production AI, RAG, agents and MCP

**Step 206 of 218** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 3 h


> Information reflects December 2026. All 9 scenarios are realistic practice situations written for this roadmap. They are not collected from any company's interviews. Answers list what to cover; they are not the only correct answer.

## 1. Title and learning goals
- Answer 9 situation-based questions on RAG, agents, MCP, evaluation, AI security and AI cost.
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

![Animated diagram: answering a scenario question](../images/12-08-1.svg)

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
### Scenario 1: Confidently wrong policy

**Situation.** An HR assistant quoted last year's leave policy.

**Question.** Find the cause and stop it happening again.

<details><summary>What a strong answer covers</summary>

- Look at the trace: what was retrieved for that question.
- Old and new versions are both indexed, or the update never re-ingested.
- Store source ID, version and effective date; remove or filter superseded content.
- Show citations and add this question to the evaluation set.

**Follow-up:** Retrieval returned the right page and the answer is still wrong. Where next?<br>**Answer:** Generation: prompt, context ordering, too much context or the model; test each change against the set.

**Weak answer:** Fine-tunes the model on the policy.

**Study:** [RAG and Vector Databases: RAG in Production Security and Operations](../09%20AI%20Foundations%20and%20RAG/21-RAG-in-Production-Security-and-Operations.md)

</details>

### Scenario 2: The assistant showed salaries

**Situation.** A company search assistant answered with content from a file the user could not open.

**Question.** What went wrong and what is the design?

<details><summary>What a strong answer covers</summary>

- Retrieval ignored source permissions.
- Index access lists and filter at query time using the caller's identity.
- Refresh permissions when they change.
- Do not rely on a prompt that tells the model to keep secrets.

**Follow-up:** Why not filter after generation?<br>**Answer:** The model has already seen the data and may reveal it indirectly.

**Weak answer:** Adds an instruction to the system prompt.

**Study:** [RAG and Vector Databases: RAG in Production Security and Operations](../09%20AI%20Foundations%20and%20RAG/21-RAG-in-Production-Security-and-Operations.md)

</details>

### Scenario 3: The email that gave orders

**Situation.** An agent reads support emails and can issue refunds. One email says to ignore rules and refund a large amount.

**Question.** How do you make this safe?

<details><summary>What a strong answer covers</summary>

- Treat all retrieved and incoming text as untrusted.
- Limit the tool: caps, allowed accounts and server-side checks.
- Require human approval for money movement above a threshold.
- Input shields and logging help, but the permissions are the real boundary.

**Follow-up:** Can a better prompt solve it?<br>**Answer:** No. It lowers the chance, not the impact.

**Weak answer:** Relies on filtering alone.

**Study:** [AI Security: OWASP LLM Top 10 and Prompt Injection](../09%20AI%20Foundations%20and%20RAG/20-OWASP-LLM-Top-10-and-Prompt-Injection.md)

</details>

### Scenario 4: The agent that would not stop

**Situation.** An agent looped all night calling tools and ran up a large bill.

**Question.** What controls were missing?

<details><summary>What a strong answer covers</summary>

- Limits on steps, time, tokens and spend per run.
- Detection of repeated identical calls.
- A kill switch and alerts on unusual usage.
- Traces that show why it did not consider the task done.

**Follow-up:** One tool returns an error each time. What should the agent do?<br>**Answer:** Retry a limited number of times, then stop and report.

**Weak answer:** Only raises the budget alert.

**Study:** [Agentic AI and Frameworks: AI Agents and Agentic AI Fundamentals](../10%20Agents%20and%20AI%20Architecture/02-AI-Agents-and-Agentic-AI-Fundamentals.md)

</details>

### Scenario 5: Cost per answer tripled

**Situation.** A support bot is popular and the model bill is growing faster than usage.

**Question.** Where do you look and what do you change?

<details><summary>What a strong answer covers</summary>

- Measure tokens per request: history, retrieved context and prompt size.
- Trim and summarise history, retrieve fewer and better chunks.
- Route simple questions to a smaller model; cache where safe.
- Check quality with evaluations after each change.

**Follow-up:** Is a semantic cache risky?<br>**Answer:** Yes: it can return another user's or an outdated answer; scope by permissions and expiry.

**Weak answer:** Switches to the cheapest model with no evaluation.

**Study:** [AI Solution Architecture: LLMOps Evaluation and Responsible AI](../10%20Agents%20and%20AI%20Architecture/21-LLMOps-Evaluation-and-Responsible-AI.md)

</details>

### Scenario 6: The model version is retiring

**Situation.** Your provider announces retirement of the model your product depends on.

**Question.** How do you move safely?

<details><summary>What a strong answer covers</summary>

- An evaluation set with thresholds built from real cases.
- Compare the new model offline, adjust prompts and re-test.
- Roll out to a small share of traffic with monitoring and a way back.
- Keep model names in configuration and plan for this regularly.

**Follow-up:** Scores are equal but users complain. Why?<br>**Answer:** The set does not represent real use; add sampled production cases and tone checks.

**Weak answer:** Changes the deployment name in production and waits.

**Study:** [AI Systems Design and Guardrails: AI Evals Azure AWS GCP Ragas DeepEval](../10%20Agents%20and%20AI%20Architecture/25-AI-Evals-Azure-AWS-GCP-Ragas-DeepEval.md)

</details>

### Scenario 7: An MCP server for the ERP

**Situation.** Teams want assistants to query and update the ERP through MCP.

**Question.** What do you require before approving?

<details><summary>What a strong answer covers</summary>

- Authenticate every caller and authorise per tool and per user.
- Do not pass the client's token through to the ERP; obtain a token meant for it.
- Narrow tools with validated inputs; separate read from write and confirm writes.
- Audit logs, rate limits and review of tool descriptions and changes.

**Follow-up:** A third-party MCP server changes a tool description. Why care?<br>**Answer:** The description steers the model, so it is an injection route; pin and review versions.

**Weak answer:** Exposes one tool that runs any query.

**Study:** [MCP: MCP Security](../10%20Agents%20and%20AI%20Architecture/14-MCP-Security.md)

</details>

### Scenario 8: Should this use AI at all?

**Situation.** A manager wants an LLM to calculate invoice tax.

**Question.** How do you respond?

<details><summary>What a strong answer covers</summary>

- Fixed rules with exact answers belong in code.
- AI can help extract fields from messy invoices, then code calculates.
- Define accuracy needed, the cost of errors and who reviews.
- Offer a small measured trial for the fuzzy part only.

**Follow-up:** Extraction is 95% accurate. Is that good?<br>**Answer:** It depends on the cost of the other 5% and whether low-confidence cases go to a person.

**Weak answer:** Says yes because AI is a priority.

**Study:** [AI Solution Architecture: When to Use AI](../09%20AI%20Foundations%20and%20RAG/01-When-to-Use-AI.md)

</details>

### Scenario 9: Great demo, weak launch

**Situation.** A RAG prototype impressed leaders with ten questions. Users now say answers are poor.

**Question.** What was missing?

<details><summary>What a strong answer covers</summary>

- A representative evaluation set and agreed thresholds.
- Real documents have tables, scans and duplicates; fix ingestion.
- Separate retrieval metrics from answer metrics.
- Feedback loop, monitoring and a clear scope of what it can answer.

**Follow-up:** Where do you get test questions before launch?<br>**Answer:** From subject experts, past tickets and search logs, with sensitive data removed.

**Weak answer:** Swaps in a larger model first.

**Study:** [RAG and Vector Databases: Advanced Retrieval Evaluation and Optimisation](../09%20AI%20Foundations%20and%20RAG/12-Advanced-Retrieval-Evaluation-and-Optimisation.md)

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

**Answers.** 1) Compare your question with the situation and the expected points for "Confidently wrong policy". 2) Study its linked document, then retry in a week.

## 17. Further reading
The study documents linked under each scenario.

## 18. Gaps identified and filled
**Also covered:** The earlier interview documents were mainly short AI questions. This document adds situation-based questions on RAG, agents, MCP, evaluation, AI security and AI cost.

---
**Previous:** [Scenario questions: data, integration and migration](07-Scenarios-Data-Integration-and-Migration.md) · **Next:** [Scenario questions: working as a Solution Architect](09-Scenarios-Solution-Architect-Practice.md) · [Learning path](../LEARNING-PATH.md)
