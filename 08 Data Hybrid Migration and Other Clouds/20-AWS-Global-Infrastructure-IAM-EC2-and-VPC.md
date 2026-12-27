# 20 AWS global infrastructure, IAM, EC2 and VPC

**Step 132 of 219** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 4 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Explain regions, Availability Zones and edge locations.
- Use IAM users, roles and policies.
- Launch EC2 and design a VPC; map each to Azure.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Cloud fundamentals and shared responsibility](../01%20Start%20Here/01-Cloud-Fundamentals-and-Shared-Responsibility.md).

## 4. Why
This document covers cloud models, global infrastructure, IAM with JSON policies and best practices, EC2 types/CLI, VPC components with Terraform, S3 and cost. It gives an Azure-first mapping so you can translate your Microsoft knowledge.

## 5. What it is
**Plain language.** The AWS equivalents of Azure's regions, identities, virtual machines and networks.
**Technical definition.** *Region* (geographic area) → multiple *AZs*; *edge locations* for CDN; *IAM*: identities, roles, policies (allow/deny JSON); *EC2*: virtual servers (families by purpose); *VPC*: subnets, route tables, internet/NAT gateways, security groups (stateful) and NACLs (stateless).

**If you know Azure, start here:**

| You know | In AWS | What is different |
|---|---|---|
| Subscription | Account | Companies use many more accounts, often one per team and environment |
| Resource group | Nothing exact | Tags and CloudFormation stacks come closest |
| Entra ID | IAM Identity Center for people, IAM for workloads | Rights are written as JSON policies |
| Managed identity | Role | A machine *assumes* the role and receives short-lived keys |
| Virtual network, all zones | VPC, all zones | But a **subnet belongs to one zone** |
| NSG | Security group and NACL | The security group sits on the machine, the NACL on the subnet |

## 6. How it works
![Animated diagram: 6. How it works](../images/08-20-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    Reg[Region] --> AZ1[AZ a] & AZ2[AZ b]
    subgraph VPC[VPC 10.0.0.0/16]
      Pub[Public subnet: ALB, NAT] --> Priv[Private subnet: EC2/app] --> Data[Data subnet: RDS]
    end
    AZ1 --> VPC
    IGW[Internet gateway] --> Pub
```

</details>
IAM policy example (placeholders):
```json
{ "Version": "2012-10-17", "Statement": [{ "Effect": "Allow", "Action": ["s3:GetObject"], "Resource": "arn:aws:s3:::<bucket>/reports/*" }] }
```
Policies attach to roles; workloads assume roles (no long-lived keys).

### Walk through it: how AWS decides "yes" or "no"
A web server wants to read a file from S3.

1. The server has a **role**, and AWS gives it temporary keys. There is no password on the machine.
2. The request arrives: "role `web`, action `s3:GetObject`, file `reports/jan.csv`".
3. AWS starts with **no**.
4. Does any policy allow it? The role's policy allows `reports/*`. So: yes.
5. Does any policy **deny** it, for example a rule of the whole organisation? One *deny* beats every *allow*.
6. No deny was found, so the file is returned.

Remember three lines: **the start is no, an allow makes it yes, and a deny always wins.** In Azure, by comparison, you mostly work with role assignments, and deny rules are rare.

**Security group or NACL?** A security group is *stateful*: if a request may come in, the answer may go out. A NACL is *stateless*: you must allow both directions. Use security groups for daily work, and NACLs only for broad blocks.

## 7. Need and when to use it
AWS fits when the data or estate is already there or specific services lead. Use multiple AZs for availability; roles instead of users for workloads.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Region/zone | Region, availability zone | Region, AZ | Region, zone | n/a |
| Identity | Entra ID, RBAC, managed identity | IAM, Identity Center, roles | Cloud IAM, service accounts | Okta |
| VM | Virtual Machines, VMSS | EC2, Auto Scaling | Compute Engine, MIG | KVM |
| Network | VNet, NSG, Azure Firewall | VPC, security groups, NACL | VPC, firewall rules | pfSense |

**Choose AWS** for breadth of services, mature ecosystem or existing estate; **Azure** for Microsoft integration; **GCP** for data/AI platform strengths.

## 9. How to use it (hands-on, Azure first)
1. Create an account with MFA; do not use the root user daily.
2. IAM Identity Center or an admin role for yourself; least-privilege roles for apps.
3. `aws ec2 describe-regions --output table`; `aws sts get-caller-identity`.
4. VPC with two AZs: public and private subnets, NAT, route tables (use Terraform: `aws_vpc`, `aws_subnet`).
5. Launch EC2 in a private subnet with an instance profile (role); connect via SSM Session Manager rather than open SSH.
6. Clean up to avoid charges; set a billing budget.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-20-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    User --> ALB[ALB public] --> EC2a[EC2 AZ a] & EC2b[EC2 AZ b] --> RDS[(RDS Multi-AZ)]
```

</details>

### Worked failure walkthrough: the server with no way out
1. **What happened.** A new server in a private subnet could not install its updates. The network looked correct.
2. **Check one layer at a time:**

| Question | Command or place | Result |
|---|---|---|
| Does the subnet have a route out? | Route table | Yes, to the NAT gateway |
| Does the NAT gateway run? | VPC page | Yes |
| May the server go out? | Security group | Yes |
| May the **answer** come back in? | NACL, incoming rules | **No** |

3. **Why.** Someone had tightened the NACL and allowed only port 443 to come in. The answers come back on a high port, between 1024 and 65535.
4. **Fix.** Allow the high ports for incoming answers, or go back to the default NACL and use security groups.
5. **Prevent.** Keep network rules in code with a review, and use the *Reachability Analyzer* before you guess.

**A second failure: two machines, one zone.** Both servers were in the same subnet, and therefore in one zone. The zone failed. In AWS you need **one subnet per zone**, which people who come from Azure often miss.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Multi-AZ; Auto Scaling. |
| Security | Least-privilege IAM, no root keys, security groups. |
| Cost Optimization | Right-size; Savings Plans after sizing (check pricing). |
| Operational Excellence | CloudWatch, Systems Manager. |
| Performance Efficiency | Instance family and placement choice. |

## 12. Security, governance and cost
MFA on root and admins; SCPs via Organizations; CloudTrail on; avoid wildcards in policies.

## 13. Common pitfalls and anti-patterns
- Using root account.
- Wildcard `*` actions/resources.
- Single AZ.
- Public subnets for databases.

## 14. Solution Architect decision lens
**Trade-offs:** multi-cloud vs depth in one cloud. **Stakeholder questions:** Where is the data? Skills? Which services are decisive? **Checklist:** [ ] account structure [ ] IAM roles [ ] multi-AZ [ ] logging [ ] budget.

## 15. Glossary
- **Region:** a group of datacentres in one area.
- **AZ:** one or more datacentres in a region with their own power, cooling and network.
- **Edge location:** a small site near users for caching.
- **IAM:** identity and access management.
- **Role:** a set of rights that can be given.
- **Policy:** a rule that is applied automatically.
- **EC2:** AWS virtual machines.
- **AMI:** the image from which an EC2 machine starts.
- **VPC:** a private network in AWS or GCP.
- **Subnet:** a smaller part of a virtual network.
- **Security group:** a stateful firewall around one resource in AWS.
- **NACL:** a stateless rule list for a whole subnet in AWS.
- **NAT gateway:** gives machines in a subnet a shared, fixed address for outgoing traffic.

## 16. Self-check questions and an exercise
1. Security group vs NACL?
2. Why roles instead of access keys?
3. Region vs AZ?

**Exercise.** Map your Azure landing zone to AWS Organizations and accounts.

**Answers.** 1) Stateful instance-level vs stateless subnet-level. 2) Temporary credentials, no secrets to leak. 3) Geographic area vs isolated datacentre within it. Exercise: management groups → OUs; subscriptions → accounts; Azure Policy → SCPs/Config; Entra → Identity Center.

## 17. Further reading
- [docs.aws.amazon.com](https://docs.aws.amazon.com): IAM, VPC, EC2 user guides
- AWS Well-Architected Framework
- [AWS services compared with Azure](https://learn.microsoft.com/azure/architecture/aws-professional/) (Azure Architecture Center) and [IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) (AWS, verify).

## 18. Gaps identified and filled
**Also covered:** Azure mapping, landing-zone translation.

---
**Previous:** [Azure Virtual Desktop and Windows 365](19-Azure-Virtual-Desktop-and-Windows-365.md) · **Next:** [Amazon S3: storage classes, security, lifecycle and cost](21-Amazon-S3-Storage-Security-and-Cost.md) · [Learning path](../LEARNING-PATH.md)
