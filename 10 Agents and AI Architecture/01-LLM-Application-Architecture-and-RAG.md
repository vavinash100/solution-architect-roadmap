# 01 LLM application architecture and RAG

**Step 157 of 219** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 4 h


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

**Analogy.** A new employee with an excellent education and no knowledge of your company. You do not send them back to school for each question. You put the right folder on their desk. The **model** is the employee, **retrieval** finds the folder, and the **prompt** is the desk. The desk has a limited size: that is the *context window*.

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

### Walk through it: more than a model
The shop builds an assistant for its staff. The demo took one afternoon. Look at what was missing before 300 people could use it:

| Part | Question it answers | In the demo |
|---|---|---|
| Sign-in and rights | Who asks, and what may they see? | Everyone saw everything |
| Search | Which texts are useful? | One PDF |
| Prompt building | What exactly does the model receive? | Text pasted together |
| Model | Write the answer | **Yes, this worked** |
| Checks | Is the answer supported by the sources? | None |
| Log and tests | Is it getting better or worse? | "Looks good" |
| Limits | What does it cost, and who stops it? | None |

The model is one row out of seven. **Plan the other six,** because that is where the work is.

**Where do rights belong?** In the search, not in the prompt. If a secret text has reached the model, the sentence "do not mention salaries" is no longer a protection. A text that a user may not read must never be found for this user.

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

### Worked failure walkthrough: everyone could ask about salaries
1. **What happened.** The assistant had read the whole company drive. An employee asked, "What does the head of sales earn?", and received an answer with a source.
2. **Why.** The indexing job ran with an administrator's rights, so it could read everything. The rights of the files were not saved with the texts.
3. **Contain.** Switch the assistant off, and delete the index. A filter added in a hurry will have a hole.
4. **Fix.** Save with each text the groups that may read it. With each question, search only within the groups of this person. When rights change on the drive, the index must follow.
5. **Prevent.** Two test users: one from sales, one from personnel. Twenty questions about forbidden topics, run automatically every night.

**A surprise that many companies meet:** the assistant did not create the problem. The file had been open to everyone for years. Nobody had ever found it.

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
- Microsoft Learn: [Azure AI Search RAG overview](https://learn.microsoft.com/azure/search/retrieval-augmented-generation-overview) (verify); [Foundry documentation](https://learn.microsoft.com/azure/foundry/) (verify).

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [RAG in production: security and operations](../09%20AI%20Foundations%20and%20RAG/21-RAG-in-Production-Security-and-Operations.md) · **Next:** [AI agents and agentic AI fundamentals](02-AI-Agents-and-Agentic-AI-Fundamentals.md) · [Learning path](../LEARNING-PATH.md)
