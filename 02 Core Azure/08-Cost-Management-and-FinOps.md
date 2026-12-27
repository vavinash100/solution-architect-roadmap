# 08 Cost management and FinOps

**Step 19 of 218** · [Stage 2: Core Azure](../LEARNING-PATH.md#stage-2-core-azure) · about 2 h


> Information reflects December 2026. Do not rely on any price in this document: none are stated; always check current pricing.

## 1. Title and learning goals
- Explain FinOps and unit economics.
- Use budgets, tags and Cost Management.
- Apply optimisation levers.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Fundamentals](../01%20Start%20Here/01-Cloud-Fundamentals-and-Shared-Responsibility.md).

## 4. Why
Cloud turns capital spending into variable operating cost; without ownership, spend drifts.

## 5. What it is
**Plain language.** Knowing who spends what, why, and whether it is worth it.
**Technical definition.** FinOps: inform (visibility, allocation), optimise (rightsizing, commitments), operate (governance, culture).

## 6. How it works
1. Allocation: tags (owner, cost-centre, environment) and subscription structure.
2. Visibility: Cost Management analysis, exports, dashboards.
3. Guardrails: budgets with alerts, policy requiring tags.
4. Optimise: rightsize, scale down at night, delete orphaned resources, storage tiering, reservations/savings plans for steady load, spot for tolerant batch.
5. Unit economics: cost per order / per tenant / per 1,000 requests.

![Animated diagram: 6. How it works](../images/02-08-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Tag[Tag + structure] --> See[Cost Management views] --> Opt[Optimise levers] --> Gov[Budgets + policy] --> Tag
```

</details>

### In short: FOCUS and sustainability
**Full document:** [Sustainable architecture and cost data with FOCUS](09-Sustainable-Architecture-and-Cost-Data-with-FOCUS.md) (step 20).

**FOCUS** (FinOps Open Cost and Usage Specification) gives cloud bills the same column names and meanings across providers. It helps when you compare or combine Azure, AWS and GCP costs in one report.

**Sustainability** uses the same habits as cost control: remove idle resources, right-size, scale to zero, and store less. Extra steps are choosing a region with cleaner electricity and running flexible batch work when the grid is cleaner. The **Software Carbon Intensity** measure is a rate, not a total: `((energy × grid carbon intensity) + hardware share) per unit`, for example per 1,000 orders. Report it next to unit cost. Azure and the other providers offer carbon reports for your usage (verify current tools).

## 7. Need and when to use it
From day one. Commitments only after usage is stable.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Cost tool | Microsoft Cost Management, Advisor | Cost Explorer, Budgets | Billing reports, Recommender | Cloudability, Kubecost, OpenCost |
| Commitments | Reservations, Savings plans | Savings Plans, RIs | Committed use discounts | n/a |
| Spare capacity | Spot VMs | Spot Instances | Spot VMs | n/a |

## 9. How to use it (hands-on, Azure first)
```bash
az consumption budget create --budget-name monthly-learn --amount <amount> --category cost --time-grain monthly \
  --start-date 2026-12-01 --end-date 2027-12-01 --resource-group rg-learn
```
(Verify parameters for your CLI version; portal: Cost Management → Budgets is simpler.) Add alerts at 50/80/100 percent to a team mailbox. Require `owner` and `env` tags via Azure Policy.
- AWS: AWS Budgets. GCP: Budgets and alerts.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/02-08-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Sub1[Sub prod] & Sub2[Sub dev] --> CM[Cost Management] --> Export[Export to storage] --> BI[Dashboard: cost per order]
```

</details>
Dev environments auto-shut down outside working hours.

### Worked failure walkthroughs: cost surprises

**Scenario 1: the bill doubled this month.**
1. Open Cost analysis, group by **service name**, then **resource group**, then **resource**, and compare to last month. Result: a Log Analytics workspace ingestion jumped.
2. Find the cause: a debug logging level was left on after an incident.
3. **Action:** reduce the log level, add a daily ingestion cap or an alert, set retention by table. Record it in the review.
4. **Prevent:** a budget with alerts at, for example, 50%, 80% and 100% of the monthly figure, and an anomaly alert.

**Scenario 2: forgotten resources.** A test environment ran all month. Find with tags (`environment`, `owner`, `expiry`), Advisor recommendations and idle-resource queries. Fix: auto-shutdown for dev VMs, expiry tags with a clean-up job, policy that requires `owner` and `costcenter` tags.

**Scenario 3: a reservation or savings plan was bought for the wrong size.** Usage fell after the purchase and the commitment is under-used. Prevention: commit only to a stable baseline (for example 60–70% of steady usage), review utilisation monthly, and check current exchange or cancellation rules before buying (rules change: verify). Do not commit before right-sizing.

**Scenario 4: autoscale runaway.** A bug or an attack makes the app scale to its maximum for days. Prevention: set a sensible maximum instance count, alert when the count stays at maximum, protect with rate limits and WAF.

![Animated diagram: Animated diagram: cost investigation loop](../images/02-08-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A["Budget alert or anomaly"] --> B["Cost analysis: by service, group, resource"]
    B --> C["Find the change that caused it"]
    C --> D{"Waste or real growth?"}
    D -->|"waste"| E["Fix: shut down, right-size, reduce logging"]
    D -->|"real growth"| F["Forecast, optimise, or re-price"]
    E --> G["Tag owner, add guardrail policy"]
    F --> G
```

</details>

| Cause | Where to look | Typical fix |
|---|---|---|
| Idle or oversized compute | Advisor, utilisation metrics | Right-size, schedule shutdown, use auto-scale |
| Log or metric ingestion | Workspace usage | Filter, sample, shorter retention |
| Data egress | Network cost lines | Keep traffic in region, use CDN, review architecture |
| Orphan disks, IPs, snapshots | Resource lists with no owner | Delete after confirming, add expiry tags |
| Over-provisioned databases | DTU or vCore utilisation | Scale down, serverless where suitable |
Check current pricing before any estimate: prices and discount rules change.

## 11. Well-Architected view
Cost Optimization is a pillar itself; trade-offs with reliability (redundancy costs) and performance (headroom).

## 12. Security, governance and cost
Budget owners; monthly review; anomaly alerts; log-ingestion and egress are frequent surprises.

## 13. Common pitfalls and anti-patterns
- No tags.
- Buying reservations before sizing.
- Ignoring data egress.
- Cutting redundancy blindly.

## 14. Solution Architect decision lens
**Trade-offs:** cost vs resilience vs speed. **Ask:** What is cost per unit of value? Who owns the budget? **Checklist:** [ ] tags [ ] budgets [ ] unit cost [ ] review cadence [ ] commitment plan.

## 15. Glossary
- **FinOps:** the practice of managing cloud cost together: engineering, finance and business.
- **Tag:** a label on a resource, such as its owner.
- **Budget:** a planned amount with alerts when spending comes near it.
- **Reservation:** a lower price in return for committing to a certain resource for one or three years.
- **Savings plan:** a lower price in return for committing to an hourly spend.
- **Spot:** spare capacity at a lower price that can be taken back at short notice.
- **Rightsizing:** matching the size of a resource to what it really uses.
- **Egress:** data leaving the cloud or a region, which is often charged.
- **Unit economics:** cost per useful thing, such as cost per order.

## 16. Self-check questions and an exercise
1. Why tag?
2. When buy reservations?
3. Name two hidden costs.
**Exercise.** Estimate cost drivers for a three-tier app without prices.
**Answers.** 1) Allocation. 2) After stable usage. 3) Egress, log ingestion. Exercise: list drivers: compute hours, storage GB, requests, data out, log GB.

## 17. Further reading
- [finops.org](https://finops.org) framework; Microsoft Learn: [Cost Management documentation](https://learn.microsoft.com/azure/cost-management-billing/) (verify).

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [CI/CD and deployment strategies](07-CI-CD-and-Deployment-Strategies.md) · **Next:** [Sustainable architecture and cost data with FOCUS](09-Sustainable-Architecture-and-Cost-Data-with-FOCUS.md) · [Learning path](../LEARNING-PATH.md)
