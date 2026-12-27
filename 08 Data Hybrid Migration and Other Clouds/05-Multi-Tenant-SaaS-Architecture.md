# 05 Multi-tenant SaaS architecture

**Step 113 of 204** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 4 h


> Information reflects December 2026. Azure first; verify product names and features, which change often.

## 1. Title and learning goals
- Compare silo, pool and bridge tenancy models.
- Design tenant identity, data isolation and noisy-neighbour control.
- Plan onboarding, metering and operations.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[sharding](../03%20System%20Design/09-Sharding-Partitioning-and-Consistent-Hashing.md); [OAuth 2.0, OIDC, access control](../04%20APIs%20Identity%20and%20Security/04-OAuth2-OIDC-and-Access-Control.md).

## 4. Why
Many solution architects design SaaS products or internal platforms serving multiple customers or business units; tenancy choices drive cost, security and operability.

## 5. What it is
**Plain language.** One system serving many customers while keeping their data and performance separate.
**Technical definition.** *Tenant*: customer organisation. Models: *silo* (dedicated stack per tenant), *pool* (shared resources, tenant ID in data), *bridge/hybrid* (shared app, separate databases or tiers).

**Analogy.** Housing. *Silo:* every family has its own house. It is private and expensive, and every roof must be repaired. *Pool:* everyone shares one large flat with name labels on the shelves. It is cheap, and one missing label is a problem. *Bridge:* an apartment building with a shared entrance and private flats.

## 6. How it works
| Model | Isolation | Cost per tenant | Operations | Use |
|---|---|---|---|---|
| Silo | Strongest | Highest | Many stacks to update | Regulated, large tenants |
| Pool | Logical only | Lowest | One stack | Many small tenants |
| Bridge | Mixed | Medium | Moderate | Tiered offerings |

![Animated diagram: 6. How it works](../images/08-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Users --> Auth[Identity: tenant claim in token] --> Gw[Gateway: tenant routing + quotas]
    Gw --> App[Shared application tier]
    App -->|tenant context| Pool[(Pooled DB: tenant_id + row-level security)]
    App --> Silo[(Dedicated DB for premium tenant)]
    Meter[Usage metering] --> Bill[Billing]
```

</details>
1. Resolve tenant from token/host/header on every request.
2. Enforce isolation at data layer (row-level security, separate schemas/databases).
3. Control noisy neighbours (quotas, throttling, queues per tenant tier).
4. Automate onboarding (infrastructure + config + identity).
5. Meter usage and cost per tenant.

### Walk through it: the shop sells its software to other shops
The software is good, and other bookshops want to use it. There are 200 small shops and one large chain.

1. **Who is calling?** Every sign-in token holds the shop's id. The program reads it from the token, and **never** from an address or a form, because those can be changed.
2. **Put the id on every row,** and let the **database** enforce the rule. If a developer forgets the filter, the database still returns nothing from other shops.
```sql
EXEC sp_set_session_context @key = N'tenant_id', @value = @tenantId, @read_only = 1;
-- from now on, the security policy shows only this tenant's rows
```
3. **The large chain** wants its own database and its own encryption key. It gets both, for a higher price. The program looks up in the *tenant catalogue* which database to use.
4. **Fair use.** Each shop may make a limited number of calls per minute, depending on its plan.
5. **New customers** are created by a script in minutes, not by hand in days.

**Start with the pool,** and keep the way to a separate database open from the first day. Moving one customer out later is normal. Building 200 separate systems at the start is not.

## 7. Need and when to use it
Use pooled models for many small tenants; silo for compliance or large customers. **Avoid** relying on application code alone for isolation in sensitive domains.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Tenant identity | Entra ID multitenant apps, Entra External ID (Azure AD B2C is closed to new customers) | Cognito | Identity Platform | Keycloak, Auth0 |
| Data isolation | Azure SQL row-level security, elastic pools, Cosmos partition keys | RDS RLS, DynamoDB tenant keys, Aurora | Cloud SQL, Spanner, Firestore | PostgreSQL RLS |
| Tenant routing/quotas | Front Door, APIM | API Gateway usage plans | Apigee | Kong, Envoy |
| Tenant onboarding | Deployment Stacks, Bicep + pipelines | CloudFormation StackSets | Terraform | Terraform, Crossplane |

Azure offers a documented multitenancy guidance set in the Architecture Center; follow it for tenant models, noisy neighbour and metering patterns (verify current content).

## 9. How to use it (hands-on, Azure first)
1. Add a `tenant_id` claim via app roles/groups or custom claim.
2. In SQL: `CREATE SECURITY POLICY tenant_filter ADD FILTER PREDICATE dbo.fn_tenant(tenant_id) ON dbo.Orders;` with `SESSION_CONTEXT` set per request.
3. Add per-tenant rate limits in APIM using the tenant claim as the key.
4. Script onboarding: create tenant record, seed data, assign plan, emit audit event.
5. Test isolation: automated tests that tenant A cannot read tenant B across every endpoint.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    T1[Tenant A] & T2[Tenant B] --> FD[Front Door] --> App[Shared app on Container Apps]
    App --> Pool[(Elastic pool: small tenants)]
    App --> Ded[(Dedicated DB: enterprise tenant)]
```

</details>
Scenario: B2B invoicing SaaS with Basic (pooled) and Enterprise (dedicated DB, own key) tiers.

### Worked failure walkthrough: one shop saw another shop's sales
1. **What happened.** A new report used a cache with the key `report-2026-12`. The first shop that opened it filled the cache. The second one received the same report.
2. **Signal.** A customer calls: "Why does my report show the city of Delhi?"
3. **Contain.** Turn the report off and empty the cache.
4. **Why did the database rule not help?** It worked perfectly. The mistake was **behind** the database, in the cache.
5. **Fix.** The tenant id belongs in every key: caches, files, search indexes, queues and logs.
6. **Tell** the customers concerned. This is a data breach between two companies.
7. **Prevent.** Create two test customers with very different data. An automatic test signs in as the first and searches every page for anything from the second.

**A second failure: the noisy neighbour.** One shop imported 2 million products at noon, and all others waited. **Fix:** put large imports in a queue, with a limit per customer.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Per-tenant failure isolation; tenant-aware DR. |
| Security | Isolation tests, per-tenant keys for premium. |
| Cost Optimization | Cost allocation per tenant; pool vs dedicated economics. |
| Operational Excellence | Tenant-aware logs/metrics; automated onboarding. |
| Performance Efficiency | Throttling and fair-share scheduling. |

## 12. Security, governance and cost
Cross-tenant leakage is the top risk: enforce at multiple layers, test continuously; data residency per tenant; tenant-scoped audit logs.

## 13. Common pitfalls and anti-patterns
- Tenant ID only in application filters.
- No per-tenant quotas.
- Manual onboarding.
- Shared encryption keys when contracts require separation.

## 14. Solution Architect decision lens
**Trade-offs:** isolation vs cost vs operational simplicity. **Stakeholder questions:** Tenant size distribution? Compliance? Customisation needs? **Checklist:** [ ] model per tier [ ] isolation tests [ ] quotas [ ] metering [ ] onboarding automation.

## 15. Glossary
- **Tenant:** one organisation's own space, separated from all others.
- **Silo:** each customer has separate resources.
- **Pool:** customers share resources.
- **Bridge:** a mixture: some parts are shared and some separate.
- **Noisy neighbour:** one customer uses so much that others suffer.
- **Row-level security:** each user sees only the rows that a rule allows.
- **Metering:** measuring how much each customer uses.
- **Tenant onboarding:** setting up a new customer.
- **Deployment stamp:** a complete copy of the system for a group of customers.

## 16. Self-check questions and an exercise
1. Silo vs pool?
2. How prevent cross-tenant access?
3. What is a noisy neighbour?

**Exercise.** Define tiers and tenancy models for a SaaS with 5,000 small and 20 large customers.

**Answers.** 1) Dedicated resources per tenant vs shared with logical separation. 2) Tenant claim in token, enforced at gateway, app and database (RLS), plus tests. 3) One tenant's load degrading others. Exercise: pooled for small tenants, dedicated stamps/databases for large; per-tenant quotas.

## 17. Further reading
- Azure Architecture Center: multitenant solutions (verify)
- AWS SaaS Lens (verify)

- [Architect multitenant solutions on Azure](https://learn.microsoft.com/azure/architecture/guide/multitenant/overview) (Azure Architecture Center, verify).

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Serverless and event-driven architecture on Azure](04-Serverless-and-Event-Driven-Architecture-on-Azure.md) · **Next:** [Zero Trust security architecture](06-Zero-Trust-Security-Architecture.md) · [Learning path](../LEARNING-PATH.md)
