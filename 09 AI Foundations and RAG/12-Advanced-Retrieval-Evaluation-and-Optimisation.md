# 12 Advanced retrieval, evaluation and optimisation

**Step 135 of 204** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 4 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Apply query rewriting, reranking, multi-query and HyDE.
- Measure retrieval and answer quality.
- Diagnose RAG failures.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Chunking and vector databases](11-Chunking-Embeddings-and-Vector-Databases.md).

## 4. Why
This document covers advanced retrieval, optimisation, evaluation metrics and failure analysis. Without measurement, RAG tuning is guesswork.

## 5. What it is
**Plain language.** Techniques to find better passages and ways to prove the answers are good.
**Technical definition.** *Query rewriting*, *multi-query*, *HyDE* (hypothetical document embeddings), *parent-child retrieval*, *MMR* (diversity), *cross-encoder reranking*, *contextual compression*. Metrics: retrieval (recall@K, precision@K, MRR, nDCG), generation (faithfulness/groundedness, answer relevance, correctness).

## 6. How it works
![Animated diagram: 6. How it works](../images/09-12-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Q[Question] --> RW[Rewrite / expand] --> H[Hybrid search top 50] --> RR[Cross-encoder rerank top 5] --> Ctx[Compress + order] --> LLM --> Ans[Answer + citations]
```

</details>
Failure analysis:
| Symptom | Likely cause | Fix |
|---|---|---|
| Right doc not retrieved | Chunking/embedding/query mismatch | Hybrid, rewrite, smaller chunks |
| Right doc retrieved, wrong answer | Prompt or too much noise | Rerank, compress, instruct |
| Invented answer | Weak grounding | Require citations, 'not found' path |
| Stale answer | Index not refreshed | Incremental ingestion |

## 7. Need and when to use it
Add techniques only when evaluation shows a specific failure. **Avoid** stacking all techniques by default (latency and cost).

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Reranking | AI Search semantic ranker, Foundry rerank models (verify) | Bedrock rerank, Cohere | Vertex AI ranking API | bge-reranker, Cohere Rerank |
| Evaluation | Foundry evaluations | Bedrock evaluations | Vertex evaluation | RAGAS, TruLens, DeepEval (verify) |
| Tracing | App Insights + OpenTelemetry | CloudWatch/X-Ray | Cloud Trace | Langfuse, LangSmith |

Use the evaluation tool integrated with your model platform; keep the golden dataset portable.

## 9. How to use it (hands-on, Azure first)
1. Build a golden set: 50 questions with expected source passages and reference answers.
2. Compute recall@5 for retrieval variants (baseline, hybrid, +rerank).
3. Score answers for groundedness with an LLM judge validated on 20 human-labelled samples.
4. Change one variable at a time; record results.
5. Add the best variant to CI.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-12-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Gold[Golden set] --> Eval[Offline eval] --> Report[Recall, groundedness, latency, cost]
    Prod[Production logs + feedback] --> Gold
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Regression tests protect quality. |
| Security | Test with prompt-injection documents. |
| Cost Optimization | Rerank/rewrite add latency and cost: justify with metrics. |
| Operational Excellence | Dashboards for quality. |
| Performance Efficiency | Cache embeddings and frequent queries. |

## 12. Security, governance and cost
Do not log full personal content; secure the evaluation data; test access-control leaks (user A must not retrieve user B's documents).

## 13. Common pitfalls and anti-patterns
- Judging by demos.
- LLM judge not validated.
- Optimising average only (check hard queries).
- Changing several things at once.

## 14. Solution Architect decision lens
**Trade-offs:** quality vs latency vs cost. **Stakeholder questions:** What accuracy is required, what are the consequences of wrong answers? **Checklist:** [ ] golden set [ ] metrics [ ] ablation [ ] regression gate [ ] feedback loop.

## 15. Glossary
- **HyDE:** write a made-up answer first, and search with that.
- **MMR:** choosing results that are relevant and also different from each other.
- **Reranker:** a second, more careful sorting of the first results.
- **Cross-encoder:** a model that reads the question and a text together to score them.
- **Recall@K:** how often the right text is among the first K results.
- **MRR:** a score for how high the first right result stands.
- **nDCG:** a score for the order of all results.
- **Faithfulness:** whether the answer is supported by the sources.
- **Groundedness:** whether the answer is supported by the sources.
- **Ablation:** removing one part to see how much it helped.

## 16. Self-check questions and an exercise
1. What does a reranker add?
2. How measure faithfulness?
3. When use multi-query?

**Exercise.** Design an ablation of baseline, hybrid and reranking.

**Answers.** 1) A more accurate second-stage relevance score. 2) Check each claim is supported by retrieved context. 3) Ambiguous questions with varied wording. Exercise: same golden set, three configurations, compare recall@5, groundedness, p95 latency.

## 17. Further reading
- RAGAS documentation (verify)
- Azure AI Search relevance docs (verify)

## 18. Gaps identified and filled
**Also covered:** failure table, ablation process.

**See also:** [Types of RAG systems](14-Types-of-RAG-Systems.md).

---
**Previous:** [Chunking, embeddings and vector databases](11-Chunking-Embeddings-and-Vector-Databases.md) · **Next:** [RAG project structure and code walkthrough](13-RAG-Project-Structure-and-Code.md) · [Learning path](../LEARNING-PATH.md)
