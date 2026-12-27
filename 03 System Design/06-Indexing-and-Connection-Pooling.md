# 06 Indexing and connection pooling

**Step 30 of 219** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Azure first. Check current pricing and limits.

## 1. Title and learning goals
You will be able to:
- Decide which columns to index, and read a query plan to confirm.
- Explain the cost of an index on writes.
- Size a connection pool and avoid exhausting database connections.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Data modelling](05-Data-Modelling-and-Database-Choice.md), [Latency and capacity](../01%20Start%20Here/07-Latency-Throughput-and-Capacity-Budgets.md).

## 4. Why
A query without a suitable index scans every row; opening a new database connection for every request wastes time and can overwhelm the database. Both problems appear suddenly when traffic grows, and both are cheap to prevent.

## 5. What it is
**Plain language.** An index is a sorted shortcut to find rows fast; a connection pool keeps a few database connections open and reuses them.
**Analogy.** A book's index vs reading every page; a taxi rank with waiting cabs vs calling a new cab for each trip.
**Technical definition.** A *B-tree index* keeps keys ordered for equality and range lookups. A *composite index* orders by several columns. A *connection pool* limits and reuses connections per application instance.

## 6. How it works
**Indexing**
1. Start from the slow, frequent queries.
2. Put equality columns first, then range or sort columns, in a composite index.
3. A *covering* index includes all needed columns so the table need not be read.
4. Every index slows inserts/updates and uses storage; remove unused ones.
5. Verify with the query plan (seek vs scan).

**Pooling**
1. Each instance holds a pool (for example 20 connections).
2. A request borrows a connection and returns it quickly.
3. Total connections = instances × pool size, which must stay below the database limit. Autoscaling multiplies it.
4. Use a timeout while waiting for a connection; never hold connections across slow external calls.

![Animated diagram: 6. How it works](../images/03-06-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    R1[Request] --> P[Pool: 20 connections per instance]
    R2[Request] --> P
    P --> DB[(Database: max connections)]
    P -.queue/timeout.-> R3[Waiting request]
```

</details>
*The pool protects the database; waiting is bounded.*

## 7. Need and when to use it
**Index** frequent filters, joins, sort orders and uniqueness rules. **Pool** in any service that talks to a database.
**Do not** index every column, index low-selectivity flags alone, or set pool size equal to the max you can tolerate multiplied by many instances.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| Index advisor | Azure SQL automatic tuning / Query Performance Insight; PostgreSQL Query Store and index tuning (verify) | RDS Performance Insights, DevOps Guru for RDS | Cloud SQL Query Insights, Index Advisor | pg_stat_statements, pganalyze |
| External pooler | PgBouncer built into Azure Database for PostgreSQL flexible server (verify); Azure SQL uses client-side pooling | RDS Proxy | AlloyDB managed pooling, Cloud SQL managed connection pooling (verify) | PgBouncer, ProxySQL |
| Client pool | ADO.NET, HikariCP, SQLAlchemy | same | same | same |

**Choose a managed pooler when** many short-lived instances (functions, containers scaling out) connect to PostgreSQL/MySQL.

## 9. How to use it (hands-on, Azure first)
1. Find slow queries: Azure portal → SQL database → Query Performance Insight.
2. Add a composite index and check the plan:
```sql
CREATE INDEX ix_event_city_date ON event (city, starts_at) INCLUDE (name);
SET STATISTICS IO ON;
SELECT name FROM event WHERE city = N'Pune' AND starts_at >= '2027-01-01' ORDER BY starts_at;
```
3. Configure the pool in the connection string (ADO.NET): `Max Pool Size=50;Min Pool Size=5;Connection Timeout=15;`.
4. Calculate the budget: `instances_max × pool_size ≤ 0.8 × database_connection_limit`. Look up the limit for your tier; do not guess.
5. Test with Azure Load Testing while watching connection counts and waits.
- AWS: RDS Proxy; GCP: Cloud SQL connectors.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-06-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    CA[Container Apps: max 20 replicas × pool 10] --> PG[PgBouncer / managed pooler]
    PG --> DB[(PostgreSQL: limit respected)]
    DB --> QPI[Query insights → index review monthly]
```

</details>
*A pooler caps connections even when replicas surge.*

### Worked failure walkthrough: more servers, less capacity
1. **What happened.** Before a sale, the team raised the number of web servers from 5 to 40. When the sale began, the errors began too: "too many connections".
2. **Calculate.** Each server keeps up to 100 connections. 5 × 100 = 500 was fine. 40 × 100 = **4,000**, and the database allows 1,000.
3. **Contain.** Go back to 10 servers. It sounds wrong and it helps at once.
4. **Fix.** Smaller pools: 40 × 20 = 800. Each connection is needed for only a few milliseconds, so 20 are usually enough. Or put a pooler in front of the database.
5. **Look for leaks.** If the number of connections rises and never falls, some code does not give them back. In C#, use `await using`.
6. **Prevent.** Write the formula in the runbook: *servers × pool size must stay below the limit of the database*. Set the maximum of the autoscaler so that it fits.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Bounded connections avoid database exhaustion during surges. |
| Security | Pooler credentials should be least-privilege; keep private. |
| Cost optimization | Indexes cut compute; excess indexes cost storage and writes. |
| Operational excellence | Regular query review; drop unused indexes. |
| Performance efficiency | Index seeks vs scans; connection reuse. |

## 12. Security, governance and cost
- Use managed identity or Entra auth for connections; keep secrets in Key Vault.
- Restrict who can create indexes in production; use migrations.
- Cost: higher service tiers have higher connection limits; a bad query can force a bigger tier. Check current pricing.

## 13. Common pitfalls and anti-patterns
- Indexing without checking the plan.
- Functions on indexed columns (`WHERE YEAR(date)=2027`) defeat the index.
- Pool size larger than needed; connection leaks (not disposing).
- Holding a connection while calling a slow API.
- Forgetting autoscaling multiplies connections.

## 14. Solution Architect decision lens
**Trade-offs:** read speed vs write cost and storage; pool size vs database limit.
**Ask:** What are the top slow queries? Write/read ratio? Max replicas? Connection limit?
**Checklist:**
- [ ] Top queries identified; plans reviewed.
- [ ] Composite index order justified.
- [ ] Unused indexes removed periodically.
- [ ] Connection budget calculated against max scale.
- [ ] Pool timeout set; no connection held over remote calls.

## 15. Glossary
- **Index:** sorted structure for fast lookup. **Composite index:** index on several columns.
- **Covering index:** includes all columns a query needs.
- **Seek / scan:** targeted lookup / reading everything.
- **Selectivity:** how much an index narrows results.
- **Connection pool:** reusable set of open connections.
- **Pooler (PgBouncer):** proxy that multiplexes many clients onto few connections.

## 16. Self-check questions and an exercise
1. Why can an index slow down writes?
2. Why do column order and equality-first matter in a composite index?
3. 30 replicas × pool 50 against a 500-connection limit: what happens?
4. Why not hold a connection during an API call?

**Exercise.** Propose an index for "orders for user X in the last 30 days, newest first".

**Answers.** 1) Each write updates every index. 2) The index is ordered left to right; equality narrows first, then range/sort uses the order. 3) 1,500 > 500; connections are refused. 4) The connection is idle but unavailable. Exercise: `(user_id, created_at DESC)` with included columns as needed.

## 17. Further reading
- Microsoft Learn: Azure SQL performance guidance and automatic tuning (verify).
- Use The Index, Luke ([use-the-index-luke.com](https://use-the-index-luke.com)).
- PgBouncer documentation ([pgbouncer.org](https://pgbouncer.org), verify).

## 18. Gaps identified and filled
**Also covered:** Composite ordering, covering indexes, pool sizing formula, managed poolers, security and anti-patterns.
**Verify:** managed pooler availability per Azure/GCP database engine.

---
**Previous:** [Data modelling and database choice](05-Data-Modelling-and-Database-Choice.md) · **Next:** [Transactions and concurrency](07-Transactions-and-Concurrency.md) · [Learning path](../LEARNING-PATH.md)
