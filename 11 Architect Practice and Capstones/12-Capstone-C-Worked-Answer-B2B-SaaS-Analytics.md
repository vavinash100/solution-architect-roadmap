# 12 Capstone C worked answer: B2B SaaS analytics product

**Step 183 of 204** · [Stage 11: Architect practice and capstones](../LEARNING-PATH.md#stage-11-architect-practice-and-capstones) · about 4 h


> Information reflects December 2026. Azure first. This is **one good answer, not the only one**. The company is fictional and every number is a stated assumption.

## 1. Title and learning goals
- Design one product that serves small customers cheaply and large customers in isolation.
- Handle noisy tenants, per-tenant keys and cost per tenant.

## 2. Level path
- **Novice:** sections 4 to 6. **Practitioner:** 7 to 11. **Architect:** 10 to 14.

## 3. Prerequisites
[Multi-tenant SaaS](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/05-Multi-Tenant-SaaS-Architecture.md), [streaming](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/02-Streaming-and-Real-Time-Data-Architecture.md) and [FinOps](../02%20Core%20Azure/08-Cost-Management-and-FinOps.md).

## 4. Why
**The brief.** 3,000 business customers, tiered plans and dashboards per customer. Enterprise customers require dedicated data and their own encryption keys.

| Question | Assumption |
|---|---|
| Events per customer? | 2 million a month on average, very uneven |
| How fresh must dashboards be? | Under 5 minutes |
| How many enterprise customers? | 40 now, 100 in two years |
| Team size? | 12 engineers, 2 on platform |
| Regions? | One now, a second for European customers next year |

## 5. What it is
| Quality | Target |
|---|---|
| Isolation | No request can read another tenant's data, proven by automated tests |
| Freshness | 95% of events visible within 5 minutes |
| Dashboard speed | 95% under 2 seconds |
| Availability | 99.9% a month: about 43 minutes in 30 days |
| New enterprise tenant | Live in 1 day, without manual steps |
| Cost | Known per tenant every month |

**Capacity estimate.** 3,000 × 2 million is 6 billion events a month, or about 2,300 a second on average. Plan for five times that: about 11,600 a second. At 500 bytes each, raw data grows by about 100 GB a day before compression.

## 6. How it works
![Animated diagram: Pooled and dedicated tenants](../images/11-12-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[User] --> G[Gateway: tenant from token] --> C[(Tenant catalogue)]
    G -->|standard| P[Shared stamp] --> X[(Shared data, row security)]
    G -->|enterprise| D[Dedicated stamp] --> Y[(Own data, own key)]
```
</details>

A **stamp** is a full copy of the product: compute, database and storage. The **tenant catalogue** maps each customer to a stamp, plan and region.

![Animated diagram: From event to dashboard](../images/11-12-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A[Customer app] --> L{Within plan limit?}
    L -->|no| R[429 and Retry-After]
    L -->|yes| H[[Event Hubs]] --> S[Stream processing] --> W[(Minute, hour, day totals)] --> V[Dashboard]
    S --> RAW[(Raw events in the lake)]
```
</details>

## 7. Need and when to use it
| Model | Cost per tenant | Isolation | Used for |
|---|---|---|---|
| Shared tables with a tenant id | Lowest | By code and row rules | Free and standard plans |
| Own database, shared compute | Medium | Stronger | Business plan, if customers ask |
| **Own stamp** | Highest | Strongest | Enterprise |

The price of the enterprise plan must cover an own stamp. That is a commercial decision the architect must raise.

## 8. Alternatives comparison
| Part | Azure (chosen) | AWS | GCP |
|---|---|---|---|
| Ingest | Event Hubs | Kinesis | Pub/Sub |
| Processing | Stream Analytics or Fabric real-time | Managed Service for Apache Flink | Dataflow |
| Analytics store | Azure Data Explorer or Fabric Eventhouse | Redshift, OpenSearch | BigQuery |
| Tenant catalogue | Azure SQL | DynamoDB | Firestore |
| Customer keys | Key Vault or Managed HSM | KMS | Cloud KMS |
| Host | Container Apps | ECS | Cloud Run |

**Why not SQL alone for analytics?** At about 100 GB of new events a day, a store built for time-based aggregation is simpler and cheaper to run than an ordinary transactional database.

## 9. How to use it (hands-on, Azure first)
**Second line of defence: row rules in Azure SQL.** The application filters by tenant, and the database checks again.
```sql
CREATE SCHEMA security;
GO
CREATE FUNCTION security.tenant_check(@tenant_id uniqueidentifier)
RETURNS TABLE WITH SCHEMABINDING AS
RETURN SELECT 1 AS ok
       WHERE @tenant_id = CAST(SESSION_CONTEXT(N'tenant_id') AS uniqueidentifier);
GO
CREATE SECURITY POLICY security.tenant_policy
  ADD FILTER PREDICATE security.tenant_check(tenant_id) ON dbo.dashboards,
  ADD BLOCK  PREDICATE security.tenant_check(tenant_id) ON dbo.dashboards
WITH (STATE = ON);
```
Set the value from the validated token at the start of each connection use: `EXEC sp_set_session_context N'tenant_id', @tenant_id, @read_only = 1;`

**Isolation test in every build:** create tenants A and B, call every endpoint as A with B's ids, and expect "not found".

**Create a dedicated stamp** with the same Bicep templates and pipeline, using the tenant id, region, size and key as parameters. No manual steps.

## 10. Architecture patterns and a reference scenario
| # | Decision | Accepted cost |
|---|---|---|
| 1 | Shared by default, stamps for enterprise | Two placements to test |
| 2 | Tenant only from the token | Support staff need a separate, audited route |
| 3 | Totals prepared in advance | Late events need corrections |
| 4 | Limits per plan at the edge | Some customers will hit them |
| 5 | Deploy in rings: internal, shared, then enterprise | Slower release to the last ring |

| Failure | Effect | Response |
|---|---|---|
| One tenant sends 50 times its usual volume | Others would slow down | Limit per tenant, partitioning, offer an upgrade |
| A customer disables its key | Its data becomes unreadable, by design | Clear status, documented recovery, contract wording |
| A bad release | Could hit everyone | Rings and feature flags; stop after the first |
| Processing stops for 20 minutes | Dashboards are late | Event Hubs keeps events; continue from the last checkpoint |
| Shared stamp is full | New tenants cannot join | Add a second shared stamp and move tenants using the catalogue |

### Worked failure walkthrough: the largest customer slows down all others
1. **What happens.** The largest tenant loads three years of data on a Monday morning. The dashboards of all other tenants need 30 seconds instead of two.
2. **Signal.** The latency rises for everyone, but the number of requests rises for only one tenant. You see this only if your measurements carry the tenant's id.
3. **Contain.** Pause this import. It can continue in the evening.
4. **Fix.** Imports go through their own queue, with a limit for each tenant. Dashboards and imports use separate computing power.
5. **Prevent.** A load test with one very large and fifty small tenants at the same time. The target is not "the import is fast", but "the small ones notice nothing".

## 11. Well-Architected view
- **Reliability:** a stamp limits how many customers one fault can reach.
- **Security:** token, code filter, row rule and tests: four layers.
- **Cost:** tag stamps by tenant; share cost in the pooled stamp by events and storage used.
- **Operations:** dashboards per tenant and per stamp.
- **Performance:** read totals, not raw events.

## 12. Security, governance and cost
**Threats:** guessing another tenant's ids, a missing filter in new code, stolen ingestion keys, and support staff with too much access. **Controls:** the four layers above, keys that can be rotated per customer, and time-limited support access with an audit trail.

**Offboarding is a requirement.** Export the data, delete it within the agreed time, and record proof. With a per-tenant key, destroying the key also makes leftover copies unreadable.

**Cost drivers (check current pricing):** ingestion volume, analytics store size and retention, number of dedicated stamps, logs. Show gross margin per plan, not just the total bill.

## 13. Common pitfalls and anti-patterns
- Separate code branches for big customers.
- Tenant id read from the URL or body without checking it against the token.
- One shared limit for all customers.
- A dedicated stamp built by hand.
- Retention "for ever" on every plan.

## 14. Solution Architect decision lens
**Five-minute version:** "Small customers share, which keeps the price low. Large customers get their own copy, from the same code and pipeline. One noisy customer cannot slow the rest. You will see what each customer costs, so pricing is based on facts."

**Mark your own pack:** [ ] tenancy model per plan [ ] isolation proven by test [ ] noisy tenant handled [ ] customer key loss explained [ ] onboarding and offboarding [ ] cost per tenant.

## 15. Glossary
- **Tenant:** one organisation's own space, separated from all others.
- **Stamp:** a complete copy of the system for a group of customers.
- **Tenant catalogue:** the list of customers and where their data is.
- **Pooled:** customers share resources.
- **Noisy neighbour:** one customer uses so much that others suffer.
- **Row-level security:** each user sees only the rows that a rule allows.
- **Customer-managed key:** an encryption key that you control.
- **Ring deployment:** releasing to larger and larger groups.
- **Checkpoint:** the saved position up to which work is done.

## 16. Self-check questions and an exercise
1. Where must the tenant id come from?
2. Why keep raw events when dashboards use totals?
3. What does a stamp limit?

**Exercise.** An enterprise customer in the EU must keep its data there, and the current region is elsewhere. What do you do?

**Answers.** 1) The validated token. 2) To rebuild totals after a bug or a new requirement. 3) The number of customers affected by one fault, and growth beyond one set of resources. Exercise: deploy a stamp in an EU region and map the tenant to it in the catalogue; then check logs, backups, support access and email, because data often leaves through those.

## 17. Further reading
- [Azure Architecture Center: multitenant solutions](https://learn.microsoft.com/azure/architecture/guide/multitenant/overview)

## 18. Gaps identified and filled
This document was written to fill a gap in the roadmap: the capstones had no worked answers.

---
**Previous:** [Capstone B worked answer: regulated document assistant](11-Capstone-B-Worked-Answer-Regulated-Document-Assistant.md) · **Next:** [Azure certifications and career roadmap](13-Azure-Certifications-and-Career-Roadmap.md) · [Learning path](../LEARNING-PATH.md)
