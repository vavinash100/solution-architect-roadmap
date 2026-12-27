# 13 RAG project structure and code walkthrough

**Step 136 of 204** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Organise a RAG project into modules.
- Understand each module's role: loader, chunker, embeddings, vector store, LLM, config.
- Run it locally and plan a cloud deployment.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[RAG documents](../TOPICS.md#rag-and-vector-databases); [Python](../01%20Start%20Here/03-Python-for-Cloud-and-AI-Engineers.md).

## 4. Why
The notes provide a project layout (config/settings.py, data/documents, loaders, chunking, embeddings, vector store, LLM, main.py), requirements.txt and a .env file, with Ollama as a local LLM option. Production structure, tests and deployment.

## 5. What it is
**Plain language.** A tidy folder layout where each file does one job, so the project can be tested and changed.
**Technical definition.** Layered modules with configuration from environment variables, dependency injection of the model and store, and a thin entry point.

**Analogy.** A workshop with labelled drawers. You find the hammer in the dark. If everything lies in one box, you can still work, until a second person wants to help.

## 6. How it works
```text
rag-project/
  config/settings.py      # reads .env
  data/documents/         # source files
  src/loader.py           # PDF/TXT/DOCX loading
  src/chunker.py          # splitting
  src/embeddings.py       # embedding model wrapper
  src/vector_store.py     # Chroma/FAISS wrapper with metadata filter
  src/llm.py              # OpenAI / Ollama / Azure wrapper
  src/pipeline.py         # ingest() and ask()
  main.py                 # CLI entry
  tests/  requirements.txt  .env.example  Dockerfile
```
![Animated diagram: 6. How it works](../images/09-13-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    main --> pipeline --> loader & chunker & embeddings & vstore[vector_store] & llm
    config[settings + .env] -.-> pipeline
```

</details>
Flow: ingest() loads → chunks → embeds → stores; ask(q) retrieves → builds prompt → calls LLM → prints answer and sources.

### Walk through it: why these pieces?
After three months, someone says: "We must change from Ollama to Azure." Look at what must be touched:

| Structure | What changes |
|---|---|
| Everything in one file of 600 lines | You search for every call, and you miss one |
| As shown above | One file, `src/llm.py`, and one line in the settings |

This works because the rest of the program knows only a small **promise**: "give me a text, and I return a text".
```python
from typing import Protocol


class ChatModel(Protocol):
    def answer(self, prompt: str) -> str: ...


class FakeModel:
    """For tests: no network, no cost, always the same answer."""
    def answer(self, prompt: str) -> str:
        return "not found" if "refund" not in prompt.lower() else "30 days [policy.pdf]"


def ask(question: str, context: list[str], model: ChatModel) -> str:
    joined = "\n".join(context)
    return model.answer(f"Answer only from this text:\n{joined}\n\nQuestion: {question}")


assert ask("How long?", ["Refund within 30 days"], FakeModel()) == "30 days [policy.pdf]"
```
The `FakeModel` is worth a lot. You can test the cutting, the searching and the prompt in milliseconds, without paying for a model.

**What to test without a model:** the pieces have the right size, a table is not cut in half, a document without a date is refused, a user without rights finds nothing.

## 7. Need and when to use it
Use this layout for prototypes and small services; move to a framework or managed service when scale or governance demands. **Avoid** committing `.env`.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Local LLM | Foundry Local (verify) | n/a | n/a | Ollama, llama.cpp |
| Hosting | Container Apps, App Service | ECS/Fargate, Lambda | Cloud Run | Docker Compose |
| Config/secrets | Key Vault, App Configuration | Secrets Manager, Parameter Store | Secret Manager | .env (local only), Vault |

Prototype locally (Ollama + Chroma), then swap `llm.py` and `vector_store.py` implementations for managed services without touching the pipeline.

## 9. How to use it (hands-on, Azure first)
1. `python -m venv .venv`, install pinned `requirements.txt`.
2. Copy `.env.example` to `.env` (placeholders such as `LLM_PROVIDER=ollama`, `OLLAMA_BASE_URL=http://localhost:11434`; never commit real keys).
3. Place documents in `data/documents/`; run `python main.py ingest`, then `python main.py ask "What is the refund policy?"`.
4. Containerise (Dockerfile) and deploy to Azure Container Apps; use managed identity and Key Vault instead of `.env`.
```python
# config/settings.py (sketch)
import os
LLM_PROVIDER = os.getenv('LLM_PROVIDER', 'ollama')
CHUNK_SIZE = int(os.getenv('CHUNK_SIZE', '500'))
```

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-13-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Dev[Local: Ollama + Chroma] -->|swap adapters| Prod[Cloud: Foundry + AI Search]
    Prod --> CI[CI: tests + eval] --> Deploy[Container Apps]
```

</details>

### Worked failure walkthrough: it worked until Tuesday
1. **What happened.** On Tuesday the project failed on the server. Nobody had changed the code.
2. **Why.** `requirements.txt` said only `langchain`, with no version. The server installed a new one that night, in which a function had a new name.
3. **Contain.** Go back to yesterday's container image. (There was one. Lucky.)
4. **Fix.** Write exact versions, best with a lock file, and update on purpose, with tests.
5. **Prevent.** Build once and move the **same image** from test to production. Never install on the production server.

**A second failure: ingesting twice.** Someone ran `ingest` a second time, and now every text was in the index twice. All five results were the same sentence. **Fix:** give each piece an id made from the file and its position, so that a second run replaces instead of adding.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Health endpoint; retries around LLM calls. |
| Security | Secrets outside the repo; pinned dependencies. |
| Cost Optimization | Cache embeddings; pick model size deliberately. |
| Operational Excellence | Tests for loaders/chunkers; structured logs. |
| Performance Efficiency | Batch ingestion. |

## 12. Security, governance and cost
`.gitignore` for `.env` and data; scan dependencies; do not index sensitive files by accident (allow-list folders).

## 13. Common pitfalls and anti-patterns
- Business logic in main.py.
- Hard-coded model names.
- Unpinned requirements.
- No tests for chunking.

## 14. Solution Architect decision lens
**Trade-offs:** speed of prototype vs maintainability. **Stakeholder questions:** Who will operate it? Where do secrets live? **Checklist:** [ ] adapters [ ] tests [ ] pinned deps [ ] secrets [ ] container.

## 15. Glossary
- **Module:** a reusable building block of code.
- **Adapter:** a small piece that connects two things that do not fit.
- **Dependency injection:** parts receive what they need from outside instead of creating it.
- **`.env`:** a local file with settings and secrets; never commit it.
- **requirements.txt:** the list of Python libraries and versions.
- **Ollama:** a tool for running models on your own computer.
- **Virtual environment:** a private set of libraries for one project.

## 16. Self-check questions and an exercise
1. Why wrap the vector store in a module?
2. Where should secrets live in production?
3. What does ingest() do?

**Exercise.** Add a `delete_document(source)` function and describe the tests.

**Answers.** 1) Swap implementations without changing the pipeline. 2) Key Vault with managed identity. 3) Load, chunk, embed and store documents. Exercise: delete by metadata filter; test that queries no longer return the document.

## 17. Further reading
- Chroma documentation; Ollama documentation (verify)

- [Develop a RAG solution, a design guide](https://learn.microsoft.com/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide) (Azure Architecture Center, verify).

## 18. Gaps identified and filled
**Also covered:** adapters, deployment, security.

---
**Previous:** [Advanced retrieval, evaluation and optimisation](12-Advanced-Retrieval-Evaluation-and-Optimisation.md) · **Next:** [Types of RAG systems (25 variants)](14-Types-of-RAG-Systems.md) · [Learning path](../LEARNING-PATH.md)
