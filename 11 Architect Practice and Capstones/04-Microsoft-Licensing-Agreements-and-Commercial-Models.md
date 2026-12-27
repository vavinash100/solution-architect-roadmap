# 04 Microsoft licensing and commercial models for architects: EA, MCA, CSP, Azure Hybrid Benefit, reservations and MACC

**Step 189 of 218** · [Stage 11: Architect practice and capstones](../LEARNING-PATH.md#stage-11-architect-practice-and-capstones) · about 4 h


> Information reflects December 2026. **Web-checked (Dec 2026):** Microsoft is gradually moving Enterprise Agreement customers to the Microsoft Customer Agreement; Software Assurance benefits including Azure Hybrid Benefit are not available in CSP and are not a standard MCA-E feature; Azure reservation exchanges for savings-plan-eligible services end on 1 February 2027; reservations and savings plans are not refunded for unused term. **Commercial terms change frequently and vary by country, segment and negotiation. Nothing here is pricing or legal advice: confirm every term with your Microsoft account team or licensing partner, and take professional advice on contracts.** No prices or discount percentages are stated.

## 1. Title and learning goals
- Explain the agreement types (EA, MCA-E, CSP, pay-as-you-go) and who is in the room for each.
- Use the Azure cost levers an architect controls: Azure Hybrid Benefit, reservations, savings plans, spot, dev/test and right-sizing.
- Recognise the licensing decisions that are really architecture decisions, and raise them before a design is committed.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Business case, TCO and estimation](03-Business-Case-TCO-and-Estimation.md) and [Cost management and FinOps](../02%20Core%20Azure/08-Cost-Management-and-FinOps.md).

## 4. Why
Architects are asked commercial questions constantly: 'can we reuse our SQL licences?', 'why is this VM twice the price?', 'should we commit?'. Getting these wrong turns a good technical design into an expensive one, and the levers often require a design change rather than a procurement conversation. Licensing was almost absent from this learning set and it is one of the clearest differentiators between a senior and a mid-level architect in a Microsoft shop.

## 5. What it is
**Mobile-contract analogy (novice).** *Pay-as-you-go* is a prepaid SIM: no commitment, highest unit price. An *Enterprise Agreement* is a three-year contract with a big upfront commitment and the best rates. *CSP* is buying through a reseller who handles billing and support. *Reservations and savings plans* are like paying a year ahead for a cheaper monthly rate: you save, but you cannot get the money back if you stop using it.

**The agreement types.**
| Vehicle | Who you buy from | Shape | Typical fit |
|---|---|---|---|
| **Pay-as-you-go** | Microsoft directly, by card or invoice | No commitment, list price | Proofs of concept, small teams |
| **Enterprise Agreement (EA)** | Microsoft through a Licensing Solution Provider | Multi-year, usually with an upfront monetary commitment, and **Software Assurance** available | Large enterprises with on-premises estates |
| **Microsoft Customer Agreement for Enterprise (MCA-E)** | Microsoft directly, no partner in the room | MCA-based, the direction Microsoft is moving EA customers towards | Enterprises transitioning off the EA |
| **CSP (Cloud Solution Provider)** | A partner, under an Azure plan | Monthly, flexible, partner-managed billing and support | Mid-market, organisations wanting a managed partner |
| **MCA (non-enterprise)** | Microsoft directly | Self-serve successor to pay-as-you-go | Smaller direct customers |

**The architecturally important consequence [Web-checked].** Software Assurance benefits, which include License Mobility, dual-use rights and **Azure Hybrid Benefit**, are **not available in CSP at all**, and are **not a standard MCA-E feature**. So a decision to move from an EA to CSP can remove the discount mechanism that your Windows Server and SQL Server design assumed. That is a conversation the architect must start, because procurement may not realise the technical design depends on it.

**The levers an architect controls.**
| Lever | What it is | Applies to | Catch |
|---|---|---|---|
| **Azure Hybrid Benefit (AHB)** | Apply on-premises Windows Server or SQL Server licences with active Software Assurance to Azure, removing the licence element of the price | Azure VMs, Azure SQL Managed Instance and Database in the vCore model, Azure VMware Solution, and more (verify current scope) | Requires Software Assurance or a qualifying subscription; not available on dev/test subscriptions; you must have the licences and track their use |
| **Reservations** | Commit to a specific resource type in a region for one or three years | VMs, SQL, Cosmos DB, storage and more | Scope matters (single subscription, resource group, or shared); unused term is not refunded; **from 1 February 2027 reservation exchanges end for services covered by savings plans** |
| **Azure compute savings plan** | Commit to an hourly spend for one or three years, applied flexibly across compute | Compute services | Non-cancellable; unused term is not refunded; more flexible than a reservation but usually a smaller discount |
| **Spot** | Use spare capacity at a steep discount, with eviction | Interruptible batch, rendering, CI agents | Can be evicted at any time: architecture must tolerate it |
| **Dev/Test subscriptions** | Reduced rates for non-production under eligible agreements | Non-production only | Azure Hybrid Benefit is not available; strict usage terms |
| **MACC (Microsoft Azure Consumption Commitment)** | A negotiated consumption commitment, often with marketplace purchases counting towards it | Whole estate | Forfeited if you under-consume; eligible marketplace spend is an often-missed way to burn it down |
| **Right-sizing and scheduling** | Smaller SKUs, auto-shutdown, scale to zero | Everything | The lever with no contract attached, and usually the first to pull |

**Where the stack applies.** Azure Hybrid Benefit removes the licence element; a reservation or savings plan discounts the compute element; the two **stack**. Spot and reservations do not combine.

## 6. How it works
**1. How an architect's decision becomes a bill.**
![Animated diagram: 6. How it works](../images/11-04-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    D[Design decision] --> R[Resource type, size and region]
    R --> M[Meter: compute hours, storage GB, requests, RU/s]
    M --> P[Rate from the agreement]
    P --> Disc[Discounts applied: Azure Hybrid Benefit, then reservation or savings plan, then any negotiated discount]
    Disc --> Bill[Invoice line]
    Bill --> Tag[Tags decide which team sees it]
```

</details>
**2. Choosing a commitment.**
![Animated diagram: 6. How it works](../images/11-04-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Workload] --> Q1{Will it run broadly unchanged for at least a year?}
    Q1 -->|no, experimental or short-lived| PAYG[Pay as you go, and revisit]
    Q1 -->|yes| Q2{Interruptible?}
    Q2 -->|yes| SPOT[Spot instances]
    Q2 -->|no| Q3{Do you know the exact SKU, region and family you will keep using?}
    Q3 -->|yes, stable| RES[Reservation: usually the deeper discount]
    Q3 -->|no, the shape will change| SP[Savings plan: flexible across compute]
    RES & SP --> Q4{Do you own Windows Server or SQL Server licences with Software Assurance?}
    Q4 -->|yes| AHB[Apply Azure Hybrid Benefit on top]
    Q4 -->|no| Q5{Would buying licences with Software Assurance be cheaper over three years than paying the Azure licence element?}
    Q5 -->|model it| Model[Take it to procurement with numbers]
```

</details>
**3. The agreement decision, and why architects care.**
![Animated diagram: 6. How it works](../images/11-04-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    A[Agreement renewal or change] --> Q1{Does the design rely on Azure Hybrid Benefit for Windows or SQL?}
    Q1 -->|yes| Warn[Flag it: Software Assurance is not available in CSP and is not standard in MCA-E, so the benefit may disappear]
    Q1 -->|no| Q2{Do you need partner-managed billing and support?}
    Warn --> Model2[Model the design both with and without the benefit before procurement signs]
    Q2 -->|yes| CSP[CSP]
    Q2 -->|no| Q3{Large, negotiated, with on-premises Software Assurance to protect?}
    Q3 -->|yes| EA[EA, or MCA-E modelled in parallel]
    Q3 -->|no| MCA[MCA direct]
```

</details>
**4. The architect's cost conversation, in order.**
![Animated diagram: 6. How it works](../images/11-04-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    S1[1 Do we need the resource at all?] --> S2[2 Is it the right size and tier?]
    S2 --> S3[3 Can it be switched off when idle: auto-shutdown, scale to zero, serverless?]
    S3 --> S4[4 Does Azure Hybrid Benefit apply, and do we have the licences?]
    S4 --> S5[5 Is the baseline stable enough to commit: reservation or savings plan?]
    S5 --> S6[6 Is any of it interruptible: spot?]
    S6 --> S7[7 Is it tagged so the owner sees the cost?]
```

</details>
The order matters: committing to the wrong size for three years locks in a mistake. Right-size first, commit second.

**5. What usually goes unclaimed.** Industry analyses of Azure estates repeatedly find large shares of steady production still on pay-as-you-go and a significant share of eligible Windows and SQL cores running without Azure Hybrid Benefit. Treat both as a checklist item in every design review rather than a procurement problem: the architect is the person who knows which workloads are steady and which cores are eligible.

## 7. Need and when to use it
**Raise licensing in a design review** when the design uses Windows Server or SQL Server, when it sizes a steady always-on tier, when it chooses between a managed service and a self-hosted equivalent, when it proposes a new region, or when it introduces a marketplace product (which may count towards a consumption commitment). **Avoid** quoting prices or discount percentages from memory, promising a commercial term you have not confirmed, and designing around a benefit without checking the agreement actually provides it.

**Licensing questions that are really architecture questions.**
| Question | The architectural answer |
|---|---|
| 'Why is this VM twice the price of the Linux one?' | The Windows licence is in the rate; Azure Hybrid Benefit or a Linux-based design removes it |
| 'Can we reduce SQL cost?' | Move to a vCore model to allow Azure Hybrid Benefit, right-size the tier, consider serverless or elastic pools |
| 'Should we commit for three years?' | Only for the part of the estate whose shape you can predict; model one year versus three |
| 'Do we need Premium for this?' | Tier is a resilience purchase; state the RPO and RTO it buys |
| 'Why did dev cost so much?' | Dev/test rates, auto-shutdown and scale-to-zero were not used |
| 'Can we use our existing licences?' | Only with Software Assurance, and only in eligible services and subscription types |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Enterprise agreement vehicle | Enterprise Agreement, MCA-E, CSP, MCA, pay-as-you-go | AWS Enterprise Discount Program, private pricing agreements, resellers | Google Cloud committed-use contracts, resellers | n/a |
| Commitment discounts | Azure reservations, Azure compute savings plan | Reserved Instances, Savings Plans | Committed use discounts, flexible CUDs | n/a |
| Bring your own licence | Azure Hybrid Benefit for Windows Server and SQL Server | License Included or BYOL on EC2 and RDS; dedicated hosts for some licences | Sole-tenant nodes for BYOL | n/a |
| Interruptible capacity | Spot virtual machines, Spot in Container Apps and AKS (verify) | Spot Instances | Spot VMs, preemptible VMs | n/a |
| Consumption commitment | MACC, with eligible marketplace purchases counting towards it | Enterprise Discount Program with marketplace burndown | Committed spend agreements | n/a |
| Non-production rates | Azure dev/test subscriptions under eligible agreements | No direct equivalent; use tagging and schedules | No direct equivalent | n/a |
| Support | Developer, Standard, Professional Direct, Unified or Premier (verify current names and tiers) | AWS Support tiers | Google Cloud Support tiers | Partner-managed support |
| Cost visibility | Microsoft Cost Management, budgets, Advisor, FinOps toolkit | Cost Explorer, Budgets, Trusted Advisor | Billing reports, Recommender | CloudHealth, Cloudability, Finout |

**Choose the EA** when a large on-premises estate with Software Assurance makes Azure Hybrid Benefit material and you have the scale to negotiate; model MCA-E in parallel, because Microsoft is moving customers that way. **Choose CSP** for partner-managed billing, support and flexibility, accepting that Software Assurance benefits are not available there. **Choose MCA direct** for simplicity at smaller scale. Whichever vehicle, the technical levers (right-sizing, scheduling, serverless, spot and commitment) are available in all of them, and they are where an architect has the most influence.

## 9. How to use it (hands-on, Azure first)
1. **Price your own design:** take one architecture you have drawn in this learning set and build it in the Azure pricing calculator. Record the assumptions, not just the total.
2. **Model the levers:** produce four totals for the same design: list price; with right-sizing; with Azure Hybrid Benefit applied where eligible; with a one-year and a three-year commitment on the steady tier. The spread is the conversation you take to the business.
3. **Find the unclaimed benefit:** in a real or sample subscription, use Azure Advisor cost recommendations and the Cost Management reservation recommendations to list eligible but unapplied Azure Hybrid Benefit and commitment opportunities.
4. **Tag for ownership:** confirm every resource carries an owner and cost-centre tag, enforced by policy ([Azure governance: management groups, Policy, RBAC and ARM internals](../02%20Core%20Azure/13-Azure-Governance-Policy-RBAC-and-ARM-Internals.md)), and build a cost view per team.
5. **Set a budget with alerts** on a non-production subscription, plus auto-shutdown on development VMs, and measure the saving after two weeks.
6. **Write the one-page commercial summary** an architect should attach to a design: assumptions, levers applied, levers available, commitments proposed, and the risks if the agreement changes.
7. **Check the exchange deadline:** list any reservations for services covered by savings plans and note the 1 February 2027 change to exchanges when planning renewals.
- AWS: Cost Explorer rightsizing and Savings Plans recommendations. GCP: committed-use discount recommender.

## 10. Architecture patterns and a reference scenario
**Reference scenario: a three-year Azure estate plan.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/11-04-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Est[Estate] --> Steady[Steady baseline: always-on production]
    Est --> Var[Variable: scaling tiers, batch]
    Est --> NonP[Non-production]
    Steady --> AHB2[Apply Azure Hybrid Benefit where licences with Software Assurance exist]
    AHB2 --> Com{Shape predictable?}
    Com -->|yes, same SKU and region| Res2[Three-year reservations on the stable core]
    Com -->|no| Sav[One-year savings plan for flexibility]
    Var --> Auto[Autoscale and serverless: pay only for peaks]
    Var --> Spot2[Spot for interruptible batch]
    NonP --> Dev[Dev/test rates where eligible, auto-shutdown, scale to zero]
    Res2 & Sav & Auto & Spot2 & Dev --> Gov[Tags, budgets and monthly review with named owners]
    Gov --> MACC2[Burn down the consumption commitment, including eligible marketplace spend]
```

</details>
Patterns: *right-size before committing*; *commit only the predictable core*; *stack Azure Hybrid Benefit with commitments*; *separate the commercial plan from the technical design but review them together*; *one named owner per cost centre*; *re-model at every renewal rather than rolling forward*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Commercial risk is a reliability risk: a forfeited commitment or a lost benefit can force rushed design changes. Model the estate without the benefits you cannot guarantee for three years. |
| Security | Dev/test subscriptions have usage restrictions: do not run production on them. Marketplace purchases bring third-party terms and supply-chain risk alongside the commercial benefit. |
| Cost Optimization | This is the pillar: right-size, schedule, scale to zero, apply Azure Hybrid Benefit, commit the predictable core, use spot where interruption is acceptable, tag everything, review monthly. Check current pricing for every figure. |
| Operational Excellence | Record licensing assumptions in the architecture decision record, so a later agreement change surfaces the affected designs. Keep an inventory of eligible licences and where the benefit is applied. |
| Performance Efficiency | None of these levers should change the architecture's performance characteristics; if a cost lever forces a smaller SKU, it is a capacity decision and must be measured, not assumed. |

## 12. Security, governance and cost
Keep commercial documents and licence inventories in a controlled location: they reveal estate size and vendor relationships. Restrict who can purchase reservations, savings plans and marketplace items with Azure RBAC, since these create multi-year financial obligations. Separate billing administration from resource administration. Review marketplace purchases for data-handling terms before they are bought, not after.

## 13. Common pitfalls and anti-patterns
- Designing around Azure Hybrid Benefit without confirming the agreement provides Software Assurance.
- Committing for three years before right-sizing.
- Reservation scope set too narrowly, so the discount does not apply where the workload moved.
- Assuming reservations can always be exchanged, which changes for savings-plan-eligible services from 1 February 2027.
- Running production on dev/test subscriptions.
- Forgetting that unused commitment is not refunded.
- Treating licensing as procurement's problem and discovering the constraint after the design is signed off.
- Quoting prices or discount percentages from memory in a client meeting.

## 14. Solution Architect decision lens
**Trade-offs:** total cost against flexibility: every commitment buys a lower rate by selling some of your future freedom to change the design, so commit only what you are confident will not change. **Stakeholder questions:** What is the steady baseline, and how confident am I? Which licences do we already own, and with Software Assurance? What does this design assume about the agreement? What would it cost if that assumption fails? Who owns this cost line? **Checklist:** [ ] design right-sized before any commitment [ ] Azure Hybrid Benefit eligibility checked and the agreement confirmed [ ] commitment type and term modelled, one year and three [ ] spot used where interruption is acceptable [ ] dev/test and scheduling applied to non-production [ ] tags and budgets in place [ ] licensing assumptions recorded in the decision record [ ] no prices quoted without the calculator.

## 15. Glossary
- **Enterprise Agreement:** a volume contract with Microsoft for large organisations.
- **Licensing Solution Provider:** a partner that sells and manages those contracts.
- **Microsoft Customer Agreement:** Microsoft's newer general contract.
- **MCA-E:** the version of it for enterprises.
- **CSP:** a header that says which scripts a page may run.
- **Azure plan:** the way Azure is bought under that contract.
- **Software Assurance:** a paid addition to licences, with upgrades and cloud rights.
- **License Mobility:** the right to use some licences at a hosting provider.
- **Dual-use rights:** using a licence both on-premises and in Azure during a move.
- **Azure Hybrid Benefit:** using licences you already own to pay less in Azure.
- **Reservation:** a lower price in return for committing to a certain resource for one or three years.
- **Reservation scope:** which subscriptions get the reservation's lower price.
- **Azure compute savings plan:** a lower price for a fixed hourly spend on compute.
- **Spot and eviction:** spare capacity at a lower price that can be taken back (evicted) at short notice.
- **Dev/test subscription:** a subscription with lower prices for testing only.
- **MACC:** a promise to spend a certain amount on Azure in a period.
- **Marketplace burndown:** marketplace purchases that count towards that promise.
- **Extended Security Updates:** paid security updates after support has ended.
- **Unified Support:** Microsoft's support contract for large customers.
- **Pay-as-you-go:** you pay for use, without a commitment.
- **Burn-down:** how the promised amount is used up over time.
- **Forfeited commitment:** money you promised but did not use, and lose.

## 16. Self-check questions and an exercise
1. Which benefit lets you apply existing Windows Server or SQL Server licences to Azure, and what does it require?
2. Why can moving from an EA to CSP change your Azure design?
3. What is the difference between a reservation and a savings plan?
4. What happens to an unused reservation at the end of its term?
5. Which lever should you pull before committing for three years, and why?
6. Which Azure SQL purchasing model allows Azure Hybrid Benefit?
7. What changes for reservation exchanges from 1 February 2027?
8. Name two things that make spot instances unsuitable for a workload.

**Exercise.** You are designing a 60-VM Windows and SQL estate for a client whose EA expires in nine months. Produce the commercial section of the architecture: assumptions, levers you would apply, what you would ask procurement before design sign-off, and how the design changes if Software Assurance is not retained.

**Answers.** 1) Azure Hybrid Benefit, which requires active Software Assurance or a qualifying subscription and is not available on dev/test subscriptions. 2) Software Assurance benefits including Azure Hybrid Benefit are not available in CSP, so a design that assumed the benefit becomes more expensive. 3) A reservation commits to a specific resource type in a region for a deeper discount; a savings plan commits to an hourly spend applied flexibly across compute. 4) It expires and the unused portion is not refunded. 5) Right-sizing, because a commitment locks in whatever size you chose. 6) vCore. 7) Reservation exchanges end for services covered by savings plans. 8) Eviction at short notice, and any state that cannot be recreated. Exercise: assume Azure Hybrid Benefit on Windows and SQL cores with Software Assurance; right-size from current telemetry; three-year reservations on the stable core and a one-year savings plan on the variable tier; dev/test rates plus auto-shutdown for non-production; ask procurement whether Software Assurance will be retained and under which vehicle before sign-off; if it is not retained, re-model with licence-included rates, consider Linux and PostgreSQL for new workloads, and revisit SQL tiering.

## 17. Further reading
- [learn.microsoft.com/azure/cost-management-billing](https://learn.microsoft.com/azure/cost-management-billing) (web-checked for MCA transition guidance)
- Microsoft licensing terms site: [microsoft.com/licensing/terms](https://microsoft.com/licensing/terms) (web-checked for Azure support and reservation terms)
- Azure pricing calculator and the Azure Hybrid Benefit page ([azure.microsoft.com](https://azure.microsoft.com), verify)
- Microsoft Partner Center announcements for commercial changes such as the February 2027 reservation exchange change (web-checked)
- FinOps Foundation framework ([finops.org](https://finops.org)) and the Microsoft FinOps toolkit (verify)

## 18. Gaps identified and filled
**Also covered:** the agreement types and their consequences, the full lever set with the catches, the stacking rules, the architect's cost conversation in order, the licensing questions that are really architecture questions, the February 2027 exchange change, and a commercial section template for a design.

---
**Previous:** [Business case, TCO and estimation](03-Business-Case-TCO-and-Estimation.md) · **Next:** [RFPs, proposals and client engagement](05-RFP-Proposal-and-Client-Engagement.md) · [Learning path](../LEARNING-PATH.md)
