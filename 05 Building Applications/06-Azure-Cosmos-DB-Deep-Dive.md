# 06 Azure Cosmos DB deep dive: partitioning, request units, consistency, change feed and cost

**Step 66 of 204** · [Stage 5: Building applications](../LEARNING-PATH.md#stage-5-building-applications) · about 5 h


> Information reflects December 2026. Written from the Cosmos DB data model and consistency documentation, which is stable; request-unit charges, limits and regional features change and are marked "verify". No prices or limits are stated. Deepens the NoSQL row in [Storage and data services](../02%20Core%20Azure/05-Storage-and-Data-Services-Choices.md) and pairs with [Replication, CAP and eventual consistency](../03%20System%20Design/08-Replication-CAP-and-Eventual-Consistency.md).

## 1. Title and learning goals
- Explain Cosmos DB's structure: account, database, container, item, logical and physical partitions.
- Choose a partition key, size request units and pick a consistency level on purpose.
- Use the change feed, multi-region writes and the right throughput mode, and know when Cosmos DB is the wrong choice.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Replication, CAP and eventual consistency](../03%20System%20Design/08-Replication-CAP-and-Eventual-Consistency.md) and [Sharding and partitioning](../03%20System%20Design/09-Sharding-Partitioning-and-Consistent-Hashing.md).

## 4. Why
Cosmos DB is Azure's answer for global, low-latency, high-throughput applications, and it is the service where a single early decision, the partition key, decides whether the system scales or has to be rebuilt. It is also the service most often chosen for the wrong reason: 'we might go global one day'.

## 5. What it is
**Filing-cabinet analogy (novice).** A *container* is a bank of filing cabinets. The *partition key* is the label you file by, for example customer id. Each label gets a *logical partition* (one drawer). Azure spreads drawers across *physical partitions* (cabinets) and adds cabinets as you grow. If you file everything under one label, you get one very full drawer and the rest of the room stays empty: that is a hot partition.

**Structure.**
| Level | What it is |
|---|---|
| Account | The top-level resource: picks the API, the regions, the default consistency level and whether writes are multi-region |
| Database | A grouping, which can optionally hold shared throughput |
| Container | Where items live; the unit of scale and of throughput; holds the partition key definition and indexing policy |
| Item | A single document, row, node or key-value entry, depending on the API |
| Logical partition | All items sharing one partition key value; the scope of a transaction and of a single-partition query |
| Physical partition | The machine-level unit Azure manages; holds one or more logical partitions, replicated four times |

**APIs.** *NoSQL* (the native document API; pick this unless you have a reason not to), *MongoDB*, *Cassandra*, *Gremlin* (graph), *Table*, and *Cosmos DB for PostgreSQL* (Citus, a different, relational scale-out product that happens to share the brand). The compatibility APIs exist to move existing applications; they can lag the native API's features (verify).

**Request units (RU/s).** Cosmos DB bills and throttles by a single currency, the request unit, which blends CPU, memory and I/O. A small point read costs roughly one RU; writes, queries, indexing and consistency choices cost more. Exceed your provisioned rate and the service returns HTTP 429 with a `retry-after`, which the SDKs retry for you. Throughput modes:
| Mode | How it works | Pick it when |
|---|---|---|
| Provisioned, manual | You set RU/s | Steady, predictable load |
| Provisioned, autoscale | You set a maximum; it scales between 10 percent and that maximum | Variable load; unpredictable peaks |
| Serverless | Pay per request, no provisioning | Development, spiky low-volume workloads, small apps |

**Consistency levels.** Cosmos DB offers five, set at account level and overridable down per request. They trade staleness against latency and availability.
| Level | What a reader sees | Cost |
|---|---|---|
| **Strong** | Always the latest committed write | Highest latency; not available with multi-region writes |
| **Bounded staleness** | At most K versions or T seconds behind | Predictable lag, tunable |
| **Session** (default) | Your own writes, read-your-writes within a session token | Good balance; the usual right answer |
| **Consistent prefix** | Never out of order, but possibly behind | Cheap |
| **Eventual** | Any order, eventually correct | Cheapest, lowest latency |

## 6. How it works
**1. How a partition key spreads data.**
![Animated diagram: 6. How it works](../images/05-06-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    C[Container: orders, partition key = customerId] --> L1[Logical partition cust-001]
    C --> L2[Logical partition cust-002]
    C --> L3[Logical partition cust-003]
    C --> Ln[... thousands more]
    L1 --> P1[Physical partition 1]
    L2 --> P1
    L3 --> P2[Physical partition 2]
    Ln --> P3[Physical partition 3]
    P1 --> R[Four replicas each, managed by Azure]
```

</details>
**2. Choosing a partition key.**
![Animated diagram: 6. How it works](../images/05-06-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Candidate key] --> C1{High cardinality: many distinct values?}
    C1 -->|no| Bad[Reject: few drawers, hot partitions]
    C1 -->|yes| C2{Spreads requests evenly, no single value taking most traffic?}
    C2 -->|no| Bad
    C2 -->|yes| C3{Appears in most of your queries as a filter?}
    C3 -->|no| Warn[Usable, but queries will fan out across partitions and cost more]
    C3 -->|yes| C4{Keeps each logical partition under the size limit as data grows?}
    C4 -->|no| Syn[Use a synthetic key: combine fields, or add a suffix bucket]
    C4 -->|yes| Good[Good key]
```

</details>
Rules of thumb: prefer a value that is in the `WHERE` clause of your hottest queries, that has thousands or millions of distinct values, and whose busiest value still stays small. Synthetic keys (`tenantId_yyyyMM`, or `deviceId_0` through `deviceId_9`) fix skew. The key is immutable once the container exists: changing it means creating a new container and migrating.

**3. What a query costs.**
![Animated diagram: 6. How it works](../images/05-06-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Q[Query arrives] --> F{Does it filter on the partition key?}
    F -->|yes| SP[Single-partition query: cheap, fast, scales]
    F -->|no| CP[Cross-partition fan-out: every physical partition is asked]
    CP --> Cost[RU charge grows with partitions and data scanned]
    SP --> Idx{Indexed path?}
    Idx -->|yes| Cheap[Lowest RU]
    Idx -->|no| Scan[Scan within partition: higher RU]
```

</details>
**4. The change feed.** Every container keeps an ordered record of creates and updates per logical partition, which readers consume at their own pace.
![Animated diagram: 6. How it works](../images/05-06-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    W[Write to container] --> CF[(Change feed, ordered per logical partition)]
    CF --> P1[Azure Functions trigger: build a materialised view]
    CF --> P2[Processor: push to Event Hubs for analytics]
    CF --> P3[Processor: keep a search index in sync]
    CF --> P4[Processor: audit log]
```

</details>
It gives you event-driven integration without a separate outbox, but note: deletes do not appear by default (use a soft-delete flag with time-to-live), and ordering is guaranteed only inside a logical partition.

**5. Global distribution and write modes.**
![Animated diagram: 6. How it works](../images/05-06-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Single[Single-region writes]
        A1[Region A: read and write] --> B1[Region B: read only]
        A1 --> C1[Region C: read only]
    end
    subgraph Multi[Multi-region writes]
        A2[Region A: read and write] <--> B2[Region B: read and write]
        B2 <--> C2[Region C: read and write]
        A2 <--> C2
    end
    Multi --> Conf[Write conflicts possible: resolve by last-writer-wins on a chosen property, or a custom stored procedure]
```

</details>
Multi-region writes buy local write latency and higher availability, and they cost more, forbid Strong consistency, and oblige you to think about conflict resolution. Most systems do not need them.

**6. Picking a consistency level.**
![Animated diagram: 6. How it works](../images/05-06-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[What does the application need?] --> Q1{Must every reader everywhere see the latest write immediately?}
    Q1 -->|yes, money or safety critical| ST[Strong: single-region writes only]
    Q1 -->|no| Q2{Must users at least see their own writes?}
    Q2 -->|yes| SE[Session: the default, and usually right]
    Q2 -->|no| Q3{Is a bounded, measurable lag required for a downstream process?}
    Q3 -->|yes| BS[Bounded staleness]
    Q3 -->|no| Q4{Does order matter even if data is behind?}
    Q4 -->|yes| CPf[Consistent prefix]
    Q4 -->|no| EV[Eventual: cheapest and fastest]
```

</details>
**7. Indexing and time-to-live.** By default every property is indexed, which makes queries easy and writes more expensive. On write-heavy containers, switch to an include/exclude policy that indexes only what you query. Container or item level **time-to-live** expires old items automatically, which is the cheapest way to keep a telemetry container from growing forever.

## 7. Need and when to use it
**Use Cosmos DB** for: globally distributed applications needing single-digit-millisecond reads; very high write throughput with predictable key-based access; schema-flexible documents; session and shopping-cart state; IoT and telemetry with time-to-live; event sourcing where the change feed does the fan-out. **Avoid** it for: reporting and ad-hoc analytics (use a lakehouse or a relational store, or Cosmos DB mirrored into Fabric); complex joins and transactions across entities; small applications where Azure SQL or PostgreSQL is cheaper and more familiar; workloads whose access pattern you cannot predict yet.

**The hard truth about modelling.** Cosmos DB rewards denormalising around access patterns. Design the queries first, the documents second. If you find yourself joining three containers, the data model is fighting the database.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Global document database | Azure Cosmos DB for NoSQL | DynamoDB with global tables | Firestore, Spanner for relational semantics | MongoDB Atlas, ScyllaDB, Couchbase |
| MongoDB compatibility | Cosmos DB for MongoDB (RU and vCore models: verify) | DocumentDB | MongoDB Atlas on GCP | MongoDB Atlas, self-hosted |
| Wide-column | Cosmos DB for Cassandra | Keyspaces | Bigtable | Apache Cassandra, ScyllaDB |
| Graph | Cosmos DB for Gremlin | Neptune | Spanner Graph (verify) | Neo4j, JanusGraph |
| Key-value and table | Cosmos DB for Table, Azure Table Storage | DynamoDB | Firestore, Bigtable | Redis, etcd |
| Change data capture | Change feed, Fabric mirroring (verify) | DynamoDB Streams, Kinesis | Firestore triggers, Datastream | Debezium with Kafka |
| Analytics over operational data | Mirroring into Fabric (Synapse Link for Cosmos DB retires in March 2029: verify) | DynamoDB exports to S3, Athena | BigQuery federation | Debezium into a lakehouse |

**Choose Cosmos DB** when global distribution, elastic throughput or schema flexibility is a real requirement, not an aspiration. **Choose DynamoDB** for the same shape of workload on AWS; the partition-key thinking transfers almost exactly. **Choose Spanner** when you need relational semantics with global strong consistency and can pay for it. **Choose PostgreSQL or Azure SQL** when the data is relational, the volume is moderate and the team knows SQL: it will be cheaper and simpler, and you can add a cache for latency.

## 9. How to use it (hands-on, Azure first)
1. **Create an account** (NoSQL API, one region, session consistency) and a container with partition key `/customerId`, autoscale maximum 1000 RU/s. Placeholders: `<account-name>`.
2. **Watch the RU charge:** insert an item, then read it by id and partition key, then run a query without the partition key. Record `x-ms-request-charge` for each. This single exercise teaches most of the cost model.
3. **Create a hot partition on purpose:** write 10,000 items with the same `customerId`, then with random values, and compare throttling (429 responses) and latency.
4. **Change the indexing policy** to exclude a large unqueried property and measure the write RU difference.
5. **Time-to-live:** set container TTL to 60 seconds on a test container and confirm items disappear.
6. **Change feed:** bind an Azure Function to the change feed and write each change to a second container as a materialised view.
7. **Add a region** and set the preferred region list in the SDK; measure read latency from each.
8. **Switch consistency** from session to eventual on a read-heavy workload and compare RU charge and latency.
9. **Lock it down:** disable key-based authentication where possible, use Entra ID with the Cosmos DB data-plane RBAC roles and a managed identity, add a Private Endpoint (verify current support for each API).
- AWS: DynamoDB table with a partition key and sort key, on-demand capacity, Streams to Lambda. GCP: Firestore with collection-group queries.

## 10. Architecture patterns and a reference scenario
**Reference scenario: global retail catalogue and orders.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/05-06-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Shop[Storefront in three regions] -->|reads, preferred local region| Cat[(Catalogue container: partition key = categoryId)]
    Shop -->|writes| Ord[(Orders container: partition key = customerId)]
    Ord --> CF[(Change feed)]
    CF --> Fn[Function: update order history view]
    CF --> EH[Event Hubs: analytics stream]
    CF --> Srch[Azure AI Search index for order lookup]
    Ord -.analytical store.-> Fab[Microsoft Fabric for reporting]
    Cat -.single-region writes, session consistency.-> Note[Reads local, writes to the write region]
```

</details>
Patterns: *one container per access pattern* rather than per entity; *materialised views built from the change feed*; *synthetic partition keys* for skew; *time-to-live for telemetry*; *analytical store for reporting so OLTP RUs are not spent on reports*; *optimistic concurrency with ETags*.

### Worked failure walkthrough: plenty of capacity and still refused
1. **What happened.** The shop had bought 10,000 request units per second. In the sale, customers received error 429, although only 3,000 were in use.
2. **Why.** The partition key was the *date*. All orders of today go to **one** partition. The 10,000 units are shared equally among 10 partitions, so today's partition has only 1,000.
3. **Signal.** The chart "normalized RU consumption" shows one partition at 100 percent, and the others at nearly zero.
4. **Contain.** Raise the units for a few hours. It is expensive, and it helps only a little.
5. **Fix.** A new container with the customer id as the key, so that the load is spread. Copy the data over with the change feed, compare, and switch.
6. **Prevent.** You cannot simply change the key of an existing container. So test it **before** the launch, with the real distribution, and look at the chart per partition.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Four replicas per partition by default; add regions for availability; automatic failover; SDK retry on 429 and on regional failover; design for 429 as normal, not exceptional. |
| Security | Entra ID data-plane RBAC and managed identity instead of account keys, Private Endpoint, disable public access, customer-managed keys if required, no secrets in documents. |
| Cost Optimization | RU/s and storage drive the bill: autoscale for variable load, serverless for development, reserved capacity for steady load, time-to-live to stop storage growth, indexing policy tuning to cut write RUs. Check current pricing. |
| Operational Excellence | Monitor RU consumption per partition key range, 429 rate, latency per region, and storage per logical partition; alert on partition skew early; infrastructure as code for containers and policies. |
| Performance Efficiency | Point reads by id and partition key are the cheapest operation: design for them; avoid cross-partition queries in hot paths; keep documents small; co-locate the application in the write region. |

## 12. Security, governance and cost
Prefer Entra ID authentication with the data-plane role assignments to primary and secondary keys, and disable key-based access where the API supports it. Keys grant full account access, so if you must use one, store it in Key Vault and rotate it. Use Private Endpoints and turn off public network access. Enforce per-tenant isolation in code and consider a container or partition key per tenant; Cosmos DB has no row-level security. Classify documents and keep personal data out of partition keys, which appear in logs and metrics.

## 13. Common pitfalls and anti-patterns
- Choosing a partition key with low cardinality, or one not used in queries.
- Assuming the partition key can be changed later: it cannot.
- Running reports against the transactional container and burning RUs.
- Leaving the default indexing policy on a write-heavy container.
- Treating 429 as an error rather than normal backpressure.
- Turning on multi-region writes without a conflict-resolution decision.
- Picking Strong consistency by reflex and paying latency for it.
- Choosing Cosmos DB for relational data with joins.

## 14. Solution Architect decision lens
**Trade-offs:** latency and global reach against cost and modelling discipline: Cosmos DB gives predictable performance only if the data model matches the access patterns. **Stakeholder questions:** What are the top five queries? What is the natural partition key, and does any value get disproportionate traffic? How stale may a read be? Do we really write in more than one region? What happens at ten times the data volume? **Checklist:** [ ] access patterns listed before modelling [ ] partition key justified against cardinality, distribution, query filter and growth [ ] throughput mode chosen [ ] consistency level chosen with a reason [ ] 429 handling and retries [ ] change feed consumers designed [ ] analytics separated from OLTP [ ] identity-based access and private networking.

## 15. Glossary
- **Account:** the top level that holds your databases or storage.
- **Database:** a named collection of data.
- **Container:** the place in a Cosmos DB database that holds items, similar to a table.
- **Item:** one JSON document in Cosmos DB.
- **Logical partition:** all items with the same partition key.
- **Physical partition:** the real server storage behind a group of logical partitions.
- **Partition key:** the value that decides where an item or message is stored.
- **Synthetic key:** a key you build from several values to spread the load.
- **Hot partition:** one partition that gets most of the traffic.
- **Request unit:** the price of a Cosmos DB operation in processor, memory and disk work.
- **429 and retry-after:** "too many requests", and how long to wait.
- **Autoscale:** adding and removing capacity automatically.
- **Serverless:** you see no servers, and capacity follows demand.
- **Consistency level:** how fresh a read must be.
- **Session token:** lets a client read its own writes.
- **Change feed:** an ordered list of changes that you can listen to.
- **Time-to-live:** how long a value is kept before it expires.
- **Indexing policy:** which fields are indexed.
- **ETag and optimistic concurrency:** a version stamp that shows whether someone else changed the item.
- **Multi-region writes:** several regions accept writes.
- **Conflict resolution:** the rule for two regions changing the same item.
- **Analytical store:** a column-based copy for reports.

## 16. Self-check questions and an exercise
1. What makes a good partition key? Give four tests.
2. Why is a point read cheaper than a query with the same filter?
3. Which consistency level is the default, and what does it promise?
4. What does the change feed not tell you by default?
5. What do you give up by enabling multi-region writes?
6. How would you stop a telemetry container growing forever?
7. When is Azure SQL the better choice than Cosmos DB?

**Exercise.** Model a ride-hailing system in Cosmos DB: trips, drivers, riders and location pings. Choose containers, partition keys, consistency levels and throughput modes, and say which queries become expensive and how you would avoid them.

**Answers.** 1) High cardinality, even request distribution, present in most query filters, and keeps each logical partition small as data grows. 2) A point read goes straight to one replica of one logical partition with no query engine work; a query must plan, scan and possibly fan out. 3) Session: you read your own writes within a session token. 4) Deletes, unless you soft-delete with a flag and time-to-live. 5) Strong consistency, and you take on conflict resolution. 6) Container-level time-to-live, plus archiving to the analytical store or a lake. 7) When data is relational with joins and transactions across entities, volumes are moderate, and the team knows SQL. Exercise: trips partitioned by `tripId` for point reads and by a synthetic `riderId_yyyyMM` in a second container for history; location pings partitioned by `driverId` with a short TTL and eventual consistency; driver and rider profiles by their own ids with session consistency; expensive queries are 'all trips in a city today', so build that as a materialised view from the change feed.

## 17. Further reading
- Azure Cosmos DB documentation: partitioning, request units and consistency levels ([learn.microsoft.com/azure/cosmos-db](https://learn.microsoft.com/azure/cosmos-db), verify)
- Azure Cosmos DB change feed design patterns (learn.microsoft.com, verify)
- Azure Architecture Center: data partitioning guidance (verify)
- The original Cosmos DB consistency paper and the TLA+ specifications (verify)

## 18. Gaps identified and filled
**Also covered:** the full structure, partition-key design method, RU model and throughput modes, all five consistency levels with a decision flow, change feed patterns, multi-region writes and conflicts, indexing and TTL, security without keys, and a reference model.

---
**Previous:** [Data access: EF Core, Dapper, migrations, performance and resilience](05-Data-Access-with-EF-Core-and-Dapper.md) · **Next:** [Azure Monitor and observability](07-Azure-Monitor-and-Observability-in-Practice.md) · [Learning path](../LEARNING-PATH.md)
