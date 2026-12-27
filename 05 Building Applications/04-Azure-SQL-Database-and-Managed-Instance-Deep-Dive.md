# 04 Azure SQL deep dive: Database, Managed Instance, SQL on VM, tiers, resilience and security

**Step 64 of 204** · [Stage 5: Building applications](../LEARNING-PATH.md#stage-5-building-applications) · about 5 h


> Information reflects December 2026. **Web-checked (Dec 2026):** Azure SQL purchasing models and service tiers on Microsoft Learn. Hardware generations, limits and regional availability change often and are marked "verify". No prices or limits are stated: check current pricing and the service limits pages. Deepens the relational row in [Storage and data services](../02%20Core%20Azure/05-Storage-and-Data-Services-Choices.md).

## 1. Title and learning goals
- Choose between SQL Server on a VM, Azure SQL Managed Instance and Azure SQL Database, and justify it.
- Explain the two purchasing models and the service tiers, and size a database without guessing.
- Design for high availability, disaster recovery, security and cost on Azure SQL, with AWS and GCP equivalents.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[SQL](../01%20Start%20Here/04-SQL-and-Relational-Databases-MySQL.md) and [Data modelling](../03%20System%20Design/05-Data-Modelling-and-Database-Choice.md).

## 4. Why
Relational data sits under most Microsoft-stack systems, and the SQL choice drives cost, availability and migration effort more than almost any other decision. 'Azure SQL' is three products with different compatibility and operational models, and architects are expected to pick the right one and defend it in a design review.

## 5. What it is
**Hotel analogy (novice).** *SQL Server on a VM* = renting an empty flat: you own everything, including the plumbing. *SQL Managed Instance* = a serviced apartment: almost the same layout as your old flat, but the building handles maintenance. *Azure SQL Database* = a hotel room: you get a room and the hotel runs everything; some of your old furniture will not fit.

**The three deployment options.**
| | SQL Server on Azure VM | **SQL Managed Instance** | **Azure SQL Database** |
|---|---|---|---|
| Model | IaaS | PaaS, instance-scoped | PaaS, database-scoped |
| You patch the OS and SQL | Yes | No | No |
| Surface area | Everything, including SQL Agent, FileStream, Analysis Services on the same VM | Near-full instance surface: SQL Agent, cross-database queries, Service Broker, CLR, linked servers (verify current list) | Single database or elastic pool; no SQL Agent, no cross-database queries by default |
| Typical use | Lift-and-shift with OS-level dependencies, or versions not supported in PaaS | Lift-and-shift of an on-premises instance with minimal code change | New applications, SaaS, microservices |
| Deployment unit | VM | Instance inside a VNet subnet | Database or elastic pool, usually under a logical server |

**Purchasing models [Web-checked].** Azure SQL Database has two: the **vCore** model (recommended) and the **DTU** model.
- **vCore** lets you choose vCores, memory, and storage amount and speed separately, and it is the model that allows **Azure Hybrid Benefit for SQL Server**. Costs depend on service tier, hardware configuration, compute resources, reserved database storage and actual backup storage.
- **DTU** bundles compute, storage and I/O into one blended unit. Its tiers are **Basic, Standard and Premium**, each with a fixed amount of included storage, a fixed backup retention and a fixed price. It is also available for elastic pools.
- Converting between the two is an online operation (verify downtime expectations).

**vCore service tiers [Web-checked].**
| Tier | What it is | Storage architecture | Pick it when |
|---|---|---|---|
| **General Purpose** | Budget-oriented, balanced compute and storage | Remote premium storage; compute and storage separated | Most business workloads, cost-sensitive |
| **Business Critical** | Highest resilience and lowest I/O latency | Local SSD, with three extra high-availability replicas allocated automatically, giving fast failover; the only tier with in-memory OLTP | Latency-sensitive OLTP, strict RTO, need for a free readable replica |
| **Hyperscale** (SQL Database only) | Independently scalable compute and storage, up to 128 TB, with a serverless compute option and no SQL licence fee in its pricing | Distributed page servers and a log service | Large or fast-growing databases, fast restores, many read replicas |

Microsoft's own SQL Database FAQ now positions **Hyperscale as the recommended tier for most business workloads** on price and performance, with General Purpose for less demanding ones (verify how this reads on the current page, since the tier guidance has been shifting).

**Compute tiers.** *Provisioned* (you pay for the compute you allocate, running or not) or *serverless* (compute scales automatically between a minimum and maximum vCore setting and can pause when idle; you pay per second of use). Serverless suits intermittent and unpredictable workloads; it adds a resume delay after a pause.

**Grouping options.** *Single database* (its own resources). *Elastic pool* (many databases share a pool of resources: ideal for SaaS where each tenant has a database and peaks do not coincide). *Managed Instance pools* (verify availability).

## 6. How it works
**1. Choosing the deployment option.**
![Animated diagram: 6. How it works](../images/05-04-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Existing or new SQL workload] --> Q1{New application?}
    Q1 -->|yes| Q2{Needs instance features such as SQL Agent or cross-database queries?}
    Q2 -->|no| DB[Azure SQL Database: single or elastic pool]
    Q2 -->|yes| MI[SQL Managed Instance]
    Q1 -->|no, migrating| Q3{Does it need OS access, a specific SQL build, or unsupported features?}
    Q3 -->|yes| VM[SQL Server on Azure VM]
    Q3 -->|no| Q4{Instance-level dependencies: Agent jobs, linked servers, Service Broker, CLR?}
    Q4 -->|yes| MI
    Q4 -->|no| DB
```

</details>
**2. Choosing a tier.**
![Animated diagram: 6. How it works](../images/05-04-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    T[Picked Azure SQL Database] --> P{vCore or DTU?}
    P -->|new design, want Hybrid Benefit and control| V[vCore]
    P -->|small, simple, bundled billing| D[DTU: Basic, Standard, Premium]
    V --> H{Database large or growing fast, or need fast restore and many read replicas?}
    H -->|yes| HS[Hyperscale]
    H -->|no| B{Low latency OLTP, strict RTO, in-memory OLTP?}
    B -->|yes| BC[Business Critical]
    B -->|no| GP[General Purpose]
    GP --> SV{Traffic intermittent with idle periods?}
    SV -->|yes| SRV[Serverless compute tier]
    SV -->|no| PRV[Provisioned compute]
```

</details>
**3. High availability inside a region.**
![Animated diagram: 6. How it works](../images/05-04-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph GPt[General Purpose]
        GPC[Stateless compute node] --> GPS[(Remote premium storage)]
        GPC -.node fails: new node attaches to the same storage.-> GPC2[Replacement node]
    end
    subgraph BCt[Business Critical]
        BCP[Primary replica with local SSD] --> R1[Secondary replica]
        BCP --> R2[Secondary replica]
        BCP --> R3[Readable secondary]
    end
```

</details>
General Purpose recovers by attaching a new compute node to the same remote storage; Business Critical keeps a cluster of replicas, which is why it fails over faster and costs roughly two to three times more.

**4. Business continuity across regions.**
![Animated diagram: 6. How it works](../images/05-04-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    App[Application] --> L[Listener or failover group endpoint]
    L --> P[Primary: region A]
    P -->|active geo-replication, asynchronous| S[Secondary: region B, readable]
    P --> B1[Automated backups: point-in-time restore]
    B1 --> LTR[Long-term retention: weekly, monthly, yearly]
    P -.region outage.-> FO{Failover group}
    FO -->|automatic or manual failover, endpoint follows| S
```

</details>
| Mechanism | What it gives you | Watch out for |
|---|---|---|
| Automated backups + point-in-time restore | Recovery to a point inside the retention window | Restore time grows with database size, except Hyperscale which restores fast |
| Long-term retention | Weekly, monthly, yearly copies for years | Compliance driven; adds storage cost |
| Active geo-replication | Up to four readable secondaries in other regions | Asynchronous: expect some data loss on an unplanned failover |
| Auto-failover groups | A listener endpoint that moves to the secondary, so the connection string does not change | Read the current RPO and RTO commitments; failover is not instant |
| Zone redundancy | Survives a datacentre failure within a region | Availability varies by tier and region: verify |

**5. Where a connection actually goes.**
![Animated diagram: 6. How it works](../images/05-04-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant App
    participant DNS
    participant GW as Azure SQL gateway
    participant Node as Database node
    App->>DNS: resolve myserver.database.windows.net
    DNS-->>App: gateway address, or private IP if Private Link is used
    App->>GW: connect, TLS
    alt Redirect policy
        GW-->>App: address of the node
        App->>Node: connect directly, lower latency
    else Proxy policy
        GW->>Node: gateway forwards all traffic
    end
```

</details>
Connection policy matters: *Redirect* gives lower latency but needs a wider port range open; *Proxy* works through restrictive firewalls at the cost of latency (verify the current port ranges).

**6. Security layers.**
![Animated diagram: 6. How it works](../images/05-04-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    N[Network: Private Endpoint, firewall rules, deny public access] --> I[Identity: Entra ID authentication, managed identity, no SQL logins where possible]
    I --> A[Authorisation: database roles, row-level security]
    A --> D[Data: Transparent Data Encryption, Always Encrypted, dynamic data masking]
    D --> M[Monitoring: auditing to Log Analytics, Defender for SQL, vulnerability assessment]
```

</details>
- **Transparent Data Encryption (TDE)** encrypts data at rest and is on by default; you can bring your own key from Key Vault.
- **Always Encrypted** encrypts chosen columns so that the database engine never sees plaintext; the key lives with the client. It limits which operations work on those columns (verify current support for ranges and joins).
- **Dynamic data masking** hides values from unprivileged readers at query time; it is a presentation control, not a security boundary.
- **Row-level security** filters rows by predicate function, commonly used for multi-tenant databases.

## 7. Need and when to use it
**Use Azure SQL Database** for new applications, SaaS with a database per tenant (elastic pools), and anything that does not need instance features. **Use Managed Instance** when migrating an existing instance that relies on SQL Agent, cross-database queries, Service Broker, CLR or linked servers, and you want to stop patching. **Use SQL Server on a VM** when you need OS access, an unsupported feature or version, or a third-party product that requires a full instance. **Avoid** Business Critical as a default (it is the expensive tier), DTU for anything new (vCore gives Hybrid Benefit and clearer sizing), and avoid designing cross-region failover as an afterthought.

**Sizing without guessing.**
1. Collect a baseline from the current system: CPU, memory, I/O per second, throughput, database size, growth rate, peak concurrency.
2. Map to a tier using the shape of the workload, not the headline numbers: I/O latency sensitivity points to Business Critical; size and growth point to Hyperscale.
3. Start one step smaller than your instinct and scale up; scaling is online for most changes (verify).
4. Use serverless where the load is bursty with genuine idle time.
5. Re-check after two weeks against real metrics (Query Store, Azure Monitor).

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Managed relational SQL Server | Azure SQL Database, SQL Managed Instance, SQL Server on Azure VM | RDS for SQL Server (no Managed Instance equivalent; RDS Custom for OS access) | Cloud SQL for SQL Server | SQL Server on any VM, Rackspace or other hosting |
| Managed PostgreSQL and MySQL | Azure Database for PostgreSQL and MySQL Flexible Server | RDS and Aurora PostgreSQL/MySQL | Cloud SQL, AlloyDB for PostgreSQL | Self-hosted, Crunchy, Neon |
| Scale-out relational | Hyperscale; Azure Cosmos DB for PostgreSQL (Citus) | Aurora, Aurora Limitless (verify) | Spanner, AlloyDB | CockroachDB, Yugabyte, Vitess |
| Cross-region failover | Auto-failover groups, active geo-replication | RDS Multi-AZ plus cross-Region read replicas, Aurora Global Database | Cloud SQL cross-region replicas, Spanner multi-region | Log shipping, Always On availability groups |
| Column-level encryption | Always Encrypted, with secure enclaves (verify) | No direct equivalent; client-side encryption | No direct equivalent; client-side encryption | Application-level encryption libraries |
| Database threat protection | Microsoft Defender for SQL, vulnerability assessment, auditing | GuardDuty RDS Protection, Database Activity Streams | Security Command Center, Cloud SQL audit logs | Imperva, third-party DAM |
| Migration tooling | Azure Database Migration Service, Data Migration Assistant, SQL Server Migration Assistant | DMS, SCT | Database Migration Service | Native backup and restore, Attunity |

**Choose Azure** when the estate is SQL Server: Managed Instance has no real equivalent elsewhere and is the shortest path off an on-premises instance, and Azure Hybrid Benefit converts existing licences with Software Assurance into Azure savings. **Choose AWS** for Aurora PostgreSQL or MySQL where the application is portable and you want that performance profile. **Choose GCP** for Spanner when you genuinely need global strong consistency at scale. For new applications with no SQL Server dependency, PostgreSQL on any of the three is the most portable relational choice.

## 9. How to use it (hands-on, Azure first)
1. **Create a logical server and a database** in the General Purpose vCore tier with serverless compute; set the minimum and maximum vCores and an auto-pause delay. Placeholders only: `<server-name>`, `<db-name>`.
2. **Lock it down:** turn off public network access, create a Private Endpoint, add the Private DNS zone `privatelink.database.windows.net`, and confirm from a VM that the name resolves to a private IP.
3. **Use identity, not passwords:** set an Entra ID admin on the server, give your application's managed identity a database user and role, and connect without a connection-string password.
4. **Observe a scale operation:** record a baseline with Query Store, scale the database up one step and measure the gap in connectivity.
5. **Test restore:** perform a point-in-time restore to a new database at a timestamp five minutes ago, then compare row counts. Record the wall-clock time: this is your real RTO for data loss events.
6. **Build a failover group:** create a secondary in a second region, add it to a failover group, run a planned failover and confirm the application reconnects through the listener endpoint without a connection-string change.
7. **Elastic pool exercise:** create three databases, add them to a pool, and watch how a spike in one consumes shared resources.
8. **Security pass:** enable auditing to Log Analytics, run the vulnerability assessment, apply dynamic data masking to one column and row-level security to one table, then query as two different users.
- AWS: RDS SQL Server with Multi-AZ and a cross-Region read replica. GCP: Cloud SQL with a cross-region replica.

## 10. Architecture patterns and a reference scenario
**Reference scenario: multi-tenant SaaS on Azure SQL.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/05-04-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Users --> FD[Front Door with WAF]
    FD --> API[API on Container Apps]
    API -->|managed identity| Cat[(Catalog database: tenant to database map)]
    API --> Pool[Elastic pool]
    Pool --> T1[(Tenant A database)]
    Pool --> T2[(Tenant B database)]
    Pool --> T3[(Tenant C database)]
    Big[Large tenant] --> Ded[(Dedicated Business Critical database)]
    Pool -.geo-replication.-> DR[Secondary region pool]
    Pool --> Aud[Auditing to Log Analytics and Defender for SQL]
```

</details>
Patterns: *database per tenant in an elastic pool* with a *catalog* that maps tenant to database; *promote noisy tenants to dedicated databases*; *sharding* when one pool is not enough ([Sharding, partitioning, consistent hashing](../03%20System%20Design/09-Sharding-Partitioning-and-Consistent-Hashing.md)); *read-scale secondary* for reporting; *retry on transient faults* in every client.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Zone redundancy where available, failover groups with a tested runbook, point-in-time restore proven by drill, retry logic for transient faults in every client. |
| Security | Private Endpoint and no public access, Entra ID authentication with managed identity, TDE with customer-managed keys where required, Always Encrypted for the most sensitive columns, auditing to a SIEM, Defender for SQL. |
| Cost Optimization | Tier and compute size dominate the bill; Azure Hybrid Benefit applies in the vCore model; reservations and serverless auto-pause cut idle cost; elastic pools beat per-database provisioning for uneven SaaS load. Check current pricing. |
| Operational Excellence | Infrastructure as code for servers, databases and firewall rules; Query Store and automatic tuning; alerting on DTU/vCore saturation, deadlocks and failed connections; schema migrations in the pipeline. |
| Performance Efficiency | Index and query design first ([Indexing and connection pooling](../03%20System%20Design/06-Indexing-and-Connection-Pooling.md)); connection pooling; read-scale replicas for reporting; Business Critical for I/O latency; batch small writes. |

## 12. Security, governance and cost
Treat the connection string as a secret even when it holds no password; store it in Key Vault or App Configuration. Prefer Entra ID authentication and managed identities over SQL logins, and disable SQL authentication where policy allows. Apply least privilege with database roles rather than `db_owner`. Keep firewall rules narrow and prefer Private Link over IP allow-lists. Classify sensitive columns (Purview or built-in classification) and decide per column between masking, Always Encrypted and no storage at all. Retain audit logs according to policy, and verify restores regularly, because an untested backup is not a backup.

## 13. Common pitfalls and anti-patterns
- Choosing Business Critical for every production database because it sounds safer.
- Assuming a geo-secondary means zero data loss: geo-replication is asynchronous.
- No retry policy, so ordinary transient faults look like outages.
- Using DTU for a new design and losing Azure Hybrid Benefit.
- Treating dynamic data masking as encryption.
- Migrating to SQL Database when the application relies on SQL Agent jobs, then rebuilding them under pressure.
- Leaving public network access on with a wide firewall rule.
- Ignoring restore time for very large databases outside Hyperscale.

## 14. Solution Architect decision lens
**Trade-offs:** cost against resilience and compatibility: the tier decision is mostly a resilience purchase, and the deployment-option decision is mostly a compatibility purchase. **Stakeholder questions:** What is the real RPO and RTO, agreed with the business? Which instance features does the application use? How large will the data be in three years? Who owns schema changes? Which columns are sensitive enough to encrypt from the engine? **Checklist:** [ ] deployment option justified [ ] purchasing model and tier justified [ ] HA inside region and DR across regions designed and drilled [ ] private networking [ ] Entra ID authentication [ ] sensitive columns classified and protected [ ] Hybrid Benefit and reservations considered [ ] retry logic in clients.

## 15. Glossary
- **DTU:** one number that combines processor, memory and disk for a small Azure SQL database.
- **vCore:** a virtual processor; you choose the size directly.
- **General Purpose:** the balanced tier, with storage kept apart from compute.
- **Business Critical:** the tier with fast local disks and copies, for low delay.
- **Hyperscale:** the tier for very large databases that grow quickly.
- **Elastic pool:** several databases share one set of resources.
- **Serverless compute tier:** the database scales by itself and can pause when idle.
- **Auto-pause:** stopping compute after a quiet period; the first call afterwards is slow.
- **Geo-replication:** a copy of the database in another region.
- **Auto-failover group:** databases that switch region together, behind one address.
- **Point-in-time restore:** bringing a database back to a chosen moment.
- **Long-term retention:** backups that are kept for years.
- **TDE:** transparent data encryption: files and backups are encrypted on disk.
- **Always Encrypted:** data is encrypted in the client, so that even database administrators cannot read it.
- **Dynamic data masking:** hides part of a value in query results.
- **Row-level security:** each user sees only the rows that a rule allows.
- **Query Store:** keeps the history of queries and their plans.
- **Transient fault:** a short failure that goes away when you try again.
- **Azure Hybrid Benefit:** using licences you already own to pay less in Azure.
- **Managed Instance:** a nearly complete SQL Server, managed by Azure.
- **Logical server:** the name and settings shared by a group of databases.
- **Connection policy:** decides whether clients connect directly or through a gateway.

## 16. Self-check questions and an exercise
1. Name the three vCore service tiers and one reason to pick each.
2. Why does Business Critical fail over faster than General Purpose?
3. What does a failover group give you that active geo-replication alone does not?
4. When would you choose Managed Instance over Azure SQL Database?
5. Why is dynamic data masking not a security boundary?
6. Which purchasing model lets you apply Azure Hybrid Benefit?
7. What is the main risk of the serverless compute tier?

**Exercise.** Take an on-premises 400 GB SQL Server instance with 12 Agent jobs, two linked servers and a 15-minute RPO requirement. Choose a deployment option, tier, HA and DR design, and security controls. Write the decision with the trade-offs you accepted.

**Answers.** 1) General Purpose for balanced cost, Business Critical for low-latency OLTP and fast failover, Hyperscale for very large or fast-growing databases. 2) It keeps local-SSD replicas ready, where General Purpose must attach a new compute node to remote storage. 3) A listener endpoint that moves with the failover, so connection strings do not change, plus a failover policy. 4) When the application needs instance-level features such as SQL Agent, cross-database queries or linked servers. 5) It hides values at query time but the data is stored unmasked and a determined user can often infer or extract it. 6) vCore. 7) Resume latency after an auto-pause, which shows up as a slow first request. Exercise: Agent jobs and linked servers point to Managed Instance; 400 GB and a 15-minute RPO fit General Purpose with a failover group, or Business Critical if I/O latency matters; add Private Endpoint, Entra ID authentication, TDE, auditing; drill the failover and record the measured RTO.

## 17. Further reading
- [learn.microsoft.com/azure/azure-sql/database/purchasing-models](https://learn.microsoft.com/azure/azure-sql/database/purchasing-models) (web-checked)
- [learn.microsoft.com/azure/azure-sql/database/service-tiers-vcore](https://learn.microsoft.com/azure/azure-sql/database/service-tiers-vcore) and service-tiers-dtu (web-checked)
- [learn.microsoft.com/azure/azure-sql/glossary-terms](https://learn.microsoft.com/azure/azure-sql/glossary-terms) (web-checked)
- Azure SQL business continuity and high availability documentation (learn.microsoft.com, verify)
- Azure Architecture Center: multitenant SaaS database patterns (verify)

## 18. Gaps identified and filled
**Also covered:** the three deployment options, both purchasing models, all tiers, serverless and elastic pools, HA and DR mechanics with their trade-offs, connection policy, the security stack, sizing method, SaaS reference architecture, and AWS/GCP equivalents.

**See also:** [Data access: EF Core, Dapper, migrations, performance and resilience](05-Data-Access-with-EF-Core-and-Dapper.md) for EF Core against these services, including retry strategies and migrations.

---
**Previous:** [Design patterns and principles](03-Design-Patterns-and-Principles.md) · **Next:** [Data access: EF Core, Dapper, migrations, performance and resilience](05-Data-Access-with-EF-Core-and-Dapper.md) · [Learning path](../LEARNING-PATH.md)
