# 01 When to use AI, and when something simpler is better

**Step 136 of 219** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 3 h


> Information reflects December 2026. A decision guide rather than a product guide. No prices or limits are stated: check current pricing.

## 1. Title and learning goals
- Decide between rules, search, classic machine learning, generative AI and agents.
- Recognise problems where AI is the wrong tool.
- Design hybrids that keep important decisions predictable.
- Set a baseline and a pass mark before building.

## 2. Level path
- **Novice:** sections 4 to 7 and 15. **Practitioner:** 9, 13 and 16. **Architect:** 8 and 10 to 14.

## 3. Prerequisites
None. **Later, to go deeper:** [AI landscape and the machine learning lifecycle](02-AI-Landscape-and-ML-Lifecycle.md) (step 137).

## 4. Why
"Can we use AI?" is often asked before "what is the problem?". A model adds cost, delay, uncertain output and new risks. Sometimes that is well worth it. An architect's job is to say which case this is, with evidence.

## 5. What it is
| Approach | Plain meaning | Output | Best at |
|---|---|---|---|
| Rules and code | You write the logic | Same every time | Calculations, policy, validation |
| Search and queries | Find stored facts | Exact or ranked | Lookups, catalogues, reports |
| Classic machine learning | Learns a pattern from labelled data | A score or class | Forecasting, fraud scoring, churn |
| Generative AI (LLM) | Produces language or content | Varies between runs | Summarising, drafting, reading messy documents |
| Agent | A model that chooses and runs tools in steps | Varies, and acts | Open tasks with several steps |

## 6. How it works
![Do you need AI at all?](../images/09-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    q1["Clear rules?"]
    q2["Exact lookup?"]
    q3["Labelled data?"]
    r["Write code: rules engine"]
    s["Search or query"]
    ml["Classic ML"]
    g["LLM: language, drafts"]
    q1 -->|"1 yes"| r
    q1 -->|"2 no"| q2
    q2 -->|"3 yes"| s
    q2 -->|"4 no"| q3
    q3 -->|"5 yes"| ml
    q3 -->|"6 no"| g
```

</details>

**Seven questions before choosing a model.**

| Question | If the answer is... |
|---|---|
| Can the rule be written down? | Yes: write code |
| Must the answer be identical and explainable every time? | Yes: rules, or a model only as an input to rules |
| What does one wrong answer cost? | High: human approval or no model |
| Is there data, and may we use it? | No: fix that first |
| How will we know it is right? | Cannot say: do not build yet |
| How fast must it answer? | Very fast: avoid large models on the request path |
| Does the value exceed running and checking cost? | No: stop |

![From idea to decision](../images/09-01-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    i["Business problem"]
    b["Baseline: today's cost"]
    t["Test set: real cases"]
    p["Prototype"]
    go["Go or stop"]
    i -->|"1"| b
    b -->|"2"| t
    t -->|"3"| p
    p -->|"4 score"| go
    go -.->|"5 stop"| i
```

</details>

## 7. Need and when to use it
| Good fit for generative AI | Poor fit |
|---|---|
| Summarising long text for a person who checks it | Calculating tax, balances or eligibility |
| Drafting replies an agent edits | Legal or safety decisions with no review |
| Pulling fields from varied document layouts | Fixed-format files a parser reads perfectly |
| Question answering over your documents, with citations | Looking up an order status by number |
| Helping write or explain code, with tests | Anything that must be repeatable bit for bit |

**Agents** need a stronger case still. If the steps are known, write a workflow and call a model only inside a step. Use an agent when the path genuinely cannot be fixed in advance, and limit its tools and permissions.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Rules and workflow | Logic Apps, Durable Functions, Functions | Step Functions, Lambda | Workflows, Cloud Run | Temporal, Drools |
| Search | Azure AI Search | OpenSearch, Kendra (verify) | Vertex AI Search | Elasticsearch |
| Classic ML | Azure Machine Learning, Fabric | SageMaker | Vertex AI | scikit-learn, XGBoost, MLflow |
| Prebuilt AI for documents | Azure AI Document Intelligence | Textract | Document AI | Tesseract |
| Generative models | Microsoft Foundry | Bedrock | Vertex AI | Self-hosted open models, vLLM |
| Low-code assistants | Copilot Studio | Amazon Q (verify) | Gemini Enterprise (verify) | Various |

**Which is better when.** A prebuilt service beats a custom model for common tasks. A large model beats classic ML when the input is free language; classic ML usually wins on structured data where you need a stable, cheap score.

## 9. How to use it (hands-on, Azure first)
1. Write the problem in one sentence with a number: "clerks spend six minutes per invoice".
2. Collect 50 to 200 real examples with the right answers, with permission to use them.
3. Try the simplest option first and score it.
4. Score the model option on the same examples.
```python
def evaluate(predict, cases):
    right = sum(predict(c["input"]) == c["expected"] for c in cases)
    return right / len(cases)

baseline = evaluate(rules_extract, cases)
candidate = evaluate(model_extract, cases)
print(f"rules {baseline:.0%}  model {candidate:.0%}")
```
`rules_extract`, `model_extract` and `cases` are your own. For free-text output use [evaluation tools](../10%20Agents%20and%20AI%20Architecture/25-AI-Evals-Azure-AWS-GCP-Ragas-DeepEval.md), not equality.

5. Work out cost per case: model tokens, search, hosting and the minutes a person spends checking.
6. Decide against the pass mark you agreed before step 3.

## 10. Architecture patterns and a reference scenario
**Patterns:** model as reader, code as judge; retrieval with citations; human in the loop; confidence routing; fallback to the old process.

**Reference scenario: invoices.**
![A hybrid design: invoice handling](../images/09-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    d["Invoice"]
    m["Model extracts fields"]
    r["Rules validate"]
    p["Post to finance"]
    h["Person reviews"]
    d -->|"1"| m
    m -->|"2 fields"| r
    r -->|"3 pass"| p
    r -->|"4 doubt"| h
    h -->|"5 approve"| p
```

</details>

The model does what rules are bad at (many layouts). Rules do what models are bad at (exact matching and limits). People see only the doubtful cases, and their corrections grow the test set. Note that a model's own confidence value is not a guarantee, so check it against your test set before routing on it.

### Failure walkthrough: a confident wrong answer
![Failure: a confident wrong answer](../images/09-01-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    u["Customer"]
    a["Assistant"]
    k["Policy documents"]
    ch["Grounding check"]
    h["Support agent"]
    u -->|"1"| a
    a -->|"2"| k
    a -->|"3 draft"| ch
    ch -.->|"4 unsupported"| a
    ch -->|"5 hand off"| h
```

</details>

| Step | What happens | What to do |
|---|---|---|
| Detect | A customer or reviewer reports a wrong rule | Log question, sources and answer |
| Contain | Others may get the same answer | Switch that topic to a fixed reply or a person |
| Find cause | Missing document, stale index, or invention | Check what was retrieved before blaming the model |
| Fix | Update content, retrieval or instructions | Add the case to the test set |
| Prevent | The next change could bring it back | Run the test set on every release |

## 11. Well-Architected view
| Pillar | AI-specific question |
|---|---|
| Reliability | What happens when the model is slow, throttled or retired? |
| Security | Can input text steer the model or leak data? See [prompt injection](20-OWASP-LLM-Top-10-and-Prompt-Injection.md) |
| Cost Optimization | What is the cost per successful task? |
| Operational Excellence | How are prompts, models and test sets versioned? |
| Performance Efficiency | Is a smaller model or a cache enough? |

## 12. Security, governance and cost
- Classify the data before sending it to any model and check where it is processed.
- Tell people when they are dealing with an AI system.
- Some uses are regulated: the EU AI Act sets risk tiers and duties. See [AI governance](16-AI-Security-Frameworks-and-Governance.md) and confirm with legal advisers.
- Name an owner who answers for the outputs.
- Track spend per use case from the first day.

## 13. Common pitfalls and anti-patterns
- **Solution first:** choosing a model before naming the problem.
- **Demo driven:** ten good examples treated as proof.
- **No baseline:** nobody can say whether it improved anything.
- **Model for arithmetic** or other exact logic.
- **Agent for a fixed process.**
- **No exit:** users cannot reach a person.
- **Forgetting upkeep:** models are retired, documents change, behaviour drifts.

## 14. Solution Architect decision lens
**Trade-off:** flexibility with messy input against predictability, cost and explainability.

**Ask:** What is today's error rate and cost? Who is harmed by a wrong answer? Can a person check in less time than doing the work? What is the fallback?

**Checklist:** [ ] problem and baseline [ ] simpler option tried [ ] test set and pass mark [ ] data permission [ ] human path [ ] cost per task [ ] owner.

## 15. Glossary
- **Baseline:** how well today's way or the simplest way performs.
- **Deterministic:** same input, same output.
- **Grounding:** answering from supplied sources.
- **Hallucination:** confident content that is not true.
- **Human in the loop:** a person approves or corrects.
- **Agent:** a model that picks actions and tools in steps.

## 16. Self-check questions and an exercise
1. Why not ask a model to calculate a refund amount?
2. When is classic ML better than a large model?
3. What must exist before building?
4. When is an agent justified?

**Exercise.** Choose an approach for each: (a) reset-password requests, (b) summarising 40-page contracts for a lawyer, (c) predicting which orders will be late.

**Answers.** 1) It can be wrong and is not repeatable; code is exact and testable. 2) Structured data, a stable score, low cost and latency. 3) A problem statement, a baseline, a test set and a pass mark. 4) When the steps cannot be fixed in advance and its actions can be bounded and checked. Exercise: (a) a self-service flow with rules; (b) a language model with citations and lawyer review; (c) classic ML on order history.

## 17. Further reading
- [learn.microsoft.com/azure/well-architected/ai](https://learn.microsoft.com/azure/well-architected/ai) (verify)
- [learn.microsoft.com/azure/cloud-adoption-framework/scenarios/ai](https://learn.microsoft.com/azure/cloud-adoption-framework/scenarios/ai) (verify)
- NIST AI Risk Management Framework, [nist.gov/itl/ai-risk-management-framework](https://nist.gov/itl/ai-risk-management-framework) (verify)

## 18. Gaps identified and filled
**Also covered:** The roadmap explained how to build AI systems but not when to decline. Links marked "verify" were not opened.

---
**Previous:** [Azure services quick reference and in-memory data grids](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/23-Azure-Services-Quick-Reference-and-In-Memory-Data-Grids.md) · **Next:** [AI landscape and the machine learning lifecycle](02-AI-Landscape-and-ML-Lifecycle.md) · [Learning path](../LEARNING-PATH.md)
