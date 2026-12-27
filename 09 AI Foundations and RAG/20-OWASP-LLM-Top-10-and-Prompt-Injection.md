# 20 OWASP LLM Top 10 (2025) and prompt injection

**Step 143 of 204** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 3 h


> Information reflects December 2026. The 2025 list names were checked against public summaries of the OWASP GenAI project; confirm on genai.owasp.org.

## 1. Title and learning goals
- Name the ten LLM risks and map controls.
- Distinguish direct and indirect prompt injection.
- Build layered defences for LLM apps.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Frameworks](16-AI-Security-Frameworks-and-Governance.md), [Threat modelling](17-Threat-Modelling-AI-Systems.md).

## 4. Why
Prompt injection tops the list because models cannot reliably separate instructions from data. No single filter fixes it; design so that a compromised model cannot do serious damage.

## 5. What it is
**Plain language.** An attacker hides instructions in the input (or in a document the model reads) so the model obeys them.
**Technical definition.** *Direct injection:* user prompt overrides instructions (jailbreak). *Indirect injection:* malicious content in retrieved web pages, emails or files.

## 6. How it works
| ID | Risk (2025) | Key control |
|---|---|---|
| LLM01 | Prompt Injection | Separate/mark untrusted content, least privilege, approvals |
| LLM02 | Sensitive Information Disclosure | Minimise data, output filtering, ACLs |
| LLM03 | Supply Chain | Provenance, scanning (see [Data poisoning and model supply chain](18-Data-Poisoning-and-Model-Supply-Chain.md)) |
| LLM04 | Data and Model Poisoning | Data validation, isolation |
| LLM05 | Improper Output Handling | Treat output as untrusted; encode/validate |
| LLM06 | Excessive Agency | Minimal tools, scoped permissions, human approval |
| LLM07 | System Prompt Leakage | No secrets in prompts; enforce controls outside the model |
| LLM08 | Vector and Embedding Weaknesses | Access control in the vector store, source validation |
| LLM09 | Misinformation | Grounding, citations, human review |
| LLM10 | Unbounded Consumption | Quotas, max tokens, budgets |
Defence in depth for injection: input and output filters (Prompt Shields), privilege separation (the model never holds credentials), allow-listed tools with validated arguments, human confirmation for high-impact actions, monitoring and logging.

![Animated diagram: 6. How it works](../images/09-20-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    In[User/doc input] --> PS[Prompt Shields + filters] --> LLM
    LLM --> Val[Output validation] --> Act{High-impact?}
    Act -->|yes| Human[Human approval]
    Act -->|no| Tool[Scoped tool call]
```

</details>

## 7. Need and when to use it
Every LLM app; most critical with tools, private data or untrusted content.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Injection detection | Prompt Shields (direct and indirect), Spotlighting | Bedrock Guardrails | Model Armor (verify) | NeMo Guardrails, Llama Guard, Lakera |
| Output safety | Content Safety filters | Guardrails | Vertex AI safety | OpenAI-style moderation APIs |
| Red-teaming | PyRIT | Bedrock evaluations | Vertex evals | Garak, Promptfoo |

## 9. How to use it (hands-on, Azure first)
1. In Foundry, enable guardrails with Prompt Shields for jailbreak and indirect attacks on each deployment (indirect detection may be off by default; check).
2. Call Content Safety Prompt Shields via API on documents before adding to context (verify API version).
3. Wrap tools: validate JSON schema, enforce user-scoped tokens, add spending/amount caps.
4. Render model output as text, never as HTML/SQL/shell without encoding/parameterisation.
5. Add tests (Promptfoo/PyRIT) with injection payloads; run in CI.
- AWS: Bedrock Guardrails. GCP: Model Armor.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-20-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U --> GW[APIM] --> Orch[Orchestrator]
    Docs[(Docs: ACL-trimmed)] --> Orch
    Orch --> PS[Prompt Shields] --> M[Model]
    M --> Orch --> Tools[Scoped tools: user token, caps, approval]
```

</details>
Principle: assume the model may be fully compromised by injected text; limit what it can do.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Guardrail failures should fail safe. |
| Security | Core. |
| Cost | LLM10 quotas. |
| Operations | Evals and monitoring. |
| Performance | Filter latency. |

## 12. Security, governance and cost
Log prompts/outputs (redacted); incident process for AI misbehaviour; content policy.

## 13. Common pitfalls and anti-patterns
- Relying on "ignore malicious instructions" in the system prompt.
- Giving the model database admin credentials.
- Rendering output as HTML unescaped.
- Secrets in system prompts.

## 14. Solution Architect decision lens
**Trade-offs:** autonomy vs safety; filtering strictness vs false positives. **Ask:** What is the worst a hijacked model can do? **Checklist:** [ ] least-privilege tools [ ] approvals [ ] output handling [ ] guardrails [ ] tests [ ] quotas.

## 15. Glossary
- **Prompt injection:** for example, a web page that says "ignore your rules".
- **Jailbreak:** a trick that makes a model ignore its rules.
- **Indirect injection:** harmful instructions hidden in a document or web page that the model reads.
- **Excessive agency:** an agent has more rights or freedom than it needs.
- **System prompt:** the instructions that the application gives to the model.
- **Guardrail:** a check that stops unsafe input, output or actions.
- **Spotlighting:** marking outside text clearly, so that the model does not follow it.
- **Grounding:** basing the answer on given sources.

## 16. Self-check questions and an exercise
1. Direct vs indirect injection?
2. Why not keep secrets in system prompts?
3. How limit damage from injection?
**Exercise.** Secure an assistant that reads email and can send replies.
**Answers.** 1) User-supplied vs hidden in content the model reads. 2) They can be extracted. 3) Least privilege, approvals, validated tool arguments. Exercise: read-only by default, drafts only, human send, domain allow-list, log.

## 17. Further reading
- genai.owasp.org/llm-top-10 (verify).
- Microsoft Learn: Prompt Shields (learn.microsoft.com/azure/ai-services/openai/concepts/content-filter-prompt-shields).

## 18. Gaps identified and filled
**Also covered:** Control mapping, privilege separation, test approach.

---
**Previous:** [Model attacks and AI privacy](19-Model-Attacks-and-AI-Privacy.md) · **Next:** [RAG in production: security and operations](21-RAG-in-Production-Security-and-Operations.md) · [Learning path](../LEARNING-PATH.md)
