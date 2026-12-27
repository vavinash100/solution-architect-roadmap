# 08 Replication, CAP and eventual consistency

**Step 32 of 219** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Explain leader/follower replication, replication lag, and what "read your own writes" means.
- State the CAP theorem correctly and apply it to a design choice.
- Decide which reads may be stale and which must be current.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Transactions](07-Transactions-and-Concurrency.md).

## 4. Why
One database copy is a single point of failure and a read bottleneck. Copies bring a new problem: they can disagree for a moment. Teams discover replication lag when a user saves a profile, refreshes, and sees the old value.

## 5. What it is
**Plain language.** Replication keeps copies of data on several machines. Consistency describes whether all copies show the same thing at the same time.
**Analogy.** Branch offices holding copies of a ledger: updates travel by courier, so branches briefly differ.
**Technical definition.** *Synchronous* replication waits for replicas before acknowledging; *asynchronous* does not. *CAP*: during a network partition, a system must choose between consistency (every read sees the latest write or an error) and availability (every request gets a response). *Eventual consistency*: if writes stop, replicas converge.

## 6. How it works
1. Writes go to a leader; followers copy the log.
2. Reads can go to followers to scale, accepting lag.
3. Failover promotes a follower; data not yet replicated may be lost (RPO, see [Circuit breakers, resilience, DR](14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md)).
4. Partition: nodes cannot talk. You either refuse some requests (consistent) or answer with possibly stale data (available).
5. Choose per feature: seat claims need current truth; event descriptions tolerate staleness.

![Animated diagram: 6. How it works](../images/03-08-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    W[Write] --> L[(Leader)]
    L -->|log shipping, async| F1[(Follower 1)]
    L -->|log shipping, async| F2[(Follower 2)]
    R1[Read: must be current] --> L
    R2[Read: may be stale] --> F1
```

</details>
*Route reads by how stale they may be.*

### In short: PACELC, consensus, vector clocks and Bloom filters
| Idea | In one sentence | Where you meet it |
|---|---|---|
| **PACELC** | If there is a Partition choose Availability or Consistency; Else choose Latency or Consistency | It explains why strong consistency is slower even on a healthy network |
| **Consensus (Raft, Paxos)** | A majority of nodes must agree before a write counts, so one leader and one history survive failures | etcd in Kubernetes, many distributed databases |
| **Quorum** | With N copies, reading R and writing W copies overlap when R + W > N | Cassandra settings; N=3, R=2, W=2 |
| **Vector clock** | Each copy keeps a counter per node, which shows whether two changes happened in order or at the same time | Finding conflicts in multi-leader systems |
| **CRDT** | A data type whose copies can be merged in any order with the same result | Shared editing, counters |
| **Bloom filter** | A small structure that answers "definitely not here" or "maybe here" | Skipping needless disk or cache lookups |

**Why three or five nodes?** A majority of 3 is 2, so one node may fail. A majority of 4 is 3, so still only one may fail. The fourth node adds cost and no extra tolerance.

**Vector clock example.** Copy A has `{A:2, B:1}` and copy B has `{A:1, B:2}`. Neither is ahead in every position, so the changes happened at the same time and need a merge rule.

## 7. Need and when to use it
**Use replicas** for availability and read scaling. **Use consistency choices** explicitly per operation.
**Do not** read your own critical write from an async replica; do not claim "CAP says pick two" without noting partitions are the trigger.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Zone-redundant SQL | Azure SQL zone redundancy (sync) | Multi-AZ RDS / Aurora | Cloud SQL HA, AlloyDB HA | PostgreSQL streaming replication |
| Read replicas | SQL Hyperscale named/HA replicas; PostgreSQL read replicas | RDS/Aurora read replicas | Cloud SQL read replicas | same |
| Geo replication | Active geo-replication, Failover groups | Aurora Global Database | Spanner multi-region, Cloud SQL cross-region replicas | CockroachDB |
| Tunable consistency | Cosmos DB five levels (strong, bounded staleness, session, consistent prefix, eventual) | DynamoDB strongly consistent reads option | Spanner external consistency | Cassandra quorum |

**Choose Cosmos DB** when per-request consistency choice and multi-region writes matter; **Spanner** for global strong consistency; **Azure SQL failover groups** for regional DR.

## 9. How to use it (hands-on, Azure first)
1. Enable zone redundancy on an Azure SQL database (portal: Compute + storage → Zone redundant) or set `--zone-redundant true` in `az sql db create` (verify tier support).
2. Add a geo-replica or failover group (portal: Replicas, or `az sql failover-group create`; verify flags).
3. Route read-only intent: connection string `ApplicationIntent=ReadOnly` for readable secondaries.
4. Session consistency in Cosmos DB: set default consistency to Session; pass session tokens if needed.
5. Test lag: write on the primary, read on the replica in a loop; record the delay.
- AWS: Aurora Global Database. GCP: Cloud SQL cross-region replica.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-08-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Region1[Primary region]
      API1[API] --> SQL1[(SQL primary, zone-redundant)]
    end
    subgraph Region2[Secondary region]
      SQL2[(SQL secondary, async)]
    end
    SQL1 -->|async geo-replication| SQL2
    API1 -.reports.-> SQL2
```

</details>
*Seat claims hit the primary; reports and DR use the secondary.*

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Zone and region copies; tested failover. |
| Security | Replicas hold the same sensitive data; apply the same controls. |
| Cost optimization | Each replica and region adds cost; justify by RTO/RPO. |
| Operational excellence | Monitor replication lag and failover drills. |
| Performance efficiency | Offload reads; place data near users. |

## 12. Security, governance and cost
- Same encryption, private endpoint and RBAC on every replica.
- Data residency: a replica in another region may breach rules.
- Cost: compute and storage per replica plus cross-region transfer. Check current pricing.

## 13. Common pitfalls and anti-patterns
- Reading your own write from a lagging replica.
- Assuming async failover loses nothing.
- Using eventual consistency for money or inventory decisions.
- Never rehearsing failover.
- Treating CAP as a menu with three independent switches.

## 14. Solution Architect decision lens
**Trade-offs:** consistency vs latency vs availability; sync (no loss, slower) vs async (fast, possible loss).
**Ask:** Which data can be stale, and for how long? RPO and RTO? Regions allowed? Who reads replicas?
**Checklist:**
- [ ] Per-feature consistency requirement written.
- [ ] Lag monitored with an alert.
- [ ] Failover tested.
- [ ] Residency approved.

## 15. Glossary
- **Leader/follower (primary/secondary).**
- **Replication lag:** delay before a replica shows a write.
- **CAP:** consistency, availability, partition tolerance.
- **Partition (network):** nodes cannot reach each other.
- **Eventual consistency:** replicas converge when writes stop.
- **Read-your-writes:** you always see your own updates.
- **RPO / RTO:** acceptable data loss / downtime.

## 16. Self-check questions and an exercise
1. When does CAP force a choice?
2. Why can a user not see their own update?
3. Which ticketing reads tolerate stale data?
4. What does async replication risk at failover?

**Exercise.** Classify five features of a banking app by consistency need.

**Answers.** 1) During a network partition. 2) The read hit a replica that has not applied the write. 3) Event description, review counts. 4) Losing the most recent unreplicated writes. Exercise: balance and transfers strong; statement history and marketing banners eventual.

## 17. Further reading
- Microsoft Learn: [Cosmos DB consistency levels](https://learn.microsoft.com/azure/cosmos-db/consistency-levels) (verify).
- Microsoft Learn: [Azure SQL high availability](https://learn.microsoft.com/azure/azure-sql/database/high-availability-sla-local-zone-redundancy) and geo-replication (verify).
- Brewer, "CAP Twelve Years Later" (verify).

## 18. Gaps identified and filled
**Also covered:** Lag handling, read routing, cross-cloud mapping, failover test, residency concerns.
**Verify:** CLI flags, SQL tier support for zone redundancy.

---
**Previous:** [Transactions and concurrency](07-Transactions-and-Concurrency.md) · **Next:** [Sharding, partitioning, consistent hashing](09-Sharding-Partitioning-and-Consistent-Hashing.md) · [Learning path](../LEARNING-PATH.md)
