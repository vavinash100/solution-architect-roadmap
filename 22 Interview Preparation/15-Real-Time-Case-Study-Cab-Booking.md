# Real-time case study: cab booking service

**Step 187 of 194** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 3 h


> Information reflects December 2026. A practice design for a cab booking service, with 5 real-time challenges. Written for practice; not collected from real interviews, and not a description of how any real company builds its system.

## 1. Title and learning goals
- Design a cab booking service from requirements to patterns.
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

![Animated diagram: Real-time case study: cab booking service](../images/22-15-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Ri[Rider] --> G[Gateway] --> M[Matching] --> Dr[Driver]
    Dr --> S[Location stream] --> I[Geo index] --> M
    M --> T[Trip service] --> P[Payment]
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

- Rider requests a trip, sees price and time, is matched with a nearby driver, tracks and pays.
- Quality goals: matching in seconds, one driver per trip, correct fare, works on poor networks.

### Questions to ask first

- How often do drivers report location?
- Is the price fixed at booking or at the end?
- One city or many countries?

### Which pattern, and when not

| Part | Choice | Why | Not needed when |
|---|---|---|---|
| Location tracking | Event stream plus geospatial index held in memory | Very frequent writes, short-lived value | Positions rarely change |
| Matching | Partitioned by area, one owner per area cell | Low latency, less contention | One small town |
| Trip | State machine with events | Clear rules and audit | No multi-step lifecycle |
| Deployment | Regional cells, each serving its cities | A failure stays local, data residency | Single market |

**Design patterns in the code:** Strategy for matching and pricing, state machine for the trip, observer for trip events, adapter for maps and payments.

### Real-time challenges

### Scenario 1: Find drivers within two kilometres

**Situation.** Hundreds of thousands of drivers send positions every few seconds.

**Question.** How do you store and query this?

<details><summary>What a strong answer covers</summary>

- Index positions by cell (for example geohash or H3).
- Search the rider's cell and neighbours, then filter by real distance or travel time.
- Keep only the latest position hot; send history to cheap storage.

**Follow-up:** A driver is on a cell border. Missed?<br>**Answer:** Not if neighbouring cells are searched.

**Weak answer:** Writes every position to a relational table and scans it.

</details>

### Scenario 2: One driver, two riders

**Situation.** Two matching requests choose the same driver.

**Question.** Design the assignment.

<details><summary>What a strong answer covers</summary>

- Atomic change of the driver from available to offered, with an expiry.
- The second request fails the condition and picks another.
- Release on decline or timeout.

**Follow-up:** The driver accepts after the offer expired?<br>**Answer:** Reject it and tell the app; the trip may already belong to someone else.

**Weak answer:** Uses a read followed by a write.

</details>

### Scenario 3: Price changes between screen and booking

**Situation.** The rider saw one price and was charged another during a demand spike.

**Question.** Fix it.

<details><summary>What a strong answer covers</summary>

- Issue a quote with an ID and expiry; booking refers to it.
- Compute surge per area from a stream, smoothed and capped by policy.
- Log the inputs so a fare can be explained.

**Follow-up:** The route changes mid-trip?<br>**Answer:** Apply a stated fare rule and show the reason on the receipt.

**Weak answer:** Recalculates silently at payment.

</details>

### Scenario 4: Airport queue at midnight

**Situation.** A flight lands and hundreds request at once in one cell.

**Question.** What breaks and how do you handle it?

<details><summary>What a strong answer covers</summary>

- The busy area is a hot partition.
- Split the cell into finer ones or a dedicated queue with fair ordering.
- Show realistic waiting time and avoid repeated retries.

**Follow-up:** How do you avoid retry storms?<br>**Answer:** Server-held request status, push updates, back-off with jitter.

**Weak answer:** Adds servers without changing the partition.

</details>

### Scenario 5: A region fails mid-trip

**Situation.** The serving region goes down with trips in progress.

**Question.** What must still work?

<details><summary>What a strong answer covers</summary>

- The trip continues: the driver app keeps trip data and buffers events.
- Fail over state for active trips; reconcile fares afterwards.
- Emergency and contact features need the most care.

**Follow-up:** Which data may you lose?<br>**Answer:** Old location points; not the trip record or payment state.

**Weak answer:** Assumes apps cannot work offline.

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
**Previous:** [Real-time case study: food delivery app](14-Real-Time-Case-Study-Food-Delivery.md) · **Next:** [Real-time case study: photo sharing app (Instagram style)](16-Real-Time-Case-Study-Photo-Sharing.md) · [Learning path](../LEARNING-PATH.md)
