# 19 LLMOps, evaluation and responsible AI

**Step 163 of 204** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 3 h


> Information reflects December 2026. Regulatory details change: confirm current law with your legal team (not legal advice).

## 1. Title and learning goals
- Build an evaluation and release process for LLM features.
- Monitor quality, cost and safety in production.
- Apply responsible-AI and governance practices.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[LLM and RAG](01-LLM-Application-Architecture-and-RAG.md); [Frameworks and governance](../09%20AI%20Foundations%20and%20RAG/16-AI-Security-Frameworks-and-Governance.md).

## 4. Why
LLM outputs are non-deterministic; without evaluation, changes silently degrade quality or safety.

## 5. What it is
**Plain language.** Testing, releasing and watching AI features as carefully as other software, plus rules for fair and safe use.
**Technical definition.** *LLMOps*: versioned prompts/models/indexes, offline evaluation datasets, online monitoring. *Responsible AI*: fairness, reliability and safety, privacy and security, inclusiveness, transparency, accountability (Microsoft's principles).

**Analogy.** A restaurant that wants to stay good. It tastes before serving (*tests before release*), asks the guests (*feedback*), checks the fridge every day (*monitoring*), and knows what to do when someone becomes ill (*incident plan*). One perfect meal on the opening day proves nothing.

## 6. How it works
1. Build a golden dataset (representative questions, expected facts, edge cases, attacks).
2. Evaluate on every change: groundedness, relevance, correctness, safety; combine automated (LLM-as-judge, validated against humans) with human review.
3. Release gradually (canary); feature flags.
4. Monitor: latency, tokens, cost per request, filter hits, user feedback, drift.
5. Review incidents; update dataset.
6. Governance: model inventory, impact assessment, human oversight, transparency notices.

![Animated diagram: 6. How it works](../images/10-19-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Change[Prompt/model/index change] --> Eval[Offline eval on golden set] --> Gate{Pass thresholds?}
    Gate -->|yes| Canary[Canary release] --> Mon[Online monitoring + feedback] --> Data[Add failures to dataset]
    Gate -->|no| Fix[Fix]
    Data --> Eval
```

</details>

### Walk through it: change one sentence in the prompt
Someone wants to add "Answer briefly" to the instructions of the shop's assistant. It looks harmless.

1. **Change it in Git,** as a pull request. A prompt is code.
2. **The tests run by themselves:** 100 questions with known good answers.

| Measure | Before | After | Limit |
|---|---|---|---|
| Right answer | 91 | 90 | at least 88 |
| Supported by the sources | 95 | **79** | at least 92 |
| Average length | 140 words | 45 words | |
| Dangerous answers | 0 | 0 | 0 |

3. **Stop.** The answers became short, and the *sources* were left out. The release is blocked.
4. **Improve:** "Answer briefly, and always name the source." Now 94. Release it to 5 percent of the users.
5. **Watch** for two days: thumbs up and down, cost, follow-up questions. Then release it to all.

Without the tests, the first version would have gone live, and perhaps nobody would have noticed for weeks.

**Where do the 100 questions come from?** 60 from real users, 20 difficult ones, 10 that must be refused, and 10 attacks. Every mistake from real life is added. After a year, this list is worth more than the prompt.

## 7. Need and when to use it
Any production LLM feature. Depth scales with risk (decisions about people need more).

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Evaluation | Foundry evaluations | Bedrock evaluations | Vertex AI evaluation | promptfoo, RAGAS (verify), DeepEval |
| Tracing | Application Insights/OpenTelemetry, Foundry tracing | CloudWatch, X-Ray | Cloud Trace | Langfuse |
| Safety | Content Safety, Prompt Shields | Bedrock Guardrails | Model Armor (verify) | Llama Guard |
| Governance | Microsoft Purview, Foundry controls | SageMaker governance | Vertex governance | internal registry |

## 9. How to use it (hands-on, Azure first)
1. Store prompts and configuration in Git; tag releases.
2. Create 50–200 evaluation cases; run automatically in CI.
3. Record thresholds (for example groundedness ≥ target set by the business).
4. Turn on content filters and logging; set cost budgets.
5. Create a feedback button and a triage process.
6. Write a short AI impact assessment: purpose, data, risks, mitigations, human oversight.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/10-19-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Repo[Git: prompts + eval set] --> CI[CI: evaluation job] --> Deploy[Deploy to canary]
    Prod[Production app] --> Tele[Telemetry + feedback] --> Dash[Quality/cost dashboard]
    Dash --> Review[Weekly review] --> Repo
```

</details>

### Worked failure walkthrough: better on average, worse for some
1. **What happened.** A new model scored 93 instead of 90 and was released.
2. **Signal.** More complaints from customers who write in Hindi and Marathi.
3. **Why.** Only 4 of the 100 test questions were in these languages. The model was better in English and clearly worse there. The average hid it.
4. **Contain.** Back to the old model. That took two minutes, because the version was only a setting.
5. **Fix.** At least 20 questions for each important group, and results shown **per group**. No group may become clearly worse.
6. **Prevent.** This is also a question of fairness. Decide *before* the test which groups you will look at, and not afterwards.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Regression tests catch degradation. |
| Security | Red-team tests, filters, logging. |
| Cost | Token budgets, model choice by task. |
| Operations | Versioning and dashboards. |
| Performance | Latency percentiles tracked. |

## 12. Security, governance and cost
Privacy: minimise personal data in prompts and logs; retention limits; user transparency; regulation such as the EU AI Act may apply depending on use: high-risk obligations apply from 2 December 2027 for stand-alone systems and 2 August 2028 for those embedded in products ([European Parliament](https://www.europarl.europa.eu/legislative-train/spotlight-JD26/file-digital-omnibus-on-ai)). Confirm applicability with legal advisers.

## 13. Common pitfalls and anti-patterns
- Shipping on "it looked good in demos".
- LLM judge never checked against humans.
- Logging full prompts with personal data.
- No owner for model risk.

## 14. Solution Architect decision lens
**Trade-offs:** speed vs assurance. **Ask:** What harm could wrong output cause? Who reviews? **Checklist:** [ ] golden set [ ] CI evaluation [ ] canary [ ] monitoring [ ] impact assessment [ ] incident process.

## 15. Glossary
- **LLMOps:** the same for systems built on language models.
- **Golden dataset:** questions with good answers, used to test every change.
- **Groundedness:** whether the answer is supported by the sources.
- **LLM-as-judge:** using a model to grade answers.
- **Drift:** real data or behaviour slowly moves away from what the model was trained or tested on.
- **Red teaming:** attacking your own system to find its weak points.
- **Impact assessment:** a study of who could be affected, and how.
- **Human oversight:** people can understand, stop and correct the system.

## 16. Self-check questions and an exercise
1. Why evaluate every change?
2. What goes into a golden set?
3. Why validate an LLM judge?
**Exercise.** Define 5 metrics for a customer-support bot.
**Answers.** 1) Outputs vary and regress. 2) Typical, edge, adversarial, restricted cases. 3) Judges can be biased or wrong. Exercise: resolution rate, groundedness, escalation rate, latency p95, cost per conversation.

## 17. Further reading
- Microsoft Responsible AI principles; NIST AI RMF (see [Frameworks and governance](../09%20AI%20Foundations%20and%20RAG/16-AI-Security-Frameworks-and-Governance.md)); verify links.

- [Evaluation of generative AI applications](https://learn.microsoft.com/azure/foundry/concepts/observability) (Microsoft Learn, verify).

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Agent patterns and orchestration](18-Agent-Patterns-and-Orchestration.md) · **Next:** [AI system design: lifecycle, data, training and serving](20-AI-System-Design-Lifecycle-Data-Training-Serving.md) · [Learning path](../LEARNING-PATH.md)
