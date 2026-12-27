# 17 Threat modelling AI systems

**Step 140 of 204** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 2 h


> Information reflects December 2026.

## 1. Title and learning goals
- Apply STRIDE to AI-specific components.
- Include data, model, prompt and tool threats.
- Produce a prioritised mitigation list.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Foundations](15-AI-Security-Foundations-and-Attack-Surface.md); [Threat modelling](../07%20Containers%20Delivery%20and%20DevSecOps/12-Threat-Modelling.md).

## 4. Why
Standard models miss AI-only threats. Retrieval, tools and memory create new trust boundaries.

## 5. What it is
**Plain language.** The usual "what can go wrong" exercise, with extra questions for data, models and prompts.
**Technical definition.** STRIDE applied to data stores (training sets, vector DB), processes (model, orchestrator) and flows (prompts, tool calls).

## 6. How it works
| STRIDE | AI example | Mitigation |
|---|---|---|
| Spoofing | Fake user/agent identity; spoofed tool server | Strong auth, signed tool manifests |
| Tampering | Poisoned data; edited prompts/weights | Provenance, integrity checks, access control |
| Repudiation | Unlogged agent actions | Immutable logs with trace ids |
| Information disclosure | Training data leakage; prompt leakage | Redaction, filtering, ACL-trimmed retrieval |
| Denial of service | Token floods, expensive prompts | Quotas, rate limits, max tokens |
| Elevation of privilege | Prompt injection triggers privileged tool | Least-privilege tools, approvals |

![Animated diagram: 6. How it works](../images/09-17-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[User] -->|prompt| O[Orchestrator] --> M[Model]
    D[Documents] -->|retrieved text: untrusted| O
    O -->|tool call| T[Tools]
    subgraph TB[Trust boundary]
      O
      M
    end
```

</details>

## 7. Need and when to use it
Before launch and when adding tools, data sources or autonomy.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Red-team tooling | PyRIT, Foundry AI red teaming agent (verify) | Bedrock evaluations | Vertex AI evaluation | Garak, Promptfoo |
| Modelling tools | Threat Dragon, MS TMT (verify) | Threat Composer | n/a | OWASP Threat Dragon |

## 9. How to use it (hands-on, Azure first)
1. Draw the DFD including retrieval, vector DB, tools, logs.
2. Run STRIDE per element; add ATLAS techniques as threats.
3. Prioritise: impact (data, money, safety) × likelihood.
4. Add tests: injection attempts, leakage probes, denial-of-wallet scenarios, in CI via Promptfoo/PyRIT.
- AWS/GCP: same method.

## 10. Architecture patterns and a reference scenario
Support bot with refund tool: threats include injected instruction in a ticket to issue refunds (E), another customer's data retrieved (I), token floods (D). Mitigations: refund tool requires human approval above a limit, ACL-trimmed retrieval, per-user quotas.

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-17-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    T1[Threat: injected refund instruction] --> M1[Approval + amount cap]
    T2[Threat: cross-tenant retrieval] --> M2[Document-level ACLs]
    T3[Threat: token flood] --> M3[Quota + max tokens]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | DoS planning. |
| Security | Core. |
| Cost | Denial-of-wallet limits. |
| Operations | Test suite and monitoring. |
| Performance | Controls add small latency. |

## 12. Security, governance and cost
Record accepted risks; retest after prompt or tool changes.

## 13. Common pitfalls and anti-patterns
- Modelling only the model, not the surrounding system.
- No tests for mitigations.
- Ignoring indirect injection paths.

## 14. Solution Architect decision lens
**Trade-offs:** autonomy vs control. **Ask:** What is the worst action a tool allows? **Checklist:** [ ] DFD [ ] STRIDE [ ] tests [ ] approvals for risky actions.

## 15. Glossary
- **STRIDE:** a memory aid for threats: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege.
- **Indirect prompt injection:** harmful instructions hidden in a document or web page that the model reads.
- **ACL trimming:** removing results that this user may not see.
- **Denial of wallet:** an attack that makes you pay for huge usage.
- **Red teaming:** attacking your own system to find its weak points.
- **Trust boundary:** the line where data moves between areas of different trust.

## 16. Self-check questions and an exercise
1. What is denial of wallet?
2. Why are retrieved documents untrusted?
3. Which STRIDE class is prompt-injection-to-tool?
**Exercise.** Threat-model an email-summarising assistant that can send replies.
**Answers.** 1) Cost exhaustion through abuse. 2) They can contain attacker instructions. 3) Elevation of privilege. Exercise: block auto-send, require approval, strip active content, log actions.

## 17. Further reading
- MITRE ATLAS (atlas.mitre.org, verify). 
- Microsoft: Threat modeling AI/ML systems (verify).

## 18. Gaps identified and filled
**Also covered:** Worked refund-bot example, test ideas.

---
**Previous:** [Frameworks and governance](16-AI-Security-Frameworks-and-Governance.md) · **Next:** [Data poisoning and model supply chain](18-Data-Poisoning-and-Model-Supply-Chain.md) · [Learning path](../LEARNING-PATH.md)
