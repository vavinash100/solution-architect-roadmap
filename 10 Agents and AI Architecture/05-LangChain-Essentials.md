# 05 LangChain essentials

**Step 149 of 204** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 4 h


> Information reflects December 2026. Azure first. Agent frameworks change fast: every API shown is a sketch (verify against current docs).

## 1. Title and learning goals
- Use models, prompts, chains, memory, tools and retrievers.
- Build a RAG chain.
- Know where LangChain fits and its trade-offs.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[RAG fundamentals and pipeline](../09%20AI%20Foundations%20and%20RAG/10-RAG-Fundamentals-and-Pipeline.md); basic Python.

## 4. Why
This document covers setup, LLM integrations, prompts, chains, agents, memory, tools, document loaders, text splitters, embeddings, RAG applications and best practices. Version churn: LangChain APIs have changed repeatedly; stable chains today are built with the LCEL pipe syntax and agents with LangGraph (verify current guidance).

## 5. What it is
**Plain language.** A toolkit of building blocks for apps that call language models.
**Technical definition.** Open-source framework with abstractions: *chat models*, *prompt templates*, *output parsers*, *runnables/LCEL* (compose with `|`), *retrievers*, *document loaders*, *text splitters*, *vector store integrations*, *tools*, *memory/checkpointing*.

**Analogy.** A box of building bricks. You get wheels, windows and doors, and you build a car quickly. If you need a very special car, the ready-made bricks can be in your way. Both experiences are normal with LangChain.

## 6. How it works
![Animated diagram: 6. How it works](../images/10-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    L[Loader] --> S[Splitter] --> E[Embeddings] --> V[(Vector store)]
    Q[Question] --> R[Retriever from V] --> P[Prompt template] --> M[Chat model] --> O[Output parser] --> A[Answer]
```

</details>
```python
# LCEL sketch (verify imports for your version)
chain = prompt | llm | StrOutputParser()
rag = {'context': retriever, 'question': RunnablePassthrough()} | prompt | llm | StrOutputParser()
print(rag.invoke('What is our refund policy?'))
```

### Walk through it: what does the `|` do?
In LangChain you read `prompt | model | parser`. The idea behind it is simple: the result of one step is the input of the next. Here it is in plain Python, with no library:
```python
from functools import reduce


def chain(*steps):
    return lambda value: reduce(lambda current, step: step(current), steps, value)


def prompt(question):
    return f"Answer in one word. Question: {question}"


def fake_model(text):
    return {"content": " Paris \n", "tokens": 14}


def parser(message):
    return message["content"].strip()


ask = chain(prompt, fake_model, parser)
print(ask("What is the capital of France?"))
```
```text
Paris
```
LangChain adds to this what you need in real projects: streaming, retries, parallel steps, and connections to many models and databases.

**When is it worth it?**

| Situation | Suggestion |
|---|---|
| One call to one model | Use the provider's own library |
| A quick experiment with RAG | LangChain saves days |
| You want to change models easily | LangChain, or a small wrapper of your own |
| Steps with loops, waiting and approvals | LangGraph ([LangGraph: stateful agent workflows](06-LangGraph-Stateful-Agent-Workflows.md)) |
| A .NET team | Microsoft Agent Framework ([Semantic Kernel: Microsoft's SDK for AI orchestration, and its path to Microsoft Agent Framework](07-Semantic-Kernel-and-Microsoft-Agent-Framework.md)) |

## 7. Need and when to use it
Use for fast prototyping and when you need many integrations. **Avoid** when a few direct SDK calls are clearer, or when abstractions hide behaviour you must control.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Orchestration framework | Semantic Kernel, Microsoft Agent Framework | Strands (verify) | ADK (verify) | LangChain, LlamaIndex, Haystack |
| Tracing | App Insights/OpenTelemetry | CloudWatch | Cloud Trace | LangSmith, Langfuse |
| Model access | Foundry SDK (Azure OpenAI) | Bedrock | Gemini Enterprise Agent Platform (formerly Vertex AI) | OpenAI-compatible APIs |

Choose Semantic Kernel/Agent Framework for .NET and Azure-first teams; LangChain/LangGraph for Python ecosystems and portability.

## 9. How to use it (hands-on, Azure first)
1. `pip install langchain langchain-openai langchain-community chromadb` (pin versions; verify package names).
2. Authenticate with Entra ID or key from Key Vault (never hard-code).
3. Build the RAG chain above; load PDFs with a loader, split with `RecursiveCharacterTextSplitter`.
4. Add tracing; test with your golden questions.
- Azure: `AzureChatOpenAI`/Foundry integration (verify class names).

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/10-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    API[FastAPI] --> Chain[LangChain RAG chain] --> AIS[(Azure AI Search)]
    Chain --> LLM[Foundry model]
    Chain --> Trace[Tracing]
```

</details>

### Worked failure walkthrough: twelve layers and one missing word
1. **What happened.** The answers suddenly became worse. The program had no error.
2. **The search took two days.** The team looked at the prompt in the code, and it was fine. But that is a *template*. What does the model **really** receive?
3. **Turn on tracing.** It shows each step with input and output. The context was empty: the search returned nothing, and the chain sent the prompt anyway.
4. **Why.** After an update a filter field had a new name. The search found zero texts and did not complain.
5. **Fix.** If the search finds nothing, stop and answer "I found nothing about this."
6. **Prevent.** Tracing from the first day. Exact versions of all packages. A test that checks that at least one text is found for each of ten known questions.

**The lesson for every framework:** you must be able to see the final text that goes to the model. If you cannot, you are guessing.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Pin versions; handle API errors. |
| Security | Validate tools and inputs. |
| Cost Optimization | Avoid hidden extra LLM calls (cost). |
| Operational Excellence | Tracing; tests. |
| Performance Efficiency | Cache and batch. |

## 12. Security, governance and cost
Community integrations are third-party code: review dependencies; do not pass secrets in prompts or logs.

## 13. Common pitfalls and anti-patterns
- Unpinned versions.
- Deep abstraction stacks hard to debug.
- Legacy `ConversationChain` style code from old tutorials.
- Using agents where a chain is enough.

## 14. Solution Architect decision lens
**Trade-offs:** speed vs control. **Stakeholder questions:** Team skills? Need portability? Support lifetime of framework? **Checklist:** [ ] pinned versions [ ] tracing [ ] tests [ ] exit path from framework.

## 15. Glossary
- **Chain:** fixed steps, one after another.
- **Runnable:** LangChain's common interface for a step.
- **LCEL:** LangChain's way of joining steps.
- **Retriever:** the part that finds documents.
- **Loader:** reads documents from a source.
- **Splitter:** cuts documents into chunks.
- **Output parser:** turns the model's text into structured data.
- **Tool:** a function that a model may ask to use.
- **Checkpoint:** the saved position up to which work is done.

## 16. Self-check questions and an exercise
1. What does `|` do in LCEL?
2. Which component splits documents?
3. Why pin versions?

**Exercise.** Convert the project in [RAG project structure and code walkthrough](../09%20AI%20Foundations%20and%20RAG/13-RAG-Project-Structure-and-Code.md) to LangChain components.

**Answers.** 1) Pipes the output of one runnable into the next. 2) Text splitter. 3) APIs change often. Exercise: loader→splitter→embeddings→Chroma→retriever→chain; keep settings module.

## 17. Further reading
- [python.langchain.com](https://python.langchain.com) documentation (verify)
- LangChain GitHub releases
- [LangChain documentation](https://docs.langchain.com/) (verify).

## 18. Gaps identified and filled
**Also covered:** version caveats, alternatives, security.

---
**Previous:** [Multi-agent systems](04-Multi-Agent-Systems.md) · **Next:** [LangGraph: stateful agent workflows](06-LangGraph-Stateful-Agent-Workflows.md) · [Learning path](../LEARNING-PATH.md)
