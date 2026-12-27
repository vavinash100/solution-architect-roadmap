# 09 Sharding, partitioning and consistent hashing

**Step 33 of 218** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Say when partitioning is needed and when it is premature.
- Choose a partition key and detect hot partitions.
- Explain how consistent hashing limits data movement when nodes change.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Data modelling](05-Data-Modelling-and-Database-Choice.md), [Replication](08-Replication-CAP-and-Eventual-Consistency.md).

## 4. Why
One database eventually hits limits of storage, write rate or memory. Splitting data across nodes raises capacity but changes how you query and transact. Naive `hash(key) % N` reshuffles almost all keys when N changes; a bad key creates one overloaded shard.

## 5. What it is
**Plain language.** Partitioning splits one large dataset into pieces, each stored on a different node.
**Analogy.** A library split into rooms by author initial; if one letter is very popular, one room is crowded.
**Technical definition.** *Sharding* is horizontal partitioning across independent databases. A *partition key* selects the shard. *Consistent hashing* maps keys and nodes onto a ring so adding or removing a node moves only about 1/N of keys. *Virtual nodes* smooth load.

## 6. How it works
1. Exhaust simpler options first: indexes, caching, read replicas, bigger tier, archiving.
2. Pick a key with high cardinality that matches the dominant access pattern (for example `eventId` or `tenantId`).
3. Keep queries within one partition; cross-partition queries and transactions are costly.
4. Rebalance with consistent hashing or a directory/range map.
5. Watch for hot keys (a single mega-event) and plan to split them (key + suffix).

![Animated diagram: 6. How it works](../images/03-09-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    K[Key] --> H[hash]
    H --> Ring((Hash ring))
    Ring --> N1[(Node A)]
    Ring --> N2[(Node B)]
    Ring --> N3[(Node C)]
    N4[(New node D)] -.takes ~1/N of keys.-> Ring
```

</details>
*Adding a node moves only the keys in its arc.*

## 7. Need and when to use it
**Use** when a single node cannot meet size or write throughput after optimisation, or for tenant isolation at scale.
**Do not** shard for read load alone (use replicas), or choose a key that will not appear in most queries.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Managed partitioned NoSQL | Cosmos DB (logical/physical partitions, autoscale) | DynamoDB | Bigtable, Firestore | Cassandra, MongoDB sharding |
| Sharded SQL | Azure SQL Elastic Database tools (shard map); Hyperscale for large single DB; Citus on Azure Database for PostgreSQL (verify) | Aurora Limitless Database (verify), Vitess | Spanner (auto-split) | Vitess, Citus, CockroachDB |
| Partitioned event log | Event Hubs partitions | Kinesis shards, MSK | Pub/Sub, Kafka | Kafka |

**Choose Hyperscale first** (Azure) when a single large SQL database suffices; **Cosmos/DynamoDB/Spanner** when partitioning is native and automatic.

## 9. How to use it (hands-on, Azure first)
1. Create a Cosmos DB container with a partition key:
```bash
az cosmosdb sql container create -g rg-demo-weu -a cosmos-demo -d tickets -n orders \
  --partition-key-path "/tenantId" --throughput 400
```
2. Insert test data and run `SELECT * FROM c WHERE c.tenantId = 'T1'` (single-partition) vs a cross-partition query; compare RU charge.
3. Monitor *Normalized RU Consumption by PartitionKeyRangeId* in Azure Monitor to find hot partitions.
4. For a hot tenant, use a hierarchical or synthetic key (`tenantId + bucket`).
- AWS: DynamoDB table with partition key and sort key. GCP: Spanner interleaved tables.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-09-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    API --> R[Router: shard map]
    R -->|tenant 1..1000| S1[(Shard 1)]
    R -->|tenant 1001..2000| S2[(Shard 2)]
    R --> Dir[(Directory: tenant → shard)]
```

</details>
*A directory lets you move a big tenant without rehashing everyone.*

### Worked failure walkthrough: ten new servers and a very long night
1. **What happened.** The data was spread over 4 servers with a simple rule: *number modulo 4*. It became too much, so a fifth server was added, and the rule became *modulo 5*.
2. **Signal.** Suddenly almost nothing was found where it was expected.
3. **Why.** Number 7 was on server 3 (7 mod 4) and is now expected on server 2 (7 mod 5). About **80 percent** of all items must move.
4. **Contain.** Go back to 4. Plan the move for real.
5. **Fix.** Use *consistent hashing* or many small fixed parts, for example 1,024 parts on 4 servers. A fifth server then takes over about 205 parts, and the rest stay where they are.
6. **Prevent.** Decide on the first day how you will grow from 4 to 5 to 50. This question is cheap today and very expensive later.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Failure of one shard affects a subset; replicate each shard. |
| Security | Tenant-per-shard isolates data; keys and access per shard. |
| Cost optimization | Avoid over-provisioning every shard for the hottest one. |
| Operational excellence | Rebalancing, backups and schema changes multiply by shard count. |
| Performance efficiency | Parallel writes; single-partition queries. |

## 12. Security, governance and cost
- Apply the same encryption and network controls to every shard.
- Document data residency per shard.
- Cost: throughput is reserved per partition in many services; hot partitions waste capacity. Check current pricing.

## 13. Common pitfalls and anti-patterns
- Sharding too early.
- `hash % N` with changing N.
- Low-cardinality or monotonically increasing keys (timestamp) creating hot partitions.
- Cross-shard joins and transactions in the hot path.
- No plan to move or split a shard.

## 14. Solution Architect decision lens
**Trade-offs:** capacity vs query flexibility and operational complexity.
**Ask:** What is the data size and growth? Which key appears in the main queries? Largest tenant versus average?
**Checklist:**
- [ ] Simpler scaling options ruled out.
- [ ] Partition key justified with access patterns.
- [ ] Hot-key plan.
- [ ] Rebalancing procedure tested.

## 15. Glossary
- **Shard / partition:** one piece of a split dataset.
- **Partition key:** value used to place a record.
- **Consistent hashing:** ring-based placement that limits movement.
- **Virtual node:** many ring positions per physical node.
- **Hot partition:** one partition receiving disproportionate load.
- **Scatter-gather:** querying all partitions and merging.

## 16. Self-check questions and an exercise
1. Why does `hash % N` cause mass movement?
2. Why is a timestamp a poor partition key?
3. What do virtual nodes fix?
4. Name three steps before sharding.

**Exercise.** Choose a partition key for a chat application.

**Answers.** 1) Changing N changes almost every key's remainder. 2) New writes all hit the latest partition. 3) Uneven load from few ring points. 4) Add indexes, cache, read replicas/bigger tier. Exercise: `conversationId` (or `userId` with bucket) so one conversation's messages stay together.

## 17. Further reading
- Microsoft Learn: [Partitioning in Azure Cosmos DB](https://learn.microsoft.com/azure/cosmos-db/partitioning-overview) (verify).
- Microsoft Learn: [Data partitioning guidance](https://learn.microsoft.com/azure/architecture/best-practices/data-partitioning), Azure Architecture Center (verify).
- Karger et al., "Consistent Hashing and Random Trees" (1997).

## 18. Gaps identified and filled
**Also covered:** Alternatives to sharding, hot-key handling, directory pattern, cloud mapping.
**Verify:** Aurora Limitless and Citus availability; CLI flags.

---
**Previous:** [Replication, CAP and eventual consistency](08-Replication-CAP-and-Eventual-Consistency.md) · **Next:** [Message queues and pub/sub](10-Message-Queues-and-Pub-Sub.md) · [Learning path](../LEARNING-PATH.md)
