# 16 Security operations with Defender and Sentinel

**Step 110 of 219** · [Stage 7: Containers, delivery and DevSecOps](../LEARNING-PATH.md#stage-7-containers-delivery-and-devsecops) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Say what Defender for Cloud, Defender XDR and Microsoft Sentinel each do.
- Design log collection, detections and response for an Azure workload.
- Plan for Sentinel's move into the Defender portal.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[DevSecOps foundations](08-DevSecOps-Foundations.md), [DAST and runtime security](15-DAST-and-Runtime-Security.md), [Incident management](../03%20System%20Design/19-Incident-Management-and-Post-Incident-Review.md).

## 4. Why
Prevention fails sometimes: a password is phished, a key leaks, a server is missed. Security operations is noticing in time and acting. An architect decides which signals exist, where they go, who may act and what it costs.

## 5. What it is
**Plain language.** A security camera system for your estate: collect signals, raise the worrying ones, respond.
**Analogy.** A building has locks (prevention), an inspector who finds unlocked windows (posture), alarms on doors (protection) and a control room that sees it all (SIEM).
**Technical definition.**

| Product | Job |
|---|---|
| **Microsoft Defender for Cloud** | Posture management and workload protection for Azure, and connected AWS and Google Cloud |
| **Microsoft Defender XDR** | Detection and response across identities, endpoints, email and cloud apps |
| **Microsoft Sentinel** | Cloud SIEM and SOAR: collects logs from anywhere, detects, investigates, automates |

*SIEM*: security information and event management. *SOAR*: security orchestration, automation and response. *SOC*: the team that watches.

> **Date to plan for:** managing Sentinel in the Azure portal ends on **31 March 2027**; afterwards it is used in the Microsoft Defender portal. Check the current Microsoft notice.

## 6. How it works
![Animated diagram: 6. How it works](../images/07-16-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    So["Sources: identity, cloud, apps"]
    Si["Sentinel: collect and store"]
    Ru["Detections: analytics rules"]
    In["Incident: grouped alerts"]
    Re["Respond: analyst, playbook"]
    Fb["Improve: rules and design"]
    So -->|1. ingest| Si
    Si -->|2. query| Ru
    Ru -->|3. raise| In
    In -->|4. triage| Re
    Re -->|5. learn| Fb
    Fb -->|6. add| So
```

</details>
*A SIEM that nobody reads protects nothing.*

1. Turn on posture management and the protection plans you need.
2. Connect sources: Entra ID, Azure activity, key resources, firewalls, applications.
3. Write detections (analytics rules) for the threats in your threat model.
4. Alerts are grouped into incidents.
5. An analyst triages; playbooks (Logic Apps) do the safe, repetitive steps.
6. Tune noisy rules and feed gaps back to the design.

## 7. Need and when to use it
**Use** Defender for Cloud on any real subscription; add Sentinel when you need one view across many sources, custom detections or long retention, and someone will watch it.
**Do not** collect every log "just in case": you pay for ingestion and drown the signal. A SIEM nobody reads protects nothing.

## 8. Alternatives comparison
| Need | Azure / Microsoft | AWS | Google Cloud | Other |
|---|---|---|---|---|
| Posture | Defender for Cloud | Security Hub | Security Command Center | Wiz, Prisma Cloud |
| Threat detection | Defender plans, XDR | GuardDuty | Security Command Center | CrowdStrike |
| SIEM and SOAR | Sentinel | Security Lake with a SIEM partner | Google Security Operations | Splunk, Elastic |

Product scope changes often: verify before deciding. Small organisations often use a managed detection and response provider instead of their own SOC.

## 9. How to use it (hands-on, Azure first)
1. See current plans (verify):
```bash
az security pricing list -o table
```
2. A detection for possible password spraying (one address failing on many accounts). Run it in advanced hunting or Logs, then tune the numbers:
```kusto
SigninLogs
| where TimeGenerated > ago(1h) and ResultType != "0"
| summarize accounts = dcount(UserPrincipalName), tries = count() by IPAddress
| where accounts >= 20
```
3. Add a second signal: did any of those addresses also succeed? That is far more urgent.
4. A safe first playbook: post the incident to the team's channel and add who owns the account. Ask for approval before disabling anything.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/07-16-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    DC["Defender for Cloud: posture, workloads"]
    XD["Defender XDR: identity, email, devices"]
    SE["Sentinel: all other logs"]
    Q["One incident queue: Defender portal"]
    DC -->|1. alerts| SE
    XD -->|2. alerts| SE
    SE -->|3. incidents| Q
```

</details>
*Turning everything on without owners only adds noise.*

**Reference scenario (made up).** A company sends identity, activity, firewall and application logs to Sentinel. At 02:00 the spray rule fires, then one success follows. The playbook tells the on-call person, who revokes sessions, resets the password and checks what the account did. The review adds phishing resistant sign-in for that group.

### Worked failure walkthroughs: when security monitoring fails
**The log was never connected.** A storage account leaks and there is no access log. *Fix:* list the crown jewels, then check each has logs, a detection and an owner.

**Alert fatigue.** 300 alerts a day, the real one is closed with the rest. *Fix:* tune or delete rules nobody acts on; group by entity; measure false positives.

**The playbook locks out the business.** It disables accounts automatically and catches a service account that runs billing. *Fix:* approval step, exclusion list, test on past incidents.

**The bill triples.** Verbose diagnostic logs were sent to the analytics tier. *Fix:* choose tiers per source, filter at collection, alert on ingestion volume.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Attacks are outages too; response protects availability. |
| Security | Core: detect and respond. |
| Cost optimization | Ingestion and retention dominate. |
| Operational excellence | Detections as code, reviewed and tested. |
| Performance efficiency | Keep queries and rules efficient. |

## 12. Security, governance and cost
- Separate duties: those who administer workloads should not be able to delete the security logs.
- Give analysts just in time access.
- Retention follows law and policy; logs contain personal data.
- Agree when legal and leaders are told.

## 13. Common pitfalls and anti-patterns
- Buying a SIEM with no one to watch it.
- Default rules never tuned.
- Secure score treated as the goal.
- No plan for the portal change (permissions, automation, bookmarks).

## 14. Solution Architect decision lens
**Trade-offs:** coverage against cost and noise; automation against the risk of harm.
**Ask:** What would we most hate to lose? Would we notice? Who acts at night? What may automation do without asking?
**Checklist:**
- [ ] Protection plans chosen per workload.
- [ ] Sources listed with tier and retention.
- [ ] Detections mapped to the threat model.
- [ ] Response tested; portal move planned.

## 15. Glossary
- **SIEM, SOAR, XDR, SOC.**
- **Analytics rule, incident, playbook.**
- **Posture:** how well resources are configured.
- **MITRE ATT&CK:** a public catalogue of attacker techniques.

## 16. Self-check questions and an exercise
1. What is the difference between Defender for Cloud and Sentinel?
2. Why not ingest everything?
3. What should need approval in a playbook?
4. What changes on 31 March 2027?

**Exercise.** Pick one crown jewel and name its log, one detection and the first response step.

**Answers.** 1) The first secures and protects resources; the second collects and correlates from many sources. 2) Cost and noise. 3) Anything that can stop the business, such as disabling accounts or isolating servers. 4) Sentinel is no longer managed in the Azure portal. Exercise: customer database; audit log; large export by an unusual account; revoke the session and confirm with the owner.

## 17. Further reading
- Microsoft Learn: [Microsoft Sentinel, Defender](https://learn.microsoft.com/azure/sentinel/) for Cloud, unified security operations (verify).
- [attack.mitre.org](https://attack.mitre.org).

## 18. Gaps identified and filled
**Also covered:** detections, playbooks, cost, portal transition.
**Verify:** dates, plan names, CLI output and table availability.

---
**Previous:** [DAST and runtime security](15-DAST-and-Runtime-Security.md) · **Next:** [Secure SDLC (SSDLC) and NIST SSDF](17-Secure-SDLC-and-NIST-SSDF.md) · [Learning path](../LEARNING-PATH.md)
