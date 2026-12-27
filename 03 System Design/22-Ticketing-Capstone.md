# 22 Ticketing capstone: putting it together

**Step 46 of 218** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 4 h


> Information reflects December 2026. Azure first. This document integrates the earlier system design documents; prices and limits are intentionally omitted.

## 1. Title and learning goals
You will be able to:
- Assemble requirements, capacity, data, messaging, resilience, security and operations into one design.
- Walk a purchase end to end and say what fails where.
- Defend the design in a review with trade-offs.

## 2. Level path
- **Novice:** follow the purchase journey (sections 5–6).
- **Practitioner:** build the thin slice (section 9).
- **Architect:** review decisions and risks (sections 10–14).

## 3. Prerequisites
Documents [Requirements and trade-offs](../01%20Start%20Here/06-Requirements-and-Trade-offs.md) to [Deployment, evolution and cost](21-Deployment-Evolution-and-Cost.md).

## 4. Why
The capstone shows how separate ideas interact under a real constraint: a flash sale with a fixed number of seats. Integration is where most design flaws appear (for example, a retry that multiplies load on an already saturated database).

## 5. What it is
**Plain language.** One system that sells limited seats fairly and reliably under a rush.
**Technical definition.** A reference design combining: CDN and edge protection, stateless API, SQL system of record with conditional seat claims, Redis cache for non-critical reads, Service Bus with outbox for events, saga for payment, rate limiting, breakers and observability with SLOs.

## 6. How it works
1. User browses cached event pages via Front Door (steps 9, 25).
2. At sale start, a virtual waiting room or rate limit smooths the burst (13).
3. "Hold seat": conditional update in SQL (09); hold expires after 10 minutes.
4. Payment: saga with idempotency key (14, 15); the payment provider is protected by a breaker (16).
5. Order confirmed; the outbox publishes the event; workers send tickets (12).
6. Telemetry and SLO burn-rate alerts watch the whole path (18).

![Animated diagram: 6. How it works](../images/03-22-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    U[Users] --> FD[Front Door + WAF + cache]
    FD --> WR[Waiting room / rate limit]
    WR --> APIM[API Management]
    APIM --> API[Container Apps: stateless API]
    API --> R[(Managed Redis: event details)]
    API --> SQL[(Azure SQL: seats, orders, outbox)]
    SQL --> Relay[Outbox relay] --> SB{{Service Bus}}
    SB --> PDF[Ticket worker] --> Blob[(Blob: PDFs)]
    SB --> Mail[Email worker]
    API -->|breaker + idempotency key| PSP[Payment provider]
    API --> AI[(App Insights)]
```

</details>
*The complete path, with every earlier document represented by one component.*

## 7. Need and when to use it
**Use** as a review template for any scarce-inventory system (tickets, flights, inventory drops).
**Do not** copy all components: a small venue may need only SQL, a cache and a queue.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Edge + WAF | Front Door | CloudFront + WAF | Cloud CDN + Cloud Armor | Cloudflare |
| API tier | Container Apps / AKS | ECS Fargate / EKS | Cloud Run / GKE | Kubernetes |
| System of record | Azure SQL | Aurora | Cloud SQL / Spanner | PostgreSQL |
| Messaging | Service Bus | SQS + SNS | Pub/Sub | RabbitMQ |
| Waiting room | Custom with Redis + token (or partner product, verify) | custom or partner (verify) | custom or partner (verify) | third-party queue products |
| Workflow | Durable Functions | Step Functions | Workflows | Temporal |

## 9. How to use it (hands-on, Azure first)
Build the thin slice in this order:
1. Resource group, VNet, Log Analytics and App Insights (steps 8, 41).
2. Azure SQL with `event`, `seat`, `orders`, `outbox` tables (07, 09, 15).
3. API on Container Apps with the seat-claim endpoint and idempotency key (09, 14).
4. Service Bus topic and one consumer (12).
5. Front Door with caching for event pages (04, 05).
6. APIM rate limits (13).
7. Load test: 2,000 concurrent users on one event; assert zero double-sold seats, p95 latency target met, queue age bounded (02).
8. Failure drills: kill the payment mock; confirm the breaker opens and users see "try again" rather than errors (16).
9. Commit all infrastructure as Bicep; deploy via GitHub Actions with OIDC (19).
- AWS/GCP equivalents are listed in section 8.

## 10. Architecture patterns and a reference scenario
**Scenario.** 20,000 users hit a 5,000-seat sale in the first minute.

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-22-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant U as User
    participant API
    participant DB as SQL
    participant PSP as Payments
    participant SB as Service Bus
    U->>API: hold seat (Idempotency-Key)
    API->>DB: conditional update (HELD, 10 min)
    DB-->>API: 1 row
    API-->>U: held
    U->>API: pay
    API->>PSP: charge (key, timeout 2s, breaker)
    PSP-->>API: ok
    API->>DB: SOLD + outbox (one transaction)
    DB-->>SB: relay publishes OrderConfirmed
    SB-->>U: ticket email
```

</details>
*Two short database transactions bracket the slow external payment.*

**Key decisions to defend:** SQL conditional update rather than distributed locks; async ticket generation; waiting room to protect the database; Redis only for non-authoritative reads.

## 11. Well-Architected view
| Pillar | How the design addresses it |
|---|---|
| Reliability | Zone-redundant SQL and API, breaker on payments, DLQ, DR drill. |
| Security | Entra ID, managed identities, private endpoints, WAF, rate limits. |
| Cost optimization | Cache and CDN offload, scale-to-zero workers, budgets and tags. |
| Operational excellence | IaC, canary release, SLO burn alerts, runbooks. |
| Performance efficiency | Edge cache, indexes, pooled connections, async work. |

## 12. Security, governance and cost
- Personal data (names, emails) classified; masked in logs; retention set.
- Payment data stays with the provider (tokenised); keep out of your scope.
- Cost: peak-driven; pre-scale before announced sales; tear down afterwards. Check current pricing.

## 13. Common pitfalls and anti-patterns
- Letting clients retry payment calls without keys.
- Releasing holds without handling a late payment success.
- Caching seat availability as truth.
- One shared database connection pool across workers and APIs.
- Load-testing only the happy path.

## 14. Solution Architect decision lens
**Trade-offs:** fairness (waiting room) vs complexity; strong consistency on seats vs sharding later; managed services vs portability.
**Ask:** Expected peak? Penalty for overselling vs for refusing? Regions? Payment provider limits? Team skills?
**Checklist:**
- [ ] Invariant tested under concurrency.
- [ ] Capacity budget computed (Little's Law) and load-tested.
- [ ] Idempotency on every side-effecting call.
- [ ] Breakers, timeouts, DLQs with alerts.
- [ ] SLOs and burn-rate alerts live.
- [ ] DR drill done; canary and rollback ready.
- [ ] Cost budget and owner.

## 15. Glossary
- **Hold:** temporary reservation of a seat. **Waiting room:** queue that admits users at a controlled rate.
- **Outbox, saga, DLQ, SLO, RTO/RPO, p95** (see the earlier documents).

## 16. Self-check questions and an exercise
1. Which component guarantees no double-sold seat?
2. What happens if payment succeeds but the hold expired?
3. Where do retries become dangerous?
4. Which three metrics prove readiness for the sale?

**Exercise.** A review board asks, "What if the payment provider is down for 30 minutes?" Write your answer.

**Answers.** 1) The conditional update in SQL. 2) The saga detects it, refunds or re-allocates; the user is informed. 3) At nested layers, and without jitter or keys. 4) Zero oversells in the concurrency test, p95 under target at peak load, and queue age within bounds. Exercise: breaker opens; the API returns a clear "payments unavailable" message; holds extend up to a limit; the saga retries; no seat is sold unpaid; incident alert fires.

## 17. Further reading
- Microsoft Learn: [Azure Architecture Center reference architectures](https://learn.microsoft.com/azure/architecture/browse/) (verify URLs).
- [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/) ([learn.microsoft.com/azure/well-architected/](https://learn.microsoft.com/azure/well-architected/)).
- Kleppmann, *Designing Data-Intensive Applications* (book).

## 18. Gaps identified and filled
**Also covered:** Integration walk-through, defendable decisions, drill list, cross-cloud map.
**Verify:** waiting-room product options on each cloud.

---
**Stage 3 checkpoint.** Finish the ticketing capstone (step 46) and explain what happens when each dependency fails.

**Previous:** [Deployment, evolution and cost](21-Deployment-Evolution-and-Cost.md) · **Next:** [Requests, responses, pagination](../04%20APIs%20Identity%20and%20Security/01-Requests-Responses-and-Pagination.md) · [Learning path](../LEARNING-PATH.md)
