# 03 Integration architecture patterns (iPaaS, ESB, API-led, B2B)

**Step 111 of 204** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 4 h


> Information reflects December 2026. Azure first; verify product names and features, which change often.

## 1. Title and learning goals
- Choose integration styles: API, messaging, file, ETL, events.
- Apply enterprise integration patterns.
- Pick Azure integration services (Logic Apps, Service Bus, APIM, Data Factory).

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[API Design README](../TOPICS.md#api-design); [events](../06%20Integration%20and%20Microservices/09-Event-Driven-Communication.md).

## 4. Why
Enterprises run dozens of systems (ERP, CRM, legacy, SaaS). Integration is often the largest part of a solution and the main cause of delays.

## 5. What it is
**Plain language.** Making separate systems exchange data and trigger each other reliably.
**Technical definition.** Styles: synchronous API, asynchronous messaging, event notification, batch file/ETL, data replication. Patterns: *content-based router*, *splitter/aggregator*, *message translator*, *canonical data model*, *claim check*, *anti-corruption layer*, *strangler fig*, *saga* ([Data ownership, saga and CQRS](../06%20Integration%20and%20Microservices/10-Data-Ownership-Saga-and-CQRS.md)).

**Analogy.** Ways to reach a colleague: a phone call (**API**: an answer now, but both must be free), a letter in the box (**message**: read later, not lost), a notice on the board (**event**: whoever is interested reads it), and a moving van (**batch file**: a lot at once, once a day).

## 6. How it works
![Animated diagram: 6. How it works](../images/08-03-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    ERP[(ERP)] --> Adp1[Adapter] --> Bus[Service Bus topics]
    Bus --> Orch[Logic App / workflow: route, transform, enrich]
    Orch --> CRM[(CRM SaaS)]
    Orch --> API[APIM facade over legacy]
    Orch --> DLQ[Dead-letter + alerts]
    Partners[B2B partners EDI/AS2] --> Orch
```

</details>
1. Identify systems, data owners, volumes, protocols, latency needs.
2. Choose style per interaction (events for notifications, APIs for queries, batch for bulk).
3. Define message contracts and versioning; avoid point-to-point sprawl.
4. Add reliability: retries, idempotency, dead-letter queues, monitoring.
5. Secure and govern: managed identities, API policies, catalogue.

### Walk through it: one new order, four systems
An order must reach the warehouse, the accounting system, the customer system and the newsletter.

| Receiver | Needs | Style |
|---|---|---|
| Warehouse | Quickly, and never lost | Message in a queue |
| Accounting | Once a day, complete | File at night |
| Customer system | Soon | Subscribes to the event "order placed" |
| Newsletter | It does not matter much | Subscribes to the same event |

The order service sends **one** event. It does not know who listens. When a fifth system comes, nothing changes in the order service.

**Compare the old way:** the order service calls all four, one after the other. If accounting is down, nobody can order.

**When systems speak differently.** The old warehouse calls a customer `KUNNR`, with ten digits. Put a small **translator** (an anti-corruption layer) in between, so that this strange word does not spread through your own code.

**How many connections?** Ten systems that all talk to each other directly can need 45 connections. With a shared broker it is ten.

## 7. Need and when to use it
Use iPaaS/workflows for SaaS and business-process integration; messaging for decoupling; APIs for real-time queries. **Avoid** a heavyweight central bus for trivial integrations, and database-level integration across systems.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Workflow/iPaaS | Logic Apps, Power Automate | Step Functions, AppFlow, EventBridge Pipes | Workflows, Application Integration | MuleSoft, Boomi, Camel |
| Messaging | Service Bus, Event Grid | SQS, SNS, EventBridge | Pub/Sub | RabbitMQ, Kafka |
| API facade | API Management | API Gateway | Apigee | Kong |
| ETL | Data Factory | Glue | Dataflow, Data Fusion | Airflow, Talend |
| B2B/EDI | Logic Apps Standard B2B (verify) | B2B Data Interchange (verify) | partner solutions | Boomi, IBM Sterling |

Azure integration services suit Microsoft/SaaS estates; MuleSoft/Boomi when already standardised; keep contracts portable (OpenAPI, AsyncAPI, CloudEvents).

## 9. How to use it (hands-on, Azure first)
1. Create a Service Bus namespace with topic `orders` and subscription `crm`.
2. Logic App (Standard): trigger on the subscription, transform JSON, call CRM API with managed identity.
3. Configure retry and dead-letter handling; alert on dead-letter count.
4. Put the legacy SOAP service behind APIM with a REST facade and policy for rate limiting.
5. Document contracts (OpenAPI/AsyncAPI) in API Center.

## 10. Architecture patterns and a reference scenario
Legacy modernisation with anti-corruption layer:
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-03-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    NewSvc[New services] --> ACL[Anti-corruption layer] --> Legacy[(Legacy ERP)]
    Legacy -->|CDC events| Bus[Event bus] --> NewSvc
```

</details>

### Worked failure walkthrough: the orders that disappeared
1. **What happened.** The warehouse complained about 23 missing orders. The shop's system said that all of them had been sent.
2. **Look in the dead-letter queue.** All 23 are there, since Thursday.
3. **Why.** On Thursday the shop began to allow notes with emoji. The warehouse system refused them. After ten attempts the broker moved the messages aside, as designed. **Nobody was watching that queue.**
4. **Contain.** Pack these 23 orders by hand.
5. **Fix.** Remove characters that the warehouse cannot read, in the translator. Then send the 23 again. This is safe only because the warehouse ignores an order number that it already knows.
6. **Prevent.** An alert for the **first** message in every dead-letter queue, an owner for each queue, and a tested way to send messages again.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | At-least-once delivery with idempotent handlers; DLQs. |
| Security | Identity per integration, no shared secrets. |
| Cost Optimization | Per-execution pricing and throughput units (check pricing). |
| Operational Excellence | Run history, correlation IDs, runbooks. |
| Performance Efficiency | Batching, async for slow systems. |

## 12. Security, governance and cost
Least-privilege identities per connector; validate inbound payloads; encrypt B2B messages; audit trails for regulated flows.

## 13. Common pitfalls and anti-patterns
- Point-to-point spaghetti.
- Chatty synchronous chains.
- No idempotency/retry design.
- Canonical model so heavy it blocks change.

## 14. Solution Architect decision lens
**Trade-offs:** loose coupling vs traceability; central platform vs team autonomy. **Stakeholder questions:** Which system is the source of truth? What happens when a target is down? **Checklist:** [ ] style per flow [ ] contracts [ ] retries/DLQ [ ] monitoring [ ] ownership.

## 15. Glossary
- **iPaaS:** a cloud service that connects applications.
- **ESB:** enterprise service bus: an older central integration system.
- **EIP:** Enterprise Integration Patterns: a well-known set of messaging patterns.
- **Canonical model:** one shared format between many systems.
- **Claim check:** store the large content elsewhere, and send only a reference.
- **Dead-letter queue:** the place for messages that could not be handled.
- **Anti-corruption layer:** a translator that keeps another system's model out of yours.
- **EDI:** electronic business documents in a fixed format.
- **AS2:** a protocol for sending those documents safely.
- **CloudEvents:** a standard format for describing events.

## 16. Self-check questions and an exercise
1. Events vs APIs for integration?
2. What is a dead-letter queue?
3. Why an anti-corruption layer?

**Exercise.** Design order-to-cash integration among web shop, ERP and CRM.

**Answers.** 1) Events for notifications/decoupling, APIs for on-demand queries. 2) Holds messages that repeatedly fail for inspection. 3) Protects new models from legacy semantics. Exercise: order event → ERP create order (idempotent) → shipment events → invoice → CRM update; DLQs and reconciliation job.

## 17. Further reading
- 'Enterprise Integration Patterns' (Hohpe, Woolf)
- Azure Architecture Center: integration (verify)

- [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/) by Hohpe and Woolf (verify) and [Integration architecture design](https://learn.microsoft.com/azure/architecture/integration/integration-start-here) (Azure Architecture Center, verify).

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Streaming and real-time data architecture](02-Streaming-and-Real-Time-Data-Architecture.md) · **Next:** [Serverless and event-driven architecture on Azure](04-Serverless-and-Event-Driven-Architecture-on-Azure.md) · [Learning path](../LEARNING-PATH.md)
