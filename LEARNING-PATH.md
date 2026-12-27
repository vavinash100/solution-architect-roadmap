# Learning path: 194 steps in 12 stages

> Read in this order. Each step builds on earlier ones. Folder numbers group documents **by topic**; step numbers tell you **what to read next**.

![Animated diagram: Twelve stages](images/00-path-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    S1[1 Start here] --> S2[2 Core Azure] --> S3[3 System design] --> S4[4 APIs and identity]
    S4 --> S5[5 Applications] --> S6[6 Integration] --> S7[7 Delivery] --> S8[8 Enterprise]
    S8 --> S9[9 AI and RAG] --> S10[10 Agents] --> S11[11 Practice] --> S12[12 Interviews]
```
</details>

## How to use this page
1. Pick a [route](#shorter-routes), or start at step 1.
2. In each document, read the Novice sections first. Return for the Architect sections when you finish the stage.
3. Use the **Previous** and **Next** links at the end of each document.
4. Do the **checkpoint** before the next stage. If you cannot, repeat the steps it needs.
5. **Track progress:** in your own copy of this file, change `[ ]` to `[x]`.

## Stages at a glance
| Stage | You learn | Steps | Hours |
|---|---|---|---|
| [1. Start here](#stage-1-start-here) | What an architect works with: the cloud, code, data, HTTP and trade-offs. | 1 to 11 | 35 |
| [2. Core Azure](#stage-2-core-azure) | The Azure building blocks and the rules around them. | 12 to 23 | 44.5 |
| [3. System design](#stage-3-system-design) | How systems stay fast, correct and available as they grow. | 24 to 42 | 61 |
| [4. APIs, identity and security](#stage-4-apis-identity-and-security) | Good APIs, and who may call them. | 43 to 58 | 48 |
| [5. Building applications](#stage-5-building-applications) | Data services, .NET and the front end, seen as an architect. | 59 to 72 | 59 |
| [6. Integration and microservices](#stage-6-integration-and-microservices) | Splitting systems and connecting the parts safely. | 73 to 88 | 54 |
| [7. Containers, delivery and DevSecOps](#stage-7-containers-delivery-and-devsecops) | Running and releasing safely. | 89 to 105 | 55 |
| [8. Data, hybrid, migration and other clouds](#stage-8-data-hybrid-migration-and-other-clouds) | The wider enterprise picture. | 106 to 120 | 51 |
| [9. AI foundations and RAG](#stage-9-ai-foundations-and-rag) | How models work, and how to ground them in your data. | 121 to 141 | 69 |
| [10. Agents and AI architecture](#stage-10-agents-and-ai-architecture) | Tools, agents, MCP, evaluation and running AI in production. | 142 to 165 | 75.5 |
| [11. Architect practice and capstones](#stage-11-architect-practice-and-capstones) | The work around the design: money, people, decisions. | 166 to 174 | 35 |
| [12. Interview preparation](#stage-12-interview-preparation) | Practise explaining and deciding aloud. | 175 to 194 | 60 |
| **Total** | | **194** | **647** |

**How long will it take?**

| Hours a week | Full path |
|---|---|
| 5 | about 130 weeks |
| 10 | about 65 weeks |
| 15 | about 44 weeks |
| 20 | about 33 weeks |

Most people should take the core route first, then return for the rest.

## Shorter routes
### Core route, about 12 weeks at 10 hours a week
A first pass over the essentials. 34 documents, about 116.5 hours.

[1 Cloud fundamentals and shared responsibility](01%20Cloud%20Architecture%20Foundations/01-Cloud-Fundamentals-and-Shared-Responsibility.md) → [6 Requirements and trade-offs](05%20System%20Design%20Concepts/01-Requirements-and-Trade-offs.md) → [7 Latency, throughput and capacity](05%20System%20Design%20Concepts/02-Latency-Throughput-and-Capacity-Budgets.md) → [9 Networking and the request path](05%20System%20Design%20Concepts/04-Networking-and-the-Request-Path.md) → [13 Azure networking fundamentals](01%20Cloud%20Architecture%20Foundations/03-Azure-Networking-Fundamentals.md) → [14 Identity: Entra ID and RBAC](01%20Cloud%20Architecture%20Foundations/04-Identity-Entra-ID-and-RBAC.md) → [15 Compute choices](01%20Cloud%20Architecture%20Foundations/05-Compute-Choices.md) → [16 Storage and data services](01%20Cloud%20Architecture%20Foundations/06-Storage-and-Data-Services-Choices.md) → [17 IaC: Bicep and Terraform](01%20Cloud%20Architecture%20Foundations/07-Infrastructure-as-Code-Bicep-and-Terraform.md) → [19 Cost management and FinOps](01%20Cloud%20Architecture%20Foundations/10-Cost-Management-and-FinOps.md) → [20 Well-Architected and disaster recovery](01%20Cloud%20Architecture%20Foundations/11-Well-Architected-Framework-and-Disaster-Recovery.md) → [21 Architecture documentation and stakeholder skills](01%20Cloud%20Architecture%20Foundations/12-Architecture-Documentation-and-Stakeholder-Skills.md) → [24 Caching, eviction and CDNs](05%20System%20Design%20Concepts/05-Caching-Eviction-and-CDNs.md) → [25 Application architecture and boundaries](05%20System%20Design%20Concepts/06-Application-Architecture-and-Boundaries.md) → [26 Architectural styles](05%20System%20Design%20Concepts/21-Architectural-Styles.md) → [28 Data modelling and database choice](05%20System%20Design%20Concepts/07-Data-Modelling-and-Database-Choice.md) → [31 Replication, CAP and eventual consistency](05%20System%20Design%20Concepts/10-Replication-CAP-and-Eventual-Consistency.md) → [33 Message queues and pub/sub](05%20System%20Design%20Concepts/12-Message-Queues-and-Pub-Sub.md) → [35 Idempotency and retries](05%20System%20Design%20Concepts/14-Idempotency-and-Retries.md) → [37 Circuit breakers, resilience, DR](05%20System%20Design%20Concepts/16-Circuit-Breakers-Resilience-and-Disaster-Recovery.md) → [10 Resources, URLs, HTTP methods](06%20API%20Design/01-Resources-URLs-and-HTTP-Methods.md) → [52 SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](07%20Auth%20And%20Security/06-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) → [53 Tokens: access, ID, refresh and silent authentication](07%20Auth%20And%20Security/07-Tokens-Access-ID-Refresh-and-Silent-Authentication.md) → [73 Azure messaging and eventing: Event Grid, Event Hubs, Service Bus](01%20Cloud%20Architecture%20Foundations/14-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md) → [77 Foundations and decomposition](08%20Microservices/01-Microservices-Foundations-and-Decomposition.md) → [85 Traffic management, gateways and networking primer](01%20Cloud%20Architecture%20Foundations/13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md) → [96 Foundations: shift left/right, CIA, CVSS](10%20DevSecOps/01-DevSecOps-Foundations.md) → [100 Threat modelling](10%20DevSecOps/04-Threat-Modelling.md) → [121 When to use AI, and when something simpler is better](19%20AI%20Solution%20Architecture/07-When-to-Use-AI.md) → [128 LLMs: transformers, prompting and fine-tuning](14%20AI%20and%20ML%20Foundations/07-LLMs-Transformers-Prompting-and-Fine-Tuning.md) → [130 RAG fundamentals and pipeline](17%20RAG%20and%20Vector%20Databases/01-RAG-Fundamentals-and-Pipeline.md) → [143 AI agents and agentic AI fundamentals](18%20Agentic%20AI%20and%20Frameworks/01-AI-Agents-and-Agentic-AI-Fundamentals.md) → [170 Capstone case studies: three architecture packs](21%20Solution%20Architect%20Practice/06-Capstone-Case-Studies.md) → [176 Solution Architect interview preparation](21%20Solution%20Architect%20Practice/07-Solution-Architect-Interview-Preparation.md)

### AI route, for people who already design cloud systems
Skips the mathematics of model training. 32 documents, about 99.5 hours.

[121 When to use AI, and when something simpler is better](19%20AI%20Solution%20Architecture/07-When-to-Use-AI.md) → [122 AI landscape and the machine learning lifecycle](14%20AI%20and%20ML%20Foundations/01-AI-Landscape-and-ML-Lifecycle.md) → [127 Generative AI models and types](14%20AI%20and%20ML%20Foundations/06-Generative-AI-Models-and-Types.md) → [128 LLMs: transformers, prompting and fine-tuning](14%20AI%20and%20ML%20Foundations/07-LLMs-Transformers-Prompting-and-Fine-Tuning.md) → [129 How models reason and run efficiently: reasoning, caching, quantisation, experts, distillation](14%20AI%20and%20ML%20Foundations/08-How-Models-Reason-and-Run-Efficiently.md) → [130 RAG fundamentals and pipeline](17%20RAG%20and%20Vector%20Databases/01-RAG-Fundamentals-and-Pipeline.md) → [131 Chunking, embeddings and vector databases](17%20RAG%20and%20Vector%20Databases/02-Chunking-Embeddings-and-Vector-Databases.md) → [132 Advanced retrieval, evaluation and optimisation](17%20RAG%20and%20Vector%20Databases/03-Advanced-Retrieval-Evaluation-and-Optimisation.md) → [134 Types of RAG systems (25 variants)](17%20RAG%20and%20Vector%20Databases/06-Types-of-RAG-Systems.md) → [135 Foundations and attack surface](15%20AI%20Security/01-AI-Security-Foundations-and-Attack-Surface.md) → [136 Frameworks and governance](15%20AI%20Security/02-AI-Security-Frameworks-and-Governance.md) → [137 Threat modelling AI systems](15%20AI%20Security/03-Threat-Modelling-AI-Systems.md) → [140 OWASP LLM Top 10 and prompt injection](15%20AI%20Security/06-OWASP-LLM-Top-10-and-Prompt-Injection.md) → [141 RAG in production: security and operations](17%20RAG%20and%20Vector%20Databases/05-RAG-in-Production-Security-and-Operations.md) → [142 LLM application architecture and RAG](19%20AI%20Solution%20Architecture/01-LLM-Application-Architecture-and-RAG.md) → [143 AI agents and agentic AI fundamentals](18%20Agentic%20AI%20and%20Frameworks/01-AI-Agents-and-Agentic-AI-Fundamentals.md) → [144 Multi-agent systems](18%20Agentic%20AI%20and%20Frameworks/02-Multi-Agent-Systems.md) → [147 Semantic Kernel and Microsoft Agent Framework](18%20Agentic%20AI%20and%20Frameworks/05-Semantic-Kernel-and-Microsoft-Agent-Framework.md) → [148 What is MCP](16%20MCP/01-What-is-MCP.md) → [149 Architecture: host, client, server](16%20MCP/02-MCP-Architecture-Host-Client-Server.md) → [150 Tools, resources, prompts](16%20MCP/03-Tools-Resources-and-Prompts.md) → [151 Transports and request flow](16%20MCP/04-Transports-and-Request-Flow.md) → [153 MCP security](16%20MCP/06-MCP-Security.md) → [155 Securing AI agents](15%20AI%20Security/07-Securing-AI-Agents.md) → [156 Agent patterns and orchestration](19%20AI%20Solution%20Architecture/02-Agent-Patterns-and-Orchestration.md) → [157 LLMOps, evaluation and responsible AI](19%20AI%20Solution%20Architecture/03-LLMOps-Evaluation-and-Responsible-AI.md) → [160 AI guardrails: architecture and implementation](20%20AI%20Systems%20Design%20and%20Guardrails/04-AI-Guardrails-Architecture-and-Implementation.md) → [161 AI evals: Azure, AWS, GCP, Ragas and DeepEval](20%20AI%20Systems%20Design%20and%20Guardrails/05-AI-Evals-Azure-AWS-GCP-Ragas-DeepEval.md) → [162 Testing AI agents with evals: traces, graders, trials and release gates](20%20AI%20Systems%20Design%20and%20Guardrails/06-Testing-AI-Agents-with-Evals.md) → [164 AIDLC: the AI development lifecycle](19%20AI%20Solution%20Architecture/05-AI-Development-Lifecycle-AIDLC.md) → [165 Microsoft Foundry: the platform for AI apps and agents](19%20AI%20Solution%20Architecture/06-Microsoft-Foundry-Platform.md) → [172 Capstone B worked answer: regulated document assistant](21%20Solution%20Architect%20Practice/10-Capstone-B-Worked-Answer-Regulated-Document-Assistant.md)

### Interview route, about 4 weeks at 15 hours a week
Assumes experience. Answer aloud before you read. 17 documents, about 52 hours.

[42 Ticketing capstone](05%20System%20Design%20Concepts/20-Ticketing-Capstone.md) → [175 System design for AI apps: scaling, caching, deployment and interview guide](20%20AI%20Systems%20Design%20and%20Guardrails/03-System-Design-Interview-for-AI-Apps.md) → [176 Solution Architect interview preparation](21%20Solution%20Architect%20Practice/07-Solution-Architect-Interview-Preparation.md) → [177 Scenario questions: cloud and Azure architecture](22%20Interview%20Preparation/05-Scenarios-Cloud-and-Azure-Architecture.md) → [178 Scenario questions: system design, APIs and microservices](22%20Interview%20Preparation/06-Scenarios-System-Design-APIs-and-Microservices.md) → [179 Scenario questions: identity, security and DevSecOps](22%20Interview%20Preparation/07-Scenarios-Identity-Security-and-DevSecOps.md) → [180 Scenario questions: .NET, containers and front end](22%20Interview%20Preparation/08-Scenarios-DotNET-Containers-and-Front-End.md) → [181 Scenario questions: data, integration and migration](22%20Interview%20Preparation/09-Scenarios-Data-Integration-and-Migration.md) → [182 Scenario questions: production AI, RAG, agents and MCP](22%20Interview%20Preparation/10-Scenarios-Production-AI-RAG-and-Agents.md) → [183 Scenario questions: working as a Solution Architect](22%20Interview%20Preparation/11-Scenarios-Solution-Architect-Practice.md) → [184 Scenario questions: SOLID, design patterns and architectural patterns](22%20Interview%20Preparation/12-Scenarios-SOLID-Design-and-Architecture-Patterns.md) → [185 Real-time case study: e-commerce platform](22%20Interview%20Preparation/13-Real-Time-Case-Study-E-Commerce.md) → [186 Real-time case study: food delivery app](22%20Interview%20Preparation/14-Real-Time-Case-Study-Food-Delivery.md) → [187 Real-time case study: cab booking service](22%20Interview%20Preparation/15-Real-Time-Case-Study-Cab-Booking.md) → [188 Real-time case study: photo sharing app (Instagram style)](22%20Interview%20Preparation/16-Real-Time-Case-Study-Photo-Sharing.md) → [189 Scenario questions: platform, data and engineering fundamentals](22%20Interview%20Preparation/17-Scenarios-Platform-Data-and-Engineering-Fundamentals.md) → [190 Scenario questions: design, security, delivery and AI topics](22%20Interview%20Preparation/18-Scenarios-Design-Security-Delivery-and-AI-Gaps.md)

## Stage 1: Start here
What an architect works with: the cloud, code, data, HTTP and trade-offs.

- [ ] **1.** [Cloud fundamentals and shared responsibility](01%20Cloud%20Architecture%20Foundations/01-Cloud-Fundamentals-and-Shared-Responsibility.md) · 2 h
- [ ] **2.** [Git and collaboration workflows](04%20Engineering%20Fundamentals/04-Git-and-Collaboration-Workflows.md) · 3 h
- [ ] **3.** [Python for cloud and AI engineers](04%20Engineering%20Fundamentals/01-Python-for-Cloud-and-AI-Engineers.md) · 4 h
- [ ] **4.** [SQL and relational databases (MySQL)](04%20Engineering%20Fundamentals/02-SQL-and-Relational-Databases-MySQL.md) · 6 h
- [ ] **5.** [Data structures and algorithms for architects](04%20Engineering%20Fundamentals/03-Data-Structures-and-Algorithms-for-Architects.md) · 5 h
- [ ] **6.** [Requirements and trade-offs](05%20System%20Design%20Concepts/01-Requirements-and-Trade-offs.md) · 2 h
- [ ] **7.** [Latency, throughput and capacity](05%20System%20Design%20Concepts/02-Latency-Throughput-and-Capacity-Budgets.md) · 3 h
- [ ] **8.** [Scalability and load balancing](05%20System%20Design%20Concepts/03-Scalability-and-Load-Balancing.md) · 3 h
- [ ] **9.** [Networking and the request path](05%20System%20Design%20Concepts/04-Networking-and-the-Request-Path.md) · 3 h
- [ ] **10.** [Resources, URLs, HTTP methods](06%20API%20Design/01-Resources-URLs-and-HTTP-Methods.md) · 2 h
- [ ] **11.** [Status codes and errors](06%20API%20Design/02-Status-Codes-and-Errors.md) · 2 h
- [ ] **Checkpoint.** Explain what happens between typing a web address and seeing the page, and estimate requests per second for a small shop.

## Stage 2: Core Azure
The Azure building blocks and the rules around them.

- [ ] **12.** [Azure landing zones and governance](01%20Cloud%20Architecture%20Foundations/02-Azure-Landing-Zones-and-Governance.md) · 3 h
- [ ] **13.** [Azure networking fundamentals](01%20Cloud%20Architecture%20Foundations/03-Azure-Networking-Fundamentals.md) · 5 h
- [ ] **14.** [Identity: Entra ID and RBAC](01%20Cloud%20Architecture%20Foundations/04-Identity-Entra-ID-and-RBAC.md) · 5 h
- [ ] **15.** [Compute choices](01%20Cloud%20Architecture%20Foundations/05-Compute-Choices.md) · 5 h
- [ ] **16.** [Storage and data services](01%20Cloud%20Architecture%20Foundations/06-Storage-and-Data-Services-Choices.md) · 5 h
- [ ] **17.** [IaC: Bicep and Terraform](01%20Cloud%20Architecture%20Foundations/07-Infrastructure-as-Code-Bicep-and-Terraform.md) · 3 h
- [ ] **18.** [CI/CD and deployment strategies](01%20Cloud%20Architecture%20Foundations/08-CI-CD-and-Deployment-Strategies.md) · 3 h
- [ ] **19.** [Cost management and FinOps](01%20Cloud%20Architecture%20Foundations/10-Cost-Management-and-FinOps.md) · 2 h
- [ ] **20.** [Well-Architected and disaster recovery](01%20Cloud%20Architecture%20Foundations/11-Well-Architected-Framework-and-Disaster-Recovery.md) · 3 h
- [ ] **21.** [Architecture documentation and stakeholder skills](01%20Cloud%20Architecture%20Foundations/12-Architecture-Documentation-and-Stakeholder-Skills.md) · 2.5 h
- [ ] **22.** [The Solution Architect role and enterprise architecture (TOGAF)](21%20Solution%20Architect%20Practice/01-Solution-Architect-Role-and-Enterprise-Architecture.md) · 3 h
- [ ] **23.** [Azure governance: management groups, Policy, RBAC and ARM internals](01%20Cloud%20Architecture%20Foundations/17-Azure-Governance-Policy-RBAC-and-ARM-Internals.md) · 5 h
- [ ] **Checkpoint.** Deploy a small web app and database from Bicep with a managed identity, a budget alert and a one-page decision record.

## Stage 3: System design
How systems stay fast, correct and available as they grow.

- [ ] **24.** [Caching, eviction and CDNs](05%20System%20Design%20Concepts/05-Caching-Eviction-and-CDNs.md) · 3 h
- [ ] **25.** [Application architecture and boundaries](05%20System%20Design%20Concepts/06-Application-Architecture-and-Boundaries.md) · 3 h
- [ ] **26.** [Architectural styles](05%20System%20Design%20Concepts/21-Architectural-Styles.md) · 4 h
- [ ] **27.** [Domain-driven design and event storming](05%20System%20Design%20Concepts/24-Domain-Driven-Design-and-Event-Storming.md) · 4 h
- [ ] **28.** [Data modelling and database choice](05%20System%20Design%20Concepts/07-Data-Modelling-and-Database-Choice.md) · 3 h
- [ ] **29.** [Indexing and connection pooling](05%20System%20Design%20Concepts/08-Indexing-and-Connection-Pooling.md) · 3 h
- [ ] **30.** [Transactions and concurrency](05%20System%20Design%20Concepts/09-Transactions-and-Concurrency.md) · 3 h
- [ ] **31.** [Replication, CAP and eventual consistency](05%20System%20Design%20Concepts/10-Replication-CAP-and-Eventual-Consistency.md) · 3 h
- [ ] **32.** [Sharding, partitioning, consistent hashing](05%20System%20Design%20Concepts/11-Sharding-Partitioning-and-Consistent-Hashing.md) · 3 h
- [ ] **33.** [Message queues and pub/sub](05%20System%20Design%20Concepts/12-Message-Queues-and-Pub-Sub.md) · 3 h
- [ ] **34.** [Backpressure and rate limiting](05%20System%20Design%20Concepts/13-Backpressure-and-Rate-Limiting.md) · 2 h
- [ ] **35.** [Idempotency and retries](05%20System%20Design%20Concepts/14-Idempotency-and-Retries.md) · 3 h
- [ ] **36.** [Workflows, sagas and outbox](05%20System%20Design%20Concepts/15-Workflows-Sagas-and-Outbox.md) · 3 h
- [ ] **37.** [Circuit breakers, resilience, DR](05%20System%20Design%20Concepts/16-Circuit-Breakers-Resilience-and-Disaster-Recovery.md) · 3 h
- [ ] **38.** [Architectural patterns](05%20System%20Design%20Concepts/22-Architectural-Patterns.md) · 5 h
- [ ] **39.** [Security and trust boundaries](05%20System%20Design%20Concepts/17-Security-and-Trust-Boundaries.md) · 3 h
- [ ] **40.** [Observability and SLOs](05%20System%20Design%20Concepts/18-Observability-and-SLOs.md) · 3 h
- [ ] **41.** [Deployment, evolution and cost](05%20System%20Design%20Concepts/19-Deployment-Evolution-and-Cost.md) · 3 h
- [ ] **42.** [Ticketing capstone](05%20System%20Design%20Concepts/20-Ticketing-Capstone.md) · 4 h
- [ ] **Checkpoint.** Finish the ticketing capstone (05/20) and explain what happens when each dependency fails.

## Stage 4: APIs, identity and security
Good APIs, and who may call them.

- [ ] **43.** [Requests, responses, pagination](06%20API%20Design/03-Requests-Responses-and-Pagination.md) · 2 h
- [ ] **44.** [Hashing, encryption, key management](07%20Auth%20And%20Security/01-Hashing-Encryption-and-Key-Management.md) · 3 h
- [ ] **45.** [Sessions vs JWTs](07%20Auth%20And%20Security/02-Sessions-vs-JWTs.md) · 2 h
- [ ] **46.** [OAuth 2.0, OIDC, access control](07%20Auth%20And%20Security/03-OAuth2-OIDC-and-Access-Control.md) · 3 h
- [ ] **47.** [Authentication, authorisation, API security](06%20API%20Design/04-Authentication-Authorization-and-API-Security.md) · 3 h
- [ ] **48.** [Reliability, caching, async, bulk](06%20API%20Design/05-Reliability-Caching-Async-and-Bulk.md) · 3 h
- [ ] **49.** [Versioning, webhooks, docs](06%20API%20Design/06-Versioning-Webhooks-and-Documentation.md) · 2 h
- [ ] **50.** [REST vs GraphQL vs gRPC](06%20API%20Design/07-REST-vs-GraphQL-vs-gRPC.md) · 2 h
- [ ] **51.** [API architecture styles: SOAP, REST, GraphQL, gRPC, WebSocket, Webhook](06%20API%20Design/08-API-Architecture-Styles-SOAP-REST-GraphQL-gRPC-WebSocket-Webhook.md) · 3 h
- [ ] **52.** [SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](07%20Auth%20And%20Security/06-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) · 4 h
- [ ] **53.** [Tokens: access, ID, refresh and silent authentication](07%20Auth%20And%20Security/07-Tokens-Access-ID-Refresh-and-Silent-Authentication.md) · 3 h
- [ ] **54.** [Token issuance, scopes, audience and API access control](07%20Auth%20And%20Security/08-Token-Issuance-Scopes-Audience-and-API-Access-Control.md) · 5 h
- [ ] **55.** [Authentication protocols compared](07%20Auth%20And%20Security/09-Auth-Protocols-Compared.md) · 2 h
- [ ] **56.** [Service and API security](07%20Auth%20And%20Security/04-Service-and-API-Security.md) · 3 h
- [ ] **57.** [Web attack vectors and defences](07%20Auth%20And%20Security/05-Web-Attack-Vectors-and-Defences.md) · 3 h
- [ ] **58.** [Hybrid and external identity: Entra Connect, B2B, External ID, devices](01%20Cloud%20Architecture%20Foundations/18-Hybrid-and-External-Identity-Entra-Connect-B2B-and-Devices.md) · 5 h
- [ ] **Checkpoint.** Draw the sign-in and token flow for a web app that calls two APIs, and name the audience and scope of each token.

## Stage 5: Building applications
Data services, .NET and the front end, seen as an architect.

- [ ] **59.** [The .NET platform for architects: runtimes, versions, project types, hosting](03%20DotNET%20on%20Azure/01-NET-Platform-Fundamentals-for-Architects.md) · 4 h
- [ ] **60.** [ASP.NET Core application architecture: hosting, DI, configuration, minimal APIs, Entra ID](03%20DotNET%20on%20Azure/02-ASP-NET-Core-Application-Architecture.md) · 5 h
- [ ] **61.** [Design patterns and principles](05%20System%20Design%20Concepts/23-Design-Patterns-and-Principles.md) · 5 h
- [ ] **62.** [Azure SQL: Database, Managed Instance, tiers, resilience and security](02%20Azure%20Platform%20Deep%20Dives/01-Azure-SQL-Database-and-Managed-Instance-Deep-Dive.md) · 5 h
- [ ] **63.** [Data access: EF Core, Dapper, migrations, performance and resilience](03%20DotNET%20on%20Azure/03-Data-Access-with-EF-Core-and-Dapper.md) · 5 h
- [ ] **64.** [Azure Cosmos DB: partitioning, request units, consistency, change feed](02%20Azure%20Platform%20Deep%20Dives/02-Azure-Cosmos-DB-Deep-Dive.md) · 5 h
- [ ] **65.** [Azure Monitor and observability](01%20Cloud%20Architecture%20Foundations/09-Azure-Monitor-and-Observability-in-Practice.md) · 3 h
- [ ] **66.** [Logging, OpenTelemetry and observability tools](01%20Cloud%20Architecture%20Foundations/20-Logging-OpenTelemetry-and-Observability-Tooling.md) · 4 h
- [ ] **67.** [Production readiness: resilience, observability, configuration, secrets, feature flags](03%20DotNET%20on%20Azure/04-Resilience-Observability-and-Configuration-on-Azure.md) · 5 h
- [ ] **68.** [Aspire and Blazor: composing distributed applications and choosing a web UI model](03%20DotNET%20on%20Azure/05-Aspire-and-Blazor.md) · 5 h
- [ ] **69.** [Front-end foundations: browser, TypeScript, SPA and SSR](04%20Engineering%20Fundamentals/05-Front-End-Foundations-for-Architects.md) · 3 h
- [ ] **70.** [React essentials](04%20Engineering%20Fundamentals/06-React-Essentials-for-Architects.md) · 4 h
- [ ] **71.** [Angular essentials](04%20Engineering%20Fundamentals/07-Angular-Essentials-for-Architects.md) · 3 h
- [ ] **72.** [Front-end architecture decisions](04%20Engineering%20Fundamentals/08-Front-End-Architecture-Decisions.md) · 3 h
- [ ] **Checkpoint.** Build a small API with health checks, tracing and one retry policy, and break the database on purpose.

## Stage 6: Integration and microservices
Splitting systems and connecting the parts safely.

- [ ] **73.** [Azure messaging and eventing: Event Grid, Event Hubs, Service Bus](01%20Cloud%20Architecture%20Foundations/14-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md) · 4 h
- [ ] **74.** [Azure Functions and Durable Functions: hosting plans and orchestration patterns](02%20Azure%20Platform%20Deep%20Dives/03-Azure-Functions-and-Durable-Functions-Deep-Dive.md) · 5 h
- [ ] **75.** [Scheduled and background jobs: timer triggers, Quartz.NET, Hangfire and alternatives](02%20Azure%20Platform%20Deep%20Dives/07-Scheduled-and-Background-Jobs.md) · 4 h
- [ ] **76.** [Azure Logic Apps: workflows, connectors, hosting and error handling](02%20Azure%20Platform%20Deep%20Dives/06-Azure-Logic-Apps-Deep-Dive.md) · 4 h
- [ ] **77.** [Foundations and decomposition](08%20Microservices/01-Microservices-Foundations-and-Decomposition.md) · 2 h
- [ ] **78.** [API Gateway](08%20Microservices/02-API-Gateway.md) · 2 h
- [ ] **79.** [Service discovery and load balancing](08%20Microservices/03-Service-Discovery-and-Load-Balancing.md) · 2 h
- [ ] **80.** [Circuit breaker and bulkheads](08%20Microservices/04-Circuit-Breaker-and-Bulkheads.md) · 2 h
- [ ] **81.** [Event-driven communication](08%20Microservices/05-Event-Driven-Communication.md) · 2 h
- [ ] **82.** [Data ownership, saga and CQRS](08%20Microservices/06-Data-Ownership-Saga-and-CQRS.md) · 3 h
- [ ] **83.** [Idempotency and de-duplication](08%20Microservices/08-Idempotency-and-Deduplication-in-Microservices.md) · 2 h
- [ ] **84.** [Azure API Management: policies, tiers, products and the AI gateway](02%20Azure%20Platform%20Deep%20Dives/05-Azure-API-Management-Deep-Dive.md) · 4 h
- [ ] **85.** [Traffic management, gateways and networking primer](01%20Cloud%20Architecture%20Foundations/13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md) · 5 h
- [ ] **86.** [Real-time communication: simplex, duplex, SSE, WebSockets](06%20API%20Design/09-Real-Time-Communication-Simplex-Duplex-SSE-and-WebSockets.md) · 3 h
- [ ] **87.** [Microservices on App Service: Application Gateway, Front Door, APIM and service-to-service auth](08%20Microservices/09-Microservices-on-App-Service-Gateway-APIM-and-Service-to-Service-Auth.md) · 5 h
- [ ] **88.** [Multi-region architecture: active-passive, active-active and failover](01%20Cloud%20Architecture%20Foundations/21-Multi-Region-Architecture.md) · 5 h
- [ ] **Checkpoint.** Design an order flow with a queue, an outbox and a compensation step, and show the message that arrives twice.

## Stage 7: Containers, delivery and DevSecOps
Running and releasing safely.

- [ ] **89.** [Kubernetes architecture, pods and workload controllers](09%20Containers%20and%20Kubernetes/01-Kubernetes-Architecture-Pods-and-Workload-Controllers.md) · 4 h
- [ ] **90.** [Kubernetes services, ingress, configuration and scaling](09%20Containers%20and%20Kubernetes/02-Kubernetes-Services-Ingress-Configuration-and-Scaling.md) · 4 h
- [ ] **91.** [Kubernetes and AKS essentials](12%20Migration%20and%20Platform%20Topics/03-Kubernetes-and-AKS-Essentials.md) · 4 h
- [ ] **92.** [Azure Container Apps deep dive](01%20Cloud%20Architecture%20Foundations/15-Azure-Container-Apps-Deep-Dive.md) · 4 h
- [ ] **93.** [AKS in production: networking, identity, upgrades, scaling, cost](09%20Containers%20and%20Kubernetes/03-AKS-in-Production.md) · 5 h
- [ ] **94.** [Service mesh](08%20Microservices/07-Service-Mesh.md) · 2 h
- [ ] **95.** [Deployment strategies in depth: rolling, blue-green, canary, A/B, shadow, rings, flags](01%20Cloud%20Architecture%20Foundations/19-Deployment-Strategies-in-Depth-Rolling-Blue-Green-Canary-and-More.md) · 4 h
- [ ] **96.** [Foundations: shift left/right, CIA, CVSS](10%20DevSecOps/01-DevSecOps-Foundations.md) · 2 h
- [ ] **97.** [Secure pipeline and tooling](10%20DevSecOps/02-Secure-Pipeline-and-Tooling.md) · 3 h
- [ ] **98.** [Testing strategy: levels, pipeline gates, contract and load tests](10%20DevSecOps/09-Testing-Strategy.md) · 3 h
- [ ] **99.** [OWASP Top 10:2025 and secure coding](10%20DevSecOps/03-OWASP-Top-10-and-Secure-Coding.md) · 3 h
- [ ] **100.** [Threat modelling](10%20DevSecOps/04-Threat-Modelling.md) · 3 h
- [ ] **101.** [Secrets management](10%20DevSecOps/05-Secrets-Management.md) · 2 h
- [ ] **102.** [SAST and SCA](10%20DevSecOps/06-SAST-and-Software-Composition-Analysis.md) · 3 h
- [ ] **103.** [DAST and runtime security](10%20DevSecOps/07-DAST-and-Runtime-Security.md) · 3 h
- [ ] **104.** [Secure SDLC (SSDLC) and NIST SSDF](10%20DevSecOps/08-Secure-SDLC-and-NIST-SSDF.md) · 3 h
- [ ] **105.** [Platform engineering and internal developer platforms](11%20Data%20and%20Integration%20Architecture/08-Platform-Engineering-and-Internal-Developer-Platforms.md) · 3 h
- [ ] **Checkpoint.** Take one service from commit to a canary release, with scanning, tests and a rollback you have tried.

## Stage 8: Data, hybrid, migration and other clouds
The wider enterprise picture.

- [ ] **106.** [Data platform and analytics architecture](11%20Data%20and%20Integration%20Architecture/01-Data-Platform-and-Analytics-Architecture.md) · 4 h
- [ ] **107.** [Streaming and real-time data architecture](11%20Data%20and%20Integration%20Architecture/02-Streaming-and-Real-Time-Data-Architecture.md) · 3 h
- [ ] **108.** [Integration architecture patterns (iPaaS, ESB, API-led, B2B)](11%20Data%20and%20Integration%20Architecture/03-Integration-Architecture-Patterns.md) · 4 h
- [ ] **109.** [Serverless and event-driven architecture on Azure](11%20Data%20and%20Integration%20Architecture/04-Serverless-and-Event-Driven-Architecture-on-Azure.md) · 3 h
- [ ] **110.** [Multi-tenant SaaS architecture](11%20Data%20and%20Integration%20Architecture/05-Multi-Tenant-SaaS-Architecture.md) · 4 h
- [ ] **111.** [Zero Trust security architecture](11%20Data%20and%20Integration%20Architecture/06-Zero-Trust-Security-Architecture.md) · 4 h
- [ ] **112.** [Hybrid, edge and IoT architecture](11%20Data%20and%20Integration%20Architecture/07-Hybrid-Edge-and-IoT-Architecture.md) · 3 h
- [ ] **113.** [Cloud migration and modernisation](12%20Migration%20and%20Platform%20Topics/01-Cloud-Migration-and-Modernisation.md) · 3 h
- [ ] **114.** [Compliance, privacy and data residency](12%20Migration%20and%20Platform%20Topics/02-Compliance-Privacy-and-Data-Residency.md) · 3 h
- [ ] **115.** [Power Platform and Microsoft 365 for architects](12%20Migration%20and%20Platform%20Topics/04-Power-Platform-and-Microsoft-365-for-Architects.md) · 2 h
- [ ] **116.** [Azure Virtual Desktop and Windows 365](02%20Azure%20Platform%20Deep%20Dives/04-Azure-Virtual-Desktop-and-Windows-365.md) · 4 h
- [ ] **117.** [AWS global infrastructure, IAM, EC2 and VPC](13%20AWS%20for%20Solution%20Architects/01-AWS-Global-Infrastructure-IAM-EC2-and-VPC.md) · 4 h
- [ ] **118.** [Amazon S3: storage classes, security, lifecycle and cost](13%20AWS%20for%20Solution%20Architects/02-Amazon-S3-Storage-Security-and-Cost.md) · 4 h
- [ ] **119.** [Azure, AWS and GCP service map and choosing a cloud](13%20AWS%20for%20Solution%20Architects/03-Azure-AWS-GCP-Service-Map-and-Choosing-a-Cloud.md) · 3 h
- [ ] **120.** [Azure services quick reference and in-memory data grids](01%20Cloud%20Architecture%20Foundations/16-Azure-Services-Quick-Reference-and-In-Memory-Data-Grids.md) · 3 h
- [ ] **Checkpoint.** Choose a migration approach for five old systems, and map the design to AWS or GCP on one page.

## Stage 9: AI foundations and RAG
How models work, and how to ground them in your data.

- [ ] **121.** [When to use AI, and when something simpler is better](19%20AI%20Solution%20Architecture/07-When-to-Use-AI.md) · 3 h
- [ ] **122.** [AI landscape and the machine learning lifecycle](14%20AI%20and%20ML%20Foundations/01-AI-Landscape-and-ML-Lifecycle.md) · 3 h
- [ ] **123.** [ML algorithms and model evaluation](14%20AI%20and%20ML%20Foundations/02-ML-Algorithms-and-Model-Evaluation.md) · 4 h
- [ ] **124.** [Deep learning and neural networks](14%20AI%20and%20ML%20Foundations/03-Deep-Learning-and-Neural-Networks.md) · 4 h
- [ ] **125.** [Natural language processing and text representation](14%20AI%20and%20ML%20Foundations/04-NLP-and-Text-Representation.md) · 3 h
- [ ] **126.** [Data science workflow and MLOps](14%20AI%20and%20ML%20Foundations/05-Data-Science-Workflow-and-MLOps.md) · 4 h
- [ ] **127.** [Generative AI models and types](14%20AI%20and%20ML%20Foundations/06-Generative-AI-Models-and-Types.md) · 4 h
- [ ] **128.** [LLMs: transformers, prompting and fine-tuning](14%20AI%20and%20ML%20Foundations/07-LLMs-Transformers-Prompting-and-Fine-Tuning.md) · 5 h
- [ ] **129.** [How models reason and run efficiently: reasoning, caching, quantisation, experts, distillation](14%20AI%20and%20ML%20Foundations/08-How-Models-Reason-and-Run-Efficiently.md) · 4 h
- [ ] **130.** [RAG fundamentals and pipeline](17%20RAG%20and%20Vector%20Databases/01-RAG-Fundamentals-and-Pipeline.md) · 3 h
- [ ] **131.** [Chunking, embeddings and vector databases](17%20RAG%20and%20Vector%20Databases/02-Chunking-Embeddings-and-Vector-Databases.md) · 4 h
- [ ] **132.** [Advanced retrieval, evaluation and optimisation](17%20RAG%20and%20Vector%20Databases/03-Advanced-Retrieval-Evaluation-and-Optimisation.md) · 4 h
- [ ] **133.** [RAG project structure and code walkthrough](17%20RAG%20and%20Vector%20Databases/04-RAG-Project-Structure-and-Code.md) · 3 h
- [ ] **134.** [Types of RAG systems (25 variants)](17%20RAG%20and%20Vector%20Databases/06-Types-of-RAG-Systems.md) · 3 h
- [ ] **135.** [Foundations and attack surface](15%20AI%20Security/01-AI-Security-Foundations-and-Attack-Surface.md) · 2 h
- [ ] **136.** [Frameworks and governance](15%20AI%20Security/02-AI-Security-Frameworks-and-Governance.md) · 2 h
- [ ] **137.** [Threat modelling AI systems](15%20AI%20Security/03-Threat-Modelling-AI-Systems.md) · 2 h
- [ ] **138.** [Data poisoning and model supply chain](15%20AI%20Security/04-Data-Poisoning-and-Model-Supply-Chain.md) · 3 h
- [ ] **139.** [Model attacks and AI privacy](15%20AI%20Security/05-Model-Attacks-and-AI-Privacy.md) · 3 h
- [ ] **140.** [OWASP LLM Top 10 and prompt injection](15%20AI%20Security/06-OWASP-LLM-Top-10-and-Prompt-Injection.md) · 3 h
- [ ] **141.** [RAG in production: security and operations](17%20RAG%20and%20Vector%20Databases/05-RAG-in-Production-Security-and-Operations.md) · 3 h
- [ ] **Checkpoint.** Build a small question-and-answer tool over ten documents that cites sources and says when it does not know.

## Stage 10: Agents and AI architecture
Tools, agents, MCP, evaluation and running AI in production.

- [ ] **142.** [LLM application architecture and RAG](19%20AI%20Solution%20Architecture/01-LLM-Application-Architecture-and-RAG.md) · 4 h
- [ ] **143.** [AI agents and agentic AI fundamentals](18%20Agentic%20AI%20and%20Frameworks/01-AI-Agents-and-Agentic-AI-Fundamentals.md) · 4 h
- [ ] **144.** [Multi-agent systems](18%20Agentic%20AI%20and%20Frameworks/02-Multi-Agent-Systems.md) · 3 h
- [ ] **145.** [LangChain essentials](18%20Agentic%20AI%20and%20Frameworks/03-LangChain-Essentials.md) · 4 h
- [ ] **146.** [LangGraph: stateful agent workflows](18%20Agentic%20AI%20and%20Frameworks/04-LangGraph-Stateful-Agent-Workflows.md) · 4 h
- [ ] **147.** [Semantic Kernel and Microsoft Agent Framework](18%20Agentic%20AI%20and%20Frameworks/05-Semantic-Kernel-and-Microsoft-Agent-Framework.md) · 3 h
- [ ] **148.** [What is MCP](16%20MCP/01-What-is-MCP.md) · 1.5 h
- [ ] **149.** [Architecture: host, client, server](16%20MCP/02-MCP-Architecture-Host-Client-Server.md) · 2 h
- [ ] **150.** [Tools, resources, prompts](16%20MCP/03-Tools-Resources-and-Prompts.md) · 2 h
- [ ] **151.** [Transports and request flow](16%20MCP/04-Transports-and-Request-Flow.md) · 3 h
- [ ] **152.** [Building an MCP server](16%20MCP/05-Building-an-MCP-Server.md) · 3 h
- [ ] **153.** [MCP security](16%20MCP/06-MCP-Security.md) · 3 h
- [ ] **154.** [MCP clients, databases and integrations](16%20MCP/07-MCP-Clients-Databases-and-Integrations.md) · 3 h
- [ ] **155.** [Securing AI agents](15%20AI%20Security/07-Securing-AI-Agents.md) · 3 h
- [ ] **156.** [Agent patterns and orchestration](19%20AI%20Solution%20Architecture/02-Agent-Patterns-and-Orchestration.md) · 3 h
- [ ] **157.** [LLMOps, evaluation and responsible AI](19%20AI%20Solution%20Architecture/03-LLMOps-Evaluation-and-Responsible-AI.md) · 3 h
- [ ] **158.** [AI system design: lifecycle, data, training and serving](20%20AI%20Systems%20Design%20and%20Guardrails/01-AI-System-Design-Lifecycle-Data-Training-Serving.md) · 4 h
- [ ] **159.** [LLM and agentic system components deep dive](20%20AI%20Systems%20Design%20and%20Guardrails/02-LLM-and-Agentic-System-Components.md) · 4 h
- [ ] **160.** [AI guardrails: architecture and implementation](20%20AI%20Systems%20Design%20and%20Guardrails/04-AI-Guardrails-Architecture-and-Implementation.md) · 4 h
- [ ] **161.** [AI evals: Azure, AWS, GCP, Ragas and DeepEval](20%20AI%20Systems%20Design%20and%20Guardrails/05-AI-Evals-Azure-AWS-GCP-Ragas-DeepEval.md) · 3 h
- [ ] **162.** [Testing AI agents with evals: traces, graders, trials and release gates](20%20AI%20Systems%20Design%20and%20Guardrails/06-Testing-AI-Agents-with-Evals.md) · 3 h
- [ ] **163.** [The modern AI ecosystem: tool map](19%20AI%20Solution%20Architecture/04-Modern-AI-Ecosystem-Tool-Map.md) · 3 h
- [ ] **164.** [AIDLC: the AI development lifecycle](19%20AI%20Solution%20Architecture/05-AI-Development-Lifecycle-AIDLC.md) · 3 h
- [ ] **165.** [Microsoft Foundry: the platform for AI apps and agents](19%20AI%20Solution%20Architecture/06-Microsoft-Foundry-Platform.md) · 3 h
- [ ] **Checkpoint.** Give an agent two tools, make one need approval, and pass a 20-question evaluation before release.

## Stage 11: Architect practice and capstones
The work around the design: money, people, decisions.

- [ ] **166.** [Business case, TCO and estimation](21%20Solution%20Architect%20Practice/02-Business-Case-TCO-and-Estimation.md) · 3 h
- [ ] **167.** [Microsoft licensing, agreements and commercial models](21%20Solution%20Architect%20Practice/08-Microsoft-Licensing-Agreements-and-Commercial-Models.md) · 4 h
- [ ] **168.** [RFPs, proposals and client engagement](21%20Solution%20Architect%20Practice/03-RFP-Proposal-and-Client-Engagement.md) · 3 h
- [ ] **169.** [Architecture governance and technical debt](21%20Solution%20Architect%20Practice/04-Architecture-Governance-and-Technical-Debt.md) · 3 h
- [ ] **170.** [Capstone case studies: three architecture packs](21%20Solution%20Architect%20Practice/06-Capstone-Case-Studies.md) · 8 h
- [ ] **171.** [Capstone A worked answer: retailer modernisation](21%20Solution%20Architect%20Practice/09-Capstone-A-Worked-Answer-Retailer-Modernisation.md) · 4 h
- [ ] **172.** [Capstone B worked answer: regulated document assistant](21%20Solution%20Architect%20Practice/10-Capstone-B-Worked-Answer-Regulated-Document-Assistant.md) · 4 h
- [ ] **173.** [Capstone C worked answer: B2B SaaS analytics](21%20Solution%20Architect%20Practice/11-Capstone-C-Worked-Answer-B2B-SaaS-Analytics.md) · 4 h
- [ ] **174.** [Azure certifications and career roadmap](21%20Solution%20Architect%20Practice/05-Azure-Certifications-and-Career-Roadmap.md) · 2 h
- [ ] **Checkpoint.** Present one capstone in 15 minutes, using the templates, to someone who will challenge it.

## Stage 12: Interview preparation
Practise explaining and deciding aloud.

- [ ] **175.** [System design for AI apps: scaling, caching, deployment and interview guide](20%20AI%20Systems%20Design%20and%20Guardrails/03-System-Design-Interview-for-AI-Apps.md) · 4 h
- [ ] **176.** [Solution Architect interview preparation](21%20Solution%20Architect%20Practice/07-Solution-Architect-Interview-Preparation.md) · 3 h
- [ ] **177.** [Scenario questions: cloud and Azure architecture](22%20Interview%20Preparation/05-Scenarios-Cloud-and-Azure-Architecture.md) · 3 h
- [ ] **178.** [Scenario questions: system design, APIs and microservices](22%20Interview%20Preparation/06-Scenarios-System-Design-APIs-and-Microservices.md) · 3 h
- [ ] **179.** [Scenario questions: identity, security and DevSecOps](22%20Interview%20Preparation/07-Scenarios-Identity-Security-and-DevSecOps.md) · 3 h
- [ ] **180.** [Scenario questions: .NET, containers and front end](22%20Interview%20Preparation/08-Scenarios-DotNET-Containers-and-Front-End.md) · 2 h
- [ ] **181.** [Scenario questions: data, integration and migration](22%20Interview%20Preparation/09-Scenarios-Data-Integration-and-Migration.md) · 2 h
- [ ] **182.** [Scenario questions: production AI, RAG, agents and MCP](22%20Interview%20Preparation/10-Scenarios-Production-AI-RAG-and-Agents.md) · 3 h
- [ ] **183.** [Scenario questions: working as a Solution Architect](22%20Interview%20Preparation/11-Scenarios-Solution-Architect-Practice.md) · 2 h
- [ ] **184.** [Scenario questions: SOLID, design patterns and architectural patterns](22%20Interview%20Preparation/12-Scenarios-SOLID-Design-and-Architecture-Patterns.md) · 3 h
- [ ] **185.** [Real-time case study: e-commerce platform](22%20Interview%20Preparation/13-Real-Time-Case-Study-E-Commerce.md) · 3 h
- [ ] **186.** [Real-time case study: food delivery app](22%20Interview%20Preparation/14-Real-Time-Case-Study-Food-Delivery.md) · 3 h
- [ ] **187.** [Real-time case study: cab booking service](22%20Interview%20Preparation/15-Real-Time-Case-Study-Cab-Booking.md) · 3 h
- [ ] **188.** [Real-time case study: photo sharing app (Instagram style)](22%20Interview%20Preparation/16-Real-Time-Case-Study-Photo-Sharing.md) · 3 h
- [ ] **189.** [Scenario questions: platform, data and engineering fundamentals](22%20Interview%20Preparation/17-Scenarios-Platform-Data-and-Engineering-Fundamentals.md) · 4 h
- [ ] **190.** [Scenario questions: design, security, delivery and AI topics](22%20Interview%20Preparation/18-Scenarios-Design-Security-Delivery-and-AI-Gaps.md) · 4 h
- [ ] **191.** [AI engineering, ML and deep learning interview questions](22%20Interview%20Preparation/01-AI-Engineering-ML-and-Deep-Learning-Questions.md) · 3 h
- [ ] **192.** [LLM, RAG, agents and AI system design: advanced interview questions](22%20Interview%20Preparation/02-LLM-RAG-and-Agent-Advanced-Questions.md) · 4 h
- [ ] **193.** [Generative AI interview questions](22%20Interview%20Preparation/03-Generative-AI-Interview-Questions.md) · 3 h
- [ ] **194.** [RAG interview questions](22%20Interview%20Preparation/04-RAG-Interview-Questions.md) · 2 h
- [ ] **Checkpoint.** Do two timed mock interviews: one design, one behavioural.
