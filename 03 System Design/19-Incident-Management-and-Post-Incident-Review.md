# 19 Incident management and post-incident review

**Step 43 of 218** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Set severity levels and incident roles.
- Run an incident from alert to closure, with clear updates.
- Write a blameless post-incident review whose actions get done.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Observability and SLOs](17-Observability-and-SLOs.md), [Error budgets](18-Error-Budgets-and-Site-Reliability.md), [Circuit breakers and recovery](14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md).

## 4. Why
Every system fails. The difference between a short, calm outage and a long, confused one is mostly preparation: who leads, who talks, what can be rolled back. Architects decide much of that at design time.

## 5. What it is
**Plain language.** An incident is an unplanned event that hurts users or puts them at risk, and needs action now.
**Analogy.** A fire drill: roles are known before there is smoke.
**Technical definition.** *Incident management* restores service. *Problem management* removes the underlying cause. A *post-incident review* records what happened and what will change.

| Severity | Meaning (adapt it) | Response |
|---|---|---|
| Sev 1 | Main journey down or data at risk | Page now, update every 30 min |
| Sev 2 | Major feature broken, no workaround | Page in working hours and out |
| Sev 3 | Degraded, workaround exists | Next working day |

| Role | Job |
|---|---|
| Incident commander | Decides and coordinates; does not debug |
| Operations lead | Investigates and changes the system |
| Communications lead | Updates customers and leaders |
| Scribe | Keeps the timeline |

## 6. How it works
![Animated diagram: 6. How it works](../images/03-19-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A["Alert: or user report"]
    D["Declare: severity and roles"]
    M["Mitigate: roll back or switch"]
    U["Update: on a rhythm"]
    C["Confirm: user measure ok"]
    R["Review: actions with owners"]
    A -->|1. declare| D
    D -->|2. act| M
    M -->|3. tell| U
    U -->|4. check| C
    C -->|5. learn| R
    R -->|6. improve| A
```

</details>
*Silence and many leaders make outages longer.*

1. An alert or a person reports it.
2. Declare it and set a severity. Declaring early is cheap.
3. Assign the commander and roles.
4. **Mitigate first**: roll back, fail over, switch a feature off. Find the cause later.
5. Send updates on a fixed rhythm, even "no change".
6. Confirm recovery with the user-facing measure, then close.
7. Review within a few working days and track the actions.

## 7. Need and when to use it
**Use** the full process for Sev 1 and 2, and a light version for Sev 3.
**Do not** wait to be sure before declaring. A false alarm that is closed in ten minutes costs little.

## 8. Alternatives comparison
| Capability | Azure | AWS | Google Cloud | Other |
|---|---|---|---|---|
| Detect | Azure Monitor alerts, Service Health | CloudWatch alarms, Health Dashboard | Cloud Monitoring, Service Health | Datadog, Grafana |
| Page and coordinate | Action groups, Teams, ServiceNow | Incident Manager (check current status) | Third party | PagerDuty, incident.io, Opsgenie (check end of sale dates) |
| Automate | Logic Apps, Automation runbooks | Systems Manager | Workflows | Rundeck |

Verify current product names and retirement notices before choosing.

## 9. How to use it (hands-on, Azure first)
1. Create an action group and use it in your alerts (verify flags):
```bash
az monitor action-group create -g rg-demo -n ag-oncall --short-name oncall \
  --action email oncall oncall@example.com
```
2. Keep a runbook per alert:
```markdown
Alert: checkout error burn   Severity: 1
Check: last release time; payment provider status page.
Mitigate: roll back the last release; or switch payments to queue mode (flag `pay_async`).
Escalate: payments lead after 15 minutes.
```
3. Status update template:
```markdown
10:30 Sev 1. About a third of checkouts fail since 10:05. Cause not yet known.
We are rolling back the 10:00 release. Next update 11:00.
```

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-19-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    IC["Commander: decides"]
    Op["Operations: changes system"]
    Co["Communications: updates"]
    Sc["Scribe: timeline"]
    IC -->|1. assign| Op
    IC -->|2. assign| Co
    IC -->|3. assign| Sc
```

</details>
*The commander stops debugging and starts coordinating.*

**Reference scenario (made up).** Checkout errors start at 10:05, five minutes after a release. The commander asks what changed, the operations lead rolls back at 10:14, errors stop at 10:18. The cause, a new setting missing in production, is found the next day in the review.

**Blameless review template.** Assume people acted reasonably with what they knew.
```markdown
Summary, impact (users, time, money), timeline
How we detected it, and how long that took
What made it possible (conditions, not a single "root cause")
What went well, what was hard
Actions: each with owner, date and type (prevent, detect, reduce impact)
```

### Worked failure walkthroughs: incidents that drag on
**Everyone debugs, nobody leads.** Two engineers apply conflicting changes. *Recovery:* one commander; changes are announced before they are made.

**Hunting the cause while users wait.** An hour of log reading when a rollback takes 5 minutes. *Recovery:* mitigate first; keep evidence (logs, a copy of the failing instance) for later.

**Rollback is impossible.** The release changed the database in a way old code cannot read. *Design fix:* add new columns first, switch code, remove old ones later.

**The same incident again.** Actions were listed and never scheduled. *Fix:* put them in the backlog and report overdue ones.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Shortens recovery time. |
| Security | Security incidents follow extra rules on evidence and notification. |
| Cost optimization | Less lost revenue and overtime. |
| Operational excellence | Core: runbooks, drills, learning. |
| Performance efficiency | Capacity incidents feed load tests. |

## 12. Security, governance and cost
- A breach of personal data can carry legal notification deadlines. Bring in legal and security early.
- Give temporary elevated access with an expiry (for example Privileged Identity Management).
- Do not paste customer data into chat or AI tools during the incident.

## 13. Common pitfalls and anti-patterns
- No single commander.
- Silence while investigating.
- Blaming a person, so people hide mistakes.
- Closing when errors drop, before queued work has caught up.
- Runbooks that were never tried.

## 14. Solution Architect decision lens
**Trade-offs:** speed of mitigation against keeping evidence; frequent updates against interruption.
**Ask:** Can every release be rolled back? Who can act at 3 a.m. and with what access? When did we last practise?
**Checklist:**
- [ ] Severity table and roles written.
- [ ] Runbook linked from each page.
- [ ] Rollback or switch-off for risky features.
- [ ] A drill in the last quarter.

## 15. Glossary
- **Incident commander:** the person who leads the response and makes the decisions.
- **MTTA / MTTR:** time to acknowledge / restore (state which you mean); two common measures of how quickly a team reacts and recovers.
- **Mitigation, runbook, blameless review:** an action that reduces the harm; written steps for a known problem; a review that looks for causes and not for someone to blame.

## 16. Self-check questions and an exercise
1. Why should the commander not debug?
2. What comes first, cause or mitigation?
3. What makes a review action likely to be done?
4. Why send an update with no news?

**Exercise.** Write the first status message for a login outage.

**Answers.** 1) Someone must see the whole picture. 2) Mitigation. 3) Owner, date, a place in the backlog. 4) Silence makes people interrupt and assume the worst. Exercise: "14:10 Sev 1. Some users cannot sign in since 13:55. We are investigating. Next update 14:40."

## 17. Further reading
- Google SRE Book, chapters on managing incidents and postmortem culture.
- PagerDuty incident response documentation ([response.pagerduty.com](https://response.pagerduty.com), verify).

## 18. Gaps identified and filled
**Also covered:** severity, roles, templates, rollback design.
**Verify:** product names, retirements and CLI flags.

---
**Previous:** [Error budgets and site reliability](18-Error-Budgets-and-Site-Reliability.md) · **Next:** [Chaos engineering and fault injection](20-Chaos-Engineering-and-Fault-Injection.md) · [Learning path](../LEARNING-PATH.md)
