# 06 Architecture governance and technical debt

**Step 177 of 204** · [Stage 11: Architect practice and capstones](../LEARNING-PATH.md#stage-11-architect-practice-and-capstones) · about 3 h


> Information reflects December 2026. Not legal, financial or career advice; verify exam codes and framework versions.

## 1. Title and learning goals
- Run an architecture review board (ARB) that helps rather than blocks.
- Use ADRs, fitness functions and standards.
- Manage technical debt deliberately.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Role and EA](../02%20Core%20Azure/11-Solution-Architect-Role-and-Enterprise-Architecture.md); [landing zones](../02%20Core%20Azure/01-Azure-Landing-Zones-and-Governance.md).

## 4. Why
Without governance, designs drift; with too much, delivery stalls. Architects balance both.

## 5. What it is
**Plain language.** Light rules and reviews that keep many teams building compatible, safe systems; plus a plan for shortcuts taken.
**Technical definition.** *ARB*, *principles and standards*, *ADRs*, *fitness functions* (automated checks of architectural properties), *policy as code*, *technical debt* (deliberate/inadvertent, prudent/reckless).

**Analogy.** Traffic rules. Everyone drives on the same side, and nobody needs to ask the police before each journey. Only very large transports need a permit. Good governance works the same way: a few clear rules, automatic checks, and a meeting only for the unusual.

## 6. How it works
![Animated diagram: 6. How it works](../images/11-06-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Team[Team proposes design + ADR] --> Self{Within standards?}
    Self -->|yes| Go[Proceed: lightweight review]
    Self -->|no| ARB[ARB review: risk-based] --> Dec[Decision + conditions] --> Go
    Go --> Fit[Automated fitness functions + policy] --> Drift[Drift report]
```

</details>
1. Publish principles and approved patterns (paved roads).
2. Risk-based review: only high-impact/novel designs go to the ARB.
3. Decisions recorded as ADRs; exceptions have owner and expiry.
4. Automate checks: Azure Policy, dependency rules, performance tests, security scans.
5. Track technical debt in the backlog with cost of delay; schedule repayment.

### In short: technology radar and Wardley maps
**Technology radar:** one page that sorts technologies into *Adopt, Trial, Assess, Hold*. Review it every quarter, and give each entry an owner and a reason. It answers "may we use this?" without a meeting.

**Wardley map:** draw what users need at the top and the parts beneath it, then place each part from left to right by maturity: new idea, custom built, product, commodity. It helps with build or buy: invest on the left where you are different, and buy on the right. Building your own commodity, such as a login system, stands out at once.

### Walk through it: which design needs a meeting?
A company has 12 teams. Before, every design went to the board, and the waiting time was five weeks. The new rule has three lanes:

| Lane | When | What happens |
|---|---|---|
| **Green** | Uses the approved way ("paved road") | Nothing. Automatic checks only |
| **Yellow** | Something new inside one team | A short decision record, read by one architect within two days |
| **Red** | Personal data in a new place, a new technology for all, or high cost | 45 minutes with the board |

About 80 percent became green. The board now has time for the difficult cases.

**A rule that is checked by a machine** is better than one in a document. "No service may read another service's database" becomes a test that fails in the pipeline.

### Technical debt, explained with money
A shortcut is a loan. You get speed today and pay **interest** every month: slower changes, more mistakes. A loan can be sensible, for example to be ready for the Christmas sale. It becomes dangerous when nobody writes it down.

| Item | Interest | Cost to repay | Decision |
|---|---|---|---|
| Old payment library | 3 days a month | 10 days | Now: it pays off after four months |
| Ugly admin page | 1 hour a month | 15 days | Leave it |

## 7. Need and when to use it
Use for organisations with several teams or regulated systems. **Avoid** reviews that gate every change or occur after build completion.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Policy as code | Azure Policy, Bicep/Terraform checks | Config, SCPs, CloudFormation Guard | Org Policy, Policy Controller | OPA, Conftest, Checkov |
| Architecture checks | ArchUnit/NetArchTest in CI | same | same | ArchUnit, dependency-cruiser |
| Debt tracking | Azure Boards/GitHub Issues, SonarQube | same | same | Jira, SonarQube |

Prefer automated guardrails over manual gates wherever the rule can be coded.

## 9. How to use it (hands-on, Azure first)
1. Set an ADR template and repository folder; require an ADR for decisions affecting more than one team.
2. Define 5 standards with rationale and automated checks (for example 'no public storage', 'all services emit traces').
3. Add an ARB schedule: weekly 45 minutes, pre-read, risk criteria for entry.
4. Create a technical-debt register (item, impact, cost to fix, trigger) and review quarterly.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/11-06-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Princ[Principles + standards] --> Tpl[Templates / paved roads] --> Teams
    Teams --> CI[CI fitness functions + policy] --> Dash[Compliance dashboard] --> ARB[ARB focuses on exceptions]
```

</details>

### Worked failure walkthrough: the board that everyone avoided
1. **What happened.** The board met once a month and wanted 30 pages for each design. Teams began to call their projects "a small change".
2. **Signal.** Officially there were four designs in a year. In reality, two teams had built two different sign-in systems.
3. **Why.** The way through the board was more painful than the risk of being caught.
4. **Fix.** Three lanes, two pages, an answer within a week. The board must also *offer* something: ready-made templates that save the team a week of work.
5. **Prevent.** Measure the board itself: how long does an answer take, and how many teams come **voluntarily**? If nobody comes by choice, change the board and not the teams.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Reliability standards enforced consistently. |
| Security | Security baselines as policy. |
| Cost Optimization | Cost guardrails (tags, budgets). |
| Operational Excellence | Core: operating model. |
| Performance Efficiency | Performance budgets as tests. |

## 12. Security, governance and cost
Exceptions are logged with owner, risk and expiry; audits use the decision log.

## 13. Common pitfalls and anti-patterns
- ARB as bottleneck.
- Standards without rationale.
- Debt hidden from stakeholders.
- Governance after the fact.

## 14. Solution Architect decision lens
**Trade-offs:** autonomy vs consistency. **Stakeholder questions:** What are the high-risk decisions? Which rules can be automated? **Checklist:** [ ] principles [ ] ADRs [ ] risk-based ARB [ ] automated checks [ ] debt register.

## 15. Glossary
- **ARB:** the group that reviews important designs.
- **ADR:** architecture decision record: one decision, its reasons and its consequences.
- **Fitness function:** an automatic test of an architectural property.
- **Policy as code:** rules written in files and checked automatically.
- **Technical debt:** the extra work that a quick solution causes later.
- **Paved road:** the supported, easy way to do a common task.
- **Exception:** a recorded permission to differ from the standard, with an end date.
- **Drift:** a difference between the real environment and its definition in code.

## 16. Self-check questions and an exercise
1. What is a fitness function?
2. How keep an ARB lightweight?
3. Deliberate vs inadvertent debt?

**Exercise.** Define entry criteria for ARB review.

**Answers.** 1) An automated check that an architectural characteristic holds. 2) Risk-based entry, pre-reads, time-boxed decisions, automated checks. 3) Chosen knowingly for speed vs created by lack of knowledge. Exercise: new data store, external exposure, personal data, spend above threshold, novel pattern.

## 17. Further reading
- 'Building Evolutionary Architectures' (book)
- Team Topologies (book)

- [Technical debt](https://martinfowler.com/bliki/TechnicalDebt.html) by Martin Fowler and the [Technology Radar](https://www.thoughtworks.com/radar) (Thoughtworks, verify).

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [RFPs, proposals and client engagement](05-RFP-Proposal-and-Client-Engagement.md) · **Next:** [Architecture reviews](07-Architecture-Reviews.md) · [Learning path](../LEARNING-PATH.md)
