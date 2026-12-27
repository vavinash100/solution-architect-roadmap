# System Design Concepts: learning path

> Information reflects December 2026. Azure is the primary cloud; AWS and GCP equivalents are in every document. Check current pricing and limits; none are quoted.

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
| 19 | [Error budgets and site reliability](19-Error-Budgets-and-Site-Reliability.md) | Burn rate, policy, toil | 3 h |
| 20 | [Incident management and post-incident review](20-Incident-Management-and-Post-Incident-Review.md) | Severity, roles, mitigation, blameless review | 3 h |
| 21 | [Deployment, evolution and cost](21-Deployment-Evolution-and-Cost.md) | Canary, expand/contract, FinOps | 3 h |
| 22 | [Architectural styles](22-Architectural-Styles.md) | Monolith to serverless, layered vs hexagonal, choosing a style, evolution | 4 h |
| 23 | [Architectural patterns](23-Architectural-Patterns.md) | About 40 patterns by problem: Strangler Fig, CQRS, Claim Check, Sidecar, rate limiting, with C# | 5 h |
| 24 | [Design patterns and principles](24-Design-Patterns-and-Principles.md) | SOLID, the 23 GoF patterns, enterprise patterns, C# and Python examples, three-scale map | 5 h |
| 25 | [Domain-driven design and event storming](25-Domain-Driven-Design-and-Event-Storming.md) | Finding boundaries, bounded contexts, aggregates, worked insurance example | 4 h |
| 26 | [Ticketing capstone](26-Ticketing-Capstone.md) | End-to-end integration | 4 h |

**Total about 83 hours.** Recommended order is the numeric order, **except that 22 to 25 (styles, patterns, design patterns, domain-driven design) are best read right after 06**: they give the vocabulary the later documents use. Do the capstone (26) last. Dependencies: 05 needs 02 and 04; 09 needs 07 and 08; 12 to 15 build on each other; 19 and 20 build on 18.

## Gaps
- Documents 22 to 24 add the three levels of design vocabulary: architectural styles, architectural patterns and design patterns.
- Document-level gaps filled are listed in section 18 of each document.
- Statuses to verify: Azure Redis naming (checked December 2026: Azure Cache for Redis is being retired in favour of Azure Managed Redis), CLI flags, all "verify" links.

## Status
Written: 25 of 25.
