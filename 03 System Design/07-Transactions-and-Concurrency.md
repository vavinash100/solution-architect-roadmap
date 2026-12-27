# 07 Transactions and concurrency

**Step 30 of 204** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Explain ACID in plain terms and what each isolation level prevents.
- Claim a scarce resource (a seat) safely under concurrent requests.
- Choose between pessimistic locks and optimistic concurrency.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Data modelling](05-Data-Modelling-and-Database-Choice.md), [Indexing](06-Indexing-and-Connection-Pooling.md).

## 4. Why
Two buyers can click the same seat in the same millisecond. Without transactional rules, both succeed, and the business promise breaks. Application-level "check then write" code is the usual cause.

## 5. What it is
**Plain language.** A transaction groups changes so they all happen or none do, and concurrency control stops simultaneous users from corrupting each other.
**Analogy.** A bank transfer: debit and credit must both happen; two clerks must not spend the same balance.
**Technical definition.** ACID: Atomicity, Consistency, Isolation, Durability. Isolation levels (read committed, snapshot, serializable) define which anomalies (dirty read, non-repeatable read, phantom, lost update, write skew) are possible.

## 6. How it works
Three common patterns for "claim a seat":
1. **Conditional update (preferred):** `UPDATE seat SET state='HELD', held_by=@u WHERE id=@id AND state='AVAILABLE'`; if 0 rows affected, someone else won.
2. **Optimistic concurrency:** read a version, write `WHERE version=@v`; retry or fail on conflict.
3. **Pessimistic lock:** `SELECT ... WITH (UPDLOCK, ROWLOCK)` inside a short transaction.

Keep transactions short; never wait for user input or remote calls inside one.

![Animated diagram: 6. How it works](../images/03-07-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant A as Buyer A
    participant B as Buyer B
    participant DB
    A->>DB: UPDATE seat ... WHERE state='AVAILABLE'
    B->>DB: UPDATE seat ... WHERE state='AVAILABLE'
    DB-->>A: 1 row affected (won)
    DB-->>B: 0 rows affected (lost)
```

</details>
*The database decides one winner atomically.*

## 7. Need and when to use it
**Use** transactions for multi-row business rules (order + items + inventory). **Use** conditional updates for single-resource contention.
**Do not** use serializable everywhere "to be safe" (throughput suffers), or hold locks across user think time.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| ACID relational | Azure SQL, Azure Database for PostgreSQL | RDS, Aurora | Cloud SQL, AlloyDB, Spanner | PostgreSQL |
| Distributed ACID | Cosmos DB (transactions within a partition); SQL elastic transactions (limited) | DynamoDB transactions | Spanner (global) | CockroachDB, YugabyteDB |
| Optimistic concurrency | Cosmos DB `_etag`; SQL rowversion | DynamoDB conditional writes | Firestore preconditions | version column pattern |

**Choose Spanner (GCP)** when you need global strongly consistent SQL; **Azure SQL/PostgreSQL** for regional transactional systems.

## 9. How to use it (hands-on, Azure first)
1. Conditional update in SQL:
```sql
UPDATE seat SET state='HELD', held_by=@user, held_until=DATEADD(minute,10,SYSUTCDATETIME())
WHERE id=@seat AND state='AVAILABLE';
-- check @@ROWCOUNT = 1
```
2. Enable snapshot isolation for readers: `ALTER DATABASE tickets SET READ_COMMITTED_SNAPSHOT ON;` (verify impact in your workload).
3. Write a concurrency test: 200 parallel requests for one seat; assert exactly one success.
4. Expire holds with a scheduled job: `UPDATE seat SET state='AVAILABLE' WHERE state='HELD' AND held_until < SYSUTCDATETIME()`.
- AWS: DynamoDB `ConditionExpression`. GCP: Spanner read-write transactions.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-07-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[User] --> API
    API -->|1 conditional update| SQL[(Azure SQL: seat row)]
    API -->|2 create order, same transaction| SQL
    JOB[Timer job] -->|release expired holds| SQL
```

</details>
*Hold and order creation commit together; expiry returns seats.*

### Worked failure walkthrough: one ticket, two owners
1. **What happened.** Two people clicked on seat A12 in the same second. Both received a confirmation.
2. **Look at the order of events:**

| Time | Asha's request | Ravi's request |
|---|---|---|
| 1 | Reads: A12 is free | |
| 2 | | Reads: A12 is free |
| 3 | Saves: A12 belongs to Asha | |
| 4 | | Saves: A12 belongs to Ravi |

3. **Why.** Between *reading* and *saving* there is a gap. Both decided with old knowledge.
4. **Contain.** Give Ravi a better seat and an apology.
5. **Fix.** Ask and save in **one** step: `UPDATE seats SET owner = 'ravi' WHERE id = 'A12' AND owner IS NULL`. If no row was changed, the seat is gone. A unique key on the seat is a second safety net.
6. **Prevent.** A test in which 50 requests want the same seat at the same moment. Exactly one may win.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Atomic changes prevent half-finished state. |
| Security | Prevent business-logic abuse (double spend). |
| Cost optimization | Avoid over-strong isolation that forces bigger tiers. |
| Operational excellence | Monitor deadlocks and lock waits. |
| Performance efficiency | Short transactions raise throughput. |

## 12. Security, governance and cost
- Least-privilege DB roles: the app should not own schema change rights.
- Audit changes to critical tables.
- Cost: lock contention can force scale-up; fix design before buying tiers. Check current pricing.

## 13. Common pitfalls and anti-patterns
- Read-then-write without a condition.
- Long transactions spanning HTTP calls.
- Ignoring deadlock retries.
- Assuming the default isolation level prevents lost updates.
- Locking a whole table for a row-level problem.

## 14. Solution Architect decision lens
**Trade-offs:** correctness vs concurrency; optimistic (cheap, conflicts) vs pessimistic (blocking).
**Ask:** What is the hottest row? What is the conflict rate? Is cross-service atomicity required (see [Workflows, sagas and outbox](13-Workflows-Sagas-and-Outbox.md))?
**Checklist:**
- [ ] Invariants enforced in the database.
- [ ] Transactions short; retry on deadlock.
- [ ] Concurrency test exists.
- [ ] Hold expiry handled.

## 15. Glossary
- **ACID:** Atomicity, Consistency, Isolation, Durability.
- **Isolation level:** what concurrent transactions can see.
- **Lost update / write skew:** anomalies from concurrent writes.
- **Deadlock:** two transactions waiting on each other.
- **Optimistic / pessimistic concurrency:** detect conflicts at write / lock up front.
- **Rowversion / ETag:** value that changes with each update.

## 16. Self-check questions and an exercise
1. What does atomicity guarantee?
2. Why is "SELECT then UPDATE" unsafe?
3. When is optimistic concurrency a poor fit?
4. Why keep transactions short?

**Exercise.** Make "reserve the last ticket" safe, and test it.

**Answers.** 1) All changes apply or none. 2) Another transaction can change the row between the two statements. 3) High conflict rate; many retries. 4) Locks and resources are held, reducing throughput. Exercise: conditional update plus a parallel test with a thread pool asserting one winner.

## 17. Further reading
- Microsoft Learn: [SQL Server transaction locking and row versioning guide](https://learn.microsoft.com/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide) (verify).
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapter on transactions.
- Jepsen.io analyses (verify).

## 18. Gaps identified and filled
**Also covered:** Isolation anomalies, three claim patterns, SQL sample, concurrency test, hold expiry.
**Verify:** READ_COMMITTED_SNAPSHOT behaviour on Azure SQL defaults.

---
**Previous:** [Indexing and connection pooling](06-Indexing-and-Connection-Pooling.md) · **Next:** [Replication, CAP and eventual consistency](08-Replication-CAP-and-Eventual-Consistency.md) · [Learning path](../LEARNING-PATH.md)
