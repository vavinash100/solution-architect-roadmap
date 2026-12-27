# 15 Architectural patterns: reusable solutions to recurring system-level problems

**Step 39 of 219** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 5 h


> Information reflects December 2026. **Web-checked (Dec 2026):** the Azure Architecture Center cloud design patterns catalog presents its patterns as technology-agnostic, usable on Azure, other clouds, on-premises and hybrid. It frames patterns against the fallacies of distributed computing (the network is reliable, latency is zero, bandwidth is infinite), and a *Rate Limiting* pattern article was added in June 2026. Pattern names follow that catalog where one exists. Items tagged (for example Transactional Outbox, Inbox, BFF variants) come from the wider literature. No prices or limits are quoted; numbers in code are illustrative placeholders.

## 1. Title and learning goals
- Explain what an architectural pattern is, how it differs from a style and from a design pattern, and why every pattern has a price.
- Navigate a catalogue of about forty patterns grouped by the problem they solve: migration, data, messaging, resilience, security and operations.
- Apply the ten most important patterns (Strangler Fig, Anti-Corruption Layer, BFF, CQRS, Cache-Aside, Competing Consumers with Queue-Based Load Leveling, Claim Check, Sidecar, Rate Limiting, Async Request-Reply) with working C# examples on Azure.
- Combine patterns in one reference design and name which combinations conflict.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Architectural styles](03-Architectural-Styles.md), [Message queues and pub/sub](10-Message-Queues-and-Pub-Sub.md) and [Circuit breakers and resilience](14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md). Basic C# helps for section 9 but is not required to follow the ideas.

## 4. Why
Architecture rarely invents new solutions. It **recognises a recurring problem and applies a known answer with known costs**. Patterns give a team a shared vocabulary ("put a claim check in front of that queue") and prevent re-learning old lessons in production.

**Analogy for a novice: road junctions.** Traffic engineers do not design each junction from scratch. A roundabout, a traffic light and a bridge are *patterns*: each solves a recurring problem (cars meeting) and each has costs (space, delay, expense). Picking the wrong one for the traffic makes things worse, not better. The same is true here.

**Why distributed systems need them.** The classic *fallacies of distributed computing* are assumptions that hold on one machine and fail across a network: the network is reliable, latency is zero, bandwidth is infinite. Most patterns in this document exist because one of those assumptions broke. Retry exists because networks fail. Claim Check exists because bandwidth and message size are limited. Cache-Aside exists because latency is not zero.

**The three levels, again** (from [Architectural styles](03-Architectural-Styles.md)): the *style* is the shape of the whole system, the **pattern** here solves one recurring problem across a few components, and the *design pattern* ([Design patterns and principles](../05%20Building%20Applications/03-Design-Patterns-and-Principles.md)) arranges classes inside one component. The boundaries blur, and that is fine.

## 5. What it is
**An architectural pattern is a named, reusable solution to a recurring problem in system design, with its context, trade-offs and consequences recorded.** A good pattern description answers four things: *what problem*, *what solution*, *what it costs*, and *when not to use it*.

**Catalogue by problem.** Names follow the Azure Architecture Center catalog where one exists. marks patterns from the wider literature. "Azure" is a typical implementation, not the only one.

**A. Migration, decomposition and edge**

| Pattern | Problem | Solution in one line | Azure example | Watch out for |
|---|---|---|---|---|
| **Strangler Fig** | Cannot rewrite a legacy system in one go | Put a facade in front, route one feature at a time to the new system | YARP, Application Gateway, API Management, Front Door | Two systems to run for a long time. Data sync between old and new |
| **Anti-Corruption Layer** | Legacy or external model would pollute the new domain | A translation layer between the two models | A translator class, an adapter service, APIM transformation | Layer becomes a permanent dumping ground. Extra latency |
| **Backends for Frontends (BFF)** | One API cannot serve web, mobile and partner clients well | One tailored backend per client type | Container Apps or Functions per client, behind APIM | Duplicate logic across BFFs. Teams drift apart |
| **Gateway Routing / Aggregation / Offloading** | Clients call many services and each service repeats cross-cutting work | One entry point that routes, combines responses and handles TLS, auth, throttling | API Management, Front Door, Application Gateway | Gateway becomes a bottleneck or a business-logic dump |
| **Sidecar** | Cross-cutting capability (logging, proxy, secrets) must run beside many services in different languages | Run a helper process next to the service in the same pod or host | Dapr and Envoy sidecars in Container Apps or AKS | Resource overhead. Version skew between app and sidecar |
| **Ambassador** | Service needs retries, routing or monitoring for outbound calls | A helper proxy handles the outbound networking | Sidecar proxy, service mesh | Another hop to debug |
| **Compute Resource Consolidation** | Many tiny workloads waste resources | Co-host related workloads on one compute unit | Several apps on one App Service plan or Container Apps environment | Noisy neighbours |

**B. Data**

| Pattern | Problem | Solution in one line | Azure example | Watch out for |
|---|---|---|---|---|
| **Cache-Aside** | Repeated reads are slow or costly | Read cache first. On a miss load from the store and populate the cache | Azure Managed Redis, HybridCache | Stale data, stampedes (see [Caching, eviction and CDNs](01-Caching-Eviction-and-CDNs.md)) |
| **CQRS** | Reads and writes have different shapes and loads | Separate the write model (commands) from the read model (queries) | Write to SQL, read from Cosmos DB or AI Search | Eventual consistency. More moving parts. Do not apply to simple CRUD |
| **Event Sourcing** | Need a full history, audit, or time-travel | Store the *sequence of events* as the source of truth. Rebuild state by replay | Cosmos DB change feed, Event Hubs, event stores | Complex queries and schema evolution of old events |
| **Materialized View** | Queries are expensive to compute on the fly | Precompute a view shaped for the query | Fabric, SQL indexed views, Cosmos DB | View lag and rebuild cost |
| **Sharding** | One data store cannot hold or serve the load | Split data across partitions by a key | Cosmos DB partition key, Elastic Database | Hot partitions, cross-shard queries (see [Sharding, partitioning, consistent hashing](09-Sharding-Partitioning-and-Consistent-Hashing.md)) |
| **Index Table** | Queries filter on fields that are not the key | Create tables indexed by the other fields | Secondary tables in Storage or Cosmos | Keeping indexes in sync |
| **Claim Check** | Messages too large for the broker | Store the payload elsewhere, send a reference | Blob Storage + Service Bus | Orphaned blobs. Access control to the payload |
| **Static Content Hosting** | Serving static files from compute is wasteful | Serve from storage and a CDN | Blob static site, Static Web Apps, Front Door | Cache invalidation |

**C. Messaging and asynchronous work**

| Pattern | Problem | Solution in one line | Azure example | Watch out for |
|---|---|---|---|---|
| **Queue-Based Load Leveling** | Spikes overwhelm a backend | A queue absorbs bursts. The consumer works at its own pace | Service Bus, Storage Queues | Queue age must be monitored. Latency rises |
| **Competing Consumers** | One consumer is too slow | Several consumers read the same queue in parallel | Service Bus processors, Functions scaling | Ordering and duplicates. Needs idempotency |
| **Priority Queue** | Urgent work waits behind bulk work | Separate queues or priorities | Separate queues or topic subscriptions | Starvation of low priority |
| **Publisher/Subscriber** | One event must reach many parties | A broker fans events out to subscribers | Service Bus topics, Event Grid | Hidden coupling through event shape |
| **Asynchronous Request-Reply** | Long operation, but the client needs an answer later | Return `202 Accepted` with a status URL. The client polls or is called back | Functions + Storage, Durable Functions HTTP APIs | Status store, timeouts, clean-up |
| **Pipes and Filters** | A big processing task is hard to reuse and scale | Break it into independent steps joined by queues | Functions chain, Durable Functions | Message formats between steps |
| **Choreography** | Central coordination is a bottleneck | Each service reacts to events and emits its own | Event Grid, Service Bus topics | Hard to see the whole flow |
| **Saga** and **Compensating Transaction** | No distributed transaction across services | A sequence of local transactions with undo steps | Durable Functions, Logic Apps, orchestrators (see [Workflows, sagas and outbox](13-Workflows-Sagas-and-Outbox.md)) | Compensation is not true rollback |
| **Transactional Outbox** | A database write and a message publish must both happen | Write the message to an outbox table in the same transaction. A relay publishes it | SQL table + relay, Cosmos DB change feed | Duplicate publishes. Consumers must be idempotent |
| **Inbox / Idempotent Receiver** | Brokers deliver at least once | Record processed message IDs and skip repeats | Dedup table or Service Bus duplicate detection | Storage growth. Retention window |
| **Scheduler Agent Supervisor** | Distributed steps can fail silently | A supervisor watches and recovers stuck steps | Durable Functions, orchestrators | Complexity |

**D. Resilience and capacity**

| Pattern | Problem | Solution in one line | Azure example | Watch out for |
|---|---|---|---|---|
| **Retry** | Transient faults | Try again with backoff and jitter | SDK retry, `Microsoft.Extensions.Http.Resilience` | Retry storms. Retry of non-idempotent actions |
| **Circuit Breaker** | A failing dependency drags everything down | Stop calling after repeated failure, probe later | Resilience handler, service mesh | Wrong thresholds. Needs fallbacks |
| **Bulkhead** | One slow dependency uses all threads | Isolate resources per dependency | Separate pools, queues, deployments | Under-used reserved capacity |
| **Throttling** and **Rate Limiting** | Overload or abusive clients | Limit consumption and return a clear rejection | APIM policies, ASP.NET Core rate limiter, Front Door WAF | Unfair limits. Silent drops |
| **Health Endpoint Monitoring** | Cannot tell whether a service is really healthy | Expose a health endpoint that checks dependencies | ASP.NET Core health checks, Front Door probes | A health check that is too deep causes outages |
| **Leader Election** | Several instances must not do the same singular job | One instance wins a lease and acts. Others standby | Blob lease, Kubernetes Lease | Split brain. Lease timing |
| **Deployment Stamps** | Scale or isolate by tenant or region | Replicate a complete unit ("stamp") many times | Front Door + regional stamps, IaC | Operating many stamps |
| **Geode** | Users worldwide need low latency and resilience | Active-active deployments in many regions | Cosmos DB multi-region, Front Door | Data conflict handling |

**E. Security and operations**

| Pattern | Problem | Solution in one line | Azure example | Watch out for |
|---|---|---|---|---|
| **Federated Identity** | Users and apps should not keep separate credentials | Delegate authentication to a trusted identity provider | Entra ID, external ID providers (see [Auth](../04%20APIs%20Identity%20and%20Security/11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md)) | Dependency on the identity provider |
| **Gatekeeper** | Exposed service must be shielded from hostile input | A hardened front component validates and forwards | WAF, API Management, a dedicated gateway | Gatekeeper compromise exposes everything behind it |
| **Valet Key** | Client needs temporary direct access to a resource | Issue a scoped, time-limited token for the resource | SAS token or user delegation SAS (prefer identity-based access) | Over-broad or long-lived tokens |
| **External Configuration Store** | Config in deployment packages is hard to change | Central config service | App Configuration + Key Vault | Secret handling. Cache and refresh |

**F. AI-era patterns.** The catalog now also points to **orchestration patterns for multi-agent AI systems**. See [Multi-agent systems](../10%20Agents%20and%20AI%20Architecture/05-Multi-Agent-Systems.md). They are the same idea (coordination, hand-off, supervision) applied to LLM agents.

## 6. How it works
**1. Finding the right pattern: start from the symptom, not the name.**

![Animated diagram: 6. How it works](../images/03-15-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Symptom] --> A{Cannot replace legacy in one go?}
    A -->|yes| P1[Strangler Fig plus Anti-Corruption Layer]
    A -->|no| B{Spiky load overwhelms a backend?}
    B -->|yes| P2[Queue-Based Load Leveling plus Competing Consumers]
    B -->|no| C{A dependency fails and drags callers down?}
    C -->|yes| P3[Retry with jitter, Circuit Breaker, Bulkhead, timeouts]
    C -->|no| D{Reads and writes need different shapes?}
    D -->|yes| P4[CQRS plus Materialized View]
    D -->|no| E{Message too large for the broker?}
    E -->|yes| P5[Claim Check]
    E -->|no| F{Client needs a result of a long task?}
    F -->|yes| P6[Asynchronous Request-Reply]
    F -->|no| P7[Check the catalogue tables in section 5]
```

</details>

**2. Strangler Fig.** The facade is the only thing clients know. Behind it, traffic moves feature by feature.

![Animated diagram: 6. How it works](../images/03-15-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    CL[Clients] --> FA[Facade: YARP or API Management]
    FA -->|orders, migrated| NEW[New orders service]
    FA -->|everything else| OLD[Legacy application]
    NEW --> ACL[Anti-Corruption Layer]
    ACL --> OLD
    NEW --> NDB[(New database)]
    OLD --> ODB[(Legacy database)]
```

</details>

Over time the "everything else" arrow shrinks to nothing and the legacy application is switched off.

**3. CQRS: separate models for writing and reading.**

![Animated diagram: 6. How it works](../images/03-15-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[User] -->|command: place order| CH[Command handler]
    CH --> WS[(Write store: SQL)]
    CH -->|event: OrderPlaced| BR[[Broker]]
    BR --> PR[Projection updater]
    PR --> RS[(Read store: shaped for screens)]
    U -->|query: my orders| QH[Query handler]
    QH --> RS
```

</details>

The read store lags behind the write store by a small amount. That **eventual consistency** is the price. See [Data ownership, saga and CQRS](../06%20Integration%20and%20Microservices/10-Data-Ownership-Saga-and-CQRS.md).

**4. Queue-based load leveling with competing consumers.**

![Animated diagram: 6. How it works](../images/03-15-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    PR[Producers: bursty] --> Q[[Queue: absorbs the burst]]
    Q --> C1[Consumer 1]
    Q --> C2[Consumer 2]
    Q --> C3[Consumer 3]
    C1 --> DB[(Backend)]
    C2 --> DB
    C3 --> DB
    Q -.queue age and length.-> AS[Autoscaler adds or removes consumers]
```

</details>

**5. Claim Check: send the reference, not the payload.**

![Animated diagram: 6. How it works](../images/03-15-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Blob Storage
    participant Q as Queue
    participant C as Consumer
    P->>B: 1. Upload large payload
    B-->>P: 2. Blob URI
    P->>Q: 3. Send small message with the URI
    Q->>C: 4. Deliver the message
    C->>B: 5. Download payload using its own identity
    C->>Q: 6. Complete the message
```

</details>

**6. Sidecar and Ambassador.**

![Animated diagram: 6. How it works](../images/03-15-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph POD[One pod or container app replica]
        APP[Application container] <-->|localhost| SC[Sidecar: proxy, logging, secrets]
    end
    SC -->|retries, mTLS, tracing| EXT[Other services]
```

</details>

The application stays simple and language-agnostic. The platform capability rides beside it. This is the container-level cousin of the **Decorator** design pattern in [Design patterns and principles](../05%20Building%20Applications/03-Design-Patterns-and-Principles.md).

**7. Deployment Stamps.** Each stamp is a full copy of the application. A global router sends each tenant or region to its stamp.

![Animated diagram: 6. How it works](../images/03-15-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    FD[Global router: Front Door] --> S1[Stamp 1: region A, tenants 1 to 500]
    FD --> S2[Stamp 2: region A, tenants 501 to 1000]
    FD --> S3[Stamp 3: region B, tenants 1001 to 1500]
    S1 --> D1[(Own data)]
    S2 --> D2[(Own data)]
    S3 --> D3[(Own data)]
```

</details>

## 7. Need and when to use it
**Apply a pattern when** you can state the problem in one sentence *and* you have evidence the problem exists: a measured spike, a real failure, a real constraint. **Do not apply a pattern because it exists.**

| Pattern | Use when | Skip when |
|---|---|---|
| Strangler Fig | A legacy system must be replaced gradually with continuous service | The system is small enough to rewrite and cut over in one release |
| Anti-Corruption Layer | A legacy or third-party model is awkward and you want a clean domain | The external model is already close to yours |
| CQRS | Read and write loads or shapes differ strongly | Simple CRUD. A single well-indexed table is enough |
| Event Sourcing | Audit or replay is a core requirement | You only want 'events' for notifications. Use plain events, not full event sourcing |
| Competing Consumers | One consumer cannot keep up and work items are independent | Strict global ordering is required |
| Claim Check | Payloads exceed what the broker comfortably carries | Messages are already small |
| Sidecar | Many services in different languages need the same capability | One service in one language. A library is simpler |
| Circuit Breaker | A downstream dependency can fail slowly or intermittently | Calls are in-process and cannot fail independently |
| Deployment Stamps | Tenant isolation or regional scale is a requirement | Single-tenant, single-region system |
| Rate Limiting | Clients can overload the system or you need fairness | Internal batch jobs fully controlled by you |

**Rule of thumb:** each pattern you add increases the number of things to build, monitor and explain. A design with eight patterns needs eight reasons.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Gateway, routing and facade | API Management, Front Door, Application Gateway, YARP | API Gateway, ALB, CloudFront | API Gateway, Cloud Load Balancing, Apigee | Kong, NGINX, Envoy, YARP |
| Queue and competing consumers | Service Bus, Storage Queues, Functions triggers | SQS, Lambda event source mappings | Pub/Sub, Cloud Tasks | RabbitMQ, Kafka consumer groups |
| Claim Check payload store | Blob Storage | S3 | Cloud Storage | MinIO |
| CQRS read model | Cosmos DB, Azure AI Search, SQL read replicas | DynamoDB, OpenSearch, Aurora replicas | Firestore, Spanner, Bigtable | Elasticsearch, PostgreSQL replicas |
| Cache-Aside store | Azure Managed Redis, HybridCache in .NET | ElastiCache, DAX | Memorystore | Redis, Memcached |
| Sidecar and ambassador | Container Apps Dapr, AKS service meshes | Service mesh options on EKS or ECS (verify current offerings) | Cloud Service Mesh, GKE sidecars | Envoy, Linkerd, Istio, Dapr |
| Workflow and saga | Durable Functions, Logic Apps | Step Functions | Workflows | Temporal, MassTransit, NServiceBus |
| Rate limiting and throttling | API Management policies, Front Door WAF, ASP.NET Core rate limiter | API Gateway throttling, WAF rate rules | Apigee quotas, Cloud Armor | NGINX, Envoy, Redis counters |
| Stamps and geo-distribution | Front Door + regional stamps, Cosmos DB multi-region | Route 53 or CloudFront + regional stacks, DynamoDB global tables | Global load balancing, Spanner multi-region | Terraform or Helm stamps |
| Federated identity | Entra ID, External ID | Cognito, IAM Identity Center | Cloud Identity, Workforce Identity Federation | Keycloak, Auth0, Okta |
| Leader election and leases | Blob leases, Kubernetes Lease, Cosmos DB lease container | DynamoDB conditional writes, Kubernetes Lease | Spanner or Firestore transactions, Kubernetes Lease | etcd, ZooKeeper, Consul |

**Decision rule:** patterns are cloud-independent, so choose the *pattern* from the problem and the *implementation* from the platform you already operate. If the team already runs AKS with a mesh, a Sidecar is nearly free. If it runs only App Service, prefer a library or middleware. Prefer **managed** implementations (Service Bus for queues, API Management for gateway policies) over building your own.

## 9. How to use it (hands-on, Azure first)
**Goal:** implement six patterns with small, realistic C# on Azure. Every snippet uses placeholders and managed identity, never keys or connection strings with secrets. Package names, method signatures and CLI flags are marked "verify". Numbers are illustrative: derive real values from load tests ([Latency, throughput and capacity](../01%20Start%20Here/07-Latency-Throughput-and-Capacity-Budgets.md)).

**1. Strangler Fig with YARP.** A reverse proxy routes migrated paths to the new service and everything else to legacy.

```json
{
  "ReverseProxy": {
    "Routes": {
      "orders-new": { "ClusterId": "orders-new", "Match": { "Path": "/api/orders/{**rest}" } },
      "everything-else": { "ClusterId": "legacy", "Match": { "Path": "/{**catch-all}" } }
    },
    "Clusters": {
      "orders-new": { "Destinations": { "d1": { "Address": "https://orders.internal.example/" } } },
      "legacy":     { "Destinations": { "d1": { "Address": "https://legacy.internal.example/" } } }
    }
  }
}
```
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddReverseProxy().LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));
var app = builder.Build();
app.MapReverseProxy();
app.Run();
```
*Migration step = a config change.* Move the next path to a new cluster, watch error rates, and roll back by reverting the config. The more specific route should win over the catch-all, but set the route `Order` explicitly if in doubt (verify in YARP documentation).

**2. Anti-Corruption Layer.** The domain never sees the legacy field names.

```csharp
public interface ICustomerDirectory
{
    Task<Customer?> FindAsync(CustomerId id, CancellationToken ct);
}

// Lives at the edge. Only this class knows the legacy model.
internal sealed class LegacyCustomerTranslator(LegacyCrmClient crm) : ICustomerDirectory
{
    public async Task<Customer?> FindAsync(CustomerId id, CancellationToken ct)
    {
        var r = await crm.GetRecAsync(id.Value, ct);     // cryptic legacy DTO
        if (r is null) return null;
        var tier = r.CUST_TYP switch { "G" => Tier.Gold, "S" => Tier.Silver, _ => Tier.Standard };
        return new Customer(id, $"{r.FNAME} {r.LNAME}".Trim(), tier);
    }
}
```

**3. Cache-Aside with HybridCache.** One call implements read-through-on-miss with stampede protection (verify the exact API and the .NET version that first shipped it).

```csharp
public async Task<Product?> GetProductAsync(int id, CancellationToken ct) =>
    await hybridCache.GetOrCreateAsync(
        $"product:{id}",
        async token => await db.Products.FindAsync(new object[] { id }, token),
        new HybridCacheEntryOptions { Expiration = TimeSpan.FromMinutes(5) },
        cancellationToken: ct);
```
Write path: update the database first, then remove the cache key (`RemoveAsync`). Choose the expiry from how stale the business can tolerate ([Caching, eviction and CDNs](01-Caching-Eviction-and-CDNs.md)).

**4. Competing Consumers on Service Bus.** Run several instances of this worker. Each message goes to one of them.

```csharp
await using var client = new ServiceBusClient("<namespace>.servicebus.windows.net", new DefaultAzureCredential());
await using var processor = client.CreateProcessor("orders", new ServiceBusProcessorOptions
{
    MaxConcurrentCalls = 8,
    PrefetchCount = 16,
    AutoCompleteMessages = false          // we decide when the work is really done
});

processor.ProcessMessageAsync += async args =>
{
    var id = args.Message.MessageId;
    if (await inbox.SeenAsync(id)) { await args.CompleteMessageAsync(args.Message); return; }  // idempotent receiver
    var order = args.Message.Body.ToObjectFromJson<OrderPlaced>();
    await handler.HandleAsync(order, args.CancellationToken);
    await inbox.RememberAsync(id);
    await args.CompleteMessageAsync(args.Message);
};
processor.ProcessErrorAsync += args =>
{
    logger.LogError(args.Exception, "Service Bus error from {Source}", args.ErrorSource);
    return Task.CompletedTask;
};
await processor.StartProcessingAsync();
```
Configure `MaxDeliveryCount` and the **dead-letter queue** on the queue so poison messages leave the main flow ([Message queues and pub/sub](10-Message-Queues-and-Pub-Sub.md), [Idempotency and retries](12-Idempotency-and-Retries.md)). Scale consumer count from **queue age**, not CPU.

**5. Claim Check.**

```csharp
var blob = container.GetBlobClient($"claims/{Guid.NewGuid()}.json");   // container client built with DefaultAzureCredential
await blob.UploadAsync(BinaryData.FromObjectAsJson(bigPayload));

var message = new ServiceBusMessage(BinaryData.FromObjectAsJson(new ClaimCheck(blob.Uri, size)));
await sender.SendMessageAsync(message);
```
The consumer reads the blob with its **own** managed identity and RBAC, so the message carries no secret. Add a lifecycle rule to delete old claim blobs.

**6. Asynchronous Request-Reply with a status URL.** (`IJobStore` and `IQueue` stand for your own abstractions.)

```csharp
app.MapPost("/reports", async (ReportRequest req, IJobStore jobs, IQueue queue) =>
{
    var id = Guid.NewGuid();
    await jobs.CreateAsync(id, "Queued");
    await queue.EnqueueAsync(new GenerateReport(id, req));
    return Results.Accepted($"/reports/{id}/status", new { id });
});

app.MapGet("/reports/{id:guid}/status", async (Guid id, IJobStore jobs, HttpResponse res) =>
{
    var job = await jobs.GetAsync(id);
    if (job is null) return Results.NotFound();
    if (job.State == "Done") return Results.Ok(new { state = job.State, result = $"/reports/{id}" });
    res.Headers.RetryAfter = "5";                       // tell the client when to ask again
    return Results.Ok(new { state = job.State });
});
```

**7. Rate Limiting with the built-in ASP.NET Core middleware** (values illustrative).

```csharp
builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    o.AddTokenBucketLimiter("per-client", t =>
    {
        t.TokenLimit = 20; t.TokensPerPeriod = 5;
        t.ReplenishmentPeriod = TimeSpan.FromSeconds(1); t.QueueLimit = 0;
    });
});
app.UseRateLimiter();
app.MapGet("/search", Search).RequireRateLimiting("per-client");
```
In-process limiters protect one instance. For a limit shared across instances, enforce at **API Management or Front Door** instead ([Backpressure and rate limiting](11-Backpressure-and-Rate-Limiting.md)).

**AWS and GCP equivalents.** Same patterns: SQS or Pub/Sub for queue patterns, S3 or Cloud Storage for claim checks, API Gateway or Apigee for routing and throttling, and Step Functions or Workflows for orchestration.

## 10. Architecture patterns and a reference scenario
**Reference scenario: placing an order, using eight patterns together.**

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-15-8.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    W[Web and mobile apps] --> BFF[BFF: one per client type]
    BFF --> GW[Gateway: rate limiting and auth offload]
    GW --> ORD[Order service]
    ORD -->|cache-aside| CA[(Redis catalogue cache)]
    ORD -->|one transaction| DB[(Orders DB plus outbox table)]
    DB --> RL[Outbox relay]
    RL --> BUS[[Service Bus topic: OrderPlaced]]
    BUS --> PAY[Payment workers: competing consumers]
    PAY -->|circuit breaker and retry| PSP[External payment provider]
    BUS --> PRJ[Projection updater]
    PRJ --> RDB[(Read store for My Orders)]
    BUS --> SAGA[Saga orchestrator: Durable Functions]
```

</details>

| Concern | Pattern used | Why here |
|---|---|---|
| Different client needs | BFF | Mobile wants a light payload, partners want a stable contract |
| Abuse and fairness | Rate Limiting at the gateway | Protect shared capacity |
| Slow catalogue reads | Cache-Aside | Read-heavy, tolerant of seconds of staleness |
| Order must not be lost | Transactional Outbox | Database write and event are atomic |
| Burst of orders | Queue-Based Load Leveling + Competing Consumers | Payment workers scale independently |
| Flaky payment provider | Retry + Circuit Breaker | Protect workers and users |
| Multi-step business process | Saga with compensation | No distributed transaction exists |
| Fast "My orders" screen | CQRS read model | Reads are shaped for the UI |

**Sequence of the happy path:**

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-15-9.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant U as User
    participant O as Order service
    participant D as Orders DB and outbox
    participant B as Service Bus
    participant P as Payment worker
    participant S as Saga orchestrator
    U->>O: 1. Place order
    O->>D: 2. Save order and outbox row in one transaction
    O-->>U: 3. 202 Accepted with status URL
    D->>B: 4. Relay publishes OrderPlaced
    B->>P: 5. Worker takes the message
    P->>S: 6. Payment result
    S->>B: 7. Publish OrderConfirmed or OrderCancelled
```

</details>

**Patterns that work together:** Outbox + Idempotent Receiver, Retry + Circuit Breaker + Bulkhead, CQRS + Materialized View, Strangler Fig + Anti-Corruption Layer, Competing Consumers + Queue-Based Load Leveling.

**Patterns that conflict or need care:**

| Combination | Tension | Resolution |
|---|---|---|
| Retry at every layer | Multiplies attempts into a storm | Retry at one chosen layer ([Production readiness: resilience, observability, configuration, secrets, feature flags](../05%20Building%20Applications/09-Resilience-Observability-and-Configuration-on-Azure.md)) |
| Competing Consumers + strict ordering | Parallelism breaks order | Use sessions or partitions keyed by the ordering key |
| CQRS + read-your-own-write | The user sees stale data after saving | Return the new state from the command, or read from the write store for that user briefly |
| Cache-Aside + frequent writes | Constant invalidation | Shorter TTL, or skip the cache |
| Event Sourcing + schema change | Old events outlive code | Version events and upcast on read |

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Retry, Circuit Breaker, Bulkhead, Load Leveling and Health Endpoint Monitoring directly raise reliability. Outbox and Idempotent Receiver prevent lost or duplicated work. |
| Security | Gatekeeper, Federated Identity, Valet Key and Rate Limiting shrink attack surface. Claim Check needs payload access control. Sidecars add components to patch. |
| Cost Optimization | Cache-Aside, Load Leveling and Rate Limiting reduce over-provisioning. Stamps, Geode and multi-region patterns increase cost. Check current pricing. |
| Operational Excellence | Patterns add components that need dashboards, alerts and runbooks (queue age, circuit state, outbox lag, cache hit ratio). Standard tracing across them is essential. |
| Performance Efficiency | Cache-Aside, CQRS, Sharding, Competing Consumers and Static Content Hosting directly improve performance and scale. Gateways and sidecars add a hop. |

## 12. Security, governance and cost
- **Messages are untrusted input.** Validate payloads. Never put secrets in messages. Use managed identity for broker and storage access.
- **Claim Check and Valet Key.** Prefer identity-based access (RBAC) over long-lived SAS tokens. If a SAS is needed, make it narrow, short-lived and per-request.
- **Gatekeeper placement.** Put WAF and authentication at the edge, and still authenticate service-to-service calls (zero trust, see [Security and trust boundaries](16-Security-and-Trust-Boundaries.md)).
- **Outbox and event stores contain business facts.** Apply the same classification, encryption and retention rules as the main database.
- **Cost governance.** Tag queues, caches and stamps by owner. Alert on queue age and dead-letter growth (cost *and* reliability signals). Never assume a price: check current pricing for each service.
- **Dead-letter queues are a data store.** They hold failed business data. Control access and set retention.

## 13. Common pitfalls and anti-patterns
- **Pattern fever.** Adding patterns because they sound professional. Each pattern needs a stated problem and evidence.
- **CQRS for plain CRUD.** Two models and eventual consistency for no benefit.
- **Event Sourcing when only events are needed.** Publishing events does not require storing them as the source of truth.
- **Retry without idempotency.** Duplicate charges and duplicate emails.
- **Competing Consumers without dead-lettering.** One poison message loops forever.
- **A gateway that contains business logic.** It becomes the new monolith and a single point of failure.
- **Health checks that call every dependency.** One slow database marks every instance unhealthy and the platform restarts the whole fleet.
- **Strangler Fig that never finishes.** Two systems run forever. Set an end date and measure the remaining legacy traffic.
- **Cache-aside with no expiry or invalidation rule.** Stale data is eventually served as truth.
- **Treating the Saga's compensation as rollback.** Compensations are new business actions (a refund), visible to customers.

## 14. Solution Architect decision lens
**Trade-offs:** Added resilience and scale versus added components and eventual consistency. Reuse of a managed service versus control of a custom one. Decoupling versus traceability. **Stakeholder questions:** What specific problem does this pattern solve, and what is the evidence? What breaks if it fails? Who operates it at 3 a.m.? Can we use a managed service? What is the consistency promise to the user? **Checklist:** Problem stated in one sentence. Evidence (a measurement or failure) attached. Trade-off and failure mode written. Monitoring signal chosen (queue age, breaker state, outbox lag). Idempotency confirmed for every retried or redelivered step. Exit plan for temporary patterns such as Strangler Fig.

## 15. Glossary
- **Architectural pattern:** a named, reusable solution to a recurring system-level problem, with known trade-offs.
- **Fallacies of distributed computing:** false assumptions such as 'the network is reliable' and 'latency is zero'.
- **Facade:** a single front that hides what lies behind it.
- **Eventual consistency:** copies of data may differ briefly and converge later.
- **Command and query:** a command changes state. A query only reads.
- **Projection:** a read model built from events or write data.
- **Idempotent:** doing it twice has the same effect as doing it once.
- **Dead-letter queue (DLQ):** a holding queue for messages that could not be processed.
- **Poison message:** a message that always fails processing.
- **Backoff and jitter:** growing, randomised delays between retries to avoid synchronised storms.
- **Lease:** a time-limited claim on a resource, used in leader election.
- **Stamp:** a complete, repeatable copy of the application deployment.
- **Sidecar:** a helper process deployed beside the main application process.
- **Valet key:** a limited, temporary token that gives direct access to one resource.

## 16. Self-check questions and an exercise
1. Name the problem each of these solves: Strangler Fig, Claim Check, Circuit Breaker.
2. Why does Competing Consumers require idempotent handlers?
3. What is the difference between CQRS and Event Sourcing?
4. Why can adding retries at every layer make an outage worse?
5. When is an in-process rate limiter not enough?
6. Why should a Strangler Fig migration have an end date?

**Exercise.** An order system must (1) survive a payment provider that fails for minutes at a time, (2) accept 20 times its normal traffic during a flash sale, and (3) let a legacy ERP stay in place for another year. For each requirement choose the patterns, draw one diagram showing all of them, say what each costs, and list the three metrics you would alert on.

**Answers.** 1) Strangler Fig: replace a legacy system gradually behind a facade. Claim Check: messages too large for the broker, so send a reference. Circuit Breaker: stop hammering a failing dependency and fail fast. 2) Brokers deliver at least once and consumers may be retried, so the same message can be handled twice. Handlers must produce the same result the second time. 3) CQRS separates the models for writing and reading. Event Sourcing stores the sequence of events as the source of truth. They are independent and can be used apart. 4) Attempts multiply across layers (for example 3 x 3 x 3 = 27 calls), flooding an already struggling dependency. Retry at one chosen layer. 5) When there are several instances and the limit must be shared across them, or when abuse must be stopped before it reaches the app. Use a gateway or Front Door. 6) Otherwise both systems stay in production indefinitely, doubling cost and risk. Track remaining legacy traffic and set a retirement date. Exercise sketch: (1) Retry with jitter, Circuit Breaker, Bulkhead around the provider, with a queue-and-retry-later fallback. (2) Rate limiting at the gateway, Queue-Based Load Leveling with Competing Consumers autoscaled on queue age, Cache-Aside for the catalogue. (3) Strangler Fig facade with an Anti-Corruption Layer to the ERP. Metrics: breaker open duration, queue age, dead-letter count (also consider cache hit ratio and share of traffic still on legacy).

## 17. Further reading
- Azure Architecture Center, cloud design patterns catalog: [learn.microsoft.com/azure/architecture/patterns](https://learn.microsoft.com/azure/architecture/patterns) (web-checked)
- Azure Architecture Center changelog for new patterns such as Rate Limiting: [learn.microsoft.com/azure/architecture/changelog](https://learn.microsoft.com/azure/architecture/changelog) (web-checked)
- Gregor Hohpe and Bobby Woolf, *Enterprise Integration Patterns* and the site [enterpriseintegrationpatterns.com](https://enterpriseintegrationpatterns.com) (verify)
- Chris Richardson, [microservices.io](https://microservices.io) pattern language (verify)
- Martin Kleppmann, *Designing Data-Intensive Applications*, O'Reilly (verify the current edition)
- YARP documentation on [learn.microsoft.com](https://learn.microsoft.com) and [github.com/microsoft/reverse-proxy](https://github.com/microsoft/reverse-proxy) (verify)
- Azure Service Bus .NET client documentation, ServiceBusProcessor (verify)

## 18. Gaps identified and filled
**Also covered:** a problem-first catalogue of about forty patterns, selection flow, seven diagrams, seven C# examples, a combined reference design and a conflicts table. **Not covered here:** full Event Sourcing implementation, Geode and Stamps IaC, multi-agent orchestration patterns beyond a pointer. **Verify:** YARP route `Order` behaviour, HybridCache API and first supporting .NET version, Service Bus processor option names, all links.

---
**Previous:** [Circuit breakers, resilience, DR](14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md) · **Next:** [Security and trust boundaries](16-Security-and-Trust-Boundaries.md) · [Learning path](../LEARNING-PATH.md)
