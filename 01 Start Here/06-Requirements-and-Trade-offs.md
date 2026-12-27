# 06 Requirements and trade-offs

**Step 6 of 204** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 2 h


> Information reflects December 2026 (service names checked where marked, otherwise June 2026). Check current pricing and limits before relying on them. Azure is the primary reference.

## 1. Title and learning goals
After this document you can:
- Turn a vague request ("build a ticketing site") into a user journey, features, quality goals and business rules.
- Write measurable targets (SLOs) and name the rules that must never be broken (invariants).
- Record a design decision, its alternatives and its consequences in a short note.

## 2. Level path
- **Novice:** sections 4–6, 15.
- **Practitioner:** sections 7–9, 12–13, 16.
- **Architect:** sections 10–14: constraints, trade-off conversations, decision records.

## 3. Prerequisites
None.

## 4. Why
Teams often pick technology first and discover later that the design cannot meet a business rule, such as selling one seat to two buyers. Design the user journey before choosing the technology. Without written requirements, every stakeholder carries a different picture, and the design gets judged against moving targets.

## 5. What it is
**Plain language.** Requirements say what the system must do and how well it must do it, and trade-offs say what you give up to get it.

**Analogy.** Building a house: rooms are features; "quiet, warm, and under budget" are quality goals; "the gas line must never leak" is a rule that cannot bend.

**Technical definition.** *Functional requirements* describe behaviour. *Non-functional (quality) requirements* describe measured properties such as latency, availability and cost. A *business invariant* is a rule that must hold in every state. A *trade-off* is a deliberate choice where improving one property worsens another.

## 6. How it works
A repeatable flow:
1. **Start with a concrete user journey.** Ticketing: browse an event, hold a seat, pay, receive a confirmed ticket. Define who uses it, the main actions and what is outside the first release.
2. **Separate features from quality goals.** Features say *what*; latency, availability and cost say *how well*. Set a service-level objective (SLO) per critical journey with a measurement window. A fast event page is not a completed sale.
3. **Write down the rules that must hold.** One seat cannot be confirmed for two buyers. Define when a hold expires and how a late payment success changes the order. Separate data that may be briefly stale from decisions that need current truth.
4. **Expose constraints and trade-offs.** Estimate traffic, regions, retention, team size and budget. Stronger guarantees add coordination, latency and operating complexity. Treat provider limits and external payment dependencies as part of the design boundary.
5. **Record decisions and test assumptions.** Start with a design the team can operate, add components for a demonstrated need, write a short decision note, test the riskiest assumption first.

![Animated diagram: 6. How it works](../images/01-06-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A[Browse event] --> B[Hold and pay]
    B --> C[Confirm ticket]
    Q[Quality goals: latency, availability, cost] -.constrain.-> B
    R[Business invariant: one buyer per seat] -.constrain.-> B
```

</details>
*One journey, two kinds of requirements. The design must satisfy both the user action and its measurable guarantees.*

## 7. Need and when to use it
**Use it** at the start of any project, before a major redesign, and whenever a stakeholder says "make it faster/safer/cheaper" without a target.
**Do not over-use it** for a one-day prototype: a half-page note is enough. Skipping it for production work is the common error.

## 8. Alternatives comparison
This topic is a method, so the table compares the tools that support it. Verify names against current docs.

| Capability | Azure | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| Capture requirements and backlog | Azure Boards | (no first-party equivalent; Jira is typical) | (none; Jira) | Jira, Linear, GitHub Projects |
| Architecture review against pillars | Azure Well-Architected Review (Advisor) | AWS Well-Architected Tool | Google Cloud Architecture Framework | arc42, ATAM workshops |
| Decision records | Markdown ADRs in a repo | same | same | adr-tools, MADR |
| SLO tracking | Azure Monitor (alerts, workbooks) | CloudWatch (with SLO support, verify) | Cloud Monitoring SLOs | Sloth, OpenSLO |
| Estimation | Azure Pricing Calculator | AWS Pricing Calculator | Google Cloud Pricing Calculator | Infracost |

**Choose Azure tools when** your team already uses Azure DevOps or GitHub with Azure; **AWS/GCP tools when** the platform is there. The method is the same everywhere.

## 9. How to use it (hands-on, Azure first)
1. **Journey workshop (1 hour).** Draw the happy path and the three most likely failures on a whiteboard.
2. **Requirements table.** Create a table: journey | feature | quality goal | invariant | owner.
3. **Set an SLO.** Example: "99.9% of valid checkout attempts succeed over 28 days." In Azure Monitor, write the query that counts good and total events (see [Observability and SLOs](../03%20System%20Design/17-Observability-and-SLOs.md)).
4. **Record the decision.** Add `docs/adr/0001-seat-allocation.md` to the repo:

```markdown
# ADR 0001: Claim seats with a conditional database update
Status: Accepted | Date: 2026-12-14
Context: Two buyers may click the same seat within milliseconds.
Decision: Use one SQL UPDATE ... WHERE state = 'AVAILABLE'; check rows affected.
Alternatives: Distributed lock (more moving parts), optimistic version column.
Consequences: Simple and correct; hot events may need sharding later.
```
5. **Check against the Well-Architected Framework.** Azure portal → Azure Advisor, or the Well-Architected Review assessment (verify current location).
- AWS: use the AWS Well-Architected Tool. GCP: use the Architecture Framework checklists.

## 10. Architecture patterns and a reference scenario
**Scenario.** A ticketing platform for concerts. Peak sale: 20,000 users in the first minute, 500 seats per event.

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-06-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Requirements
      F[Features: browse, hold, pay, view order]
      Q[Quality: p95 browse < 300 ms, 99.9% checkout success]
      I[Invariant: one active owner per seat]
    end
    Requirements --> D[Decision notes ADRs]
    D --> A[Architecture: CDN + stateless API + SQL + queue]
    A --> T[Tests: concurrency, burst, failure]
    T -->|revise| Requirements
```

</details>
*Requirements drive decisions, decisions drive the design, and tests feed back into the requirements.*

### Worked failure walkthrough: the requirement nobody asked about
1. **What happened.** The shop asked for "a page that shows the stock". The team delivered it on time.
2. **Signal.** On the first Saturday, customers bought books that were not there. The page showed the stock from last night.
3. **Why.** Everyone had an idea of "stock" and nobody asked, "how old may the number be?" The owner thought *seconds*, and the team thought *a day*.
4. **Contain.** Show "about 5 left, checked at 02:00", and check the real number before payment.
5. **Fix.** Write it as something that you can measure: "The number is at most 60 seconds old. The final check happens at payment."
6. **Prevent.** For each requirement ask: how fast, how fresh, how many, how often, and what happens if not? The answer "I do not know" is a result too: write it down as an open question with a name.

## 11. Well-Architected view
The Azure Well-Architected Framework has five pillars; AWS and Google Cloud publish equivalent frameworks.

| Pillar | How requirements work affects it |
|---|---|
| Reliability | Availability targets and recovery objectives start as requirements. |
| Security | Data classes and trust boundaries are identified early. |
| Cost optimization | A budget is a constraint; unclear needs cause over-building. |
| Operational excellence | Measurable goals make dashboards and alerts meaningful. |
| Performance efficiency | Latency targets decide caching, scaling and data choices. |

## 12. Security, governance and cost
- Record who owns each requirement and who approves changes.
- Mark data classifications (public, internal, personal) at the start; they drive encryption and residency decisions.
- Cost driver: unknown requirements cause rework. **Tip:** timebox discovery and keep an assumptions list with an owner and a date to check.

## 13. Common pitfalls and anti-patterns
- Choosing technology before the journey is clear.
- "Fast and cheap and perfect" with no numbers.
- Treating a feature list as the whole requirement set.
- Targets without a measurement window or exclusions.
- Decisions that live only in someone's head.

## 14. Solution Architect decision lens
**Trade-offs:** strong consistency vs. latency; more components vs. operability; speed to market vs. rework risk.
**Ask stakeholders:** Who are the users? What is out of scope? What is the cost of one hour of downtime? Which data may be stale, and for how long? What is the team's size and skill? What is the monthly budget?
**Checklist:**
- [ ] One concrete journey written, with failure paths.
- [ ] Features and quality goals separated.
- [ ] Invariants named, with an authoritative record for each.
- [ ] SLO per critical journey, with a window.
- [ ] Riskiest assumption has a test planned.
- [ ] Decisions recorded as short notes.

## 15. Glossary
- **Functional requirement:** what the system does.
- **Non-functional requirement:** how well it does it (latency, availability, cost).
- **SLI (service level indicator):** a measured outcome, such as successful checkouts.
- **SLO (service level objective):** a target for an SLI over a window.
- **Invariant:** a rule that must always hold.
- **Trade-off:** a choice where one property improves and another worsens.
- **ADR (architecture decision record):** a short written decision with context and consequences.

## 16. Self-check questions and an exercise
1. Name one functional and one non-functional requirement for a ticket purchase.
2. Why is "the page loads fast" not enough for a ticketing launch?
3. What does an invariant protect, and who decides it?
4. Give one trade-off made when you demand strong consistency.

**Exercise.** Pick a food-delivery app. Write one journey, three quality goals with numbers, two invariants and one ADR.

**Answers.**
1. Functional: "hold a seat for 10 minutes"; non-functional: "p95 hold response under 400 ms."
2. A fast page does not complete the sale; the journey must also hold the seat and confirm payment correctly.
3. It protects business correctness (one buyer per seat); the business owner and the architect agree on it.
4. More coordination, so higher latency and lower availability during failures.
5. Exercise answer sample: invariant "an order is charged once"; SLO "99.5% of orders accepted within 2 s over 28 days"; ADR "use idempotency keys on payment calls."

## 17. Further reading
- Microsoft Learn: [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/) ([learn.microsoft.com/azure/well-architected/](https://learn.microsoft.com/azure/well-architected/)).
- Microsoft Learn: Azure Architecture Center ([learn.microsoft.com/azure/architecture/](https://learn.microsoft.com/azure/architecture/)).
- AWS: Well-Architected Framework ([docs.aws.amazon.com/wellarchitected/](https://docs.aws.amazon.com/wellarchitected/)).
- Google Cloud: Architecture Framework ([cloud.google.com/architecture/framework](https://cloud.google.com/architecture/framework)).
- MADR ([adr.github.io](https://adr.github.io)): decision-record template (verify).

## 18. Gaps identified and filled
**Also covered:** Method steps with a workshop plan; the requirements table; an ADR template; tool mapping across clouds; pillar mapping; pitfalls; stakeholder questions; glossary; exercise.
**Verify:** the Azure Advisor / Well-Architected Review location, and the CloudWatch SLO feature name.

---
**Previous:** [Data structures and algorithms for architects](05-Data-Structures-and-Algorithms-for-Architects.md) · **Next:** [Latency, throughput and capacity](07-Latency-Throughput-and-Capacity-Budgets.md) · [Learning path](../LEARNING-PATH.md)
