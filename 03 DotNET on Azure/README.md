# DotNET on Azure: learning path

> Information reflects December 2026. **[Added]** folder, written December 2026 to close the largest Microsoft-stack gap in this set: the .NET application platform appeared only as passing mentions, and Aspire, Blazor and EF Core were almost entirely absent. Azure first, with AWS and GCP equivalents in every alternatives table. No prices are stated: check current pricing.

| # | Document | Study time |
|---|---|---|
| 01 | [The .NET platform for architects: runtimes, versions, project types, hosting](01-NET-Platform-Fundamentals-for-Architects.md) | 4 h |
| 02 | [ASP.NET Core application architecture: hosting, DI, configuration, minimal APIs, Entra ID](02-ASP-NET-Core-Application-Architecture.md) | 5 h |
| 03 | [Data access: EF Core, Dapper, migrations, performance and resilience](03-Data-Access-with-EF-Core-and-Dapper.md) | 5 h |
| 04 | [Production readiness: resilience, observability, configuration, secrets, feature flags](04-Resilience-Observability-and-Configuration-on-Azure.md) | 5 h |
| 05 | [Aspire and Blazor: composing distributed applications and choosing a web UI model](05-Aspire-and-Blazor.md) | 5 h |

Total about 24 hours. Suggested order: 01 → 02 → 03 → 04 → 05. Read after [Cloud Architecture Foundations](../01%20Cloud%20Architecture%20Foundations/README.md) 01 to 06, and alongside [API Design](../06%20API%20Design/README.md) and [Auth And Security](../07%20Auth%20And%20Security/README.md).

**Dependencies.** Document 02 assumes 01. Document 03 assumes 02 and the [Azure SQL deep dive](../02%20Azure%20Platform%20Deep%20Dives/01-Azure-SQL-Database-and-Managed-Instance-Deep-Dive.md). Document 04 pairs with [Cloud 09 Azure Monitor](../01%20Cloud%20Architecture%20Foundations/09-Azure-Monitor-and-Observability-in-Practice.md) and [System Design 16](../05%20System%20Design%20Concepts/16-Circuit-Breakers-Resilience-and-Disaster-Recovery.md). Document 05 assumes 02 and 04.

**Web-checked in this folder (December 2026):** the .NET support policy and version lifecycle (a major release each November, LTS for three years and STS for two, even-numbered versions being LTS; .NET 10 is the current LTS to November 2028, while .NET 8 and .NET 9 both ended support on 10 November 2026); the Microsoft.Extensions.Http.Resilience and Polly v8 guidance including the strategies in the standard resilience handler; Blazor render modes and the Blazor Web App project structure; and Aspire's December 2026 state, including its rename from ".NET Aspire", its versioning decoupling from .NET majors, and its TypeScript, Python, Java and Go app hosts.

**Caution on Aspire.** The product moves quickly and older tutorials describe a materially different tool. Pin a current version and check package advisories: some 13.5.x releases carry a high-severity vulnerability notice.

**Status:** Written 5 of 5. Package names, template options and API signatures marked "verify" were not checked against live documentation.
