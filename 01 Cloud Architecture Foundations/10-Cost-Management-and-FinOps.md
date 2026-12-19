# 10 Cost management and FinOps

> Information reflects December 2026. **[Added]** topic. Do not rely on any price in this document: none are stated; always check current pricing.

## 1. Title and learning goals
- Explain FinOps and unit economics.
- Use budgets, tags and Cost Management.
- Apply optimisation levers.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[01 Fundamentals](01-Cloud-Fundamentals-and-Shared-Responsibility.md).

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

![Animated diagram: 6. How it works](../images/01-10-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Tag[Tag + structure] --> See[Cost Management views] --> Opt[Optimise levers] --> Gov[Budgets + policy] --> Tag
```

</details>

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
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-10-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Sub1[Sub prod] & Sub2[Sub dev] --> CM[Cost Management] --> Export[Export to storage] --> BI[Dashboard: cost per order]
```

</details>
Dev environments auto-shut down outside working hours.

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
FinOps; tag; budget; reservation; savings plan; spot; rightsizing; egress; unit economics.

## 16. Self-check questions and an exercise
1. Why tag?
2. When buy reservations?
3. Name two hidden costs.
**Exercise.** Estimate cost drivers for a three-tier app without prices.
**Answers.** 1) Allocation. 2) After stable usage. 3) Egress, log ingestion. Exercise: list drivers: compute hours, storage GB, requests, data out, log GB.

## 17. Further reading
- finops.org framework; Microsoft Learn: Cost Management documentation (verify).

## 18. Gaps identified and filled
**[Added]** Whole document.
