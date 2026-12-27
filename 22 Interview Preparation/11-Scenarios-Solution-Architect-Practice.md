# Scenario questions: working as a Solution Architect

**Step 193 of 204** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 2 h


> Information reflects December 2026. All 7 scenarios are realistic practice situations written for this roadmap. They are not collected from any company's interviews. Answers list what to cover; they are not the only correct answer.

## 1. Title and learning goals
- Answer 7 situation-based questions on stakeholders, estimation, trade-offs, governance and behavioural questions.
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

![Animated diagram: answering a scenario question](../images/22-11-1.svg)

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
### Scenario 1: The impossible three

**Situation.** A client wants it cheaper, faster and with five more features by the same date.

**Question.** How do you handle the meeting?

<details><summary>What a strong answer covers</summary>

- Find the goal behind the date.
- Show options with scope, cost and risk for each.
- Propose a first release that meets the goal.
- Write down the decision and who made it.

**Follow-up:** They say a competitor promised all of it. Then?<br>**Answer:** Ask to compare assumptions; do not match a promise you cannot keep.

**Weak answer:** Says yes and hopes.

**Study:** [21 Solution Architect Practice: RFP Proposal and Client Engagement](../21%20Solution%20Architect%20Practice/04-RFP-Proposal-and-Client-Engagement.md)

</details>

### Scenario 2: Estimate with no requirements

**Situation.** A sales lead needs a number for a proposal tomorrow.

**Question.** What do you give them?

<details><summary>What a strong answer covers</summary>

- A range, not a single figure.
- Written assumptions and exclusions.
- Comparable past work and the main cost drivers.
- A short paid discovery to narrow it.

**Follow-up:** They remove the range and send one number. What do you do?<br>**Answer:** Raise it in writing with the risk before it goes out.

**Weak answer:** Invents a precise figure.

**Study:** [21 Solution Architect Practice: Business Case TCO and Estimation](../21%20Solution%20Architect%20Practice/03-Business-Case-TCO-and-Estimation.md)

</details>

### Scenario 3: The team rejects your design

**Situation.** Senior developers say your architecture is over-engineered.

**Question.** What do you do?

<details><summary>What a strong answer covers</summary>

- Ask for specifics and listen.
- Test each complex part against a real requirement.
- Prototype the disputed part and compare.
- Change your mind openly if they are right, and record the decision.

**Follow-up:** They are wrong on a security point. Then?<br>**Answer:** Explain the risk with a concrete scenario; escalate only if it remains unaccepted.

**Weak answer:** Uses the title to overrule.

**Study:** [21 Solution Architect Practice: Solution Architect Role and Enterprise Architecture](../21%20Solution%20Architect%20Practice/01-Solution-Architect-Role-and-Enterprise-Architecture.md)

</details>

### Scenario 4: Debt versus features

**Situation.** The product owner will not fund refactoring; incidents are rising.

**Question.** How do you make the case?

<details><summary>What a strong answer covers</summary>

- Put it in business terms: incident hours, delayed releases, lost sales.
- Pick the few areas causing most pain.
- Attach improvements to feature work.
- Set a measure and report it.

**Follow-up:** They still say no. Then?<br>**Answer:** Record the accepted risk with an owner and a review date.

**Weak answer:** Says the code is messy and needs a rewrite.

**Study:** [21 Solution Architect Practice: Architecture Governance and Technical Debt](../21%20Solution%20Architect%20Practice/06-Architecture-Governance-and-Technical-Debt.md)

</details>

### Scenario 5: Explain it to the board

**Situation.** The board asks why a disaster recovery plan needs more money.

**Question.** Explain in two minutes.

<details><summary>What a strong answer covers</summary>

- Start with what stops if the region fails and for how long.
- Compare two or three options by recovery time, data loss and cost.
- Recommend one and say what risk remains.
- Avoid product names unless asked.

**Follow-up:** Which option would you not offer?<br>**Answer:** One you cannot test or operate.

**Weak answer:** Gives a tour of the diagram.

**Study:** [01 Cloud Architecture Foundations: Architecture Documentation and Stakeholder Skills](../01%20Cloud%20Architecture%20Foundations/12-Architecture-Documentation-and-Stakeholder-Skills.md)

</details>

### Scenario 6: Tell me about a mistake

**Situation.** The interviewer asks for a design decision of yours that went wrong.

**Question.** How do you answer well?

<details><summary>What a strong answer covers</summary>

- Situation and your role, briefly.
- The decision and why it seemed right.
- What happened, what you did, and the measured result.
- What you do differently now.

**Follow-up:** What if your example was a team decision?<br>**Answer:** Say what your part was, without blaming others.

**Weak answer:** Claims to have no mistakes.

**Study:** [15 Solution Architect Practice: Solution Architect Interview Preparation](../21%20Solution%20Architect%20Practice/15-Solution-Architect-Interview-Preparation.md)

</details>

### Scenario 7: Build or buy

**Situation.** A business unit wants to build its own ticketing system.

**Question.** How do you decide?

<details><summary>What a strong answer covers</summary>

- Is it a source of competitive advantage?
- Compare total cost over several years, including people.
- Check fit, integration, data export and exit.
- Trial the shortlisted product with real cases.

**Follow-up:** The product covers 80%. What about the rest?<br>**Answer:** Change the process, extend at supported points, or accept; avoid forking the core.

**Weak answer:** Compares licence price with developer salaries only.

**Study:** [21 Solution Architect Practice: Business Case TCO and Estimation](../21%20Solution%20Architect%20Practice/03-Business-Case-TCO-and-Estimation.md)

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

**Answers.** 1) Compare your question with the situation and the expected points for "The impossible three". 2) Study its linked document, then retry in a week.

## 17. Further reading
The study documents linked under each scenario.

## 18. Gaps identified and filled
**Also covered:** The earlier interview documents were mainly short AI questions. This document adds situation-based questions on stakeholders, estimation, trade-offs, governance and behavioural questions.

---
**Previous:** [Scenario questions: production AI, RAG, agents and MCP](10-Scenarios-Production-AI-RAG-and-Agents.md) · **Next:** [Scenario questions: SOLID, design patterns and architectural patterns](12-Scenarios-SOLID-Design-and-Architecture-Patterns.md) · [Learning path](../LEARNING-PATH.md)
