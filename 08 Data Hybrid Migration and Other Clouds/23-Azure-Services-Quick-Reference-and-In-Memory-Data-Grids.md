# 23 Azure services quick reference for architects, with in-memory data grids

**Step 135 of 219** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 3 h


> Information reflects December 2026. Written from stable platform knowledge and the load-balancing and messaging guidance reviewed earlier; Azure features, tiers, limits and CLI names marked "verify" were not web-checked this round. No prices or limits are stated: check current pricing and quotas. A lookup companion to the rest of this learning set. Interpretation note: you wrote 'DataGrid'; I have taken it to mean the **in-memory data grid** idea (Redis and similar) and also covered Event Grid in [Azure messaging and eventing: Event Grid, Event Hubs, Service Bus](../06%20Integration%20and%20Microservices/01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md). If you meant a different product (for example a UI data-grid component or Azure Data Explorer), open an issue or pull request to add it.

## 1. Title and learning goals
- Look up any common Azure service: what it is, when to use it, and the AWS and GCP equivalent.
- Understand in-memory data grids and caching patterns, and how Azure Managed Redis fits.
- Fill vocabulary gaps quickly before interviews and design reviews.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
None. Use as a reference alongside [Cloud fundamentals](../01%20Start%20Here/01-Cloud-Fundamentals-and-Shared-Responsibility.md) and the [service map](22-Azure-AWS-GCP-Service-Map-and-Choosing-a-Cloud.md).

## 4. Why
Architects are expected to recognise 150+ service names and place each in one sentence. Gaps show up in interviews ('what is the difference between Event Grid and Service Bus?') and workshops. This page is a compact map; follow the links for depth.

## 5. What it is
**How to read it.** Each row: what it is in plain words, when you reach for it, and AWS/GCP equivalent. Grouped by category. Names and tiers change often: verify before committing a design.

**Compute and apps**
| Azure service | In plain words | Use when | AWS | GCP |
|---|---|---|---|---|
| Virtual Machines | Rentable servers with full OS control | Lift-and-shift, special software | EC2 | Compute Engine |
| App Service | Managed hosting for web apps and APIs | Standard web apps, little ops | Elastic Beanstalk, Amazon ECS Express Mode | App Engine, Cloud Run |
| Functions | Run small code on events, pay per use | Glue, triggers, light APIs | Lambda | Cloud Run functions |
| Container Apps | Serverless containers with KEDA scaling | Microservices, workers, jobs ([Azure Container Apps deep dive](../07%20Containers%20Delivery%20and%20DevSecOps/04-Azure-Container-Apps-Deep-Dive.md)) | Amazon ECS Express Mode, Fargate | Cloud Run |
| AKS | Managed Kubernetes | Platform teams needing Kubernetes | EKS | GKE |
| Batch | Large parallel compute jobs | HPC, rendering, simulations | AWS Batch | Batch |
| Logic Apps | Low-code workflows and connectors | Integration, approvals | Step Functions, AppFlow | Workflows, Application Integration |

**Networking and edge**
| Azure service | In plain words | Use when | AWS | GCP |
|---|---|---|---|---|
| Virtual Network | Your private network | Always | VPC | VPC |
| Front Door | Global web entry with CDN and WAF | Global web apps ([Traffic management, gateways and networking primer](../06%20Integration%20and%20Microservices/13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md)) | CloudFront + Global Accelerator | Global Application LB + Cloud CDN |
| Application Gateway | Regional web load balancer with WAF | Regional L7 routing | ALB + WAF | Regional Application LB |
| Load Balancer | Layer 4 balancer | TCP/UDP tiers | NLB | Network LB |
| Traffic Manager | DNS-based routing | DNS failover, non-web | Route 53 policies | Cloud DNS routing |
| API Management | API gateway and portal | Publishing APIs | API Gateway | Apigee, API Gateway |
| Azure DNS / Private DNS | Name resolution | Always | Route 53 | Cloud DNS |
| Private Link | Private access to PaaS | Keep traffic off the internet | PrivateLink | Private Service Connect |
| Azure Firewall | Managed network firewall | Hub egress/ingress control | Network Firewall | Cloud Firewall |
| Bastion | Browser SSH/RDP without public IPs | Admin access | Session Manager | IAP TCP forwarding |
| ExpressRoute / VPN Gateway | Private line / encrypted tunnel to on-premises | Hybrid | Direct Connect / Site-to-Site VPN | Interconnect / Cloud VPN |
| Virtual WAN | Managed hub networking | Many branches and VNets | Transit Gateway | Network Connectivity Center |
| SignalR / Web PubSub | Managed real-time messaging | Live updates ([Real-time communication: simplex, duplex, SSE, WebSockets](../06%20Integration%20and%20Microservices/14-Real-Time-Communication-Simplex-Duplex-SSE-and-WebSockets.md)) | AppSync, API Gateway WebSocket | Firebase listeners |

**Messaging and integration**
| Azure service | In plain words | Use when | AWS | GCP |
|---|---|---|---|---|
| Event Grid | Routes events to handlers | React to events ([Azure messaging and eventing: Event Grid, Event Hubs, Service Bus](../06%20Integration%20and%20Microservices/01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md)) | EventBridge | Eventarc |
| Event Hubs | High-volume event streaming | Telemetry, logs | Kinesis, MSK | Pub/Sub, Kafka |
| Service Bus | Reliable enterprise messaging | Commands, workflows | SQS/SNS, MQ | Pub/Sub |
| Storage Queues | Simple cheap queue | Basic work backlog | SQS | Cloud Tasks |
| Data Factory / Fabric pipelines | Data movement and orchestration | ETL/ELT | Glue, Step Functions | Data Fusion, Composer |

**Data and analytics**
| Azure service | In plain words | Use when | AWS | GCP |
|---|---|---|---|---|
| Azure SQL Database | Managed SQL Server | Relational, Microsoft stack | RDS SQL Server, Aurora | Cloud SQL |
| PostgreSQL / MySQL Flexible Server | Managed open-source relational | Open-source apps, pgvector | RDS/Aurora | Cloud SQL, AlloyDB |
| Cosmos DB | Global multi-model NoSQL | Low-latency global apps | DynamoDB | Firestore, Bigtable, Spanner |
| Blob Storage / ADLS Gen2 | Object storage / data lake | Files, lakes, backups | S3 | Cloud Storage |
| Managed Redis | In-memory data store and cache | Caching, sessions, queues | ElastiCache, MemoryDB | Memorystore |
| Azure AI Search | Search with vector and hybrid | Search, RAG | OpenSearch, Kendra | Vertex AI Search |
| Microsoft Fabric | Unified analytics (lakehouse, warehouse, BI) | Enterprise analytics | Redshift + Glue + QuickSight | BigQuery + Looker |
| Synapse | Earlier analytics service: supported, but Microsoft points new work to Fabric | Existing estates | Redshift | BigQuery |
| Databricks | Spark lakehouse platform | Large-scale data and ML | EMR, Databricks | Dataproc, Databricks |
| Azure Data Explorer | Fast analytics on logs and time series (Kusto) | Telemetry analytics | Timestream, OpenSearch | BigQuery |
| Stream Analytics | SQL over streams | Simple streaming | Kinesis Analytics | Dataflow |

**Identity, security, governance**
| Azure service | In plain words | Use when | AWS | GCP |
|---|---|---|---|---|
| Entra ID | Identity and SSO | Always ([SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](../04%20APIs%20Identity%20and%20Security/11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md)) | IAM Identity Center, Cognito | Cloud Identity |
| Key Vault | Secrets, keys, certificates | Any secret | Secrets Manager, KMS | Secret Manager, Cloud KMS |
| Defender for Cloud | Security posture and threat protection | Cloud security | Security Hub, GuardDuty | Security Command Center |
| Sentinel | Cloud SIEM/SOAR | Security operations | Security Lake, Detective | Chronicle |
| Azure Policy | Enforce rules on resources | Governance | SCPs, Config | Organisation Policy |
| Purview | Data governance and catalogue | Compliance, lineage | Macie, DataZone | Dataplex |
| Managed identities | Secret-free app identities | Service-to-service | IAM roles | Service accounts |

**Operations and delivery**
| Azure service | In plain words | Use when | AWS | GCP |
|---|---|---|---|---|
| Azure Monitor / Log Analytics / Application Insights | Metrics, logs, traces | Observability ([Azure Monitor and observability](../05%20Building%20Applications/07-Azure-Monitor-and-Observability-in-Practice.md)) | CloudWatch, X-Ray | Cloud Operations |
| Azure DevOps / GitHub Actions | Repos, pipelines, boards | CI/CD ([CI/CD and deployment strategies](../02%20Core%20Azure/07-CI-CD-and-Deployment-Strategies.md)) | CodePipeline | Cloud Build |
| Bicep / ARM / Terraform | Infrastructure as code | Repeatable environments ([IaC: Bicep and Terraform](../02%20Core%20Azure/06-Infrastructure-as-Code-Bicep-and-Terraform.md)) | CloudFormation, CDK | Deployment Manager (verify), Terraform |
| Azure Backup / Site Recovery | Backup and disaster recovery | DR ([Well-Architected and disaster recovery](../02%20Core%20Azure/10-Well-Architected-Framework-and-Disaster-Recovery.md)) | AWS Backup, Elastic DR | Backup and DR |
| Cost Management / Advisor | Cost and best-practice advice | FinOps ([Cost management and FinOps](../02%20Core%20Azure/08-Cost-Management-and-FinOps.md)) | Cost Explorer, Trusted Advisor | Billing, Recommender |
| Azure Arc | Manage non-Azure resources from Azure | Hybrid and multi-cloud | Systems Manager hybrid, ECS Anywhere | Anthos / GKE Enterprise |
| Resource Graph | Query all resources at scale | Inventory | AWS Config, Resource Explorer | Cloud Asset Inventory |

**AI**
| Azure service | In plain words | Use when | AWS | GCP |
|---|---|---|---|---|
| Microsoft Foundry | Platform for models, agents, evaluation | Build AI apps ([AI tool map](../10%20Agents%20and%20AI%20Architecture/27-Modern-AI-Ecosystem-Tool-Map.md)) | Bedrock | Vertex AI |
| Azure OpenAI | OpenAI models on Azure | Enterprise LLM use | Bedrock | Vertex AI |
| Content Safety | Filter harmful content and attacks | Guardrails | Bedrock Guardrails | Model Armor (verify) |
| Document Intelligence | Extract data from documents | OCR, forms | Textract | Document AI |

**In-memory data grids (interpretation of 'DataGrid').**
An **in-memory data grid (IMDG)** keeps data in the RAM of a cluster of machines, partitioned (split) and replicated (copied) for speed and resilience. It gives microsecond to low-millisecond reads, shared state across app instances, and sometimes compute on the data. Products: Redis (Azure Managed Redis), Hazelcast, Apache Ignite, Infinispan (Red Hat Data Grid), Oracle Coherence. **Caching** is the most common use; IMDGs go further as a fast primary store for sessions, leaderboards and counters.

**Redis service status [web-checked, December 2026]:** Azure Cache for Redis is retiring. The Enterprise and Enterprise Flash tiers retire first, on 31 March 2027; Basic, Standard and Premium retire on 30 September 2028 ([retirement FAQ](https://learn.microsoft.com/azure/azure-cache-for-redis/retirement-faq)). Azure Managed Redis replaces them; plan new designs on Managed Redis (verify tier names and features).

## 6. How it works
**1. Cache-aside (most common).**
![Animated diagram: 6. How it works](../images/08-23-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant App
    participant Cache as In-memory grid or Redis
    participant DB as Database
    App->>Cache: GET product:42
    alt hit
        Cache-->>App: value
    else miss
        Cache-->>App: nothing
        App->>DB: SELECT product 42
        DB-->>App: row
        App->>Cache: SET product:42 with TTL
    end
```

</details>
**2. Caching patterns.**
| Pattern | How | Good for | Risk |
|---|---|---|---|
| Cache-aside | App loads on miss | Read-heavy data | Stale data until TTL |
| Read-through | Cache loads itself on miss | Simplicity | Needs cache provider support |
| Write-through | Writes go to cache and DB together | Consistency | Slower writes |
| Write-behind | Write to cache, DB later | Very fast writes | Data loss risk |
| Session store | User sessions in cache | Stateless web tier | Cache is now critical |
| Distributed lock / rate limiter | Atomic counters and expiries | Throttling, coordination | Clock and failover edge cases |

**3. How a data grid scales.**
![Animated diagram: 6. How it works](../images/08-23-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    App1[App instance] --> Router[Client hashes key to a shard]
    App2[App instance] --> Router
    Router --> N1[Node 1: shards A, B + replica of C]
    Router --> N2[Node 2: shards C, D + replica of A]
    Router --> N3[Node 3: shards E, F + replica of D]
```

</details>
Keys are hashed to partitions; each partition has a primary and replicas; if a node fails a replica is promoted.

**4. How to pick the right Azure service quickly.**
![Animated diagram: 6. How it works](../images/08-23-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    N[Need] --> A{Run code?}
    A -->|yes| B{Containers?}
    B -->|yes, no k8s admin| C[Container Apps]
    B -->|yes, need k8s| D[AKS]
    B -->|no, web app| E[App Service]
    B -->|no, event snippet| F[Functions]
    A -->|no| G{Store data?}
    G -->|relational| H[SQL Database or PostgreSQL]
    G -->|global NoSQL| I[Cosmos DB]
    G -->|files| J[Blob or Data Lake]
    G -->|fast cache| K[Managed Redis]
    G -->|search| L[AI Search]
    A -->|no| M{Move data or signals?}
    M -->|reactions| N2[Event Grid]
    M -->|streams| O[Event Hubs]
    M -->|reliable commands| P[Service Bus]
    M -->|live to browsers| Q[SignalR or Web PubSub]
```

</details>

### In short: notifications and communication services
| Service | Purpose | AWS | GCP or other |
|---|---|---|---|
| **Azure Notification Hubs** | Push messages to many mobile devices | SNS mobile push | Firebase Cloud Messaging |
| **Azure Communication Services** | Email, SMS, voice and video inside your app | SES, End User Messaging, Chime SDK | Twilio |

Send through a queue, store user choices (channel, quiet hours, consent) and make each message safe to retry, so that nobody is told twice.

## 7. Need and when to use it
**Use this document** when a service name is unfamiliar, when mapping an Azure design to AWS or GCP, and when revising before an interview. **Use an in-memory grid** for hot read-mostly data, session state, rate limiting, leaderboards and as a fast shared layer; **avoid** it as the only copy of important data, for large cold datasets (cost), or when the database is already fast enough and simpler.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| In-memory data store | Azure Managed Redis | ElastiCache, MemoryDB | Memorystore for Redis/Valkey (verify) | Redis, Valkey, Hazelcast, Ignite, Infinispan, Memcached |
| Distributed cache in .NET apps | IDistributedCache with Redis; HybridCache (verify) | ElastiCache clients | Memorystore clients | NCache, Garnet |
| Session store | Managed Redis, Cosmos DB | ElastiCache, DynamoDB | Memorystore, Firestore | Redis |
| CDN cache | Front Door | CloudFront | Cloud CDN | Cloudflare, Fastly |
| Query result cache | Redis, Azure SQL read replicas, Fabric caching | ElastiCache, Aurora read replicas | Memorystore, AlloyDB read pools | Varnish, application cache |

**Choose Azure Managed Redis** for caching and fast shared state on Azure; **choose Cosmos DB or SQL read replicas** when you need durable, queryable data rather than cache; **choose a Front Door/CDN cache** for static and cacheable HTTP content. Use Hazelcast or Ignite only if you need compute-on-data features beyond Redis.

## 9. How to use it (hands-on, Azure first)
1. **Create a Managed Redis instance** (check current SKU names), connect with Entra ID authentication where supported or a placeholder key `<redis-key>` stored in Key Vault.
2. **Implement cache-aside** in a small API: read from cache, on miss read from a database and set a TTL of 60 seconds.
3. **Measure:** compare response time with and without cache across 1,000 requests.
4. **Invalidate:** update a record and delete its key; test stale reads before and after.
5. **Rate limiter:** implement a fixed-window counter with `INCR` and `EXPIRE`.
6. **Failure test:** stop the cache and prove the app degrades gracefully to the database (and protect the database from a stampede with request coalescing).
7. **Reference practice:** make your own 20-row cheat sheet of services you will meet in your next project and fill the AWS/GCP columns without looking.
- AWS: ElastiCache; GCP: Memorystore.

## 10. Architecture patterns and a reference scenario
**Reference scenario: product catalogue with cache.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-23-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[Users] --> FD[Front Door CDN cache for images and static pages]
    FD --> API[Catalogue API on Container Apps]
    API --> R[(Managed Redis: hot products, sessions)]
    API --> DB[(Cosmos DB or SQL)]
    DB -->|change feed or events| Inv[Cache invalidation worker] --> R
```

</details>
Patterns: *cache-aside with TTL plus event-driven invalidation*, *multi-layer caching (CDN, app, database)*, *stampede protection*, *graceful degradation*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Cache outage must not stop the app; replicate and use zone redundancy; avoid cache as sole source of truth. |
| Security | Private endpoints, Entra authentication, TLS, no keys in code, encrypt data, careful with caching personal data. |
| Cost Optimization | Memory is costly: cache only hot data, set TTLs, size right, compare with scaling the database; check current pricing. |
| Operational Excellence | Monitor hit ratio, evictions, memory, latency; alert on failovers; automate with IaC. |
| Performance Efficiency | Hit ratio and key design drive performance; avoid large values and hot keys; use pipelining. |

## 12. Security, governance and cost
Do not cache secrets or sensitive personal data without need and expiry; isolate tenants' keys; secure the network path; rotate access keys or use identity authentication; log access; plan for cache poisoning (validate what you store).

## 13. Common pitfalls and anti-patterns
- Treating the cache as a database.
- No TTL or invalidation strategy.
- Cache stampede after expiry.
- Hot keys on a single shard.
- Using a deprecated Redis tier for new designs.
- Memorising names without understanding the problem each service solves.

## 14. Solution Architect decision lens
**Trade-offs:** speed vs consistency and cost: caches make systems fast but add staleness and another failure point. **Stakeholder questions:** What is the read/write ratio? How stale can data be? What happens if the cache is empty or down? Which service solves the problem with the least moving parts? **Checklist:** [ ] service choice justified against the quick reference [ ] cache pattern chosen [ ] TTL and invalidation [ ] failure behaviour [ ] security of cached data [ ] hit-ratio metric.

## 15. Glossary
- **In-memory data grid:** data spread over the memory of many machines, with computing beside it.
- **Cache:** a fast copy of data that is used often.
- **TTL:** how long a value is kept before it expires.
- **Eviction:** removing items to make room.
- **Hit ratio:** the share of requests answered from the cache.
- **Cache-aside:** look in the cache first, then in the database, and store the result.
- **Write-through:** write to the cache and the database together.
- **Write-behind:** write to the cache now and to the database later.
- **Shard:** one part of data that is split over several servers.
- **Replica:** one running copy.
- **Stampede:** many requests rebuild the same expired item at once.
- **Hot key:** one key that gets far more traffic than the others.
- **Redis:** the best-known in-memory store.
- **Valkey:** an open-source continuation of Redis.
- **Hazelcast:** a data grid product.
- **Ignite:** an open-source data grid from Apache.
- **Infinispan:** an open-source data grid from Red Hat.

## 16. Self-check questions and an exercise
1. What is an in-memory data grid and how does it differ from a database?
2. Explain cache-aside in three sentences.
3. Which Azure service replaces Azure Cache for Redis Basic/Standard/Premium?
4. Which Azure service would you pick for live push to browsers?
5. Match: Event Hubs, Event Grid, Service Bus to one use each.
6. What is a cache stampede?

**Exercise.** Without looking, write the Azure service, AWS equivalent and GCP equivalent for twenty capabilities of your choice, then check against this table and list your misses.

**Answers.** 1) A cluster that keeps partitioned and replicated data in RAM for very fast shared access; databases persist and query durable data. 2) App checks the cache; on miss it reads the database and stores the result with a TTL; later reads hit the cache. 3) Azure Managed Redis (plan by 30 Sep 2028; Enterprise tiers by 31 Mar 2027). 4) SignalR Service or Web PubSub. 5) Event Hubs: telemetry stream; Event Grid: reactions to events; Service Bus: reliable commands. 6) Many requests hit the database at once when a popular key expires. Exercise: aim for 16 of 20 correct.

## 17. Further reading
- [learn.microsoft.com/azure/redis](https://learn.microsoft.com/azure/redis) (verify), Azure Architecture Center: [Cache-aside pattern](https://learn.microsoft.com/azure/architecture/patterns/cache-aside) (verify)
- [learn.microsoft.com/azure/architecture/guide/technology-choices](https://learn.microsoft.com/azure/architecture/guide/technology-choices) (verify)
- Redis documentation ([redis.io](https://redis.io))

## 18. Gaps identified and filled
**Also covered:** a categorised Azure/AWS/GCP quick reference, in-memory data grid concept and caching patterns, Redis retirement note, service-picking flowchart, and a self-test.

---
**Stage 8 checkpoint.** Choose a migration approach for five old systems, and map the design to AWS or GCP on one page.

**Previous:** [Azure, AWS and GCP service map and choosing a cloud](22-Azure-AWS-GCP-Service-Map-and-Choosing-a-Cloud.md) · **Next:** [When to use AI, and when something simpler is better](../09%20AI%20Foundations%20and%20RAG/01-When-to-Use-AI.md) · [Learning path](../LEARNING-PATH.md)
