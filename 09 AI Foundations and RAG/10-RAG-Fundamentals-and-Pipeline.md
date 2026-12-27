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

## 18. Gaps identified and filled
**Also covered:** permissions, fallbacks, platform mapping.

---
**Previous:** [How models reason and run efficiently: reasoning, caching, quantisation, experts, distillation](09-How-Models-Reason-and-Run-Efficiently.md) · **Next:** [Chunking, embeddings and vector databases](11-Chunking-Embeddings-and-Vector-Databases.md) · [Learning path](../LEARNING-PATH.md)
