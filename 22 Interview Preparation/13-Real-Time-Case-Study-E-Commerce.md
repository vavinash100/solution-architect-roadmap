# Real-time case study: e-commerce platform

**Step 195 of 204** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 3 h


> Information reflects December 2026. A practice design for an online shop, with 5 real-time challenges. Written for practice; not collected from real interviews, and not a description of how any real company builds its system.

## 1. Title and learning goals
- Design an online shop from requirements to patterns.
- Handle 5 real-time problems.

## 2. Level path
- **Novice:** read the diagram and situations. **Practitioner:** answer aloud first. **Architect:** change a constraint and answer again.

## 3. Prerequisites
[Idempotency and retries](../05%20System%20Design%20Concepts/14-Idempotency-and-Retries.md); [Workflows, sagas and outbox](../05%20System%20Design%20Concepts/15-Workflows-Sagas-and-Outbox.md).

## 4. Why
Interviewers give a familiar product and watch how you find the hard parts and choose a design.

## 5. What it is
**Plain language.** Problems a real system meets, with ways to reason about each one.
**Technical definition.** Requirements, pattern choices with conditions, and failure-based questions.

## 6. How it works
Follow the numbered arrows in the diagram, then read the pattern table and challenges.

![Animated diagram: Real-time case study: e-commerce platform](../images/22-13-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[Shopper] --> E[Edge and gateway] --> C[Catalog and search]
    E --> O[Checkout saga]
    O --> I[Inventory]
    O --> P[Payment]
    O --> B[Event bus] --> F[Fulfilment and email]
```

</details>

## 7. Need and when to use it
Use a pattern only when you can name the problem it solves here. Each choice below also says when not to use it.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Event streaming | Event Hubs | Kinesis, MSK | Pub/Sub | Kafka |
| Commands and queues | Service Bus | SQS, SNS | Pub/Sub, Cloud Tasks | RabbitMQ |
| Live push | Web PubSub, SignalR Service | API Gateway WebSockets, AppSync | Self-hosted on Cloud Run or GKE | Socket servers |
| Fast in-memory data | Azure Managed Redis | ElastiCache | Memorystore | Redis |
| Flexible scale store | Cosmos DB | DynamoDB | Firestore, Bigtable | Cassandra |

## 9. How to use it (hands-on, Azure first)
1. Draw the design from memory, then compare.
2. Build the riskiest part as a small lab and force the failure.
3. Delete the lab resources afterwards.

## 10. Architecture patterns and a reference scenario
### Requirements

- Browse and search products, keep a cart, pay and track the order.
- Quality goals: fast pages, never charge twice, do not oversell, survive sale peaks.

### Questions to ask first

- How spiky is traffic during a sale?
- May stock shown on the page be slightly stale?
- Which markets, currencies and payment providers?

### Which pattern, and when not

| Part | Choice | Why | Not needed when |
|---|---|---|---|
| Whole system | Start modular; split catalog, cart, order, payment, inventory when teams and load need it | Independent scaling and release | Small team, early product |
| Catalog and search | CQRS: write store plus search index | Reads differ from writes | Small catalog |
| Checkout | Orchestrated saga with compensations | Payment, stock and order span services | One database can do it in one transaction |
| Order events | Publish/subscribe with outbox | Many consumers, no lost events | A single consumer and no growth |

**Design patterns in the code:** Strategy for payment providers, state machine for order status, adapter for couriers, decorator for caching.

### Real-time challenges

### Scenario 1: Flash sale oversells

**Situation.** 1,000 units, 50,000 buyers at noon.

**Question.** How do you sell exactly what you have?

<details><summary>What a strong answer covers</summary>

- Admit buyers at a controlled rate.
- Reserve with an atomic conditional decrement and an expiry.
- Return expired reservations to stock.

**Follow-up:** Redis or database for the counter?<br>**Answer:** A fast counter can gate entry; the durable store stays the record, with reconciliation.

**Weak answer:** Reads stock, then writes it back.

</details>

### Scenario 2: Payment webhooks arrive twice and out of order

**Situation.** The provider says 'captured' before 'authorised', and repeats it.

**Question.** How do you handle it?

<details><summary>What a strong answer covers</summary>

- Verify the signature, store the event ID and ignore repeats.
- Apply only valid state transitions; fetch current status when unsure.
- Acknowledge quickly and process from a queue.

**Follow-up:** The webhook never arrives. Then?<br>**Answer:** A scheduled reconciliation asks the provider about pending payments.

**Weak answer:** Trusts the browser redirect.

</details>

### Scenario 3: Search shows a sold-out item

**Situation.** The index lags behind inventory.

**Question.** Is this a bug?

<details><summary>What a strong answer covers</summary>

- Some delay is normal with a separate read model.
- Check stock again at cart and checkout.
- Push availability changes to the index with priority.

**Follow-up:** How stale is acceptable?<br>**Answer:** Agree a target with the business and measure it.

**Weak answer:** Queries the order database for every search.

</details>

### Scenario 4: Cart disappears

**Situation.** Users lose carts when an app instance restarts.

**Question.** Why, and what is the fix?

<details><summary>What a strong answer covers</summary>

- The cart lived in process memory.
- Store it externally with an expiry; merge guest and signed-in carts.
- Keep the app stateless.

**Follow-up:** Is sticky routing enough?<br>**Answer:** No. It does not survive restarts or scale-in.

**Weak answer:** Adds bigger instances.

</details>

### Scenario 5: Recommendations slow the product page

**Situation.** Page time jumps when the recommendation service struggles.

**Question.** Design the page call.

<details><summary>What a strong answer covers</summary>

- Load essential data first; recommendations asynchronously.
- Short timeout, circuit breaker and a cached fallback.

**Follow-up:** What is essential?<br>**Answer:** Price, stock and the buy button.

**Weak answer:** Waits for every service.

</details>

## 11. Well-Architected view
| Pillar | What to mention |
|---|---|
| Reliability | Retries, idempotency and what the user sees during failure. |
| Security | Authorisation per record, protected payment and personal data. |
| Cost Optimization | The busiest path and biggest storage or transfer cost (check current pricing). |
| Operational Excellence | Business measures as well as errors and latency. |
| Performance Efficiency | The first hot spot and how you partition it. |

## 12. Security, governance and cost
Use made-up data in labs. Keep secrets out of code and documents.

## 13. Common pitfalls and anti-patterns
- Choosing microservices or a broker before naming the requirement.
- Ignoring duplicates, late messages and hot keys.
- Promising exactly-once delivery instead of idempotent handling.

## 14. Solution Architect decision lens
State the constraint, two options, your choice, what you give up and the signal that would make you change it.

## 15. Glossary
- **Idempotent:** safe to repeat. **Saga:** steps with compensations. **CQRS:** separate write and read models. **Fan-out:** one event copied to many receivers.

## 16. Self-check questions and an exercise
1. Which choice here would you reverse for a team of three?
2. Which failure is the most costly to the business?

**Exercise.** Multiply the busiest load by ten. Which part fails first and what do you change?

**Answers.** 1) Usually the split into many services: a modular monolith keeps the boundaries with less to operate. 2) State it with money or trust lost, then point to the scenario that covers it.

## 17. Further reading
- [Architectural styles](../05%20System%20Design%20Concepts/22-Architectural-Styles.md)
- [Architectural patterns](../05%20System%20Design%20Concepts/23-Architectural-Patterns.md)
- [Design patterns and principles](../05%20System%20Design%20Concepts/24-Design-Patterns-and-Principles.md)

## 18. Gaps identified and filled
**Also covered:** Scenario practice for design choices and real-time challenges.

---
**Previous:** [Scenario questions: SOLID, design patterns and architectural patterns](12-Scenarios-SOLID-Design-and-Architecture-Patterns.md) · **Next:** [Real-time case study: food delivery app](14-Real-Time-Case-Study-Food-Delivery.md) · [Learning path](../LEARNING-PATH.md)
