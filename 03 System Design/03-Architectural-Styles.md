# 03 Architectural styles: choosing the overall shape of a system

**Step 27 of 219** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 4 h


> Information reflects December 2026. **Web-checked (Dec 2026):** the Azure Architecture Center architecture-styles guide describes a style as a family of architectures that share certain characteristics, and lists N-tier, Web-Queue-Worker, Microservices, Event-driven, Big data and Big compute. The other styles here (modular monolith, service-based, hexagonal, microkernel, space-based, pipeline, peer-to-peer) come from the wider architecture literature and are tagged. Examples use a fictional online shop. No prices or limits are quoted; check current pricing.

## 1. Title and learning goals
- Tell apart an **architectural style**, an **architectural pattern** and a **design pattern**, and say which decision each one is.
- Describe twelve styles (monolith, modular monolith, layered or N-tier, service-based, microservices, event-driven, serverless, pipeline, microkernel, space-based, hexagonal, peer-to-peer) by shape, strengths, weaknesses and a typical Azure implementation.
- Choose a starting style from team size, domain clarity, scaling needs and operational maturity, and explain how the style should evolve.
- Recognise the failure modes of each style, above all the distributed monolith.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[Requirements and trade-offs](../01%20Start%20Here/06-Requirements-and-Trade-offs.md) and [Application architecture and boundaries](02-Application-Architecture-and-Boundaries.md). Comfort with the words *deploy*, *service*, *database* and *queue* is enough; everything else is defined here.

## 4. Why
The style is the **first big decision** and the most expensive to reverse. It decides how many things you deploy, how the parts talk to each other, where data lives, how a failure spreads, and how many teams can work without stepping on each other. Pick a style that does not fit the team or the problem and every later choice (patterns, frameworks, cloud services) fights it.

**Analogy for a novice: types of building.**

| Building analogy | Style | What it feels like |
|---|---|---|
| One big house with all rooms under one roof | Monolith | Simple to live in, one key. Renovating one room can disturb the whole house |
| One house, but rooms separated by real walls and doors | Modular monolith | Still one roof and one key, but each room has its own door and rules |
| A few apartment blocks on one estate | Service-based | A handful of larger buildings sharing the same utilities |
| A street of independent shops, each with its own till and landlord | Microservices | Each shop moves fast alone, but you need roads, signs and a council to make the street work |
| A train station where everything reacts to announcements | Event-driven | Nobody calls anybody, they listen to the board |

Three levels are easy to mix up, so fix them now. This document is the **top row**.

| Level | Question it answers | Scope | Examples | Cost to change later |
|---|---|---|---|---|
| **Architectural style** | What overall shape does the whole system take? | Whole system | Monolith, microservices, event-driven | Very high |
| **Architectural pattern** | How do we solve this recurring system-level problem? | A few components or services | CQRS, Strangler Fig, Saga, Sidecar, Cache-Aside | Medium to high |
| **Design pattern** | How do we arrange classes and objects inside one component? | One codebase | Strategy, Factory, Decorator, Repository | Low to medium |

The next two documents cover the other rows: [Architectural patterns](15-Architectural-Patterns.md) and [Design patterns and principles](../05%20Building%20Applications/03-Design-Patterns-and-Principles.md). **The same idea often appears at all three levels.** A *Decorator* in code, a *Sidecar* next to a service and a *service mesh* across a platform all wrap behaviour around something without changing it. Seeing that is what separates memorising names from understanding architecture.

## 5. What it is
**An architectural style is a named family of architectures that share characteristics.** It constrains structure: what the parts are, which way dependencies point, how parts communicate, and how the whole is deployed. Styles are not mutually exclusive. Most real systems **combine** them: a modular monolith whose background work is event-driven and whose search is a separate service.

**The twelve styles at a glance.** unless noted. The Azure column is a typical shape, not the only one.

| # | Style | Core idea | Strong at | Weak at | Typical Azure shape |
|---|---|---|---|---|---|
| 1 | **Monolith** | One deployable unit, one process, usually one database | Simplicity, speed to first release, easy debugging, in-process calls | Scaling parts independently, large teams, long build and release cycles as it grows | App Service or Container Apps, one SQL database |
| 2 | **Modular monolith** | One deployable, but hard internal module boundaries and module-owned data | Most of the monolith's simplicity with a path to services | Needs discipline: boundaries are enforced by tooling and review, not by the network | Same hosting as a monolith, plus architecture tests |
| 3 | **Layered or N-tier** | Horizontal layers (presentation, business, data) with dependencies pointing down. *Layers* are logical, *tiers* are physical machines | Familiar, easy to teach, clear place for each concern | Change cuts across layers, so teams collide. Business logic leaks into the wrong layer | App Service or VMs in tiers, with subnets as boundaries. The Azure guide notes N-tier is common in IaaS and mixed IaaS/PaaS solutions |
| 4 | **Web-Queue-Worker** (web-queue-worker) | Web front end, a message queue, a back-end worker for slow or heavy work | Simple, PaaS-friendly, decouples slow work from the request | Large domains get tangled. Worker and web grow into monoliths | App Service + Service Bus or Storage Queues + Functions or WebJobs |
| 5 | **Service-based** | A **few coarse services** (often 4 to 12) around business capabilities, often sharing one database | Pragmatic middle ground, cheaper to run than microservices, partial independent deploys | Shared database couples services. Not as independent as microservices | Container Apps or App Service per service |
| 6 | **Microservices** | Many small services, each owning its data and deployable alone | Independent deploy and scale, team autonomy, fault isolation, polyglot choice | Operational and data complexity: network failures, eventual consistency, observability, platform cost. The Azure guide says it needs a mature development and DevOps culture | AKS or Container Apps, API Management, Service Bus |
| 7 | **Event-driven** | Producers emit events and consumers react, usually through a broker. Two topologies: **broker** (no central coordinator) and **mediator** (a coordinator directs steps) | Loose coupling, scale, real-time reaction, multiple consumers of one fact | Hard to trace, ordering, duplicates, eventual consistency, debugging | Event Grid, Event Hubs, Service Bus, Functions |
| 8 | **Serverless / function-based** | Small functions triggered by events or requests, platform manages servers | Scale to zero, pay per use, fast to build | Cold starts, execution limits, state management, vendor coupling, many tiny pieces | Azure Functions (Flex Consumption), Logic Apps, Durable Functions |
| 9 | **Pipeline (pipe and filter)** | Data flows through a chain of independent steps | Reusable steps, easy to test each stage, natural for ETL and media | Poor for interactive request-reply. Error handling across stages | Data Factory, Fabric pipelines, Functions chains, Durable Functions |
| 10 | **Microkernel (plugin)** | A small stable core plus plugins that add features | Extensibility, customer-specific behaviour, isolation of change | Plugin contracts must stay stable. Plugin sprawl | IDEs and rule engines. In Azure: extension points via APIs, Functions or policy |
| 11 | **Space-based** | State held in a replicated in-memory data grid to remove the database bottleneck | Extreme read and write scale, bursty traffic | Complex, expensive to run, data consistency work, rare outside a few domains | Azure Managed Redis or Cosmos DB as a grid-like tier (see note below) |
| 12 | **Hexagonal / Clean / Onion** (ports and adapters) | Business logic in the centre. Everything outside (UI, database, queue) plugs in through interfaces. **Dependencies point inward** | Testable core, swap infrastructure, protects the domain from framework churn | More types and indirection. Over-engineering for simple CRUD | Not a hosting shape: it is how you structure the *inside* of any service |

**Also in the Azure guide (web-checked):** **Big data** (batch and stream pipelines, with managed services such as Microsoft Fabric simplifying the platform) and **Big compute** (simulation, risk modelling, rendering, using services such as Azure Batch). These are specialised for workloads with that profile. **Peer-to-peer** (no central server; each node is client and server) is a further style, relevant to blockchain and file sharing and rare in business architecture.

**Note on space-based and Azure.** There is no single Azure product called a space-based platform. In-memory data grid ideas appear in [Azure services quick reference and in-memory data grids](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/23-Azure-Services-Quick-Reference-and-In-Memory-Data-Grids.md). Treat any "space-based on Azure" design as a custom assembly and justify it carefully.

**Styles versus principles.** *Domain-Driven Design* is not a style. It is a way of finding the **boundaries** (bounded contexts) that a modular monolith, service-based or microservices style then implements. See [Foundations and decomposition](../06%20Integration%20and%20Microservices/05-Microservices-Foundations-and-Decomposition.md).

## 6. How it works
**1. The deployment spectrum.** The styles from monolith to serverless trade *simplicity* against *independence*.

![Animated diagram: 6. How it works](../images/03-03-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    M[Monolith: 1 deployable] -->|add internal boundaries| MM[Modular monolith: 1 deployable, many modules]
    MM -->|extract the few that need it| SB[Service-based: 4 to 12 services]
    SB -->|split further, own data per service| MS[Microservices: many small services]
    MS -->|remove server management| SL[Serverless: functions and events]
    M -.simplest to run.-> SIMPLE[Fewer moving parts]
    SL -.most independence.-> INDEP[Most to operate and observe]
```

</details>

Moving right buys independent deployment and scaling and costs operational complexity. **Move only as far as a real need pushes you.**

**2. Layered versus hexagonal: which way dependencies point.** This is the most misunderstood difference. In layered the *business logic depends on the data layer*. In hexagonal the *data code depends on the business logic's interface*.

![Animated diagram: 6. How it works](../images/03-03-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph LAY[Layered: dependencies point down]
        L1[Presentation layer] --> L2[Business logic layer]
        L2 --> L3[Data access layer]
        L3 --> L4[(Database)]
    end
    subgraph HEX[Hexagonal: dependencies point inward]
        A1[HTTP controller: adapter] --> P1[Input port: use case interface]
        P1 --> C[Domain and application core]
        C --> P2[Output port: repository interface]
        A2[SQL adapter] -.implements.-> P2
        A2 --> DB[(Database)]
    end
```

</details>

*Why it matters:* in hexagonal you can test the core with a fake repository and no database, and swap SQL for Cosmos DB by writing one new adapter.

**3. Event-driven: two topologies.**

![Animated diagram: 6. How it works](../images/03-03-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph BR[Broker topology: no central coordinator]
        P[Order service] -->|OrderPlaced| BK[[Broker: Service Bus or Event Grid]]
        BK --> S1[Payment service]
        BK --> S2[Inventory service]
        BK --> S3[Email service]
    end
    subgraph MD[Mediator topology: a coordinator directs]
        R[Request] --> MED[Orchestrator]
        MED -->|step 1| T1[Payment]
        MED -->|step 2| T2[Inventory]
        MED -->|step 3| T3[Shipping]
    end
```

</details>

Broker is more decoupled and harder to follow. Mediator (orchestration) is easier to follow and reason about, with the coordinator as a coupling point. See [Workflows, sagas and outbox](13-Workflows-Sagas-and-Outbox.md).

**4. The same feature in each style** (*place an order* in the online shop).

| Style | Where "place order" lives | How it reaches payment |
|---|---|---|
| Monolith | One class in the web app | In-process method call, one database transaction |
| Modular monolith | `Ordering` module | Calls the `Payments` module through its public interface. Same transaction or an outbox |
| Layered | Controller → OrderService → OrderRepository | Service calls a PaymentService in the same layer |
| Web-Queue-Worker | Web accepts the request and enqueues | A worker picks it up and calls the payment provider |
| Service-based | `Order` service | HTTP or message call to the `Billing` service |
| Microservices | `Order` service with its own database | Event `OrderPlaced`, payment service reacts, saga completes or compensates |
| Serverless | HTTP-triggered function writes order, emits event | Another function, triggered by that event, charges the card |

**5. How to choose a starting style.**

![Animated diagram: 6. How it works](../images/03-03-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    Q1{Small team or unclear domain?} -->|yes| A1[Start with a modular monolith]
    Q1 -->|no| Q2{Parts with very different scaling or release needs?}
    Q2 -->|no| A2[Modular monolith or service-based]
    Q2 -->|yes| Q3{Mature DevOps and platform team?}
    Q3 -->|no| A3[Service-based: extract only the hot parts]
    Q3 -->|yes| A4[Microservices for the parts that need independence]
    A1 --> Z[Add event-driven or serverless inside any of these where it fits]
    A2 --> Z
    A3 --> Z
    A4 --> Z
```

</details>

### In short: vertical slice architecture
Layered code groups files by type: controllers, services, repositories. **Vertical slices** group by feature: everything for "Approve claim" sits together. A change then touches one folder. Slices suit applications with many separate use cases. Some duplication is accepted, and shared rules move into the domain model when they truly repeat. It combines well with a modular monolith and [domain-driven design](04-Domain-Driven-Design-and-Event-Storming.md).

## 7. Need and when to use it
**Use the question "what forces are acting on this system?"**

| Force | Pushes you towards | Pushes you away from |
|---|---|---|
| Small team (a handful of engineers) | Modular monolith, web-queue-worker | Microservices |
| Domain still being discovered | Modular monolith (boundaries are cheap to move) | Early microservices (wrong boundaries are costly) |
| Parts with very different load profiles | Extract that part as a service or function | Scaling the whole monolith for one hot spot |
| Many teams, release collisions | Service-based or microservices aligned to teams (Conway's law) | One shared deployable |
| Spiky, event-shaped, often idle workload | Serverless, event-driven | Always-on VMs |
| Heavy batch or data transformation | Pipeline, big data or big compute | Request-reply web tier |
| Need for customer-specific extensions | Microkernel | Hard-coded branching |
| Strong regulatory isolation of a component | Separate service with its own data and identity | Shared database |

**When not to move to microservices:** when the team is small, when one release cadence suits everyone, when the domain boundaries are unclear, or when nobody owns platform, monitoring and on-call. Many organisations have moved *back* from too-fine services to larger ones for these reasons (a widely discussed trend; look for recent engineering write-ups to read first-hand, marked "verify").

**When a monolith is the right final answer:** a modest, stable, internal line-of-business application. A well-structured monolith is not a failure.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Host a monolith or modular monolith | App Service, Container Apps | Elastic Beanstalk, Amazon ECS Express Mode, ECS Fargate | App Engine, Cloud Run | Docker on a VM, Heroku-style PaaS |
| Web-queue-worker | App Service + Service Bus or Storage Queues + Functions or WebJobs | Beanstalk with worker environment, SQS + Lambda | Cloud Run + Pub/Sub or Cloud Tasks | RabbitMQ + worker processes |
| Microservices runtime | AKS, Container Apps, Service Fabric | EKS, ECS | GKE, Cloud Run | Self-managed Kubernetes, Nomad |
| Event backbone | Service Bus, Event Grid, Event Hubs | SNS, SQS, EventBridge, Kinesis, MSK | Pub/Sub, Eventarc | Kafka, RabbitMQ, NATS |
| Serverless functions | Azure Functions (Flex Consumption recommended for new apps), Logic Apps | Lambda, Step Functions | Cloud Run functions, Workflows | Knative, OpenFaaS |
| Pipelines and data flow | Data Factory, Fabric pipelines, Durable Functions | Glue, Step Functions, MWAA | Dataflow, Composer | Airflow, dbt, Apache Beam |
| In-memory data grid (space-based flavour) | Azure Managed Redis, Cosmos DB | ElastiCache, MemoryDB | Memorystore | Hazelcast, Apache Ignite, Redis |
| Big compute and batch | Azure Batch, CycleCloud | AWS Batch, ParallelCluster | Cloud Batch | Slurm, HTCondor |
| Big data platform | Microsoft Fabric, Databricks | EMR, Redshift, Glue | BigQuery, Dataproc | Spark, Trino, Flink |

**Decision rule:** the *hosting service* follows the *style*, never the reverse. Pick the style from the forces above, then pick the cheapest Azure service that can run it. AWS and GCP offer near-equivalents for every row; choose another cloud when the organisation already runs there, a required service is missing, or a data-residency rule says so.

## 9. How to use it (hands-on, Azure first)
**Goal:** build the *shape* of a modular monolith in .NET, enforce its boundaries with a test, then extract one module. Uses placeholders only. Package names and flags are marked "verify".

**Step 1. Lay out the solution.** One deployable host, one project per module's public contract, one per module's internals.

```
src/
  Shop.Host/                 composition root, the only deployable
  Modules/
    Ordering/
      Ordering.Contracts/    public: interfaces and DTOs only
      Ordering.Core/         internal: domain, handlers, DbContext
    Catalog/
      Catalog.Contracts/
      Catalog.Core/
tests/
  Shop.ArchitectureTests/
```

**Step 2. Make each module expose a contract and register itself.**

```csharp
// Ordering.Contracts: the only thing other modules may reference
public interface IOrderingApi
{
    Task<OrderSummary> PlaceOrderAsync(PlaceOrderRequest request, CancellationToken ct);
}

// Ordering.Core: internal implementation and registration
public static class OrderingModule
{
    public static IServiceCollection AddOrderingModule(
        this IServiceCollection services, IConfiguration config)
    {
        services.AddDbContext<OrderingDbContext>(o =>
            o.UseSqlServer(config.GetConnectionString("Shop"))); // value comes from configuration, never hard-coded
        services.AddScoped<IOrderingApi, OrderingApi>();          // OrderingApi is internal
        return services;
    }
}
```

**Step 3. Give each module its own database schema.** In `OrderingDbContext.OnModelCreating`, call `modelBuilder.HasDefaultSchema("ordering")`. Rule: **no module reads another module's tables**. This one rule is what keeps extraction possible later.

**Step 4. Enforce the boundary with a test.** Boundaries held only by good intentions erode.

```csharp
// NetArchTest.Rules or ArchUnitNET (verify package and API)
[Fact]
public void Catalog_must_not_depend_on_Ordering_internals()
{
    var result = Types.InAssembly(typeof(CatalogMarker).Assembly)
        .ShouldNot().HaveDependencyOn("Shop.Ordering.Core")
        .GetResult();
    Assert.True(result.IsSuccessful);
}
```

**Step 5. Deploy the host** as one Container App or App Service. Check the Azure CLI reference for current flags (verify):

```bash
az containerapp up --name shop-host --resource-group <rg> --source ./src/Shop.Host --ingress external
```

**Step 6. Extract one module (rehearsal).** Choose the module with the clearest reason (for example `Catalog` search). Create a second host project that registers *only* that module and exposes `ICatalogApi` over HTTP. Replace in-process callers with a generated HTTP client. Deploy it as a second container app. Notice what you now need: timeouts, retries, authentication between services, tracing across the boundary. That list is the real price of the next style.

**AWS and GCP equivalents.** Container hosts: Amazon ECS Express Mode or ECS Fargate (AWS), Cloud Run (GCP). Boundary tests are language-level and cloud-independent.

## 10. Architecture patterns and a reference scenario
**Reference scenario: an online shop that grows over three years.** The point is that the style **changes as forces change**; it is not chosen once.

| Stage | Forces | Style | Shape |
|---|---|---|---|
| Year 0: launch | Four engineers, domain unclear, must ship in months | **Modular monolith** | One App Service, one SQL database with a schema per module |
| Year 1: slow emails, checkout stalls under load | Slow work blocks requests | **+ Web-queue-worker** | Order confirmation and invoice generation move to Service Bus + Functions |
| Year 2: product search is the hot spot, two teams collide | One module has a different scaling and release need | **+ Service-based** | Search extracted to its own service with its own index. The rest stays one deployable |
| Year 3: partners need real-time stock and shipping events | Many consumers of the same facts | **+ Event-driven** | Domain events published through Service Bus topics and Event Grid |

![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-03-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph Y0[Year 0]
        H0[Shop host: Ordering, Catalog, Billing modules] --> DB0[(SQL, schema per module)]
    end
    subgraph Y1[Year 1]
        H1[Shop host] --> Q1[[Service Bus queue]]
        Q1 --> W1[Functions worker: emails and invoices]
    end
    subgraph Y3[Year 3]
        H3[Shop host] --> T3[[Topics: OrderPlaced, StockChanged]]
        S3[Search service] --> IDX[(Search index)]
        T3 --> S3
        T3 --> P3[Partner webhooks]
    end
    Y0 --> Y1 --> Y3
```

</details>

Each step was triggered by a **measured pain**, not by fashion. That is the habit to build. The full end-to-end version of this thinking is the [Ticketing capstone](22-Ticketing-Capstone.md).

**Combining styles is normal.** Pattern catalogue for what to add at each step: [Architectural patterns](15-Architectural-Patterns.md) (Strangler Fig for extraction, Queue-Based Load Leveling for stage 1, Competing Consumers for the worker).

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Monoliths fail as a unit but are simpler to make highly available. Microservices isolate failures but add network failure modes. Event-driven needs dead-letter handling and idempotency. |
| Security | A larger deployable means a larger blast radius. Many services mean many identities and trust boundaries to secure. Event-driven systems need authorisation on who may publish and subscribe. |
| Cost Optimization | Monoliths are cheapest to run and operate at small scale. Microservices add platform, observability and network cost. Serverless can be cheap for spiky load and costly for steady heavy load. Check current pricing. |
| Operational Excellence | More deployables need stronger CI/CD, tracing, runbooks and on-call. The style you can operate beats the style that looks modern. |
| Performance Efficiency | Independent scaling is the headline benefit of services and serverless. Modular monoliths scale out as one unit. In-process calls beat network calls for latency. |

## 12. Security, governance and cost
- **Blast radius.** A monolith with one compromised dependency exposes everything in it. Microservices limit blast radius only if each service has its own identity and least-privilege access. A shared database credential defeats the benefit.
- **Trust between services.** Every service-to-service call needs authentication, ideally managed identities and short-lived tokens, never shared keys. See [Security and trust boundaries](16-Security-and-Trust-Boundaries.md).
- **Events and authorisation.** In event-driven systems, *who may publish* and *who may subscribe* are access decisions. Treat event payloads as untrusted input.
- **Data governance.** Module-owned or service-owned data makes data classification and deletion obligations easier to assign. A shared database makes them harder.
- **Cost governance.** Tag per service or module so cost can be attributed to teams. Do not quote or assume prices: check current pricing for each service chosen.
- **Compliance.** A regulated component (payments, health) is often best isolated as its own service or module with its own audit trail.

## 13. Common pitfalls and anti-patterns
- **Distributed monolith.** Many services that must be deployed together, share a database, or call each other in long synchronous chains. You pay for microservices and get none of the independence.
- **Microservices as the first step** for a small team with an unclear domain. Wrong boundaries are expensive to move once they are network and database boundaries.
- **Shared database between services.** Any service can change another's data. Coupling returns through the schema.
- **Leaky layers.** Business rules in controllers or SQL in the UI because 'it was quicker'. Layered with no rules becomes a ball of mud.
- **Architecture by CV or conference.** Choosing a style because it is fashionable, not because of a force acting on the system.
- **Event spaghetti.** Dozens of events with no owner or catalogue, so nobody can say what happens when an order is placed.
- **Nano-services.** Services so small that every use case needs five network calls.
- **Ignoring Conway's law.** Systems tend to mirror the communication structure of the organisation. Fight it only on purpose.
- **Treating N-tier on VMs as the only option** when PaaS or containers would reduce operations.

## 14. Solution Architect decision lens
**Trade-offs:** Monolith simplicity versus service independence. Synchronous clarity versus event decoupling. Uniform platform versus right tool per service. Short-term speed versus long-term flexibility. **Stakeholder questions:** How many teams and how many deploys per week? How well do we understand the domain? What is our on-call and observability capability? Which parts have different scaling, availability or compliance needs? What is the cost of a wrong boundary? **Checklist:** Forces listed. Starting style chosen with a stated reason. Boundaries enforced by a test or platform, not by hope. Evolution triggers written down (for example, 'extract search when p95 exceeds the agreed target for two weeks'). Operability confirmed before splitting.

## 15. Glossary
- **Architectural style:** a named family of architectures sharing characteristics, deciding the overall shape of a system.
- **Architectural pattern:** a reusable solution to a recurring system-level problem, smaller than a style.
- **Design pattern:** a reusable arrangement of classes and objects inside one component.
- **Monolith:** a single deployable unit.
- **Modular monolith:** a single deployable unit with enforced internal module boundaries.
- **Layer versus tier:** a layer is a logical grouping of code. A tier is a physical or deployment boundary.
- **Microservice:** a small, independently deployable service that owns its data.
- **Broker topology:** event-driven design with no central coordinator.
- **Mediator (orchestrator) topology:** event-driven design with a central coordinator directing steps.
- **Port and adapter:** a port is an interface owned by the core. An adapter is code that connects a technology to it.
- **Bounded context:** a boundary within which a domain model is consistent. Used to place service or module boundaries.
- **Conway's law:** a system's structure tends to copy the communication structure of the organisation that builds it.
- **Distributed monolith:** services that behave like a monolith because they cannot change or deploy independently.

## 16. Self-check questions and an exercise
1. What is the difference between an architectural style and an architectural pattern? Give one example of each.
2. Why is a modular monolith often a better starting point than microservices for a four-person team?
3. In a layered architecture, which way do dependencies point? How does hexagonal differ?
4. A system has twelve services but they must be released together and share one database. What is it called and what is the cheapest fix?
5. Name two forces that justify extracting a module into its own service.
6. When is event-driven a poor choice?

**Exercise.** A 20-person company runs a monolithic internal HR portal on one VM. Three things hurt: a monthly payroll run slows the whole portal, two teams collide on every release, and the company wants a partner-facing API. (a) List the forces. (b) Propose a target style and a three-step migration path, naming Azure services. (c) State what you would **not** do and why. (d) Write two evolution triggers that would tell you to go further.

**Answers.** 1) A style is the overall shape of the whole system (for example microservices). A pattern solves a recurring problem inside that shape (for example Circuit Breaker). 2) Boundaries are cheap to move inside one codebase, there is one thing to deploy and debug, and the team can learn the domain before committing to network boundaries. 3) Layered: dependencies point down towards the data layer. Hexagonal: dependencies point inward to the domain, and data code implements interfaces the domain defines. 4) A distributed monolith. The cheapest fix is often to merge services that always change together into one service or module, and give any that must stay separate their own data. 5) Different scaling needs, a different release cadence or ownership, a compliance isolation need, or a different technology requirement. 6) When you need strong immediate consistency across steps, a simple request-reply flow is enough, or the team cannot yet trace and operate asynchronous flows. Exercise sketch: forces are a payroll batch with different load, release collisions and an external API. Target: modular monolith for the portal, payroll as a worker (web-queue-worker with Service Bus and Functions), and the partner API fronted by API Management over a dedicated service. Steps: (1) introduce module boundaries and tests, (2) move payroll to a queue-driven worker, (3) expose the partner API through API Management. Do not split everything into microservices: the team and domain do not justify it. Triggers: payroll worker queue age exceeds an agreed limit; partner API traffic needs independent scaling or a separate release cadence.

## 17. Further reading
- Azure Architecture Center, architecture styles guide: [learn.microsoft.com/azure/architecture/guide/architecture-styles](https://learn.microsoft.com/azure/architecture/guide/architecture-styles) (web-checked)
- Azure Architecture Center, cloud design patterns: [learn.microsoft.com/azure/architecture/patterns](https://learn.microsoft.com/azure/architecture/patterns) (web-checked)
- Martin Fowler, 'Microservices' article: [martinfowler.com/articles/microservices.html](https://martinfowler.com/articles/microservices.html) (verify)
- Alistair Cockburn, 'Hexagonal architecture' (verify the current URL)
- Robert C. Martin, 'The Clean Architecture' blog post (verify the current URL)
- Mark Richards and Neal Ford, *Fundamentals of Software Architecture*, O'Reilly (verify the current edition)
- Sam Newman, *Building Microservices*, O'Reilly (verify the current edition)

## 18. Gaps identified and filled
**Also covered:** the three-level distinction, twelve styles with strengths and weaknesses, the layered versus hexagonal dependency direction, broker versus mediator topology, a decision flow, a runnable modular-monolith skeleton with an architecture test, and a staged evolution scenario. **Not covered here:** Domain-Driven Design in depth, and big data and big compute designs, which are summarised only. **Verify:** NetArchTest or ArchUnitNET API details and all book and blog links.

---
**Previous:** [Application architecture and boundaries](02-Application-Architecture-and-Boundaries.md) · **Next:** [Domain-driven design and event storming](04-Domain-Driven-Design-and-Event-Storming.md) · [Learning path](../LEARNING-PATH.md)
