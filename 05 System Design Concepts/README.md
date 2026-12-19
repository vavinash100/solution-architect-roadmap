# System Design Concepts: learning path

> Information reflects December 2026. Azure is the primary cloud; AWS and GCP equivalents are in every document. Check current pricing and limits; none are quoted.

**Sources:** 20 tweet-card images (cards 01-20 of 25) and the 20-page "System Design in 20 pages" PDF (ticketing example). The 40 source images were merged into 20 documents because the two sets overlap.

| # | Document | Main ideas | Study time |
|---|---|---|---|
| 01 | [Requirements and trade-offs](01-Requirements-and-Trade-offs.md) | Journeys, SLOs, invariants, decision notes | 2 h |
| 02 | [Latency, throughput and capacity](02-Latency-Throughput-and-Capacity-Budgets.md) | Percentiles, Little's Law, load tests | 3 h |
| 03 | [Scalability and load balancing](03-Scalability-and-Load-Balancing.md) | Scale up/out, policies, autoscaling | 3 h |
| 04 | [Networking and the request path](04-Networking-and-the-Request-Path.md) | DNS, TLS, edge, timeouts | 3 h |
| 05 | [Caching, eviction and CDNs](05-Caching-Eviction-and-CDNs.md) | Cache-aside, TTL, stampedes, Azure Managed Redis | 3 h |
| 06 | [Application architecture and boundaries](06-Application-Architecture-and-Boundaries.md) | Modular monolith vs services, compute choice | 3 h |
| 07 | [Data modelling and database choice](07-Data-Modelling-and-Database-Choice.md) | Access patterns, system of record, store types | 3 h |
| 08 | [Indexing and connection pooling](08-Indexing-and-Connection-Pooling.md) | Composite indexes, pool budgets | 3 h |
| 09 | [Transactions and concurrency](09-Transactions-and-Concurrency.md) | ACID, isolation, seat claims | 3 h |
| 10 | [Replication, CAP and eventual consistency](10-Replication-CAP-and-Eventual-Consistency.md) | Lag, failover, consistency per feature | 3 h |
| 11 | [Sharding, partitioning, consistent hashing](11-Sharding-Partitioning-and-Consistent-Hashing.md) | Keys, hot partitions, ring | 3 h |
| 12 | [Message queues and pub/sub](12-Message-Queues-and-Pub-Sub.md) | Service Bus, Event Grid, Event Hubs, DLQ | 3 h |
| 13 | [Backpressure and rate limiting](13-Backpressure-and-Rate-Limiting.md) | Bounded queues, token bucket, 429 | 2 h |
| 14 | [Idempotency and retries](14-Idempotency-and-Retries.md) | Keys, backoff, jitter | 3 h |
| 15 | [Workflows, sagas and outbox](15-Workflows-Sagas-and-Outbox.md) | Compensation, orchestration | 3 h |
| 16 | [Circuit breakers, resilience, DR](16-Circuit-Breakers-Resilience-and-Disaster-Recovery.md) | Breaker states, RTO/RPO | 3 h |
| 17 | [Security and trust boundaries](17-Security-and-Trust-Boundaries.md) | AuthN/AuthZ, zero trust, STRIDE | 3 h |
| 18 | [Observability and SLOs](18-Observability-and-SLOs.md) | Telemetry, burn-rate alerts | 3 h |
| 19 | [Deployment, evolution and cost](19-Deployment-Evolution-and-Cost.md) | Canary, expand/contract, FinOps | 3 h |
| 20 | [Ticketing capstone](20-Ticketing-Capstone.md) | End-to-end integration | 4 h |
| 21 | [Architectural styles](21-Architectural-Styles.md) | Monolith to serverless, layered vs hexagonal, choosing a style, evolution | 4 h |
| 22 | [Architectural patterns](22-Architectural-Patterns.md) | About 40 patterns by problem: Strangler Fig, CQRS, Claim Check, Sidecar, rate limiting, with C# | 5 h |
| 23 | [Design patterns and principles](23-Design-Patterns-and-Principles.md) | SOLID, the 23 GoF patterns, enterprise patterns, C# and Python examples, three-scale map | 5 h |

**Total about 73 hours.** Recommended order is the numeric order, **except that 21 to 23 are best read right after 06**: they give the vocabulary (style, pattern, design pattern) that 07 to 20 then use. Read 21 first, then 22 after 12 to 16, and 23 any time after 21. Dependencies: 05 needs 02 and 04; 09 needs 07 and 08; 12 to 15 build on each other; 20 needs everything.

## Gaps
- Documents 21 to 23 were added on reader request and are not from the tweet cards. They add the three levels of design vocabulary: architectural styles, architectural patterns and design patterns.
- The tweet-card carousel stops at card 20 of 25; cards 21-25 were not in the folder.
- Document-level gaps filled are listed in section 18 of each document.
- Statuses to verify: Azure Redis naming (checked December 2026: Azure Cache for Redis is being retired in favour of Azure Managed Redis), CLI flags, all "verify" links.

## Status
Written: 23 of 23.
