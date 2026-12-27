# 03 Python for cloud and AI engineers

**Step 3 of 204** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 4 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Use core Python: types, control flow, functions, collections, modules, files, errors.
- Set up virtual environments and dependencies.
- Write small, testable scripts for cloud and AI work.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
None.

## 4. Why
This document covers variables, operators, conditions, loops, functions, strings, lists, tuples, sets, dictionaries, modules/packages, file handling and exceptions. Python is the main language for automation, data and AI, so an architect should read and review it fluently.

## 5. What it is
**Plain language.** A readable general-purpose programming language.
**Technical definition.** Dynamically typed, interpreted language; core types `int`, `float`, `str`, `bool`, `list`, `tuple`, `set`, `dict`; functions, classes, modules, context managers, type hints, `venv`/`pip`.

## 6. How it works
![Animated diagram: 6. How it works](../images/01-03-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Src[script.py] --> Interp[Python interpreter] --> Libs[Standard library + packages from pip]
    Venv[.venv isolates dependencies] -.-> Interp
```

</details>
1. Create `python -m venv .venv`; activate; `pip install -r requirements.txt`.
2. Write functions with type hints and docstrings.
3. Handle errors with `try/except`; use `with` for files.
4. Test with `pytest`; format with `ruff`/`black` (verify tool choice).

## 7. Need and when to use it
Use Python for automation, data, AI, APIs (FastAPI), Azure SDK scripts. **Avoid** for ultra-low-latency or CPU-heavy inner loops without native extensions.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Cloud SDK | azure-identity, azure-storage-blob, azure-mgmt-* | boto3 | google-cloud-* | Terraform for infrastructure |
| Serverless Python | Azure Functions | Lambda | Cloud Functions | OpenFaaS |
| Package/env | pip + venv, uv (verify) | same | same | poetry, conda |

Language choice is rarely cloud-specific; choose by team skill. Use managed identity credentials (`DefaultAzureCredential`) rather than keys.

## 9. How to use it (hands-on, Azure first)
```python
from azure.identity import DefaultAzureCredential
from azure.storage.blob import BlobServiceClient
cred = DefaultAzureCredential()           # uses managed identity or az login
svc = BlobServiceClient('https://<account>.blob.core.windows.net', credential=cred)
for c in svc.list_containers(): print(c.name)
```
1. `az login`, then run the script.
2. Add `try/except` around calls; log errors.
3. Put dependencies in `requirements.txt` (pinned).
- AWS: `boto3.client('s3')`. GCP: `storage.Client()`.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-03-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Timer[Timer trigger] --> Fn[Azure Function in Python] --> Blob[(Blob)] 
    Fn --> KV[Key Vault via managed identity]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Retries and idempotent scripts. |
| Security | No secrets in code; managed identity. |
| Cost Optimization | Small images, scale-to-zero. |
| Operational Excellence | Logging, tests, linting. |
| Performance Efficiency | Use async or vectorised libraries for I/O/CPU. |

## 12. Security, governance and cost
Pin and scan dependencies; avoid `eval`/`pickle` on untrusted input; never commit `.env`.

## 13. Common pitfalls and anti-patterns
- Mutable default arguments.
- Global dependencies instead of venvs.
- Bare `except:`.
- Hard-coded secrets.

## 14. Solution Architect decision lens
**Trade-offs:** speed of development vs runtime performance. **Stakeholder questions:** Who maintains the code? Which runtime and version are supported? **Checklist:** [ ] venv [ ] pinned deps [ ] tests [ ] managed identity [ ] logging.

## 15. Glossary
- Interpreter; virtual environment; list; dict; set; tuple; comprehension; decorator; context manager; type hint.

## 16. Self-check questions and an exercise
1. List vs tuple?
2. Why use `with open()`?
3. What is a virtual environment for?

**Exercise.** Write a script listing blobs larger than 100 MB in a container.

**Answers.** 1) Mutable vs immutable. 2) Ensures the file closes. 3) Isolates dependency versions per project. Exercise: iterate `container.list_blobs()`, filter on `size`, print names.

## 17. Further reading
- docs.python.org tutorial
- Azure SDK for Python docs (verify)

## 18. Gaps identified and filled
**Also covered:** Azure SDK usage, environments, security.

---
**Previous:** [Git and collaboration workflows](02-Git-and-Collaboration-Workflows.md) · **Next:** [SQL and relational databases (MySQL)](04-SQL-and-Relational-Databases-MySQL.md) · [Learning path](../LEARNING-PATH.md)
