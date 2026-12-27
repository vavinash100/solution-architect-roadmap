# 19 Generative AI interview questions

**Step 217 of 219** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 3 h


> Information reflects December 2026. Answers are study summaries, not model answers to memorise.

## 1. Title and learning goals
- Answer core generative AI questions clearly in 2–3 minutes each.
- Connect each answer to a real trade-off or example.
- Know which roadmap document to revise for every topic.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[LLMs: transformers, prompting and fine-tuning](../09%20AI%20Foundations%20and%20RAG/08-LLMs-Transformers-Prompting-and-Fine-Tuning.md).

## 4. Why
Interview preparation is usually organised as: introduction to generative AI, LLM fundamentals, transformer architecture, tokens and embeddings, types of LLMs, PEFT (LoRA, QLoRA), prompt engineering, scalable RAG design, multimodal AI, security, privacy, hallucinations and responsible AI. Interviewers test judgement and trade-offs, not definitions alone; this document turns these into answer frames tied to the roadmap.

## 5. What it is
**Plain language.** A revision sheet of likely questions with short, correct answers.
**Technical definition.** Question bank grouped by topic; each answer follows the frame *definition → how it works → trade-off → example*.

## 6. How it works
Answer frame:
1. **Define** in one sentence.
2. **Explain** how it works (a diagram on a whiteboard helps).
3. **Trade-offs**: when it fails or costs more.
4. **Example** from a project or realistic scenario.

![Animated diagram: 6. How it works](../images/12-19-1.svg)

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/12-19-2.svg)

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
1. What makes a model generative?
2. What are tokens and why do they matter for cost?
3. Encoder-only, decoder-only and encoder-decoder models: examples and uses?
4. What do temperature and top-p control?
5. LoRA vs QLoRA?
6. List prompt-engineering techniques.
7. What causes hallucinations and how do you reduce them?
8. How do you design RAG for scale?
9. What are multimodal models?
10. What are the main privacy and security risks of generative AI?

**Exercise.** Pick five questions you missed and write a 5-line answer each, then explain them to someone.

**Answers.** 1) It models the data distribution to create new samples (text, images, audio). 2) Subword units; input and output length drive latency and billing, and the context window limit. 3) Encoder-only (BERT) for understanding/classification; decoder-only (GPT, Llama) for generation; encoder-decoder (T5) for translation/summarisation. 4) Randomness: low temperature = more deterministic; top-p limits sampling to the most probable mass. 5) LoRA trains small adapters on a frozen model; QLoRA does so on a quantised base to save memory. 6) Clear instructions, role, few-shot examples, chain-of-thought style reasoning prompts, structured output, delimiters. 7) Models predict plausible text, not truth; reduce with RAG, citations, lower temperature, validation, 'not found' paths, human review. 8) Queue ingestion, shard/replicate the index, hybrid search, caching, autoscaled API and model tiers. 9) Models handling text, images, audio, video together. 10) Data leakage, prompt injection, training-data privacy, copyright, misuse; mitigate with controls in [AI Security](../TOPICS.md#ai-security).

## 17. Further reading
- The linked roadmap documents for each topic
- Official documentation per service (verify links in those documents)

## 18. Gaps identified and filled
**Also covered:** answer frame, links to study documents, trade-off emphasis.

---
**Previous:** [LLM, RAG, agents and AI system design: advanced interview questions](18-LLM-RAG-and-Agent-Advanced-Questions.md) · **Next:** [RAG interview questions](20-RAG-Interview-Questions.md) · [Learning path](../LEARNING-PATH.md)
