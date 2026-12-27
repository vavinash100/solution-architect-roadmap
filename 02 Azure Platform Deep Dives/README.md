# Azure Platform Deep Dives: learning path

> Information reflects December 2026. These are the service-level deep dives behind the choices made in [Cloud Architecture Foundations](../01%20Cloud%20Architecture%20Foundations/README.md). Azure first, with AWS and GCP equivalents in every alternatives table. No prices or service limits are stated: check current pricing and the limits pages.

| # | Document | Study time |
|---|---|---|
| 01 | [Azure SQL: Database, Managed Instance, tiers, resilience and security](01-Azure-SQL-Database-and-Managed-Instance-Deep-Dive.md) | 5 h |
| 02 | [Azure Cosmos DB: partitioning, request units, consistency, change feed](02-Azure-Cosmos-DB-Deep-Dive.md) | 5 h |
| 03 | [Azure Functions and Durable Functions: hosting plans and orchestration patterns](03-Azure-Functions-and-Durable-Functions-Deep-Dive.md) | 5 h |
| 04 | [Azure Virtual Desktop and Windows 365](04-Azure-Virtual-Desktop-and-Windows-365.md) | 4 h |
| 05 | [Azure API Management: policies, tiers, products and the AI gateway](05-Azure-API-Management-Deep-Dive.md) | 4 h |
| 06 | [Azure Logic Apps: workflows, connectors, hosting and error handling](06-Azure-Logic-Apps-Deep-Dive.md) | 4 h |
| 07 | [Scheduled and background jobs: timer triggers, Quartz.NET, Hangfire and alternatives](07-Scheduled-and-Background-Jobs.md) | 4 h |
| 08 | [Azure messaging and eventing: Event Grid, Event Hubs, Service Bus](08-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md) | 4 h |
| 09 | [Azure Container Apps deep dive](09-Azure-Container-Apps-Deep-Dive.md) | 4 h |

Total about 39 hours. Suggested order: 01 → 02 → 03 → 06 → 07 → 08 (messaging) → 09 (Container Apps) → 05 → 04, after [Cloud Architecture Foundations 05 and 06](../01%20Cloud%20Architecture%20Foundations/README.md). Document 04 stands alone and can be read whenever desktop virtualisation comes up.

**Why this folder exists.** A December 2026 gap review found these four services were named in choice tables across the set but never explained in depth, and that desktop virtualisation was missing entirely.

**Status:** Written 9 of 9. Web-checked: Azure SQL purchasing models and service tiers; Azure Functions hosting options including the Flex Consumption plan and the legacy status of the classic Consumption plan; the AVD and Windows 365 comparison. Logic Apps and scheduled jobs (06 and 07) were added later to close a gap; each states what was web-checked. Other vendor details marked "verify" were not checked.
