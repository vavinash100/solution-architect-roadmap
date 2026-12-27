# 01 System design for AI apps: scaling, caching, deployment and interview guide

**Step 185 of 204** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 4 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Apply a repeatable interview framework to AI system design questions.
- Scale and cache LLM workloads; deploy models.
- Work through case studies (chatbot, document Q&A, agent).

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Components](../10%20Agents%20and%20AI%20Architecture/21-LLM-and-Agentic-System-Components.md); [requirements](../01%20Start%20Here/06-Requirements-and-Trade-offs.md).

## 4. Why
The 20-section notes include LLM app architecture, prompt/chunking/vector DB design, model deployment and scaling, agents, tool calling, observability, cost, and an interview guide. Real architect interviews and RFP reviews use the same structure.

## 5. What it is
**Plain language.** A step-by-step way to answer 'design an AI product' without missing parts.
**Technical definition.** Framework: clarify requirements → estimate load and tokens → draw the high-level design → deep-dive risky parts → address scale, reliability, security, cost → state trade-offs.

## 6. How it works
1. Clarify: users, use case, accuracy, latency, data sensitivity, budget.
2. Estimate: requests/s, tokens per request (input + output), storage for vectors, GPU or API limits.
3. Draw components ([LLM and agentic system components deep dive](../10%20Agents%20and%20AI%20Architecture/21-LLM-and-Agentic-System-Components.md)).
4. Deep dive: retrieval quality, caching, concurrency, streaming, tool safety.
5. Scale: horizontal API tier, queue long jobs, batch embeddings, autoscale model endpoints, regional deployments.
6. Operate: observability, evaluation, rollout, cost controls.
7. Trade-offs: quality vs latency vs cost.

![Animated diagram: 6. How it works](../images/12-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Req[Requirements] --> Est[Estimate load + tokens] --> HLD[High-level design] --> Deep[Deep dives] --> Scale[Scale + reliability] --> Sec[Security + cost] --> Trade[Trade-offs]
```

</details>

### Walk through it: "Design an assistant for 10,000 employees"
**Ask first (3 minutes).** What should it know? Internal documents, about 1 million pages. May everyone see everything? No. How fast? First words within 2 seconds. What if it is wrong? Annoying, not dangerous.

**Calculate aloud (4 minutes).** Interviewers want to see the way, not a perfect number.

| Step | Calculation | Result |
|---|---|---|
| Questions a day | 10,000 people × 5 | 50,000 |
| Average | 50,000 / (8 hours × 3,600) | about 1.7 per second |
| Peak | five times the average | about 9 per second |
| Text per question | 3,000 tokens in, 300 out | |
| Input at the peak | 9 × 3,000 × 60 | about 1.6 million tokens a minute |
| Running at the same time | 9 per second × 6 seconds each | about 54 |

**Say what follows from it.** "1.6 million tokens a minute is above many standard limits. So I need reserved capacity or several deployments, and I will reduce the text: better search, four pieces instead of ten. My web servers are not the problem with 9 requests a second. **The model is the bottleneck.**"

This one sentence shows that you understand AI systems.

**Then draw** the main parts, choose **two** difficult points yourself, for example "rights in the search" and "how do we know that answers are right?", and go deep there.

**Finish with** cost, monitoring, and what you would build first with three people and six weeks.

## 7. Need and when to use it
Use for interviews, design reviews and RFP responses. **Avoid** jumping to tools before requirements.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Autoscaling inference | Container Apps/AKS KEDA, managed endpoints | SageMaker autoscaling, EKS | Vertex AI autoscaling, GKE | KServe, Ray Serve |
| Queues for long jobs | Service Bus, Storage Queues | SQS | Pub/Sub, Cloud Tasks | Kafka, RabbitMQ |
| Caching | Azure Managed Redis, CDN | ElastiCache, CloudFront | Memorystore, Cloud CDN | Redis, Varnish |

In interviews name one concrete service per box but say what you would swap.

## 9. How to use it (hands-on, Azure first)
Case study practice (use a timer, 45 minutes each):
1. Customer-support chatbot with company knowledge (RAG).
2. Document Q&A for 1M PDFs with per-user permissions.
3. Coding assistant agent with sandboxed execution.
For each: write requirements, a token/cost estimate (variables only, no prices), diagram, three failure modes, two trade-offs.

## 10. Architecture patterns and a reference scenario
Document Q&A at scale:
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/12-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Up[Upload] --> Q[Queue] --> Wk[Workers: parse, chunk, embed] --> VDB[(Sharded vector index)]
    User --> API --> Auth[ACL filter] --> VDB --> Rerank --> LLM --> User
```

</details>
Bottlenecks: embedding throughput, index size, LLM concurrency limits.

### Worked failure walkthrough: an interview that went wrong
1. **Minute 1.** The candidate starts to draw: gateway, vector database, three models, a cache.
2. **Minute 15.** The interviewer asks, "Who may see which document?" The candidate adds "security" as a box at the side.
3. **Minute 25.** "How do you know that the answers are good?" Answer: "We use a very good model."
4. **What was missing?** Questions at the beginning, numbers, and an idea of how to test. The boxes were not wrong. They were an answer to a question that nobody had asked.
5. **How to save it in minute 15.** "That is an important point, and I started too early. Let me go back: rights change my search design. Here is how." Interviewers like it when someone corrects themselves. That is the job.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Multi-region failover plan; degraded mode. |
| Security | Isolation per tenant; injection controls. |
| Cost Optimization | Cost per request; routing small/large models; caching. |
| Operational Excellence | SLOs, runbooks, evaluation. |
| Performance Efficiency | Streaming, batching, parallel retrieval. |

## 12. Security, governance and cost
Authentication, tenant isolation, prompt-injection defences, PII redaction, audit logs.

## 13. Common pitfalls and anti-patterns
- No numbers: skipping estimation.
- Ignoring evaluation and observability.
- Single model for everything.
- Forgetting data refresh and deletion.

## 14. Solution Architect decision lens
**Trade-offs:** quality/latency/cost triangle. **Stakeholder questions:** What is the target SLO? What is the cost per user? **Checklist:** [ ] requirements [ ] estimates [ ] diagram [ ] failure modes [ ] trade-offs [ ] metrics.

## 15. Glossary
- **Token budget:** the most text a request or task may use.
- **QPS:** queries per second.
- **p95 latency:** 95 percent of requests are faster than this.
- **Sharding:** splitting data over several servers.
- **Batching:** handling several requests together.
- **Autoscaling:** adding and removing capacity automatically.
- **SLO:** service level objective: your own target for reliability.
- **Degraded mode:** working with fewer features while something is broken.

## 16. Self-check questions and an exercise
1. How estimate load for an LLM feature?
2. How scale document ingestion?
3. Name three ways to cut LLM cost.

**Exercise.** Do case study 2 and present in 10 minutes.

**Answers.** 1) Users × requests/user × tokens/request, plus peak factor. 2) Queue + parallel workers + batched embedding. 3) Caching, model routing, shorter prompts/context. Exercise: include sharding by tenant, ACL filtering, reindex strategy.

## 17. Further reading
- System Design Concepts [README](../TOPICS.md#system-design-concepts)
- Azure Architecture Center AI guidance (verify)

- Practise with [LLM and agentic system components deep dive](../10%20Agents%20and%20AI%20Architecture/21-LLM-and-Agentic-System-Components.md) and [LLM application architecture and RAG](../10%20Agents%20and%20AI%20Architecture/01-LLM-Application-Architecture-and-RAG.md) open beside you, and then without them.

## 18. Gaps identified and filled
**Also covered:** estimation method, case studies.

---
**Previous:** [Azure certifications and career roadmap](../11%20Architect%20Practice%20and%20Capstones/13-Azure-Certifications-and-Career-Roadmap.md) · **Next:** [Solution Architect interview preparation](02-Solution-Architect-Interview-Preparation.md) · [Learning path](../LEARNING-PATH.md)
