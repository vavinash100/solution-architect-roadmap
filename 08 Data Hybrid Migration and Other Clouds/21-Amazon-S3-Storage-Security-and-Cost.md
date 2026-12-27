# 21 Amazon S3: storage classes, security, lifecycle and cost

**Step 133 of 219** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 4 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Use buckets, objects, versioning and lifecycle rules.
- Secure S3 with IAM, bucket policy, encryption and Block Public Access.
- Optimise cost and design an S3 data lake; map to Azure Blob.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[AWS basics](20-AWS-Global-Infrastructure-IAM-EC2-and-VPC.md); [storage](../02%20Core%20Azure/05-Storage-and-Data-Services-Choices.md).

## 4. Why
S3 topics covered: storage classes, lifecycle JSON, access control, encryption, performance, cost optimisation, data-lake architecture, CLI automation and interview Q&A. It includes an Azure Blob Storage mapping.

## 5. What it is
**Plain language.** Unlimited file-like storage in buckets, with tiers that trade price for access speed.
**Technical definition.** Object storage (key → object + metadata), 11-nines durability design, strong read-after-write consistency, versioning, lifecycle transitions, replication, event notifications.

**Analogy.** A cloakroom for files. You hand over a file with a name (*key*) and get back exactly that file. There are no real folders: `reports/2026/jan.csv` is one long name that contains slashes. You cannot change one line inside a file. You replace the whole file.

## 6. How it works
Storage classes (**verify current names, pricing and minimum storage durations**): Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier Instant Retrieval, Glacier Flexible Retrieval, Glacier Deep Archive.
![Animated diagram: 6. How it works](../images/08-21-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    New[Upload] --> Std[Standard] -->|30 days| IA[Standard-IA] -->|90 days| Gl[Glacier] -->|365 days| Del[Expire]
```

</details>
Lifecycle rule (JSON sketch):
```json
{ "Rules": [{ "ID": "tier-and-expire", "Status": "Enabled", "Filter": {"Prefix": "logs/"},
  "Transitions": [{"Days": 30, "StorageClass": "STANDARD_IA"}, {"Days": 90, "StorageClass": "GLACIER"}],
  "Expiration": {"Days": 365} }] }
```
Security layers: IAM policies, bucket policies, Block Public Access, ACLs (disable), encryption (SSE-S3, SSE-KMS), TLS, VPC endpoints, access logs, Object Lock.

### Walk through it: which class for which file?
The shop keeps three kinds of files.

| File | How often is it read? | Choice | Why |
|---|---|---|---|
| Product photos | All the time | Standard | Reading must be fast and free of extra fees |
| Invoices | Often for a month, then rarely, and kept for years | Standard, then an infrequent-access class after 30 days | Cheaper to keep, a small fee to read |
| Old logs, only for the auditors | Almost never | An archive class | Very cheap to keep; some classes take hours to read |
| "We do not know" | | Intelligent-Tiering | AWS moves the files for you, for a small fee |

**Two traps.** Cold classes have a **minimum time**: delete earlier and you pay anyway. And many tiny files can cost more in fees than they save, so pack them together first.

### Who can read a file?
Four settings decide together: the policy of the caller, the policy of the bucket, *Block Public Access*, and the encryption key. Keep *Block Public Access* on for the whole account. If something must be public, such as product photos, put CloudFront in front and leave the bucket private.

## 7. Need and when to use it
Use S3 for backups, static content, data lakes, logs, ML datasets. **Avoid** for low-latency file-system semantics (use EFS/FSx).

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Object storage | Blob Storage (hot/cool/cold/archive) | S3 | Cloud Storage | MinIO, Ceph |
| Lifecycle | Blob lifecycle management | S3 lifecycle | Object lifecycle | n/a |
| Immutability | Blob immutable storage | S3 Object Lock | Bucket Lock | n/a |
| Data lake | ADLS Gen2 + Fabric | S3 + Glue/Athena/Lake Formation | Cloud Storage + BigQuery | Delta Lake, Iceberg |

Same patterns on all clouds; pick by where compute and analytics run and by egress costs.

## 9. How to use it (hands-on, Azure first)
```bash
aws s3 mb s3://<unique-bucket> --region <region>
aws s3api put-public-access-block --bucket <unique-bucket> --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-versioning --bucket <unique-bucket> --versioning-configuration Status=Enabled
aws s3api put-bucket-lifecycle-configuration --bucket <unique-bucket> --lifecycle-configuration file://lifecycle.json
aws s3 cp report.csv s3://<unique-bucket>/reports/
```
Enable default encryption with KMS; use a bucket policy limiting access to a VPC endpoint.
- Azure equivalent: storage account, `allow-blob-public-access false`, lifecycle policy, versioning/soft delete.

## 10. Architecture patterns and a reference scenario
Data lake:
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-21-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Src[Apps, logs] --> Raw[(S3 raw)] --> Etl[Glue/Spark] --> Cur[(S3 curated)] --> Ath[Athena / Redshift] --> BI
    Raw -->|lifecycle| Arch[(Glacier)]
```

</details>

### Worked failure walkthrough: the backup that was deleted with the data
1. **What happened.** Backups were in S3, in the same account as the live system. An attacker had stolen an administrator's keys.
2. **They deleted** the database and then the backups, and asked for money.
3. **Why did versioning not help?** It was on. But an administrator can also delete old versions.
4. **What would have helped:**

| Protection | Effect |
|---|---|
| Object Lock in compliance mode | Nobody can delete the files before the date, not even the administrator |
| A second account for backups | Stolen keys of the first account are useless there |
| Short-lived roles in place of keys | There is no key to steal |

5. **Prevent.** Practise once a year: "The whole account is gone. Restore the shop." Measure the time.

**A second failure: the surprise in the bill.** Versioning was on, with no rule for old versions. Each night a 50 GB file was replaced, and after a year 365 copies were stored. **Fix:** a lifecycle rule for *noncurrent* versions.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Versioning, replication, tested restores. |
| Security | Block Public Access, KMS, least privilege. |
| Cost Optimization | Lifecycle tiers; avoid small-object overhead (check pricing). |
| Operational Excellence | Event notifications, inventory, Storage Lens. |
| Performance Efficiency | Prefix design, multipart upload, CloudFront. |

## 12. Security, governance and cost
Public-bucket leaks are a classic incident: enforce account-level Block Public Access; log data events; consider Object Lock for compliance.

## 13. Common pitfalls and anti-patterns
- Public buckets.
- No lifecycle rules (cost creep).
- Archive for data read often (retrieval fees).
- Unencrypted sensitive data.

## 14. Solution Architect decision lens
**Trade-offs:** cost vs retrieval speed. **Stakeholder questions:** Access pattern, retention and compliance, residency? **Checklist:** [ ] public access blocked [ ] encryption [ ] lifecycle [ ] versioning [ ] logging.

## 15. Glossary
- **Bucket:** a container for objects in S3 or Google Cloud Storage.
- **Object:** a file with its details in object storage.
- **Key:** the full name of an object in S3.
- **Versioning:** keeping older versions, so that a change can be undone.
- **Lifecycle:** rules that move or delete data automatically as it ages.
- **Storage class:** how an object is stored, which decides price and speed.
- **SSE-KMS:** S3 encryption with keys in AWS KMS.
- **Bucket policy:** the access rules on a bucket.
- **Object Lock:** objects that cannot be changed or deleted for a time.
- **VPC endpoint:** a private way from a VPC to an AWS service.

## 16. Self-check questions and an exercise
1. How reduce S3 cost?
2. How make a bucket private?
3. Standard-IA vs Glacier?

**Exercise.** Write a lifecycle policy for 7-year audit logs.

**Answers.** 1) Lifecycle tiering, Intelligent-Tiering, delete old versions, compress, avoid tiny objects. 2) Block Public Access, restrictive policies, VPC endpoint. 3) IA = infrequent but immediate; Glacier = archival with retrieval delay/fees. Exercise: transition at 30/90 days, expire at 2,555 days, Object Lock if immutability needed.

## 17. Further reading
- [docs.aws.amazon.com/AmazonS3](https://docs.aws.amazon.com/AmazonS3)
- Azure Blob lifecycle management docs (verify)
- [Security best practices for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) (AWS, verify).

## 18. Gaps identified and filled
**Also covered:** Azure/GCP mapping, security emphasis.

---
**Previous:** [AWS global infrastructure, IAM, EC2 and VPC](20-AWS-Global-Infrastructure-IAM-EC2-and-VPC.md) · **Next:** [Azure, AWS and GCP service map and choosing a cloud](22-Azure-AWS-GCP-Service-Map-and-Choosing-a-Cloud.md) · [Learning path](../LEARNING-PATH.md)
