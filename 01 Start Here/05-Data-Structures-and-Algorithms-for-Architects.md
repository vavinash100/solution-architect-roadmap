# 05 Data structures and algorithms for architects

**Step 5 of 204** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 5 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Say in one sentence what an array, a hash table, a queue, a heap, a tree and a graph are good at.
- Use Big-O to predict which design will survive growth.
- Recognise these ideas inside databases, caches and queues.
- Spot a slow algorithm in a design review.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Python for cloud and AI engineers](03-Python-for-Cloud-and-AI-Engineers.md).

## 4. Why
The shop has a job that matches orders with payments. With 1,000 orders it takes a moment. With 100 times more orders it does not take 100 times longer. It takes about **10,000** times longer, and it is still running when the shop opens. No bigger server fixes that. A different data structure does, in two lines of code.

You do not need to write sorting algorithms to be an architect. You need to recognise the shape of a problem, because the same shapes sit inside every service you will choose: a cache is a hash table, a database index is a tree, and a job scheduler is a heap.

## 5. What it is
**Plain language.** A **data structure** is a way to arrange things. An **algorithm** is a list of steps for working with them. Good arrangement makes the steps short.

**Analogy.** You need one phone number.

| Arrangement | How you find it |
|---|---|
| A pile of business cards | Look at every card |
| A phone book in name order | Open the middle, choose a half, repeat |
| A contact list where you tap the name | Go straight to it |

**Technical definition: Big-O.** Big-O describes how the work grows when the data grows. It ignores small details such as the speed of the computer.

| Big-O | Name | For 1,000 items | For 1,000,000 items | Example |
|---|---|---|---|---|
| O(1) | Constant | 1 step | 1 step | Look up a key in a hash table |
| O(log n) | Logarithmic | about 10 | about 20 | Find a row with an index |
| O(n) | Linear | 1,000 | 1,000,000 | Read every row |
| O(n log n) | | about 10,000 | about 20,000,000 | Sort |
| O(n²) | Quadratic | 1,000,000 | 1,000,000,000,000 | Compare everything with everything |

**Look at the last row.** It is fine in a demonstration, and impossible in production. This one row explains many systems that "worked in testing".

## 6. How it works
### The structures you will meet
| Structure | Think of | Good at | Weak at | Where you will see it |
|---|---|---|---|---|
| **Array or list** | Numbered seats | Going to item number n; reading in order | Searching; inserting in the middle | Almost everywhere |
| **Hash table** (dict, set) | A cloakroom ticket | Finding by exact key, O(1) on average | Order; "all keys between A and C" | Redis, caches, partition keys |
| **Queue** | A line at a counter | First in, first out | Reaching the middle | Service Bus, Kafka |
| **Stack** | A pile of plates | Last in, first out | Reaching the bottom | Undo, function calls |
| **Balanced tree** (B-tree) | A phone book with tabs | Finding, sorting and ranges, O(log n) | Slightly slower than a hash for one key | Database indexes |
| **Heap** | A hospital waiting room | Always giving you the most urgent item | Searching for a particular item | Schedulers, "top 10" |
| **Graph** | A map of roads | Connections: who depends on whom | Simple lists | Networks, dependencies, fraud |

### See the difference
```python
import bisect
import time


def seconds(action) -> float:
    start = time.perf_counter()
    action()
    return time.perf_counter() - start


ids = list(range(1_000_000))     # sorted
as_set = set(ids)
wanted = 999_999

print(f"list scan:     {seconds(lambda: wanted in ids) * 1000:.3f} ms")
print(f"binary search: {seconds(lambda: bisect.bisect_left(ids, wanted)) * 1000:.3f} ms")
print(f"set lookup:    {seconds(lambda: wanted in as_set) * 1000:.3f} ms")
```
```text
list scan:     10.825 ms
binary search: 0.007 ms
set lookup:    0.003 ms
```
The scan was more than a thousand times slower. Your numbers will differ; the gap will not.

![Animated diagram: Three ways to find one item in a million](../images/01-05-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Q[Find 999,999] --> L[Unsorted list: scan] -->|O of n| A[1,000,000 steps]
    Q --> S[Sorted list: halve it] -->|O of log n| B[about 20 steps]
    Q --> H[Hash table: go to the place] -->|O of 1| C[about 1 step]
```

</details>

### Three ideas that appear again and again
**1. Halve the problem (binary search).** If the data is sorted, look at the middle and throw away the half that cannot contain the answer. Twenty steps are enough for a million items, and thirty for a billion. This is why an index stays fast as a table grows.

**2. Remember what you have worked out (caching, dynamic programming).** If the same small question comes up many times, answer it once and store the answer. Dynamic programming uses this idea inside one calculation. A cache uses it across a whole system.

**3. Take the best next step (greedy).** At each step, choose what looks best now. It is fast and often good enough, but it can miss the best total answer. Example: to give 6 rupees with coins of 4, 3 and 1, greedy takes 4+1+1, and the best answer is 3+3.

### Which technique for which problem?
![Animated diagram: 6. How it works](../images/01-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    P[Problem] --> S{Pattern}
    S --> Sort[Sort + two pointers]
    S --> Hash[Hash map lookup]
    S --> Tree[Tree/graph traversal]
    S --> DP[Dynamic programming]
    S --> Gr[Greedy]
```

</details>

### The structures in a few lines of Python
```python
import heapq
from collections import deque

line = deque(["Asha", "Ravi"])                       # queue
line.append("Meera")
print("queue:", line.popleft())                      # queue: Asha

jobs = [(3, "send newsletter"), (1, "charge card"), (2, "send receipt")]
heapq.heapify(jobs)                                  # heap: smallest number first
print("heap:", heapq.heappop(jobs)[1])               # heap: charge card

needs = {"website": ["orders", "login"], "orders": ["database"],
         "login": ["database"], "database": []}      # graph


def affected_by(broken: str) -> set[str]:
    hit, to_visit = set(), deque([broken])
    while to_visit:
        current = to_visit.popleft()
        for service, uses in needs.items():
            if current in uses and service not in hit:
                hit.add(service)
                to_visit.append(service)
    return hit


print("graph:", sorted(affected_by("database")))     # graph: ['login', 'orders', 'website']
```
The last part answers a real architect's question: **if the database fails, what else stops?** It walks the graph level by level, which is called *breadth-first search*.

## 7. Need and when to use it
**Think about growth when** data can grow by ten times or more, when a job runs inside a loop, when a user waits for the answer, or when you see a loop inside a loop.

**Do not optimise** a job that handles 200 rows once a night. Clear code is worth more. Measure first: the slow part is often a network call or a missing index, not your loop.

## 8. Alternatives comparison
The same ideas, already built and managed for you:

| Idea | Azure | AWS | GCP | Open source |
|---|---|---|---|---|
| Hash table over the network | Azure Managed Redis | ElastiCache | Memorystore | Redis, Valkey |
| Hash used to spread data | Cosmos DB partition key | DynamoDB partition key | Bigtable row key (sorted, not hashed) | Cassandra |
| Tree index | Azure SQL, Azure Database for PostgreSQL | RDS, Aurora | Cloud SQL, Spanner | PostgreSQL, MySQL |
| Queue | Service Bus, Storage queues | SQS | Pub/Sub, Cloud Tasks | RabbitMQ |
| Search by word (inverted index) | Azure AI Search | OpenSearch Service | Vertex AI Search | Elasticsearch, OpenSearch |
| Graph | Microsoft Fabric graph, Cosmos DB for Apache Gremlin (verify status) | Neptune | Spanner Graph | Neo4j |

**Use the managed service** unless the data fits in the memory of one process and may be lost.

## 9. How to use it (hands-on, Azure first)
**Goal:** find out how a job grows **before** production does.

**1. Save this as `match.py` and run it.** Both functions give the same answer.
```python
import time


def paid_slow(orders, payments):
    return [o for o in orders if o in payments]          # payments is a list


def paid_fast(orders, payments):
    known = set(payments)                                # build once
    return [o for o in orders if o in known]


for n in (2_000, 4_000, 8_000, 16_000):
    orders, payments = list(range(n)), list(range(n))
    a = time.perf_counter(); paid_slow(orders, payments)
    b = time.perf_counter(); paid_fast(orders, payments)
    c = time.perf_counter()
    print(f"{n:>6} orders  slow {b - a:6.2f} s   fast {c - b:.4f} s")
```
```text
  2000 orders  slow   0.01 s   fast 0.0001 s
  4000 orders  slow   0.03 s   fast 0.0002 s
  8000 orders  slow   0.18 s   fast 0.0006 s
 16000 orders  slow   0.68 s   fast 0.0006 s
```

**2. Read the slow column.** Twice the orders take about **four** times as long. That is the fingerprint of O(n²). If twice the data takes twice the time, it is O(n).

**3. Predict.** 16,000 orders take 0.68 s. One million is about 62 times more orders, so about 62 × 62 ≈ 3,900 times longer: **roughly 45 minutes**. The fast version needs well under a second. You found this without waiting 45 minutes.

**4. The same lesson in the database.** The slow function is a query without an index. The fast one is a query with an index. You saw both in [step 4](04-SQL-and-Relational-Databases-MySQL.md).

**5. In Azure.** Application Insights shows the time of each call. If the time of one operation climbs month after month while the number of users stays the same, look for work that grows with the data.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/01-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Req[Request] --> Cache[Hash map cache] -->|miss| DB[(B-tree index)] 
    Jobs --> Heap[Priority queue] --> Workers
```

</details>

**Reference scenario.** The shop's home page shows the top ten books. The first version sorted every sale on every visit: O(n log n) for each visitor. The new version works out the list every five minutes and keeps it in a cache: O(1) for each visitor. The list may be five minutes old, and nobody minds.

**A cache needs a limit.** The usual rule is *least recently used* (LRU): when it is full, drop what nobody has asked for the longest.
```python
from collections import OrderedDict


class LruCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.items = OrderedDict()

    def get(self, key):
        if key not in self.items:
            return None
        self.items.move_to_end(key)          # now the most recently used
        return self.items[key]

    def put(self, key, value):
        self.items[key] = value
        self.items.move_to_end(key)
        if len(self.items) > self.capacity:
            self.items.popitem(last=False)   # drop the least recently used


cache = LruCache(2)
cache.put("A", 1); cache.put("B", 2); cache.get("A"); cache.put("C", 3)
print(list(cache.items))                     # ['A', 'C']: B was dropped, A was used
```

### Worked failure walkthroughs
**1. The nightly job that did not finish.**
- *Signal:* it took 20 minutes in January, 80 minutes in April, and in December it was still running at 9 a.m.
- *Wrong fix:* a server twice as fast. It buys a few months, because the work grows faster than the data.
- *Find:* time it with 1,000, 2,000 and 4,000 rows. If the time goes up four times whenever the rows double, look for a loop inside a loop.
- *Fix:* use a set or a database join.
- *Prevent:* record the run time every night, and alert on the **trend**, not only on failure.

**2. One hot key.** The shop spreads its orders over ten database partitions by city. Six out of ten customers live in Mumbai, so one partition does most of the work and the others sleep.
- *Signal:* requests are refused although total use is low.
- *Cause:* a hash spreads **different** keys well. It cannot split one popular key.
- *Fix:* choose a key with many different values, such as the customer id.

**3. A pattern that never ends.** A form checks an email address with a badly written regular expression. One strange input of 40 characters keeps a processor busy for minutes. Attackers use this on purpose. *Fix:* limit the length first, use simple patterns, and set a time limit.

## 11. Well-Architected view
| Pillar | What this topic decides |
|---|---|
| Reliability | Work that grows too fast becomes an outage on a busy day |
| Security | Attackers look for inputs that make you do too much work |
| Cost optimization | A better algorithm is cheaper than a bigger server |
| Operational excellence | Run times that you record show a problem months early |
| Performance efficiency | The structure must match the question you ask most often |

## 12. Security, governance and cost
- **Limit every input:** length, number of items, page size, file size.
- **Set time limits** on regular expressions and on queries.
- **Do not let callers choose expensive work,** such as sorting by a column with no index.
- **Cost drivers:** compute time and memory. A cache trades memory for time. Check current pricing for both.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| `if x in big_list` inside a loop | O(n²) | Use a set |
| Loading a whole table to count it | Slow, and memory runs out | Let the database count |
| A cache with no limit | Memory fills up and the process stops | A size limit and an expiry time |
| Adding to the front of a long list | Every item moves | Use a `deque` |
| Optimising what you have not measured | Hard code, no gain | Measure first |
| Testing with ten rows | The problem appears in production | Test with a year of data |

## 14. Solution Architect decision lens
**Trade-offs.** Time against memory. Exact against good enough. Simple code against fast code.

**Ask:** How many items today, and in three years? Which question do we ask most often: by key, by range or by word? What happens to this job when the data doubles? What is the largest input a stranger can send?

**Checklist:**
- [ ] Growth written down: items now, and in three years.
- [ ] No loop inside a loop over data that grows.
- [ ] Partition keys have many different values.
- [ ] Caches have a limit and an expiry time.
- [ ] Job run times are recorded, with an alert on the trend.

## 15. Glossary
- **Data structure:** a way of arranging data.
- **Algorithm:** steps that solve a problem.
- **Big-O:** how work grows as data grows.
- **Hash function:** turns a key into a number that says where to store it.
- **Hash table:** a structure that finds items by key, using a hash function.
- **Collision:** two keys that get the same place in a hash table.
- **B-tree:** a wide, balanced tree used for database indexes.
- **Heap:** a structure that always gives the smallest or largest item first.
- **Graph:** points and the connections between them.
- **Breadth-first search (BFS):** explore level by level; finds the shortest path when all steps are equal.
- **Depth-first search (DFS):** follow one path to its end, then go back.
- **Binary search:** halve a sorted range until you find the item.
- **Greedy:** always take the best next step.
- **Dynamic programming:** store the answers to small parts and reuse them.
- **LRU (least recently used):** remove what has not been used for the longest time.
- **Hot key:** one key that gets far more traffic than the others.

## 16. Self-check questions and an exercise
1. Why does a lookup with an index stay fast when the table grows a thousand times?
2. You need all orders between two dates. Hash or tree?
3. A job takes 2 minutes for 10,000 rows and 8 minutes for 20,000. What is its Big-O?
4. Why does a faster server not solve an O(n²) job for long?
5. What is the shop's risk with a partition key of "city"?

**Exercise.** A job compares every one of 10 million records with every other. A computer does about 100 million simple steps a second. How long does it take? How long would an O(n log n) version take?

**Answers.** 1) Each step halves what is left or better, so a thousand times more rows adds about ten halvings. 2) A tree, because it keeps order. 3) O(n²): double the data, four times the time. 4) The work grows with the square of the data. 5) One city can get most of the traffic: a hot key. Exercise: 10⁷ × 10⁷ = 10¹⁴ steps, or a million seconds: **more than 11 days**. With n log n it is about 2.3 × 10⁸ steps: **a few seconds**.

## 17. Further reading
- [Time complexity of Python's containers](https://wiki.python.org/moin/TimeComplexity) (Python Wiki, verify).
- [VisuAlgo](https://visualgo.net/), animated algorithms (verify).
- *Grokking Algorithms* by Aditya Bhargava, an illustrated first book.
- *Introduction to Algorithms* by Cormen, Leiserson, Rivest and Stein, the full reference.

## 18. Gaps identified and filled
**Also covered:** predicting run time, hot keys and expensive input. Every example was run with Python 3.13, and the timings are from one test computer.
**Verify:** the status of the graph services in section 8.

---
**Previous:** [SQL and relational databases (MySQL)](04-SQL-and-Relational-Databases-MySQL.md) · **Next:** [Requirements and trade-offs](06-Requirements-and-Trade-offs.md) · [Learning path](../LEARNING-PATH.md)
