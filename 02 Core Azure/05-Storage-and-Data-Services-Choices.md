# 05 Azure storage and data services in depth: blobs, files, disks, redundancy, lifecycle, databases and analytics

**Step 16 of 218** · [Stage 2: Core Azure](../LEARNING-PATH.md#stage-2-core-azure) · about 5 h


> Information reflects December 2026. Azure SKU names, series letters, tier capabilities and limits change often: items marked "verify" were not checked against live documentation this round. No prices or limits are stated: use the pricing calculator and the service limits pages. Azure Cache for Redis Basic, Standard and Premium retire on 30 September 2028: use Azure Managed Redis for new work (checked earlier in this project). Database deep dives: [Azure SQL](../05%20Building%20Applications/04-Azure-SQL-Database-and-Managed-Instance-Deep-Dive.md) and [Cosmos DB](../05%20Building%20Applications/06-Azure-Cosmos-DB-Deep-Dive.md).

## 1. Title and learning goals
- Choose the right Azure storage service and access tier, and explain the redundancy options and what each survives.
- Protect data with soft delete, versioning, immutability, lifecycle rules and backup, and know the difference between them.
- Map a data requirement to the right database or analytics service, and design residency and retention deliberately.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
**Read first:** [Cloud fundamentals and shared responsibility](../01%20Start%20Here/01-Cloud-Fundamentals-and-Shared-Responsibility.md). **Later, to go deeper:** [Data modelling and database choice](../03%20System%20Design/05-Data-Modelling-and-Database-Choice.md) (step 29).

## 4. Why
Storage is where the data lives, where most of the compliance obligations sit and where silent cost growth happens. It is also the layer with the most look-alike options: four ways to store a file, five redundancy settings and three different things that all sound like backup.

## 5. What it is
**Warehouse analogy (novice).** *Blob storage* is a warehouse of boxes with labels: cheap, enormous, you fetch a whole box. *Files* is a shared filing cabinet several people open at once over the office network. *Disks* are the drive bolted inside one machine. *Queues* are the in-tray. *Tables* are a simple ledger. The *access tier* is whether a box sits by the door, in the back, or in deep off-site storage that takes hours to retrieve.

**Storage account services.**
| Service | Shape | Use for | Not for |
|---|---|---|---|
| **Blob** | Object storage, flat namespace with virtual folders | Images, documents, backups, logs, data lake, static sites | File locking, random writes in place |
| **Data Lake Storage Gen2** | Blob with a hierarchical namespace and POSIX-style access control lists | Analytics at scale, directory operations | Small transactional workloads |
| **Files** | SMB and NFS shares, mountable | Lift-and-shift of file shares, shared configuration, user profiles | Very high throughput analytics |
| **Disks** | Block storage attached to one VM (or shared disks) | Operating systems, databases on virtual machines | Sharing between many services |
| **Queues** | Simple message queue | Basic work backlogs ([Azure messaging and eventing: Event Grid, Event Hubs, Service Bus](../06%20Integration%20and%20Microservices/01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md)) | Ordering, transactions |
| **Tables** | Key-value and wide-column | Simple lookups, cheap telemetry | Queries across partitions |
| **Azure NetApp Files** | High-performance managed NFS and SMB | SAP, HPC, latency-sensitive shares | Low-cost archive |

**Access tiers for blobs.** *Hot* for frequent access; *Cool* for infrequent, with a minimum retention period; *Cold* for rarer access again (verify availability and minimums); *Archive* for long-term retention, offline and requiring a rehydration step that takes hours. Early-deletion and minimum-retention charges apply in the colder tiers, which is why lifecycle rules must match real access patterns rather than optimism.

**Redundancy, and what each actually survives.**
| Option | Copies | Survives | Does not survive |
|---|---|---|---|
| **LRS** Locally redundant | Three copies in one datacentre | Disk and rack failure | Loss of the datacentre |
| **ZRS** Zone redundant | Across three zones in one region | Loss of a datacentre | Loss of the region |
| **GRS** Geo redundant | LRS plus asynchronous copy to a paired region | Regional loss, after a failover | Immediate access without failover |
| **RA-GRS** | GRS plus read access to the secondary | Regional loss, with reads available straight away | Writes to the secondary |
| **GZRS and RA-GZRS** | ZRS plus geo replication | Both datacentre and regional loss | n/a |
Geo-replication is **asynchronous**, so a regional failover can lose recent writes. Redundancy is not backup: it faithfully replicates a deletion or an encryption by ransomware.

**The four things people call backup.**
| Feature | What it does | What it does not do |
|---|---|---|
| Redundancy | Copies data for availability | Protect against deletion or corruption |
| Soft delete | Keeps deleted blobs, containers or shares for a retention window | Help after the window expires |
| Versioning and point-in-time restore | Keeps previous versions of a blob | Replace an independent backup copy |
| Immutability (WORM) with legal hold or time-based policy | Prevents modification or deletion for a period | Protect against account deletion unless combined with locks |
| Azure Backup | An independent, policy-driven copy with its own retention and recovery, in a vault | Help if nobody tests a restore |
A defensible design uses several of these together, and proves it with a restore drill.

## 6. How it works
**1. Choosing a storage service.**
![Animated diagram: 6. How it works](../images/02-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[What is the data?] --> Q1{Is it a file that an operating system must mount?}
    Q1 -->|yes, SMB or NFS share| Fl[Azure Files, or NetApp Files for high performance]
    Q1 -->|yes, a disk for one machine| Dk[Managed disks]
    Q1 -->|no| Q2{Is it analytics data with directories and fine-grained access control?}
    Q2 -->|yes| ADLS[Data Lake Storage Gen2: hierarchical namespace on]
    Q2 -->|no| Q3{Objects read and written whole: documents, images, backups, logs?}
    Q3 -->|yes| Bl[Blob storage with lifecycle rules]
    Q3 -->|no| Q4{Messages or simple records?}
    Q4 -->|messages| Qu[Storage queues, or Service Bus for anything with real requirements]
    Q4 -->|records| Tb[Table storage, or Cosmos DB if it grows up]
```

</details>
**2. Choosing redundancy by what you must survive.**
![Animated diagram: 6. How it works](../images/02-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    R[What must this survive?] --> A{Loss of a whole region?}
    A -->|no, and cost matters| B{Loss of one datacentre?}
    B -->|no, non-critical or reproducible| LRS[LRS]
    B -->|yes| ZRS[ZRS]
    A -->|yes| C{Do you need to read the secondary copy before a failover?}
    C -->|no| GZ[GZRS, or GRS where zones are unavailable]
    C -->|yes| RA[RA-GZRS or RA-GRS]
    LRS & ZRS & GZ & RA --> Note[None of these is backup: add soft delete, versioning, immutability and Azure Backup]
```

</details>
**3. The lifecycle of an object.**
![Animated diagram: 6. How it works](../images/02-05-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    W[Written to Hot] -->|no read for 30 days| Co[Cool]
    Co -->|no read for 90 days| Cd[Cold]
    Cd -->|no read for 180 days| Ar[Archive, offline]
    Ar -->|needed again| Reh[Rehydrate: hours, and a retrieval charge]
    W -.version created on overwrite.-> Ver[Previous versions kept]
    Ver -->|older than policy| Del[Deleted by lifecycle rule]
    W -.deleted.-> Soft[Soft delete window] -->|window expires| Gone[Permanently removed]
```

</details>
Set lifecycle rules from measured access patterns. Moving data to Archive that is read monthly costs more than leaving it in Hot once rehydration and early-deletion charges are counted.

**4. Securing a storage account.**
![Animated diagram: 6. How it works](../images/02-05-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    N[Disable public blob access and restrict network access] --> P[Private endpoint plus the private DNS zone]
    P --> I[Entra ID authorisation with RBAC data roles, not account keys]
    I --> S{Must a third party have direct access?}
    S -->|yes| U[User delegation SAS: short lived, signed with an Entra ID credential, revocable]
    S -->|no| X[No shared access signatures at all]
    U & X --> E[Encryption: platform keys by default, customer-managed keys from Key Vault if required]
    E --> L[Diagnostic logs and Defender for Storage]
```

</details>
Account keys are the storage equivalent of a root password: full control, no attribution in logs, painful to rotate. Prefer Entra ID data-plane roles, and where a signed URL is unavoidable prefer a **user delegation SAS**, which is tied to an identity and can be revoked.

**5. Mapping a data requirement to a service.**
| Requirement | Service |
|---|---|
| Relational, transactional, familiar SQL | Azure SQL Database, or PostgreSQL and MySQL Flexible Server ([deep dive](../05%20Building%20Applications/04-Azure-SQL-Database-and-Managed-Instance-Deep-Dive.md)) |
| Global, low-latency, schema-flexible, very high throughput | Cosmos DB ([deep dive](../05%20Building%20Applications/06-Azure-Cosmos-DB-Deep-Dive.md)) |
| Caching, sessions, leaderboards, rate limiting | Azure Managed Redis ([Azure services quick reference and in-memory data grids](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/23-Azure-Services-Quick-Reference-and-In-Memory-Data-Grids.md)) |
| Full-text and vector search, hybrid retrieval | Azure AI Search |
| Lakehouse, warehouse, business intelligence | Microsoft Fabric; Databricks for heavy Spark |
| Logs and time series at scale with fast queries | Azure Data Explorer, Log Analytics |
| Streaming ingestion | Event Hubs ([Azure messaging and eventing: Event Grid, Event Hubs, Service Bus](../06%20Integration%20and%20Microservices/01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md)) |
| Graph | Cosmos DB for Gremlin, or a graph product |
| Archive of records with a retention obligation | Blob with immutability policy and a lifecycle rule |

**6. Residency and sovereignty.**
![Animated diagram: 6. How it works](../images/02-05-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    D[Data classification] --> R{Must it stay in a country or region?}
    R -->|yes| P1[Pin the region, and check paired-region behaviour for geo-redundancy because the pair may be in another country]
    R -->|no| P2[Choose region for latency and cost]
    P1 --> P3[Decide whether customer-managed keys or a sovereign offering is required]
    P1 --> P4[Check every dependent service: backups, logs, monitoring and support data may move]
    P3 & P4 --> Doc[Record the decision and the evidence]
```

</details>
The trap is the dependencies: a database pinned to one region whose diagnostic logs, backups or a managed service's metadata sit elsewhere. See [Compliance, privacy and data residency](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/13-Compliance-Privacy-and-Data-Residency.md).

## 7. Need and when to use it
**Use blob** for anything object-shaped, with lifecycle rules from day one. **Use Files** only where something must mount a share; a cloud-native design usually wants blob instead. **Use managed disks** only for what is attached to a virtual machine. **Use Data Lake Gen2** when analytics will read directories and need access control at that level. **Use ZRS or GZRS** for production data. **Avoid** account keys, public blob access, Archive for anything read more than rarely, redundancy as a substitute for backup, and one storage account holding everything from telemetry to regulated records, because its settings then have to satisfy the strictest case.

**Design rules that prevent most incidents.**
| Rule | Reason |
|---|---|
| Separate accounts by data class and lifecycle | Settings, retention and blast radius differ |
| Soft delete and versioning on by default | Deletions are the most common data-loss event |
| Immutability where a retention obligation exists | Policy alone does not prevent deletion |
| Independent backup for anything you cannot recreate | Replication copies mistakes |
| A tested restore, with the time recorded | An untested backup is a hope |
| Lifecycle rules from measured access | Tiering by guesswork costs more, not less |

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Object storage | Azure Blob Storage, Data Lake Storage Gen2 | Amazon S3, S3 Express One Zone | Cloud Storage | MinIO, Wasabi, Backblaze |
| File shares | Azure Files, Azure NetApp Files | EFS, FSx for Windows and NetApp ONTAP | Filestore | NetApp, Nasuni, Qumulo |
| Block storage | Managed disks: Standard, Premium, Premium v2, Ultra | EBS gp3, io2 | Persistent Disk, Hyperdisk | Ceph, SAN |
| Archive | Blob Archive tier with rehydration | S3 Glacier tiers | Cloud Storage Archive class | Tape, offsite vaults |
| Backup | Azure Backup with Recovery Services and Backup vaults, Site Recovery | AWS Backup, Elastic Disaster Recovery | Backup and DR Service | Veeam, Commvault, Rubrik |
| Immutability and WORM | Blob immutability policies, legal hold, vault lock (verify) | S3 Object Lock | Bucket Lock, retention policies | Compliance archive appliances |
| Relational database | Azure SQL, PostgreSQL and MySQL Flexible Server | RDS, Aurora | Cloud SQL, AlloyDB, Spanner | Self-managed PostgreSQL |
| NoSQL | Cosmos DB, Table Storage | DynamoDB | Firestore, Bigtable | MongoDB Atlas, Cassandra |
| Cache | Azure Managed Redis | ElastiCache, MemoryDB | Memorystore | Redis, Valkey, Memcached |
| Analytics platform | Microsoft Fabric, Databricks, Azure Data Explorer | Redshift, EMR, Athena | BigQuery, Dataproc | Snowflake, ClickHouse |
| Search | Azure AI Search | OpenSearch, Kendra | Vertex AI Search | Elasticsearch, Typesense |

**Choose Azure** when the estate is Microsoft: Entra ID authorisation for storage, Private Link across every data service and Fabric's integration with Microsoft 365 are the practical advantages. **Choose AWS** for S3's ecosystem depth and the broadest storage class range. **Choose GCP** when BigQuery is the gravitational centre of the analytics design. Whichever you choose, keep the data format open (Parquet, Delta, Iceberg) so the analytics platform is replaceable even when the storage is not.

## 9. How to use it (hands-on, Azure first)
1. **Create a storage account** with ZRS, public blob access disabled, minimum TLS 1.2, and a private endpoint with its private DNS zone. Confirm by name resolution that it is private. Placeholders: `<storage-account>`.
2. **Use identity, not keys:** assign yourself the Storage Blob Data Contributor role and upload with `az storage blob upload --auth-mode login`. Then disable key access on the account and confirm key-based tools stop working.
3. **Soft delete and versioning:** turn both on, delete a blob, restore it; overwrite a blob, restore the previous version. Record how long the window is.
4. **Lifecycle rule:** write a rule moving blobs to Cool after 30 days and Archive after 180, then read the rule back and ask whether the access pattern justifies it.
5. **Rehydration:** archive a blob, request rehydration, and time it. This is the number to quote when someone proposes Archive for operational data.
6. **Immutability:** apply a time-based retention policy to a container and try to delete a blob.
7. **Backup and restore drill:** protect a virtual machine or a file share with Azure Backup, then restore it to a new resource and record the wall-clock time. That is your real recovery time, not the policy document's.
8. **Redundancy reality:** read the current recovery point objective statement for geo-replication and write down what a failover would lose.
9. **Cost review:** use the storage account's insights to list the tier distribution and the transaction counts, then revisit the lifecycle rule.
- AWS: S3 with versioning, Object Lock and lifecycle rules; AWS Backup. GCP: Cloud Storage with Bucket Lock and lifecycle rules.

## 10. Architecture patterns and a reference scenario
**Reference scenario: a data estate with mixed obligations.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/02-05-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    App[Applications] -->|managed identity| Op[(Operational store: Azure SQL or Cosmos DB)]
    App -->|managed identity| Blob[(Blob: documents, GZRS, soft delete, versioning)]
    Blob -->|lifecycle: Cool at 30 days, Archive at 1 year| Arch[(Archive tier)]
    Reg[Regulated records] --> Imm[(Blob container with time-based immutability and legal hold)]
    Op -->|change feed or CDC| Lake[(Data Lake Gen2, Parquet or Delta)]
    Lake --> Fab[Microsoft Fabric: lakehouse, warehouse, Power BI]
    Logs[Diagnostics and logs] --> LA[(Log Analytics, retention by policy)]
    LA -->|long-term| Blob
    Op & Blob --> BK[Azure Backup vault with its own retention and a separate access path]
    All[All accounts] --> Priv[Private endpoints, no public access, Defender for Storage]
```

</details>
Patterns: *separate accounts by data class*; *operational store plus lake, not one store for both*; *open file formats in the lake*; *immutability for records, backup for recoverability, redundancy for availability, used together*; *logs tiered to cheap storage rather than kept in an expensive one*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Choose redundancy by what must survive, not by habit; add soft delete, versioning and an independent backup; drill restores and record the measured recovery time; remember geo-replication is asynchronous. |
| Security | No public access, private endpoints with linked DNS zones, Entra ID data-plane roles instead of account keys, user delegation SAS where a signed URL is unavoidable, customer-managed keys where required, Defender for Storage, and immutability for records. |
| Cost Optimization | Tier by measured access, not optimism; watch transaction and rehydration charges in cold tiers; set log retention deliberately; reserved capacity for steady large volumes. Check current pricing. |
| Operational Excellence | Storage and data services as code, lifecycle rules reviewed quarterly, alerts on capacity growth and on failed backups, a named owner per data class, and classification recorded in Purview or equivalent. |
| Performance Efficiency | Match the service to the access pattern: blob for whole-object reads, Files for mounted shares, Premium disks or NetApp Files for latency-sensitive I/O; place storage in the same region as the compute that reads it. |

## 12. Security, governance and cost
Classify data first, because every other decision follows from it. Disable account keys where possible and use Entra ID with the data-plane roles; where a shared access signature is unavoidable, use a short-lived user delegation SAS so it is attributable and revocable. Turn off public blob access at the account level and enforce it by policy. Use private endpoints with correctly linked DNS. Encrypt with customer-managed keys where a regulator requires key control, and understand the operational burden that adds. Enable Defender for Storage for malware and anomaly detection. Keep backup credentials and vaults on a separate access path from the data, so one compromised identity cannot destroy both.

## 13. Common pitfalls and anti-patterns
- Treating geo-redundancy as backup.
- Archive tier for data that is read monthly, then paying rehydration and early-deletion charges.
- Account keys in application settings and pipelines.
- Public blob access left on for a 'temporary' integration.
- One storage account for every purpose, so its settings must satisfy the strictest case.
- Soft delete windows shorter than the time it takes anyone to notice a deletion.
- A private endpoint without the private DNS zone link, so traffic takes the public path.
- Backups never restored, so the recovery time is unknown.
- Residency pinned for the database but not for its logs, backups or the monitoring workspace.

## 14. Solution Architect decision lens
**Trade-offs:** durability, access speed and compliance against cost: cheaper tiers and fewer copies save money until the day you need the data quickly or at all. **Stakeholder questions:** What is the data classification, and who decided? What must survive: a disk, a datacentre, a region, or a mistake? What is the recovery point and recovery time the business expects, and have we measured them? How often is this data really read? Where must it stay, including its logs and backups? **Checklist:** [ ] data classified [ ] service matched to access pattern [ ] redundancy chosen against a stated failure [ ] soft delete and versioning on [ ] immutability where records are regulated [ ] independent backup with a tested restore [ ] lifecycle rules from measured access [ ] no account keys, no public access, private endpoints with DNS [ ] residency checked including dependencies [ ] cost reviewed quarterly.

## 15. Glossary
- **Blob:** a file in object storage.
- **Container:** a folder-like group of blobs.
- **Access tier: Hot, Cool, Cold, Archive:** how quickly and cheaply data can be read; colder tiers cost less to keep and more to read.
- **Rehydration:** bringing data back from the archive tier, which takes hours.
- **Early deletion charge:** the cost of removing cold data before its minimum time.
- **LRS, ZRS, GRS, RA-GRS, GZRS:** ways to copy data: in one datacentre, across zones, to a second region, readable there, or both.
- **Paired region:** a second region that Microsoft has matched with the first.
- **Soft delete:** deleted data is kept for a while and can be recovered.
- **Versioning:** keeping older versions, so that a change can be undone.
- **Point-in-time restore:** bringing a database back to a chosen moment.
- **Immutability and WORM:** write once, read many: data that nobody can change for a set time.
- **Legal hold:** data that must not be deleted until a legal matter ends.
- **Lifecycle management:** rules that move or delete data automatically as it ages.
- **Hierarchical namespace:** real folders in object storage, needed for large data work.
- **Data Lake Gen2:** Azure Storage with real folders, made for analytics.
- **Managed disk:** a disk for a virtual machine that Azure looks after.
- **Premium SSD v2:** a fast disk whose size and speed are set separately.
- **Ultra Disk:** the fastest managed disk type, for very demanding databases.
- **Shared access signature:** a link that gives limited access to storage for a limited time.
- **User delegation SAS:** a shared access link signed with an Entra ID identity instead of the account key.
- **Customer-managed key:** an encryption key that you control.
- **Recovery Services vault:** the place where Azure keeps backups.
- **Recovery point objective:** how much recent data you can afford to lose, measured in time.
- **Recovery time objective:** how long the service may be down.

## 16. Self-check questions and an exercise
1. What does ZRS survive that LRS does not, and what does neither survive?
2. Why is geo-redundancy not a backup?
3. Name the four protections that are often all called backup, and what each actually does.
4. When is the Archive tier a false economy?
5. What is a user delegation SAS and why prefer it to an account-key SAS?
6. A private endpoint exists but traffic goes over the internet. What is the likely cause?
7. Which storage service would you choose for analytics data read by directory, and why?
8. What should you check before promising that data stays in one country?

**Exercise.** Design the storage for a system holding customer documents that must be retained for seven years, operational data with a one-hour recovery point objective, and 2 TB of telemetry a month. Choose services, tiers, redundancy, protection and lifecycle, state the residency checks, and say how you would prove the design works.

**Answers.** 1) ZRS survives the loss of a datacentre within the region; neither survives the loss of the region. 2) It replicates every change faithfully, including a deletion or an encryption by ransomware. 3) Redundancy for availability, soft delete for recent deletions, versioning for overwrites, and Azure Backup for an independent copy with its own retention; immutability adds protection against deliberate deletion. 4) When the data is read more than rarely: rehydration time plus retrieval and early-deletion charges exceed the storage saving. 5) A shared access signature signed with an Entra ID credential rather than the account key: it is attributable, short-lived and revocable. 6) The private DNS zone is missing or not linked to the virtual network. 7) Data Lake Storage Gen2, because the hierarchical namespace makes directory operations and access control efficient. 8) That every dependency also stays: backups, diagnostic logs, the monitoring workspace, the geo-redundancy pair and any support data. Exercise: documents in a dedicated GZRS account with versioning, soft delete and a seven-year time-based immutability policy, tiering to Cool and then Archive on measured access; operational data in Azure SQL with point-in-time restore and a failover group meeting the one-hour recovery point objective; telemetry into Log Analytics or Data Explorer with a short interactive retention and long-term export to blob; prove it with a restore drill, a documented measured recovery time and a residency evidence pack.

## 17. Further reading
- Azure Storage documentation: redundancy, access tiers and lifecycle management ([learn.microsoft.com/azure/storage](https://learn.microsoft.com/azure/storage), verify)
- Azure Storage security recommendations and the shared access signature guidance (verify)
- Azure Backup and Site Recovery documentation (verify)
- [Choose an Azure data store](https://learn.microsoft.com/azure/architecture/guide/technology-choices/data-store-overview) ([learn.microsoft.com/azure/architecture/guide/technology-choices/data-store-decision-tree](https://learn.microsoft.com/azure/architecture/guide/technology-choices/data-store-decision-tree), verify)
- Azure data residency and the Microsoft Trust Center (verify)

## 18. Gaps identified and filled
**Also covered:** every storage service with its shape and anti-use, access tiers with the rehydration and early-deletion traps, all five redundancy options against what they survive, the four things called backup separated, the security model without account keys, lifecycle design from measured access, the data-service map pointing to the new deep dives, and residency including its dependencies.

---
**Previous:** [Compute choices](04-Compute-Choices.md) · **Next:** [IaC: Bicep and Terraform](06-Infrastructure-as-Code-Bicep-and-Terraform.md) · [Learning path](../LEARNING-PATH.md)
