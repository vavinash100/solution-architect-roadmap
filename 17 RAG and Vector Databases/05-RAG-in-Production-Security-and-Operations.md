# 05 RAG in production: security and operations

> Information reflects December 2026. Source: your study-note PDFs; items from them are tagged **[From source]**, my additions **[Added]**. Azure first.

## 1. Title and learning goals
- Harden a RAG service.
- Operate: monitoring, refresh, cost.
- Handle multi-tenant data.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[01–03 RAG](01-RAG-Fundamentals-and-Pipeline.md); [AI Security 06](../15%20AI%20Security/06-OWASP-LLM-Top-10-and-Prompt-Injection.md).

## 4. Why
[From source] Notes address deployment, security, privacy, guardrails, evaluation and monitoring. **[Added]** A pilot that works for one user often fails multi-tenant, cost and security reviews.

## 5. What it is
**Plain language.** Everything needed to run RAG safely for many users every day.
**Technical definition.** Access control at retrieval, prompt-injection defences, PII handling, caching, rate limiting, observability, index lifecycle and cost governance.

## 6. How it works
![Animated diagram: 6. How it works](../images/17-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[User] --> Auth[Entra ID] --> API[RAG API: rate limit, input guardrail] --> Ret[Retrieval with ACL filter]
    Ret --> LLM[LLM] --> Out[Output guardrail: PII, groundedness] --> U
    API --> Obs[Tracing + metrics + feedback]
```

</details>
1. Authenticate the user; derive groups.
2. Filter retrieval by groups/tenant.
3. Wrap retrieved text as data, not instructions.
4. Check output (PII, citations, safety).
5. Log with correlation IDs; sample for review.
6. Refresh and delete documents on schedule.

## 7. Need and when to use it
Every production RAG. Multi-tenant: separate indexes for strict isolation, or filtered shared index with tested isolation.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Gateway | API Management (AI gateway policies) | API Gateway | Apigee | LiteLLM, Kong |
| Safety | Foundry guardrails, Prompt Shields | Bedrock Guardrails | Model Armor (verify) | NeMo Guardrails, Llama Guard |
| Observability | App Insights | CloudWatch | Cloud Trace | Langfuse |

Pick the gateway that centralises auth, quotas and logging for all model calls.

## 9. How to use it (hands-on, Azure first)
1. Put the RAG API behind APIM; validate Entra tokens; set per-user rate limit.
2. Add group IDs to each chunk at ingestion; filter at query time.
3. Add an output check for personal data and missing citations.
4. Create dashboards: latency p95, tokens, 'not found' rate, thumbs-down rate.
5. Test: user A cannot retrieve user B's content (automated).

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/17-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    TenantA --> API
    TenantB --> API
    API -->|tenant filter| Idx[(Shared index)]
    API -.strict isolation.-> IdxB[(Dedicated index)]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Graceful degradation, timeouts. |
| Security | Defence in depth. |
| Cost Optimization | Token budgets per user/tenant. |
| Operational Excellence | Runbooks; feedback loop. |
| Performance Efficiency | Cache; streaming. |

## 12. Security, governance and cost
Prompt injection through documents, data exfiltration via crafted answers, over-sharing; retention and legal hold; audit trail of sources used.

## 13. Common pitfalls and anti-patterns
- Index-wide access for all users.
- Trusting retrieved text.
- No deletion process.
- Unbounded token use.

## 14. Solution Architect decision lens
**Trade-offs:** isolation strength vs cost. **Stakeholder questions:** Which tenants/regulations? Who reviews feedback? **Checklist:** [ ] ACL tests [ ] guardrails [ ] budgets [ ] monitoring [ ] retention.

## 15. Glossary
- Tenant isolation; ACL trimming; guardrail; PII; indirect prompt injection; rate limit; token budget.

## 16. Self-check questions and an exercise
1. How prevent cross-tenant leakage?
2. What is indirect prompt injection?
3. Which metrics monitor RAG?

**Exercise.** Write three automated security tests for a RAG API.

**Answers.** 1) Filters on identity at retrieval plus tests. 2) Malicious instructions inside retrieved content. 3) Latency, tokens, not-found rate, groundedness, feedback. Exercise: cross-user retrieval, injected 'ignore instructions' document, PII in output.

## 17. Further reading
- OWASP LLM Top 10 (genai.owasp.org)
- Azure AI Search security filters (verify)

## 18. Gaps identified and filled
**[From source]** security/deployment topics. **[Added]** tenant isolation patterns and tests.
