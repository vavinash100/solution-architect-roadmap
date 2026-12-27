# 08 Presenting to executives

**Step 179 of 204** · [Stage 11: Architect practice and capstones](../LEARNING-PATH.md#stage-11-architect-practice-and-capstones) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Put the decision you need first.
- Explain a design in terms of money, risk and time.
- Answer hard questions without guessing.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Business case, TCO and estimation](03-Business-Case-TCO-and-Estimation.md), [RFPs and client engagement](05-RFP-Proposal-and-Client-Engagement.md).

## 4. Why
Good designs are refused when the people who pay cannot see what they get. Executives have little time and many choices. They need to know what you want them to decide, what it costs, what could go wrong and what happens if they do nothing.

## 5. What it is
**Plain language.** Telling a busy decision maker what they need to decide, and why, in their words.
**Analogy.** A doctor does not start with the blood chemistry. They say what is wrong, the choices and what they recommend.
**Technical definition.** *Answer first* (the pyramid principle) states the recommendation, then the few reasons that support it, then the evidence on request.

## 6. How it works
![Animated diagram: 6. How it works](../images/11-08-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A["Decision asked: first sentence"]
    R["Reasons: two or three"]
    O["Options: with do nothing"]
    K["Risks: and how reduced"]
    N["Next step: money and date"]
    Y["Their decision: recorded"]
    A -->|1. why| R
    R -->|2. choices| O
    O -->|3. risk| K
    K -->|4. plan| N
    N -->|5. ask| Y
    Y -->|6. report| A
```

</details>
*If the request is on the last slide, it may never be heard.*

1. Learn what the audience cares about and what they already believe.
2. Write one sentence: the decision you ask for.
3. Give two or three reasons in business terms.
4. Show options, including doing nothing.
5. State the main risks and how you will reduce them.
6. End with the next step, the money and the date.

## 7. Need and when to use it
**Use** for funding requests, major design choices, risk acceptance, incidents and progress reports.
**Do not** walk through a diagram because you are proud of it. Keep it in the appendix.

## 8. Alternatives comparison
| Format | Best for | Length |
|---|---|---|
| One page memo | A decision that needs thought | 1 page plus appendix |
| Slide deck | A meeting with discussion | 3–5 slides plus appendix |
| Verbal summary | A short chance, a status | 1 minute |
| Dashboard | Ongoing health | One screen |

Some organisations prefer a written memo read in silence; others expect slides. Follow the habit of the audience.

## 9. How to use it (hands-on, Azure first)
A one page decision memo (all figures are made up):

```markdown
Decision needed by 31 January: approve 6 weeks and 2 engineers to move order
processing off the single server.

Why now: the server failed twice this quarter; each time orders stopped for about 3 hours.
Options:
  A. Do nothing      no cost now    expect more stoppages; no supported repair after June
  B. Repair          small          buys a year; same single point of failure
  C. Move to cloud   medium         survives a server or zone failure (recommended)
Risk of C: migration mistakes. Reduced by running both for two weeks, with rollback.
What we will report: stopped orders per month, target zero.
```

The 1 minute version: decision, reason, cost, risk, next step.

Translate technical words:

| Instead of | Say |
|---|---|
| "No redundancy" | "If this one machine fails, we stop taking orders" |
| "Technical debt" | "Each change takes longer; this one took 3 weeks instead of 1" |
| "RPO 15 minutes" | "We could lose the last 15 minutes of orders" |

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/11-08-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    D["The design: one source"]
    E["Executives: money and risk"]
    En["Engineers: interfaces"]
    Op["Operations: running it"]
    D -->|1. summary| E
    D -->|2. detail| En
    D -->|3. runbook| Op
```

</details>
*One deck for everyone serves no one.*

**Reference scenario.** An architect asks for money to add monitoring. Version one lists tools and is refused. Version two says: "Last month customers told us about the failure before we knew. For two weeks of work we will know within five minutes." It is approved.

### Worked failure walkthroughs: the meeting goes wrong
**Cut from 30 minutes to 5.** The story was built to end on the request. *Recovery:* state the decision, the cost and the main risk, and offer the rest in writing.

**"Can you guarantee it will not fail?"** A yes is false. *Recovery:* "No. Here is what failure would look like after this change, how often we expect it, and how fast we recover."

**A number you do not know.** Guessing is remembered when it proves wrong. *Recovery:* "I do not have that. I will send it by Thursday." Then send it on Wednesday.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Explains outage cost in business terms. |
| Security | Makes risk acceptance explicit. |
| Cost optimization | Shows options and their price. |
| Operational excellence | Keeps leaders informed with few measures. |
| Performance efficiency | Links speed to customer behaviour, with evidence. |

## 12. Security, governance and cost
- Keep incident and security detail to those who need it.
- State assumptions behind every number, and give ranges when unsure.
- Record what was decided and send it the same day.

## 13. Common pitfalls and anti-patterns
- Starting with history or technology.
- One option presented as no choice.
- Hiding the risks of your recommendation.
- Precise looking numbers from weak estimates.
- Leaving without a decision or a next step.

## 14. Solution Architect decision lens
**Trade-offs:** simplicity against accuracy; confidence against honesty about unknowns.
**Ask:** What decision do I need? What will this person worry about? What happens if they say no?
**Checklist:**
- [ ] The ask is in the first two sentences.
- [ ] Do nothing is one of the options.
- [ ] Money, risk and date are stated.
- [ ] Appendix answers the likely questions.

## 15. Glossary
- **Answer first / pyramid principle:** say the conclusion first, then the reasons.
- **Executive summary:** one page with the decision, the reasons and the cost.
- **Risk acceptance:** a named person agrees to live with a risk.
- **TCO:** total cost of ownership; all costs over the whole life, not only the price.

## 16. Self-check questions and an exercise
1. What goes in the first two sentences?
2. Why include "do nothing"?
3. How do you answer a question you cannot answer?
4. How would you say "RTO of 4 hours"?

**Exercise.** Turn "we need to upgrade the database version" into a three sentence request.

**Answers.** 1) The decision and the reason. 2) It shows the cost of waiting. 3) Say so and give a date. 4) "After a serious failure we could be down for up to 4 hours." Exercise: "Please approve one week in March to upgrade the database. After June it gets no security fixes. The main risk is downtime, which we reduce by rehearsing and keeping a way back."

## 17. Further reading
- Barbara Minto, *The Pyramid Principle*.
- Gregor Hohpe, *The Software Architect Elevator*.
- Amazon's written narrative habit, described in public interviews (verify).

## 18. Gaps identified and filled
**Also covered:** memo template, plain wording, hard questions.
**Verify:** all figures in the examples are invented.

---
**Previous:** [Architecture reviews](07-Architecture-Reviews.md) · **Next:** [Capstone case studies: three architecture packs](09-Capstone-Case-Studies.md) · [Learning path](../LEARNING-PATH.md)
