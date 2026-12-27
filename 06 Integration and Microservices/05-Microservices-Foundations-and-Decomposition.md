# 05 Microservices foundations and decomposition

**Step 79 of 204** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 2 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Define a microservice and judge whether you need one.
- Decompose by business capability and data ownership.
- Migrate gradually with the strangler pattern.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Application architecture](../03%20System%20Design/02-Application-Architecture-and-Boundaries.md).

## 4. Why
Microservices let independent teams ship independently, but add network failure, data consistency and operations cost. Teams that adopt them without a reason end up with a "distributed monolith".

## 5. What it is
**Plain language.** An application built as small services, each owning one business capability and its data.
**Analogy.** A food court of independent stalls rather than one big kitchen.
**Technical definition.** Independently deployable services communicating over the network through contracts (HTTP/gRPC/events), each with its own data store, organised around business capabilities (bounded contexts).

## 6. How it works
1. Map business capabilities (Catalogue, Orders, Payments, Notifications).
2. Assign data ownership: one writer per dataset.
3. Choose communication: synchronous for queries needing an immediate answer; asynchronous events for reactions.
4. Add platform pieces: gateway, discovery, mesh, observability, CI/CD per service.
5. Migrate with the **strangler fig**: route one capability at a time to the new service through a façade.

![Animated diagram: 6. How it works](../images/06-05-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Client] --> F[Façade / gateway]
    F -->|new route| N[New Orders service]
    F -->|old routes| M[(Legacy monolith)]
    N --> D1[(Orders DB)]
    M --> D2[(Legacy DB)]
```

</details>
*Traffic moves capability by capability; the monolith shrinks.*

### Walk through it: does the shop need microservices?
The shop is one application, a *monolith*, with twelve developers. Someone suggests microservices. Ask what hurts **today**:

| Pain | Do microservices help? | Try this first |
|---|---|---|
| "The code is a mess" | No. It becomes a mess with a network in between | Clear modules inside the monolith |
| "The website is slow" | Rarely | Measure. Often it is a missing index |
| "Three teams wait for each other to release" | **Yes** | Split along the teams |
| "Image processing needs ten times more power at night" | **Yes**, for that one part | Move only image processing out |
| "Everyone else does it" | No | Nothing |

**Then split one piece, not everything.** Notifications is a good first one. It has its own data, few others depend on it, and if it is down for ten minutes, the shop still sells.

**Where to cut?** Follow the business, not the technology. A "database service" and a "user interface service" must change together for every feature. "Orders" and "Payments" can live their own lives. A simple test: **can one team change, test and release this service on a Tuesday without calling anyone?** If not, the cut is in the wrong place.

## 7. Need and when to use it
**Use** with several teams, different scaling/release needs and mature DevOps. **Avoid** for small teams, unclear domains or without CI/CD and monitoring.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Run services | Container Apps, AKS | ECS, EKS | Cloud Run, GKE | Kubernetes |
| Façade / gateway | API Management, Front Door | API Gateway | API Gateway, Apigee | Kong, YARP |
| Service runtime toolkit | Dapr on Container Apps/AKS | Dapr | Dapr | Dapr, Spring Cloud |
| Alternatives to microservices | Modular monolith, serverless functions | same | same | same |

## 9. How to use it (hands-on, Azure first)
1. Pick one capability (Notifications). Create a repo, Dockerfile and pipeline for it.
2. Deploy to Container Apps (see step 25).
3. Put APIM in front and route `/notifications/*` to it.
4. Move its data into its own database; migrate with expand/contract.
5. Add health endpoints `/healthz` and `/readyz`, OpenTelemetry.
- AWS: ECS + API Gateway. GCP: Cloud Run + API Gateway.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-05-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    GW[API Management] --> Cat[Catalogue] & Ord[Orders] & Pay[Payments]
    Ord -->|events| SB{{Service Bus}} --> Not[Notifications]
    Cat --> D1[(DB)]
    Ord --> D2[(DB)]
    Pay --> D3[(DB)]
```

</details>
*Each service has its own database; events connect them.*

### Worked failure walkthrough: the distributed monolith
1. **What happened.** A company split its application into 14 services in one year. All of them still used the same database.
2. **Signal.** Someone renamed a column for the orders service, and invoices, reports and the warehouse stopped. Every release needed all teams in one room.
3. **It was slower, too.** One page called service A, which called B, C and D, one after the other. If each works 99.9 percent of the time, a chain of ten works only about 99 percent of the time.
4. **Repair.** Stop splitting. Merge the services that always change together. Give each remaining one its own tables, and let others ask through its API or listen to its events.
5. **Prevent.** One rule in the design review: **nobody reads another service's tables.** Check it automatically with separate database accounts.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Fault isolation, but more failure points. |
| Security | More boundaries to authenticate. |
| Cost | More baseline infrastructure per service. |
| Operations | Needs platform engineering, tracing, pipelines. |
| Performance | Network hops add latency. |

## 12. Security, governance and cost
Managed identity per service; network policies; API standards and a service catalogue. Cost: replicas, platform tooling, observability volume. Check current pricing.

## 13. Common pitfalls and anti-patterns
- Distributed monolith; shared database.
- Too many tiny services (nano-services).
- Missing observability and CI/CD.
- Synchronous call chains across many services.

## 14. Solution Architect decision lens
**Trade-offs:** team autonomy vs operational burden. **Ask:** How many teams? Release independence needed? Platform maturity? **Checklist:** [ ] reason documented; [ ] ownership map; [ ] platform ready; [ ] migration path.

## 15. Glossary
- **Microservice:** a small service that one team can release by itself.
- **Bounded context:** the area in which a word has exactly one meaning.
- **Strangler fig:** replacing an old system piece by piece until nothing is left of it.
- **Distributed monolith:** many services that must still be released together.
- **Contract:** the agreed form of an interface.
- **Service catalogue:** the list of all services and their owners.

## 16. Self-check questions and an exercise
1. Name two reasons to split a service.
2. What is the strangler pattern?
3. Why avoid a shared database?
**Exercise.** Choose the first service to extract from an e-commerce monolith.
**Answers.** 1) Independent scaling; independent release/ownership. 2) Gradually route functionality to new services behind a façade. 3) Hidden coupling and conflicting changes. Exercise: Notifications or Search (low coupling).

## 17. Further reading
- Microsoft Learn: Microservices architecture style, Azure Architecture Center (verify).
- Sam Newman, *Building Microservices* (book).
- Martin Fowler: Strangler Fig Application (verify).

- [Microservices architecture style](https://learn.microsoft.com/azure/architecture/guide/architecture-styles/microservices) (Azure Architecture Center, verify).
- [MonolithFirst](https://martinfowler.com/bliki/MonolithFirst.html) by Martin Fowler (verify).

## 18. Gaps identified and filled
**Also covered:** Overview, decomposition, strangler pattern, platform prerequisites.

**See also:** [Architectural styles](../03%20System%20Design/03-Architectural-Styles.md) for where microservices sit among the other styles, and [Architectural patterns](../03%20System%20Design/15-Architectural-Patterns.md) for Strangler Fig and Anti-Corruption Layer.

---
**Previous:** [Azure Logic Apps: workflows, connectors, hosting and error handling](04-Azure-Logic-Apps-Deep-Dive.md) · **Next:** [API Gateway](06-API-Gateway.md) · [Learning path](../LEARNING-PATH.md)
