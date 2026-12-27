# 03 Business case, TCO and estimation

**Step 174 of 204** · [Stage 11: Architect practice and capstones](../LEARNING-PATH.md#stage-11-architect-practice-and-capstones) · about 3 h


> Information reflects December 2026. Not legal, financial or career advice; verify exam codes and framework versions.

## 1. Title and learning goals
- Build a total cost of ownership (TCO) comparison without inventing prices.
- Estimate effort with three-point estimates and ranges.
- Express benefits, risks and payback.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[FinOps](../02%20Core%20Azure/08-Cost-Management-and-FinOps.md).

## 4. Why
Executives approve money, not diagrams. Solution architects supply the cost and risk side of the case.

## 5. What it is
**Plain language.** Showing what a solution will cost over its life, what it will bring, and how sure we are.
**Technical definition.** *TCO*: build + run + support + licences + training + exit over 3–5 years. *NPV/ROI/payback*: financial measures. *Estimation*: analogy, bottom-up, parametric; three-point (optimistic, likely, pessimistic; PERT mean = (O + 4M + P)/6).

## 6. How it works
![Animated diagram: 6. How it works](../images/11-03-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Opt[Options A/B/C] --> Cost[Cost drivers + assumptions] --> TCO[TCO range per option]
    Opt --> Ben[Benefits + risks] --> Score[Weighted comparison]
    TCO --> Score --> Rec[Recommendation + decision request]
```

</details>
1. Define options including 'do nothing'.
2. List cost drivers (compute hours, storage, licences, people, migration, training, support, exit).
3. Get current prices from the provider calculators at estimation time: do not hard-code.
4. Estimate with ranges and confidence; list assumptions.
5. Quantify benefits (savings, revenue, risk reduction) with owners.
6. Sensitivity analysis: which assumptions change the answer?

## 7. Need and when to use it
Use for every investment decision and migration. **Avoid** false precision: single-number estimates for uncertain work.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Cost calculators | Azure Pricing Calculator, TCO tooling (verify) | AWS Pricing Calculator | Google Cloud Pricing Calculator | Spreadsheets, Infracost |
| Usage data | Azure Migrate assessment, Cost Management | Migration Evaluator | Migration Center | Discovery tools |
| Estimation methods | T-shirt sizing, PERT | same | same | Planning poker, COCOMO |

Model on one cloud first, then re-price alternatives; keep assumptions identical across options.

## 9. How to use it (hands-on, Azure first)
1. Create a spreadsheet: rows = cost drivers; columns = options; Year 1–5.
2. For each driver record: unit, quantity (with range), source of price (calculator date), owner.
3. Compute low/likely/high TCO.
4. Add one-off costs (migration, training) and risk reserve (for example a stated % of uncertain items).
5. Present a one-page summary: options, TCO range, benefits, risks, recommendation.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/11-03-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Inputs[Usage + assumptions] --> Model[Cost model] --> Range[Low / likely / high]
    Range --> Sens[Sensitivity: top 3 drivers] --> Decision
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Include resilience cost (DR, zones) explicitly. |
| Security | Include security tooling cost. |
| Cost Optimization | Cost optimisation roadmap after go-live. |
| Operational Excellence | Operating cost (people, support) counted. |
| Performance Efficiency | Capacity assumptions tied to performance targets. |

## 12. Security, governance and cost
Treat commercial data as confidential; mark pricing sources and dates.

## 13. Common pitfalls and anti-patterns
- Comparing cloud list prices with on-premises costs that omit staff and facilities.
- Ignoring migration and exit cost.
- Single-point estimates.
- Forgetting data egress and logging costs.

## 14. Solution Architect decision lens
**Trade-offs:** lowest cost vs risk vs speed. **Stakeholder questions:** What is the budget envelope? Who owns benefits? What is the decision date? **Checklist:** [ ] options incl. do-nothing [ ] ranges [ ] assumptions [ ] benefits owners [ ] sensitivity.

## 15. Glossary
- **TCO:** all costs over the whole life, not only the price.
- **NPV:** net present value: future money counted at today's value.
- **ROI:** return on investment: the gain compared with the cost.
- **Payback:** how long until the money is earned back.
- **PERT:** an estimate from the best, the likely and the worst case.
- **Sensitivity analysis:** how the result changes when one assumption changes.
- **Assumption:** something you treat as true but have not confirmed.
- **CapEx:** money spent once on things you own.
- **OpEx:** money spent regularly on running things.
- **Risk reserve:** money kept for problems.

## 16. Self-check questions and an exercise
1. Why include 'do nothing'?
2. How compute a PERT estimate?
3. Name three often-forgotten cloud costs.

**Exercise.** Estimate the effort to migrate 20 servers with O=20, M=30, P=60 days.

**Answers.** 1) Baseline for comparison. 2) (O + 4M + P)/6. 3) Data egress, log ingestion, support/operations people. Exercise: (20 + 120 + 60)/6 = 33.3 days; state range 20–60.

## 17. Further reading
- Azure Pricing Calculator (check current)
- FinOps Foundation framework

## 18. Gaps identified and filled
**Also covered:** no prices are stated by design.

---
**Previous:** [Workshops and facilitation](02-Workshops-and-Facilitation.md) · **Next:** [Microsoft licensing, agreements and commercial models](04-Microsoft-Licensing-Agreements-and-Commercial-Models.md) · [Learning path](../LEARNING-PATH.md)
