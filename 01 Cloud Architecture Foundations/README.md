# Cloud Architecture Foundations: learning path

> Information reflects December 2026. These topics are included because the Solution Architect path needs them. Azure first, with AWS and GCP equivalents.

| # | Document | Study time |
|---|---|---|
| 01 | [Cloud fundamentals and shared responsibility](01-Cloud-Fundamentals-and-Shared-Responsibility.md) | 2 h |
| 02 | [Azure landing zones and governance](02-Azure-Landing-Zones-and-Governance.md) | 3 h |
| 03 | [Azure networking fundamentals](03-Azure-Networking-Fundamentals.md) | 5 h |
| 04 | [Identity: Entra ID and RBAC](04-Identity-Entra-ID-and-RBAC.md) | 5 h |
| 05 | [Compute choices](05-Compute-Choices.md) | 5 h |
| 06 | [Storage and data services](06-Storage-and-Data-Services-Choices.md) | 5 h |
| 07 | [IaC: Bicep and Terraform](07-Infrastructure-as-Code-Bicep-and-Terraform.md) | 3 h |
| 08 | [CI/CD and deployment strategies](08-CI-CD-and-Deployment-Strategies.md) | 3 h |
| 09 | [Azure Monitor and observability](09-Azure-Monitor-and-Observability-in-Practice.md) | 3 h |
| 10 | [Cost management and FinOps](10-Cost-Management-and-FinOps.md) | 2 h |
| 11 | [Well-Architected and disaster recovery](11-Well-Architected-Framework-and-Disaster-Recovery.md) | 3 h |
| 12 | [Architecture documentation and stakeholder skills](12-Architecture-Documentation-and-Stakeholder-Skills.md) | 2.5 h |
| 13 | [Traffic management, gateways and networking primer](13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md) | 5 h |
| 14 | [Azure services quick reference and in-memory data grids](14-Azure-Services-Quick-Reference-and-In-Memory-Data-Grids.md) | 3 h |
| 15 | [Azure governance: management groups, Policy, RBAC and ARM internals](15-Azure-Governance-Policy-RBAC-and-ARM-Internals.md) | 5 h |
| 16 | [Hybrid and external identity: Entra Connect, B2B, External ID, devices](16-Hybrid-and-External-Identity-Entra-Connect-B2B-and-Devices.md) | 5 h |
| 17 | [Deployment strategies in depth: rolling, blue-green, canary, A/B, shadow, rings, flags](17-Deployment-Strategies-in-Depth-Rolling-Blue-Green-Canary-and-More.md) | 4 h |
| 18 | [Logging, OpenTelemetry and observability tools](18-Logging-OpenTelemetry-and-Observability-Tooling.md) | 4 h |
| 19 | [Multi-region architecture: active-passive, active-active and failover](19-Multi-Region-Architecture.md) | 5 h |

Total about 72.5 hours. Suggested order: 01 → 02 → 04 → 03 → 05 → 06 → 07 → 08 → 17 (deployment strategies in depth) → 09 → 18 (logging and OpenTelemetry) → 10 → 11 → 12 → 19 (multi-region), then 13 (traffic and networking), with 14 (quick reference) as a lookup page and 15 and 16 (governance and hybrid identity) for depth. Messaging and Container Apps are now in [Azure Platform Deep Dives](../02%20Azure%20Platform%20Deep%20Dives/README.md). Do 01 first, before System Design.

**December 2026 depth rewrite:** documents 03 (networking), 04 (identity), 05 (compute) and 06 (storage and data) were rewritten from summaries to full-depth documents; their study times are now 5 hours each.

**Status:** Written 19 of 19. CLI flags, API versions and links marked "verify" were not checked against live documentation.
