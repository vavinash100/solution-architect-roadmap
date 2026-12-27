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

**Analogy.** Hiring. The first search is reading 500 applications quickly and keeping 30. **Reranking** is reading those 30 with care and inviting 5. You would not read 500 with care, and you would not decide after a quick look.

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

### Walk through it: measure before you improve
Three questions, and we know which piece of text holds the answer:
```python
golden = {                              # question -> the chunk that holds the answer
    "How long can I return a book?": "refund-1",
    "Do you ship to Goa?": "ship-2",
    "What does error E42 mean?": "manual-7",
}
found = {                               # what the search returned, best first
    "How long can I return a book?": ["refund-1", "ship-2", "faq-3"],
    "Do you ship to Goa?": ["faq-3", "ship-2", "refund-1"],
    "What does error E42 mean?": ["faq-3", "refund-1", "faq-9"],
}

hits = sum(golden[q] in found[q][:3] for q in golden)
rank = sum(1 / (found[q].index(golden[q]) + 1) if golden[q] in found[q] else 0 for q in golden)
print(f"recall@3 {hits / len(golden):.2f}   MRR {rank / len(golden):.2f}")
```
```text
recall@3 0.67   MRR 0.50
```
- **Recall@3 = 0.67:** for two of three questions, the right piece was among the first three.
- **MRR = 0.50:** the right piece stood in place 1, in place 2, and nowhere: (1 + 0.5 + 0) / 3.

**Now you know what to do.** Question 2 needs better *sorting*: a reranker. Question 3 was not *found* at all: a code, so add word search. Without these numbers you would perhaps have bought a bigger language model, and nothing would have changed.

**Which technique for which problem?**

| Problem | Technique |
|---|---|
| People ask differently from how the documents are written | Query rewriting |
| The right text is found, but far down | Reranking |
| Five results say the same thing | MMR, for variety |
| A small piece is found, but its surroundings are missing | Parent-child: find small, give large |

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

### Worked failure walkthrough: five improvements at once
1. **What happened.** The team added a reranker, new pieces, a new prompt, query rewriting and a new model in one week. The answers became better, and three times slower and more expensive.
2. **The problem.** Nobody knew which of the five had helped.
3. **Fix.** Go back and change **one thing at a time**, with the same 50 questions. The result: the new pieces and the word search brought nearly everything. The query rewriting brought nothing and cost one second for every question.
4. **Prevent.** A table with one line per experiment: what changed, recall, quality, time, cost. No line, no change in production.

**A second failure: the judge who loved long answers.** A language model graded the answers and always preferred the longer one. **Fix:** let people grade 30 answers and compare. If they and the judge often disagree, change the judge's instructions first.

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

- [Evaluate and monitor RAG quality](https://learn.microsoft.com/azure/architecture/ai-ml/guide/rag/rag-llm-evaluation-phase) (Azure Architecture Center, verify).

## 18. Gaps identified and filled
**Also covered:** failure table, ablation process.

**See also:** [Types of RAG systems](14-Types-of-RAG-Systems.md).

---
**Previous:** [Chunking, embeddings and vector databases](11-Chunking-Embeddings-and-Vector-Databases.md) · **Next:** [RAG project structure and code walkthrough](13-RAG-Project-Structure-and-Code.md) · [Learning path](../LEARNING-PATH.md)
