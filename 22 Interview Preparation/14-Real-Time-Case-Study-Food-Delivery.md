# Real-time case study: food delivery app

**Step 186 of 194** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 3 h


> Information reflects December 2026. A practice design for a food delivery app, with 5 real-time challenges. Written for practice; not collected from real interviews, and not a description of how any real company builds its system.

## 1. Title and learning goals
- Design a food delivery app from requirements to patterns.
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

![Animated diagram: Real-time case study: food delivery app](../images/22-14-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[Customer] --> G[Gateway] --> O[Order workflow] --> R[Restaurant]
    O --> D[Dispatch] --> Ri[Rider app] --> S[Location stream] --> T[Live tracking] --> U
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

- Find restaurants, order, pay, assign a rider and track the delivery live.
- Quality goals: dinner-time peaks, clear order status, no lost orders.

### Questions to ask first

- How long may a restaurant take to accept?
- How fresh must the rider's position be?
- Who pays when an order is cancelled at each stage?

### Which pattern, and when not

| Part | Choice | Why | Not needed when |
|---|---|---|---|
| Order lifecycle | Orchestrated workflow with a state machine | Long running, with timeouts and people | Instant, single-step operations |
| Rider locations | Stream ingestion, latest position in memory store | High volume, old points matter less | A handful of riders |
| Live tracking | Pub/sub push to subscribed clients | One direction, many viewers | Updates every few minutes are fine |
| Restaurant search | Read model with geospatial index | Location and filters | One small city with few restaurants |

**Design patterns in the code:** State machine for the order, strategy for rider assignment and delivery fee, observer for notifications, adapter for maps and payment providers.

### Real-time challenges

### Scenario 1: The restaurant does not respond

**Situation.** A paid order sits unaccepted for ten minutes.

**Question.** What should the system do?

<details><summary>What a strong answer covers</summary>

- Timer in the workflow: remind, then call or reassign, then cancel.
- Refund or release the payment authorisation automatically.
- Tell the customer what is happening.

**Follow-up:** Where does the timer live?<br>**Answer:** In a durable workflow or scheduled message, not in process memory.

**Weak answer:** A nightly job finds stuck orders.

</details>

### Scenario 2: Two riders get the same order

**Situation.** Two dispatch workers assign at once.

**Question.** Prevent it.

<details><summary>What a strong answer covers</summary>

- Conditional update: assign only if unassigned and version matches.
- The loser picks another order.
- Offers expire if the rider does not answer.

**Follow-up:** Would a distributed lock help?<br>**Answer:** It can, but the data store's condition is still needed because locks can expire.

**Weak answer:** Checks first, then assigns.

</details>

### Scenario 3: Friday dinner peak

**Situation.** Orders rise sharply between 7 and 9 pm and tracking lags.

**Question.** What scales and how?

<details><summary>What a strong answer covers</summary>

- Separate tracking traffic from order traffic.
- Scale consumers on queue lag; pre-scale before known peaks.
- Under stress send positions less often, but never drop orders.

**Follow-up:** What do you shed first?<br>**Answer:** Non-essential features such as recommendations and fine-grained tracking.

**Weak answer:** Scales the whole system as one.

</details>

### Scenario 4: The arrival time is always wrong

**Situation.** Customers see 25 minutes and wait 50.

**Question.** How do you improve the estimate?

<details><summary>What a strong answer covers</summary>

- Break it into preparation, assignment, travel to shop and travel to customer.
- Measure the error of each part and improve the worst.
- Show a range and update it on real events.

**Follow-up:** Do you need machine learning first?<br>**Answer:** No. Start with history by restaurant and hour, then compare a model against it.

**Weak answer:** Adds ten minutes to all estimates.

</details>

### Scenario 5: The rider goes offline

**Situation.** A rider's phone loses signal in a basement.

**Question.** What do the app and server do?

<details><summary>What a strong answer covers</summary>

- The app stores events with timestamps and sends them on reconnect.
- The server accepts repeats and late events safely.
- The customer sees 'last seen' and not a frozen exact position.

**Follow-up:** Could 'delivered' arrive before 'picked up'?<br>**Answer:** Yes; order by event sequence and reject impossible transitions or hold them.

**Weak answer:** Assumes a constant connection.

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
- [Architectural styles](../05%20System%20Design%20Concepts/21-Architectural-Styles.md)
- [Architectural patterns](../05%20System%20Design%20Concepts/22-Architectural-Patterns.md)
- [Design patterns and principles](../05%20System%20Design%20Concepts/23-Design-Patterns-and-Principles.md)

## 18. Gaps identified and filled
**Also covered:** Scenario practice for design choices and real-time challenges.

---
**Previous:** [Real-time case study: e-commerce platform](13-Real-Time-Case-Study-E-Commerce.md) · **Next:** [Real-time case study: cab booking service](15-Real-Time-Case-Study-Cab-Booking.md) · [Learning path](../LEARNING-PATH.md)
