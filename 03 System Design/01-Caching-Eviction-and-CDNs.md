# 01 Caching, eviction and CDNs

**Step 25 of 218** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Azure Redis naming was checked: Azure Cache for Redis is being retired in favour of Azure Managed Redis.

## 1. Title and learning goals
You will be able to:
- Use cache-aside correctly and set an explicit freshness policy.
- Tell expiration (TTL) from eviction (LRU/LFU) and plan for stampedes and cache loss.
- Make edge caching on a CDN safe and predictable.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Latency, throughput and capacity](../01%20Start%20Here/07-Latency-Throughput-and-Capacity-Budgets.md), [Networking](../01%20Start%20Here/09-Networking-and-the-Request-Path.md).

## 4. Why
Querying the database every time gives slow responses and heavy load. Caching everything forever fills memory and serves stale data. Serving images from one server makes far-away users wait. A badly run cache can cause outages (stampedes) and security leaks (shared private responses).

## 5. What it is
**Plain language.** A cache keeps a copy of frequently used data in fast storage so you do not fetch it twice. A CDN is a cache spread around the world.
**Analogy.** Snacks on your desk instead of a walk to the store; a fridge needs you to toss old stuff; local warehouses instead of one factory.
**Technical definition.** A *cache* stores derived copies of authoritative data with a freshness rule. *Eviction* removes entries when memory is full (LRU = least recently used; LFU = least frequently used). *TTL* expires entries after a duration. A *CDN* caches eligible HTTP responses at distributed edge sites.

## 6. How it works
**Cache-aside (the common path).** Read the cache first; on a miss, fetch the authoritative record and cache a copy. After a committed write, invalidate or update affected entries under a documented policy. Concurrent fills and writes can race; cache-aside alone does not give strong consistency.

![Animated diagram: 6. How it works](../images/03-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant App
    participant Cache
    participant DB as Database
    App->>Cache: 1. get(key)
    alt hit
        Cache-->>App: copy (reuse)
    else miss
        App->>DB: 2. read current record
        DB-->>App: record
        App->>Cache: 3. set(key, value, TTL)
    end
```

</details>
*A miss fetches the truth; a hit reuses a copy. Cache freshness and final transaction correctness are separate decisions.*

**Key ideas:**
- Cache candidates: event descriptions and images (repeated reads dominate changes). Decide the staleness each view permits; seat allocation still checks inventory.
- Measure hit ratio, origin load and latency so the complexity has a demonstrated payoff.
- TTL expires after a duration; eviction removes under pressure; LRU and LFU favour different access patterns; choose TTLs from freshness needs and add jitter.
- Stampedes: coalesce concurrent misses for a hot key; warm only valuable entries; limit origin load when the cache is cold or unavailable; serve stale only where the product allows (authentication decisions need care).
- Edge: version static asset URLs, configure Cache-Control and cache keys, keep private responses out of shared caches and isolate tenant or permission-specific data.

## 7. Need and when to use it
**Use** for read-heavy, slowly changing data, expensive computations and static assets.
**Do not use** where each read needs current truth (seat claims, balances), for data that changes on every request, or before you have measured a bottleneck.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| In-memory cache (Redis API) | **Azure Managed Redis** (Azure Cache for Redis is retiring: Basic/Standard/Premium on 30 Sep 2028; Enterprise earlier, around March 2027) | Amazon ElastiCache (Redis OSS / Valkey) and MemoryDB | Memorystore (Redis / Valkey) | Redis, Valkey, Memcached |
| Edge cache / CDN | Azure Front Door (also Azure CDN offerings; verify SKU status) | Amazon CloudFront | Cloud CDN | Cloudflare, Fastly, Varnish |
| App-level distributed cache abstraction | .NET `IDistributedCache` / HybridCache with Redis | n/a (library level) | n/a | Spring Cache, Caffeine |
| Database result cache | Azure SQL (plan/buffer cache; not an app cache) | Aurora/RDS buffer | AlloyDB columnar engine | PgBouncer is not a cache |

**Choose Azure when** you are on .NET and Azure PaaS; **AWS** when you want Valkey-based ElastiCache serverless; **GCP** when you pair Memorystore with Cloud Run.

## 9. How to use it (hands-on, Azure first)
1. **Create Azure Managed Redis** (portal: *Create a resource → Azure Managed Redis*; SKU families include Balanced, Memory Optimized, Compute Optimized). CLI syntax changes quickly; check `az redisenterprise` or the current Azure Managed Redis quickstart. **Do not** create new Azure Cache for Redis instances; creation is blocked for new customers.
2. **Connect with Entra ID authentication** where supported; avoid long-lived access keys in code. Use placeholder `redis-demo-weu`.
3. **Cache-aside in C# (sketch).**
```csharp
var key = $"event:{id}";
var cached = await cache.GetStringAsync(key);
if (cached is not null) return JsonSerializer.Deserialize<EventDto>(cached);
var dto = await repo.GetEventAsync(id);                // authoritative read
await cache.SetStringAsync(key, JsonSerializer.Serialize(dto),
    new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5 + Random.Shared.Next(0, 60)/60.0) });
return dto;
```
4. **Eviction policy.** Choose an eviction policy suited to the workload in the service settings (for example volatile-LRU if every key has a TTL).
5. **Edge cache.** In Front Door, enable caching for static paths, set compression, and send `Cache-Control: public, max-age=31536000, immutable` for versioned assets, `private`/`no-store` for per-user responses.
6. **Measure.** Track hit ratio, evictions, origin requests and p95 latency.
- AWS: ElastiCache + CloudFront. GCP: Memorystore + Cloud CDN.

## 10. Architecture patterns and a reference scenario
**Scenario.** Ticketing browse path.

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[User] --> CDN[Front Door cache: images, JS]
    U --> API[API]
    API --> R[(Managed Redis: event details, TTL 5 min)]
    API -->|miss| DB[(SQL: authoritative)]
    API -->|seat claim: never cached| DB
```

</details>
*Cached availability is a hint; every seat claim confirms in the authoritative store.*

### Worked failure walkthrough: the restart that stopped the database
1. **What happened.** The cache answered 95 percent of all requests. It was restarted for an update, at noon, and was empty.
2. **Signal.** The database received twenty times its normal load within seconds, became slow, and stopped answering.
3. **Why it did not recover.** The answers came so late that callers gave up and tried again. Nothing reached the cache, so it stayed empty.
4. **Contain.** Let in only a part of the visitors, and let the cache fill. Then open the door slowly.
5. **Fix.** *Only one asks:* for each missing item, one request goes to the database, and the others wait for its result. *Spread the expiry times* with some randomness, so that not everything expires at once. *Show old data* for a moment, if that is allowed.
6. **Prevent.** Load the most important items before the cache receives traffic. Once a year, test the question: "Can we live without the cache for ten minutes?"

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Origin protected from spikes; but the system must still survive a cold cache. |
| Security | Isolate tenants and never cache private data in shared caches. |
| Cost optimization | Fewer database reads and less egress; cache memory has its own cost. |
| Performance efficiency | Lower latency and higher throughput on hot paths. |
| Operational excellence | Hit-ratio and eviction metrics; documented invalidation. |

## 12. Security, governance and cost
- Encrypt in transit (TLS) and restrict access with private endpoints and Entra ID/RBAC.
- Do not cache secrets or tokens unless required; set short TTLs for authorization data.
- Cost: cache size and throughput tier; CDN egress. **Tip:** right-size from measured working set and hit ratio. Check current pricing.

## 13. Common pitfalls and anti-patterns
- Caching without invalidation rules.
- Same TTL for all keys, causing synchronised expiry spikes.
- A stampede after restart because the cache is cold.
- Serving one user's response to another through a shared cache key.
- Treating cached availability as final.

## 14. Solution Architect decision lens
**Trade-offs:** freshness vs speed; memory cost vs database cost; complexity vs gains.
**Ask:** How stale may each view be? What is the cost of a wrong cached answer? What happens when the cache is down?
**Checklist:**
- [ ] Freshness policy per data type.
- [ ] Invalidation/update strategy after writes.
- [ ] TTL with jitter; eviction policy chosen.
- [ ] Stampede protection and cold-start plan.
- [ ] Private data excluded from shared caches.
- [ ] Hit ratio and origin load measured.

## 15. Glossary
- **Cache-aside:** app reads cache, falls back to source, fills cache.
- **TTL:** time before an entry expires.
- **Eviction:** removing entries when full. **LRU/LFU:** least recently / frequently used.
- **Stampede:** many concurrent misses overwhelm the source.
- **CDN:** content delivery network.
- **Cache key:** the identity of a cached response (URL plus selected headers).
- **Invalidation:** removing or updating stale entries.

## 16. Self-check questions and an exercise
1. Difference between TTL and eviction?
2. Why add jitter to TTLs?
3. Why must a seat claim bypass the cache?
4. What makes a CDN cache unsafe for a personalised page?

**Exercise.** Design caching for a product catalogue with daily price updates and per-user discounts.

**Answers.** 1) TTL expires by time; eviction removes under memory pressure. 2) To spread expirations and avoid synchronised misses. 3) The cache may be stale; correctness needs the authoritative store. 4) The cache key may not include the user, leaking data. Exercise: cache base catalogue publicly with versioned URLs; compute discounts per user on the server, uncached or with `private` caching.

## 17. Further reading
- Microsoft Learn: Azure Managed Redis overview and the Azure Cache for Redis retirement FAQ ([learn.microsoft.com/azure/azure-cache-for-redis/retirement-faq](https://learn.microsoft.com/azure/azure-cache-for-redis/retirement-faq)).
- Microsoft Learn: [Cache-Aside pattern](https://learn.microsoft.com/azure/architecture/patterns/cache-aside), Azure Architecture Center (verify).
- AWS: ElastiCache documentation (verify). Google Cloud: Memorystore documentation (verify).
- [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111) HTTP Caching.

## 18. Gaps identified and filled
**Also covered:** Azure Redis retirement and Azure Managed Redis guidance (checked in Dec 2026); cloud mapping; code sketch; security; pitfalls; exercises.
**Verify:** current Azure Managed Redis CLI commands and SKU names.

---
**Previous:** [Azure governance: management groups, Policy, RBAC and ARM internals](../02%20Core%20Azure/13-Azure-Governance-Policy-RBAC-and-ARM-Internals.md) · **Next:** [Application architecture and boundaries](02-Application-Architecture-and-Boundaries.md) · [Learning path](../LEARNING-PATH.md)
