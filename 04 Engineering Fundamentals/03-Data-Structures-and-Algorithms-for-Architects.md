# 03 Data structures and algorithms for architects

**Step 5 of 194** · [Stage 1: Start here](../LEARNING-PATH.md#stage-1-start-here) · about 5 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Know array, list, stack, queue, tree, graph, heap and hash structures and their costs.
- Use Big-O to reason about scale.
- Recognise standard algorithm patterns: search, sort, greedy, dynamic programming, bit manipulation.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Python 01](01-Python-for-Cloud-and-AI-Engineers.md).

## 4. Why
This document covers arrays, strings, linked lists, stacks, queues, trees (traversals), graphs, heaps/priority queues, sorting, searching, greedy, dynamic programming, bit manipulation (with Java code). Architects use these ideas to pick indexes, caches, queues and partitioning.

## 5. What it is
**Plain language.** Ways to organise data and recipes for working with it efficiently.
**Technical definition.** Complexity in Big-O notation: O(1), O(log n), O(n), O(n log n), O(n²).

## 6. How it works
| Structure | Access | Search | Insert | Used in systems for |
|---|---|---|---|---|
| Array | O(1) | O(n) | O(n) | contiguous data |
| Hash table | O(1) avg | O(1) avg | O(1) avg | caches, indexes |
| Linked list | O(n) | O(n) | O(1) at node | queues, LRU |
| Balanced tree (B-tree) | O(log n) | O(log n) | O(log n) | database indexes |
| Heap | O(1) top | O(n) | O(log n) | priority queues, schedulers |
| Graph | n/a | BFS/DFS O(V+E) | n/a | dependencies, networks |

![Animated diagram: 6. How it works](../images/04-03-1.svg)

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
Binary search: halve a sorted range each step, O(log n). Merge sort: divide, sort halves, merge, O(n log n). Dynamic programming: store sub-results to avoid recomputation.

## 7. Need and when to use it
Use complexity thinking in design reviews (an O(n²) job on 10M items fails). **Avoid** premature micro-optimisation.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Hash-based store | Azure Managed Redis, Cosmos DB | ElastiCache, DynamoDB | Memorystore, Bigtable | Redis |
| Ordered index | Azure SQL B-tree, AI Search | RDS, OpenSearch | Cloud SQL, Spanner | PostgreSQL |
| Priority queue / scheduling | Service Bus (priorities via queues), Durable Functions | SQS + priorities, Step Functions | Pub/Sub, Cloud Tasks | Kafka, Redis sorted sets |
| Graph data | Cosmos DB for Apache Gremlin (verify status), Fabric | Neptune | Spanner Graph (verify) | Neo4j |

Data-structure ideas map to services: hash → cache, B-tree → relational index, heap → priority scheduling, graph → dependency/knowledge graph.

## 9. How to use it (hands-on, Azure first)
1. Implement an LRU cache in Python with `OrderedDict` and measure O(1) operations.
```python
from collections import OrderedDict
class LRU:
    def __init__(s, cap): s.c, s.d = cap, OrderedDict()
    def get(s, k):
        if k not in s.d: return None
        s.d.move_to_end(k); return s.d[k]
    def put(s, k, v):
        s.d[k] = v; s.d.move_to_end(k)
        if len(s.d) > s.c: s.d.popitem(last=False)
```
2. Time linear vs binary search on 10⁶ items.
3. Practise 20 problems across patterns.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-03-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Req[Request] --> Cache[Hash map cache] -->|miss| DB[(B-tree index)] 
    Jobs --> Heap[Priority queue] --> Workers
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Understand worst-case behaviour. |
| Security | Hash-flooding and algorithmic-complexity attacks exist. |
| Cost Optimization | Efficient algorithms cut compute cost. |
| Operational Excellence | Measure before optimising. |
| Performance Efficiency | Choose structures matching access patterns. |

## 12. Security, governance and cost
Algorithmic complexity denial-of-service (regex backtracking, hash collisions); validate input sizes.

## 13. Common pitfalls and anti-patterns
- Nested loops over large data.
- Using lists for membership tests.
- Ignoring memory limits.
- Recursion without depth limits.

## 14. Solution Architect decision lens
**Trade-offs:** time vs space. **Stakeholder questions:** What are data volumes and growth? Which operation dominates? **Checklist:** [ ] complexity estimate [ ] data growth [ ] bottleneck measured.

## 15. Glossary
- Big-O; hash table; B-tree; heap; BFS; DFS; greedy; dynamic programming; amortised.

## 16. Self-check questions and an exercise
1. Why O(log n) for balanced trees?
2. Hash table worst case?
3. BFS vs DFS use?

**Exercise.** Estimate time of an O(n²) vs O(n log n) job for n = 10 million (order of magnitude).

**Answers.** 1) Each step halves the search space. 2) O(n) with many collisions. 3) BFS shortest path in unweighted graphs; DFS exploring/cycles/topological order. Exercise: n² ≈ 10¹⁴ operations (days); n log n ≈ 2.3×10⁸ (seconds).

## 17. Further reading
- 'Introduction to Algorithms' (CLRS)
- Python TimeComplexity wiki page (verify)

## 18. Gaps identified and filled
**Also covered:** mapping to cloud services, Python example, complexity attacks.

---
**Previous:** [SQL and relational databases (MySQL)](02-SQL-and-Relational-Databases-MySQL.md) · **Next:** [Requirements and trade-offs](../05%20System%20Design%20Concepts/01-Requirements-and-Trade-offs.md) · [Learning path](../LEARNING-PATH.md)
