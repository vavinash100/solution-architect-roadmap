# 20 RAG interview questions

**Step 204 of 204** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 2 h


> Information reflects December 2026. Answers are study summaries, not model answers to memorise.

## 1. Title and learning goals
- Answer core RAG questions clearly in 2–3 minutes each.
- Connect each answer to a real trade-off or example.
- Know which roadmap document to revise for every topic.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[RAG and Vector Databases](../TOPICS.md#rag-and-vector-databases).

## 4. Why
Interview preparation is usually organised as: RAG introduction and architecture, document ingestion, chunking, embeddings, vector databases, retrieval, prompt design, evaluation, security, privacy, guardrails, monitoring. Interviewers test judgement and trade-offs, not definitions alone; this document turns these into answer frames tied to the roadmap.

## 5. What it is
**Plain language.** A revision sheet of likely questions with short, correct answers.
**Technical definition.** Question bank grouped by topic; each answer follows the frame *definition → how it works → trade-off → example*.

## 6. How it works
Answer frame:
1. **Define** in one sentence.
2. **Explain** how it works (a diagram on a whiteboard helps).
3. **Trade-offs**: when it fails or costs more.
4. **Example** from a project or realistic scenario.

![Animated diagram: 6. How it works](../images/12-20-1.svg)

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/12-20-2.svg)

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
1. What is RAG and why use it?
2. How do you choose chunk size?
3. Why use the same embedding model for documents and queries?
4. Dense vs sparse vs hybrid retrieval?
5. How do you reduce hallucinations in RAG?
6. How do you secure a RAG system?
7. How do you handle document updates and deletions?
8. What metrics evaluate RAG?
9. Why might retrieval return irrelevant chunks?
10. When would you not use RAG?

**Exercise.** Pick five questions you missed and write a 5-line answer each, then explain them to someone.

**Answers.** 1) Retrieve external knowledge and give it to the model to ground answers; fresher, private, citable. 2) Test sizes against recall on your questions; respect structure; use overlap. 3) Vectors from different models are not comparable. 4) Dense captures meaning, sparse (BM25) exact terms, hybrid combines. 5) Better retrieval, rerank, citations, instruct to say 'not found', validate output. 6) ACL filtering, injection defences, PII controls, private networking, logging ([RAG in production: security and operations](../09%20AI%20Foundations%20and%20RAG/21-RAG-in-Production-Security-and-Operations.md)). 7) Re-ingest changed documents, delete vectors by source ID, version the index. 8) recall@K, MRR, groundedness, answer relevance, latency, cost. 9) Poor chunking, wrong embedding model, ambiguous query, missing hybrid or filters. 10) Exact structured lookups, tiny corpora that fit in context, tasks needing no external knowledge.

## 17. Further reading
- The linked roadmap documents for each topic
- Official documentation per service (verify links in those documents)

## 18. Gaps identified and filled
**Also covered:** answer frame, links to study documents, trade-off emphasis.

---
**Stage 12 checkpoint.** Do two timed mock interviews: one design, one behavioural.

**Previous:** [Generative AI interview questions](19-Generative-AI-Interview-Questions.md) · [Learning path](../LEARNING-PATH.md)
