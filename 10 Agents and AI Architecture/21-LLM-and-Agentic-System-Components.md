# 21 LLM and agentic system components deep dive

**Step 165 of 204** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 4 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Name and design each component of an LLM application.
- Plan memory, caching, fault tolerance and security.
- Place an AI gateway.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[AI system design](20-AI-System-Design-Lifecycle-Data-Training-Serving.md); [LLM application architecture and RAG](01-LLM-Application-Architecture-and-RAG.md).

## 4. Why
This document covers components: API gateway, orchestrator, LLM service, memory, vector database, external tools, observability, authentication, fault tolerance, security and privacy. An architect needs a reusable component map and the failure mode of each.

## 5. What it is
**Plain language.** The parts list of an AI application and what each part protects against.
**Technical definition.** *Gateway* (auth, quotas, routing), *orchestrator* (prompt, tools, flow), *LLM service* (hosted/self-hosted, streaming), *memory* (conversation/session, long-term), *vector DB*, *tools/APIs*, *cache* (exact and semantic), *guardrails*, *observability*, *evaluation*.

**Analogy.** A call centre. The *gateway* is the reception that checks who calls. The *orchestrator* is the shift leader. The *model* is the person who talks. The *memory* is the customer's file, the *vector database* is the handbook, the *tools* are the buttons on the desk, and the *cache* is the list of answers for the questions that come fifty times a day.

## 6. How it works
![Animated diagram: 6. How it works](../images/10-21-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    C[Client] --> GW[API gateway: auth, rate limit]
    GW --> Orch[Orchestrator]
    Orch --> G1[Input guardrails] --> Orch
    Orch --> Mem[(Memory)]
    Orch --> Ret[Retriever] --> VDB[(Vector DB)]
    Orch --> Tools[Tools / APIs]
    Orch --> LLM[LLM service]
    LLM --> G2[Output guardrails] --> C
    Orch --> Obs[Tracing + metrics]
    Cache[(Semantic cache)] -.-> Orch
```

</details>
Fault tolerance: timeouts, retries with backoff, circuit breaker, model fallback, queue for long jobs, idempotent tool calls ([Idempotency and retries](../03%20System%20Design/12-Idempotency-and-Retries.md), [Circuit breakers, resilience, DR](../03%20System%20Design/14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md)).

### Walk through it: one question, and where the time goes
"Where is my order, and can I still change the address?"

| Step | Part | Time (example) | If it fails |
|---|---|---|---|
| Sign-in, limits | Gateway | 10 ms | Refuse |
| Is this answer stored already? | Cache | 5 ms | Go on without it |
| Load the last messages | Memory | 15 ms | Start a new conversation |
| Search the address rules | Vector database | 80 ms | Answer without rules, and say so |
| Model decides: call `get_order` | Model | 700 ms | Second model |
| Look up the order | Tool | 60 ms | "I cannot see your order right now" |
| Model writes the answer | Model | 1,800 ms, first words after 400 ms | Second model |
| Check the answer | Guardrail | 100 ms | Do not send |

**Read the table like an architect.** Nearly all the time is in the model. Making the database faster brings nothing here. What helps: show the words as they come (*streaming*), use a smaller model for the first decision, and avoid a second call to the model.

The last column is the more important one. **Each part needs an answer to "and if not?"** before the launch.

## 7. Need and when to use it
Use all components for production; omit memory/vector DB/tools in a simple prompt-only feature. **Avoid** semantic caching on personalised or permission-sensitive answers.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Gateway | API Management | API Gateway | Apigee | LiteLLM, Kong |
| Memory store | Cosmos DB, Redis (Azure Managed Redis) | DynamoDB, ElastiCache | Firestore, Memorystore | Redis, Postgres |
| Semantic cache | Azure Managed Redis (vector), APIM semantic cache policy (verify) | ElastiCache/MemoryDB vector | Memorystore vector | GPTCache (verify) |
| Observability | App Insights, Foundry tracing | CloudWatch | Cloud Monitoring | Langfuse, OpenTelemetry |

Centralise model access in a gateway so keys, quotas, logging and fallback are consistent across apps.

## 9. How to use it (hands-on, Azure first)
1. Put APIM in front of the model endpoint; apply `validate-jwt`, token rate limits and logging policies (verify policy names).
2. Keep conversation memory in Cosmos DB keyed by user+session with TTL.
3. Add a second model deployment as fallback; switch on 429/5xx.
4. Enable streaming from LLM to client (SSE/WebSocket).
5. Emit one trace per request spanning retrieval, tool calls and generation.

## 10. Architecture patterns and a reference scenario
Reference: enterprise assistant.
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/10-21-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Users --> FD[Front Door + WAF] --> APIM --> App[Orchestrator on Container Apps]
    App --> AIS[(AI Search)] & Cosmos[(Memory)] & Foundry[Models: primary + fallback]
    App --> Tools[Line-of-business APIs via MCP]
```

</details>

### Worked failure walkthrough: the cache that knew too much
1. **What happened.** To save money, answers were stored and used again for *similar* questions. Asha asked, "Where is my order?" and got her answer. Ravi asked, "Where's my order?" and got **Asha's** answer, with her address.
2. **Signal.** Ravi called, and was not amused.
3. **Contain.** Turn off the cache. It only costs money, not function.
4. **Fix.** Store only answers that are the same for everyone, such as opening hours. Everything with personal data is either not stored, or stored with the user as part of the key.
5. **Prevent.** Two test users ask the same question one after the other. Each must receive their own answer. This test belongs in every system with a cache.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Fallback model, queues for slow work. |
| Security | Managed identities; guardrails; private endpoints. |
| Cost Optimization | Caching and routing to cheaper models. |
| Operational Excellence | End-to-end traces and evaluation. |
| Performance Efficiency | Streaming; parallel retrieval and tool calls. |

## 12. Security, governance and cost
JWT/OAuth/SSO authentication, per-user quotas, encrypted memory, redaction before logging, tenant isolation; see [AI Security](../TOPICS.md#ai-security).

## 13. Common pitfalls and anti-patterns
- Direct model keys in apps.
- Unbounded conversation history in the prompt.
- No fallback when quota is hit.
- Caching answers across users.

## 14. Solution Architect decision lens
**Trade-offs:** simplicity vs capability; build vs buy for each component. **Stakeholder questions:** Peak users? Data sensitivity? Acceptable latency? Who is on call? **Checklist:** [ ] gateway [ ] memory TTL [ ] fallback [ ] guardrails [ ] tracing.

## 15. Glossary
- **Gateway:** one front door for all API calls.
- **Orchestrator:** the part that gives work to others and collects the results.
- **Memory:** what an agent keeps between steps or conversations.
- **Semantic cache:** reuses an answer for a question with the same meaning.
- **Fallback:** a simpler answer when the real one is not available.
- **Streaming:** sending an answer piece by piece.
- **TTL:** how long a value is kept before it expires.
- **Circuit breaker:** stops calling a service that keeps failing.
- **Tracing:** recording each step of a request.

## 16. Self-check questions and an exercise
1. Why a gateway for model calls?
2. How manage long conversations?
3. What is a semantic cache and when is it unsafe?

**Exercise.** List failure modes for each component of the diagram and a mitigation each.

**Answers.** 1) Central auth, quotas, logging, fallback. 2) Summarise old turns, window, store long-term memory separately. 3) Cache keyed by embedding similarity; unsafe where answers differ per user or permission. Exercise: e.g. vector DB down → keyword fallback; LLM 429 → fallback model; tool timeout → partial answer.

## 17. Further reading
- Azure Architecture Center: baseline Foundry chat reference architecture (verify)
- OpenTelemetry GenAI semantic conventions (verify)

- [Baseline Foundry chat reference architecture](https://learn.microsoft.com/azure/architecture/ai-ml/architecture/baseline-azure-ai-foundry-chat) (Azure Architecture Center, verify).

## 18. Gaps identified and filled
**Also covered:** failure modes, gateway/caching patterns, mapping.

---
**Previous:** [AI system design: lifecycle, data, training and serving](20-AI-System-Design-Lifecycle-Data-Training-Serving.md) · **Next:** [AI guardrails: architecture and implementation](22-AI-Guardrails-Architecture-and-Implementation.md) · [Learning path](../LEARNING-PATH.md)
