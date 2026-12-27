# 01 LLM application architecture and RAG

**Step 145 of 204** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 4 h


> Information reflects December 2026. Azure first. Product names in the AI space change often (for example Azure AI Foundry is now called Microsoft Foundry); check current names before building (verify).

## 1. Title and learning goals
- Describe the parts of an LLM application.
- Explain Retrieval-Augmented Generation (RAG) and its failure modes.
- Choose model hosting and retrieval options on Azure.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Data modelling and database choice](../03%20System%20Design/05-Data-Modelling-and-Database-Choice.md); [Foundations and attack surface](../09%20AI%20Foundations%20and%20RAG/15-AI-Security-Foundations-and-Attack-Surface.md).

## 4. Why
Models know only their training data and can make things up. RAG grounds answers in your own, current, access-controlled data.

## 5. What it is
**Plain language.** The model gets relevant pages of your documents along with the question, then answers from them.
**Technical definition.** *LLM* (large language model); *token*; *context window*; *embedding* (vector representing meaning); *vector search*; *chunking*; *RAG* = retrieve then generate; *grounding*; *citation*.

## 6. How it works
Ingestion: documents → clean → chunk → embed → index (with metadata and access-control labels).
Query: question → (optional rewrite) → embed → hybrid search (keyword + vector) → rerank → build prompt with top chunks → model → answer with citations → output checks.

![Animated diagram: 6. How it works](../images/10-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph Ingest
      Doc[Documents] --> Chunk[Chunk + metadata + ACL] --> Emb[Embed] --> Idx[(Search index)]
    end
    subgraph Query
      Q[User question] --> Ret[Hybrid search + rerank] --> Prompt[Prompt: instructions + chunks + question] --> LLM --> Ans[Answer + citations] --> Guard[Output checks]
    end
    Idx --> Ret
```

</details>

## 7. Need and when to use it
Use RAG for questions over private or changing knowledge. **Not** when a database query or rule gives an exact answer; **not** a substitute for permissions. Fine-tuning changes style or skills, not fresh facts.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Model hosting | Microsoft Foundry (Azure OpenAI and other models) | Bedrock | Gemini Enterprise Agent Platform (formerly Vertex AI) | self-hosted open models |
| Vector/hybrid search | Azure AI Search, Cosmos DB, PostgreSQL pgvector | OpenSearch, Kendra, Bedrock Knowledge Bases | Vertex AI Search, AlloyDB | pgvector, Qdrant, Pinecone |
| Document parsing | Azure AI Document Intelligence | Textract | Document AI | Unstructured |
| Safety filters | Foundry guardrails / Content Safety | Bedrock Guardrails | Vertex safety filters | Llama Guard |
**Choose Azure** with Microsoft 365 data and Entra ID trimming; **AWS** if Bedrock model choice fits; **GCP** for Gemini-centred designs.

## 9. How to use it (hands-on, Azure first)
1. Create a Foundry project and deploy a chat model and an embedding model (model names and quotas vary by region: check current availability).
2. Create an Azure AI Search index with a vector field and text fields; add a security filter field (group IDs).
3. Ingest sample documents using the portal import wizard or code.
4. Call the model with retrieved chunks; use managed identity, not API keys.
5. Evaluate with a test set of questions: groundedness, relevance, citation correctness.
Pseudo-code (SDK names vary: verify):
```python
chunks = search.query(text=q, vector=embed(q), filter=f"groups/any(g: search.in(g, '{user_groups}'))", top=5)
answer = llm.chat([system_prompt, {"role":"user","content": build_prompt(q, chunks)}])
```
- AWS: Bedrock Knowledge Bases. GCP: Vertex AI Search.

## 10. Architecture patterns and a reference scenario
Internal policy assistant:
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/10-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    User --> App[Web app: Entra sign-in] --> API[Orchestrator API]
    API -->|user groups filter| Search[(AI Search)]
    API --> Foundry[Model endpoint]
    API --> Log[Log: question, chunk IDs, no secrets]
    Blob[(Source docs)] --> Pipeline[Ingestion pipeline] --> Search
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Retries, timeouts, fallbacks; quota limits. |
| Security | Access filters at retrieval; private networking; prompt injection controls. |
| Cost | Tokens drive cost; cache, shorten context, choose smaller models (check pricing). |
| Operations | Evaluation pipelines, prompt versioning, content-filter monitoring. |
| Performance | Latency of retrieval + generation; streaming. |

## 12. Security, governance and cost
Enforce document permissions at query time; treat retrieved text as untrusted (indirect injection: [OWASP LLM Top 10 and prompt injection](../09%20AI%20Foundations%20and%20RAG/20-OWASP-LLM-Top-10-and-Prompt-Injection.md)); log for audit; data residency and retention; budget per user/app.

## 13. Common pitfalls and anti-patterns
- Chunking that splits tables or meaning.
- No evaluation set.
- Ignoring permissions (everyone sees everything).
- Dumping the whole corpus into the prompt.
- Trusting the answer without citations.

## 14. Solution Architect decision lens
**Trade-offs:** quality vs latency vs cost; managed vs self-hosted. **Ask:** What data, who may see it, what accuracy is acceptable, who owns wrong answers? **Checklist:** [ ] data sources [ ] ACL trimming [ ] evaluation [ ] guardrails [ ] cost cap [ ] human fallback.

## 15. Glossary
- **LLM:** large language model.
- **Token:** a piece of text, often part of a word, that a model reads and writes.
- **Context window:** how much text a model can look at in one go.
- **Embedding:** a list of numbers that stands for meaning; similar things have similar numbers.
- **Vector:** a list of numbers, here standing for meaning.
- **Hybrid search:** searching by words and by meaning together.
- **Reranker:** a second, more careful sorting of the first results.
- **Chunk:** a piece of a document that is stored and found by itself.
- **Grounding:** basing the answer on given sources.
- **Hallucination:** a confident answer that is not true.
- **RAG:** retrieval-augmented generation: find the right text first, then let the model answer from it.

## 16. Self-check questions and an exercise
1. Why hybrid search?
2. Where enforce permissions?
3. RAG vs fine-tuning?
**Exercise.** Draft an evaluation set of 20 questions for a HR-policy bot.
**Answers.** 1) Keywords catch exact terms; vectors catch meaning. 2) At retrieval (and downstream). 3) RAG for facts, fine-tuning for behaviour. Exercise: include answerable, unanswerable, ambiguous and permission-restricted questions.

## 17. Further reading
- Microsoft Learn: Azure AI Search RAG overview (verify); Foundry documentation (verify).

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [RAG in production: security and operations](../09%20AI%20Foundations%20and%20RAG/21-RAG-in-Production-Security-and-Operations.md) · **Next:** [AI agents and agentic AI fundamentals](02-AI-Agents-and-Agentic-AI-Fundamentals.md) · [Learning path](../LEARNING-PATH.md)
