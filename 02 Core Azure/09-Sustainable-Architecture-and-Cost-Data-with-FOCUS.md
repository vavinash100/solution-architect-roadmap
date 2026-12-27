# 09 Sustainable architecture and cost data with FOCUS

**Step 20 of 218** · [Stage 2: Core Azure](../LEARNING-PATH.md#stage-2-core-azure) · about 2 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Explain where the emissions of a cloud application come from.
- Work out a simple carbon rate per order, and use it to compare designs.
- Read cost data from several providers in one format, FOCUS.
- Spot "green" claims that have no number behind them.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Cost management and FinOps](08-Cost-Management-and-FinOps.md).

## 4. Why
The shop's owner gets two questions in one week. A large customer asks, "What are the emissions of your service?" The accountant asks, "Why do the Azure bill and the AWS bill look completely different?"

Both questions need the same thing: **measure use in a clear unit, and give it a name.** And both have the same first answer: switch off what nobody needs. In software, the greenest and the cheapest server is the one that does not run.

## 5. What it is
**Plain language.** Sustainable architecture means doing the same work with less energy and less hardware. FOCUS is a common format for bills, so that you can compare them.

**Analogy.** Two buses. One drives half empty all day, and one is full. The full one is better per person, even if it uses a little more fuel. **What counts is the use per passenger**, or here, per order.

**Three sources of emissions**

| Source | Meaning | What an architect can do |
|---|---|---|
| Energy | How much power the software uses | Less work, better use of machines |
| Carbon intensity | How clean the electricity is at this place and time | Choose the region and the hour |
| Hardware | Making the servers also costs energy | Use fewer, and use them longer |

**The rate.** The *Software Carbon Intensity* (SCI) puts these together: `((energy × carbon intensity) + hardware share) per unit`. The unit is yours, for example 1,000 orders. It is a **rate**, so it can fall while the shop grows.

**FOCUS** (FinOps Open Cost and Usage Specification) gives the columns of a bill the same names and meanings for every provider: what was used, where, and what it cost.

## 6. How it works
![Animated diagram: Where the emissions come from](../images/02-09-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    E["Energy: how much work"]
    I["Electricity: how clean, when"]
    H["Hardware: making the servers"]
    R["Carbon rate: per 1,000 orders"]
    D["Design choice: compare two ideas"]
    T["Trend: better than last year?"]
    E -->|"1. Delete, resize, share and cache"| R
    I -->|"2. Choose the hour or the region, if you may"| R
    H -->|"3. Use fewer machines for longer"| R
    R -->|"4. One number compares two designs"| D
    R -->|"5. The rate can fall while the business grows"| T
```

</details>

*Three sources go into one rate per unit of work.*

### Six habits, usually the most effective first
1. **Delete.** Test systems at night, old copies, unused disks.
2. **Match the size.** A machine that is 10 percent busy still uses a large part of its energy.
3. **Share.** Managed and serverless services often use hardware better than your own half-empty servers.
4. **Do less.** Cache, compress, load data only when it is needed, keep less.
5. **Move the work.** Run flexible jobs in a cleaner region or at a cleaner hour.
6. **Choose the hardware.** Arm processors often do the same work with less energy. Measure it with your own software.

Habits 1 to 4 also save money, so start there. Nobody will argue.

### One question, three bills
| Question | Azure's own format | AWS's own format | FOCUS |
|---|---|---|---|
| What did it cost us in the end? | `costInBillingCurrency` | `lineItem/UnblendedCost` and others | `EffectiveCost` |
| Which kind of service? | `meterCategory` | `product/ProductName` | `ServiceCategory` |
| Which provider? | (only Azure) | (only AWS) | The same column for all |

Column names change between versions, so verify them against the version that you export.

## 7. Need and when to use it
**Use the carbon rate** to compare two designs, to follow a trend, or when a customer or a law asks for numbers.

**Do not use it** to compare yourself with another company: the unit and the limits are rarely the same. Do not move personal data to a "greener" country without checking the law.

**Use FOCUS when** you have two or more providers, or a tool that should not depend on one. With one small Azure subscription, *Cost analysis* in the portal is enough.

## 8. Alternatives comparison
| Need | Azure | AWS | GCP | Open |
|---|---|---|---|---|
| Emissions report | Carbon optimization in the portal | Customer Carbon Footprint Tool | Carbon Footprint | Cloud Carbon Footprint |
| Bill in FOCUS format | Cost Management exports | Data Exports | BigQuery export (verify) | FOCUS converters |
| Advice to reduce | Azure Advisor | Compute Optimizer | Active Assist | n/a |
| Carbon by place and hour | n/a | n/a | Region data published | Electricity Maps, WattTime |

**Status, checked December 2026.** FOCUS 1.4 was ratified in June 2026 and 1.5 in December 2026. Providers follow at their own speed, so your export may use an older version.

## 9. How to use it (hands-on, Azure first)
**Goal:** decide between three designs with one number. The figures are invented; use your own measurements.

```python
def carbon_rate(energy_kwh, grams_per_kwh, hardware_grams, orders):
    """Grams of CO2 per 1,000 orders."""
    return (energy_kwh * grams_per_kwh + hardware_grams) / orders * 1000


orders = 200_000                                        # per month
designs = {
    "today: 4 servers, all day   ": (580, 700, 60_000),
    "2 servers, scaled at peaks  ": (330, 700, 32_000),
    "same, batch in cleaner hours": (330, 610, 32_000),
}
for name, (kwh, grams, hardware) in designs.items():
    print(f"{name} {carbon_rate(kwh, grams, hardware, orders):6.0f} g per 1,000 orders")
```
```text
today: 4 servers, all day      2330 g per 1,000 orders
2 servers, scaled at peaks     1315 g per 1,000 orders
same, batch in cleaner hours   1166 g per 1,000 orders
```
**Read the result.** Fewer servers bring by far the most. Moving the batch work helps a little more. If you only had the second idea, you would have spent your effort in the wrong place.

**In Azure**
1. Open *Carbon optimization* in the portal, and look at the emissions of your resource groups.
2. Look at *Advisor*: machines with low use.
3. Create an export in *Cost Management* and choose the FOCUS format.
4. Switch off test systems at night, and look at both numbers again after a month.

- AWS: Data Exports with FOCUS. GCP: Carbon Footprint export to BigQuery.

## 10. Architecture patterns and a reference scenario
![Animated diagram: Flexible work follows clean power](../images/02-09-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    J["Job: report, training"]
    Q["Can it wait?: deadline"]
    N["Run now: needed soon"]
    W["Wait: for a cleaner hour"]
    R["Run: 10:00 to 15:00"]
    M["Measure: cost and carbon"]
    J -->|"1. Each job says when it must be finished"| Q
    Q -->|"2. Urgent work starts at once"| N
    Q -->|"3. Flexible work is held back"| W
    W -->|"4. It starts in the cleaner hours, or at its deadline"| R
    N -->|"5. Both paths are measured"| M
    R -->|"6. Compare the effect after a month"| M
```

</details>

*Only jobs that can wait are moved. Customers never wait.*

**Reference scenario.** The shop runs a nightly report and a weekly training of its recommendation model. Neither has to run at a fixed hour. A small scheduler starts them between 10:00 and 15:00, when there is more solar power in the grid, **unless** the result is needed earlier. The customer pages are not touched: nobody should wait for the sun.

### Worked failure walkthrough: green on the slide only
1. **What happened.** The company announced "our cloud is carbon neutral", because the provider buys renewable energy. The number of servers had doubled in the same year.
2. **Signal.** A customer asked for the emissions per order for the last two years. Nobody had them.
3. **Why this is a problem.** The provider's contracts do not change how much **you** use. And environmental claims without proof can break consumer law in some countries.
4. **Contain.** Take the sentence off the website.
5. **Fix.** Publish the rate per 1,000 orders, how it is calculated, what is not included, and the trend.
6. **Prevent.** One owner, one number, once a quarter, next to the cost per order.

**A second failure: cheaper until the first fault.** To save energy, a team turned off the second copy of the checkout. The next failure cost far more than the electricity had saved. **Rule:** save on waste, never on the safety that you need.

## 11. Well-Architected view
| Pillar | Connection |
|---|---|
| Reliability | Redundancy costs energy. Decide it by risk and not by habit |
| Security | Old, forgotten systems waste power and are a danger |
| Cost optimization | The same first four habits |
| Operational excellence | What is measured each month gets better |
| Performance efficiency | Faster code is often greener code |

AWS has sustainability as its own sixth pillar. Azure treats it as guidance for workloads.

## 12. Security, governance and cost
- **Give each number an owner and a method.** A figure without a method will not survive an audit.
- **Data stays where the law requires it,** even if another region is cleaner.
- **Bills contain sensitive facts:** project names, sizes, contracts. Limit who can read the exports.
- **Cost drivers:** storage of the exports and the reporting tool. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| Only totals | Growth looks like failure | A rate per order |
| Starting with the region | Much work for a small effect | Delete and resize first |
| Mixing currencies and discounts by hand | Two reports, two truths | FOCUS columns |
| Comparing with other companies | Different units and limits | Compare with your own last year |
| Claims without a method | Loss of trust | Say what is included |

## 14. Solution Architect decision lens
**Trade-offs.** Less energy against more reserve. A cleaner region against longer distances and data law.

**Ask:** What is our unit? What runs while nobody uses it? Which jobs can wait six hours? Who needs this number, and for what?

**Checklist:**
- [ ] A unit chosen, with cost and carbon per unit.
- [ ] Test systems off at night.
- [ ] Machines with low use reviewed.
- [ ] Flexible jobs marked as flexible.
- [ ] Method and limits of the number written down.

## 15. Glossary
- **Carbon intensity:** grams of CO2 for one kilowatt hour of electricity.
- **SCI (Software Carbon Intensity):** a rate for the emissions of software per unit of work.
- **Embodied carbon:** the emissions from making the hardware.
- **Functional unit:** the thing you divide by, such as 1,000 orders.
- **Demand shifting:** moving work to another time or place.
- **FOCUS:** a common format for cost and usage data.
- **Effective cost:** the cost after discounts and commitments are spread over time.
- **Greenwashing:** claims of being green that are not supported.
- **Rightsizing:** matching the size of a resource to its real use.

## 16. Self-check questions and an exercise
1. Why is a rate more useful than a total?
2. Which habit usually brings the most?
3. The provider uses renewable energy. Is your software automatically efficient?
4. When is FOCUS not worth the effort?

**Exercise.** A test system with three servers runs all day, all week. It is used from 9 to 18, Monday to Friday. What share of the hours is wasted?

**Answers.** 1) It shows improvement even when the business grows. 2) Deleting and switching off. 3) No, the provider's energy says nothing about how much you waste. 4) With one provider and simple questions. Exercise: used 9 × 5 = 45 of 168 hours. About **73 percent** is wasted.

## 17. Further reading
- [Software Carbon Intensity specification](https://sci.greensoftware.foundation/) (Green Software Foundation, verify).
- [What is FOCUS?](https://learn.microsoft.com/cloud-computing/finops/focus/what-is-focus) (Microsoft Learn) and the [FOCUS specification](https://focus.finops.org/) (FinOps Foundation).
- [Sustainable workloads on Azure](https://learn.microsoft.com/azure/well-architected/sustainability/) (Microsoft Learn).

## 18. Gaps identified and filled
**Also covered:** a comparison of three designs with one number, and an example of a claim without proof. The Python example was run; its inputs are invented.
**Verify:** the FOCUS version and column names in your export, and the names of the carbon reports.

---
**Previous:** [Cost management and FinOps](08-Cost-Management-and-FinOps.md) · **Next:** [Well-Architected and disaster recovery](10-Well-Architected-Framework-and-Disaster-Recovery.md) · [Learning path](../LEARNING-PATH.md)
