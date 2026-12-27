# 07 Architecture reviews

**Step 192 of 218** · [Stage 11: Architect practice and capstones](../LEARNING-PATH.md#stage-11-architect-practice-and-capstones) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Choose the right weight of review for a change.
- Run a scenario based review and a Well-Architected review.
- Write findings that teams act on.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Quality attribute requirements](01-Quality-Attribute-Requirements.md), [Governance and technical debt](06-Architecture-Governance-and-Technical-Debt.md).

## 4. Why
A design mistake found on a whiteboard costs an hour. Found in production it costs a project. Reviews also spread knowledge and keep decisions visible. Done badly they become a gate that teams avoid.

## 5. What it is
**Plain language.** A second pair of eyes checks a design against what it must achieve.
**Analogy.** A building inspection before the walls are closed, while the wiring can still be changed.
**Technical definition.** An *architecture review* evaluates decisions against quality attribute scenarios, constraints and standards, and records risks, trade-offs and actions. *ATAM* (Architecture Tradeoff Analysis Method) is the formal scenario based form.

## 6. How it works
![Animated diagram: 6. How it works](../images/11-07-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C["Context sent: goals and diagrams"]
    R["Reviewers read: before meeting"]
    W["Walk scenarios: on the diagrams"]
    F["Findings: risk, trade-off"]
    A["Actions: owner and date"]
    D["Owner decides: records it"]
    C -->|1. send| R
    R -->|2. meet| W
    W -->|3. note| F
    F -->|4. assign| A
    A -->|5. accept| D
    D -->|6. revisit| C
```

</details>
*A finding without an owner will not be fixed.*

1. The team sends context: goals, top scenarios, diagrams and decision records.
2. Reviewers read before the meeting.
3. The team walks through the top scenarios on the diagrams.
4. Reviewers note **risks**, **sensitivity points** (one choice strongly affects one quality) and **trade-off points** (one choice helps one quality and hurts another).
5. Each finding gets a severity, an owner and a date.
6. The author decides. The review advises, except for agreed mandatory controls.

## 7. Need and when to use it
**Use** for new systems, changes that are costly to reverse, new technology, sensitive data and after serious incidents.
**Do not** review every pull request at this level. Use automated policy checks for routine rules.

## 8. Alternatives comparison
| Form | Effort | Fits |
|---|---|---|
| Peer review of a decision record | Under 1 h | One decision |
| Lightweight review | 1–2 h | A feature or service |
| Well-Architected review | Half a day | A workload on a cloud |
| ATAM | 2 days or more | Large or high risk systems |
| Automated checks (Azure Policy, pipeline rules) | Continuous | Standards with a yes or no answer |

Azure offers the Well-Architected Review assessment and Azure Advisor. AWS has the Well-Architected Tool; Google Cloud has its Architecture Framework (verify current names).

## 9. How to use it (hands-on, Azure first)
A one page review record:

```markdown
System: Claims intake        Date: 2027-01-12      Reviewers: security, operations, data
Scenarios checked: Q1 peak load, Q2 zone failure, Q4 audit

| # | Finding | Type | Severity | Owner | Due |
|---|---|---|---|---|---|
| 1 | Single database instance, Q2 cannot be met | Risk | High | Priya | before go-live |
| 2 | Queue depth decides how fresh the status page is | Sensitivity | Medium | Arun | sprint 4 |
| 3 | Field encryption helps audit, slows search | Trade-off | Medium | Meera | decision record |

Outcome: proceed with conditions (finding 1).
```

To collect Advisor recommendations as input (verify the flags in your CLI version):
```bash
az advisor recommendation list --category HighAvailability -o table
```

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/11-07-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Ch["A change: how risky?"]
    L["Automated checks: routine"]
    M["Peer review: one hour"]
    H["Board review: high risk"]
    Ch -->|1. low| L
    Ch -->|2. medium| M
    Ch -->|3. high| H
```

</details>
*One heavy gate for everything teaches people to avoid it.*

**Reference scenario.** A company sends every change to a monthly board. Teams wait weeks, then hide changes. The new rule has three levels: routine changes pass automated checks, medium changes get a one hour peer review within a week, and only high risk changes go to the board.

### Worked failure walkthroughs: reviews that do not help
**The review comes after the build.** Findings are true and ignored because release is Friday. *Recovery:* hold an early 45 minute review on the first diagrams, then a short check before release.

**Opinions instead of requirements.** "I would have used events." *Signal:* no scenario is named. *Recovery:* every finding must say which scenario or control it affects.

**Findings vanish.** The next incident is finding 1 from last year. *Recovery:* put findings in the team's backlog with an owner and date, and report open High ones monthly.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Finds single points of failure. |
| Security | Checks trust boundaries and controls. |
| Cost optimization | Challenges oversizing. |
| Operational excellence | Asks who runs it and how. |
| Performance efficiency | Tests load assumptions. |

## 12. Security, governance and cost
- Some controls are mandatory (law, security). Say which, so advice and rules are not confused.
- Findings can describe weaknesses: restrict who reads them.
- Measure the review too: waiting time, findings closed, incidents a review should have caught.

## 13. Common pitfalls and anti-patterns
- One heavy process for every change.
- Reviewers who redesign instead of review.
- No written outcome.
- No date for the next look.
- Approval treated as proof that the system is safe.

## 14. Solution Architect decision lens
**Trade-offs:** control against delivery speed; consistency against team freedom.
**Ask:** What is costly to reverse here? Which scenario is at risk? Who accepts the remaining risk?
**Checklist:**
- [ ] Review level matches risk.
- [ ] Scenarios and records sent in advance.
- [ ] Findings have severity, owner and date.
- [ ] Accepted risks have a named person.

## 15. Glossary
- **Risk, sensitivity point, trade-off point:** what could go wrong; a choice that strongly changes one quality; a choice that helps one quality and harms another.
- **ATAM:** a method for reviewing an architecture through its trade-offs.
- **Architecture review board (ARB):** the group that reviews important designs.
- **Fitness function:** automated test of an architectural property; for example, "no service reads another service's database".

## 16. Self-check questions and an exercise
1. What is the difference between a sensitivity point and a trade-off point?
2. Who decides after a review?
3. How do you stop reviews slowing delivery?
4. What makes a finding actionable?

**Exercise.** Write two findings for a web app that stores passwords in its own table and runs on one server.

**Answers.** 1) One affects a single quality strongly; the other helps one and hurts another. 2) The design owner, except for mandatory controls. 3) Levels by risk and automated checks. 4) Scenario, severity, owner, date. Exercise: own password storage is a security risk (use an identity provider); one server cannot meet an availability scenario (add instances across zones).

## 17. Further reading
- SEI, [Architecture Tradeoff Analysis Method](https://www.sei.cmu.edu/library/architecture-tradeoff-analysis-method-collection/) (verify).
- Microsoft Learn: [Azure Well-Architected Review](https://learn.microsoft.com/assessments/) (verify).
- Ford, Parsons and Kua, *Building Evolutionary Architectures*.

## 18. Gaps identified and filled
**Also covered:** review levels, record template, automated checks.
**Verify:** CLI flags and assessment names.

---
**Previous:** [Architecture governance and technical debt](06-Architecture-Governance-and-Technical-Debt.md) · **Next:** [Presenting to executives](08-Presenting-to-Executives.md) · [Learning path](../LEARNING-PATH.md)
