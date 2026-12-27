# 02 Data mesh, data contracts and master data

**Step 114 of 219** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 3 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Explain data mesh as a question of **responsibility**, not of technology.
- Write a data contract and check it automatically.
- Say which system owns the truth about a customer.
- Decide when a central data team is the better choice.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
Basic knowledge of databases and reports. [Data platform and analytics architecture](01-Data-Platform-and-Analytics-Architecture.md) helps.

## 4. Why
The shop has grown. Sales, warehouse and marketing each have their own systems. Every Monday the managers argue: sales counts 10,420 customers, and marketing 13,900. Then the warehouse renames a column, and three reports show zero.

Two different problems are hiding here. **Nobody promised that the data would stay as it is** (that is what a *data contract* does). And **nobody decided who is right about a customer** (that is *master data*). Data mesh is a way to organise both when one central team can no longer keep up.

## 5. What it is
**Plain language**
- **Data mesh:** each business area looks after its own data and offers it to others like a product.
- **Data contract:** a written promise about the form, the meaning and the quality of data, which a computer can check.
- **Master data management (MDM):** deciding which record about a customer, product or supplier is the right one.

**Analogy.** A market in place of one big kitchen. Each stall is responsible for its own food (*data product*), with a label that lists the contents (*contract*). The market sets common rules for hygiene and scales (*common governance*) and supplies power and water (*platform*).

**The four principles of data mesh**

| Principle | Meaning | Without it |
|---|---|---|
| The business area owns the data | The people who know it are responsible | A central team guesses |
| Data as a product | It has users, a description, quality and support | A heap of files |
| A platform for everyone | Nobody builds their own tools | Ten different solutions |
| Common rules, checked by computers | Names, protection, keys | Data that does not fit together |

## 6. How it works
![Animated diagram: Each area offers its data as a product](../images/08-02-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    S["Sales: owns orders"]
    W["Warehouse: owns stock"]
    K["Contract: meaning, quality"]
    L["Contract: meaning, quality"]
    P["Data products: found in a catalog"]
    R["Report: uses both"]
    G["Common rules: checked by computer"]
    S -->|"1. Sales says what its data means"| K
    W -->|"2. The warehouse does the same for stock"| L
    K -->|"3. Only data that keeps the promise is published"| P
    L -->|"4. Bad data stops here, not in the report"| P
    P -->|"5. Others find and use the products"| R
    G -->|"6. Names, keys and protection are the same everywhere"| P
```

</details>

*Owners stay with their data. Rules and tools are shared.*

### What is in a data contract?
| Part | Example |
|---|---|
| Name and owner | `orders`, team Sales |
| Fields with type **and meaning** | `total`: amount with tax, in euros |
| Quality | `order_id` is unique; at most 1 percent without a postcode |
| Freshness | Not older than 60 minutes |
| Changes | New fields at any time; removing takes 90 days' notice |
| Protection | `email` is personal data, for approved purposes only |

**The meaning is the most important part.** That `total` is a number, a tool can see. Whether the tax is included, only a person knows.

### Four ways to handle master data
| Style | How | When |
|---|---|---|
| Registry | Only a list of which records belong together | Quick start, little risk |
| Consolidation | Copies are merged centrally, for reports | When analysis is the goal |
| Coexistence | Merged and written back into the systems | When everyone needs the same data |
| Central | New customers are created only in the MDM system | Strict rules, high effort |

**Begin with one kind of data**, usually the customer, and with one problem that costs money.

## 7. Need and when to use it
**Data mesh fits when** there are many business areas with their own developers, and the central data team has become a queue.

**It does not fit when** the company is small, when the areas have no technical people, or when the problem is really poor quality. Mesh does not repair data; it spreads the responsibility for it.

**Data contracts are nearly always useful,** even with two teams and without any mesh. Start there.

## 8. Alternatives comparison
| Need | Azure and Microsoft | AWS | GCP | Independent |
|---|---|---|---|---|
| Catalog and data products | Microsoft Purview Unified Catalog | DataZone, SageMaker Catalog | Dataplex Universal Catalog | DataHub, OpenMetadata |
| Shared platform | Fabric, Azure Databricks with Unity Catalog | Lake Formation, Redshift | BigQuery | Snowflake |
| Contract format | A file in Git | A file in Git | A file in Git | Open Data Contract Standard |
| Checks | Purview data quality, pipelines | Glue Data Quality | Dataplex checks | Great Expectations, Soda, dbt tests |
| Master data | Partner products | Entity Resolution, partners | BigQuery entity resolution, partners | Profisee, Informatica, Reltio |

Product names change often in this area (verify).

## 9. How to use it (hands-on, Azure first)
**Goal:** a contract that stops bad data **before** it reaches the reports.
```python
contract = {
    "name": "orders", "owner": "team-sales",
    "fields": {
        "order_id": {"type": int, "required": True, "unique": True},
        "total": {"type": float, "required": True, "min": 0},      # with tax, in EUR
        "postcode": {"type": str, "required": False},
    },
}


def check(rows, contract):
    problems = []
    for name, rule in contract["fields"].items():
        values = [row.get(name) for row in rows]
        present = [v for v in values if v is not None]
        if rule["required"] and len(present) < len(rows):
            problems.append(f"{name}: missing in {len(rows) - len(present)} rows")
        if any(not isinstance(v, rule["type"]) for v in present):
            problems.append(f"{name}: wrong type")
        elif "min" in rule and any(v < rule["min"] for v in present):
            problems.append(f"{name}: below {rule['min']}")
        if rule.get("unique") and len(set(present)) < len(present):
            problems.append(f"{name}: duplicates")
    return problems


good = [{"order_id": 1, "total": 25.0}, {"order_id": 2, "total": 9.5, "postcode": "10115"}]
renamed = [{"order_id": 1, "amount": 25.0}, {"order_id": 1, "amount": 9.5}]
for label, rows in (("good", good), ("renamed", renamed)):
    result = check(rows, contract)
    print(f"{label:8}", "publish" if not result else f"STOP, tell {contract['owner']}: {result}")
```
```text
good     publish
renamed  STOP, tell team-sales: ['order_id: duplicates', 'total: missing in 2 rows']
```
**Where should the check run?** In the **producer's** build pipeline. There, the person who renames the column sees the error, before the release. A check at the consumer's side only finds the damage.

**In Azure**
1. Put the contract as a file into the producer's repository.
2. Run the check in the pipeline, and again on the data before it is published.
3. Register the data product with its owner in Purview.
4. Grant access through groups, for a purpose and with an end date.

## 10. Architecture patterns and a reference scenario
**Reference scenario.** The shop starts with three data products: *orders* (Sales), *stock* (Warehouse) and *customers* (Service). A platform team of three provides storage, templates and access. A small group with one person from each area decides common rules, for example: "a customer number is always called `customer_id`". The report on sales by region uses two products and touches no source system.

### Worked failure walkthrough: two customers become one
![Animated diagram: When is it the same customer?](../images/08-02-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A["Record A: T. Rao, 560001"]
    B["Record B: T. Rao, 560001"]
    M["Match score: how sure?"]
    L["Link: can be undone"]
    H["Person decides: doubtful"]
    O["Originals: stay unchanged"]
    A -->|"1. Same name and postcode is weak evidence"| M
    B -->|"2. It could be father and son"| M
    M -->|"3. Strong evidence creates a link"| L
    M -->|"4. A data steward looks at it"| H
    H -->|"5. Only then are the two linked"| L
    L -->|"6. The original records are kept"| O
```

</details>

*A doubtful match goes to a person. Originals are never overwritten.*

1. **What happened.** To remove duplicates, a new rule merged customers with the same name and postcode.
2. **Signal.** A customer calls: he can see somebody else's orders. Father and son have the same name and live in the same house.
3. **Why.** The rule was applied automatically, without a score and without a check by a person. And the original records had been **overwritten**.
4. **Contain.** Switch off the merged view in the customer portal. Because one person saw another's data, the privacy team checks whether it must be reported.
5. **Fix.** Restore the originals from the backup, and separate the 340 affected pairs.
6. **Prevent.** Never overwrite originals; keep a link that can be undone. Merge automatically only with strong evidence, such as the same verified email **and** date of birth. Everything in between goes to a person.

**Two mistakes, two prices.** Two records for one person cost a second catalog. One record for two people is a data protection incident. So when in doubt, **do not merge.**

## 11. Well-Architected view
| Pillar | Contribution |
|---|---|
| Reliability | Changes are announced; bad data is stopped early |
| Security | Every product has an owner who approves access |
| Cost optimization | Fewer copies, less repair work |
| Operational excellence | Automatic checks in place of Monday meetings |
| Performance efficiency | Areas do not wait for a central team |

## 12. Security, governance and cost
- **Every product has one owner,** a person and not a department.
- **Label personal data in the contract.** Then masking and deletion can follow automatically.
- **Deletion must reach every copy.** A customer number as a common key makes that possible.
- **Common rules stay few.** Five that are checked are better than fifty in a document.
- **Cost drivers:** catalog, MDM licences, duplicate storage, and people in each area. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| Buying "a data mesh" | A tool without responsibility | Start with owners |
| Renaming the central team | The same queue | Real people in the areas |
| Contracts only as a document | Nobody notices a breach | Check them in the pipeline |
| Merging everything at once | Wrong matches, no way back | One kind of data, reversible links |
| Each area invents its own customer number | Nothing fits together | A few common keys |

## 14. Solution Architect decision lens
**Trade-offs.** Speed of the areas against common order. Fewer duplicates against wrong merges.

**Ask:** Who is called when this number is wrong? How many people wait for the central data team? What does a duplicate cost, and what does a wrong merge cost?

**Checklist:**
- [ ] An owner with a name for each important data set.
- [ ] Contracts for the three most used, with meaning and not only types.
- [ ] Checks in the producer's pipeline.
- [ ] A decision about which system owns the customer.
- [ ] Merges that can be undone, and a queue for doubtful cases.

## 15. Glossary
- **Data mesh:** business areas own their data and offer it as products.
- **Data product:** data with an owner, a description, quality and support.
- **Data contract:** a checkable promise about form, meaning and quality.
- **Producer and consumer:** the side that supplies data, and the side that uses it.
- **Federated governance:** common rules, decided together and carried out in each area.
- **Master data:** the lasting core data, such as customers and products.
- **MDM (master data management):** keeping master data correct and unique.
- **Golden record:** the best merged version of a record.
- **Entity resolution (matching):** finding out which records mean the same person or thing.
- **Survivorship rule:** which source wins for which field.
- **Data steward:** a person who looks after quality and decides doubtful cases.

## 16. Self-check questions and an exercise
1. Is data mesh a product that you can buy?
2. Where should a contract be checked first?
3. Which mistake is usually worse: two records for one person, or one record for two people?
4. A company with 30 employees wants a data mesh. What do you say?

**Exercise.** Write a contract for the data product "stock" with four fields, two quality rules and a rule for changes.

**Answers.** 1) No, it is a way to share responsibility. 2) With the producer, before the release. 3) One record for two people. 4) Start with a central database and a few contracts. Exercise, one good answer: `product_id` (text, required), `warehouse` (text, required), `quantity` (whole number, not below 0, without reserved pieces), `measured_at` (time in UTC). Quality: each pair of product and warehouse only once; not older than 15 minutes. Change: new fields at any time, removing after 90 days.

## 17. Further reading
- [Data mesh principles and logical architecture](https://martinfowler.com/articles/data-mesh-principles.html) (Zhamak Dehghani, verify).
- [Open Data Contract Standard](https://bitol-io.github.io/open-data-contract-standard/) (Bitol, verify).
- [Unified data platform adoption](https://learn.microsoft.com/azure/cloud-adoption-framework/scenarios/cloud-scale-analytics/architectures/what-is-data-mesh) with governed data products (Microsoft Learn).

## 18. Gaps identified and filled
**Also covered:** a contract check in code, four styles of master data, and a wrong merge. The Python example was run.
**Verify:** product names in the comparison table.

---
**Previous:** [Data platform and analytics architecture](01-Data-Platform-and-Analytics-Architecture.md) · **Next:** [Streaming and real-time data architecture](03-Streaming-and-Real-Time-Data-Architecture.md) · [Learning path](../LEARNING-PATH.md)
