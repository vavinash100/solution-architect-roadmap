# 16 AI security frameworks and governance

**Step 151 of 218** · [Stage 9: AI foundations and RAG](../LEARNING-PATH.md#stage-9-ai-foundations-and-rag) · about 2 h


> Information reflects December 2026. Names checked: OWASP LLM Top 10 (2025) and OWASP Top 10 for Agentic Applications (2026, published 9 December 2025).

## 1. Title and learning goals
- Know the main frameworks and what each is for.
- Pick a framework combination for your context.
- Connect governance to engineering controls.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Foundations](15-AI-Security-Foundations-and-Attack-Surface.md).

## 4. Why
Teams need shared language and evidence for risk, audit and regulation. Frameworks overlap; choosing one per purpose avoids duplicate work.

## 5. What it is
**Plain language.** Published checklists and standards for AI risk.
**Technical definitions.**
- **OWASP Top 10 for LLM Applications (2025):** developer-focused risk list.
- **OWASP Top 10 for Agentic Applications (2026):** risks of autonomous agents (ASI01 Agent Goal Hijack … ASI10; verify each name on genai.owasp.org).
- **MITRE ATLAS:** adversary tactics and techniques against AI systems.
- **NIST AI RMF (+ AI 600-1 generative AI profile):** risk management (govern, map, measure, manage).
- **ISO/IEC 42001:** AI management system standard (certifiable).
- **EU AI Act:** regulation with risk tiers and obligations; after the 2026 Digital Omnibus, high-risk obligations apply from 2 December 2027 for stand-alone systems and 2 August 2028 for those embedded in products ([European Parliament](https://www.europarl.europa.eu/legislative-train/spotlight-JD26/file-digital-omnibus-on-ai)).

**Analogy.** Rules for a car. The driving licence, the yearly inspection, the traffic law and the maker's manual are four different things, with different purposes. You need all of them at some point, but not all at once.

## 6. How it works
| Purpose | Use |
|---|---|
| Build-time developer checklist | OWASP LLM Top 10, Agentic Top 10 |
| Threat modelling / red team | MITRE ATLAS |
| Organisational risk programme | NIST AI RMF |
| Certification / management system | ISO/IEC 42001 |
| Legal obligations | EU AI Act and local law |

![Animated diagram: 6. How it works](../images/09-16-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Law[EU AI Act, local law] --> Gov[ISO 42001 / NIST AI RMF: governance]
    Gov --> Eng[OWASP LLM + Agentic lists: engineering controls]
    Eng --> Test[MITRE ATLAS: threat model + red team]
    Test --> Gov
```

</details>

### Walk through it: which one does the shop need?
The shop has two AI systems: an assistant for questions, and a model that sorts **job applications**.

1. **Write down what you have.** Many companies fail here: nobody knows how many AI tools are used.
2. **How bad can it be?** The assistant can annoy someone. The job tool can take away a chance in life. Under the EU AI Act, tools for hiring belong to the *high-risk* group, if the shop hires people in the EU.
3. **Choose the effort to match.**

| | Assistant | Job applications |
|---|---|---|
| OWASP list as a checklist | Yes | Yes |
| Tell people that they talk to an AI | Yes | Yes |
| A person makes the final decision | Only for refunds | **Always** |
| Test whether groups are treated equally | A small test | A thorough one, repeated |
| Documents for the authorities | No | Yes |
| Legal advice | Short | Before you start |

4. **Give each system an owner,** with a name and a date for the next review.

**The honest question for the second system:** do we need it at all? Sorting 40 applications a month by hand takes a morning.

## 7. Need and when to use it
Use governance frameworks when you need audit evidence; OWASP and ATLAS for day-to-day engineering. **Do not** treat compliance as security.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Compliance tooling | Microsoft Purview, Defender for Cloud regulatory compliance, Azure Policy | AWS Audit Manager, Config | Assured Workloads, Security Command Center | OneTrust, Vanta |
| Responsible AI tooling | Foundry evaluations, Responsible AI dashboard | SageMaker Clarify, Bedrock evaluations | Vertex AI Model Evaluation | Fairlearn, MLflow |

## 9. How to use it (hands-on, Azure first)
1. Create an AI risk register (system, owner, data, risk tier, controls, review date).
2. Map each system to OWASP LLM risks (a 10-row checklist) and the EU AI Act risk class.
3. Use Azure Policy initiatives and Purview for data classification and labels.
4. Schedule quarterly reviews and red-team exercises; track findings.
- AWS: Audit Manager frameworks. GCP: Assured Workloads.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/09-16-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Register[(AI register)] --> Review[Risk review board] --> Controls[Policy + guardrails] --> Evidence[(Evidence: logs, evals, tests)] --> Register
```

</details>

### Worked failure walkthrough: a binder full of rules
1. **What happened.** A company had an AI policy of 60 pages, signed by the management. An auditor asked: "Show me **one** system and how you apply it."
2. **Silence.** The list of systems was eight months old. Three tools were missing, and one had been switched off long ago.
3. **Why.** The rules lived in a document, and the work lived somewhere else.
4. **Fix.** Turn the 60 pages into ten checks that run in the normal process: no release without an entry in the list, without a test result and without an owner.
5. **Prevent.** Every quarter, choose one system at random and follow it from the idea to today. If you cannot, repair the process and not the binder.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Documented fallbacks. |
| Security | Control mapping. |
| Cost | Compliance effort scales with risk tier. |
| Operations | Evidence collection automated. |
| Performance | Evaluation benchmarks. |

## 12. Security, governance and cost
Assign accountable owners; keep records for audits; privacy impact assessments; check legal advice for obligations (I am not a lawyer).

## 13. Common pitfalls and anti-patterns
- Framework shopping with no controls.
- Compliance theatre.
- Ignoring the agent-specific list.
- Stale registers.

## 14. Solution Architect decision lens
**Trade-offs:** certification cost vs customer assurance. **Ask:** Which jurisdictions? Customers requiring ISO? **Checklist:** [ ] register [ ] framework mapping [ ] owners [ ] review cadence.

## 15. Glossary
- **OWASP:** a non-profit project with free guidance on application security.
- **MITRE ATLAS:** a catalogue of attacks on AI systems.
- **NIST AI RMF:** a US framework for managing AI risk.
- **ISO/IEC 42001:** the international standard for managing AI in an organisation.
- **EU AI Act:** the European law on AI, with duties that depend on the risk.
- **Risk tier:** the level of risk that decides which duties apply.
- **AI management system:** the roles, rules and checks for AI in an organisation.

## 16. Self-check questions and an exercise
1. Which framework is for attacker tactics?
2. Which is certifiable?
3. Why is the agentic list separate?
**Exercise.** Map a hiring-screening model to frameworks.
**Answers.** 1) MITRE ATLAS. 2) ISO/IEC 42001. 3) Agents add autonomy, tools and memory risks. Exercise: likely high-risk under the EU AI Act; apply NIST RMF govern/map, OWASP checks, bias evaluation, human oversight.

## 17. Further reading
- [genai.owasp.org](https://genai.owasp.org) (checked); [atlas.mitre.org](https://atlas.mitre.org) (verify); [nist.gov](https://nist.gov) AI RMF.
- EU AI Act text via [eur-lex.europa.eu](https://eur-lex.europa.eu) (verify).
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) and [MITRE ATLAS](https://atlas.mitre.org/) (verify).

## 18. Gaps identified and filled
**Also covered:** Purpose mapping, register, verification note for ASI names.

---
**Previous:** [Foundations and attack surface](15-AI-Security-Foundations-and-Attack-Surface.md) · **Next:** [Threat modelling AI systems](17-Threat-Modelling-AI-Systems.md) · [Learning path](../LEARNING-PATH.md)
