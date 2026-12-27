# 01 Data platform and analytics architecture

**Step 113 of 219** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 4 h


> Information reflects December 2026. Azure first; verify product names and features, which change often.

## 1. Title and learning goals
- Explain data warehouse, data lake and lakehouse.
- Design a medallion (bronze/silver/gold) pipeline.
- Apply data governance and choose between Fabric, Databricks and existing Synapse estates.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[data services](../02%20Core%20Azure/05-Storage-and-Data-Services-Choices.md); [SQL](../01%20Start%20Here/04-SQL-and-Relational-Databases-MySQL.md).

## 4. Why
Almost every enterprise engagement includes reporting, analytics or AI data. Operational databases are the wrong place for heavy analytics.

## 5. What it is
**Plain language.** A separate, organised place where data from many systems is cleaned and combined for reports and AI.
**Technical definition.** *Data warehouse* (structured, schema-on-write), *data lake* (raw files, schema-on-read), *lakehouse* (open table formats such as Delta/Iceberg with warehouse features), *ELT* (load then transform), *medallion* layers, *data catalogue*, *lineage*, *data mesh* (domain-owned data products).

## 6. How it works
![Animated diagram: 6. How it works](../images/08-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Src[(Operational DBs, SaaS, files)] --> Ing[Ingest: Data Factory / CDC] --> B[(Bronze: raw)] --> S[(Silver: cleaned, conformed)] --> G[(Gold: business models)] --> BI[Power BI / reports]
    G --> ML[ML + AI features]
    Cat[Catalogue + lineage + access policies] -.governs.-> B & S & G
```

</details>
1. Ingest with CDC or batch.
2. Store raw immutably (bronze).
3. Clean, deduplicate, conform keys (silver).
4. Model business entities and aggregates (gold, star schema).
5. Serve to BI, APIs and ML; govern with catalogue, quality rules and access control.

### In short: Fabric, data mesh, data contracts and master data
**Full document:** [Data mesh, data contracts and master data](02-Data-Mesh-Data-Contracts-and-Master-Data.md) (step 114).

**Microsoft Fabric** is one analytics service with one storage layer, **OneLake**. Its main parts are Data Factory (move data), Lakehouse and Warehouse (store and query), Real-Time Intelligence (streams) and Power BI (reports). You buy shared **capacity**, so one heavy job can slow other users: separate critical reporting from experiments. **Mirroring** copies operational databases into OneLake without building a pipeline. Microsoft points new warehouse work to Fabric, while Synapse remains supported for existing estates.

**Data mesh** means each business domain owns and publishes its data as a product, on a shared platform with common rules. It suits large organisations with many domains. A small company should keep one central team.

**A data contract** is an agreement between the producer and the users of data:
```yaml
dataset: sales.orders
owner: orders-team
version: 2.1.0
schema:
  - { name: order_id, type: string, required: true, unique: true }
  - { name: total, type: decimal, required: true, rule: "total >= 0" }
  - { name: placed_at, type: timestamp, required: true }
freshness: "available by 06:00 every day"
breaking_changes: "new major version, 30 days notice"
```
Check it in the producer's pipeline, so that a breaking change fails there and not in a report.

**Master data management (MDM)** creates one trusted record for shared things such as customers and products. Three common styles are a *registry* (links between systems), *consolidation* (a clean copy for reporting) and a *central hub* (the place where records are changed). Start with one entity and agree who decides when two systems disagree.

## 7. Need and when to use it
Use for cross-system analytics, historical reporting, ML features. **Avoid** running heavy analytics on production OLTP, or building a platform before there are business questions.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Unified analytics platform | Microsoft Fabric (OneLake) | SageMaker Unified Studio / Glue + Athena + Redshift (verify) | BigQuery + Dataplex | Databricks, Snowflake |
| Lake storage | ADLS Gen2 / OneLake | S3 | Cloud Storage | MinIO + Iceberg |
| Warehouse | Fabric Warehouse, Synapse dedicated pools (existing estates) | Redshift | BigQuery | Snowflake |
| Orchestration/ETL | Data Factory (Fabric), Databricks Workflows | Glue, MWAA | Dataflow, Composer | Airflow, dbt |
| Catalogue/governance | Microsoft Purview | Glue Catalog, Lake Formation, DataZone | Dataplex | DataHub, OpenMetadata |

**Azure/Fabric** for Microsoft/Power BI estates; **GCP** for BigQuery-first analytics; **AWS** for S3-centred lakes; **Databricks/Snowflake** for multi-cloud data platforms. Check Fabric capacity model and current feature status before committing.

## 9. How to use it (hands-on, Azure first)
1. Create a Fabric workspace and a lakehouse (or ADLS Gen2 with containers `bronze`, `silver`, `gold`).
2. Ingest a sample CSV with a pipeline (copy activity) into bronze as Delta/Parquet.
3. Transform with a notebook (PySpark) or SQL into silver then gold.
4. Build a Power BI report on gold.
5. Register assets in Purview; define who may read each layer (RBAC).
```sql
-- gold: daily sales fact (sketch)
SELECT order_date, store_id, SUM(amount) AS revenue FROM silver.orders GROUP BY order_date, store_id;
```

## 10. Architecture patterns and a reference scenario
Reference: retail analytics.
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    POS[(POS)] & Web[(Web events)] & ERP[(ERP)] --> Ing[Ingestion] --> Lake[(Lakehouse medallion)] --> Sem[Semantic model] --> Rep[Dashboards]
    Lake --> Feat[Feature tables] --> ML[Demand forecast]
```

</details>

### Worked failure walkthrough: two reports, two truths
1. **What happened.** In a meeting, sales showed revenue of 10.4 million. Finance showed 9.7. The next half hour was about whose number was right.
2. **Why.** Both were right. Sales counted orders, and finance counted paid orders without returns. Both called it "revenue", and both had their own copy of the data.
3. **Contain.** Write both definitions on one slide.
4. **Fix.** Define the word **once**, in one place that both reports use: *revenue = paid, minus returns, without tax*. The other number receives another name: *orders received*.
5. **Prevent.** Each important number has an owner, a sentence of definition and one source. New reports use it and do not calculate it again.

**A second failure: the silent gap.** One night a source delivered only half of its rows, and the reports looked normal. **Fix:** check after each load: is the number of rows near the usual one? If not, stop, and show the date of the last good data on the report.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Re-runnable pipelines, idempotent loads, DR for the lake. |
| Security | Column/row-level security, masking, private networking. |
| Cost Optimization | Capacity sizing, pause/scale, tier cold data (check pricing). |
| Operational Excellence | Data quality tests, lineage, monitoring. |
| Performance Efficiency | Partitioning, file sizes, caching in semantic models. |

## 12. Security, governance and cost
Classify and mask personal data; separate raw (restricted) from curated; retention and right-to-erasure design; audit access.

## 13. Common pitfalls and anti-patterns
- Data swamp: no catalogue or ownership.
- Copying data many times.
- No quality checks.
- Starting with tools instead of questions.

## 14. Solution Architect decision lens
**Trade-offs:** central platform vs domain ownership; cost vs freshness. **Stakeholder questions:** Which decisions will the data support? Who owns each dataset? How fresh must data be? **Checklist:** [ ] business questions [ ] layers [ ] quality rules [ ] governance [ ] capacity plan.

## 15. Glossary
- **Warehouse:** a database made for reports on cleaned data.
- **Lake:** cheap storage for raw data of every kind.
- **Lakehouse:** lake storage with table features of a warehouse.
- **ELT:** load the data first, then change it.
- **CDC:** reading each change from a database as it happens.
- **Medallion:** three layers of data: raw (bronze), cleaned (silver) and ready to use (gold).
- **Delta/Iceberg:** open table formats that add transactions to files in a lake.
- **Star schema:** one table of facts with tables of descriptions around it.
- **Data product:** data with an owner, a description and a promise of quality.
- **Lineage:** where data came from and what was done to it.

## 16. Self-check questions and an exercise
1. Lake vs warehouse?
2. What is CDC?
3. Why keep a bronze layer?

**Exercise.** Sketch gold tables for an e-commerce business.

**Answers.** 1) Raw flexible files vs modelled structured data; lakehouse combines. 2) Change data capture: stream row changes from a source. 3) Reprocess and audit from raw data. Exercise: fact_orders, dim_customer, dim_product, dim_date.

## 17. Further reading
- Microsoft Learn: [Fabric documentation](https://learn.microsoft.com/fabric/) (verify)
- Kimball dimensional modelling (book)

## 18. Gaps identified and filled
**Also covered:** platform architecture, beyond SQL and data science basics.

---
**Previous:** [Platform engineering and internal developer platforms](../07%20Containers%20Delivery%20and%20DevSecOps/18-Platform-Engineering-and-Internal-Developer-Platforms.md) · **Next:** [Data mesh, data contracts and master data](02-Data-Mesh-Data-Contracts-and-Master-Data.md) · [Learning path](../LEARNING-PATH.md)
