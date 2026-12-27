# 11 The Solution Architect role and enterprise architecture (TOGAF)

**Step 22 of 204** · [Stage 2: Core Azure](../LEARNING-PATH.md#stage-2-core-azure) · about 3 h


> Information reflects December 2026. Not legal, financial or career advice; verify exam codes and framework versions.

## 1. Title and learning goals
- Distinguish solution, enterprise, technical and domain architects.
- Describe the TOGAF ADM at a high level and where solution architects fit.
- Define principles, standards and a target architecture.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[architecture documentation](10-Architecture-Documentation-and-Stakeholder-Skills.md).

## 4. Why
Knowing where your work sits between strategy and delivery explains who you must align with and what artefacts they expect.

## 5. What it is
**Plain language.** Enterprise architects set direction across the whole organisation; solution architects design one solution that fits that direction and meets a business need.
**Technical definition.** *Solution architect*: owns end-to-end design of a solution (functional, non-functional, integration, security, cost). *Enterprise architect*: capability maps, standards, roadmap. Frameworks: TOGAF (method), Zachman (taxonomy), ArchiMate (modelling language), Azure Cloud Adoption Framework (cloud-specific).

**Analogy.** The enterprise architect is the city planner. The solution architect designs one building that must fit into the plan. The technical lead runs the building site. In a small company one person does all three, and it helps to know which hat you are wearing.

| Role | Thinks about | Time | Typical question |
|---|---|---|---|
| Enterprise architect | The whole organisation | Years | Do we need five customer databases? |
| **Solution architect** | One solution, end to end | Months | How do we build this, safely and within budget? |
| Domain or cloud architect | One area, such as network or data | Months | What is the standard way to connect? |
| Technical lead | One team's code | Weeks | How do we split this work? |

## 6. How it works
TOGAF ADM phases: Preliminary → A Architecture Vision → B Business Architecture → C Information Systems (data, application) → D Technology Architecture → E Opportunities and Solutions → F Migration Planning → G Implementation Governance → H Architecture Change Management, with Requirements Management at the centre.
![Animated diagram: 6. How it works](../images/02-11-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    P[Preliminary] --> A[A Vision] --> B[B Business] --> C[C Info systems] --> D[D Technology] --> E[E Opportunities] --> F[F Migration planning] --> G[G Implementation governance] --> H[H Change management] --> A
    Req((Requirements)) -.centre.-> A & B & C & D & E & F & G & H
```

</details>
Solution architect daily work: clarify requirements, assess options, model the solution, write ADRs, review designs, support delivery teams, manage risks, communicate to stakeholders.

### Walk through it: a week in the job
The shop wants customers to return goods online.

- **Monday, ask.** Talk to the warehouse, finance and support. You learn that 30 percent of returns arrive without a receipt. Nobody had written that down.
- **Tuesday, compare.** Build it, buy it, or extend the order system. Write one page for each, with cost and risk.
- **Wednesday, check the rules.** The company standard says: sign-in with Entra ID, data stays in India. One of the products fails the second rule.
- **Thursday, draw and test the idea.** Two diagrams and one small experiment with the riskiest part, the link to the bank.
- **Friday, decide together.** Present the recommendation, note two objections, write the ADR.

Notice how little of this is drawing. **Most of the job is finding out what is really needed, and making sure people agree.**

**Do you need TOGAF?** Know its words, because large organisations use them. You rarely need every phase. For one project, a vision, a target picture, a plan and a way to handle changes are usually enough.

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/02-11-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Strat[Business strategy] --> EA[Enterprise architecture: principles, roadmap]
    EA --> SA[Solution architecture: this project]
    SA --> Dev[Delivery teams]
    Dev -->|feedback| SA --> EA
```

</details>

### Worked failure walkthrough: the ivory tower
1. **What happened.** An architect designed the returns system alone for six weeks and handed over a finished document.
2. **Signal.** The developers built something else. In the review everyone was polite, and nothing changed.
3. **Why.** The design needed a message system that the team had never run, for forty returns a day. They were right to ignore it.
4. **Repair.** Sit with the team for two days. Keep the parts that solve a real problem, and drop the rest. Write down together what was decided.
5. **Prevent.** Show a rough sketch in the first week. Work on the riskiest part yourself. Stay until the system runs in production, and learn from its first incident.

**A second failure: the principle without a cost.** "We always use the best tool" sounds good and decides nothing. A useful principle hurts a little: "We prefer managed services, **even when they cost more per month**, because we have three engineers."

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
- **Solution architect:** designs one solution and makes sure it can be built and run.
- **Enterprise architect:** sets direction and standards for the whole organisation.
- **TOGAF:** a widely used framework for enterprise architecture.
- **ADM:** Architecture Development Method: the cycle of steps inside TOGAF.
- **ArchiMate:** a drawing language for enterprise architecture.
- **Zachman:** a grid for sorting architecture descriptions by question and viewpoint.
- **Principle:** a rule that guides many decisions.
- **Capability:** something the business must be able to do, such as "take payments".
- **Target state:** the situation you want to reach.
- **Roadmap:** the planned steps from today to the target.

## 16. Self-check questions and an exercise
1. Solution vs enterprise architect?
2. Name TOGAF ADM phases A–H.
3. What is an architecture principle?

**Exercise.** Write three principles for a company moving to Azure.

**Answers.** 1) One solution vs organisation-wide direction. 2) Vision, Business, Information Systems, Technology, Opportunities and Solutions, Migration Planning, Implementation Governance, Change Management. 3) A durable rule with rationale and implications guiding decisions. Exercise: managed services first; identity via Entra only; everything as code.

## 17. Further reading
- [opengroup.org/togaf](https://opengroup.org/togaf) (verify)
- Microsoft Cloud Adoption Framework
- [Azure Architecture Center](https://learn.microsoft.com/azure/architecture/) (Microsoft Learn).

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Architecture documentation and stakeholder skills](10-Architecture-Documentation-and-Stakeholder-Skills.md) · **Next:** [Azure governance: management groups, Policy, RBAC and ARM internals](12-Azure-Governance-Policy-RBAC-and-ARM-Internals.md) · [Learning path](../LEARNING-PATH.md)
