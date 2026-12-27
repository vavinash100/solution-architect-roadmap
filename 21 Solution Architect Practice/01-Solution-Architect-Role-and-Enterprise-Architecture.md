# 01 The Solution Architect role and enterprise architecture (TOGAF)

**Step 22 of 204** · [Stage 2: Core Azure](../LEARNING-PATH.md#stage-2-core-azure) · about 3 h


> Information reflects December 2026. Not legal, financial or career advice; verify exam codes and framework versions.

## 1. Title and learning goals
- Distinguish solution, enterprise, technical and domain architects.
- Describe the TOGAF ADM at a high level and where solution architects fit.
- Define principles, standards and a target architecture.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Cloud 12 architecture documentation](../01%20Cloud%20Architecture%20Foundations/12-Architecture-Documentation-and-Stakeholder-Skills.md).

## 4. Why
Knowing where your work sits between strategy and delivery explains who you must align with and what artefacts they expect.

## 5. What it is
**Plain language.** Enterprise architects set direction across the whole organisation; solution architects design one solution that fits that direction and meets a business need.
**Technical definition.** *Solution architect*: owns end-to-end design of a solution (functional, non-functional, integration, security, cost). *Enterprise architect*: capability maps, standards, roadmap. Frameworks: TOGAF (method), Zachman (taxonomy), ArchiMate (modelling language), Azure Cloud Adoption Framework (cloud-specific).

## 6. How it works
TOGAF ADM phases: Preliminary → A Architecture Vision → B Business Architecture → C Information Systems (data, application) → D Technology Architecture → E Opportunities and Solutions → F Migration Planning → G Implementation Governance → H Architecture Change Management, with Requirements Management at the centre.
![Animated diagram: 6. How it works](../images/21-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    P[Preliminary] --> A[A Vision] --> B[B Business] --> C[C Info systems] --> D[D Technology] --> E[E Opportunities] --> F[F Migration planning] --> G[G Implementation governance] --> H[H Change management] --> A
    Req((Requirements)) -.centre.-> A & B & C & D & E & F & G & H
```

</details>
Solution architect daily work: clarify requirements, assess options, model the solution, write ADRs, review designs, support delivery teams, manage risks, communicate to stakeholders.

## 7. Need and when to use it
Use frameworks as a toolbox, not a checklist: adapt to organisation size. **Avoid** heavy ADM documentation for small projects.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Cloud adoption method | Cloud Adoption Framework | AWS CAF | Google Cloud Adoption Framework | TOGAF, SAFe |
| Modelling | C4 + Mermaid, Visio | same | same | ArchiMate, Structurizr, draw.io |
| Reference architectures | Azure Architecture Center | AWS Architecture Center | Cloud Architecture Center | Industry models |

Use the provider's adoption framework for cloud programmes and TOGAF vocabulary when working with enterprise architecture teams.

## 9. How to use it (hands-on, Azure first)
1. Write a one-page role charter for yourself: scope, decisions you own, who you consult.
2. Pick a project; map ADM phases to artefacts you actually need (vision, capability map, target architecture, roadmap).
3. Create three architecture principles (for example 'prefer managed services', 'API first', 'secure by default') with rationale and implications.
4. Record each principle's exception process.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/21-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Strat[Business strategy] --> EA[Enterprise architecture: principles, roadmap]
    EA --> SA[Solution architecture: this project]
    SA --> Dev[Delivery teams]
    Dev -->|feedback| SA --> EA
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Architecture covers resilience requirements explicitly. |
| Security | Security architecture is a named deliverable. |
| Cost Optimization | Cost model is part of the design. |
| Operational Excellence | Governance and operating model defined. |
| Performance Efficiency | Performance targets agreed. |

## 12. Security, governance and cost
Risk register, security review checkpoints, compliance mapping are standard artefacts.

## 13. Common pitfalls and anti-patterns
- Ivory-tower architecture disconnected from delivery.
- Documents nobody reads.
- Framework worship.
- Skipping business context.

## 14. Solution Architect decision lens
**Trade-offs:** governance vs delivery speed. **Stakeholder questions:** What business outcome? Which standards apply? Who approves? **Checklist:** [ ] vision [ ] principles [ ] target state [ ] roadmap [ ] decision log.

## 15. Glossary
- Solution architect; enterprise architect; TOGAF; ADM; ArchiMate; Zachman; principle; capability; target state; roadmap.

## 16. Self-check questions and an exercise
1. Solution vs enterprise architect?
2. Name TOGAF ADM phases A–H.
3. What is an architecture principle?

**Exercise.** Write three principles for a company moving to Azure.

**Answers.** 1) One solution vs organisation-wide direction. 2) Vision, Business, Information Systems, Technology, Opportunities and Solutions, Migration Planning, Implementation Governance, Change Management. 3) A durable rule with rationale and implications guiding decisions. Exercise: managed services first; identity via Entra only; everything as code.

## 17. Further reading
- opengroup.org/togaf (verify)
- Microsoft Cloud Adoption Framework

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Architecture documentation and stakeholder skills](../01%20Cloud%20Architecture%20Foundations/12-Architecture-Documentation-and-Stakeholder-Skills.md) · **Next:** [Azure governance: management groups, Policy, RBAC and ARM internals](../01%20Cloud%20Architecture%20Foundations/15-Azure-Governance-Policy-RBAC-and-ARM-Internals.md) · [Learning path](../LEARNING-PATH.md)
