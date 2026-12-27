# 27 The modern AI ecosystem: a tool map for Solution Architects

**Step 183 of 218** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 3 h


> Information reflects December 2026. two infographics you added (Top 6 API Architecture Styles; The Modern AI Ecosystem: Tools). Tool lists change monthly: I did not web-check each product, so names, features and licences marked "verify" must be confirmed before you rely on them. No prices or limits are stated. Companion to [LLM application architecture and RAG](01-LLM-Application-Architecture-and-RAG.md), [Agent patterns and orchestration](20-Agent-Patterns-and-Orchestration.md) and [LLMOps, evaluation and responsible AI](21-LLMOps-Evaluation-and-Responsible-AI.md).

## 1. Title and learning goals
- Place the 100+ tools into 11 layers and know what each layer does.
- Choose a tool per layer using architecture criteria, not popularity.
- Map each layer to Azure, AWS and GCP managed services and spot what the picture leaves out.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[LLM application architecture and RAG](01-LLM-Application-Architecture-and-RAG.md). Helpful: [MCP folder](../TOPICS.md#mcp).

## 4. Why
The AI tool landscape changes monthly; names go stale, layers do not. An architect who knows the *layers* can evaluate any new tool in minutes: what job does it do, what does it replace, what does it need around it. A tool map lists tools per layer but not the choosing criteria, the cloud-native equivalents or the non-functional concerns: this document adds them.

## 5. What it is
**City analogy (novice).** An AI system is a small city: the **LLM** is the power plant, **embeddings and vector databases** are the library catalogue, **RAG frameworks** are the librarians, **agents** are the workers, **MCP** is the standard plug socket, **memory** is each worker's notebook, **automation** is the bus timetable, **security** is the police and **observability** is the CCTV control room.

**The 11 layers, with what each does.**
| Layer | Job in the system | Example tools |
|---|---|---|
| LLM | Generates and reasons over text/images/code; hosted API or self-hosted | OpenAI GPT, Anthropic Claude, Google Gemini, Meta Llama, Mistral AI, Cohere, Hugging Face, Ollama, vLLM |
| Agentic AI | Frameworks to plan, call tools and coordinate several agents | LangGraph, CrewAI, Microsoft Agent Framework, LlamaIndex Workflows, AWS Strands Agents, CAMEL, Agno |
| RAG | Ground answers in your data: load, chunk, retrieve, generate | LangChain, LlamaIndex, Haystack, DSPy, RAGFlow, GraphRAG, Unstructured, EmbedChain |
| Embedding | Turn text into vectors for similarity search | OpenAI Embeddings, Cohere Embed, Voyage AI, Sentence Transformers, BGE, Google Vertex AI Embeddings, Azure OpenAI Embeddings |
| MCP | Standard way for models to use tools and data | MCP SDK, FastMCP, MCP Registry, GitHub, Slack, PostgreSQL, Google Drive and Filesystem MCP servers |
| AI Security | Guardrails: filter inputs/outputs, detect injection, PII, jailbreaks | NVIDIA NeMo Guardrails, Guardrails AI, Microsoft Presidio, Lakera Guard, Prompt Security, Protect AI, Azure AI Content Safety, AWS Bedrock Guardrails |
| Observability | Trace, evaluate and monitor LLM calls and agents | LangSmith, Langfuse, Arize Phoenix, Weights & Biases Weave, TruLens, Ragas, Promptfoo, Helicone |
| Memory | Remember across turns and sessions | Mem0, Zep, Letta, LangGraph memory, Redis, PostgreSQL, Neo4j, Chroma |
| AI Agent | Build and host agents on a platform SDK | OpenAI Agents SDK, LangChain Agents, PydanticAI, Semantic Kernel, Google ADK, Amazon Bedrock AgentCore, Microsoft Foundry Agent Service |
| Automation | Run workflows and schedules around AI steps | n8n, Zapier, Make, Microsoft Power Automate, Temporal, Apache Airflow, Prefect, Kestra, Pipedream |
| Vector database | Store and search embeddings | Pinecone, Weaviate, Qdrant, Milvus, Chroma, pgvector, Elasticsearch, Redis, MongoDB Atlas Vector Search |

**Reading the picture critically.** Some tools appear in several layers (Redis, PostgreSQL, Chroma, LangChain): a tool is a *product*, a layer is a *job*. 'Agentic AI' (frameworks) and 'AI Agent' (platform SDKs/services) overlap; treat the first as orchestration libraries and the second as vendor agent runtimes. 'Automation' mixes no-code tools (Zapier, Make, n8n), durable-execution engines (Temporal) and data orchestrators (Airflow, Prefect, Kestra).

## 6. How it works
**1. The layers in one request.**
![Animated diagram: 6. How it works](../images/10-27-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U[User or app] --> G[AI security: input guardrails, PII masking]
    G --> A[Agent or RAG orchestrator: LangGraph, Semantic Kernel, Agent Framework]
    A --> M[Memory: session and long-term]
    A --> R[RAG: query embedding then vector search]
    R --> E[Embedding model] --> V[(Vector database)]
    A --> T[MCP client calls tools and data via MCP servers]
    A --> L[LLM: hosted API or self-hosted vLLM, Ollama]
    L --> O[AI security: output guardrails]
    O --> U
    A -.traces, cost, eval scores.-> OB[Observability: Langfuse, Phoenix, LangSmith, Azure Monitor]
    AUTO[Automation: Temporal, Airflow, Power Automate] -.schedule and trigger.-> A
```

</details>
**2. Ingestion path (offline).**
![Animated diagram: 6. How it works](../images/10-27-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Src[Documents, PDFs, wikis] --> Parse[Parse: Unstructured, Document Intelligence] --> Chunk[Chunk] --> Emb[Embedding model] --> VDB[(Vector DB + metadata)]
    Chunk -.optional.-> KG[Knowledge graph: GraphRAG, Neo4j]
```

</details>
**3. Where Azure, AWS and GCP sit in the same picture.**
![Animated diagram: 6. How it works](../images/10-27-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph Azure
        AF[Microsoft Foundry: models + Agent Service] --- AS[Azure AI Search] --- CS[Azure AI Content Safety] --- AM[Azure Monitor + Application Insights]
    end
    subgraph AWS
        BR[Bedrock: models + Agents + Guardrails] --- KB[Knowledge Bases + OpenSearch] --- CW[CloudWatch]
    end
    subgraph GCP
        VA[Vertex AI: models + Agent Builder + ADK] --- VS[Vector Search] --- CL[Cloud Logging and Monitoring]
    end
```

</details>
**4. Choosing a tool inside a layer: seven criteria.** (1) Does it solve the job or just wrap it? (2) Hosting: SaaS, self-host, in your tenant? (3) Data residency and privacy terms. (4) Licence (open source type) and vendor lock-in. (5) Maturity: release cadence, community, enterprise support. (6) Integration with your identity, network and monitoring. (7) Total cost, including the people who run it.

## 7. Need and when to use it
**Use a framework** (LangGraph, Semantic Kernel, Microsoft Agent Framework, Strands) when the workflow has several steps, tools or agents; **call the model API directly** for a single prompt. **Use a managed vector service** (Azure AI Search, OpenSearch, Vertex Vector Search) when you need hybrid search, security trimming and operations handled; **use pgvector** when data is modest and already in PostgreSQL; **use a dedicated vector DB** (Qdrant, Milvus, Weaviate, Pinecone) when scale or features demand it. **Use guardrails at both ends** for any user-facing system. **Use observability from day one**: you cannot improve what you cannot trace. **Self-host models** (vLLM, Ollama) for privacy, cost control at volume or offline use; **use hosted models** for quality and speed to market. **Avoid** stacking five frameworks for one prototype, or choosing by GitHub stars alone.

**Quick chooser.**
![Animated diagram: 7. Need and when to use it](../images/10-27-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Need] --> Q1{Mostly Microsoft estate?}
    Q1 -->|yes| MS[Microsoft Foundry + Azure AI Search + Semantic Kernel or Agent Framework + Content Safety + App Insights]
    Q1 -->|no| Q2{Mostly AWS?}
    Q2 -->|yes| AW[Bedrock + Knowledge Bases + Strands + Guardrails + CloudWatch]
    Q2 -->|no| Q3{Mostly GCP?}
    Q3 -->|yes| GC[Vertex AI + Vector Search + ADK + Model Armor or safety filters, verify + Cloud Monitoring]
    Q3 -->|no or multi-cloud| OSS[Open stack: LangGraph + Qdrant or pgvector + Langfuse + NeMo Guardrails + vLLM]
```

</details>

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| LLM access | Microsoft Foundry models (Azure OpenAI and partner models, verify catalogue) | Amazon Bedrock | Vertex AI Model Garden | OpenAI and Anthropic APIs, Hugging Face, Ollama, vLLM self-hosted |
| Agent frameworks and runtimes | Semantic Kernel, Microsoft Agent Framework, AutoGen lineage, Microsoft Foundry Agent Service | Strands Agents, Amazon Bedrock AgentCore | Agent Development Kit (ADK), Gemini Enterprise Agent Platform (formerly Vertex AI) | LangGraph, CrewAI, LlamaIndex Workflows, PydanticAI, OpenAI Agents SDK |
| RAG and search | Azure AI Search, Document Intelligence, Foundry IQ (verify) | Bedrock Knowledge Bases, OpenSearch, Kendra (verify) | Vertex AI Search, RAG Engine (verify) | LangChain, LlamaIndex, Haystack, DSPy, RAGFlow, GraphRAG |
| Embeddings | Azure OpenAI embeddings | Titan Embeddings, Cohere on Bedrock | Vertex AI embeddings | Voyage AI, Cohere Embed, BGE, Sentence Transformers |
| Vector database | Azure AI Search, Cosmos DB vector search, PostgreSQL pgvector, Azure Managed Redis | OpenSearch Serverless, Aurora/RDS pgvector, MemoryDB, S3 Vectors (verify) | Vertex AI Vector Search, AlloyDB/Cloud SQL pgvector, Memorystore | Pinecone, Weaviate, Qdrant, Milvus, Chroma, Elasticsearch, MongoDB Atlas |
| AI security | Azure AI Content Safety, Prompt Shields, Microsoft Presidio, Defender for Cloud AI protection (verify) | Bedrock Guardrails, Macie for PII | Model Armor, Sensitive Data Protection (verify) | NeMo Guardrails, Guardrails AI, Lakera, Protect AI, Prompt Security |
| Observability and evaluation | Azure Monitor, Application Insights, Foundry tracing and evaluations | CloudWatch, X-Ray, Bedrock evaluations and model invocation logging | Cloud Logging, Trace, Vertex AI evaluation | Langfuse, Arize Phoenix, LangSmith, W&B Weave, TruLens, Ragas, Promptfoo, Helicone |
| Memory | Cosmos DB, Redis, Azure AI Search, Foundry agent threads (verify) | AgentCore Memory (verify), DynamoDB, ElastiCache | Firestore, Memorystore, Vertex AI memory features (verify) | Mem0, Zep, Letta, Neo4j, PostgreSQL |
| Automation and orchestration | Logic Apps, Power Automate, Durable Functions, Data Factory, Fabric pipelines | Step Functions, EventBridge, MWAA (managed Airflow) | Workflows, Cloud Composer (Airflow), Cloud Scheduler | n8n, Zapier, Make, Temporal, Airflow, Prefect, Kestra, Pipedream |
| MCP | API Management exposing APIs as MCP, Azure MCP Server, Foundry MCP support (verify) | Bedrock AgentCore gateway MCP support (verify) | Cloud Run hosted MCP servers, Apigee MCP (verify) | MCP SDKs, FastMCP, community servers (review before trusting) |

**Choose Azure** when identity, data and governance already live in Microsoft: one tenant boundary, Entra ID and Private Link for AI, Purview and Defender coverage. **Choose AWS** for the broadest managed model catalogue under one API (Bedrock) and deep integration with existing AWS data. **Choose GCP** for Gemini and BigQuery-centred analytics. **Choose open source** for portability, but budget for operating it. Keep the model, retrieval and tool interfaces behind your own abstraction so any layer can be swapped.

## 9. How to use it (hands-on, Azure first)
1. **Map your use case to layers:** for a document Q&A bot, write one line per layer (model, embedding, vector store, orchestrator, guardrails, observability) and name the managed service and the open-source alternative.
2. **Minimal Azure build:** Microsoft Foundry project with a chat model and embedding model deployment (placeholders `<resource>`, `<deployment>`), Azure AI Search index with vector field, a small Python app using Semantic Kernel or direct SDK calls.
3. **Add guardrails:** call Azure AI Content Safety (or Prompt Shields) on input and output; test with a prompt-injection sample and a PII sample.
4. **Add observability:** emit OpenTelemetry traces to Application Insights; or run Langfuse locally in Docker (verify image/compose file) and compare the trace view.
5. **Add memory:** store conversation summaries per user id in Cosmos DB or Redis with a time-to-live; test deletion on request (privacy).
6. **Swap a layer:** replace Azure AI Search with pgvector and measure answer quality on 20 test questions: this proves your abstraction works.
7. **Automate:** schedule re-indexing with Logic Apps or Airflow; alert on failures.
- AWS: Bedrock + Knowledge Bases + Guardrails + CloudWatch. GCP: Vertex AI + Vector Search + Cloud Monitoring.

## 10. Architecture patterns and a reference scenario
**Reference scenario: enterprise knowledge assistant.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/10-27-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Staff[Staff in Teams or web] -->|Entra ID SSO| App[Assistant API on Container Apps]
    App --> Guard[Content Safety + Presidio]
    App --> Orch[Orchestrator: Semantic Kernel]
    Orch --> Mem[(Cosmos DB memory)]
    Orch --> Search[Azure AI Search: hybrid + security trimming]
    Orch --> MCP[MCP servers for ticketing and CRM, behind API Management]
    Orch --> LLM[Foundry model deployment via Private Link]
    Ingest[Logic Apps + Document Intelligence] --> Search
    App -.OpenTelemetry.-> Mon[Application Insights + evaluation dashboards]
```

</details>
Patterns: *gateway for models* (central logging, quotas, key hiding), *retrieval with security trimming*, *guardrails on both sides*, *evaluation in CI*, *tool access via MCP with least privilege*.

### Worked failure walkthrough: seven tools in three months
1. **What happened.** The team followed every new trend: a new framework in January, another in February, a third in March. Each time, the assistant was built again.
2. **Signal.** After a quarter there are three half-finished versions, and no user has seen one of them.
3. **Why.** The question was "which tool is the best?" and not "what do our users need next?"
4. **Fix.** Choose one for each task and keep it for half a year. Exceptions need a reason that a **user** would understand.
5. **Prevent.** Protect what lasts: your data, your test questions and your instructions, in simple formats. They survive every tool. With 50 test questions, you can also compare a new tool in one afternoon, and then decide calmly.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Model and region fallback, retry with backoff, queue long jobs, health checks for vector store and model endpoints. |
| Security | Private endpoints, managed identity, content filters, data classification, prompt-injection defences, MCP server vetting. |
| Cost Optimization | Token spend dominates: cache, route simple tasks to small models, cap context; vector storage and egress add cost (check current pricing). |
| Operational Excellence | Version prompts, models and indexes; trace every request; evaluation gates; incident runbooks for bad outputs. |
| Performance Efficiency | Batch embeddings, hybrid search, right-size models, stream responses. |

## 12. Security, governance and cost
Treat every tool and MCP server as code that can act: allow-list, least privilege, human approval for risky actions ([MCP security](14-MCP-Security.md)). Keep secrets in Key Vault, not prompts. Mask PII before logging. Check each open-source tool's licence, maintenance and supply-chain health (SCA, pinned versions). Log prompts and outputs only under a retention and access policy.

## 13. Common pitfalls and anti-patterns
- Choosing tools before defining the use case and quality target.
- Stacking multiple frameworks that do the same job.
- No evaluation set, so no way to tell if a swap helped.
- Treating memory as a dump of everything (privacy and drift).
- Adopting unvetted MCP servers.
- Locking prompt and retrieval code to one vendor SDK.

## 14. Solution Architect decision lens
**Trade-offs:** speed and capability vs control and portability: managed services ship faster; open source gives flexibility at an operating cost. **Stakeholder questions:** Which data can leave our boundary? Quality target and test set? Who operates it at 3 a.m.? What is the exit plan per layer? **Checklist:** [ ] layers named [ ] one tool per layer justified [ ] guardrails both sides [ ] tracing and eval in place [ ] memory and retention policy [ ] cost per request estimated [ ] swap path documented.

## 15. Glossary
- **LLM:** large language model.
- **Embedding:** a list of numbers that stands for meaning; similar things have similar numbers.
- **Vector database:** a database that finds items with similar meaning.
- **RAG:** retrieval-augmented generation: find the right text first, then let the model answer from it.
- **GraphRAG:** RAG that also uses a graph of connected facts.
- **Agent:** a program in which a model chooses steps and uses tools to reach a goal.
- **Orchestration:** directing several steps or services.
- **MCP:** an open standard for connecting AI applications to tools and data.
- **Guardrails:** a check that stops unsafe input, output or actions.
- **Prompt injection:** for example, a web page that says "ignore your rules".
- **PII:** personal data that points to one person.
- **Observability:** being able to see from outside what happens inside.
- **Trace:** the record of every step in one run: prompts, tool calls and results.
- **Evaluation:** measuring quality with a fixed set of tests.
- **Memory (short-term, long-term):** what an agent keeps within one task, and between tasks.
- **Durable execution:** work that continues where it stopped after a crash.
- **Hybrid search:** searching by words and by meaning together.
- **Reranking:** a second, more careful sorting of the first results.

## 16. Self-check questions and an exercise
1. Which layers does a customer-support chatbot need at minimum?
2. Why can Redis appear under both Memory and Vector Database?
3. When would you pick pgvector over a dedicated vector database?
4. Why log traces from the first prototype?
5. What is the difference between Agentic AI frameworks and AI Agent platforms in the picture?
6. Which layer would you add that the picture omits?

**Exercise.** Draw the layer diagram for an HR policy assistant, pick one Azure-native and one open-source option per layer, and list three risks with mitigations.

**Answers.** 1) LLM, embedding + vector store (if grounded), orchestration, guardrails, observability; memory and MCP optional. 2) It is a product serving different jobs: cache and session store vs vector index. 3) Modest data volume already in PostgreSQL, wanting one system, transactions and simple operations. 4) Debugging, cost and quality baselines all need traces; retrofitting is painful. 5) Frameworks are libraries you host (LangGraph, CrewAI); platforms are vendor-run agent runtimes (Amazon Bedrock AgentCore, Foundry Agent Service). 6) Evaluation/test data, identity and access control, data governance (Purview), cost management, model gateway. Exercise: see reference scenario; risks: injection, data leakage, stale index.

## 17. Further reading
- Microsoft: Microsoft Foundry, Azure AI Search and Content Safety documentation (learn.microsoft.com, verify)
- Model Context Protocol ([modelcontextprotocol.io](https://modelcontextprotocol.io))
- OWASP Top 10 for LLM Applications ([genai.owasp.org](https://genai.owasp.org))
- NIST AI Risk Management Framework ([nist.gov/itl/ai-risk-management-framework](https://nist.gov/itl/ai-risk-management-framework))

## 18. Gaps identified and filled
**Also covered:** layer-by-layer purpose, selection criteria, Azure/AWS/GCP equivalents, critique of overlaps, layers the picture omits (evaluation data, gateway, identity, governance, cost), hands-on and reference architecture. Tools not previously in this learning set (for example Mem0, Zep, Letta, DSPy, GraphRAG, RAGFlow, Helicone, Arize Phoenix, Kestra, Prefect, Zapier, Make, Voyage AI, Sentence Transformers) are placed here at overview level only.

---
**Previous:** [Testing AI agents with evals: traces, graders, trials and release gates](26-Testing-AI-Agents-with-Evals.md) · **Next:** [AIDLC: the AI development lifecycle](28-AI-Development-Lifecycle-AIDLC.md) · [Learning path](../LEARNING-PATH.md)
