# 01 Quality attribute requirements

**Step 186 of 219** · [Stage 11: Architect practice and capstones](../LEARNING-PATH.md#stage-11-architect-practice-and-capstones) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Turn words such as "fast", "secure" and "reliable" into measurable requirements.
- Write a quality attribute scenario and rank scenarios with stakeholders.
- Show which design decision answers which requirement.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Requirements and trade-offs](../01%20Start%20Here/06-Requirements-and-Trade-offs.md), [The Solution Architect role](../02%20Core%20Azure/12-Solution-Architect-Role-and-Enterprise-Architecture.md).

## 4. Why
Features say what a system does. Quality attributes say how well it does it, and they drive most of the architecture: the number of regions, the database, the security model and the bill. A requirement nobody can test ("the system must be scalable") cannot be designed for, priced or accepted.

## 5. What it is
**Plain language.** A quality attribute requirement states how good the system must be at something, with a number and a situation.
**Analogy.** A lift is not specified as "strong and quick". It is specified as a load, a number of people and a waiting time at rush hour.
**Technical definition.** *Quality attributes* (also called non-functional requirements) include performance, availability, security, modifiability, operability, cost and accessibility. A *quality attribute scenario* has six parts: source, stimulus, environment, artefact, response and response measure.

| Part | Question | Example |
|---|---|---|
| Source | Who or what causes it? | Shoppers |
| Stimulus | What happens? | 900 checkouts start in one minute |
| Environment | Under what conditions? | Sale day, one database replica down |
| Artefact | What is affected? | Checkout service |
| Response | What should the system do? | Accept and confirm orders |
| Response measure | How do we know? | p95 under 2 s, no order lost |

## 6. How it works
![Animated diagram: 6. How it works](../images/11-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    G["Business goal: what matters and why"]
    S["Scenario: six parts"]
    M["Measure: a number"]
    K["Rank: value and difficulty"]
    D["Design decision: recorded"]
    T["Test or alert: proves it"]
    G -->|1. describe| S
    S -->|2. measure| M
    M -->|3. rank| K
    K -->|4. design| D
    D -->|5. verify| T
    T -->|6. report| G
```

</details>
*A target without a test is only a hope.*

1. Collect the business goals and the constraints (dates, budget, law, skills).
2. Ask for stories of bad days: "what would embarrass us?"
3. Write each as a six-part scenario with a measure.
4. Rank by business value and by architectural difficulty (High, Medium, Low for each).
5. Design for the High/High ones first and record a decision for each.
6. Turn each measure into a test or an alert.

## 7. Need and when to use it
**Use** at the start of every solution, before any large change, and when two teams disagree about "good enough".
**Do not** write fifty scenarios. Ten to fifteen ranked ones usually shape the design; the rest are ordinary standards.

## 8. Alternatives comparison
| Approach | Good for | Weakness |
|---|---|---|
| Quality attribute scenarios (SEI) | Testable, drives design and review | Needs facilitation |
| Checklists (ISO/IEC 25010 model) | Not forgetting a category | Produces vague lines if used alone |
| SLOs and error budgets | Running services | Covers runtime qualities only |
| User stories with acceptance criteria | Features | Cross-cutting qualities get lost |

Use the checklist to find topics, scenarios to make them testable, and SLOs to keep watching them in production. On Azure, the Well-Architected Framework pillars are a second checklist; AWS and Google Cloud publish similar frameworks.

## 9. How to use it (hands-on, Azure first)
1. Make a table with columns: ID, attribute, scenario, measure, value, difficulty, decision, how tested.
2. Fill in one row per scenario.
3. Keep it in the repository next to the decision records.

Worked example, ticket sales:

| ID | Scenario | Measure | Value/Difficulty | Design answer | Test |
|---|---|---|---|---|---|
| Q1 | 20,000 people arrive when sales open | p95 page under 3 s | H/H | Waiting room, cache, autoscale | Load test |
| Q2 | A zone fails during a sale | No confirmed order lost; recovery in 5 min | H/H | Zone redundant database, outbox | Failover drill |
| Q3 | A new payment provider is added | Done by one team in 2 weeks | M/M | Payment interface and adapters | Design review |
| Q4 | A support agent opens a customer record | Every access logged with name and time | H/L | Audit log, role based access | Automated test |

A check that the measure is real, using Azure Load Testing or k6 (verify the options you use):
```bash
k6 run --vus 500 --duration 5m checkout.js
```

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/11-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U["Quality: of the whole system"]
    P["Performance: sale day load"]
    A["Availability: zone failure"]
    Se["Security: access to records"]
    U -->|1. H/H| P
    U -->|2. H/H| A
    U -->|3. H/L| Se
```

</details>
*Spend design effort where value and difficulty are both high.*

**Reference scenario.** A retailer asks for a system that "never goes down". The architect asks what an hour of outage costs at 3 a.m. and on sale day. The answers differ greatly, so checkout gets a zone redundant design and a tested failover, while the recommendation panel is allowed to disappear for an hour.

### Worked failure walkthroughs: requirements that went wrong
**"99.99% available".** The contract says it, nobody says of what. After an outage the supplier measures server uptime and the customer measures successful payments. *Fix:* name the user journey, the measurement point, the window and the exclusions.

**"The page loads in 2 seconds".** The test passes on an empty database from the office network. Real users have a phone and a year of data. *Fix:* state the environment in the scenario: data volume, network and load.

**Every scenario ranked High.** The design grows two regions for an internal tool used by 40 people. *Fix:* force a ranking, and show the cost of each High beside it.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Scenarios set recovery and availability targets. |
| Security | Abuse cases become measurable responses. |
| Cost optimization | Stops paying for qualities nobody needs. |
| Operational excellence | Measures become alerts and tests. |
| Performance efficiency | Load and latency targets are explicit. |

## 12. Security, governance and cost
- Legal and compliance needs (retention, residency, accessibility) are scenarios too.
- Name an owner for each target, and agree who may change it.
- Higher targets cost more: price the step from one level to the next before agreeing.

## 13. Common pitfalls and anti-patterns
- Adjectives without measures.
- Targets copied from another project.
- Averages instead of percentiles.
- Writing scenarios once and never testing them.
- Leaving out operability and cost.

## 14. Solution Architect decision lens
**Trade-offs:** availability against cost and complexity; security against ease of use; flexibility against simplicity and delivery date.
**Ask:** What happens to the business if this is not met? How would we know? Who pays for the next level?
**Checklist:**
- [ ] Top scenarios have a number, a condition and an owner.
- [ ] Ranked by value and difficulty.
- [ ] Each High has a decision record and a test.

## 15. Glossary
- **Quality attribute / non-functional requirement.**
- **Scenario, stimulus, response measure.**
- **Utility tree:** attributes broken down into ranked scenarios.
- **RTO / RPO:** time to recover / data that may be lost.

## 16. Self-check questions and an exercise
1. Name the six parts of a scenario.
2. Why is "the system must be secure" not a requirement?
3. Which scenarios get design attention first?
4. How does a scenario become an SLO?

**Exercise.** Turn "search must be fast" into a full scenario.

**Answers.** 1) Source, stimulus, environment, artefact, response, measure. 2) It has no situation and no way to pass or fail. 3) High business value and high difficulty. 4) Measure the response in production and set a target over a window. Exercise: "When 200 users search at once on a catalogue of 1 million items during business hours, results show within 500 ms for 95% of requests."

## 17. Further reading
- Bass, Clements and Kazman, *Software Architecture in Practice*.
- Microsoft Learn: [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/) (verify).
- ISO/IEC 25010 product quality model (verify current edition).

## 18. Gaps identified and filled
**Also covered:** six part scenarios, ranking, links to tests and SLOs.
**Verify:** tool options and the current ISO edition.

---
**Previous:** [Microsoft Foundry: the platform for AI apps and agents](../10%20Agents%20and%20AI%20Architecture/29-Microsoft-Foundry-Platform.md) · **Next:** [Workshops and facilitation](02-Workshops-and-Facilitation.md) · [Learning path](../LEARNING-PATH.md)
