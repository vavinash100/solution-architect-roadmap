# 18 LLM, RAG, agents and AI system design: advanced interview questions

**Step 216 of 218** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 4 h


> Information reflects December 2026. Answers are study summaries, not model answers to memorise.

## 1. Title and learning goals
- Answer core advanced LLM and AI system questions clearly in 2–3 minutes each.
- Connect each answer to a real trade-off or example.
- Know which roadmap document to revise for every topic.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[RAG and Vector Databases](../TOPICS.md#rag-and-vector-databases), [Agentic AI and Frameworks](../TOPICS.md#agentic-ai-and-frameworks), [AI Systems Design](../TOPICS.md#ai-systems-design-and-guardrails).

## 4. Why
Interview preparation is usually organised as: advanced retrieval and reranking, RAG evaluation and failure analysis, fine-tuning strategies, agents and tool calling, LLM memory and context engineering, guardrails and prompt-injection defence, observability and debugging, system-design case studies, coding and scenario questions, expert mock interviews. Interviewers test judgement and trade-offs, not definitions alone; this document turns these into answer frames tied to the roadmap.

## 5. What it is
**Plain language.** A revision sheet of likely questions with short, correct answers.
**Technical definition.** Question bank grouped by topic; each answer follows the frame *definition → how it works → trade-off → example*.

## 6. How it works
Answer frame:
1. **Define** in one sentence.
2. **Explain** how it works (a diagram on a whiteboard helps).
3. **Trade-offs**: when it fails or costs more.
4. **Example** from a project or realistic scenario.

![Animated diagram: 6. How it works](../images/12-18-1.svg)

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/12-18-2.svg)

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
- **Frame:** saying what the problem is, and its limits, before you solve it.
- **Follow-up:** the next question, which goes deeper.
- **Mock interview:** a practice interview.
- **Whiteboard design:** solving a design problem live, in front of others.

## 16. Self-check questions and an exercise
1. Why add a reranker after vector search?
2. How do you evaluate a RAG system?
3. RAG, fine-tuning or prompting for a changing knowledge base?
4. What is LoRA and why use it?
5. How do agents call tools safely?
6. How do you manage long conversation memory?
7. How do you defend against prompt injection?
8. How do you debug a wrong answer in production?
9. Design a customer-support assistant for 1M users.
10. How do you control LLM cost?

**Exercise.** Pick five questions you missed and write a 5-line answer each, then explain them to someone.

**Answers.** 1) Vector search is approximate; a cross-encoder scores query-passage pairs more accurately on a short list. 2) Golden dataset; retrieval metrics (recall@K, MRR), answer metrics (groundedness, relevance, correctness), latency and cost, human review ([Advanced retrieval, evaluation and optimisation](../09%20AI%20Foundations%20and%20RAG/12-Advanced-Retrieval-Evaluation-and-Optimisation.md)). 3) RAG for knowledge that changes; fine-tune for style/behaviour; prompting first. 4) Low-rank adapters train few parameters, cutting memory and cost. 5) Narrow schemas, validation, least privilege, approval for writes, limits ([AI agents and agentic AI fundamentals](../10%20Agents%20and%20AI%20Architecture/02-AI-Agents-and-Agentic-AI-Fundamentals.md)). 6) Window plus summaries plus retrieval of long-term memory; TTL and privacy rules. 7) Treat inputs and retrieved text as untrusted, separate instructions from data, filter, restrict tools, test with red-team prompts ([OWASP LLM Top 10 and prompt injection](../09%20AI%20Foundations%20and%20RAG/20-OWASP-LLM-Top-10-and-Prompt-Injection.md)). 8) Trace the request: retrieved chunks, prompt, model output, tool calls; reproduce with the same inputs; add the case to the golden set. 9) Use requirements, estimates, gateway, orchestrator, RAG, memory, guardrails, observability, fallback and cost controls ([System design for AI apps: scaling, caching, deployment and interview guide](01-System-Design-Interview-for-AI-Apps.md)). 10) Cache, route to smaller models, shorten context, batch, set budgets and quotas.

## 17. Further reading
- The linked roadmap documents for each topic
- Official documentation per service (verify links in those documents)

## 18. Gaps identified and filled
**Also covered:** answer frame, links to study documents, trade-off emphasis.

---
**Previous:** [AI engineering, ML and deep learning interview questions](17-AI-Engineering-ML-and-Deep-Learning-Questions.md) · **Next:** [Generative AI interview questions](19-Generative-AI-Interview-Questions.md) · [Learning path](../LEARNING-PATH.md)
