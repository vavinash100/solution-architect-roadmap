# 10 Power Platform and Microsoft 365 for architects: a short guide

**Step 118 of 204** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 2 h


> Information reflects December 2026. A short overview, not a deep dive. Product names and licensing in this area change often: verify before you commit.

## 1. Title and learning goals
- Know what each Power Platform and Microsoft 365 building block is for.
- Decide between low code and custom code, and put guardrails in place.

## 2. Level path
- **Novice:** sections 4 to 7. **Practitioner:** 9 and 13. **Architect:** 10 to 14.

## 3. Prerequisites
[Logic Apps](../06%20Integration%20and%20Microservices/04-Azure-Logic-Apps-Deep-Dive.md) and [hybrid and external identity](../04%20APIs%20Identity%20and%20Security/16-Hybrid-and-External-Identity-Entra-Connect-B2B-and-Devices.md).

## 4. Why
Many internal needs are a form, an approval and a list. Building each as a custom app wastes developers. Letting everyone build freely without rules creates hidden, unowned systems.

## 5. What it is
| Block | Purpose |
|---|---|
| **Power Apps** | Internal apps with little code |
| **Power Automate** | Workflows, approvals and desktop automation |
| **Dataverse** | Managed business database with roles, relations and audit |
| **Copilot Studio** | Build agents and chat assistants with low code |
| **Power Pages** | External websites on Dataverse data |
| **Power BI** | Reports, now part of the Fabric family |
| **Microsoft Graph** | One API for Microsoft 365: users, mail, calendars, files, Teams |
| **SharePoint, Teams apps** | Documents and in-Teams experiences |
| **Declarative agents** | Microsoft 365 Copilot shaped by your instructions, knowledge and actions |

**Analogy.** A company kitchen. Everyone may cook something small there, and that is good. But if the whole company eats from one person's private pot, someone must ask who will cook when that person is on holiday.

## 6. How it works
![Animated diagram: Where low code fits](../images/08-10-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[Business team] --> P[Power Apps] --> D[(Dataverse)] --> F[Power Automate approval]
    P --> Z[Azure API: complex logic]
    G[Guardrails: environments, data policies] -.-> P & F
```
</details>

### Walk through it: low code or real code?
The finance team wants an app for travel expenses. Ask five questions:

| Question | Low code fits | Your own code fits |
|---|---|---|
| Who uses it? | 50 colleagues | 100,000 customers |
| How complex are the rules? | Ten simple ones | Hundreds that change often |
| Which systems? | Microsoft 365, a list, an approval | Many, with high load |
| How bad is one day of downtime? | Annoying | Expensive |
| Who will look after it? | Finance, with some help from IT | A development team |

Many good answers are mixed: a Power App as the screen, and an API built by developers for the difficult rules.

## 7. Need and when to use it
| Situation | Choose |
|---|---|
| Internal form, approval, up to moderate data | Power Apps and Power Automate |
| Integration owned by IT, in a pipeline | Logic Apps |
| Public product, heavy load or complex rules | Custom code |
| Questions over company files inside Microsoft 365 | Microsoft 365 Copilot or a declarative agent |
| Full control of model, tools and evaluation | Microsoft Foundry |

## 8. Alternatives comparison
| Capability | Microsoft | AWS | GCP | Other |
|---|---|---|---|---|
| Low-code apps | Power Apps | Verify current offer | AppSheet | Mendix, OutSystems, ServiceNow |
| Workflow | Power Automate | Step Functions (developers) | Application Integration | Zapier, n8n |
| Office suite API | Microsoft Graph | n/a | Google Workspace APIs | n/a |

## 9. How to use it (hands-on, Azure first)
1. Create separate development, test and production **environments**.
2. Set a **data policy** that stops business connectors and personal connectors being used together.
3. Put apps in a **solution** and deploy with a pipeline.
4. Call your own API through a **custom connector** protected by Entra ID and API Management.
5. For Graph, request the smallest permission, for example access to selected sites rather than all.

## 10. Architecture patterns and a reference scenario
**Fusion team:** business makers build the screens and developers own the APIs. **Reference scenario:** travel requests use a Power App on Dataverse. An Azure Function calculates the policy rules. Approval arrives in Teams.

### Worked failure walkthrough: the app that left with its author
1. **What happened.** An employee built an app for shift planning, in her own account. After a year, 300 people used it every day. Nobody in IT knew it.
2. **Signal.** She left the company. On Monday her account was disabled, and the app stopped with it.
3. **Contain.** An administrator takes over the ownership of the app and its flows, and signs the connections in again.
4. **Fix.** Move it to its own production environment, as a *solution*, with connections that belong to a service account and with two owners.
5. **Prevent.** A monthly list of apps with more than 20 users. Whoever appears on it receives help, not a punishment. Otherwise people will hide their apps.

## 11. Well-Architected view
- **Reliability:** plan for request limits and failed runs.
- **Security:** environment roles, data policies, least-privilege Graph permissions.
- **Cost:** licences are per user, per app or by usage: model them early (check current pricing).
- **Operations:** solutions, pipelines, a named owner.
- **Performance:** filter in Dataverse, not in the app.

## 12. Security, governance and cost
Keep an inventory of apps, and review those with no owner. Tag critical apps for IT support. Before enabling Copilot features, fix over-shared SharePoint sites, because Copilot shows people what they already have permission to open.

## 13. Common pitfalls and anti-patterns
- Building everything in the default environment.
- A critical app owned by one person's account.
- Complex rules spread over many flows.
- Broad Graph application permissions "to make it work".

## 14. Solution Architect decision lens
Who owns the app in two years? What happens if it stops for a day? What data leaves the tenant? What is the licence cost at full use?

## 15. Glossary
- **Dataverse:** the database behind Power Platform.
- **Environment:** a shared, separated space in which applications run.
- **Solution:** a package that moves Power Platform parts between environments.
- **Connector:** a ready-made link to another system.
- **Data policy (DLP):** rules about which connectors may be used together.
- **Maker:** a business user who builds apps.
- **Microsoft Graph:** one API for Microsoft 365 data.
- **Declarative agent:** a Copilot agent that is described by settings instead of code.
- **Fusion team:** business people and developers building together.

## 16. Self-check questions and an exercise
1. Power Automate or Logic Apps for an IT-owned integration?
2. What does a data policy prevent?

**Exercise.** Choose a platform for (a) a holiday approval, (b) a public ticket shop.

**Answers.** 1) Logic Apps. 2) Business data flowing into unapproved connectors. Exercise: (a) Power Platform, (b) custom code.

## 17. Further reading
- Microsoft Learn: Power Platform adoption guidance (verify); Microsoft Graph documentation (verify)

- [Power Platform landing zones and adoption guidance](https://learn.microsoft.com/power-platform/guidance/adoption/methodology) (Microsoft Learn, verify).

## 18. Gaps identified and filled
This document was written to fill a gap in the roadmap.

---
**Previous:** [Compliance, privacy and data residency](09-Compliance-Privacy-and-Data-Residency.md) · **Next:** [Azure Virtual Desktop and Windows 365](11-Azure-Virtual-Desktop-and-Windows-365.md) · [Learning path](../LEARNING-PATH.md)
