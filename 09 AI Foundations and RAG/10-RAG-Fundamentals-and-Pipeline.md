# 10 RAG fundamentals and pipeline

**Step 133 of 204** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Explain why RAG exists and its two phases.
- Draw the ingestion and query pipelines.
- Decide when RAG is the right tool.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[LLMs: transformers, prompting and fine-tuning](08-LLMs-Transformers-Prompting-and-Fine-Tuning.md).

## 4. Why
LLMs have a knowledge cut-off, hallucinate and cannot see private data; RAG adds retrieved context. RAG also enables citations and permission-aware answers, which fine-tuning cannot.

## 5. What it is
**Plain language.** Look up the relevant pages first, then let the model answer using them.
**Technical definition.** Retrieval-Augmented Generation: *indexing* (load, chunk, embed, store) and *query* (embed question, retrieve top-K, build prompt, generate, cite). See also the architecture summary in [LLM application architecture and RAG](../10%20Agents%20and%20AI%20Architecture/01-LLM-Application-Architecture-and-RAG.md).

**Analogy.** An exam. Without RAG, the student answers from memory and guesses when unsure. With RAG, it is an **open-book exam**: first find the right page, then answer from it, and write down the page number. The student can still misread the page, but you can check it.

## 6. How it works
eight steps:
1. Load documents. 2. Split into chunks. 3. Embed each chunk. 4. Store vectors with metadata. 5. Embed the user query. 6. Search top-K similar chunks. 7. Combine chunks and query in a prompt. 8. LLM generates the answer.

![Animated diagram: 6. How it works](../images/09-10-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph Index
      D[Docs] --> S[Split] --> E[Embed] --> V[(Vector DB + metadata)]
    end
    subgraph Query
      Q[Question] --> QE[Embed] --> R[Top-K search] --> P[Prompt + context] --> L[LLM] --> A[Answer + sources]
    end
    V --> R
```

</details>

### Walk through it: "Can I return a book after three weeks?"
**Before anyone asks (indexing).** The return policy has six pages. It is cut into 14 pieces. Each piece is turned into numbers that stand for its meaning, and is stored with its source and date.

**When the question comes (query):**
1. The question is turned into numbers in the same way.
2. The search finds the five closest pieces. Number one is: "Books may be returned within 30 days with the receipt. (Policy, page 2)"
3. The program builds the prompt: "Answer only from the text below. If the answer is not there, say so." Then come the five pieces and the question.
4. The model writes: "Yes, within 30 days, if you have the receipt. [Policy, page 2]"

**Which part is responsible?** If the right piece is not among the five, the best model in the world cannot answer. So look at the **search first**, and at the model second. Most poor RAG systems have a search problem.

**RAG or fine-tuning?**

| You want | Use |
|---|---|
| Knowledge that changes, with sources | RAG |
| A certain tone or format | Good instructions first, fine-tuning later if needed |
| Different knowledge for different users | RAG with access rights |

## 7. Need and when to use it
Use for private, large or changing knowledge and when citations matter. **Avoid** when a structured query answers exactly, or the corpus fits entirely in the prompt cheaply.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Orchestration | Foundry, Semantic Kernel, LangChain | Bedrock Knowledge Bases, LangChain | Vertex AI Search/RAG Engine | LlamaIndex, Haystack |
| Vector store | Azure AI Search, Cosmos DB, PostgreSQL pgvector | OpenSearch, Aurora pgvector | Vertex Vector Search, AlloyDB | Chroma, FAISS, Qdrant, Pinecone |
| Embeddings | Foundry embedding models | Titan, Cohere on Bedrock | Vertex text embeddings | sentence-transformers |

**Azure** when data is in Microsoft 365/Azure and you need ACL trimming; **AWS** for Bedrock Knowledge Bases speed; **GCP** for Vertex AI Search over web/enterprise content.

## 9. How to use it (hands-on, Azure first)
1. Put sample PDFs in Blob Storage.
2. Create an Azure AI Search index (text + vector fields) via the import wizard.
3. Query: embed → `vector + keyword` search, `top=5`.
4. Send chunks + question to a chat model; ask for answers only from context with citations.
5. Evaluate on 20 questions (step 135).
```python
ctx = "\n\n".join(c['text'] for c in chunks)
prompt = f"Answer only from the context. Say 'not found' otherwise.\nContext:\n{ctx}\nQuestion: {q}"
```

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-10-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Blob[(Blob docs)] --> Ing[Ingestion job] --> Search[(AI Search)]
    User --> API[RAG API] --> Search
    API --> LLM[Model endpoint]
    API --> Log[Logs: query, chunk IDs]
```

</details>
Scenario: HR policy assistant with per-department access.

### Worked failure walkthrough: the answer from 2021
1. **What happened.** The assistant said, "Returns within 14 days." The rule has been 30 days for two years.
2. **Look at the retrieved pieces, not at the model.** Two versions of the policy were in the index, and the older one was a slightly better match.
3. **Contain.** Remove the old document from the index.
4. **Fix.** Give each piece a "valid until" date and search only valid ones. When a document is replaced, its old pieces are deleted in the same step.
5. **Prevent.** Every night, compare the list of documents with the index: what is missing, what is too old, what was deleted? Add this question to the test set.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Fallback to keyword search or 'not found'. |
| Security | ACL filters at retrieval; treat retrieved text as untrusted. |
| Cost Optimization | Embedding once, cache answers; limit context size. |
| Operational Excellence | Re-index on document change; monitor failures. |
| Performance Efficiency | Hybrid search; reranking; stream answers. |

## 12. Security, governance and cost
Never ingest content users should not see; keep access labels in the index; log sources used; data residency.

## 13. Common pitfalls and anti-patterns
- No evaluation set.
- Chunks too large or too small.
- Ignoring permissions.
- Treating RAG as a cure for hallucination (it reduces it).

## 14. Solution Architect decision lens
**Trade-offs:** quality vs latency vs cost. **Stakeholder questions:** Who may see which documents? How fresh must answers be? **Checklist:** [ ] sources [ ] ACL [ ] evaluation [ ] refresh plan [ ] fallback.

## 15. Glossary
- **RAG:** retrieval-augmented generation: find the right text first, then let the model answer from it.
- **Chunk:** a piece of a document that is stored and found by itself.
- **Embedding:** a list of numbers that stands for meaning; similar things have similar numbers.
- **Vector database:** a database that finds items with similar meaning.
- **Top-K:** the number of best results that are kept.
- **Grounding:** basing the answer on given sources.
- **Citation:** the source shown beside an answer.
- **ACL trimming:** removing results that this user may not see.

## 16. Self-check questions and an exercise
1. Name the two RAG phases.
2. Why RAG over fine-tuning for policy documents?
3. What does 'grounded' mean?

**Exercise.** Draw the pipeline for a legal-contract assistant and list what metadata to store.

**Answers.** 1) Indexing and querying. 2) Content changes, needs citations and permissions. 3) Answer supported by retrieved sources. Exercise: metadata = source, section, date, access groups, document version.

## 17. Further reading
- Azure AI Search RAG overview (verify)
- Lewis et al., 'Retrieval-Augmented Generation' (arXiv 2005.11401)

- [Retrieval-augmented generation in Azure AI Search](https://learn.microsoft.com/azure/search/retrieval-augmented-generation-overview) (Microsoft Learn, verify).

## 18. Gaps identified and filled
**Also covered:** permissions, fallbacks, platform mapping.

---
**Previous:** [How models reason and run efficiently: reasoning, caching, quantisation, experts, distillation](09-How-Models-Reason-and-Run-Efficiently.md) · **Next:** [Chunking, embeddings and vector databases](11-Chunking-Embeddings-and-Vector-Databases.md) · [Learning path](../LEARNING-PATH.md)
