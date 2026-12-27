# 12-week study plan

> About 10 hours a week. It follows the core route of the [learning path](../LEARNING-PATH.md): 34 documents, about 116.5 hours. Information reflects December 2026.

**This is a first pass, not the whole roadmap.** After 12 weeks you can explain and draw a complete cloud solution. You then return for the documents that you left out.

## A good week
| Day | Time | What |
|---|---|---|
| Two evenings | 2 h each | Read. Close the page and explain it in your own words |
| One evening | 2 h | Do the hands-on part in a sandbox with a budget alert, and delete everything afterwards |
| Weekend | 3 h | The exercise, and the piece of work for the week |
| Any day | 1 h | Self-check questions from **last** week |

**If you fall behind,** do not read faster. Leave out the hands-on part of one document, or add a week. **If a topic is already familiar,** answer its self-check questions. If you get all of them right, skip it.

**One example for all weeks.** Use the same system every week, such as an online bookshop. Then twelve small pieces become one portfolio.

## Week 1: What an architect decides
**Reading and exercises, about 10 hours**
- [ ] Step 1: [Cloud fundamentals and shared responsibility](../01%20Start%20Here/01-Cloud-Fundamentals-and-Shared-Responsibility.md) · 2 h
- [ ] Step 6: [Requirements and trade-offs](../01%20Start%20Here/06-Requirements-and-Trade-offs.md) · 2 h
- [ ] Step 7: [Latency, throughput and capacity](../01%20Start%20Here/07-Latency-Throughput-and-Capacity-Budgets.md) · 3 h
- [ ] Step 9: [Networking and the request path](../01%20Start%20Here/09-Networking-and-the-Request-Path.md) · 3 h

**Produce:** One page: who uses the bookshop, five requirements with numbers, and the requests per second on a normal and on a busy day.

**Say aloud:** What happens between typing an address and seeing the page?

## Week 2: Network and identity
**Reading and exercises, about 10 hours**
- [ ] Step 13: [Azure networking fundamentals](../02%20Core%20Azure/02-Azure-Networking-Fundamentals.md) · 5 h
- [ ] Step 14: [Identity: Entra ID and RBAC](../02%20Core%20Azure/03-Identity-Entra-ID-and-RBAC.md) · 5 h

**Produce:** A drawing with a virtual network, subnets and private endpoints, and a table: who may do what.

**Say aloud:** Why is a managed identity better than a password in a setting?

## Week 3: Where code runs and data lives
**Reading and exercises, about 10 hours**
- [ ] Step 15: [Compute choices](../02%20Core%20Azure/04-Compute-Choices.md) · 5 h
- [ ] Step 16: [Storage and data services](../02%20Core%20Azure/05-Storage-and-Data-Services-Choices.md) · 5 h

**Produce:** Two decision records: one for compute and one for the database. Compare with the [decision guides](DECISION-GUIDES.md) afterwards.

**Say aloud:** Why did you **not** choose Kubernetes?

## Week 4: Build it, pay for it, protect it
**Reading and exercises, about 10 hours**
- [ ] Step 17: [IaC: Bicep and Terraform](../02%20Core%20Azure/06-Infrastructure-as-Code-Bicep-and-Terraform.md) · 3 h
- [ ] Step 19: [Cost management and FinOps](../02%20Core%20Azure/08-Cost-Management-and-FinOps.md) · 2 h
- [ ] Step 21: [Well-Architected and disaster recovery](../02%20Core%20Azure/10-Well-Architected-Framework-and-Disaster-Recovery.md) · 3 h
- [ ] Step 10: [Resources, URLs, HTTP methods](../01%20Start%20Here/10-Resources-URLs-and-HTTP-Methods.md) · 2 h

**Produce:** One resource as Bicep, a list of cost drivers, and the recovery targets agreed with an imagined business.

**Say aloud:** What does one hour of downtime cost, and what are we willing to pay to avoid it?

## Week 5: Shape of an application
**Reading and exercises, about 10 hours**
- [ ] Step 25: [Caching, eviction and CDNs](../03%20System%20Design/01-Caching-Eviction-and-CDNs.md) · 3 h
- [ ] Step 26: [Application architecture and boundaries](../03%20System%20Design/02-Application-Architecture-and-Boundaries.md) · 3 h
- [ ] Step 27: [Architectural styles](../03%20System%20Design/03-Architectural-Styles.md) · 4 h

**Produce:** A container diagram of the bookshop, with the reason for its style.

**Say aloud:** When is one application better than ten services?

## Week 6: Data that grows
**Reading and exercises, about 9 hours**
- [ ] Step 29: [Data modelling and database choice](../03%20System%20Design/05-Data-Modelling-and-Database-Choice.md) · 3 h
- [ ] Step 32: [Replication, CAP and eventual consistency](../03%20System%20Design/08-Replication-CAP-and-Eventual-Consistency.md) · 3 h
- [ ] Step 34: [Message queues and pub/sub](../03%20System%20Design/10-Message-Queues-and-Pub-Sub.md) · 3 h

**Produce:** A data model with five tables, and a list: what must be exact, and what may be a few seconds old?

**Say aloud:** Why may the number of reviews be old, but not the stock at checkout?

## Week 7: When things go wrong
**Reading and exercises, about 8.5 hours**
- [ ] Step 36: [Idempotency and retries](../03%20System%20Design/12-Idempotency-and-Retries.md) · 3 h
- [ ] Step 38: [Circuit breakers, resilience, DR](../03%20System%20Design/14-Circuit-Breakers-Resilience-and-Disaster-Recovery.md) · 3 h
- [ ] Step 22: [Architecture documentation and stakeholder skills](../02%20Core%20Azure/11-Architecture-Documentation-and-Stakeholder-Skills.md) · 2.5 h

**Produce:** A table of five failures: how do we notice, what does the customer see, what do we do?

**Say aloud:** The payment service does not answer. Tell the story second by second.

## Week 8: Who may enter
**Reading and exercises, about 9 hours**
- [ ] Step 57: [SSO, SAML, OAuth 2.0, OIDC, JWT and API keys explained](../04%20APIs%20Identity%20and%20Security/11-SSO-SAML-OAuth2-OIDC-JWT-and-API-Keys-Explained.md) · 4 h
- [ ] Step 58: [Tokens: access, ID, refresh and silent authentication](../04%20APIs%20Identity%20and%20Security/12-Tokens-Access-ID-Refresh-and-Silent-Authentication.md) · 3 h
- [ ] Step 83: [Foundations and decomposition](../06%20Integration%20and%20Microservices/05-Microservices-Foundations-and-Decomposition.md) · 2 h

**Produce:** A sequence diagram: a customer signs in and calls the API.

**Say aloud:** What is the difference between an ID token and an access token?

## Week 9: Connect and distribute
**Reading and exercises, about 9 hours**
- [ ] Step 79: [Azure messaging and eventing: Event Grid, Event Hubs, Service Bus](../06%20Integration%20and%20Microservices/01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md) · 4 h
- [ ] Step 91: [Traffic management, gateways and networking primer](../06%20Integration%20and%20Microservices/13-Traffic-Management-Load-Balancing-Gateways-and-Networking-Primer.md) · 5 h

**Produce:** The path of an order as a drawing, from the browser through the gateway to the queue and the email.

**Say aloud:** Front Door, Application Gateway, API Management: who does what?

## Week 10: Security, and a first look at AI
**Reading and exercises, about 8 hours**
- [ ] Step 102: [Foundations: shift left/right, CIA, CVSS](../07%20Containers%20Delivery%20and%20DevSecOps/08-DevSecOps-Foundations.md) · 2 h
- [ ] Step 106: [Threat modelling](../07%20Containers%20Delivery%20and%20DevSecOps/12-Threat-Modelling.md) · 3 h
- [ ] Step 136: [When to use AI, and when something simpler is better](../09%20AI%20Foundations%20and%20RAG/01-When-to-Use-AI.md) · 3 h

**Produce:** A threat model with your five greatest dangers. And one idea for AI in the bookshop, with the reason for or against it.

**Say aloud:** Which attack would hurt us most, and what stops it?

## Week 11: AI in a system
**Reading and exercises, about 12 hours**
- [ ] Step 143: [LLMs: transformers, prompting and fine-tuning](../09%20AI%20Foundations%20and%20RAG/08-LLMs-Transformers-Prompting-and-Fine-Tuning.md) · 5 h
- [ ] Step 145: [RAG fundamentals and pipeline](../09%20AI%20Foundations%20and%20RAG/10-RAG-Fundamentals-and-Pipeline.md) · 3 h
- [ ] Step 158: [AI agents and agentic AI fundamentals](../10%20Agents%20and%20AI%20Architecture/02-AI-Agents-and-Agentic-AI-Fundamentals.md) · 4 h

**Produce:** A drawing of an assistant that answers questions about books and orders, with sources, limits and a person in the loop. This is the fullest week: spread it over two if necessary.

**Say aloud:** What happens when the model is wrong?

## Week 12: Put it together
**Reading and exercises, about 11 hours**
- [ ] Step 194: [Capstone case studies: three architecture packs](../11%20Architect%20Practice%20and%20Capstones/09-Capstone-Case-Studies.md) · 8 h
- [ ] Step 200: [Solution Architect interview preparation](../12%20Interview%20Preparation/02-Solution-Architect-Interview-Preparation.md) · 3 h

**Produce:** The complete design of one case study in at most five pages, and a presentation of ten minutes.

**Say aloud:** Present your design to a friend. Let them ask "why?" five times.

## After the 12 weeks
| Your goal | Next |
|---|---|
| An interview soon | The interview route in the [learning path](../LEARNING-PATH.md#shorter-routes) |
| AI projects | The AI route in the same place |
| A certification | [Azure certifications and career roadmap](../11%20Architect%20Practice%20and%20Capstones/13-Azure-Certifications-and-Career-Roadmap.md) |
| Everything, thoroughly | Start again at stage 1, and read what you left out |

**Check yourself:** take your piece of work from week 1 and improve it with what you know now. The difference is your progress.

---
[Learning path](../LEARNING-PATH.md) · [Decision guides](DECISION-GUIDES.md) · [Documents by topic](../TOPICS.md)
