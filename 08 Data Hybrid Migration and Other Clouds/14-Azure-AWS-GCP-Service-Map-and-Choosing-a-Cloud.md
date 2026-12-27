# 14 Azure, AWS and GCP service map and choosing a cloud

**Step 122 of 204** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 3 h


> Information reflects December 2026. This document consolidates the equivalents for the Azure-first roadmap. Information reflects December 2026; service names change, verify before use.

## 1. Title and learning goals
- Translate services across Azure, AWS and GCP.
- Choose a cloud (or multi-cloud) with stated criteria.
- Avoid lock-in traps.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Cloud Architecture Foundations README](../TOPICS.md#cloud-architecture-foundations); [AWS global infrastructure, IAM, EC2 and VPC](12-AWS-Global-Infrastructure-IAM-EC2-and-VPC.md).

## 4. Why
Solution Architects are asked 'why this cloud?' and must translate between teams on different platforms.

## 5. What it is
**Plain language.** A Rosetta stone for cloud services.
**Technical definition.** Mapping by category plus decision criteria: existing estate, skills, regulatory regions, service fit, ecosystem, commercial terms, exit cost.

## 6. How it works
Decision flow:
![Animated diagram: 6. How it works](../images/08-14-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Start] --> E{Existing enterprise agreements and Microsoft estate?}
    E -->|yes| Az[Azure default]
    E -->|no| D{Data/AI platform lead?}
    D -->|analytics + Google ecosystem| G[GCP]
    D -->|broadest services, mature third-party ecosystem| Aw[AWS]
    Az & G & Aw --> R{Regulatory / region / sovereignty fit?}
    R --> Final[Validate with proof of concept + cost model]
```

</details>

## 7. Need and when to use it
Use for cloud selection, migration planning and cross-team conversations. **Avoid** multi-cloud 'for resilience' without a concrete requirement: it multiplies cost and complexity.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Compute VMs | Virtual Machines | EC2 | Compute Engine | KVM |
| Containers (managed K8s) | AKS | EKS | GKE | OpenShift |
| Serverless containers | Container Apps | Fargate / Amazon ECS Express Mode | Cloud Run | Knative |
| Functions | Azure Functions | Lambda | Cloud Run functions | OpenFaaS |
| Object storage | Blob Storage | S3 | Cloud Storage | MinIO |
| Relational DB | Azure SQL, PostgreSQL/MySQL Flexible | RDS, Aurora | Cloud SQL, AlloyDB, Spanner | PostgreSQL |
| NoSQL | Cosmos DB | DynamoDB | Firestore, Bigtable | MongoDB |
| Messaging | Service Bus, Event Grid, Event Hubs | SQS, SNS, EventBridge, Kinesis/MSK | Pub/Sub | Kafka, RabbitMQ |
| API gateway | API Management, Front Door | API Gateway, CloudFront | Apigee, Cloud Endpoints | Kong |
| Identity | Entra ID | IAM, Identity Center, Cognito | Cloud IAM, Identity Platform | Okta, Keycloak |
| Secrets/keys | Key Vault | Secrets Manager, KMS | Secret Manager, Cloud KMS | Vault |
| IaC | Bicep, ARM | CloudFormation, CDK | Config Connector, Terraform | Terraform, Pulumi |
| Monitoring | Azure Monitor, App Insights | CloudWatch, X-Ray | Cloud Monitoring/Logging | Prometheus, Grafana |
| Data warehouse | Fabric (Synapse for existing estates) | Redshift | BigQuery | Snowflake, Databricks |
| AI platform | Microsoft Foundry, Azure ML | Bedrock, SageMaker | Gemini Enterprise Agent Platform (formerly Vertex AI) | Hugging Face |
| Security posture | Defender for Cloud, Sentinel | Security Hub, GuardDuty | Security Command Center | Wiz, Prisma (verify) |

**Choose Azure** for Microsoft/Entra/M365 integration and hybrid; **AWS** for breadth, maturity and ecosystem; **GCP** for BigQuery/Kubernetes/data-AI strengths. Verify each mapping against current documentation: names and feature parity vary.

## 9. How to use it (hands-on, Azure first)
1. Take one reference architecture from this roadmap (for example the ticketing capstone).
2. Redraw it with AWS and GCP service names using the table.
3. List capabilities with no equivalent or different semantics (for example Cosmos DB consistency levels vs DynamoDB).
4. Score clouds against weighted criteria (skills, cost model, compliance, service fit, exit) and run a one-week proof of concept for the top two.

## 10. Architecture patterns and a reference scenario
Portable core with managed cloud-specific edges:
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-14-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    App[Containers + open standards: PostgreSQL, OpenTelemetry, Kafka API] --> CloudA[Azure managed services]
    App --> CloudB[AWS managed services]
```

</details>
Reduce lock-in with open protocols, but accept managed-service lock-in where the value is higher than the exit cost.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Cross-cloud DR only if required. |
| Security | One identity plane and policy model where possible. |
| Cost Optimization | Egress and duplicate tooling add cost. |
| Operational Excellence | Standardise on IaC and observability. |
| Performance Efficiency | Place compute near data. |

## 12. Security, governance and cost
Different IAM models; keep consistent least privilege, logging and key custody per cloud.

## 13. Common pitfalls and anti-patterns
- Lowest-common-denominator architecture.
- Ignoring egress fees.
- Choosing by feature checklist without a proof of concept.
- Underestimating skills cost.

## 14. Solution Architect decision lens
**Trade-offs:** lock-in vs productivity. **Stakeholder questions:** Which workloads must move? What is exit cost? Which compliance regions? **Checklist:** [ ] criteria weighted [ ] PoC [ ] exit strategy [ ] skills plan.

## 15. Glossary
- **Lock-in:** how hard it would be to leave a product.
- **Multi-cloud:** using more than one cloud provider.
- **Egress:** data leaving the cloud or a region, which is often charged.
- **Landing zone:** a prepared, governed place in Azure where a workload can be deployed safely.
- **Managed service:** the provider runs it for you.
- **Proof of concept:** a small test of whether an idea can work.
- **Exit strategy:** the plan for leaving a provider.

## 16. Self-check questions and an exercise
1. Azure Service Bus equivalent on AWS?
2. When is multi-cloud justified?
3. How reduce lock-in?

**Exercise.** Produce a weighted decision matrix for a new analytics platform.

**Answers.** 1) SQS/SNS (and EventBridge) with differences in ordering and sessions. 2) Regulation, M&A, specific best-of-breed service, negotiating leverage. 3) Open standards, containers, IaC, abstraction at edges. Exercise: criteria e.g. data gravity 30%, skills 20%, compliance 20%, cost 15%, ecosystem 15%.

## 17. Further reading
- Microsoft Learn: Azure for AWS professionals (verify)
- Google Cloud: compare AWS and Azure services to Google Cloud (verify)

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Amazon S3: storage classes, security, lifecycle and cost](13-Amazon-S3-Storage-Security-and-Cost.md) · **Next:** [Azure services quick reference and in-memory data grids](15-Azure-Services-Quick-Reference-and-In-Memory-Data-Grids.md) · [Learning path](../LEARNING-PATH.md)
