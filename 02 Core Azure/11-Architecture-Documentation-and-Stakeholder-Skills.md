# 11 Architecture documentation and stakeholder skills

**Step 22 of 218** · [Stage 2: Core Azure](../LEARNING-PATH.md#stage-2-core-azure) · about 2.5 h


> Information reflects December 2026. Referenced by [Requirements and trade-offs](../01%20Start%20Here/06-Requirements-and-Trade-offs.md).

## 1. Title and learning goals
- Document architecture with C4 diagrams and ADRs.
- Run trade-off analysis and communicate to different audiences.
- Facilitate requirement and risk discussions.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Requirements and trade-offs](../01%20Start%20Here/06-Requirements-and-Trade-offs.md).

## 4. Why
A design nobody understands cannot be built, reviewed or maintained. The Solution Architect role is half communication.

## 5. What it is
**Plain language.** Writing down the design and the reasons in a form the audience can use.
**Technical definition.** *C4 model*: Context, Containers, Components, Code views. *ADR*: Architecture Decision Record (context, decision, consequences). *HLD/LLD*: high/low-level design. *Quality attribute scenarios*: testable non-functional requirements.

**Analogy.** A map. A tourist, a bus driver and an electrician need different maps of the same city. One map with everything on it helps nobody.

| Reader | Their question | Give them |
|---|---|---|
| Executive | What does it cost, and what can go wrong? | One page: decision, cost, top three risks |
| Product owner | When do I get which feature? | Context diagram and roadmap |
| Developer | What do I build, and what does it talk to? | Container diagram, API contract, ADRs |
| Security | Where does data cross a boundary? | Data flow diagram with trust boundaries |
| Operations | How do I know it is broken, and what do I do? | Runbook, dashboards, contacts |

## 6. How it works
1. Gather requirements and constraints; list stakeholders (business, security, ops, finance).
2. Context diagram (system and its users/neighbours) → container diagram (deployable parts) → component diagram only where needed.
3. Record each significant decision as an ADR with alternatives considered.
4. Analyse trade-offs against quality attributes; document risks and assumptions.
5. Review with stakeholders; keep documents in the repository.

![Animated diagram: 6. How it works](../images/02-11-1.svg)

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

### Walk through it: from a question to a decision record
The shop must choose how to send order emails.

1. **Write the question** in one sentence: "How do we send order emails without slowing down checkout?"
2. **List what matters:** checkout under one second, no lost emails, no extra server to run.
3. **Compare two or three real options.** *Send inside checkout:* simple, but checkout waits and fails with the email system. *Queue plus a function:* one more part, but checkout does not wait. *Buy a service:* quick, with a monthly cost.
4. **Decide, and write down the price of the decision:** "Queue plus a function. An email may arrive a minute late. Someone must watch the dead-letter queue."
5. **Say when to look at it again:** "If we send more than 100,000 emails a day."

It takes twenty minutes and fits on half a page. In two years it will answer the question "why on earth did they do this?"

**A test for any diagram.** Show it for one minute to someone who was not in the meeting, and ask them to explain it. If they cannot, add a title, a legend and a label on every arrow.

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
![Animated diagram: 9. How to use it hands-on](../images/02-11-2.svg)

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/02-11-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Arch[Solution Architect] --> Exec[Exec: cost + risk summary]
    Arch --> Sec[Security: threat model]
    Arch --> Ops[Ops: runbooks, SLOs]
    Arch --> Dev[Developers: ADRs, C4]
```

</details>

### Worked failure walkthrough: the decision nobody wrote down
1. **What happened.** The first team kept order numbers in a special format, because the tax office asked for it. Nobody recorded why.
2. **A year later** a new developer "cleaned up" the format. The code was better, and every test passed.
3. **Signal.** In April the accountant could not submit the yearly report.
4. **Cost.** Two weeks of repair, for a reason that would have fitted in two lines.
5. **Fix.** Write the ADR now, even late, and mark it "recorded afterwards". Link it from the code.
6. **Prevent.** Add one question to the pull request template: "Does this change a decision? If yes, link the ADR."

**A second failure: the 80 page document.** The design was approved because nobody had read it. The missing backup plan was on page 61. **Fix:** one page on top with the decisions, the open questions and the risks. Everything else is an appendix.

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
- **C4:** a way to draw architecture at four levels: context, containers, components and code.
- **ADR:** architecture decision record: one decision, its reasons and its consequences.
- **HLD:** high-level design: the main parts and how they connect.
- **LLD:** low-level design: the details needed to build one part.
- **Quality attribute:** a measurable property, such as speed or availability.
- **Stakeholder:** anyone affected by the decision.
- **Risk register:** the list of known risks, with owners and actions.
- **Assumption:** something you treat as true but have not confirmed.
- **Constraint:** a limit you cannot change, such as a law or a date.

## 16. Self-check questions and an exercise
1. What does an ADR capture?
2. Which C4 level shows deployable parts?
3. How tailor a message to an executive?
**Exercise.** Write an ADR for choosing a message broker.
**Answers.** 1) Context, decision, alternatives, consequences. 2) Container. 3) Lead with outcome, cost, risk. Exercise: compare Service Bus and Event Hubs against ordering, throughput and cost.

## 17. Further reading
- [Architecture templates in this repository](../templates/README.md)
- [c4model.com](https://c4model.com); [adr.github.io](https://adr.github.io); Azure Architecture Center (verify all).
- [The C4 model](https://c4model.com/) and [Architecture decision records](https://adr.github.io/) (verify).

## 18. Gaps identified and filled
**Also covered:** fulfils the cross-link from step 6.

---
**Previous:** [Well-Architected and disaster recovery](10-Well-Architected-Framework-and-Disaster-Recovery.md) · **Next:** [The Solution Architect role and enterprise architecture (TOGAF)](12-Solution-Architect-Role-and-Enterprise-Architecture.md) · [Learning path](../LEARNING-PATH.md)
