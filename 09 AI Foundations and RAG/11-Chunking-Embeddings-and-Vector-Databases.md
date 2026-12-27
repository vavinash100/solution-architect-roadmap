# 11 Chunking, embeddings and vector databases

**Step 134 of 204** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 4 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Choose a chunking strategy.
- Explain embeddings, similarity metrics and ANN indexes.
- Select a vector store.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[RAG fundamentals](10-RAG-Fundamentals-and-Pipeline.md); [indexing](../03%20System%20Design/06-Indexing-and-Connection-Pooling.md).

## 4. Why
This document covers chunking strategies, embedding models, vector DBs (Chroma, FAISS, others) and metadata. Retrieval quality is mostly decided by chunking and embeddings, not the LLM.

## 5. What it is
**Plain language.** Cut documents into sensible pieces, turn each into a list of numbers capturing meaning, and store them for similarity search.
**Technical definition.** *Chunking* (fixed-size with overlap, recursive/heading-aware, semantic); *embedding* vectors (hundreds to thousands of dimensions); similarity: cosine, dot product, Euclidean; *ANN* (approximate nearest neighbour) indexes: HNSW, IVF, product quantisation.

## 6. How it works
1. Parse documents (tables and headings preserved).
2. Chunk (for example 300–800 tokens with 10–20% overlap; tune on your data).
3. Embed with one model for both documents and queries.
4. Store vector + text + metadata (source, page, ACL, date).
5. Search with filters; hybrid (BM25 + vector) and rerank.

![Animated diagram: 6. How it works](../images/09-11-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Doc[Document] --> Parse --> Chunk[Chunk + overlap] --> Emb[Embedding model] --> Idx[(HNSW index + metadata)]
    Q[Query] --> Emb2[Same embedding model] --> Idx --> Hits[Top-K + scores]
```

</details>
Changing the embedding model means re-embedding everything.

## 7. Need and when to use it
Vector search for semantic queries; keep keyword search for exact IDs/codes. **Avoid** huge dimensions or fine chunking without evidence they help.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Vector DB | Azure AI Search, Cosmos DB vector search, PostgreSQL pgvector | OpenSearch, Aurora pgvector, MemoryDB | Vertex AI Vector Search, AlloyDB, BigQuery vector | Chroma, FAISS, Qdrant, Weaviate, Milvus, Pinecone |
| Hybrid search | AI Search (BM25 + vector + semantic ranker) | OpenSearch hybrid | Vertex AI Search | Elasticsearch |
| Document parsing | Document Intelligence | Textract | Document AI | Unstructured, PyMuPDF |

Use the store closest to your operational data (pgvector if already on PostgreSQL); a dedicated service when you need hybrid, filtering and scale. Chroma/FAISS are good for prototypes.

## 9. How to use it (hands-on, Azure first)
1. Prototype locally: Chroma + sentence-transformers.
```python
import chromadb
c = chromadb.Client(); col = c.create_collection('docs')
col.add(ids=['1'], documents=['Refunds within 30 days'], metadatas=[{'source':'policy.pdf'}])
print(col.query(query_texts=['return window'], n_results=3))
```
2. Production: Azure AI Search index with `vectorSearch` HNSW profile and filterable `groups` field (verify schema version).
3. Compare chunk sizes by measuring recall@K on your question set.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-11-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Src[Sources] --> Pipe[Ingestion: parse, chunk, embed] --> Store[(AI Search)]
    Store --> Hybrid[Hybrid + filter + rerank] --> Ctx[Context builder]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Replicas and zone redundancy; re-index runbook. |
| Security | Private endpoint; document-level security. |
| Cost Optimization | Index size and replicas drive cost; vector compression (check pricing). |
| Operational Excellence | Index versioning; blue/green re-index. |
| Performance Efficiency | HNSW parameters trade recall for speed. |

## 12. Security, governance and cost
Embeddings can leak information about source text: protect the index like the documents; deletion must remove vectors.

## 13. Common pitfalls and anti-patterns
- Different embedding models for docs and queries.
- Splitting mid-table or mid-sentence.
- No metadata filters.
- Never re-indexing after document updates.

## 14. Solution Architect decision lens
**Trade-offs:** recall vs latency vs cost. **Stakeholder questions:** Data volume, update rate, filtering needs, language mix? **Checklist:** [ ] chunk test [ ] metadata [ ] hybrid [ ] re-index plan [ ] deletion process.

## 15. Glossary
- **Chunk:** a piece of a document that is stored and found by itself.
- **Overlap:** text repeated between neighbouring chunks, so that nothing is cut in half.
- **Embedding:** a list of numbers that stands for meaning; similar things have similar numbers.
- **Cosine similarity:** how close two vectors point in the same direction.
- **ANN:** approximate nearest neighbour: finding very similar items quickly, not perfectly.
- **HNSW:** a popular index for vectors, built as layers of connected points.
- **IVF:** an index that sorts vectors into groups first.
- **Hybrid search:** searching by words and by meaning together.
- **BM25:** the classic way to rank documents by words.
- **Reranker:** a second, more careful sorting of the first results.
- **Recall@K:** how often the right text is among the first K results.

## 16. Self-check questions and an exercise
1. Why overlap chunks?
2. Cosine vs dot product?
3. Why hybrid search?

**Exercise.** Pick a chunking approach for a 200-page product manual with tables.

**Answers.** 1) Preserves context at boundaries. 2) Cosine ignores magnitude; equal for normalised vectors. 3) Combines exact keyword and semantic matches. Exercise: heading-aware splitting, keep tables intact, attach section title as metadata.

## 17. Further reading
- pgvector README
- Azure AI Search vector search docs (verify)

## 18. Gaps identified and filled
**Also covered:** ANN, hybrid, store selection, deletion.

---
**Previous:** [RAG fundamentals and pipeline](10-RAG-Fundamentals-and-Pipeline.md) · **Next:** [Advanced retrieval, evaluation and optimisation](12-Advanced-Retrieval-Evaluation-and-Optimisation.md) · [Learning path](../LEARNING-PATH.md)
