# 22 AI guardrails: architecture and implementation

**Step 166 of 204** · [Stage 10: Agents and AI architecture](../LEARNING-PATH.md#stage-10-agents-and-ai-architecture) · about 4 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Define guardrails and their categories.
- Place input and output guardrails in the request flow.
- Implement, evaluate and monitor them.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Components](21-LLM-and-Agentic-System-Components.md); [OWASP LLM Top 10 and prompt injection](../09%20AI%20Foundations%20and%20RAG/20-OWASP-LLM-Top-10-and-Prompt-Injection.md).

## 4. Why
This document covers what guardrails are, goals, categories (safety, security, privacy, compliance, quality), workflow, architecture, implementation in Python, policies, input vs output guardrails, evaluation, deployment, monitoring and best practices. Guardrails reduce risk but do not replace access control or least privilege.

## 5. What it is
**Plain language.** Checks before and after the model that block or fix unsafe, private or off-topic content.
**Technical definition.** Policy enforcement layers: *input guardrails* (prompt-injection and jailbreak detection, PII redaction, topic limits), *output guardrails* (toxicity, PII, groundedness, format/schema validation), *action guardrails* (tool allow-list, approvals).

## 6. How it works
![Animated diagram: 6. How it works](../images/10-22-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[User input] --> In[Input guardrails: injection, PII, topic] -->|allowed| LLM[LLM + tools] --> Out[Output guardrails: safety, PII, schema, groundedness] -->|pass| R[Response]
    In -->|blocked| Rej[Safe refusal + log]
    Out -->|fail| Fix[Retry / redact / refuse]
```

</details>
1. Define policies with owners (what is blocked, what is allowed).
2. Implement checks: rules/regex, classifiers, LLM-as-judge, managed content-safety services.
3. Order for latency: cheap rules first, heavy checks after.
4. Fail closed for high risk; fail open only deliberately.
5. Log decisions; sample for review; tune thresholds.

## 7. Need and when to use it
Use on every user-facing generative feature. **Avoid** relying on prompts alone ('please don't') as the control.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Managed safety | Foundry guardrails, Azure AI Content Safety, Prompt Shields | Bedrock Guardrails | Model Armor (verify), Vertex AI safety filters | NeMo Guardrails, Guardrails AI, Llama Guard |
| PII detection | Azure AI Language PII, Purview | Comprehend PII, Macie | Sensitive Data Protection (DLP) | Presidio |
| Schema validation | Pydantic/JSON schema in app | same | same | Instructor, Pydantic |

Use the managed service on your model platform for baseline filters; add custom policy checks for business rules.

## 9. How to use it (hands-on, Azure first)
1. Write a policy table: category, example, action (block/redact/escalate).
2. Enable platform content filters and Prompt Shields on the deployment (portal → guardrails; verify names).
3. Add PII redaction before logging and before external tools.
4. Validate structured output with a schema; retry once on failure.
```python
def check_input(text):
    if injection_detector(text) > THRESH: return Block('prompt_injection')
    return Allow(redact_pii(text))
```
5. Build a red-team test set; track block rate, false positives, false negatives.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/10-22-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    App --> GR[Guardrail service]
    GR --> Rules[Rules + regex]
    GR --> Cls[Classifiers / Content Safety]
    GR --> Log[(Decision log)] --> Dash[Dashboard + review]
```

</details>
Scenario: banking assistant redacts account numbers and refuses investment advice.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Guardrail outage policy defined. |
| Security | Defence in depth with access control. |
| Cost Optimization | Layered cheap-then-expensive checks. |
| Operational Excellence | Policy-as-code, versioned. |
| Performance Efficiency | Parallelise checks; budget latency. |

## 12. Security, governance and cost
Guardrails can be bypassed (encoding tricks, multi-turn attacks): test continuously; protect policy configs; keep audit trail.

## 13. Common pitfalls and anti-patterns
- Only input checks, no output checks.
- Overblocking harms usability.
- No red-team tests.
- Guardrails substituting for permissions.

## 14. Solution Architect decision lens
**Trade-offs:** safety vs usefulness vs latency. **Stakeholder questions:** What harms matter to this business? Who owns policy? **Checklist:** [ ] policies [ ] input+output+action checks [ ] tests [ ] metrics [ ] review loop.

## 15. Glossary
- **Guardrail:** a check that stops unsafe input, output or actions.
- **Jailbreak:** a trick that makes a model ignore its rules.
- **Prompt injection:** for example, a web page that says "ignore your rules".
- **PII:** personal data that points to one person.
- **Red teaming:** attacking your own system to find its weak points.
- **Fail closed:** when a check fails, access is refused.
- **False positive:** an alarm where nothing was wrong.
- **Policy-as-code:** rules written in files and checked automatically.

## 16. Self-check questions and an exercise
1. Input vs output guardrails?
2. Fail open or closed?
3. How evaluate guardrails?

**Exercise.** Write guardrail policies for an HR assistant.

**Answers.** 1) Check user text vs check model text. 2) Closed for high risk. 3) Red-team set, block precision/recall, latency. Exercise: block salary disclosure of others, redact personal IDs, refuse legal advice, require citations.

## 17. Further reading
- Azure AI Content Safety docs (verify)
- OWASP LLM Top 10

## 18. Gaps identified and filled
**Also covered:** fail-closed rule, action guardrails, red-team metrics.

---
**Previous:** [LLM and agentic system components deep dive](21-LLM-and-Agentic-System-Components.md) · **Next:** [AI evals: Azure, AWS, GCP, Ragas and DeepEval](23-AI-Evals-Azure-AWS-GCP-Ragas-DeepEval.md) · [Learning path](../LEARNING-PATH.md)
