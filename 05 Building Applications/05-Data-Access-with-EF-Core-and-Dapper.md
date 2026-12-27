# 05 Data access in .NET: EF Core, Dapper, migrations, performance and resilience against Azure SQL

**Step 65 of 204** · [Stage 5: Building applications](../LEARNING-PATH.md#stage-5-building-applications) · about 5 h


> Information reflects December 2026. EF Core ships and is supported alongside the .NET version it targets, so the version policy in [The .NET platform for architects: runtimes, versions, project types, hosting](01-NET-Platform-Fundamentals-for-Architects.md) applies to it. Provider behaviour, package names and API details marked "verify" were not checked this round. No prices are stated.

## 1. Title and learning goals
- Explain the EF Core model: DbContext, change tracking, the unit of work, and where each costs you.
- Diagnose and prevent the performance faults that account for most slow .NET data access.
- Choose a migration strategy, handle transient faults and concurrency, and know when to drop to Dapper or raw SQL.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[ASP.NET Core application architecture](02-ASP-NET-Core-Application-Architecture.md), [SQL](../01%20Start%20Here/04-SQL-and-Relational-Databases-MySQL.md) and [Azure SQL deep dive](04-Azure-SQL-Database-and-Managed-Instance-Deep-Dive.md).

## 4. Why
Most .NET performance problems are data access problems, and most of those are a handful of repeating patterns that an architect can spot in a review. Against a cloud database the second theme is transient faults: a connection that would never drop on a local network drops regularly against a platform service, and an application without retry logic reports it as an outage.

## 5. What it is
**Librarian analogy (novice).** *EF Core* is a librarian who fetches books, remembers every one you touched, notices what you changed, and writes the changes back when you say so. That memory (*change tracking*) is useful when you are editing and pure overhead when you are only reading. *Dapper* is a hatch: you write the request yourself and get exactly what you asked for, with no memory and no help.

**The two tools.**
| | **EF Core** | **Dapper** |
|---|---|---|
| Kind | Object-relational mapper with change tracking, LINQ and migrations | Micro-ORM: maps query results to objects |
| You write | LINQ, mostly | SQL, always |
| Tracks changes | Yes | No |
| Schema management | Migrations built in | Separate tool such as DbUp or Flyway |
| Strength | Productivity for write-heavy domain work, relationships, consistency | Control and predictability for read-heavy and reporting queries |
| Weakness | Hides the generated SQL until you look; easy to write a slow query by accident | No change tracking, no identity map, you own the SQL |
They coexist well: EF Core for the transactional domain, Dapper for the handful of read paths where you want exact control. That is a normal, defensible architecture, not an admission of defeat.

**DbContext in one paragraph.** A `DbContext` is a *unit of work* plus an *identity map*. It is scoped to one request, is not thread-safe, keeps every tracked entity in memory, and writes all pending changes in one `SaveChanges` call inside a transaction. Two consequences follow: never share one across threads or requests, and never load thousands of entities into one just to read them.

**The faults that matter.**
| Fault | What it looks like | Fix |
|---|---|---|
| **N+1 queries** | One query for the list, then one per item for a related property | Project what you need, or `Include` deliberately |
| **Tracking on read-only queries** | High memory, slow materialisation on list endpoints | `AsNoTracking`, or project to a DTO which does not track |
| **Selecting whole entities for a list view** | Wide rows, unused columns, more I/O | Project with `Select` to exactly the fields the view needs |
| **Client-side evaluation** | A query silently pulls the table and filters in memory | Keep translatable expressions; modern EF Core throws rather than silently doing this, but a late `AsEnumerable` reopens the door |
| **Lazy loading in a loop** | N+1 without the obvious code | Leave lazy loading off |
| **Missing index** | Fast in development, slow with real data | Read the execution plan, not the C# |
| **Chatty transactions** | Lock held across an HTTP call | Keep the transaction around the database work only |
| **No retry on transient faults** | Random failures against a cloud database | Enable the provider's execution strategy |

## 6. How it works
**1. The unit of work.**
![Animated diagram: 6. How it works](../images/05-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant H as Request handler
    participant Ctx as DbContext, scoped to this request
    participant DB as Database
    H->>Ctx: query for an order
    Ctx->>DB: SELECT
    DB-->>Ctx: rows
    Ctx->>Ctx: materialise and start tracking the entity
    H->>Ctx: change a property in C#
    Ctx->>Ctx: change tracker records the modification
    H->>Ctx: SaveChangesAsync
    Ctx->>Ctx: detect changes across all tracked entities
    Ctx->>DB: BEGIN, UPDATE, COMMIT in one transaction
    DB-->>Ctx: rows affected
    Note over Ctx: scope ends with the request, context disposed
```

</details>
**2. N+1, the single most common fault.**
![Animated diagram: 6. How it works](../images/05-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Bad[N+1: one query becomes 101]
        B1[SELECT the 100 orders] --> B2[For each order, SELECT its customer]
        B2 --> B3[101 round trips, latency multiplied]
    end
    subgraph Good[Projected: one query]
        G1[SELECT order id, order date, customer name with a join] --> G2[One round trip, only the columns the view needs]
    end
```

</details>
```csharp
// Slow: loads whole entities, tracks them, and fetches customers one at a time
var orders = await db.Orders.Where(o => o.Status == Status.Open).ToListAsync();
foreach (var o in orders) { var name = o.Customer.Name; }   // a query per order

// Fast: one translated query, no tracking, only the needed columns
var rows = await db.Orders
    .Where(o => o.Status == Status.Open)
    .Select(o => new OrderRow(o.Id, o.PlacedOn, o.Customer.Name))
    .AsNoTracking()
    .ToListAsync();
```
**3. Choosing how to read.**
![Animated diagram: 6. How it works](../images/05-05-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    Q[A read is needed] --> A{Will the result be modified and saved?}
    A -->|yes| T[Track it: load the entity, change it, SaveChanges]
    A -->|no| B{Does the caller need the whole entity?}
    B -->|no, a view or list| P[Project with Select to a DTO: no tracking, fewest columns]
    B -->|yes, read-only| NT[AsNoTracking]
    P --> C{Is the query complex, or performance critical?}
    C -->|yes| D[Consider Dapper or a raw SQL query, and read the execution plan]
    C -->|no| Done[Keep LINQ]
```

</details>
**4. Transient faults against a cloud database.**
![Animated diagram: 6. How it works](../images/05-05-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant App
    participant ES as EF Core execution strategy
    participant SQL as Azure SQL
    App->>ES: execute the query or SaveChanges
    ES->>SQL: attempt 1
    SQL-->>ES: transient error, for example a failover or throttling
    ES->>ES: wait with exponential backoff
    ES->>SQL: attempt 2
    SQL-->>ES: success
    ES-->>App: result
    Note over ES,SQL: without this, the caller sees an exception and the request fails
```

</details>
```csharp
builder.Services.AddDbContext<AppDb>(o =>
    o.UseSqlServer(cs, sql => sql.EnableRetryOnFailure()));   // verify the current option names
```
Two caveats an architect should state out loud: with retries enabled, **you cannot start your own ambient transaction without using the execution strategy explicitly**, because a retry would replay only part of it; and a retried `SaveChanges` must be safe to repeat, which is what idempotency and concurrency tokens are for ([Idempotency and retries](../03%20System%20Design/12-Idempotency-and-Retries.md)).

**5. Concurrency.**
![Animated diagram: 6. How it works](../images/05-05-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U1[User A reads the row, version 7] --> E1[Edits]
    U2[User B reads the same row, version 7] --> E2[Edits]
    E1 --> S1[Saves: WHERE version = 7, succeeds, version becomes 8]
    E2 --> S2[Saves: WHERE version = 7, zero rows affected]
    S2 --> X[DbUpdateConcurrencyException: decide to reload, merge or tell the user]
```

</details>
Add a row-version or concurrency token to anything two users or two workers can edit. Without it, the last write silently wins and the first user's change disappears with no error anywhere.

**6. Migrations: three strategies.**
![Animated diagram: 6. How it works](../images/05-05-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    M[Schema change needed] --> Q{Who applies it?}
    Q -->|the application at start-up| A1[Simple but dangerous with multiple instances racing, and it gives the application rights to alter schema]
    Q -->|a pipeline step before deployment| A2[Recommended: a migration bundle or script runs as a separate deployment stage with its own credentials]
    Q -->|a database team from a reviewed script| A3[Generate an idempotent SQL script from the migration and hand it over]
    A2 & A3 --> E[Expand and contract for zero-downtime: add the new column, deploy code that writes both, backfill, deploy code that reads the new one, then drop the old]
```

</details>
The expand-and-contract sequence is what makes a rolling deployment safe: at every step the old and new versions of the application must both work against the current schema.

**7. Connections and pooling.** The provider pools connections per connection string, so opening a context is cheap and holding one open for a long time is not. Use `DbContext` pooling where the context has no per-instance state (verify current guidance), prefer a managed identity over a password in the connection string, keep the pool size in mind when autoscaling (instances multiply connections, and the database has a limit), and never hold a connection across an outbound HTTP call.

## 7. Need and when to use it
**Use EF Core** for transactional domain work, relationships and anything where change tracking earns its keep. **Use projection and no-tracking queries** for every read-only path, which is most of them. **Use Dapper or raw SQL** for reporting, complex joins, bulk reads and the few hot queries where you want to control the plan. **Use a bulk library or `ExecuteUpdate` and `ExecuteDelete`** for set-based operations rather than loading entities to change them (verify current API names). **Avoid** lazy loading, a shared `DbContext`, migrations applied by the application at start-up in production, and `SaveChanges` inside a loop.

**Reading a data-access design in a review.**
| Look for | Because |
|---|---|
| `AsNoTracking` or projections on list endpoints | Tracking on reads is the default performance tax |
| `Include` chains several levels deep | Cartesian explosion: rows multiply across collections |
| `SaveChanges` inside a loop | One transaction per row, and the round trips dominate |
| A transaction spanning an HTTP call | Locks held for the latency of another system |
| No concurrency token on editable entities | Silent lost updates |
| No retry strategy | Transient cloud faults surface as errors |
| Migrations in the application start-up path | Racing instances, and excessive database rights |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Object-relational mapper | EF Core | Same EF Core; or Hibernate, SQLAlchemy | Same | NHibernate, Dapper, Linq2Db, RepoDB |
| Micro-ORM and raw SQL | Dapper, ADO.NET | Same | Same | Dapper, Massive, ServiceStack.OrmLite |
| Schema migrations | EF Core migrations and migration bundles, DbUp, SQL projects (DACPAC) | Flyway, Liquibase | Same | Flyway, Liquibase, Atlas |
| Transient fault handling | EnableRetryOnFailure execution strategy; Polly for non-database calls | Same pattern with the AWS SDK retry configuration | Same | Polly, resilience4j |
| Connection security | Managed identity with Entra authentication to Azure SQL and PostgreSQL | IAM database authentication for RDS | Cloud SQL IAM database authentication | Vault dynamic credentials |
| Bulk operations | ExecuteUpdate and ExecuteDelete, SqlBulkCopy, EFCore.BulkExtensions (verify licensing) | Same patterns | Same | COPY for PostgreSQL |
| Read scale | Azure SQL read-scale replicas, Cosmos DB read regions | Aurora read replicas | Cloud SQL read replicas | Read replicas anywhere |
| Caching ahead of the database | Azure Managed Redis with IDistributedCache, HybridCache (verify) | ElastiCache | Memorystore | Redis, in-process memory cache |

**Choose EF Core** as the default in a .NET estate: the productivity is real and the performance faults above are all avoidable once the team knows them. **Choose Dapper alongside it** for the read paths that need control, rather than fighting the ORM. **Choose SQL projects or Flyway-style migrations** when a database team owns the schema and wants reviewable scripts. On AWS and GCP the same libraries work unchanged; only the connection and identity configuration differs.

## 9. How to use it (hands-on, Azure first)
1. **Make the SQL visible.** Turn on sensitive-data-free query logging in development and watch the SQL for every endpoint you own. Most teams find an N+1 within ten minutes.
2. **Measure the fix:** write a list endpoint that loads entities and walks a navigation property; record the query count and duration; rewrite it as a projection with no tracking; record both again.
3. **Cartesian explosion:** `Include` two collection navigations at once on a parent with ten children each, look at the row count returned, then split into separate queries or use split-query behaviour (verify the option name).
4. **Transient faults:** enable `EnableRetryOnFailure`, then force a failover on a test Azure SQL database and confirm the request survives. Then try an explicit transaction and observe the exception that tells you to use the execution strategy.
5. **Concurrency:** add a row-version column, open two sessions, save both, and handle the `DbUpdateConcurrencyException` three ways: reload, merge, and report to the user.
6. **Migrations in a pipeline:** generate a migration bundle or an idempotent script, run it as a separate deployment stage with a credential that has schema rights, and confirm the application's own identity does not.
7. **Expand and contract:** rename a column with zero downtime across three deployments and prove the old version still works at each step.
8. **Identity instead of a password:** connect to Azure SQL with a managed identity and remove the password from the connection string entirely.
9. **Set-based update:** change 100,000 rows with `ExecuteUpdate` and compare against loading and saving entities. Note both the duration and the memory.
10. **Pool pressure:** scale the application to ten instances and watch the database's connection count; work out the maximum pool size per instance that the database tier can support.
- AWS: the same with RDS and IAM database authentication. GCP: the same with Cloud SQL IAM authentication.

## 10. Architecture patterns and a reference scenario
**Reference scenario: transactional service with reporting.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/05-05-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    API[ASP.NET Core API] --> UC[Use case: one unit of work per request]
    UC --> Ctx[(DbContext, scoped, retry strategy on)]
    Ctx --> SQL[(Azure SQL primary, managed identity)]
    UC --> Out[Outbox table written in the same transaction]
    Out --> Pub[Publisher reads the outbox and sends to Service Bus]
    Rpt[Reporting endpoints] --> Dap[Dapper queries]
    Dap --> RO[(Read-scale replica or secondary)]
    Hot[Hot lookups] --> Cache[(Managed Redis, cache-aside with TTL)]
    Cache -.miss.-> Ctx
    Mig[Pipeline migration stage with schema credentials] --> SQL
```

</details>
Patterns: *one unit of work per request*; *projections for reads, entities for writes*; *transactional outbox so a message is never lost or sent for a rolled-back transaction* ([Workflows, sagas and outbox](../03%20System%20Design/13-Workflows-Sagas-and-Outbox.md)); *read replica for reporting*; *cache-aside for hot lookups*; *migrations as a separate deployment stage*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Enable the execution strategy for transient faults; add concurrency tokens; keep transactions short; make retried operations idempotent; test against a database failover, not only a healthy one. |
| Security | Connect with a managed identity so no password exists; give the application's identity data rights only, and schema rights to the migration stage; never log parameter values containing personal data; parameterise everything, which the ORM does by default and raw SQL does not unless you insist. |
| Cost Optimization | Inefficient queries cost database units, not just latency: a projection that halves the columns often halves the I/O charge. Cache hot reads rather than scaling the database tier. Check current pricing. |
| Operational Excellence | Log the generated SQL in non-production, keep a query-count budget per endpoint, run migrations from the pipeline with an auditable script, and review execution plans for the top queries each release. |
| Performance Efficiency | Project rather than load; no tracking on reads; batch and use set-based operations; split queries to avoid cartesian explosion; index for the real query shape; pool connections and keep them short-lived. |

## 12. Security, governance and cost
Use Entra ID authentication with a managed identity rather than a connection-string password. Separate the identity that runs migrations from the identity the application uses, so a compromised application cannot alter the schema. Parameterise all SQL, including Dapper and raw queries, to prevent injection ([OWASP Top 10:2025 and secure coding](../07%20Containers%20Delivery%20and%20DevSecOps/11-OWASP-Top-10-and-Secure-Coding.md)). Do not log SQL with parameter values in production. Apply row-level security or an explicit tenant filter for multi-tenant data, and test that the filter cannot be bypassed by a query that forgets it. Treat a backup restore as a path to production data and control it accordingly.

## 13. Common pitfalls and anti-patterns
- N+1 queries behind a navigation property.
- Tracking enabled on read-only list endpoints.
- `Include` chains producing cartesian explosions.
- A shared or singleton `DbContext`.
- `SaveChanges` inside a loop.
- An explicit transaction with retries enabled and no execution strategy, which fails confusingly.
- No concurrency token, so updates are silently lost.
- Migrations applied by the application at start-up with multiple instances racing.
- A password in the connection string when a managed identity was available.
- Tuning C# when the execution plan shows a missing index.

## 14. Solution Architect decision lens
**Trade-offs:** developer productivity against control over the generated SQL: EF Core is the right default, and the architect's job is to make the few places that need control explicit rather than letting the ORM be blamed for an unexamined query. **Stakeholder questions:** Which endpoints are read-only, and are they projecting? What is the query count per request on the hot paths? Where can two actors edit the same row? Who applies schema changes, with which credentials? Does the application survive a database failover? **Checklist:** [ ] projections and no-tracking on reads [ ] query counts measured on hot paths [ ] concurrency tokens on editable entities [ ] execution strategy enabled and transactions handled correctly [ ] migrations run from the pipeline with separate credentials [ ] expand-and-contract for schema changes [ ] managed identity instead of a password [ ] execution plans reviewed for top queries [ ] connection pool sized against the database tier and instance count.

## 15. Glossary
- **DbContext:** the class through which EF Core reads and saves data.
- **Unit of work:** a set of changes that is saved together.
- **Identity map:** one row is one object within a context.
- **Change tracking:** remembering what was changed, so that it can be saved.
- **AsNoTracking:** reading without change tracking, which is faster.
- **Projection:** reading only the columns you need, or a view made for reading.
- **Navigation property:** a property that leads to a related object.
- **Eager, lazy and explicit loading:** related data is loaded at once, at first use, or when you ask for it.
- **N+1:** one query for the list, plus one more for every item.
- **Cartesian explosion:** joins that multiply rows and return far too many.
- **Split query:** several smaller queries in place of one very wide join.
- **Client-side evaluation:** filtering in your program instead of in the database.
- **Execution strategy:** automatic retries for short database failures.
- **Transient fault:** a short failure that goes away when you try again.
- **Concurrency token and row version:** a value that shows whether a row has changed since you read it.
- **Optimistic concurrency:** do not lock; check at the end whether someone else changed the data.
- **DbUpdateConcurrencyException:** EF Core's error for "someone else changed this row".
- **Migration:** a script that changes the database structure step by step.
- **Migration bundle:** a small program that runs the migrations.
- **Idempotent script:** a script that can run twice without harm.
- **Expand and contract:** add the new structure first, move over, and remove the old one later.
- **Connection pooling:** keeping connections open so that they can be reused.
- **DbContext pooling:** reusing context objects to save time.
- **Outbox:** a table that saves messages in the same transaction as the data, to be sent afterwards.

## 16. Self-check questions and an exercise
1. What is an N+1 query and how do you see one without a profiler?
2. Why is tracking a problem on read-only endpoints?
3. What breaks if you start an explicit transaction with retries enabled, and what is the fix?
4. What happens without a concurrency token when two users edit the same row?
5. Why should migrations not run from the application at start-up in production?
6. What is expand and contract, and which deployment style needs it?
7. When would you reach for Dapper in an EF Core codebase?
8. Why does autoscaling an application sometimes exhaust the database's connections?

**Exercise.** Profile a list endpoint that returns 200 orders with customer and line-item details and takes two seconds. Identify the likely faults, rewrite the data access, and state what you would measure before and after.

**Answers.** 1) One query for the list and one per item for a related property; turn on SQL logging in development and count the statements for one request. 2) Every materialised entity is kept in memory and compared on save, costing memory and time for nothing, since the result is never modified. 3) A retry would replay only part of the transaction, so the provider refuses; wrap the work in the execution strategy's execute block. 4) The second save overwrites the first with no error, and the first user's change disappears silently. 5) Multiple instances race, the application needs schema-altering rights, and a failed migration happens during a rollout rather than in a controlled step. 6) Adding the new schema, writing to both, backfilling, switching reads, then removing the old; it is required for rolling deployments where two versions run at once. 7) For reporting and complex or hot queries where you want to control the SQL and the plan. 8) Each instance has its own connection pool, so pool size multiplied by instance count can exceed the database's limit. Exercise: likely faults are N+1 on customer, tracking enabled, whole entities loaded, and a cartesian explosion from including line items; rewrite as a projection to a DTO with no tracking and a split query for the collection; measure query count, rows returned, duration at the 95th percentile and database resource units before and after.

## 17. Further reading
- [EF Core documentation](https://learn.microsoft.com/ef/core/): querying, change tracking and performance ([learn.microsoft.com/ef/core](https://learn.microsoft.com/ef/core), verify)
- EF Core connection resiliency and retry logic ([learn.microsoft.com/ef/core/miscellaneous/connection-resiliency](https://learn.microsoft.com/ef/core/miscellaneous/connection-resiliency), verify)
- EF Core migrations in production and migration bundles (verify)
- Dapper documentation (verify)
- Azure SQL performance guidance and Query Store (verify)

## 18. Gaps identified and filled
**Also covered:** the unit-of-work model, the performance fault catalogue with fixes, the read-path decision flow, transient-fault handling with its transaction caveat, optimistic concurrency, three migration strategies with expand and contract, connection pooling under autoscale, identity-based database access, and the EF Core with Dapper pattern.

---
**Previous:** [Azure SQL: Database, Managed Instance, tiers, resilience and security](04-Azure-SQL-Database-and-Managed-Instance-Deep-Dive.md) · **Next:** [Azure Cosmos DB: partitioning, request units, consistency, change feed](06-Azure-Cosmos-DB-Deep-Dive.md) · [Learning path](../LEARNING-PATH.md)
