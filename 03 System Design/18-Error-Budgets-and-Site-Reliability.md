# 18 Error budgets and site reliability

**Step 41 of 204** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Calculate an error budget and a burn rate.
- Write an error budget policy that product and engineering both accept.
- Measure toil and decide what to automate.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Observability and SLOs](17-Observability-and-SLOs.md) introduces SLIs and SLOs. This document is about what you do with them.

## 4. Why
Developers are asked to ship fast and operators to keep things stable. Without a shared number every release is an argument. An error budget turns it into arithmetic: there is room for some failure, and how much is left decides how careful to be.

## 5. What it is
**Plain language.** *Site reliability engineering* (SRE) is running production with engineering methods, with an agreed amount of allowed failure.
**Analogy.** A monthly data allowance. While plenty is left you use it freely; near the end you hold back.
**Technical definition.** *Error budget* = 1 − SLO, over a window. *Burn rate* = observed error ratio ÷ budget ratio. A burn rate of 1 uses exactly the whole budget in the window. *Toil* is manual, repetitive work that grows with the service and leaves no lasting improvement.

| SLO over 30 days | Budget as time fully down |
|---|---|
| 99% | 7 h 12 min |
| 99.9% | 43 min 12 s |
| 99.95% | 21 min 36 s |
| 99.99% | 4 min 19 s |

## 6. How it works
![Animated diagram: 6. How it works](../images/03-18-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    S["SLO: agreed with product"]
    M["Measure: failed requests"]
    B["Budget left: and burn rate"]
    P["Policy: slow down and fix"]
    R["Release: while budget remains"]
    V["Monthly review: adjust target"]
    S -->|1. measure| M
    M -->|2. subtract| B
    B -->|3. low| P
    P -->|4. recovered| R
    R -->|5. review| V
    V -->|6. adjust| S
```

</details>
*A target nobody acts on is decoration.*

1. Agree the SLO with the product owner, based on what users notice.
2. Measure the SLI and subtract failures from the budget.
3. Alert on fast and slow burn.
4. While budget remains, release normally.
5. When it is nearly spent, apply the policy: fix reliability, slow risky changes.
6. Review each month and adjust the target if users and numbers disagree.

**Burn rate example.** SLO 99.9% means a budget ratio of 0.1%. If 1.44% of requests fail, the burn rate is 14.4. Over 30 days (720 hours), one hour at that rate uses 14.4 ÷ 720 = 2% of the month's budget.

## 7. Need and when to use it
**Use** for services with real users and someone who can act on the number.
**Do not** set budgets for every internal script, or promise 100%: it leaves no room to change anything and no user can tell the difference past their own network.

## 8. Alternatives comparison
| Approach | Strength | Weakness |
|---|---|---|
| Error budgets | Shared, numeric trade-off | Needs good SLIs |
| Change advisory board | Human judgement | Slows all changes alike |
| Uptime targets only | Simple | Says nothing about what to do |
| Freeze periods | Protects peak days | Changes pile up and release together |

Tools: Azure Monitor with Application Insights; AWS CloudWatch Application Signals (verify); Google Cloud Monitoring SLOs; Prometheus with Sloth or Pyrra (verify). Azure also offers an SRE agent for investigating incidents (verify availability in your region).

## 9. How to use it (hands-on, Azure first)
1. Calculate the budget and burn rate yourself:
```python
def budget(slo, window_requests, failed):
    allowed = (1 - slo) * window_requests
    return {"allowed": round(allowed), "used_pct": round(100 * failed / allowed, 1),
            "burn_rate": round((failed / window_requests) / (1 - slo), 2)}

print(budget(0.999, 2_000_000, 1_300))
# {'allowed': 2000, 'used_pct': 65.0, 'burn_rate': 0.65}
```
2. In Application Insights, failures over the last hour (KQL):
```kusto
requests
| where timestamp > ago(1h) and name == "POST /checkout"
| summarize failed = countif(success == false), total = count()
| extend burn = (todouble(failed) / total) / 0.001
```
3. Page when both a long and a short window burn fast, so the alert also stops quickly after recovery. A common starting point from Google's SRE Workbook for 99.9% over 30 days: burn 14.4 over 1 h and 5 min (page), 6 over 6 h and 30 min (page), 1 over 3 days and 6 h (ticket).

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-18-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    E["Error ratio: live"]
    L["Long window: 1 hour fast burn"]
    Sh["Short window: 5 minutes"]
    A["Page on-call: both above limit"]
    E --> L
    E --> Sh
    L -->|3. and| A
    Sh -->|4. and| A
```

</details>
*A single short window pages people for blips.*

**Reference scenario.** A booking service has a 99.9% SLO. A bad release on day 6 uses 70% of the budget. The policy says: above 75% used, only fixes and changes behind feature flags; above 100%, no risky releases until the 30 day figure recovers. The team adds automatic rollback, and the product owner agrees because the rule was written beforehand.

A short **error budget policy**:
```markdown
Service: booking    SLO: 99.9% of bookings succeed, 30 days
Under 75% used: release as normal.
75–100%: canary releases only; one engineer on reliability work.
Over 100%: fixes only; post-incident actions first.
Exceptions: security fixes. Disputes go to the head of engineering.
```

### Worked failure walkthroughs: budgets that do not work
**The SLO is green, users complain.** The SLI counts requests that reached the server; a broken mobile release never sends them. *Fix:* measure closer to the user, or add synthetic checks.

**The budget is spent and nothing changes.** There was no written policy. *Fix:* agree the consequences while the budget is full.

**Pages all night for tiny blips.** One 5 minute window with a low threshold. *Fix:* use long and short windows together.

**A dependency burns your budget.** A provider fails and you cannot fix their code. *Fix:* the budget still counts, because users felt it. The action is a timeout, fallback or second provider.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Core practice. |
| Security | Security fixes are exempt from freezes. |
| Cost optimization | Stops buying reliability users cannot feel. |
| Operational excellence | Toil reduction and regular review. |
| Performance efficiency | Slow responses can count against the budget. |

## 12. Security, governance and cost
- On-call needs fair rotation, rest after night pages and a way to escalate.
- Name who owns each SLO.
- A higher SLO costs more in redundancy, testing and people. State the price before agreeing.

## 13. Common pitfalls and anti-patterns
- Copying 99.99% without a reason.
- An SLO lower than what you promise customers in the SLA.
- Using the budget to blame people.
- Automating a process nobody should be doing at all.

## 14. Solution Architect decision lens
**Trade-offs:** release speed against reliability; alert sensitivity against sleep.
**Ask:** What would users notice? What happens when the budget is gone, and who decides? What work repeats every week?
**Checklist:**
- [ ] SLI from the user's view.
- [ ] Written policy signed by product and engineering.
- [ ] Two window burn alerts.
- [ ] Toil listed with hours per month.

## 15. Glossary
- **SRE. Error budget, burn rate:** site reliability engineering; the amount of failure you allow; how fast you are using it up.
- **Toil:** repeated manual work that a machine could do.
- **Canary, feature flag:** a release to a few users first; a switch that turns a feature on without a release.
- **Synthetic check:** a scripted user that runs all the time; it finds problems before real users do.

## 16. Self-check questions and an exercise
1. What is the budget for 99.95% over 30 days?
2. SLO 99.9% and 0.5% errors: what is the burn rate?
3. Why two windows in an alert?
4. What is toil?

**Exercise.** Write a three line policy for an internal reporting service with a 99% SLO.

**Answers.** 1) 21 minutes 36 seconds. 2) 5. 3) The long one shows it matters; the short one shows it is still happening. 4) Manual repeated work that grows with the service and leaves nothing better. Exercise: normal below 80% used; above that review each change; above 100% fix reports first.

## 17. Further reading
- Google, *Site Reliability Engineering* and *The Site Reliability Workbook* ([sre.google/books](https://sre.google/books)).
- Microsoft Learn: reliability in the [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/) (verify).

## 18. Gaps identified and filled
**Also covered:** policy template, burn arithmetic, toil.
**Verify:** tool availability.

---
**Previous:** [Observability and SLOs](17-Observability-and-SLOs.md) · **Next:** [Incident management and post-incident review](19-Incident-Management-and-Post-Incident-Review.md) · [Learning path](../LEARNING-PATH.md)
