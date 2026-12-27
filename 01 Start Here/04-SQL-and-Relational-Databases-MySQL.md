# 04 SQL and relational databases (MySQL)

**Step 4 of 204** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 6 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Explain tables, rows, keys and relationships.
- Write queries that filter, join and summarise data.
- Use a transaction so that two related changes succeed or fail together.
- See why a query is slow, and fix it with an index.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
None. To run the examples, use any MySQL 8 server: a local install, or a container with `docker run --name shop-db -e MYSQL_ROOT_PASSWORD=<choose-one> -p 3306:3306 -d mysql:8.4`. **Later, to go deeper:** [Data modelling and database choice](../03%20System%20Design/05-Data-Modelling-and-Database-Choice.md) (step 28).

## 4. Why
The shop started with a spreadsheet of orders. Then two people edited it at the same time, one order was lost, and "Pune" was typed in four different ways. A relational database solves exactly these problems: many people can work at once, the rules are enforced, and any question can be asked later, even one nobody planned for.

SQL is about fifty years old and still the most useful data language an architect can know. It works, with small differences, in MySQL, PostgreSQL, SQL Server and Azure SQL.

## 5. What it is
**Plain language.** A relational database keeps facts in tables. SQL is the language for asking questions about them and changing them.

**Analogy.** A very strict librarian. You say **what** you want, "all orders from Pune, newest first", and not how to find it. The librarian decides which shelf to visit. The librarian also refuses a book that has no author.

**Technical definition.** SQL (Structured Query Language) is *declarative*: you describe the result, and the database chooses the steps. A **primary key** identifies each row. A **foreign key** points to a row in another table. Changes happen in **transactions**.

### The shop in two tables
**customers**

| id (primary key) | name | city |
|---|---|---|
| 1 | Asha | Pune |
| 2 | Ravi | Mumbai |
| 3 | Meera | Pune |
| 4 | John | Delhi |

**orders**

| id | customer_id (foreign key) | amount | order_date |
|---|---|---|---|
| 1 | 1 | 450.00 | 2026-12-01 |
| 2 | 1 | 150.00 | 2026-12-05 |
| 3 | 2 | 1200.00 | 2026-12-05 |
| 4 | 3 | 300.00 | 2026-12-09 |

**Why two tables?** Asha has two orders. In one table, her city would be stored twice, and one day the two copies would disagree. Storing each fact once is called **normalisation**.

```sql
CREATE DATABASE shop;
USE shop;

CREATE TABLE customers (
  id    INT PRIMARY KEY AUTO_INCREMENT,
  name  VARCHAR(100) NOT NULL,
  city  VARCHAR(50)  NOT NULL
);

CREATE TABLE orders (
  id           INT PRIMARY KEY AUTO_INCREMENT,
  customer_id  INT NOT NULL,
  amount       DECIMAL(10,2) NOT NULL,     -- exact, so it is right for money
  order_date   DATE NOT NULL,
  FOREIGN KEY (customer_id) REFERENCES customers(id)
);

INSERT INTO customers (name, city) VALUES
  ('Asha','Pune'), ('Ravi','Mumbai'), ('Meera','Pune'), ('John','Delhi');
INSERT INTO orders (customer_id, amount, order_date) VALUES
  (1,450,'2026-12-01'), (1,150,'2026-12-05'), (2,1200,'2026-12-05'), (3,300,'2026-12-09');
```

**The rules work for you.** Try to add an order for customer 99, who does not exist:
```text
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails
```

## 6. How it works
### Asking questions
**Filter and sort.**
```sql
SELECT name FROM customers WHERE city = 'Pune' ORDER BY name;      -- Asha, Meera
```

**Join two tables.** An `INNER JOIN` keeps only the rows that match on both sides. A `LEFT JOIN` keeps every row from the first table.
```sql
SELECT c.name, o.amount
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
ORDER BY c.id, o.id;
```
```text
+-------+---------+
| name  | amount  |
+-------+---------+
| Asha  |  450.00 |
| Asha  |  150.00 |
| Ravi  | 1200.00 |
| Meera |  300.00 |
| John  |    NULL |
+-------+---------+
```
John has no orders. The `LEFT JOIN` shows him with `NULL`, which means "no value". An `INNER JOIN` would leave him out. **Choosing the wrong join is a common reason for a wrong report.**

**Summarise.** Which cities sold for more than 500 since 1 December?
```sql
SELECT c.city, COUNT(*) AS orders, SUM(o.amount) AS total
FROM customers c
JOIN orders o ON o.customer_id = c.id
WHERE o.order_date >= '2026-12-01'      -- filters rows, before grouping
GROUP BY c.city
HAVING SUM(o.amount) > 500              -- filters groups, after grouping
ORDER BY total DESC;
```
```text
+--------+--------+---------+
| city   | orders | total   |
+--------+--------+---------+
| Mumbai |      1 | 1200.00 |
| Pune   |      3 |  900.00 |
+--------+--------+---------+
```

**The order in which it runs** is not the order in which you write it: `FROM` and `JOIN`, then `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY`, `LIMIT`. This is why `WHERE` cannot use `SUM(...)`: the groups do not exist yet.

**Rank without losing rows.** A **CTE** (`WITH ...`) names a step. A **window function** calculates over a set of rows but keeps each row:
```sql
WITH totals AS (
  SELECT customer_id, SUM(amount) AS total FROM orders GROUP BY customer_id
)
SELECT c.name, t.total, RANK() OVER (ORDER BY t.total DESC) AS place
FROM totals t JOIN customers c ON c.id = t.customer_id;
```
```text
+-------+---------+-------+
| name  | total   | place |
+-------+---------+-------+
| Ravi  | 1200.00 |     1 |
| Asha  |  600.00 |     2 |
| Meera |  300.00 |     3 |
+-------+---------+-------+
```

### Changing two things safely
When someone buys a pen, two changes must happen: the stock goes down, and an order is added. If the server stops in between, you have lost a pen with no order. A **transaction** makes the two changes one:
```sql
CREATE TABLE stock (
  item VARCHAR(20) PRIMARY KEY,
  qty  INT NOT NULL CHECK (qty >= 0)
);
INSERT INTO stock VALUES ('book', 5), ('pen', 5);

START TRANSACTION;
UPDATE stock SET qty = qty - 1 WHERE item = 'pen' AND qty >= 1;
INSERT INTO orders (customer_id, amount, order_date) VALUES (1, 20, '2026-12-27');
COMMIT;                                 -- or ROLLBACK to undo both
```
Your code must check that the `UPDATE` changed **one** row. If it changed none, the pen was sold out: run `ROLLBACK`.

A transaction gives four promises, called **ACID**:

| Letter | Promise | In the shop |
|---|---|---|
| Atomic | All or nothing | Never a pen gone without an order |
| Consistent | Rules always hold | Stock cannot go below zero |
| Isolated | Others do not see half-done work | Two buyers cannot both take the last pen |
| Durable | After `COMMIT` it survives a crash | The order is still there after a restart |

### Inside the database
![Animated diagram: 6. How it works](../images/01-04-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Q[SQL query] --> Parse[Parser] --> Opt[Optimiser: chooses indexes] --> Exec[Executor] --> Eng[InnoDB engine + buffer pool] --> Disk[(Disk)]
```

</details>

## 7. Need and when to use it
**Use a relational database** when facts relate to each other, when rules matter, and when you do not know every question in advance. That describes most business systems, so it is a good default.

**Consider something else** for huge simple lookups by key, free-form documents, full-text search, or years of sensor readings. [Data modelling and database choice](../03%20System%20Design/05-Data-Modelling-and-Database-Choice.md) compares them.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Open source |
|---|---|---|---|---|
| Managed MySQL | Azure Database for MySQL, Flexible Server | RDS for MySQL, Aurora MySQL | Cloud SQL for MySQL | MySQL, MariaDB |
| Managed PostgreSQL | Azure Database for PostgreSQL | RDS and Aurora PostgreSQL | Cloud SQL, AlloyDB | PostgreSQL |
| SQL Server family | Azure SQL Database, SQL Managed Instance | RDS for SQL Server | Cloud SQL for SQL Server | n/a |

**Which one?** With .NET and a Microsoft team, Azure SQL Database is the natural choice. Choose MySQL or PostgreSQL when an application needs it, when you want an open-source engine, or when the team already knows it.

**Check the version.** Community support for MySQL 8.0 ended in April 2026. Start new work on 8.4, and plan the upgrade of older servers ([version policy](https://learn.microsoft.com/azure/mysql/concepts-version-policy)).

## 9. How to use it (hands-on, Azure first)
**Goal:** make a slow query fast, and prove it.

**1. Create the two tables** from section 5, then add 200,000 test orders:
```sql
SET SESSION cte_max_recursion_depth = 300000;
INSERT INTO orders (customer_id, amount, order_date)
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 200000)
SELECT 1 + i % 4, i % 900, DATE_ADD('2025-01-01', INTERVAL i % 700 DAY) FROM n;
ANALYZE TABLE orders;
```

**2. Ask for one day, and ask the database how it worked.**
```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE order_date = '2026-03-01';
```
```text
-> Filter: (orders.order_date = DATE'2026-03-01')  (actual time=1.52..48.4 rows=286)
    -> Table scan on orders  (actual time=1.44..37.4 rows=200005)
```
**Read it from the inside out.** It read all 200,005 rows to return 286. That is a *table scan*: like reading a whole book to find one word.

**3. Add an index and ask again.** An index works like the index at the back of a book.
```sql
CREATE INDEX ix_orders_date ON orders (order_date);
EXPLAIN ANALYZE SELECT * FROM orders WHERE order_date = '2026-03-01';
```
```text
-> Index lookup on orders using ix_orders_date (order_date=DATE'2026-03-01')  (actual time=0.897..1.02 rows=286)
```
About 48 ms became about 1 ms on the test computer. Your numbers will differ. The important part is that it now reads 286 rows, not 200,005.

**4. Break the index on purpose.** `WHERE MONTH(order_date) = 3` goes back to a full scan, because the index holds dates and not months. Ask for a range of dates instead.

**5. In Azure.** The same database, managed for you:
```bash
az mysql flexible-server create -g rg-shop-dev-inc -n <unique-name> -l centralindia \
  --version 8.4 --tier Burstable --sku-name Standard_B1ms \
  --admin-user shopadmin --admin-password "<from-your-password-store>" \
  --public-access <your-ip-address>
```
Verify the flags with `--help`, and delete the resource group afterwards. In a real system use private access, and sign in with Microsoft Entra ID instead of a password.

- AWS: `aws rds create-db-instance`. GCP: `gcloud sql instances create`.

## 10. Architecture patterns and a reference scenario
**Pattern: one primary for writes, copies for reads.**

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-04-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    App --> Pool[Connection pool] --> Primary[(MySQL primary)]
    Primary -->|async replication| R1[(Read replica)]
    App -->|reads| R1
```

</details>

**Reference scenario.** The shop's reports made checkout slow at noon. The team moved the reports to a read replica. Checkout became fast again, but the replica can be a few seconds behind. The manager accepted that for reports. A customer who has just paid must still read from the primary, or the new order seems to be missing.

### Worked failure walkthroughs
![Animated diagram: A deadlock, each waits for the other](../images/01-04-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A[Order A] -->|1. locks| K[(Book row)]
    B[Order B] -->|2. locks| P[(Pen row)]
    A -.->|3. waits| P
    B -.->|4. waits| K
    D[Database] -->|5. cancels one order| P
```

</details>

**1. Two buyers block each other (a deadlock).** Two orders arrive in the same second.

| Time | Order A | Order B |
|---|---|---|
| 1 | Locks the **book** row | Locks the **pen** row |
| 2 | Wants the pen row, and waits | Wants the book row, and waits |
| 3 | Neither can ever finish | |

MySQL notices this and cancels one of them:
```text
ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
```
- *Is data lost?* No. The cancelled transaction is undone completely, and the other one finishes.
- *Fix in the code:* run the cancelled transaction again, from the start.
- *Prevent:* always change rows in the same order, for example by item name. Keep transactions short, and never wait for a payment page inside one.

**2. "The site is slow since Monday."**
- *Signal:* the processor is at 100 percent, and one query is at the top of the slow query log.
- *Diagnose:* `EXPLAIN` shows a table scan. The table has grown for a year, and Monday was the day it became noticeable.
- *Fix:* add an index on the column in the `WHERE`. On a busy table, test first and choose a quiet time.
- *Prevent:* test with realistic amounts of data, not ten rows.

**3. Someone runs `DELETE FROM orders` and forgets the `WHERE`.**
- *Stop* the application, so that no new work is built on missing data.
- *Restore* to a **new** server at a point just before the mistake, then copy the missing rows back.
- *Prevent:* people use an account that can only read. The replica does not help here: it copies the delete too. **A replica is not a backup.**

## 11. Well-Architected view
| Pillar | What to decide |
|---|---|
| Reliability | A standby in another zone, automatic backups, and a **tested** restore |
| Security | Private access, least privilege, encryption |
| Cost optimization | The right size; reserved capacity for a steady load |
| Operational excellence | Slow query log, alerts, schema changes kept in Git |
| Performance efficiency | Indexes that match real queries, and a connection pool |

## 12. Security, governance and cost
**The most important rule: never build SQL by joining text.**
```python
# WRONG: a "city" of  ' OR '1'='1  returns every customer
cursor.execute("SELECT * FROM customers WHERE city = '" + city + "'")

# RIGHT: the value is sent separately and can never become a command
cursor.execute("SELECT * FROM customers WHERE city = %s", (city,))
```
The first line allows **SQL injection**, one of the oldest and most damaging attacks.

- **Use separate accounts:** the application, the administrators, and a read-only account for reports.
```sql
CREATE USER 'shop_reader'@'%' IDENTIFIED BY '<strong-password>';
GRANT SELECT ON shop.* TO 'shop_reader'@'%';
```
- **Encrypt** in transit (TLS) and at rest. Managed services do most of this for you.
- **Cost drivers:** server size, storage, a standby, replicas and backup retention. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| `SELECT *` in code | Slow, and it breaks when a column changes | Name the columns |
| One query per item in a loop ("N+1") | 1 page, 101 queries | One join |
| An index on every column | Every write gets slower | Index what you really filter and join on |
| `FLOAT` for money | Rounding errors | `DECIMAL` |
| `WHERE amount = NULL` | Never true | `WHERE amount IS NULL` |
| Backups that nobody has restored | You find out on the worst day | Practise a restore every few months |

## 14. Solution Architect decision lens
**Trade-offs.** Normalised tables keep facts right but need joins. Indexes speed up reads and slow down writes. A replica adds read capacity and a small delay.

**Ask:** How much data in three years? How many reads for each write? How much data may we lose, and for how long may we be down? Who changes the schema, and how?

**Checklist:**
- [ ] Primary and foreign keys on every table.
- [ ] Indexes that match the most frequent queries, checked with `EXPLAIN`.
- [ ] Transactions around changes that belong together, with a retry for deadlocks.
- [ ] Restore tested, and the time written down.
- [ ] Least-privilege accounts; no SQL built from text.

## 15. Glossary
- **Table, row, column:** a set of facts, one fact, and one property of it.
- **Primary key:** the column that identifies a row.
- **Foreign key:** a column that points to a row in another table.
- **Query:** a question or change written in SQL.
- **Join:** combining rows from two tables.
- **NULL:** no value; not the same as zero or empty text.
- **Index:** a sorted structure that finds rows without reading the whole table.
- **Table scan:** reading every row.
- **Transaction:** a group of changes that succeed or fail together.
- **ACID:** the four promises of a transaction; see section 6.
- **Lock:** a temporary claim on a row while it is being changed.
- **Deadlock:** two transactions, each waiting for the other.
- **Normalisation:** storing each fact once.
- **CTE (common table expression):** a named step at the start of a query.
- **Window function:** a calculation over related rows that keeps every row.
- **Replica:** a copy that follows the primary.
- **InnoDB:** the engine inside MySQL that stores data and runs transactions.

## 16. Self-check questions and an exercise
1. Which join lists customers who have never ordered?
2. What is the difference between `WHERE` and `HAVING`?
3. Why not put an index on every column?
4. You get error 1213. What should the code do?
5. Why is a replica not a backup?

**Exercise.** Write a query that shows the best customer in each city.

**Answers.** 1) `LEFT JOIN`, then `WHERE o.id IS NULL`. 2) `WHERE` filters rows before grouping; `HAVING` filters groups after. 3) Every insert, update and delete must also update each index. 4) Run the whole transaction again. 5) A mistake is copied to it within seconds. Exercise, using the four orders from section 5:
```sql
WITH ranked AS (
  SELECT c.city, c.name, SUM(o.amount) AS total,
         ROW_NUMBER() OVER (PARTITION BY c.city ORDER BY SUM(o.amount) DESC) AS place
  FROM customers c JOIN orders o ON o.customer_id = c.id
  GROUP BY c.city, c.id, c.name
)
SELECT city, name, total FROM ranked WHERE place = 1 ORDER BY city;
```
It returns Ravi for Mumbai and Asha for Pune.

## 17. Further reading
- [MySQL 8.4 Reference Manual: Tutorial](https://dev.mysql.com/doc/refman/8.4/en/tutorial.html) (MySQL).
- [Quickstart: create a flexible server with the Azure CLI](https://learn.microsoft.com/azure/mysql/flexible-server/quickstart-create-server-cli) (Microsoft Learn).
- [Use The Index, Luke](https://use-the-index-luke.com/), a free guide to indexes (verify).

## 18. Gaps identified and filled
**Also covered:** a real deadlock, SQL injection, restore after a wrong delete, and proving an index works. The SQL was run on MySQL 8.0, and the outputs are real, slightly shortened. The Azure command and the Python lines in section 12 were not run.
**Verify:** Flexible Server sizes and zone options in your region.

---
**Previous:** [Python for cloud and AI engineers](03-Python-for-Cloud-and-AI-Engineers.md) · **Next:** [Data structures and algorithms for architects](05-Data-Structures-and-Algorithms-for-Architects.md) · [Learning path](../LEARNING-PATH.md)
