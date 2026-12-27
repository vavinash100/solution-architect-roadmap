# 02 Workshops and facilitation

**Step 187 of 218** · [Stage 11: Architect practice and capstones](../LEARNING-PATH.md#stage-11-architect-practice-and-capstones) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Plan a workshop with a clear output.
- Choose a technique: context mapping, event storming, quality attribute workshop or decision workshop.
- Handle silence, domination and disagreement.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Quality attribute requirements](01-Quality-Attribute-Requirements.md), [Documentation and stakeholder skills](../02%20Core%20Azure/11-Architecture-Documentation-and-Stakeholder-Skills.md).

## 4. Why
The knowledge an architect needs is spread over many people: sales, operations, security, finance and developers. Interviews collect it one view at a time. A well-run workshop puts the views side by side, so conflicts appear in week 1 and not at go-live.

## 5. What it is
**Plain language.** A workshop is a meeting that must produce something.
**Analogy.** A kitchen with one dish to serve: everyone has a station, a time limit and a plate at the end.
**Technical definition.** *Facilitation* is running the process so that the group does the thinking. The facilitator manages time, turns and records, and stays neutral on the content while doing so.

## 6. How it works
![Animated diagram: 6. How it works](../images/11-02-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    O["Outcome: one sentence"]
    I["Invite: knowledge and decider"]
    W["Quiet writing: everyone first"]
    G["Discuss: group and challenge"]
    D["Decide: or name who will"]
    F["Follow up: within a day"]
    O -->|1. choose| I
    I -->|2. prepare| W
    W -->|3. share| G
    G -->|4. vote| D
    D -->|5. record| F
    F -->|6. check| O
```

</details>
*No decider, no decision.*

1. Write the outcome in one sentence: "a ranked list of 10 scenarios".
2. Invite the people who hold the knowledge and the person who can decide. Keep it under about 10.
3. Send one page of context before the day.
4. Alternate quiet individual writing with group discussion.
5. Decide, or record who will decide and by when.
6. Send the output within a day and follow up the actions.

## 7. Need and when to use it
**Use** for discovering a domain, agreeing priorities, choosing between designs and planning a migration.
**Do not** hold one to share information (send a document), or when the decision maker will not attend or nominate someone.

## 8. Alternatives comparison
| Technique | Question it answers | Typical length |
|---|---|---|
| Context mapping (C4 level 1) | Who and what does the system touch? | 1–2 h |
| Event storming | What happens in the business, in order? | Half a day |
| Quality attribute workshop | What must it be good at? | Half a day |
| Decision workshop | Which option, and why? | 1–2 h |
| Threat modelling | What can go wrong on purpose? | 2 h |
| Pre-mortem | It failed: why? | 1 h |

Remote tools: Microsoft Whiteboard with Teams, Miro, Mural (verify what your organisation allows). Paper and sticky notes work well in a room.

## 9. How to use it (hands-on, Azure first)
A 3 hour quality attribute workshop:

| Time | Activity | Output |
|---|---|---|
| 0:00 | Outcome, rules, business goals | Shared goal |
| 0:20 | Quiet writing: bad days | Raw stories |
| 0:45 | Group and read aloud | Themes |
| 1:15 | Break | |
| 1:30 | Turn top themes into scenarios | Measurable scenarios |
| 2:20 | Dot vote on value; engineers rate difficulty | Ranked list |
| 2:45 | Owners and next steps | Actions |

Opening script: "By 5 o'clock we want ten ranked scenarios. Everyone writes before anyone talks. I will park items that do not serve that goal."

Record decisions like this:
```markdown
Decision: one region for the pilot.   Decided by: A. Rao.   Review: after month 3.
Open: who owns customer data deletion?   Owner: S. Khan.   Due: Friday.
```

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/11-02-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    E["Event storming: the real process"]
    Q["Quality workshop: ranked scenarios"]
    Dc["Decision workshop: option chosen"]
    A["Decision record: why"]
    E -->|1. process| Q
    Q -->|2. criteria| Dc
    Dc -->|3. record| A
```

</details>
*Skipping discovery moves the surprises to the end.*

**Reference scenario.** A bank plans to replace a loan system. Three short workshops replace two months of one-to-one meetings: event storming shows the real process, a quality attribute workshop ranks the needs, and a decision workshop chooses between rebuilding and buying.

### Worked failure walkthroughs: workshops that fail
**One voice fills the room.** A senior person answers every question, others stop. *Signal:* the same two names speak. *Recovery:* switch to quiet writing, then go round the table, the senior person last.

**No decision at the end.** Everyone agrees it was useful. *Signal:* no owner, no date. *Recovery:* keep the last 15 minutes for decisions and owners, and name the decider in the invitation.

**The argument loops.** Two people repeat their positions. *Signal:* no new information for 5 minutes. *Recovery:* write both options and the fact that would choose between them, assign someone to find it, move on.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Failure stories surface early. |
| Security | Threat modelling workshops find design flaws cheaply. |
| Cost optimization | Priorities stop unneeded work. |
| Operational excellence | Operations staff shape the design. |
| Performance efficiency | Real peak times come from the business. |

## 12. Security, governance and cost
- Do not record or transcribe without telling people and following company policy.
- Boards can hold sensitive data: control access and delete when finished.
- Count the cost: 10 people for half a day is five working days.

## 13. Common pitfalls and anti-patterns
- No written outcome.
- Too many people, or the wrong ones.
- The facilitator argues for their own design.
- Sticky notes photographed and never typed up.
- Skipping the people who run the system.

## 14. Solution Architect decision lens
**Trade-offs:** breadth of views against speed; open discussion against reaching a decision.
**Ask:** What must exist at the end? Who decides? Whose silence would worry me?
**Checklist:**
- [ ] Outcome sentence and agenda sent.
- [ ] Decider confirmed.
- [ ] Output and actions sent within a day.

## 15. Glossary
- **Facilitator, decider, scribe.**
- **Parking lot:** list for off-topic items.
- **Event storming, dot voting, pre-mortem.**
- **Timebox:** fixed time for an activity.

## 16. Self-check questions and an exercise
1. What must be written before inviting anyone?
2. Why start with quiet writing?
3. What do you do when two people keep repeating themselves?
4. When should you not hold a workshop?

**Exercise.** Write an outcome sentence and a 90 minute agenda to choose a database.

**Answers.** 1) The outcome. 2) It collects views before the loudest one frames them. 3) Name the missing fact and who will find it. 4) To share information, or without a decider. Exercise: "Choose one of three databases, or name the test that will choose": 10 min criteria, 20 min weights, 30 min scoring, 20 min risks, 10 min decision.

## 17. Further reading
- Gamestorming (Gray, Brown, Macanufo).
- [eventstorming.com](https://eventstorming.com) (verify).
- SEI material on the Quality Attribute Workshop (verify).

## 18. Gaps identified and filled
**Also covered:** agendas, decision records, failure recovery.
**Verify:** tool availability in your organisation.

---
**Previous:** [Quality attribute requirements: scenarios, ranking and tests](01-Quality-Attribute-Requirements.md) · **Next:** [Business case, TCO and estimation](03-Business-Case-TCO-and-Estimation.md) · [Learning path](../LEARNING-PATH.md)
