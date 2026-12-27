# 05 Data modelling and database choice

**Step 29 of 219** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Check current pricing and limits. Azure first.

## 1. Title and learning goals
You will be able to:
- Model entities and relationships around access patterns.
- Choose between relational, document, key-value, wide-column, graph and search stores.
- Decide what is the system of record and what is derived.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Application architecture](02-Application-Architecture-and-Boundaries.md).

## 4. Why
The data model is the hardest thing to change later. A model fitted to the wrong access pattern leaves queries slow and rules unenforceable. Picking a trendy database before listing the queries is the most common cause of costly migrations.

## 5. What it is
**Plain language.** A data model says what facts you store, how they relate, and how you will ask questions about them.
**Analogy.** A filing cabinet: how you label drawers decides how fast you find things.
**Technical definition.** The *system of record* is the authoritative store for a fact. *Derived stores* (cache, search index, read model) are rebuildable copies. *Normalisation* removes duplication; *denormalisation* duplicates deliberately for read speed.

## 6. How it works
1. List the access patterns: "show events by city and date", "claim a seat", "orders by user".
2. Identify entities and invariants (a seat belongs to one event; one active hold per seat).
3. Choose the system of record per fact; give it constraints (keys, unique, check).
4. Add derived views for reads that the record store serves poorly.
5. Plan for growth: size per row, retention, partition key candidates.

![Animated diagram: 6. How it works](../images/03-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
erDiagram
    EVENT ||--o{ SEAT : has
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    SEAT ||--o| ORDER_ITEM : sold_as
    EVENT { int id PK  string name  datetime starts_at }
    SEAT { int id PK  int event_id FK  string state }
```

</details>
*Relational core: constraints enforce "a seat is sold at most once".*

### In short: graph databases
A graph database stores things (nodes) and links (edges) and is fast at questions that follow many links: "which accounts share a device with this blocked account, up to three steps away?" Use one for fraud rings, permissions, recommendations and network maps. For one or two steps, joins in SQL are enough. Options: Neo4j, Amazon Neptune, graph features in Azure SQL and Microsoft Fabric (verify), Spanner Graph.

## 7. Need and when to use it
**Relational** when you need joins, constraints and transactions (most business systems). **Document** for aggregate-shaped, variable data. **Key-value** for lookups and sessions. **Wide-column/time-series** for huge write volume. **Graph** for relationship traversals. **Search** for text and faceted queries.
**Do not** use a document store to avoid thinking about relationships you actually have, or a relational database as a queue at high scale.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| Relational (managed) | Azure SQL Database, Azure Database for PostgreSQL / MySQL | RDS, Aurora | Cloud SQL, AlloyDB, Spanner | PostgreSQL, MySQL |
| Document / multi-model | Azure Cosmos DB (NoSQL, MongoDB API), Azure DocumentDB (verify) | DynamoDB, DocumentDB | Firestore | MongoDB |
| Key-value cache | Azure Managed Redis | ElastiCache | Memorystore | Redis, Valkey |
| Wide column / time series | Cosmos DB, Azure Data Explorer | Keyspaces, Timestream | Bigtable | Cassandra, InfluxDB |
| Search | Azure AI Search | OpenSearch Service | Vertex AI Search / Elastic on GCP | Elasticsearch, OpenSearch |
| Analytics | Microsoft Fabric (Synapse for existing estates) | Redshift | BigQuery | ClickHouse, DuckDB |

**Choose Azure when** you want Azure SQL with Entra auth or Cosmos DB's global distribution; **AWS** for DynamoDB-style single-digit-ms key access at scale; **GCP** for Spanner's global SQL or BigQuery analytics.

## 9. How to use it (hands-on, Azure first)
1. Create an Azure SQL logical server and database (placeholder names; use Entra authentication, not shared passwords):
```bash
az sql server create -g rg-demo-weu -n sql-demo-weu -l westeurope \
  --enable-ad-only-auth --external-admin-principal-type User \
  --external-admin-name admin@example.com --external-admin-sid <object-id>
az sql db create -g rg-demo-weu -s sql-demo-weu -n tickets --service-objective GP_S_Gen5_2
```
2. Define constraints:
```sql
CREATE TABLE seat (
  id INT IDENTITY PRIMARY KEY,
  event_id INT NOT NULL REFERENCES event(id),
  label NVARCHAR(10) NOT NULL,
  state VARCHAR(10) NOT NULL CHECK (state IN ('AVAILABLE','HELD','SOLD')),
  CONSTRAINT uq_seat UNIQUE (event_id, label)
);
```
3. Migrations in source control (EF Core migrations, Flyway or `sqlpackage`).
4. For Cosmos DB choose the partition key from the access pattern (for example `/eventId`), not a low-cardinality field.
- AWS: RDS/Aurora via `aws rds create-db-instance`. GCP: `gcloud sql instances create`. Verify current flags.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    API --> SQL[(Azure SQL: system of record)]
    SQL -->|change feed / outbox| Q[Service Bus]
    Q --> IDX[Azure AI Search: derived]
    Q --> R[(Redis: derived cache)]
    SQL --> RPT[Reporting replica]
```

</details>
*One authoritative store, several rebuildable views.*

### Worked failure walkthrough: chosen for the wrong question
1. **What happened.** The team chose a document database, because orders are easy to store as one document. Reading an order was very fast.
2. **After half a year** finance asked: "Sales per product and month, please." The answer needs all orders of all customers.
3. **Signal.** The report ran for 40 minutes, cost more than the whole shop, and slowed down the checkout.
4. **Wrong fix.** Moving everything to another database in a panic.
5. **Right fix.** Keep the orders where they are. Copy each change into a second store that is made for reports. The report may be five minutes old.
6. **Prevent.** Before choosing, write down the ten most important **questions** to the data, including those of finance, support and the authorities. Then see which database answers them well.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Backups, geo-redundancy and tested restore of the system of record. |
| Security | Encrypt at rest, private endpoints, least-privilege roles, column masking. |
| Cost optimization | Right-size tier; serverless for spiky dev; archive cold data. |
| Operational excellence | Schema migrations automated; slow-query monitoring. |
| Performance efficiency | Model for access patterns; index accordingly. |

## 12. Security, governance and cost
- Classify personal data; mask or tokenise; apply retention rules.
- Disable public network access; use private endpoints; Entra-only auth.
- Audit access (SQL auditing to Log Analytics).
- Cost drivers: compute tier, storage, backup retention, cross-region replication, Cosmos DB request units. Check current pricing.

## 13. Common pitfalls and anti-patterns
- Choosing the database before the access patterns.
- Treating a cache or search index as the source of truth.
- Hot partition keys.
- No constraints, trusting the application alone.
- Using one giant table for everything, or one database per entity.

## 14. Solution Architect decision lens
**Trade-offs:** flexibility vs enforced integrity; read speed vs duplication; managed convenience vs portability.
**Ask:** What are the top 10 queries? What must never be inconsistent? Expected size and growth? Retention and compliance? Team's skills?
**Checklist:**
- [ ] Access patterns listed and ranked.
- [ ] System of record named per fact.
- [ ] Constraints defined in the database.
- [ ] Derived stores rebuildable.
- [ ] Backup and restore tested.

## 15. Glossary
- **System of record:** authoritative copy. **Derived data:** rebuildable copy.
- **Normalisation / denormalisation:** remove / add duplication.
- **Primary/foreign key, unique constraint.**
- **Aggregate:** data changed together as a unit.
- **Partition key:** value that decides which partition stores a row.
- **Polyglot persistence:** using several store types.

## 16. Self-check questions and an exercise
1. Why list access patterns first?
2. What makes a store the "system of record"?
3. Give one reason to denormalise.
4. Why is a low-cardinality partition key risky?

**Exercise.** Model a library loan system and pick stores for catalogue search and loans.

**Answers.** 1) The model must serve the real queries. 2) It is the only authoritative writer of the fact. 3) Avoid an expensive join on a hot read. 4) It concentrates load on few partitions. Exercise: loans in relational SQL (constraints on one active loan per copy); catalogue search in a search index fed by events.

## 17. Further reading
- Microsoft Learn: [Choose an Azure data store](https://learn.microsoft.com/azure/architecture/guide/technology-choices/data-store-overview) (Azure Architecture Center, verify URL).
- Microsoft Learn: [Azure SQL Database documentation](https://learn.microsoft.com/azure/azure-sql/database/); Cosmos DB partitioning (verify).
- Martin Kleppmann, *Designing Data-Intensive Applications* (book).

## 18. Gaps identified and filled
**Also covered:** Store-type guide, cross-cloud table, SQL example, security, pitfalls, exercises.
**Verify:** Azure DocumentDB naming; CLI flags.

---
**Previous:** [Domain-driven design and event storming](04-Domain-Driven-Design-and-Event-Storming.md) · **Next:** [Indexing and connection pooling](06-Indexing-and-Connection-Pooling.md) · [Learning path](../LEARNING-PATH.md)
