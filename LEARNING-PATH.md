# Learning path: 219 steps in 12 stages

> Read in this order. Each step builds on earlier ones. Each stage has its own folder, and the file numbers follow the reading order. To look something up by subject, use [documents by topic](TOPICS.md).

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
| [2. Core Azure](#stage-2-core-azure) | The Azure building blocks and the rules around them. | 12 to 24 | 46.5 |
| [3. System design](#stage-3-system-design) | How systems stay fast, correct and available as they grow. | 25 to 46 | 70 |
| [4. APIs, identity and security](#stage-4-apis-identity-and-security) | Good APIs, and who may call them. | 47 to 63 | 51 |
| [5. Building applications](#stage-5-building-applications) | Data services, .NET and the front end, seen as an architect. | 64 to 78 | 63 |
| [6. Integration and microservices](#stage-6-integration-and-microservices) | Splitting systems and connecting the parts safely. | 79 to 94 | 54 |
| [7. Containers, delivery and DevSecOps](#stage-7-containers-delivery-and-devsecops) | Running and releasing safely. | 95 to 112 | 58 |
| [8. Data, hybrid, migration and other clouds](#stage-8-data-hybrid-migration-and-other-clouds) | The wider enterprise picture. | 113 to 135 | 72 |
| [9. AI foundations and RAG](#stage-9-ai-foundations-and-rag) | How models work, and how to ground them in your data. | 136 to 156 | 69 |
| [10. Agents and AI architecture](#stage-10-agents-and-ai-architecture) | Tools, agents, MCP, evaluation and running AI in production. | 157 to 185 | 90.5 |
| [11. Architect practice and capstones](#stage-11-architect-practice-and-capstones) | The work around the design: money, people, decisions. | 186 to 198 | 44 |
| [12. Interview preparation](#stage-12-interview-preparation) | Practise explaining and deciding aloud. | 199 to 219 | 64 |
| **Total** | | **219** | **717** |

**How long will it take?**

| Hours a week | Full path |
|---|---|
| 5 | about 143 weeks |
| 10 | about 72 weeks |
| 15 | about 48 weeks |
| 20 | about 36 weeks |

The hours include the hands-on part, the exercise and time to think. Reading alone takes much less.

Most people should take the core route first, then return for the rest.

## Shorter routes
### Core route, about 12 weeks at 10 hours a week
A first pass over the essentials. Follow it week by week with the [12-week study plan](docs/STUDY-PLAN-12-WEEKS.md). 34 documents, about 116.5 hours.

[1 Cloud fundamentals and shared responsibility](01%20Start%20Here/01-Cloud-Fundamentals-and-Shared-Responsibility.md) → [6 Requirements and trade-offs](01%20Start%20Here/06-Requirements-and-Trade-offs.md) → [7 Latency, throughput and capacity](01%20Start%20Here/07-Latency-Throughput-and-Capacity-Budgets.md) → [9 Networking and the request path](01%20Start%20Here/09-Networking-and-the-Request-Path.md) → [13 Azure networking fundamentals](02%20Core%20Azure/02-Azure-Networking-Fundamentals.md) → [14 Identity: Entra ID and RBAC](02%20Core%20Azure/03-Identity-Entra-ID-and-RBAC.md) → [15 Compute choices](02%20Core%20Azure/04-Compute-Choices.md) → [16 Storage and data services](02%20Core%20Azure/05-Storage-and-Data-Services-Choices.md) → [17 IaC: Bicep and Terraform](02%20Core%20Azure/06-Infrastructure-as-Code-Bicep-and-Terraform.md) → [19 Cost management and FinOps](02%20Core%20Azure/08-Cost-Management-and-FinOps.md) → [21 Well-Architected and disaster recovery](02%20Core%20Azure/10-Well-Architected-Framework-and-Disaster-Recovery.md) → [22 Architecture documentation and stakeholder skills](02%20Core%20Azure/11-Architecture-Documentation-and-Stakeholder-Skills.md) → [25 Caching, eviction and CDNs](03%20System%20Design/01-Caching-Eviction-and-CDNs.md) → [26 Application architecture and boundaries](03%20System%20Design/02-Application-Architecture-and-Boundaries.md) → [27 Architectural styles](03%20System%20Design/03-Architectural-Styles.md) → [29 Data modelling and database choice](03%20System%20Design/05-Data-Modelling-and-Database-Choice.md) → [32 Replication, CAP and eventual consistency](03%20System%20Design/08-Replication-CAP-and-Eventual-Consistency.md) → [34 Message queues and pub/sub](03%20System%20Design/10-Message-Queues-and-Pub-Sub.md) → [36 Idempotency and retries](03%20System%20Design/12-Idempotency-and-Retries.md) → [38 Circuit breakers, resilience, DR](03%20System%20Design/14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md) → [10 Resources, URLs, HTTP methods](01%20Start%20Here/10-Resources-URLs-and-HTTP-Methods.md) → [57 SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](04%20APIs%20Identity%20and%20Security/11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) → [58 Tokens: access, ID, refresh and silent authentication](04%20APIs%20Identity%20and%20Security/12-Tokens-Access-ID-Refresh-and-Silent-Authentication.md) → [79 Azure messaging and eventing: Event Grid, Event Hubs, Service Bus](06%20Integration%20and%20Microservices/01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md) → [83 Foundations and decomposition](06%20Integration%20and%20Microservices/05-Microservices-Foundations-and-Decomposition.md) → [91 Traffic management, gateways and networking primer](06%20Integration%20and%20Microservices/13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md) → [102 Foundations: shift left/right, CIA, CVSS](07%20Containers%20Delivery%20and%20DevSecOps/08-DevSecOps-Foundations.md) → [106 Threat modelling](07%20Containers%20Delivery%20and%20DevSecOps/12-Threat-Modelling.md) → [136 When to use AI, and when something simpler is better](09%20AI%20Foundations%20and%20RAG/01-When-to-Use-AI.md) → [143 LLMs: transformers, prompting and fine-tuning](09%20AI%20Foundations%20and%20RAG/08-LLMs-Transformers-Prompting-and-Fine-Tuning.md) → [145 RAG fundamentals and pipeline](09%20AI%20Foundations%20and%20RAG/10-RAG-Fundamentals-and-Pipeline.md) → [158 AI agents and agentic AI fundamentals](10%20Agents%20and%20AI%20Architecture/02-AI-Agents-and-Agentic-AI-Fundamentals.md) → [194 Capstone case studies: three architecture packs](11%20Architect%20Practice%20and%20Capstones/09-Capstone-Case-Studies.md) → [200 Solution Architect interview preparation](12%20Interview%20Preparation/02-Solution-Architect-Interview-Preparation.md)

### AI route, for people who already design cloud systems
Skips the mathematics of model training. 32 documents, about 99.5 hours.

[136 When to use AI, and when something simpler is better](09%20AI%20Foundations%20and%20RAG/01-When-to-Use-AI.md) → [137 AI landscape and the machine learning lifecycle](09%20AI%20Foundations%20and%20RAG/02-AI-Landscape-and-ML-Lifecycle.md) → [142 Generative AI models and types](09%20AI%20Foundations%20and%20RAG/07-Generative-AI-Models-and-Types.md) → [143 LLMs: transformers, prompting and fine-tuning](09%20AI%20Foundations%20and%20RAG/08-LLMs-Transformers-Prompting-and-Fine-Tuning.md) → [144 How models reason and run efficiently: reasoning, caching, quantisation, experts, distillation](09%20AI%20Foundations%20and%20RAG/09-How-Models-Reason-and-Run-Efficiently.md) → [145 RAG fundamentals and pipeline](09%20AI%20Foundations%20and%20RAG/10-RAG-Fundamentals-and-Pipeline.md) → [146 Chunking, embeddings and vector databases](09%20AI%20Foundations%20and%20RAG/11-Chunking-Embeddings-and-Vector-Databases.md) → [147 Advanced retrieval, evaluation and optimisation](09%20AI%20Foundations%20and%20RAG/12-Advanced-Retrieval-Evaluation-and-Optimisation.md) → [149 Types of RAG systems (25 variants)](09%20AI%20Foundations%20and%20RAG/14-Types-of-RAG-Systems.md) → [150 Foundations and attack surface](09%20AI%20Foundations%20and%20RAG/15-AI-Security-Foundations-and-Attack-Surface.md) → [151 Frameworks and governance](09%20AI%20Foundations%20and%20RAG/16-AI-Security-Frameworks-and-Governance.md) → [152 Threat modelling AI systems](09%20AI%20Foundations%20and%20RAG/17-Threat-Modelling-AI-Systems.md) → [155 OWASP LLM Top 10 and prompt injection](09%20AI%20Foundations%20and%20RAG/20-OWASP-LLM-Top-10-and-Prompt-Injection.md) → [156 RAG in production: security and operations](09%20AI%20Foundations%20and%20RAG/21-RAG-in-Production-Security-and-Operations.md) → [157 LLM application architecture and RAG](10%20Agents%20and%20AI%20Architecture/01-LLM-Application-Architecture-and-RAG.md) → [158 AI agents and agentic AI fundamentals](10%20Agents%20and%20AI%20Architecture/02-AI-Agents-and-Agentic-AI-Fundamentals.md) → [161 Multi-agent systems](10%20Agents%20and%20AI%20Architecture/05-Multi-Agent-Systems.md) → [164 Semantic Kernel and Microsoft Agent Framework](10%20Agents%20and%20AI%20Architecture/08-Semantic-Kernel-and-Microsoft-Agent-Framework.md) → [165 What is MCP](10%20Agents%20and%20AI%20Architecture/09-What-is-MCP.md) → [166 Architecture: host, client, server](10%20Agents%20and%20AI%20Architecture/10-MCP-Architecture-Host-Client-Server.md) → [167 Tools, resources, prompts](10%20Agents%20and%20AI%20Architecture/11-Tools-Resources-and-Prompts.md) → [168 Transports and request flow](10%20Agents%20and%20AI%20Architecture/12-Transports-and-Request-Flow.md) → [170 MCP security](10%20Agents%20and%20AI%20Architecture/14-MCP-Security.md) → [173 Securing AI agents](10%20Agents%20and%20AI%20Architecture/17-Securing-AI-Agents.md) → [176 Agent patterns and orchestration](10%20Agents%20and%20AI%20Architecture/20-Agent-Patterns-and-Orchestration.md) → [177 LLMOps, evaluation and responsible AI](10%20Agents%20and%20AI%20Architecture/21-LLMOps-Evaluation-and-Responsible-AI.md) → [180 AI guardrails: architecture and implementation](10%20Agents%20and%20AI%20Architecture/24-AI-Guardrails-Architecture-and-Implementation.md) → [181 AI evals: Azure, AWS, GCP, Ragas and DeepEval](10%20Agents%20and%20AI%20Architecture/25-AI-Evals-Azure-AWS-GCP-Ragas-DeepEval.md) → [182 Testing AI agents with evals: traces, graders, trials and release gates](10%20Agents%20and%20AI%20Architecture/26-Testing-AI-Agents-with-Evals.md) → [184 AIDLC: the AI development lifecycle](10%20Agents%20and%20AI%20Architecture/28-AI-Development-Lifecycle-AIDLC.md) → [185 Microsoft Foundry: the platform for AI apps and agents](10%20Agents%20and%20AI%20Architecture/29-Microsoft-Foundry-Platform.md) → [196 Capstone B worked answer: regulated document assistant](11%20Architect%20Practice%20and%20Capstones/11-Capstone-B-Worked-Answer-Regulated-Document-Assistant.md)

### Interview route, about 4 weeks at 15 hours a week
Assumes experience. Answer aloud before you read. 18 documents, about 56 hours.

[46 Ticketing capstone](03%20System%20Design/22-Ticketing-Capstone.md) → [199 System design for AI apps: scaling, caching, deployment and interview guide](12%20Interview%20Preparation/01-System-Design-Interview-for-AI-Apps.md) → [200 Solution Architect interview preparation](12%20Interview%20Preparation/02-Solution-Architect-Interview-Preparation.md) → [201 Scenario questions: cloud and Azure architecture](12%20Interview%20Preparation/03-Scenarios-Cloud-and-Azure-Architecture.md) → [202 Scenario questions: system design, APIs and microservices](12%20Interview%20Preparation/04-Scenarios-System-Design-APIs-and-Microservices.md) → [203 Scenario questions: identity, security and DevSecOps](12%20Interview%20Preparation/05-Scenarios-Identity-Security-and-DevSecOps.md) → [204 Scenario questions: .NET, containers and front end](12%20Interview%20Preparation/06-Scenarios-DotNET-Containers-and-Front-End.md) → [205 Scenario questions: data, integration and migration](12%20Interview%20Preparation/07-Scenarios-Data-Integration-and-Migration.md) → [206 Scenario questions: production AI, RAG, agents and MCP](12%20Interview%20Preparation/08-Scenarios-Production-AI-RAG-and-Agents.md) → [207 Scenario questions: working as a Solution Architect](12%20Interview%20Preparation/09-Scenarios-Solution-Architect-Practice.md) → [208 Scenario questions: SOLID, design patterns and architectural patterns](12%20Interview%20Preparation/10-Scenarios-SOLID-Design-and-Architecture-Patterns.md) → [209 Real-time case study: e-commerce platform](12%20Interview%20Preparation/11-Real-Time-Case-Study-E-Commerce.md) → [210 Real-time case study: food delivery app](12%20Interview%20Preparation/12-Real-Time-Case-Study-Food-Delivery.md) → [211 Real-time case study: cab booking service](12%20Interview%20Preparation/13-Real-Time-Case-Study-Cab-Booking.md) → [212 Real-time case study: photo sharing app (Instagram style)](12%20Interview%20Preparation/14-Real-Time-Case-Study-Photo-Sharing.md) → [213 Scenario questions: platform, data and engineering fundamentals](12%20Interview%20Preparation/15-Scenarios-Platform-Data-and-Engineering-Fundamentals.md) → [214 Scenario questions: design, security, delivery and AI topics](12%20Interview%20Preparation/16-Scenarios-Design-Security-Delivery-and-AI-Gaps.md) → [219 Scenario questions: enterprise, industry and newer topics](12%20Interview%20Preparation/21-Scenarios-Enterprise-Industry-and-Newer-Topics.md)

## Stage 1: Start here
What an architect works with: the cloud, code, data, HTTP and trade-offs.

- [ ] **1.** [Cloud fundamentals and shared responsibility](01%20Start%20Here/01-Cloud-Fundamentals-and-Shared-Responsibility.md) · 2 h
- [ ] **2.** [Git and collaboration workflows](01%20Start%20Here/02-Git-and-Collaboration-Workflows.md) · 3 h
- [ ] **3.** [Python for cloud and AI engineers](01%20Start%20Here/03-Python-for-Cloud-and-AI-Engineers.md) · 4 h
- [ ] **4.** [SQL and relational databases (MySQL)](01%20Start%20Here/04-SQL-and-Relational-Databases-MySQL.md) · 6 h
- [ ] **5.** [Data structures and algorithms for architects](01%20Start%20Here/05-Data-Structures-and-Algorithms-for-Architects.md) · 5 h
- [ ] **6.** [Requirements and trade-offs](01%20Start%20Here/06-Requirements-and-Trade-offs.md) · 2 h
- [ ] **7.** [Latency, throughput and capacity](01%20Start%20Here/07-Latency-Throughput-and-Capacity-Budgets.md) · 3 h
- [ ] **8.** [Scalability and load balancing](01%20Start%20Here/08-Scalability-and-Load-Balancing.md) · 3 h
- [ ] **9.** [Networking and the request path](01%20Start%20Here/09-Networking-and-the-Request-Path.md) · 3 h
- [ ] **10.** [Resources, URLs, HTTP methods](01%20Start%20Here/10-Resources-URLs-and-HTTP-Methods.md) · 2 h
- [ ] **11.** [Status codes and errors](01%20Start%20Here/11-Status-Codes-and-Errors.md) · 2 h
- [ ] **Checkpoint.** Explain what happens between typing a web address and seeing the page, and estimate requests per second for a small shop.

## Stage 2: Core Azure
The Azure building blocks and the rules around them.

- [ ] **12.** [Azure landing zones and governance](02%20Core%20Azure/01-Azure-Landing-Zones-and-Governance.md) · 3 h
- [ ] **13.** [Azure networking fundamentals](02%20Core%20Azure/02-Azure-Networking-Fundamentals.md) · 5 h
- [ ] **14.** [Identity: Entra ID and RBAC](02%20Core%20Azure/03-Identity-Entra-ID-and-RBAC.md) · 5 h
- [ ] **15.** [Compute choices](02%20Core%20Azure/04-Compute-Choices.md) · 5 h
- [ ] **16.** [Storage and data services](02%20Core%20Azure/05-Storage-and-Data-Services-Choices.md) · 5 h
- [ ] **17.** [IaC: Bicep and Terraform](02%20Core%20Azure/06-Infrastructure-as-Code-Bicep-and-Terraform.md) · 3 h
- [ ] **18.** [CI/CD and deployment strategies](02%20Core%20Azure/07-CI-CD-and-Deployment-Strategies.md) · 3 h
- [ ] **19.** [Cost management and FinOps](02%20Core%20Azure/08-Cost-Management-and-FinOps.md) · 2 h
- [ ] **20.** [Sustainable architecture and cost data with FOCUS](02%20Core%20Azure/09-Sustainable-Architecture-and-Cost-Data-with-FOCUS.md) · 2 h
- [ ] **21.** [Well-Architected and disaster recovery](02%20Core%20Azure/10-Well-Architected-Framework-and-Disaster-Recovery.md) · 3 h
- [ ] **22.** [Architecture documentation and stakeholder skills](02%20Core%20Azure/11-Architecture-Documentation-and-Stakeholder-Skills.md) · 2.5 h
- [ ] **23.** [The Solution Architect role and enterprise architecture (TOGAF)](02%20Core%20Azure/12-Solution-Architect-Role-and-Enterprise-Architecture.md) · 3 h
- [ ] **24.** [Azure governance: management groups, Policy, RBAC and ARM internals](02%20Core%20Azure/13-Azure-Governance-Policy-RBAC-and-ARM-Internals.md) · 5 h
- [ ] **Checkpoint.** Deploy a small web app and database from Bicep with a managed identity, a budget alert and a one-page decision record.

## Stage 3: System design
How systems stay fast, correct and available as they grow.

- [ ] **25.** [Caching, eviction and CDNs](03%20System%20Design/01-Caching-Eviction-and-CDNs.md) · 3 h
- [ ] **26.** [Application architecture and boundaries](03%20System%20Design/02-Application-Architecture-and-Boundaries.md) · 3 h
- [ ] **27.** [Architectural styles](03%20System%20Design/03-Architectural-Styles.md) · 4 h
- [ ] **28.** [Domain-driven design and event storming](03%20System%20Design/04-Domain-Driven-Design-and-Event-Storming.md) · 4 h
- [ ] **29.** [Data modelling and database choice](03%20System%20Design/05-Data-Modelling-and-Database-Choice.md) · 3 h
- [ ] **30.** [Indexing and connection pooling](03%20System%20Design/06-Indexing-and-Connection-Pooling.md) · 3 h
- [ ] **31.** [Transactions and concurrency](03%20System%20Design/07-Transactions-and-Concurrency.md) · 3 h
- [ ] **32.** [Replication, CAP and eventual consistency](03%20System%20Design/08-Replication-CAP-and-Eventual-Consistency.md) · 3 h
- [ ] **33.** [Sharding, partitioning, consistent hashing](03%20System%20Design/09-Sharding-Partitioning-and-Consistent-Hashing.md) · 3 h
- [ ] **34.** [Message queues and pub/sub](03%20System%20Design/10-Message-Queues-and-Pub-Sub.md) · 3 h
- [ ] **35.** [Backpressure and rate limiting](03%20System%20Design/11-Backpressure-and-Rate-Limiting.md) · 2 h
- [ ] **36.** [Idempotency and retries](03%20System%20Design/12-Idempotency-and-Retries.md) · 3 h
- [ ] **37.** [Workflows, sagas and outbox](03%20System%20Design/13-Workflows-Sagas-and-Outbox.md) · 3 h
- [ ] **38.** [Circuit breakers, resilience, DR](03%20System%20Design/14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md) · 3 h
- [ ] **39.** [Architectural patterns](03%20System%20Design/15-Architectural-Patterns.md) · 5 h
- [ ] **40.** [Security and trust boundaries](03%20System%20Design/16-Security-and-Trust-Boundaries.md) · 3 h
- [ ] **41.** [Observability and SLOs](03%20System%20Design/17-Observability-and-SLOs.md) · 3 h
- [ ] **42.** [Error budgets and site reliability](03%20System%20Design/18-Error-Budgets-and-Site-Reliability.md) · 3 h
- [ ] **43.** [Incident management and post-incident review](03%20System%20Design/19-Incident-Management-and-Post-Incident-Review.md) · 3 h
- [ ] **44.** [Chaos engineering and fault injection](03%20System%20Design/20-Chaos-Engineering-and-Fault-Injection.md) · 3 h
- [ ] **45.** [Deployment, evolution and cost](03%20System%20Design/21-Deployment-Evolution-and-Cost.md) · 3 h
- [ ] **46.** [Ticketing capstone](03%20System%20Design/22-Ticketing-Capstone.md) · 4 h
- [ ] **Checkpoint.** Finish the ticketing capstone (step 46) and explain what happens when each dependency fails.

## Stage 4: APIs, identity and security
Good APIs, and who may call them.

- [ ] **47.** [Requests, responses, pagination](04%20APIs%20Identity%20and%20Security/01-Requests-Responses-and-Pagination.md) · 2 h
- [ ] **48.** [Hashing, encryption, key management](04%20APIs%20Identity%20and%20Security/02-Hashing-Encryption-and-Key-Management.md) · 3 h
- [ ] **49.** [Post-quantum readiness and crypto agility](04%20APIs%20Identity%20and%20Security/03-Post-Quantum-Readiness-and-Crypto-Agility.md) · 3 h
- [ ] **50.** [Sessions vs JWTs](04%20APIs%20Identity%20and%20Security/04-Sessions-vs-JWTs.md) · 2 h
- [ ] **51.** [OAuth 2.0, OIDC, access control](04%20APIs%20Identity%20and%20Security/05-OAuth2-OIDC-and-Access-Control.md) · 3 h
- [ ] **52.** [Authentication, authorisation, API security](04%20APIs%20Identity%20and%20Security/06-Authentication-Authorization-and-API-Security.md) · 3 h
- [ ] **53.** [Reliability, caching, async, bulk](04%20APIs%20Identity%20and%20Security/07-Reliability-Caching-Async-and-Bulk.md) · 3 h
- [ ] **54.** [Versioning, webhooks, docs](04%20APIs%20Identity%20and%20Security/08-Versioning-Webhooks-and-Documentation.md) · 2 h
- [ ] **55.** [REST vs GraphQL vs gRPC](04%20APIs%20Identity%20and%20Security/09-REST-vs-GraphQL-vs-gRPC.md) · 2 h
- [ ] **56.** [API architecture styles: SOAP, REST, GraphQL, gRPC, WebSocket, Webhook](04%20APIs%20Identity%20and%20Security/10-API-Architecture-Styles-SOAP-REST-GraphQL-gRPC-WebSocket-Webhook.md) · 3 h
- [ ] **57.** [SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](04%20APIs%20Identity%20and%20Security/11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) · 4 h
- [ ] **58.** [Tokens: access, ID, refresh and silent authentication](04%20APIs%20Identity%20and%20Security/12-Tokens-Access-ID-Refresh-and-Silent-Authentication.md) · 3 h
- [ ] **59.** [Token issuance, scopes, audience and API access control](04%20APIs%20Identity%20and%20Security/13-Token-Issuance-Scopes-Audience-and-API-Access-Control.md) · 5 h
- [ ] **60.** [Authentication protocols compared](04%20APIs%20Identity%20and%20Security/14-Auth-Protocols-Compared.md) · 2 h
- [ ] **61.** [Service and API security](04%20APIs%20Identity%20and%20Security/15-Service-and-API-Security.md) · 3 h
- [ ] **62.** [Web attack vectors and defences](04%20APIs%20Identity%20and%20Security/16-Web-Attack-Vectors-and-Defences.md) · 3 h
- [ ] **63.** [Hybrid and external identity: Entra Connect, B2B, External ID, devices](04%20APIs%20Identity%20and%20Security/17-Hybrid-and-External-Identity-Entra-Connect-B2B-and-Devices.md) · 5 h
- [ ] **Checkpoint.** Draw the sign-in and token flow for a web app that calls two APIs, and name the audience and scope of each token.

## Stage 5: Building applications
Data services, .NET and the front end, seen as an architect.

- [ ] **64.** [The .NET platform for architects: runtimes, versions, project types, hosting](05%20Building%20Applications/01-NET-Platform-Fundamentals-for-Architects.md) · 4 h
- [ ] **65.** [ASP.NET Core application architecture: hosting, DI, configuration, minimal APIs, Entra ID](05%20Building%20Applications/02-ASP-NET-Core-Application-Architecture.md) · 5 h
- [ ] **66.** [Design patterns and principles](05%20Building%20Applications/03-Design-Patterns-and-Principles.md) · 5 h
- [ ] **67.** [Azure SQL: Database, Managed Instance, tiers, resilience and security](05%20Building%20Applications/04-Azure-SQL-Database-and-Managed-Instance-Deep-Dive.md) · 5 h
- [ ] **68.** [Data access: EF Core, Dapper, migrations, performance and resilience](05%20Building%20Applications/05-Data-Access-with-EF-Core-and-Dapper.md) · 5 h
- [ ] **69.** [Azure Cosmos DB: partitioning, request units, consistency, change feed](05%20Building%20Applications/06-Azure-Cosmos-DB-Deep-Dive.md) · 5 h
- [ ] **70.** [Azure Monitor and observability](05%20Building%20Applications/07-Azure-Monitor-and-Observability-in-Practice.md) · 3 h
- [ ] **71.** [Logging, OpenTelemetry and observability tools](05%20Building%20Applications/08-Logging-OpenTelemetry-and-Observability-Tooling.md) · 4 h
- [ ] **72.** [Production readiness: resilience, observability, configuration, secrets, feature flags](05%20Building%20Applications/09-Resilience-Observability-and-Configuration-on-Azure.md) · 5 h
- [ ] **73.** [Aspire and Blazor: composing distributed applications and choosing a web UI model](05%20Building%20Applications/10-Aspire-and-Blazor.md) · 5 h
- [ ] **74.** [Front-end foundations: browser, TypeScript, SPA and SSR](05%20Building%20Applications/11-Front-End-Foundations-for-Architects.md) · 3 h
- [ ] **75.** [React essentials](05%20Building%20Applications/12-React-Essentials-for-Architects.md) · 4 h
- [ ] **76.** [Angular essentials](05%20Building%20Applications/13-Angular-Essentials-for-Architects.md) · 3 h
- [ ] **77.** [Front-end architecture decisions](05%20Building%20Applications/14-Front-End-Architecture-Decisions.md) · 3 h
- [ ] **78.** [Mobile application architecture](05%20Building%20Applications/15-Mobile-Application-Architecture.md) · 4 h
- [ ] **Checkpoint.** Build a small API with health checks, tracing and one retry policy, and break the database on purpose.

## Stage 6: Integration and microservices
Splitting systems and connecting the parts safely.

- [ ] **79.** [Azure messaging and eventing: Event Grid, Event Hubs, Service Bus](06%20Integration%20and%20Microservices/01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md) · 4 h
- [ ] **80.** [Azure Functions and Durable Functions: hosting plans and orchestration patterns](06%20Integration%20and%20Microservices/02-Azure-Functions-and-Durable-Functions-Deep-Dive.md) · 5 h
- [ ] **81.** [Scheduled and background jobs: timer triggers, Quartz.NET, Hangfire and alternatives](06%20Integration%20and%20Microservices/03-Scheduled-and-Background-Jobs.md) · 4 h
- [ ] **82.** [Azure Logic Apps: workflows, connectors, hosting and error handling](06%20Integration%20and%20Microservices/04-Azure-Logic-Apps-Deep-Dive.md) · 4 h
- [ ] **83.** [Foundations and decomposition](06%20Integration%20and%20Microservices/05-Microservices-Foundations-and-Decomposition.md) · 2 h
- [ ] **84.** [API Gateway](06%20Integration%20and%20Microservices/06-API-Gateway.md) · 2 h
- [ ] **85.** [Service discovery and load balancing](06%20Integration%20and%20Microservices/07-Service-Discovery-and-Load-Balancing.md) · 2 h
- [ ] **86.** [Circuit breaker and bulkheads](06%20Integration%20and%20Microservices/08-Circuit-Breaker-and-Bulkheads.md) · 2 h
- [ ] **87.** [Event-driven communication](06%20Integration%20and%20Microservices/09-Event-Driven-Communication.md) · 2 h
- [ ] **88.** [Data ownership, saga and CQRS](06%20Integration%20and%20Microservices/10-Data-Ownership-Saga-and-CQRS.md) · 3 h
- [ ] **89.** [Idempotency and de-duplication](06%20Integration%20and%20Microservices/11-Idempotency-and-Deduplication-in-Microservices.md) · 2 h
- [ ] **90.** [Azure API Management: policies, tiers, products and the AI gateway](06%20Integration%20and%20Microservices/12-Azure-API-Management-Deep-Dive.md) · 4 h
- [ ] **91.** [Traffic management, gateways and networking primer](06%20Integration%20and%20Microservices/13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md) · 5 h
- [ ] **92.** [Real-time communication: simplex, duplex, SSE, WebSockets](06%20Integration%20and%20Microservices/14-Real-Time-Communication-Simplex-Duplex-SSE-and-WebSockets.md) · 3 h
- [ ] **93.** [Microservices on App Service: Application Gateway, Front Door, APIM and service-to-service auth](06%20Integration%20and%20Microservices/15-Microservices-on-App-Service-Gateway-APIM-and-Service-to-Service-Auth.md) · 5 h
- [ ] **94.** [Multi-region architecture: active-passive, active-active and failover](06%20Integration%20and%20Microservices/16-Multi-Region-Architecture.md) · 5 h
- [ ] **Checkpoint.** Design an order flow with a queue, an outbox and a compensation step, and show the message that arrives twice.

## Stage 7: Containers, delivery and DevSecOps
Running and releasing safely.

- [ ] **95.** [Kubernetes and AKS essentials](07%20Containers%20Delivery%20and%20DevSecOps/01-Kubernetes-and-AKS-Essentials.md) · 4 h
- [ ] **96.** [Kubernetes architecture, pods and workload controllers](07%20Containers%20Delivery%20and%20DevSecOps/02-Kubernetes-Architecture-Pods-and-Workload-Controllers.md) · 4 h
- [ ] **97.** [Kubernetes services, ingress, configuration and scaling](07%20Containers%20Delivery%20and%20DevSecOps/03-Kubernetes-Services-Ingress-Configuration-and-Scaling.md) · 4 h
- [ ] **98.** [Azure Container Apps deep dive](07%20Containers%20Delivery%20and%20DevSecOps/04-Azure-Container-Apps-Deep-Dive.md) · 4 h
- [ ] **99.** [AKS in production: networking, identity, upgrades, scaling, cost](07%20Containers%20Delivery%20and%20DevSecOps/05-AKS-in-Production.md) · 5 h
- [ ] **100.** [Service mesh](07%20Containers%20Delivery%20and%20DevSecOps/06-Service-Mesh.md) · 2 h
- [ ] **101.** [Deployment strategies in depth: rolling, blue-green, canary, A/B, shadow, rings, flags](07%20Containers%20Delivery%20and%20DevSecOps/07-Deployment-Strategies-in-Depth-Rolling-Blue-Green-Canary-and-More.md) · 4 h
- [ ] **102.** [Foundations: shift left/right, CIA, CVSS](07%20Containers%20Delivery%20and%20DevSecOps/08-DevSecOps-Foundations.md) · 2 h
- [ ] **103.** [Secure pipeline and tooling](07%20Containers%20Delivery%20and%20DevSecOps/09-Secure-Pipeline-and-Tooling.md) · 3 h
- [ ] **104.** [Testing strategy: levels, pipeline gates, contract and load tests](07%20Containers%20Delivery%20and%20DevSecOps/10-Testing-Strategy.md) · 3 h
- [ ] **105.** [OWASP Top 10:2025 and secure coding](07%20Containers%20Delivery%20and%20DevSecOps/11-OWASP-Top-10-and-Secure-Coding.md) · 3 h
- [ ] **106.** [Threat modelling](07%20Containers%20Delivery%20and%20DevSecOps/12-Threat-Modelling.md) · 3 h
- [ ] **107.** [Secrets management](07%20Containers%20Delivery%20and%20DevSecOps/13-Secrets-Management.md) · 2 h
- [ ] **108.** [SAST and SCA](07%20Containers%20Delivery%20and%20DevSecOps/14-SAST-and-Software-Composition-Analysis.md) · 3 h
- [ ] **109.** [DAST and runtime security](07%20Containers%20Delivery%20and%20DevSecOps/15-DAST-and-Runtime-Security.md) · 3 h
- [ ] **110.** [Security operations: Defender for Cloud, Defender XDR and Sentinel](07%20Containers%20Delivery%20and%20DevSecOps/16-Security-Operations-Defender-and-Sentinel.md) · 3 h
- [ ] **111.** [Secure SDLC (SSDLC) and NIST SSDF](07%20Containers%20Delivery%20and%20DevSecOps/17-Secure-SDLC-and-NIST-SSDF.md) · 3 h
- [ ] **112.** [Platform engineering and internal developer platforms](07%20Containers%20Delivery%20and%20DevSecOps/18-Platform-Engineering-and-Internal-Developer-Platforms.md) · 3 h
- [ ] **Checkpoint.** Take one service from commit to a canary release, with scanning, tests and a rollback you have tried.

## Stage 8: Data, hybrid, migration and other clouds
The wider enterprise picture.

- [ ] **113.** [Data platform and analytics architecture](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/01-Data-Platform-and-Analytics-Architecture.md) · 4 h
- [ ] **114.** [Data mesh, data contracts and master data](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/02-Data-Mesh-Data-Contracts-and-Master-Data.md) · 3 h
- [ ] **115.** [Streaming and real-time data architecture](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/03-Streaming-and-Real-Time-Data-Architecture.md) · 3 h
- [ ] **116.** [Integration architecture patterns (iPaaS, ESB, API-led, B2B)](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/04-Integration-Architecture-Patterns.md) · 4 h
- [ ] **117.** [Serverless and event-driven architecture on Azure](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/05-Serverless-and-Event-Driven-Architecture-on-Azure.md) · 3 h
- [ ] **118.** [Multi-tenant SaaS architecture](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/06-Multi-Tenant-SaaS-Architecture.md) · 4 h
- [ ] **119.** [Zero Trust security architecture](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/07-Zero-Trust-Security-Architecture.md) · 4 h
- [ ] **120.** [Hybrid, edge and IoT architecture](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/08-Hybrid-Edge-and-IoT-Architecture.md) · 3 h
- [ ] **121.** [Cloud migration and modernisation](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/09-Cloud-Migration-and-Modernisation.md) · 3 h
- [ ] **122.** [Azure VMware Solution](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/10-Azure-VMware-Solution.md) · 2 h
- [ ] **123.** [SAP on Azure](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/11-SAP-on-Azure.md) · 3 h
- [ ] **124.** [High-performance computing on Azure](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/12-High-Performance-Computing-on-Azure.md) · 2 h
- [ ] **125.** [Compliance, privacy and data residency](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/13-Compliance-Privacy-and-Data-Residency.md) · 3 h
- [ ] **126.** [Compliance in practice: DPDP, GDPR, PCI DSS and HIPAA](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/14-Compliance-in-Practice-DPDP-GDPR-PCI-DSS-and-HIPAA.md) · 3 h
- [ ] **127.** [Industry architecture: financial services](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/15-Industry-Architecture-Financial-Services.md) · 3 h
- [ ] **128.** [Industry architecture: healthcare](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/16-Industry-Architecture-Healthcare.md) · 3 h
- [ ] **129.** [Industry architecture: public sector](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/17-Industry-Architecture-Public-Sector.md) · 2 h
- [ ] **130.** [Power Platform and Microsoft 365 for architects](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/18-Power-Platform-and-Microsoft-365-for-Architects.md) · 2 h
- [ ] **131.** [Azure Virtual Desktop and Windows 365](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/19-Azure-Virtual-Desktop-and-Windows-365.md) · 4 h
- [ ] **132.** [AWS global infrastructure, IAM, EC2 and VPC](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/20-AWS-Global-Infrastructure-IAM-EC2-and-VPC.md) · 4 h
- [ ] **133.** [Amazon S3: storage classes, security, lifecycle and cost](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/21-Amazon-S3-Storage-Security-and-Cost.md) · 4 h
- [ ] **134.** [Azure, AWS and GCP service map and choosing a cloud](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/22-Azure-AWS-GCP-Service-Map-and-Choosing-a-Cloud.md) · 3 h
- [ ] **135.** [Azure services quick reference and in-memory data grids](08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/23-Azure-Services-Quick-Reference-and-In-Memory-Data-Grids.md) · 3 h
- [ ] **Checkpoint.** Choose a migration approach for five old systems, and map the design to AWS or GCP on one page.

## Stage 9: AI foundations and RAG
How models work, and how to ground them in your data.

- [ ] **136.** [When to use AI, and when something simpler is better](09%20AI%20Foundations%20and%20RAG/01-When-to-Use-AI.md) · 3 h
- [ ] **137.** [AI landscape and the machine learning lifecycle](09%20AI%20Foundations%20and%20RAG/02-AI-Landscape-and-ML-Lifecycle.md) · 3 h
- [ ] **138.** [ML algorithms and model evaluation](09%20AI%20Foundations%20and%20RAG/03-ML-Algorithms-and-Model-Evaluation.md) · 4 h
- [ ] **139.** [Deep learning and neural networks](09%20AI%20Foundations%20and%20RAG/04-Deep-Learning-and-Neural-Networks.md) · 4 h
- [ ] **140.** [Natural language processing and text representation](09%20AI%20Foundations%20and%20RAG/05-NLP-and-Text-Representation.md) · 3 h
- [ ] **141.** [Data science workflow and MLOps](09%20AI%20Foundations%20and%20RAG/06-Data-Science-Workflow-and-MLOps.md) · 4 h
- [ ] **142.** [Generative AI models and types](09%20AI%20Foundations%20and%20RAG/07-Generative-AI-Models-and-Types.md) · 4 h
- [ ] **143.** [LLMs: transformers, prompting and fine-tuning](09%20AI%20Foundations%20and%20RAG/08-LLMs-Transformers-Prompting-and-Fine-Tuning.md) · 5 h
- [ ] **144.** [How models reason and run efficiently: reasoning, caching, quantisation, experts, distillation](09%20AI%20Foundations%20and%20RAG/09-How-Models-Reason-and-Run-Efficiently.md) · 4 h
- [ ] **145.** [RAG fundamentals and pipeline](09%20AI%20Foundations%20and%20RAG/10-RAG-Fundamentals-and-Pipeline.md) · 3 h
- [ ] **146.** [Chunking, embeddings and vector databases](09%20AI%20Foundations%20and%20RAG/11-Chunking-Embeddings-and-Vector-Databases.md) · 4 h
- [ ] **147.** [Advanced retrieval, evaluation and optimisation](09%20AI%20Foundations%20and%20RAG/12-Advanced-Retrieval-Evaluation-and-Optimisation.md) · 4 h
- [ ] **148.** [RAG project structure and code walkthrough](09%20AI%20Foundations%20and%20RAG/13-RAG-Project-Structure-and-Code.md) · 3 h
- [ ] **149.** [Types of RAG systems (25 variants)](09%20AI%20Foundations%20and%20RAG/14-Types-of-RAG-Systems.md) · 3 h
- [ ] **150.** [Foundations and attack surface](09%20AI%20Foundations%20and%20RAG/15-AI-Security-Foundations-and-Attack-Surface.md) · 2 h
- [ ] **151.** [Frameworks and governance](09%20AI%20Foundations%20and%20RAG/16-AI-Security-Frameworks-and-Governance.md) · 2 h
- [ ] **152.** [Threat modelling AI systems](09%20AI%20Foundations%20and%20RAG/17-Threat-Modelling-AI-Systems.md) · 2 h
- [ ] **153.** [Data poisoning and model supply chain](09%20AI%20Foundations%20and%20RAG/18-Data-Poisoning-and-Model-Supply-Chain.md) · 3 h
- [ ] **154.** [Model attacks and AI privacy](09%20AI%20Foundations%20and%20RAG/19-Model-Attacks-and-AI-Privacy.md) · 3 h
- [ ] **155.** [OWASP LLM Top 10 and prompt injection](09%20AI%20Foundations%20and%20RAG/20-OWASP-LLM-Top-10-and-Prompt-Injection.md) · 3 h
- [ ] **156.** [RAG in production: security and operations](09%20AI%20Foundations%20and%20RAG/21-RAG-in-Production-Security-and-Operations.md) · 3 h
- [ ] **Checkpoint.** Build a small question-and-answer tool over ten documents that cites sources and says when it does not know.

## Stage 10: Agents and AI architecture
Tools, agents, MCP, evaluation and running AI in production.

- [ ] **157.** [LLM application architecture and RAG](10%20Agents%20and%20AI%20Architecture/01-LLM-Application-Architecture-and-RAG.md) · 4 h
- [ ] **158.** [AI agents and agentic AI fundamentals](10%20Agents%20and%20AI%20Architecture/02-AI-Agents-and-Agentic-AI-Fundamentals.md) · 4 h
- [ ] **159.** [Context engineering](10%20Agents%20and%20AI%20Architecture/03-Context-Engineering.md) · 3 h
- [ ] **160.** [Agent memory](10%20Agents%20and%20AI%20Architecture/04-Agent-Memory.md) · 3 h
- [ ] **161.** [Multi-agent systems](10%20Agents%20and%20AI%20Architecture/05-Multi-Agent-Systems.md) · 3 h
- [ ] **162.** [LangChain essentials](10%20Agents%20and%20AI%20Architecture/06-LangChain-Essentials.md) · 4 h
- [ ] **163.** [LangGraph: stateful agent workflows](10%20Agents%20and%20AI%20Architecture/07-LangGraph-Stateful-Agent-Workflows.md) · 4 h
- [ ] **164.** [Semantic Kernel and Microsoft Agent Framework](10%20Agents%20and%20AI%20Architecture/08-Semantic-Kernel-and-Microsoft-Agent-Framework.md) · 3 h
- [ ] **165.** [What is MCP](10%20Agents%20and%20AI%20Architecture/09-What-is-MCP.md) · 1.5 h
- [ ] **166.** [Architecture: host, client, server](10%20Agents%20and%20AI%20Architecture/10-MCP-Architecture-Host-Client-Server.md) · 2 h
- [ ] **167.** [Tools, resources, prompts](10%20Agents%20and%20AI%20Architecture/11-Tools-Resources-and-Prompts.md) · 2 h
- [ ] **168.** [Transports and request flow](10%20Agents%20and%20AI%20Architecture/12-Transports-and-Request-Flow.md) · 3 h
- [ ] **169.** [Building an MCP server](10%20Agents%20and%20AI%20Architecture/13-Building-an-MCP-Server.md) · 3 h
- [ ] **170.** [MCP security](10%20Agents%20and%20AI%20Architecture/14-MCP-Security.md) · 3 h
- [ ] **171.** [MCP clients, databases and integrations](10%20Agents%20and%20AI%20Architecture/15-MCP-Clients-Databases-and-Integrations.md) · 3 h
- [ ] **172.** [The Agent-to-Agent protocol (A2A)](10%20Agents%20and%20AI%20Architecture/16-Agent-to-Agent-Protocol-A2A.md) · 3 h
- [ ] **173.** [Securing AI agents](10%20Agents%20and%20AI%20Architecture/17-Securing-AI-Agents.md) · 3 h
- [ ] **174.** [Voice agents](10%20Agents%20and%20AI%20Architecture/18-Voice-Agents.md) · 3 h
- [ ] **175.** [Agents that use a computer](10%20Agents%20and%20AI%20Architecture/19-Computer-Use-Agents.md) · 3 h
- [ ] **176.** [Agent patterns and orchestration](10%20Agents%20and%20AI%20Architecture/20-Agent-Patterns-and-Orchestration.md) · 3 h
- [ ] **177.** [LLMOps, evaluation and responsible AI](10%20Agents%20and%20AI%20Architecture/21-LLMOps-Evaluation-and-Responsible-AI.md) · 3 h
- [ ] **178.** [AI system design: lifecycle, data, training and serving](10%20Agents%20and%20AI%20Architecture/22-AI-System-Design-Lifecycle-Data-Training-Serving.md) · 4 h
- [ ] **179.** [LLM and agentic system components deep dive](10%20Agents%20and%20AI%20Architecture/23-LLM-and-Agentic-System-Components.md) · 4 h
- [ ] **180.** [AI guardrails: architecture and implementation](10%20Agents%20and%20AI%20Architecture/24-AI-Guardrails-Architecture-and-Implementation.md) · 4 h
- [ ] **181.** [AI evals: Azure, AWS, GCP, Ragas and DeepEval](10%20Agents%20and%20AI%20Architecture/25-AI-Evals-Azure-AWS-GCP-Ragas-DeepEval.md) · 3 h
- [ ] **182.** [Testing AI agents with evals: traces, graders, trials and release gates](10%20Agents%20and%20AI%20Architecture/26-Testing-AI-Agents-with-Evals.md) · 3 h
- [ ] **183.** [The modern AI ecosystem: tool map](10%20Agents%20and%20AI%20Architecture/27-Modern-AI-Ecosystem-Tool-Map.md) · 3 h
- [ ] **184.** [AIDLC: the AI development lifecycle](10%20Agents%20and%20AI%20Architecture/28-AI-Development-Lifecycle-AIDLC.md) · 3 h
- [ ] **185.** [Microsoft Foundry: the platform for AI apps and agents](10%20Agents%20and%20AI%20Architecture/29-Microsoft-Foundry-Platform.md) · 3 h
- [ ] **Checkpoint.** Give an agent two tools, make one need approval, and pass a 20-question evaluation before release.

## Stage 11: Architect practice and capstones
The work around the design: money, people, decisions.

- [ ] **186.** [Quality attribute requirements: scenarios, ranking and tests](11%20Architect%20Practice%20and%20Capstones/01-Quality-Attribute-Requirements.md) · 3 h
- [ ] **187.** [Workshops and facilitation](11%20Architect%20Practice%20and%20Capstones/02-Workshops-and-Facilitation.md) · 2 h
- [ ] **188.** [Business case, TCO and estimation](11%20Architect%20Practice%20and%20Capstones/03-Business-Case-TCO-and-Estimation.md) · 3 h
- [ ] **189.** [Microsoft licensing, agreements and commercial models](11%20Architect%20Practice%20and%20Capstones/04-Microsoft-Licensing-Agreements-and-Commercial-Models.md) · 4 h
- [ ] **190.** [RFPs, proposals and client engagement](11%20Architect%20Practice%20and%20Capstones/05-RFP-Proposal-and-Client-Engagement.md) · 3 h
- [ ] **191.** [Architecture governance and technical debt](11%20Architect%20Practice%20and%20Capstones/06-Architecture-Governance-and-Technical-Debt.md) · 3 h
- [ ] **192.** [Architecture reviews](11%20Architect%20Practice%20and%20Capstones/07-Architecture-Reviews.md) · 2 h
- [ ] **193.** [Presenting to executives](11%20Architect%20Practice%20and%20Capstones/08-Presenting-to-Executives.md) · 2 h
- [ ] **194.** [Capstone case studies: three architecture packs](11%20Architect%20Practice%20and%20Capstones/09-Capstone-Case-Studies.md) · 8 h
- [ ] **195.** [Capstone A worked answer: retailer modernisation](11%20Architect%20Practice%20and%20Capstones/10-Capstone-A-Worked-Answer-Retailer-Modernisation.md) · 4 h
- [ ] **196.** [Capstone B worked answer: regulated document assistant](11%20Architect%20Practice%20and%20Capstones/11-Capstone-B-Worked-Answer-Regulated-Document-Assistant.md) · 4 h
- [ ] **197.** [Capstone C worked answer: B2B SaaS analytics](11%20Architect%20Practice%20and%20Capstones/12-Capstone-C-Worked-Answer-B2B-SaaS-Analytics.md) · 4 h
- [ ] **198.** [Azure certifications and career roadmap](11%20Architect%20Practice%20and%20Capstones/13-Azure-Certifications-and-Career-Roadmap.md) · 2 h
- [ ] **Checkpoint.** Present one capstone in 15 minutes, using the templates, to someone who will challenge it.

## Stage 12: Interview preparation
Practise explaining and deciding aloud.

- [ ] **199.** [System design for AI apps: scaling, caching, deployment and interview guide](12%20Interview%20Preparation/01-System-Design-Interview-for-AI-Apps.md) · 4 h
- [ ] **200.** [Solution Architect interview preparation](12%20Interview%20Preparation/02-Solution-Architect-Interview-Preparation.md) · 3 h
- [ ] **201.** [Scenario questions: cloud and Azure architecture](12%20Interview%20Preparation/03-Scenarios-Cloud-and-Azure-Architecture.md) · 3 h
- [ ] **202.** [Scenario questions: system design, APIs and microservices](12%20Interview%20Preparation/04-Scenarios-System-Design-APIs-and-Microservices.md) · 3 h
- [ ] **203.** [Scenario questions: identity, security and DevSecOps](12%20Interview%20Preparation/05-Scenarios-Identity-Security-and-DevSecOps.md) · 3 h
- [ ] **204.** [Scenario questions: .NET, containers and front end](12%20Interview%20Preparation/06-Scenarios-DotNET-Containers-and-Front-End.md) · 2 h
- [ ] **205.** [Scenario questions: data, integration and migration](12%20Interview%20Preparation/07-Scenarios-Data-Integration-and-Migration.md) · 2 h
- [ ] **206.** [Scenario questions: production AI, RAG, agents and MCP](12%20Interview%20Preparation/08-Scenarios-Production-AI-RAG-and-Agents.md) · 3 h
- [ ] **207.** [Scenario questions: working as a Solution Architect](12%20Interview%20Preparation/09-Scenarios-Solution-Architect-Practice.md) · 2 h
- [ ] **208.** [Scenario questions: SOLID, design patterns and architectural patterns](12%20Interview%20Preparation/10-Scenarios-SOLID-Design-and-Architecture-Patterns.md) · 3 h
- [ ] **209.** [Real-time case study: e-commerce platform](12%20Interview%20Preparation/11-Real-Time-Case-Study-E-Commerce.md) · 3 h
- [ ] **210.** [Real-time case study: food delivery app](12%20Interview%20Preparation/12-Real-Time-Case-Study-Food-Delivery.md) · 3 h
- [ ] **211.** [Real-time case study: cab booking service](12%20Interview%20Preparation/13-Real-Time-Case-Study-Cab-Booking.md) · 3 h
- [ ] **212.** [Real-time case study: photo sharing app (Instagram style)](12%20Interview%20Preparation/14-Real-Time-Case-Study-Photo-Sharing.md) · 3 h
- [ ] **213.** [Scenario questions: platform, data and engineering fundamentals](12%20Interview%20Preparation/15-Scenarios-Platform-Data-and-Engineering-Fundamentals.md) · 4 h
- [ ] **214.** [Scenario questions: design, security, delivery and AI topics](12%20Interview%20Preparation/16-Scenarios-Design-Security-Delivery-and-AI-Gaps.md) · 4 h
- [ ] **215.** [AI engineering, ML and deep learning interview questions](12%20Interview%20Preparation/17-AI-Engineering-ML-and-Deep-Learning-Questions.md) · 3 h
- [ ] **216.** [LLM, RAG, agents and AI system design: advanced interview questions](12%20Interview%20Preparation/18-LLM-RAG-and-Agent-Advanced-Questions.md) · 4 h
- [ ] **217.** [Generative AI interview questions](12%20Interview%20Preparation/19-Generative-AI-Interview-Questions.md) · 3 h
- [ ] **218.** [RAG interview questions](12%20Interview%20Preparation/20-RAG-Interview-Questions.md) · 2 h
- [ ] **219.** [Scenario questions: enterprise, industry and newer topics](12%20Interview%20Preparation/21-Scenarios-Enterprise-Industry-and-Newer-Topics.md) · 4 h
- [ ] **Checkpoint.** Do two timed mock interviews: one design, one behavioural.
