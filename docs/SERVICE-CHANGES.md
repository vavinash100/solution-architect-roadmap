# Renamed, closed and retired services

Checked against public documentation in December 2026. Dates can change: confirm on the provider's page before you plan a migration.

## Azure and Microsoft
| Service or feature | Status | Use instead |
|---|---|---|
| NGINX in the AKS application routing add-on | Security patches ended November 2026; the community project was retired in March 2026 | Application routing with the Gateway API, or Application Gateway for Containers |
| MySQL 8.0 on Azure Database for MySQL | Community support ended 30 April 2026; extended support terms apply later | MySQL 8.4 |
| kubenet networking in AKS | Retires 31 March 2028 | Azure CNI Overlay |
| Azure Cache for Redis: Enterprise tiers | Retires at the end of March 2027 | Azure Managed Redis |
| Azure Cache for Redis: Basic, Standard, Premium | Closed to new customers on 1 April 2026, retires 30 September 2028 | Azure Managed Redis |
| Azure Deployment Environments | Retires 22 February 2027, with no direct successor | Bicep or Terraform templates run from a pipeline |
| Microsoft Dev Box | Closed to new customers in November 2025, reported to retire 18 September 2028 | Windows 365 |
| Azure AD B2C | Closed to new customers on 1 May 2025, supported until at least May 2030 | Microsoft Entra External ID |
| Basic Load Balancer | Retired 30 September 2025 | Standard Load Balancer |
| Application Gateway v1 | Retired 28 April 2026 | Application Gateway v2 |
| Synapse Link for Cosmos DB | Retires March 2029 | Mirroring into Microsoft Fabric |
| Synapse Analytics | Supported; new work is pointed to Fabric | Microsoft Fabric |
| .NET 8 and .NET 9 | Support ended 10 November 2026 | .NET 10 |
| Azure AI Foundry | Renamed | Microsoft Foundry |
| Azure API for FHIR | Retired 30 September 2026 | Azure Health Data Services |
| SAP HANA on Azure Large Instances | Retired 31 December 2025 | Azure virtual machines certified for SAP HANA |
| VMware licence included in Azure VMware Solution | Ended for new nodes; existing reserved instances are honoured for their term | Bring your own portable VMware Cloud Foundation subscription |
| HC and HBv2 virtual machines | Retire 31 May 2027 | HBv4, HBv5 or HX |
| Microsoft HPC Pack | Retirement announced August 2026, support reported to end in August 2027 | Azure CycleCloud with Slurm, or Azure Batch |

## AWS
| Service | Status | Use instead |
|---|---|---|
| App Runner | Closed to new customers on 30 April 2026 | Amazon ECS Express Mode |
| App Mesh | Support ended 30 September 2026 | ECS Service Connect, VPC Lattice |
| Proton | Support ended 7 October 2026 | CloudFormation or Terraform pipelines |
| Bedrock Agents (now "Classic") | Closed to new customers on 30 July 2026 | Amazon Bedrock AgentCore |

## Google Cloud
| Service | Status | Use instead |
|---|---|---|
| Vertex AI | Renamed in April 2026 | Gemini Enterprise Agent Platform. Some documents here still use the old name for individual features |
| Deployment Manager | Standard support ended 31 March 2026 | Infrastructure Manager |

## How to stay current
1. Turn on **Service Upgrade and Retirement** recommendations in Azure Advisor.
2. Subscribe to Azure Updates and the AWS Product Lifecycle page.
3. Review this list every quarter, and record each retirement that affects you as a dated risk.
