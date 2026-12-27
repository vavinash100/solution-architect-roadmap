# 10 Capstone A worked answer: retailer modernisation

**Step 195 of 219** · [Stage 11: Architect practice and capstones](../LEARNING-PATH.md#stage-11-architect-practice-and-capstones) · about 4 h


> Information reflects December 2026. Azure first. This is **one good answer, not the only one**. The customer is fictional and every number is a stated assumption. Try [the brief](09-Capstone-Case-Studies.md) yourself first.

## 1. Title and learning goals
- See a complete architecture pack for a legacy retailer moving to Azure.
- Learn how a queue, a cache and a step-by-step migration reduce risk.

## 2. Level path
- **Novice:** sections 4 to 6. **Practitioner:** 7 to 11. **Architect:** 10 to 14, and compare with your own pack.

## 3. Prerequisites
[Migration](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/09-Cloud-Migration-and-Modernisation.md), [messaging](../06%20Integration%20and%20Microservices/01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md) and [disaster recovery](../02%20Core%20Azure/10-Well-Architected-Framework-and-Disaster-Recovery.md).

## 4. Why
**The brief.** 200 stores, an on-premises ERP (enterprise resource planning system) and tills, an online shop built as one old application, and seasonal peaks ten times normal. Goals: a scalable shop, nightly analytics, and leaving the data centre in 18 months.

**Questions I would ask first, with the assumption used here**

| Question | Assumption |
|---|---|
| What is normal and peak order volume? | 100 orders per minute, 1,000 at peak |
| What does an hour of downtime at peak cost? | Enough to justify a second region for the shop |
| Can the ERP be replaced now? | No: too risky in 18 months, so rehost it |
| Must stores sell when the network is down? | Yes |
| Which skills exist? | .NET and SQL, little Kubernetes |

## 5. What it is
**Quality targets agreed with the business**

| Quality | Target |
|---|---|
| Availability of browse and checkout | 99.95% a month: about 21.6 minutes of downtime in 30 days |
| Speed | 95% of pages under 2 seconds at peak |
| Recovery: checkout | RTO 1 hour, RPO 5 minutes |
| Recovery: analytics | RTO 1 day |
| Stores | Sell offline for at least 8 hours |

**Capacity estimate.** 1,000 orders a minute is 16.7 orders a second. At 50 page views per order, that is about 833 views a second. If the edge cache answers 90%, the shop sees about 83 a second. The cache changes the size of the problem.

## 6. How it works
![Animated diagram: Retailer target design](../images/11-10-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[Shoppers] --> FD[Front Door: cache and WAF] --> W[Shop on Container Apps]
    W --> SQL[(Azure SQL: orders and outbox)]
    W --> SB[[Service Bus]] --> ERP[ERP]
    ST[200 stores, offline capable] --> FAB[Fabric: nightly sales]
```
</details>

**An order, step by step**
1. The shopper pays. The payment provider holds the card data, so our systems never store it.
2. The order and an "OrderPlaced" record are saved in one database transaction (outbox pattern).
3. A publisher sends the event to Service Bus.
4. The ERP adapter reads events at a speed the ERP can handle.
5. The shop shows "Order received" at step 2 and does not wait for the ERP.

**Does the queue cope?** Suppose the ERP takes 5 orders a second and the peak lasts two hours. The backlog grows by 11.7 a second, to about 84,000 orders. At normal load it then drains in about 7 hours. If the warehouse cannot wait that long, the business must know now: that is a finding, not a detail.

## 7. Need and when to use it
**Migration choice per system**

| System | Choice | Reason |
|---|---|---|
| Online shop | Rebuild in steps | It limits growth and changes often |
| ERP | Rehost on Azure virtual machines | Critical, stable, supplier controlled |
| Tills | Keep, add a sync agent | Must work offline |
| Reports | Replace with Fabric | Old reports slow the ERP database |
| File shares | Azure Files | Simple move |

## 8. Alternatives comparison
| Part | Chosen | Also considered | Why not now |
|---|---|---|---|
| Shop hosting | Container Apps | AKS; App Service | No platform team for AKS; App Service is a close second |
| Orders data | Azure SQL | Cosmos DB | Team knows SQL and orders are relational |
| Messaging | Service Bus | Event Hubs | We need per-message handling and a dead-letter queue |
| AWS equivalent | n/a | ECS, Aurora, SQS, CloudFront | Same design if the customer prefers AWS |
| GCP equivalent | n/a | Cloud Run, Cloud SQL, Pub/Sub, Cloud CDN | Same design |

## 9. How to use it (hands-on, Azure first)
**18-month plan**

| Months | Work | Proof before moving on |
|---|---|---|
| 1 to 3 | Landing zone, ExpressRoute or VPN, inventory | Security review passed |
| 3 to 6 | Edge cache in front of the old shop; new search | Search errors no higher than before |
| 6 to 10 | Catalogue and basket; Fabric nightly sales | Totals match the old reports for 30 days |
| 9 to 12 | ERP rehosted | Recovery test passed |
| 10 to 14 | New checkout, moved outside peak season | Load test at 1.5 times peak |
| 15 to 18 | Retire the old shop; close the data centre | Nothing has called it for 30 days |

![Animated diagram: Moving off the old shop](../images/11-10-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[Traffic] --> R{Router by path}
    R -->|default| O[Old shop]
    R -->|moved paths| N[New shop] --> C[Compare errors and sales]
    C -->|more traffic or roll back| R
```
</details>

## 10. Architecture patterns and a reference scenario
**Decision records (short form)**

| # | Decision | Accepted cost |
|---|---|---|
| 1 | Put a queue between shop and ERP | Stock and orders reach the ERP late |
| 2 | Strangler Fig migration, not a big switch | Two shops run for months |
| 3 | Rehost the ERP | Its old limits remain |
| 4 | Container Apps, not AKS | Less control over the platform |
| 5 | Second region for shop and database only | Extra cost; analytics recovers slowly |
| 6 | Card data stays with the payment provider | Fees and dependency |

**What fails, and what happens**

| Failure | Effect | Response |
|---|---|---|
| ERP is down | Orders wait in the queue | Alert on message age; drain later |
| Payment provider is down | No card payments | Circuit breaker, clear message, second provider if justified |
| Region is lost | Shop moves to the second region | Fail over the database, then switch Front Door origin; test twice a year |
| Two shoppers buy the last item | One must lose | Reserve stock at checkout with an atomic update |
| Store loses its link | Sales continue locally | Sync later, with a unique sale id to avoid duplicates |

## 11. Well-Architected view
- **Reliability:** queue, two regions for checkout, offline stores.
- **Security:** WAF, managed identities, private endpoints, no card storage.
- **Cost:** scale down after peak; reserve only the steady base.
- **Operations:** one dashboard for orders per minute, queue age and payment failures.
- **Performance:** cache first, scale second.

## 12. Security, governance and cost
**Main threats**

| Threat | Control |
|---|---|
| Bots buying limited stock | Rate limits and bot rules at the edge |
| Stolen customer accounts | Entra External ID with multifactor options |
| Changed prices in the request | The server recalculates every price |
| Old ERP credentials | Private network, vault, rotation |

**Cost drivers (check current pricing):** edge traffic, database size and second region, ERP virtual machines and licences, ExpressRoute, Fabric capacity. Compare with the data-centre exit saving. Double running for several months belongs in the business case.

## 13. Common pitfalls and anti-patterns
- Moving checkout first, or just before peak season.
- Replacing the ERP and the shop at once.
- Calling the ERP during page views.
- A load test without the cache, or only with it. Test both.

## 14. Solution Architect decision lens
**How to present it in five minutes:** "Your risk is peak trading. We put a cache and a queue between shoppers and old systems, move one part at a time, and can go back at each step. The ERP moves but does not change. You accept that orders reach the warehouse later at peak."

**Mark your own pack:** [ ] numbers for each target [ ] migration order with proof points [ ] store offline case [ ] ERP limit addressed [ ] stated what you did **not** do.

## 15. Glossary
- **ERP:** the system that runs a company's finance, stock and orders.
- **RTO (recovery time objective):** how long the service may be down.
- **RPO (recovery point objective):** how much recent data may be lost, measured in time.
- **Outbox:** a table that saves messages in the same transaction as the data, to be sent afterwards.
- **Strangler Fig:** replacing an old system piece by piece until nothing is left of it.
- **Dead-letter queue:** the place for messages that could not be handled.
- **Rehost:** move it as it is.
- **WAF (web application firewall):** a firewall that filters harmful web requests.

## 16. Self-check questions and an exercise
1. Why confirm the order before the ERP has it?
2. What does a 90% cache hit rate do to origin traffic here?
3. Why is search moved first?

**Exercise.** The ERP supplier says the limit is 2 orders a second. What changes?

**Answers.** 1) So ERP speed or failure cannot stop sales. 2) It falls from about 833 to about 83 requests a second. 3) It only reads data, so rollback is easy. Exercise: normal load (1.67 a second) nearly fills the ERP, so the backlog after a peak would take days to drain. Batch orders, send summaries, or replace that ERP interface early.

## 17. Further reading
- [Azure Architecture Center](https://learn.microsoft.com/azure/architecture/); [e-commerce case study](../12%20Interview%20Preparation/11-Real-Time-Case-Study-E-Commerce.md)

## 18. Gaps identified and filled
This document was written to fill a gap in the roadmap: the capstones had no worked answers.

---
**Previous:** [Capstone case studies: three architecture packs](09-Capstone-Case-Studies.md) · **Next:** [Capstone B worked answer: regulated document assistant](11-Capstone-B-Worked-Answer-Regulated-Document-Assistant.md) · [Learning path](../LEARNING-PATH.md)
