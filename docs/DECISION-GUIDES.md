# One-page decision guides

> Information reflects December 2026. Azure first. Each guide gives a sensible starting point, not a rule. Write down why you decide differently.

**How to use a guide:** read the questions from top to bottom and stop at the first "yes". Then read the linked document before you build.

**Guides:** [Where to run code](#1-where-should-my-code-run) · [Where to store data](#2-where-should-my-data-live) · [How services talk](#3-how-should-services-talk) · [Which API style](#4-which-api-style) · [What stands in front](#5-what-stands-in-front-of-my-application) · [Who may enter](#6-how-do-people-and-programs-sign-in) · [How to release](#7-how-do-i-release-safely) · [How to stay available](#8-how-much-availability-do-i-need) · [How to migrate](#9-how-do-i-move-an-old-application) · [Whether to use AI](#10-do-i-need-ai-and-which-kind) · [How to split a system](#11-one-application-or-many-services) · [Where data may be](#12-in-which-region-and-under-which-rules)

## 1. Where should my code run?
| Ask in this order | If yes | AWS / GCP |
|---|---|---|
| Does it need a special operating system, driver or old software? | **Virtual machine** | EC2 / Compute Engine |
| Does it run only for a short time, after an event or by a clock? | **Azure Functions** | Lambda / Cloud Run functions |
| Is it a website or an API without special wishes? | **App Service** | Elastic Beanstalk, ECS Express Mode / Cloud Run |
| Are there several containers, but nobody to look after Kubernetes? | **Container Apps** | ECS with Fargate / Cloud Run |
| Do you need Kubernetes features **and** have a team for it? | **AKS** | EKS / GKE |

**Usual mistake:** AKS for three small services. **Read:** [Compute choices](../02%20Core%20Azure/04-Compute-Choices.md), [Azure Container Apps deep dive](../07%20Containers%20Delivery%20and%20DevSecOps/04-Azure-Container-Apps-Deep-Dive.md), [AKS in production: networking, identity, upgrades, scaling, cost](../07%20Containers%20Delivery%20and%20DevSecOps/05-AKS-in-Production.md).

## 2. Where should my data live?
| Ask in this order | If yes | AWS / GCP |
|---|---|---|
| Are they files, pictures or backups? | **Blob Storage** | S3 / Cloud Storage |
| Do several tables have to change together, always correctly? | **Azure SQL** or PostgreSQL | RDS, Aurora / Cloud SQL |
| Is there a clear key, very high load or many regions? | **Cosmos DB** | DynamoDB / Firestore, Bigtable |
| Is it a copy that may be lost, for speed? | **Azure Managed Redis** | ElastiCache / Memorystore |
| Do people search in text, or by meaning? | **Azure AI Search** | OpenSearch / Vertex AI Search |
| Is it for reports over years of data? | **Fabric** or Databricks | Redshift / BigQuery |

**When in doubt, choose a relational database.** **Usual mistake:** Cosmos DB without knowing the questions that will be asked. **Read:** [Storage and data services](../02%20Core%20Azure/05-Storage-and-Data-Services-Choices.md), [Data modelling and database choice](../03%20System%20Design/05-Data-Modelling-and-Database-Choice.md).

## 3. How should services talk?
| Ask in this order | If yes | AWS / GCP |
|---|---|---|
| Does the caller need the answer now? | **HTTP or gRPC**, with a timeout | The same |
| Is it an order that exactly one receiver must carry out? | **Service Bus queue** | SQS / Pub/Sub |
| Do several receivers want to know that something happened? | **Event Grid**, or a Service Bus topic | EventBridge, SNS / Pub/Sub, Eventarc |
| Is it a stream of very many events that may be read again? | **Event Hubs** | Kinesis, MSK / Pub/Sub |

**Always:** every receiver must be able to receive the same message twice. **Read:** [Azure messaging and eventing: Event Grid, Event Hubs, Service Bus](../06%20Integration%20and%20Microservices/01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md), [Idempotency and retries](../03%20System%20Design/12-Idempotency-and-Retries.md).

## 4. Which API style?
| Situation | Choose |
|---|---|
| Public API, or you are not sure | **REST** |
| Many different screens that need different pieces of the same data | **GraphQL** |
| Fast calls between your own services | **gRPC** |
| The server must report something to the browser, in one direction | **Server-Sent Events** |
| Both sides talk at any time, such as chat | **WebSocket** (Azure SignalR Service, Web PubSub) |
| Another company should learn about an event | **Webhook**, signed |

**Read:** [REST vs GraphQL vs gRPC](../04%20APIs%20Identity%20and%20Security/09-REST-vs-GraphQL-vs-gRPC.md), [Real-time communication: simplex, duplex, SSE, WebSockets](../06%20Integration%20and%20Microservices/14-Real-Time-Communication-Simplex-Duplex-SSE-and-WebSockets.md).

## 5. What stands in front of my application?
| You need | Azure | AWS / GCP |
|---|---|---|
| Users worldwide, web, protection and caching at the edge | **Front Door** | CloudFront with Global Accelerator / Cloud Load Balancing with CDN |
| One region, web traffic, distribution by address, WAF | **Application Gateway** | ALB / Application Load Balancer |
| Rules for API callers: keys, limits, versions | **API Management** | API Gateway / Apigee |
| Traffic that is not web, very fast | **Load Balancer** | NLB / Network Load Balancer |
| Only distribution by name (DNS) | **Traffic Manager** | Route 53 / Cloud DNS |

They can be **combined**: Front Door, then API Management, then the service. **Usual mistake:** the way round the front is left open. **Read:** [Traffic management, gateways and networking primer](../06%20Integration%20and%20Microservices/13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md).

## 6. How do people and programs sign in?
| Who | Use | Not |
|---|---|---|
| Employees | **Entra ID** with multi-factor sign-in | Own password table |
| Customers | **Entra External ID** | Azure AD B2C for new projects |
| Partners | **Entra B2B** guest access | A shared account |
| Azure service to Azure service | **Managed identity** | A password in a setting |
| GitHub to Azure | **Workload identity federation** | A stored secret |
| A program outside Azure | Certificate, or federation | A key that never expires |

**Remember:** signing in answers "who?". Every API must also check "may they?". **Read:** [SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](../04%20APIs%20Identity%20and%20Security/11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md), [Token issuance, scopes, audience and API access control](../04%20APIs%20Identity%20and%20Security/13-Token-Issuance-Scopes-Audience-and-API-Access-Control.md).

## 7. How do I release safely?
| Situation | Choose |
|---|---|
| Small internal application, a short break is acceptable | **Replace** at a quiet time |
| Several copies, old and new can work side by side | **Rolling** |
| You want to go back within seconds | **Blue-green** (slots in App Service) |
| Many users, the risk should grow slowly | **Canary**, 1, 10, 50, 100 percent |
| The code should go out, but the feature later | **Feature flag** |

**The database decides:** first add, then change over, and remove last. **Read:** [Deployment strategies in depth: rolling, blue-green, canary, A/B, shadow, rings, flags](../07%20Containers%20Delivery%20and%20DevSecOps/07-Deployment-Strategies-in-Depth-Rolling-Blue-Green-Canary-and-More.md).

## 8. How much availability do I need?
| Business says | Design |
|---|---|
| "One day without it is unpleasant" | One region, backups, tested restore |
| "One hour costs real money" | One region, **several zones** |
| "The region may fail, but we have a few hours" | Second region, prepared (*pilot light* or *warm standby*) |
| "It must continue at once, everywhere" | **Active in two regions**, with a rule for data conflicts |

**First ask what one hour costs,** then design. Each line costs much more than the one above. **Read:** [Well-Architected and disaster recovery](../02%20Core%20Azure/10-Well-Architected-Framework-and-Disaster-Recovery.md), [Multi-region architecture: active-passive, active-active and failover](../06%20Integration%20and%20Microservices/16-Multi-Region-Architecture.md).

## 9. How do I move an old application?
| Ask in this order | If yes |
|---|---|
| Does nobody need it any more? | **Switch it off** |
| Is there a ready product that does the same? | **Buy it as a service** |
| Is there a fixed date and a large amount of VMware? | [Azure VMware Solution](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/10-Azure-VMware-Solution.md) |
| Does it work, and does it change rarely? | **Move it to virtual machines** |
| Can the database or web server be managed instead? | **Small changes**: App Service, Azure SQL |
| Is it important, and does it change often? | **Rebuild it step by step** |

**Read:** [Cloud migration and modernisation](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/09-Cloud-Migration-and-Modernisation.md).

## 10. Do I need AI, and which kind?
| Ask in this order | If yes |
|---|---|
| Can the rule be written down? | **Normal code** |
| Do you predict a number or a class from many examples? | **Classical machine learning** |
| Is it about text or pictures, without own knowledge? | **A model with a good prompt** |
| Must it answer from your documents, with a source? | **RAG** |
| Must the style or format always be the same, and prompts are not enough? | **Fine-tuning** |
| Are the steps known? | **A workflow** with a model in some steps |
| Are the steps unknown before, and are mistakes affordable? | **An agent**, with limits and a person |

**Read:** [When to use AI, and when something simpler is better](../09%20AI%20Foundations%20and%20RAG/01-When-to-Use-AI.md), [RAG fundamentals and pipeline](../09%20AI%20Foundations%20and%20RAG/10-RAG-Fundamentals-and-Pipeline.md), [AI agents and agentic AI fundamentals](../10%20Agents%20and%20AI%20Architecture/02-AI-Agents-and-Agentic-AI-Fundamentals.md).

## 11. One application or many services?
| Signal | Choose |
|---|---|
| A new product, one team | **One well-organised application** (*modular monolith*) |
| Parts change at different speeds, several teams | **Split out** the part that hurts most |
| One part needs far more machines than the rest | **Split out** that part |
| "Everyone does microservices" | Not a reason |

**Read:** [Architectural styles](../03%20System%20Design/03-Architectural-Styles.md), [Foundations and decomposition](../06%20Integration%20and%20Microservices/05-Microservices-Foundations-and-Decomposition.md).

## 12. In which region, and under which rules?
1. **Law and contract:** where must the data stay? Backups and support access count, too.
2. **Distance:** where are the users?
3. **Services:** does the region have what you need, with zones?
4. **Price and carbon:** only when several regions are still left.

**Read:** [Compliance, privacy and data residency](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/13-Compliance-Privacy-and-Data-Residency.md), [Compliance in practice: DPDP, GDPR, PCI DSS and HIPAA](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/14-Compliance-in-Practice-DPDP-GDPR-PCI-DSS-and-HIPAA.md).

---
[Learning path](../LEARNING-PATH.md) · [Documents by topic](../TOPICS.md) · [12-week study plan](STUDY-PLAN-12-WEEKS.md)
