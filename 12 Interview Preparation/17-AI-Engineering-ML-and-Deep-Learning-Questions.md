# 17 AI engineering, ML and deep learning interview questions

**Step 201 of 204** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 3 h


> Information reflects December 2026. Answers are study summaries, not model answers to memorise.

## 1. Title and learning goals
- Answer core AI engineering and ML/DL questions clearly in 2–3 minutes each.
- Connect each answer to a real trade-off or example.
- Know which roadmap document to revise for every topic.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[AI and ML Foundations README](../TOPICS.md#ai-and-ml-foundations).

## 4. Why
Interview preparation is usually organised as: AI engineering foundations, Python, ML basics, deep-learning essentials, neural networks and backpropagation, transformers, RNNs. Interviewers test judgement and trade-offs, not definitions alone; this document turns these into answer frames tied to the roadmap.

## 5. What it is
**Plain language.** A revision sheet of likely questions with short, correct answers.
**Technical definition.** Question bank grouped by topic; each answer follows the frame *definition → how it works → trade-off → example*.

## 6. How it works
Answer frame:
1. **Define** in one sentence.
2. **Explain** how it works (a diagram on a whiteboard helps).
3. **Trade-offs**: when it fails or costs more.
4. **Example** from a project or realistic scenario.

![Animated diagram: 6. How it works](../images/12-17-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Q[Question] --> Def[Define] --> How[How it works] --> Trade[Trade-offs] --> Ex[Example] --> Follow[Invite follow-up]
```

</details>

## 7. Need and when to use it
Use for revision after studying the topic documents. **Do not** memorise answers; practise explaining aloud.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Practice tooling | Microsoft Learn practice assessments (verify) | AWS Skill Builder (verify) | Google Cloud Skills Boost (verify) | Mock interviews with peers |
| Hands-on labs | Azure free account / Learn sandboxes | AWS free tier | GCP free tier | Local Docker + Ollama |

Practise with Azure examples first, then state the AWS/GCP equivalent when asked.

## 9. How to use it (hands-on, Azure first)
1. Read the topic document, then answer the questions below without notes.
2. Record yourself; check you gave a trade-off.
3. Build one small demo per topic (for example a RAG app) so you can speak from experience.
4. Keep a list of questions you missed and revisit weekly.

## 10. Architecture patterns and a reference scenario
Revision loop:
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/12-17-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Study[Study topic doc] --> Ask[Answer questions aloud] --> Gap[Note gaps] --> Lab[Small lab] --> Study
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Revise the failure modes of each topic. |
| Security | Know the security controls per topic. |
| Cost Optimization | Know the cost drivers (no invented prices). |
| Operational Excellence | Know how you would monitor and operate it. |
| Performance Efficiency | Know the scaling limits and bottlenecks. |

## 12. Security, governance and cost
Do not use real company or customer data in practice answers; never share confidential details from past employers.

## 13. Common pitfalls and anti-patterns
- Reciting definitions without trade-offs.
- Naming tools without reasons.
- Claiming experience you lack.
- Ignoring security and cost.

## 14. Solution Architect decision lens
**Trade-offs:** depth vs breadth: show T-shaped skill. **Stakeholder questions:** What does the interviewer want to learn: design judgement, hands-on skill or communication? **Checklist:** [ ] frame used [ ] diagram [ ] trade-off [ ] example [ ] follow-up invited.

## 15. Glossary
- **Trade-off:** you gain one thing and give up another.
- **Frame:** one piece of data on a WebSocket.
- **Follow-up:** the next question, which goes deeper.
- **Mock interview:** a practice interview.
- **Whiteboard design:** solving a design problem live, in front of others.

## 16. Self-check questions and an exercise
1. What is AI engineering and how does it differ from data science?
2. Explain overfitting and three ways to reduce it.
3. Precision vs recall: when prefer each?
4. What is backpropagation?
5. Why do activation functions matter?
6. What is gradient descent and what are its variants?
7. Explain the transformer's self-attention in plain language.
8. RNN vs LSTM vs transformer?
9. How do you handle class imbalance?
10. How would you move a notebook model to production?

**Exercise.** Pick five questions you missed and write a 5-line answer each, then explain them to someone.

**Answers.** 1) AI engineering builds, deploys and maintains AI systems end to end (data → model → serving → monitoring); data science focuses on analysis and models. 2) Memorising training data; use more data, regularisation, dropout, early stopping, simpler models, cross-validation. 3) Recall when misses are costly (screening); precision when false alarms are costly (spam block of legitimate mail). 4) Computing gradients of the loss through layers with the chain rule to update weights. 5) They add non-linearity so networks can model complex functions. 6) Iteratively move weights against the gradient; batch, mini-batch, stochastic; optimisers like Adam. 7) Each token scores its relevance to every other token and mixes their values accordingly. 8) RNNs process sequentially and struggle with long dependencies; LSTMs use gates to keep long memory; transformers process in parallel with attention. 9) Class weights, resampling, suitable metrics (F1/PR-AUC), threshold tuning. 10) Package pipeline, test, containerise, deploy behind an API, monitor drift, retrain.

## 17. Further reading
- The linked roadmap documents for each topic
- Official documentation per service (verify links in those documents)

## 18. Gaps identified and filled
**Also covered:** answer frame, links to study documents, trade-off emphasis.

---
**Previous:** [Scenario questions: design, security, delivery and AI topics](16-Scenarios-Design-Security-Delivery-and-AI-Gaps.md) · **Next:** [LLM, RAG, agents and AI system design: advanced interview questions](18-LLM-RAG-and-Agent-Advanced-Questions.md) · [Learning path](../LEARNING-PATH.md)
