# 12 Architecture documentation and stakeholder skills

**Step 21 of 204** · [Stage 2: Core Azure](../LEARNING-PATH.md#stage-2-core-azure) · about 2.5 h


> Information reflects December 2026. Referenced by [System Design 01](../05%20System%20Design%20Concepts/01-Requirements-and-Trade-offs.md).

## 1. Title and learning goals
- Document architecture with C4 diagrams and ADRs.
- Run trade-off analysis and communicate to different audiences.
- Facilitate requirement and risk discussions.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[System Design 01](../05%20System%20Design%20Concepts/01-Requirements-and-Trade-offs.md).

## 4. Why
A design nobody understands cannot be built, reviewed or maintained. The Solution Architect role is half communication.

## 5. What it is
**Plain language.** Writing down the design and the reasons in a form the audience can use.
**Technical definition.** *C4 model*: Context, Containers, Components, Code views. *ADR*: Architecture Decision Record (context, decision, consequences). *HLD/LLD*: high/low-level design. *Quality attribute scenarios*: testable non-functional requirements.

## 6. How it works
1. Gather requirements and constraints; list stakeholders (business, security, ops, finance).
2. Context diagram (system and its users/neighbours) → container diagram (deployable parts) → component diagram only where needed.
3. Record each significant decision as an ADR with alternatives considered.
4. Analyse trade-offs against quality attributes; document risks and assumptions.
5. Review with stakeholders; keep documents in the repository.

![Animated diagram: 6. How it works](../images/01-12-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Req[Requirements + constraints] --> C4[C4 diagrams] --> ADR[ADRs] --> Rev[Stakeholder review] --> Build[Delivery]
    Rev -->|feedback| Req
```

</details>

ADR template:
```
# ADR-007: Use Container Apps instead of AKS
Status: Accepted (2026-12-14)
Context: Team of 4, 6 services, no Kubernetes API needs.
Decision: Container Apps.
Alternatives: AKS (more control, more operations), App Service.
Consequences: Less operations effort; limited operator ecosystem; revisit if >30 services.
```

## 7. Need and when to use it
Use for any shared or long-lived system; scale detail to risk. Skip heavy documents for throwaway prototypes.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Diagrams as code | Mermaid in GitHub/Azure DevOps wiki | Mermaid | Mermaid | Structurizr, PlantUML, draw.io |
| Official icons | Azure architecture icons | AWS icons | GCP icons | n/a |
| Reference architectures | Azure Architecture Center | AWS Architecture Center | Cloud Architecture Center | n/a |
| Decision records | ADRs in Git | ADRs | ADRs | MADR |

## 9. How to use it (hands-on)
1. Create `docs/adr/0001-record-architecture-decisions.md` in your repo.
2. Draw a Mermaid context diagram:
![Animated diagram: 9. How to use it hands-on](../images/01-12-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Customer((Customer)) --> Sys[Ticketing system] --> Pay[Payment provider]
    Staff((Staff)) --> Sys
```

</details>
3. Write 3 quality attribute scenarios, e.g. "Under 10,000 concurrent users, 95% of searches return in under 500 ms".
4. Hold a 30-minute review; capture actions.

## 10. Architecture patterns and a reference scenario
Stakeholder map: executives (cost, risk, time), product (features), security (controls), operations (supportability), developers (clarity).
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-12-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Arch[Solution Architect] --> Exec[Exec: cost + risk summary]
    Arch --> Sec[Security: threat model]
    Arch --> Ops[Ops: runbooks, SLOs]
    Arch --> Dev[Developers: ADRs, C4]
```

</details>

## 11. Well-Architected view
Documentation supports Operational Excellence; ADRs record trade-offs across all pillars.

## 12. Security, governance and cost
No secrets or real tenant IDs in documents; classify diagrams; keep a risk register. Cost: estimate with the provider's calculator, label as estimate, and state assumptions.

## 13. Common pitfalls and anti-patterns
- Diagrams with unexplained boxes and arrows.
- Mixing abstraction levels.
- Decisions without recorded reasons.
- Documents that are never updated.

## 14. Solution Architect decision lens
**Trade-offs:** detail vs maintainability. **Ask:** Who reads this? What decision should it enable? **Checklist:** [ ] audience [ ] C4 context + container [ ] ADRs [ ] risks [ ] assumptions [ ] review.

## 15. Glossary
C4; ADR; HLD; LLD; quality attribute; stakeholder; risk register; assumption; constraint.

## 16. Self-check questions and an exercise
1. What does an ADR capture?
2. Which C4 level shows deployable parts?
3. How tailor a message to an executive?
**Exercise.** Write an ADR for choosing a message broker.
**Answers.** 1) Context, decision, alternatives, consequences. 2) Container. 3) Lead with outcome, cost, risk. Exercise: compare Service Bus and Event Hubs against ordering, throughput and cost.

## 17. Further reading
- [Architecture templates in this repository](../templates/README.md)
- c4model.com; adr.github.io; Azure Architecture Center (verify all).

## 18. Gaps identified and filled
**Also covered:** fulfils the cross-link from System Design 01.

---
**Previous:** [Well-Architected and disaster recovery](11-Well-Architected-Framework-and-Disaster-Recovery.md) · **Next:** [The Solution Architect role and enterprise architecture (TOGAF)](../21%20Solution%20Architect%20Practice/01-Solution-Architect-Role-and-Enterprise-Architecture.md) · [Learning path](../LEARNING-PATH.md)
