# 02 SQL and relational databases (MySQL)

**Step 4 of 204** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 6 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Write SELECT queries with filters, joins, grouping, subqueries, window functions and CTEs.
- Design tables with keys, indexes and normalisation.
- Understand MySQL architecture, transactions, replication and performance basics.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
None. **Later, to go deeper:** [Data modelling and database choice](../05%20System%20Design%20Concepts/07-Data-Modelling-and-Database-Choice.md) (step 28).

## 4. Why
SQL-1 covers RDBMS, databases/tables, data types, MySQL architecture, indexes, stored procedures, user privileges, performance and replication. SQL-2 covers SELECT, WHERE, ORDER BY/LIMIT, GROUP BY/HAVING, joins, UNION, subqueries, window functions and CTEs. SQL remains the architect's most-used data language.

## 5. What it is
**Plain language.** The language for asking relational databases questions and changing their data.
**Technical definition.** Declarative language over tables (rows and columns) with primary/foreign keys; ACID transactions; MySQL's InnoDB storage engine; B-tree indexes.

## 6. How it works
![Animated diagram: 6. How it works](../images/04-02-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Q[SQL query] --> Parse[Parser] --> Opt[Optimiser: chooses indexes] --> Exec[Executor] --> Eng[InnoDB engine + buffer pool] --> Disk[(Disk)]
```

</details>
Logical order of a query: FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.
```sql
SELECT d.name, COUNT(*) AS staff, AVG(e.salary) AS avg_pay
FROM employees e JOIN departments d ON d.id = e.dept_id
WHERE e.active = 1 GROUP BY d.name HAVING COUNT(*) > 5 ORDER BY staff DESC LIMIT 10;
-- window function: rank within department
SELECT name, dept_id, RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk FROM employees;
```
Joins: INNER (matches), LEFT (all left rows), RIGHT, FULL (not native in MySQL), CROSS.

## 7. Need and when to use it
Use relational databases for transactions and structured data. **Avoid** forcing wide-column or document needs into them without reason ([System Design 07](../05%20System%20Design%20Concepts/07-Data-Modelling-and-Database-Choice.md)).

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Managed MySQL | Azure Database for MySQL Flexible Server | RDS for MySQL, Aurora MySQL | Cloud SQL for MySQL | MySQL, MariaDB |
| Managed PostgreSQL | Azure Database for PostgreSQL | RDS/Aurora PostgreSQL | Cloud SQL, AlloyDB | PostgreSQL |
| SQL Server family | Azure SQL Database/Managed Instance | RDS for SQL Server | Cloud SQL for SQL Server | SQL Server |

With a Microsoft background Azure SQL is natural; choose MySQL/PostgreSQL for open-source compatibility. Check Flexible Server high-availability options before choosing.

## 9. How to use it (hands-on, Azure first)
1. Create a server: `az mysql flexible-server create -g rg-data -n <name> -l westeurope --admin-user <admin> --admin-password <from-keyvault> --tier Burstable --sku-name <sku>` (verify flags and use Entra auth where possible).
2. Connect with `mysql` client; create schema.
3. Add an index and compare plans: `EXPLAIN SELECT ...`.
4. Create a read-only user: `CREATE USER 'reader'@'%' IDENTIFIED BY '<placeholder>'; GRANT SELECT ON shop.* TO 'reader'@'%';`
5. Configure backup retention and a read replica.
- AWS: RDS. GCP: Cloud SQL.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-02-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    App --> Pool[Connection pool] --> Primary[(MySQL primary)]
    Primary -->|async replication| R1[(Read replica)]
    App -->|reads| R1
```

</details>
Scenario: banking-style ledger needs transactions; reporting uses replicas.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Zone-redundant HA, tested restores. |
| Security | Private endpoint, least privilege, TLS. |
| Cost Optimization | Right-size; reserved capacity (check pricing). |
| Operational Excellence | Slow-query log; automated backups. |
| Performance Efficiency | Indexes, pooling, query tuning. |

## 12. Security, governance and cost
Parameterised queries against SQL injection; separate users for app, admin, read-only; encryption at rest and in transit; audit logging.

## 13. Common pitfalls and anti-patterns
- `SELECT *` in production.
- Missing indexes on join/filter columns.
- N+1 queries.
- Functions on indexed columns in WHERE (prevents index use).

## 14. Solution Architect decision lens
**Trade-offs:** normalisation vs read performance; scale-up vs replicas vs sharding. **Stakeholder questions:** Consistency needs? Read/write ratio? RPO/RTO? **Checklist:** [ ] schema [ ] indexes [ ] pooling [ ] backup/HA [ ] least-privilege users.

## 15. Glossary
- Primary key; foreign key; index; join; ACID; transaction; normalisation; CTE; window function; replication; InnoDB.

## 16. Self-check questions and an exercise
1. INNER vs LEFT JOIN?
2. WHERE vs HAVING?
3. What does an index cost?

**Exercise.** Write a query for the top 3 earners per department.

**Answers.** 1) Matches only vs keeps all left rows. 2) Filters rows before grouping vs groups after. 3) Extra storage and slower writes. Exercise: `SELECT * FROM (SELECT name, dept_id, salary, ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) rn FROM employees) t WHERE rn <= 3;`

## 17. Further reading
- dev.mysql.com reference manual
- Microsoft Learn: Azure Database for MySQL (verify)

## 18. Gaps identified and filled
**Also covered:** managed-service mapping, security and HA.

---
**Previous:** [Python for cloud and AI engineers](01-Python-for-Cloud-and-AI-Engineers.md) · **Next:** [Data structures and algorithms for architects](03-Data-Structures-and-Algorithms-for-Architects.md) · [Learning path](../LEARNING-PATH.md)
