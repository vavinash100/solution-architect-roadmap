# 02 Solution Architect interview preparation

**Step 186 of 204** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 3 h


> Information reflects December 2026. Not legal, financial or career advice; verify exam codes and framework versions.

## 1. Title and learning goals
- Answer scenario, behavioural and design questions as an architect.
- Structure a 45-minute architecture design interview.
- Explain trade-offs in business language.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Capstone case studies: three architecture packs](../11%20Architect%20Practice%20and%20Capstones/09-Capstone-Case-Studies.md); [System design for AI apps: scaling, caching, deployment and interview guide](01-System-Design-Interview-for-AI-Apps.md).

## 4. Why
Architect interviews test judgement, communication and breadth. Preparation using the same structure as real engagements helps.

## 5. What it is
**Plain language.** Practice for explaining designs, justifying choices and handling challenges.
**Technical definition.** Three types: system design (whiteboard), scenario/trade-off questions, behavioural (STAR: situation, task, action, result).

**What are they really testing?** Not whether you know the name of every service. They ask themselves: "Would I let this person talk to our customer? Do they ask before they answer? Do they see what can go wrong? Can they change their mind?"

## 6. How it works
45-minute design structure:
![Animated diagram: 6. How it works](../images/12-02-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[5 min clarify] --> E[5 min estimate] --> H[10 min high-level design] --> D[15 min deep dives] --> R[5 min risks + security + cost] --> T[5 min trade-offs + questions]
```

</details>
Questions to practise:
1. Why PaaS over IaaS for this workload?
2. How would you achieve 99.95% availability and what would it cost to reach 99.99%?
3. Monolith or microservices for a 5-person team?
4. How do you secure service-to-service calls?
5. Describe a design decision you reversed and why.
6. How do you handle a stakeholder demanding a technology you think wrong?
7. How do you decide build vs buy?
8. How would you migrate a critical system with minimal downtime?

### Walk through it: one question, a weak and a strong answer
**"Monolith or microservices for a team of five?"**

**Weak:** "Microservices, because they scale better and are modern."

**Strong:** "I would start with **one application** with clear modules. Five people cannot run ten services well: each needs a pipeline, monitoring and someone on call. I would change my mind if one part needed very different scaling, or if we grew to three teams. To keep that way open, I would separate the modules and give each its own tables from the start. **What do you know about growth?**"

**What makes it strong?** A decision, a reason that fits *this* team, a condition under which it would be wrong, a preparation for that case, and a question back. You can use this pattern for almost any question.

**A story with STAR,** for "Tell me about a mistake":
- **Situation:** We moved a shop to the cloud, and I was responsible for the plan.
- **Task:** The change had to happen in one night.
- **Action:** I had tested the way there, but not the way **back**. At 3 a.m. we had to go back, and it took five hours.
- **Result:** The shop opened two hours late. Since then, I practise the way back twice before each change, and I write down the time at which we stop trying.

The last sentence is the important one: what do you do differently **today**?

## 7. Need and when to use it
Use two to four weeks before interviews; repeat weekly. **Avoid** memorised answers.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Mock practice | Peers, mentors | Peers | Peers | Interview platforms (verify) |
| Reference material | Azure Architecture Center | AWS Architecture Center | Cloud Architecture Center | System design books |
| Self-review | Record and review | same | same | same |

Use Azure services in answers but state the AWS/GCP equivalent when relevant.

## 9. How to use it (hands-on, Azure first)
1. Prepare a 2-minute project story in STAR form for three projects.
2. Do one timed design (use case A/B/C) per week.
3. For each answer state: assumptions, alternatives, decision, trade-off, risk, how you would validate.
4. Prepare questions to ask the interviewer: team structure, decision process, success measures.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/12-02-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Q[Question] --> A1[Clarify] --> A2[Options] --> A3[Decide + justify] --> A4[Risks + validation] --> A5[Business impact]
```

</details>

### Worked failure walkthrough: the right technology and the wrong conversation
1. **What happened.** The interviewer plays a manager: "I want Kubernetes. A friend told me that it is the best." The candidate explains for five minutes why this is wrong. Every fact was correct.
2. **The result:** no job. The note said: "Would argue with the customer."
3. **A better way.** "What did your friend like about it?" It turns out that he is afraid of being tied to one provider. "That is a fair point. Containers give you that, and we can run them on a service that needs less work. If we outgrow it, we can move to Kubernetes. Shall I show you both with cost?"
4. **What changed?** The same technical opinion. But first a question, then the reason *behind* the wish, and then a way that respects it.
5. **Practise it** with a friend who plays a difficult customer. This cannot be learned by reading.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Mention failure modes and recovery. |
| Security | Mention security by default. |
| Cost Optimization | Mention cost drivers. |
| Operational Excellence | Mention how you would operate it. |
| Performance Efficiency | Mention performance targets. |

## 12. Security, governance and cost
Do not disclose confidential details from current or past employers.

## 13. Common pitfalls and anti-patterns
- Naming services without reasons.
- No numbers.
- Ignoring people and process issues.
- Arguing instead of exploring stakeholder concerns.

## 14. Solution Architect decision lens
**Trade-offs:** depth vs breadth; confidence vs humility. **Stakeholder questions:** What does this role decide? How are architects measured here? **Checklist:** [ ] story bank [ ] design framework [ ] trade-off phrasing [ ] questions for them.

## 15. Glossary
- **STAR:** situation, task, action and result: a way to tell a story in an interview.
- **Whiteboard design:** solving a design problem live, in front of others.
- **Trade-off:** you gain one thing and give up another.
- **Assumption:** something you treat as true but have not confirmed.
- **Build vs buy:** making it yourself or using a product.
- **Availability target:** the share of time that the service must work.

## 16. Self-check questions and an exercise
1. How do you phrase a trade-off to an executive?
2. What does 99.95% availability permit in downtime per month?
3. How answer 'why not Kubernetes'?

**Exercise.** Record yourself answering question 2 in three minutes.

**Answers.** 1) Lead with the outcome and risk: 'Option A is faster but costs more to operate; we recommend B because...'. 2) About 0.05% of ~43,200 minutes ≈ 21.6 minutes per 30-day month. 3) Team size, need for Kubernetes APIs, operations burden; Container Apps meets requirements with less effort. Exercise: include dependencies' composite SLA and redundancy cost.

## 17. Further reading
- The roadmap documents; Azure Architecture Center
- 'Designing Data-Intensive Applications' (book)

- [Azure Architecture Center: reference architectures](https://learn.microsoft.com/azure/architecture/browse/) (Microsoft Learn): choose one, cover the text, and explain the picture aloud.

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [System design for AI apps: scaling, caching, deployment and interview guide](01-System-Design-Interview-for-AI-Apps.md) · **Next:** [Scenario questions: cloud and Azure architecture](03-Scenarios-Cloud-and-Azure-Architecture.md) · [Learning path](../LEARNING-PATH.md)
