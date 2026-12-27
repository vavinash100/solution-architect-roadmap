# 14 Types of RAG systems: the 25 variants and how to choose

**Step 149 of 218** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 3 h


> Information reflects December 2026. Names in this area are informal and overlap: several labels are used differently in papers and by vendors, so treat the list as a **vocabulary of techniques**, not 25 separate products. Papers and tools marked "verify" were not web-checked.

## 1. Title and learning goals
- Describe each of the 25 RAG types in one sentence and place it in a family.
- Choose a RAG type from the problem (accuracy, freshness, conversation, multimodal, scale, cost).
- Know which types are cheap upgrades and which add risk and latency.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[RAG fundamentals](10-RAG-Fundamentals-and-Pipeline.md) and [Advanced retrieval](12-Advanced-Retrieval-Evaluation-and-Optimisation.md).

## 4. Why
Teams hear 'we need Agentic RAG' or 'let us try CRAG' without a problem statement. Each type fixes a specific weakness of standard RAG. Knowing the weakness first avoids building complexity you do not need. Most production systems are *standard RAG plus three or four additions*: hybrid search, reranking, citations and evaluation.

## 5. What it is
**Library analogy (novice).** Standard RAG = a librarian who fetches the best-matching pages and reads them to you. Variants make the librarian: remember the conversation (conversational), double-check the pages (corrective), look in several shelves (hybrid, federated), decide whether to look at all (adaptive, self), chase links between books (multi-hop), or send helpers to several libraries (agentic).

**The 25 types in six families (grouped by the author).**
| # | Type | One-line meaning | Family |
|---|---|---|---|
| 1 | Standard RAG | Fetch relevant chunks and merge them into context-based replies | Core |
| 2 | Conversational RAG | Dialogue-aware retrieval using chat history | Conversation and memory |
| 3 | Corrective RAG (CRAG) | Analyse outputs and replace errors with refined retrieval | Quality control |
| 4 | Hybrid RAG | Blend keyword and semantic retrieval | Retrieval quality |
| 5 | Speculative RAG | Predict likely questions and preload documents | Speed |
| 6 | Memory-Augmented RAG | Use stored long-term knowledge to recall past context | Conversation and memory |
| 7 | Fusion RAG | Combine multiple retrieved results into one answer | Retrieval quality |
| 8 | Context-Aware RAG | Use metadata, environment or user intent | Retrieval quality |
| 9 | Agentic RAG | Autonomous agents choose when and where to retrieve | Agents and reasoning |
| 10 | RL-RAG | Learn retrieval strategy from feedback via reinforcement learning | Learning |
| 11 | Self-RAG | Reference its own previous answers for continuity | Quality control (see note below) |
| 12 | Sparse RAG | Select minimal yet highly relevant chunks | Speed and cost |
| 13 | Adaptive RAG | Adjust retrieval scope by query complexity | Agents and reasoning |
| 14 | Citation-Aware RAG | Include verified source citations in responses | Quality control |
| 15 | REFEED | Reuse feedback data to fine-tune retrieval | Learning |
| 16 | Multimodal RAG | Integrate image, audio and text | Data shape |
| 17 | Multi-Hop RAG | Connect several document sources step by step | Agents and reasoning |
| 18 | Reasoning RAG | Blend logical reasoning tools with retrieval | Agents and reasoning |
| 19 | Long-Context RAG | Process lengthy documents with extended context | Data shape |
| 20 | Federated RAG | Access distributed databases or APIs | Data shape |
| 21 | Hierarchical RAG | General retrieval first, then drill down | Retrieval quality |
| 22 | Context-Ranking RAG | Rank chunks by importance before generating | Retrieval quality |
| 23 | Prompt-Augmented RAG | Turn retrieved data into structured prompt inputs | Core |
| 24 | Few-Shot RAG | Add few-shot examples during retrieval | Core |
| 25 | Chain-of-Retrieval (CoR) | Sequential retrieval loops where each step refines the next query | Agents and reasoning |

**Notes and corrections (verify against the original papers).**
- **Self-RAG** in the literature (Asai et al., 2023) trains a model to decide *when to retrieve* and to critique its own passages and answers using special reflection tokens. It is often described as referencing previous answers: that is closer to conversational or memory RAG.
- **Speculative RAG** in the literature uses a small model to draft answers in parallel from document subsets and a larger model to verify them; it is sometimes described as predictive preloading. Both are about speed, by different means.
- **Fusion RAG** most often means RAG-Fusion: generate several query variants, retrieve for each, merge ranked lists (for example reciprocal rank fusion).
- **Sparse RAG** is used both for sparse (keyword/BM25-style) retrieval and for selecting few chunks; check which meaning a source intends.
- **REFEED** and **RL-RAG** are research-oriented names; production systems usually implement them as feedback logging plus reranker or embedding fine-tuning.
- Several entries overlap (Context-Ranking is reranking; Prompt-Augmented and Few-Shot are prompting techniques over standard RAG).

## 6. How it works
**1. Standard RAG and where each family plugs in.**
![Animated diagram: 6. How it works](../images/09-14-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Q[User question] --> RW[Rewrite with history: Conversational]
    RW --> RT[Retrieve: Hybrid, Sparse, Hierarchical, Federated, Multimodal]
    RT --> RK[Rerank and fuse: Context-Ranking, Fusion]
    RK --> GR[Grade chunks: Corrective, Self]
    GR --> PR[Build prompt: Prompt-Augmented, Few-Shot, Citations]
    PR --> LLM[Generate]
    LLM --> CK[Check answer: Citation-Aware, Self, Reasoning]
    CK --> A[Answer]
    LLM -.new facts.-> MEM[(Memory)] -.recall.-> RW
    FB[User feedback] -.REFEED, RL-RAG.-> RT
```

</details>
**2. Corrective RAG (CRAG) in detail.**
![Animated diagram: 6. How it works](../images/09-14-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    Q[Question] --> R[Retrieve chunks]
    R --> E{Evaluator: are chunks relevant?}
    E -->|correct| U[Use and refine chunks]
    E -->|ambiguous| B[Refine chunks and also search the web or a second index]
    E -->|incorrect| W[Discard and search elsewhere]
    U --> G[Generate answer]
    B --> G
    W --> G
```

</details>
**3. Agentic and adaptive RAG: the system chooses the route.**
![Animated diagram: 6. How it works](../images/09-14-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    Q[Question] --> C{Router: how hard is it?}
    C -->|trivial or general knowledge| D[Answer directly, no retrieval]
    C -->|single fact| S[One retrieval then answer]
    C -->|multi-part or comparison| M[Plan: several retrieval steps or tools]
    M --> L[Loop: retrieve, read, decide if enough]
    L -->|not enough| L
    L -->|enough| F[Synthesise answer with citations]
    S --> F
```

</details>
**4. Multi-hop and chain-of-retrieval.**
![Animated diagram: 6. How it works](../images/09-14-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant U as User
    participant O as Orchestrator
    participant R as Retriever
    participant L as LLM
    U->>O: Who manages the team that built product X?
    O->>R: search product X team
    R-->>O: Team Alpha
    O->>L: refine next query from what was found
    L-->>O: search manager of Team Alpha
    O->>R: search manager of Team Alpha
    R-->>O: Jane Doe
    O->>L: compose answer with both sources
    L-->>U: Jane Doe manages Team Alpha, which built X (citations)
```

</details>
**5. Hybrid with fusion.**
![Animated diagram: 6. How it works](../images/09-14-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Q[Query] --> K[Keyword search BM25]
    Q --> V[Vector search]
    K --> F[Reciprocal rank fusion]
    V --> F
    F --> RR[Cross-encoder reranker]
    RR --> T[Top chunks to LLM]
```

</details>
**6. Hierarchical RAG.**
![Animated diagram: 6. How it works](../images/09-14-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Q[Query] --> D[Find best documents or summaries]
    D --> S[Find best sections inside them]
    S --> C[Find best chunks inside sections]
    C --> LLM[Generate with parent context]
```

</details>

### In short: asking a database in plain language (text to SQL)
Vector search is poor at "total sales by region last month". Text to SQL lets the model write a query instead:
1. Give the model only the relevant tables, with column descriptions and a few example questions.
2. The model writes one `SELECT`.
3. Code checks it: a single statement, allowed tables only, a row limit and a time limit.
4. Run it with a **read-only account that has the user's own row permissions**.
5. Show the answer together with the query or the filters used.

A *semantic layer*, where terms such as "revenue" are defined once, improves accuracy more than a bigger model. Never let the model use an administrator connection, and test with questions whose answers you know.

## 7. Need and when to use it
**Start with the problem, then add the cheapest fix.**
| Symptom | Likely fix (type) | Cost and risk |
|---|---|---|
| Misses exact names, codes, acronyms | Hybrid (4), plus Fusion (7) | Low |
| Right chunks retrieved but poor order | Context-Ranking (22) with a reranker | Low to medium (latency) |
| Follow-up questions fail ('what about the second one?') | Conversational (2), Memory-Augmented (6) | Low |
| Hallucinated or wrong answers from irrelevant chunks | Corrective (3), Self (11 in its paper sense), Citation-Aware (14) | Medium |
| Users distrust answers | Citation-Aware (14) | Low |
| Large manuals or contracts | Hierarchical (21), Long-Context (19) | Medium |
| Question needs facts from several documents | Multi-Hop (17), Chain-of-Retrieval (25), Reasoning (18) | Medium to high |
| Mixed easy and hard traffic, high cost | Adaptive (13), Sparse (12) | Medium |
| Images, tables, audio | Multimodal (16) | Medium to high |
| Data in many systems you cannot copy | Federated (20) | High (latency, security) |
| Complex tasks with tools and decisions | Agentic (9) | High (cost, unpredictability) |
| Latency target tight and queries predictable | Speculative (5), caching | Medium |
| Lots of user feedback available | REFEED (15), RL-RAG (10) | High, research-grade |

**Avoid** agentic or RL variants until you have an evaluation set proving that simple hybrid + rerank + citations fails. More moving parts mean more cost, latency and failure modes.

**Decision flow.**
![Animated diagram: 7. Need and when to use it](../images/09-14-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[RAG answers are not good enough] --> E{Do you have a test set and metrics?}
    E -->|no| T[Build one first: see step 147]
    E -->|yes| P{What fails?}
    P -->|retrieval misses| H[Hybrid, rewriting, chunking, reranker]
    P -->|wrong or unsupported answers| C[Citations, grading, corrective step]
    P -->|multi-step questions| A[Multi-hop or agentic retrieval]
    P -->|too slow or costly| AD[Adaptive routing, sparse selection, caching]
    P -->|new data shapes| X[Multimodal or federated]
```

</details>

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Hybrid search + reranking | Azure AI Search (keyword + vector + semantic ranker) | OpenSearch hybrid, Bedrock Knowledge Bases reranking (verify) | Vertex AI Search, Vector Search + ranking API (verify) | Elasticsearch, Qdrant, Weaviate, Cohere Rerank |
| Agentic / multi-step retrieval | Azure AI Search agentic retrieval, Foundry Agent Service, Semantic Kernel (verify) | Bedrock AgentCore + Knowledge Bases, Strands | Gemini Enterprise Agent Platform (formerly Vertex AI), ADK | LangGraph, LlamaIndex Workflows, CrewAI |
| Corrective / self-reflective flows | Build in Semantic Kernel or Prompt Flow style graphs | Step Functions or Strands graphs | ADK workflows | LangGraph CRAG and Self-RAG templates (verify) |
| Multimodal | Azure AI Search multimodal, Document Intelligence, Content Understanding (verify) | Bedrock multimodal embeddings, Textract | Gemini multimodal, Document AI | ColPali-style models, Unstructured |
| Federated retrieval | Azure AI Search federation, Foundry connectors, API Management as tool layer, MCP | Bedrock Knowledge Bases with several sources, Kendra connectors (verify) | Vertex AI Search data stores, MCP | MCP servers, LlamaIndex routers |
| Graph and hierarchical | Cosmos DB (Gremlin), Azure AI Search, Microsoft GraphRAG accelerators (verify) | Neptune Analytics (verify) | Spanner Graph (verify) | Neo4j, GraphRAG, RAPTOR-style trees |
| Memory | Cosmos DB, Redis, Foundry threads | AgentCore Memory (verify), DynamoDB | Firestore, Memorystore | Mem0, Zep, Letta |
| Citations and grounding checks | Azure AI Content Safety groundedness detection (verify), citations in AI Search | Bedrock Guardrails contextual grounding check | Vertex AI grounding | Ragas faithfulness, TruLens, NeMo Guardrails |

**Choose Azure** if enterprise search, security trimming and Microsoft 365 data matter: Azure AI Search covers hybrid, semantic reranking and now agent-style retrieval in one service. **Choose AWS** for Bedrock Knowledge Bases with minimal plumbing. **Choose GCP** where Vertex AI Search and Gemini's long context fit. **Choose open source** (LangGraph, LlamaIndex) when you need custom flows such as CRAG or multi-hop, and wrap them behind your own API.

## 9. How to use it (hands-on, Azure first)
1. **Baseline:** build standard RAG over 20 documents (see [project structure](13-RAG-Project-Structure-and-Code.md)); create 30 test questions with expected sources.
2. **Add hybrid + reranker:** switch the index to keyword + vector, add a reranker; compare hit rate and answer quality.
3. **Add conversation rewriting:** use the last 4 turns to rewrite follow-ups into standalone queries; test five follow-up questions.
4. **Add citations:** return chunk ids and file names with each claim; refuse when nothing relevant is retrieved.
5. **Add a corrective step:** ask a small model to grade each retrieved chunk (relevant / ambiguous / irrelevant); on all-irrelevant, rewrite the query once or fall back to a second source.
6. **Try one multi-hop question** with a two-step loop (diagram 4); count extra latency and tokens.
7. **Decide with data:** keep only techniques that improved the metric by more than their cost and latency.
- AWS: Bedrock Knowledge Bases with reranking and Guardrails grounding check. GCP: Vertex AI Search with grounding.

## 10. Architecture patterns and a reference scenario
**Reference scenario: policy assistant for a bank.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-14-8.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[Employee] --> R[Rewrite using chat memory]
    R --> Rt{Router: adaptive}
    Rt -->|simple| H[Hybrid search + rerank]
    Rt -->|complex| AG[Agentic multi-hop over policy index and HR API via MCP]
    H --> GD[Grade chunks: corrective]
    AG --> GD
    GD --> GEN[Generate with citations]
    GEN --> CHK[Groundedness check]
    CHK -->|fails| R2[Retry once or say I do not know]
    CHK -->|passes| ANS[Answer with sources]
```

</details>
Patterns: *router + specialised pipelines*, *retrieve-grade-generate-check*, *cache hot questions*, *evaluation in CI*, *feedback logging to improve rerankers*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Fallbacks when retrieval is empty or the grader fails; cap loops and tool calls; timeouts on every hop. |
| Security | Security trimming per user, prompt-injection filtering on retrieved text, no cross-tenant retrieval, tool allow-lists for agentic modes. |
| Cost Optimization | Each extra LLM call (rewrite, grade, verify, loop) multiplies tokens and latency: route simple queries cheaply and cache. |
| Operational Excellence | Trace each stage, store retrieved ids, run offline evaluation per change, version prompts and indexes. |
| Performance Efficiency | Use hybrid and reranking for quality per millisecond; limit candidate counts; precompute summaries for hierarchical retrieval. |

## 12. Security, governance and cost
Retrieved text is untrusted input (indirect prompt injection); apply access control at retrieval, not only at the UI; log citations for audit; federated and agentic variants widen the attack surface (see [MCP security](../10%20Agents%20and%20AI%20Architecture/14-MCP-Security.md) and [AI Security](../TOPICS.md#ai-security)); store user feedback and memories under retention and deletion rules.

## 13. Common pitfalls and anti-patterns
- Adopting a named variant because it is trending.
- No evaluation set, so no proof any variant helps.
- Agentic loops without limits.
- Citations that point to chunks the model never saw (fabricated references).
- Mixing 'sparse' meanings and misconfiguring retrieval.
- Using long context instead of retrieval for everything (cost, 'lost in the middle', access control).

## 14. Solution Architect decision lens
**Trade-offs:** quality vs latency and cost: each variant buys accuracy or capability at a price in calls, time and operational risk. **Stakeholder questions:** What failure are we fixing? How will we measure it? What is the latency and cost ceiling? Which data sources and permissions are involved? Who owns the evaluation set? **Checklist:** [ ] baseline measured [ ] one change at a time [ ] hybrid + reranker + citations considered first [ ] loops capped [ ] security trimming [ ] groundedness check [ ] cost per answer tracked.

## 15. Glossary
- **RAG:** retrieval-augmented generation: find the right text first, then let the model answer from it.
- **Chunk:** a piece of a document that is stored and found by itself.
- **Retrieval:** finding the right pieces of information.
- **Reranker:** a second, more careful sorting of the first results.
- **Hybrid search:** searching by words and by meaning together.
- **BM25:** the classic way to rank documents by words.
- **Reciprocal rank fusion:** combining two result lists by their positions.
- **Query rewriting:** improving the question before searching.
- **Groundedness:** whether the answer is supported by the sources.
- **Hallucination:** a confident answer that is not true.
- **Multi-hop:** a question that needs several steps of searching.
- **Agentic:** the model decides the next step itself.
- **Router:** chooses the right model, tool or path.
- **Federated:** searching several sources at once.
- **Knowledge graph:** facts stored as things and the links between them.
- **Reflection tokens:** marks with which a model judges its own work.
- **Long context:** giving the model very much text instead of searching.
- **Memory:** what an agent keeps between steps or conversations.

## 16. Self-check questions and an exercise
1. Which three variants would you add first to a standard RAG that misses exact product codes and gives unsupported answers?
2. How does Corrective RAG decide to search elsewhere?
3. Why is Agentic RAG riskier than Hybrid RAG?
4. How does Self-RAG in the paper differ from its common one-line description?
5. When is Federated RAG justified?
6. Why measure before adding Adaptive RAG?

**Exercise.** For an insurance claims assistant, pick the minimal set of RAG types, draw the pipeline, and list the metrics that would prove each addition worth keeping.

**Answers.** 1) Hybrid (keyword matching), reranking, citation-aware with a groundedness check. 2) A relevance evaluator grades retrieved chunks; low scores trigger refinement or an alternative source such as web or another index. 3) More LLM calls, loops, tool use and non-determinism: higher cost, latency and attack surface. 4) The paper's Self-RAG learns when to retrieve and critiques passages and its own output with reflection tokens. 5) Data cannot be copied centrally (regulation, ownership, freshness) so queries go to the source systems. 6) Otherwise you cannot tell whether routing saved cost without hurting quality. Exercise: hybrid + rerank + citations + corrective grade; metrics: recall@k, groundedness, citation accuracy, p95 latency, cost per answer.

## 17. Further reading
- Original papers (verify titles on [arxiv.org](https://arxiv.org)): Self-RAG (Asai et al., 2023), Corrective RAG (Yan et al., 2024), Adaptive-RAG (Jeong et al., 2024), Speculative RAG (2024), RAG-Fusion
- Microsoft Azure AI Search documentation ([learn.microsoft.com/azure/search](https://learn.microsoft.com/azure/search), verify)
- Ragas documentation ([docs.ragas.io](https://docs.ragas.io), verify)

## 18. Gaps identified and filled
**Also covered:** grouping into families, symptom-to-fix table, source corrections for Self-RAG, Speculative RAG, Fusion and Sparse, diagrams for CRAG, adaptive/agentic, multi-hop, hybrid and hierarchical flows, cloud mapping, evaluation-first method.

---
**Previous:** [RAG project structure and code walkthrough](13-RAG-Project-Structure-and-Code.md) · **Next:** [Foundations and attack surface](15-AI-Security-Foundations-and-Attack-Surface.md) · [Learning path](../LEARNING-PATH.md)
