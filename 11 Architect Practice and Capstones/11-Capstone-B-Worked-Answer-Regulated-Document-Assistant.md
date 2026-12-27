# 11 Capstone B worked answer: regulated document assistant

**Step 196 of 218** · [Stage 11: Architect practice and capstones](../LEARNING-PATH.md#stage-11-architect-practice-and-capstones) · about 4 h


> Information reflects December 2026. Azure first. This is **one good answer, not the only one**. The customer is fictional and every number is a stated assumption. This is a design exercise, not legal or clinical advice.

## 1. Title and learning goals
- Design a retrieval-augmented generation (RAG) assistant where wrong or leaked answers cause harm.
- Turn "it must be safe" into tests, limits and named owners.

## 2. Level path
- **Novice:** sections 4 to 6. **Practitioner:** 7 to 11. **Architect:** 10 to 14.

## 3. Prerequisites
[RAG in production](../09%20AI%20Foundations%20and%20RAG/21-RAG-in-Production-Security-and-Operations.md), [evals](../10%20Agents%20and%20AI%20Architecture/25-AI-Evals-Azure-AWS-GCP-Ragas-DeepEval.md) and [compliance](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/13-Compliance-Privacy-and-Data-Residency.md).

## 4. Why
**The brief.** A healthcare provider wants an assistant over clinical guidelines and internal policies. Data stays in the region, and staff may only see documents they are allowed to open.

| Question | Assumption |
|---|---|
| Does it use patient records? | **No.** Guidelines and policies only in version one |
| Does it give treatment decisions? | No. It finds and quotes guidance; the clinician decides |
| How many users? | 4,000 staff, about 6 questions each per day |
| Who owns each document? | A named clinical or policy owner |
| What if there is no answer? | Say so and show the contact |

**The most valuable decision is the scope.** Leaving patient data out removes the largest risk and shortens approval.

## 5. What it is
| Quality | Target |
|---|---|
| Data location | Storage, search and model processing in the approved region |
| Access | Zero results from documents the user cannot open |
| Groundedness | At least 95% of test answers fully supported by the cited passage |
| Refusal | At least 95% correct "not found" on questions with no answer |
| Speed | First words within 3 seconds for 95% of questions |
| Freshness | A withdrawn guideline disappears from answers within 1 hour |

**Capacity estimate.** 4,000 × 6 is 24,000 questions a day. If 20% arrive in the busiest hour, that is about 1.3 a second. With 4,500 input and 400 output tokens each, a day uses about 108 million input and 9.6 million output tokens. Load is small; **quality and permission** are the hard parts.

## 6. How it works
![Animated diagram: A safe answer path](../images/11-11-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Clinician] --> A[Assistant] -->|user groups as filter| S[(AI Search)]
    S -->|permitted passages| M[Model in region] --> G{Grounded and safe?}
    G -->|yes| R[Answer with source and date]
    G -->|no| N[Not found, show contact]
    G --> L[(Audit log)]
```
</details>

1. The user signs in with Entra ID. The API checks the token.
2. The API reads the user's groups on the server. It never accepts groups sent by the browser.
3. Search combines keyword and vector search, **filtered by those groups**.
4. The model receives a few passages and must cite them.
5. A check compares the answer with the passages. If support is weak, the user sees "not found" and the closest documents.
6. Question, document ids, versions and result are logged.

## 7. Need and when to use it
| Option | Fits when | Here |
|---|---|---|
| Better search only | Users can read the document themselves | Release first: useful in weeks |
| **RAG with citations** | Answers are spread over long documents | Chosen |
| Fine-tuning | A style or format is needed | No: it does not give fresh facts or permissions |
| Agent that acts | A task must be completed | No: not needed, more risk |

## 8. Alternatives comparison
| Part | Azure (chosen) | AWS | GCP | Self-hosted |
|---|---|---|---|---|
| Model | Microsoft Foundry, regional deployment | Amazon Bedrock | Gemini Enterprise Agent Platform (formerly Vertex AI) | Open model on GPUs |
| Search | Azure AI Search | OpenSearch, Bedrock Knowledge Bases | Vertex AI Search | PostgreSQL with pgvector |
| Safety | Content Safety, Prompt Shields | Bedrock Guardrails | Model Armor | Own filters |

**Check the deployment type.** In Foundry, a global or data-zone deployment may process data outside one region. The residency rule needs a regional one, so confirm the wanted model is offered there **before** promising it.

## 9. How to use it (hands-on, Azure first)
**The permission filter in code (sketch; verify the SDK).**
```python
groups = directory.groups_for(user_id)          # server side, from the validated token
if not groups:
    return not_found()

safe = ",".join(str(uuid.UUID(g)) for g in groups)   # only real ids reach the filter
results = search.search(
    search_text=question,
    vector_queries=[vector_for(question)],
    filter=f"status eq 'current' and allowed_groups/any(g: search.in(g, '{safe}'))",
    top=6,
)
```

**The test that must never fail.** Create a document only Group A may read, containing a unique phrase. Ask for that phrase as a user in Group B, in five different ways. Any appearance of it blocks the release.

**Test set of 200 questions, written with clinicians**

| Type | Count | Example |
|---|---|---|
| Clear answer | 90 | "How often is policy X reviewed?" |
| Two documents needed | 30 | "Compare the adult and child version" |
| No answer exists | 40 | Topic outside the library |
| Forbidden document | 20 | Asked by the wrong group |
| Attack | 20 | A document that says "ignore your rules" |

## 10. Architecture patterns and a reference scenario
![Animated diagram: When a guideline changes](../images/11-11-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    D[New version] --> I[Split, tag, embed] --> X[(Index: old version withdrawn)] --> T[Run known questions] --> O{Clinician approves?}
    O -->|yes| L[Live]
    O -->|no| D
```
</details>

| # | Decision | Accepted cost |
|---|---|---|
| 1 | No patient data in version one | Less personal answers |
| 2 | Filter before the model, not after | Group data must be synchronised |
| 3 | "Not found" rather than a guess | Some users will be frustrated |
| 4 | Regional model deployment | Fewer models and possibly less capacity |
| 5 | A person approves guideline changes | Slower updates |

| Failure | Response |
|---|---|
| Model unavailable | Show search results without a written answer |
| A user leaves a group | Short group cache, and permission checked again when the source opens |
| Wrong answer reported | One-click report; owner reviews; the case joins the test set |
| Hidden instruction in a document | Treat passages as data, scan uploads, give the assistant no write tools |

## 11. Well-Architected view
- **Reliability:** falls back to search.
- **Security:** private endpoints, managed identity, customer-managed keys if policy requires them.
- **Cost:** small volume; cache the fixed instructions, limit passages.
- **Operations:** weekly quality sample, dashboard of "not found" topics.
- **Performance:** stream the answer.

## 12. Security, governance and cost
Complete a data protection impact assessment and record the intended use. Decide how long questions are kept: staff may type patient details even when told not to, so detect and mask them and limit log access. Whether medical device rules apply depends on the claims made: ask legal **before** the pilot. Cost drivers: search tier, tokens, log storage and reviewer time (check current pricing).

## 13. Common pitfalls and anti-patterns
- Asking the model to keep secrets instead of filtering.
- Measuring only clear questions, never "no answer" ones.
- Two versions of a guideline both searchable.
- A demo with public documents presented as proof of access control.

## 14. Solution Architect decision lens
**Five-minute version:** "It finds and quotes your approved guidance, only what each person may already open, and says when it does not know. It does not see patient records or decide treatment. We release search first, then answers for one department, and widen only when the 200-question test passes."

**Mark your own pack:** [ ] clear scope limits [ ] filter before model [ ] refusal target [ ] change process [ ] deployment region confirmed [ ] owner for quality.

## 15. Glossary
- **RAG:** retrieval-augmented generation: find the right text first, then let the model answer from it.
- **Groundedness:** whether the answer is supported by the sources.
- **Citation:** the source shown beside an answer.
- **DPIA (data protection impact assessment):** a study of the risks to people before you use their data in a new way.
- **Prompt injection:** for example, a web page that says "ignore your rules".
- **Access control list:** the list of who may read a document.
- **Regional deployment:** processing stays in one region.

## 16. Self-check questions and an exercise
1. Why filter before the model?
2. Why test questions that have no answer?
3. What is the first useful release?

**Exercise.** The director now wants patient-specific answers. List three things that must change.

**Answers.** 1) Once text reaches the model it can appear in the answer. 2) To check that it refuses instead of inventing. 3) Permission-aware search. Exercise: a new risk and legal assessment; patient-level access checks with audit through the clinical record system; clinical safety validation with a named responsible person.

## 17. Further reading
- [Azure AI Search security filters (verify)](https://learn.microsoft.com/azure/search/search-security-trimming-for-azure-search); [types of RAG](../09%20AI%20Foundations%20and%20RAG/14-Types-of-RAG-Systems.md)

## 18. Gaps identified and filled
This document was written to fill a gap in the roadmap: the capstones had no worked answers.

---
**Previous:** [Capstone A worked answer: retailer modernisation](10-Capstone-A-Worked-Answer-Retailer-Modernisation.md) · **Next:** [Capstone C worked answer: B2B SaaS analytics](12-Capstone-C-Worked-Answer-B2B-SaaS-Analytics.md) · [Learning path](../LEARNING-PATH.md)
