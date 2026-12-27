# Scenario questions: system design, APIs and microservices

**Step 188 of 204** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 3 h


> Information reflects December 2026. All 10 scenarios are realistic practice situations written for this roadmap. They are not collected from any company's interviews. Answers list what to cover; they are not the only correct answer.

## 1. Title and learning goals
- Answer 10 situation-based questions on system design, API design and microservices.
- Ask about constraints before proposing a design.
- Give a recommendation, its trade-off and how it can fail.

## 2. Level path
- **Novice:** read each situation, then open the answer. **Practitioner:** answer aloud first. **Architect:** add cost, operations and an alternative.

## 3. Prerequisites
The study document linked under each scenario.

## 4. Why
Definition questions test memory. Scenario questions test judgement: what you ask, what you do first and what you give up.

## 5. What it is
**Plain language.** A short story about a system with a problem or a goal, followed by the question an interviewer would ask.
**Technical definition.** Situation, question, expected points, follow-up, a sign of a weak answer and a study link.

## 6. How it works
1. Read the situation and restate it in your own words.
2. Ask about users, scale, limits and what must not happen.
3. Offer two options and recommend one.
4. Say what it costs and how it fails.
5. Invite the follow-up.

![Animated diagram: answering a scenario question](../images/12-04-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    S[Read the situation] --> C[Ask about constraints] --> O[Offer options] --> R[Recommend and give the trade-off] --> F[Say how it can fail]
    F -.follow-up.-> C
```

</details>

## 7. Need and when to use it
Use after studying the linked topics, and again a week later. Do not memorise the bullets.

## 8. Alternatives comparison
When a scenario uses Azure names, be ready with these equivalents.

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Managed web apps | App Service, Container Apps | Elastic Beanstalk, ECS on Fargate | Cloud Run | Docker on a VM |
| Messaging | Service Bus, Event Hubs, Event Grid | SQS, SNS, Kinesis, EventBridge | Pub/Sub, Eventarc | RabbitMQ, Kafka |
| API gateway | API Management | API Gateway | Apigee, API Gateway | Kong |
| Identity | Microsoft Entra ID | IAM, Cognito | Cloud IAM, Identity Platform | Keycloak |

## 9. How to use it (hands-on, Azure first)
1. Set a timer for five minutes per scenario.
2. Draw the design before speaking about products.
3. Build a small lab for one scenario you struggled with and break it on purpose. Delete the resources afterwards.

## 10. Architecture patterns and a reference scenario
### Scenario 1: Charged twice

**Situation.** Customers report two charges for one order after the checkout button spins for a long time.

**Question.** Explain the likely cause and the fix.

<details><summary>What a strong answer covers</summary>

- The client or a middle layer retried after a timeout, while the first request had succeeded.
- Require an idempotency key per checkout; store key and result, and return the stored result on repeats.
- Enforce uniqueness in the database, not only in memory.
- Reconcile with the payment provider and refund existing duplicates.

**Follow-up:** Two identical requests arrive at the same instant. Now what?<br>**Answer:** A unique constraint lets one win; the other reads the in-progress or finished record.

**Weak answer:** Disables the button in the UI and stops there.

**Study:** [System Design Concepts: Idempotency and Retries](../03%20System%20Design/12-Idempotency-and-Retries.md)

</details>

### Scenario 2: The last concert ticket

**Situation.** Ten thousand people try to buy the last hundred seats in the same minute.

**Question.** How do you avoid overselling and keep the site up?

<details><summary>What a strong answer covers</summary>

- Queue or waiting room at the edge to control the rate.
- Reserve seats with an atomic conditional update and an expiry, then take payment.
- Release expired holds; make payment confirmation idempotent.
- Serve availability from a cache that may be slightly stale, but decide the sale in one consistent store.

**Follow-up:** Payment succeeds after the hold expired. What then?<br>**Answer:** A defined compensation: re-check availability, otherwise refund automatically and tell the user.

**Weak answer:** Relies on a read followed by a separate write.

**Study:** [System Design Concepts: Ticketing Capstone](../03%20System%20Design/21-Ticketing-Capstone.md)

</details>

### Scenario 3: One slow service takes down all

**Situation.** A recommendation service slowed to 30 seconds and the whole shop stopped responding.

**Question.** Why, and what do you change?

<details><summary>What a strong answer covers</summary>

- Callers waited, threads and connections ran out, and the failure spread upstream.
- Short timeouts, limited retries with back-off and jitter, circuit breaker and bulkheads.
- A fallback: show the page without recommendations.
- Alert on dependency latency and test this failure on purpose.

**Follow-up:** Retries made it worse. Why?<br>**Answer:** Each layer retried, multiplying load on a struggling service. Retry at one layer with a budget.

**Weak answer:** Only scales out the slow service.

**Study:** [Microservices: Circuit Breaker and Bulkheads](../06%20Integration%20and%20Microservices/08-Circuit-Breaker-and-Bulkheads.md)

</details>

### Scenario 4: Order saved, event lost

**Situation.** The order service writes to its database, then publishes an event. Sometimes shipping never hears about an order.

**Question.** Fix it properly.

<details><summary>What a strong answer covers</summary>

- The two writes are not atomic; a crash between them loses the event.
- Transactional outbox: write the order and the event record in one transaction.
- A relay publishes outbox records and marks them sent; duplicates are possible.
- Consumers deduplicate by event ID.

**Follow-up:** Why not a distributed transaction?<br>**Answer:** It couples the services and many brokers and databases do not support it well.

**Weak answer:** Wraps the publish in try and catch.

**Study:** [System Design Concepts: Workflows Sagas and Outbox](../03%20System%20Design/13-Workflows-Sagas-and-Outbox.md)

</details>

### Scenario 5: Booking across three services

**Situation.** A travel booking reserves a flight, a hotel and a car. The car step fails after the other two succeeded.

**Question.** Design the recovery.

<details><summary>What a strong answer covers</summary>

- Saga with a compensating action per step, orchestrated so state is visible.
- Compensations must be idempotent and retried; some steps cannot be undone, so order them last.
- Persist saga state so a restart continues.
- A manual queue for compensations that keep failing.

**Follow-up:** The hotel cancellation also fails. What does the user see?<br>**Answer:** An honest pending status, with automatic retries and a support case if it does not clear.

**Weak answer:** Assumes a rollback exists across services.

**Study:** [Microservices: Data Ownership Saga and CQRS](../06%20Integration%20and%20Microservices/10-Data-Ownership-Saga-and-CQRS.md)

</details>

### Scenario 6: Split the monolith?

**Situation.** A ten-year-old monolith is slow to release. A director wants 30 microservices by year end.

**Question.** What do you recommend?

<details><summary>What a strong answer covers</summary>

- Ask what hurts: release coupling, scaling, team ownership or code quality.
- Start with a modular monolith and clear boundaries.
- Extract one high-value, loosely coupled capability using a strangler approach.
- Require pipelines, observability and on-call before adding more services.

**Follow-up:** Two new services call each other on every request. What does that tell you?<br>**Answer:** The boundary is wrong; they probably belong together.

**Weak answer:** Splits by technical layer.

**Study:** [Microservices: Microservices Foundations and Decomposition](../06%20Integration%20and%20Microservices/05-Microservices-Foundations-and-Decomposition.md)

</details>

### Scenario 7: Page 4,000 times out

**Situation.** A list endpoint is fast on page 1 and times out on deep pages.

**Question.** Why, and what API change do you make?

<details><summary>What a strong answer covers</summary>

- Offset paging reads and discards all earlier rows.
- Cursor or keyset paging on an indexed, stable sort key.
- Cap page size and offer filters or an export job for bulk reads.
- Introduce it as a new version or optional parameter so clients are not broken.

**Follow-up:** Rows are inserted while a client pages. What changes?<br>**Answer:** Keyset paging does not shift or repeat items the way offsets can.

**Weak answer:** Adds a bigger server.

**Study:** [API Design: Requests Responses and Pagination](../04%20APIs%20Identity%20and%20Security/01-Requests-Responses-and-Pagination.md)

</details>

### Scenario 8: Live updates for 100,000 users

**Situation.** A dashboard must show status changes within seconds to many browsers.

**Question.** Polling, server-sent events or WebSockets?

<details><summary>What a strong answer covers</summary>

- Updates flow one way, so server-sent events are a simple fit; WebSockets if the client also sends often.
- Use a managed service such as Web PubSub or SignalR Service to hold connections.
- Plan reconnect, missed-message catch-up and authorisation per subscription.
- Polling is acceptable if seconds of delay and the load are fine.

**Follow-up:** A user reconnects after five minutes. What do they get?<br>**Answer:** State since their last event ID, or a fresh snapshot.

**Weak answer:** Chooses WebSockets without saying why.

**Study:** [API Design: Real Time Communication Simplex Duplex SSE and WebSockets](../06%20Integration%20and%20Microservices/14-Real-Time-Communication-Simplex-Duplex-SSE-and-WebSockets.md)

</details>

### Scenario 9: The cache served the wrong price

**Situation.** After a price change, some users saw the old price at checkout for an hour.

**Question.** How do you design this better?

<details><summary>What a strong answer covers</summary>

- Decide which data may be stale: browse pages yes, checkout price no.
- Invalidate on change and keep a short expiry as a safety net.
- Read the authoritative price at checkout.
- Protect the database from a stampede when a popular key expires.

**Follow-up:** The cache cluster restarts at peak. What happens?<br>**Answer:** All requests hit the database; use request coalescing, staggered expiry and warm-up.

**Weak answer:** Sets the expiry to one second everywhere.

**Study:** [System Design Concepts: Caching Eviction and CDNs](../03%20System%20Design/01-Caching-Eviction-and-CDNs.md)

</details>

### Scenario 10: A breaking change

**Situation.** You must rename a field that 20 external clients use.

**Question.** Plan it.

<details><summary>What a strong answer covers</summary>

- Add the new field and keep the old one.
- Announce with a date, measure who still reads the old field, contact them.
- If a true break is needed, publish a new version and run both.
- Contract tests stop accidental breaks.

**Follow-up:** How do you know who uses the old field in a response?<br>**Answer:** Often you cannot from logs alone; ask clients, use version adoption, and run a short announced brownout.

**Weak answer:** Renames it and emails afterwards.

**Study:** [API Design: Versioning Webhooks and Documentation](../04%20APIs%20Identity%20and%20Security/07-Versioning-Webhooks-and-Documentation.md)

</details>

## 11. Well-Architected view
| Pillar | What to mention in any answer |
|---|---|
| Reliability | What fails, what the user sees, how it recovers. |
| Security | Who can do what, and what is untrusted. |
| Cost Optimization | The main cost driver (check current pricing). |
| Operational Excellence | How you deploy, monitor and roll back. |
| Performance Efficiency | The first bottleneck as load grows. |

## 12. Security, governance and cost
Never use real customer data or confidential details of an employer in an answer.

## 13. Common pitfalls and anti-patterns
- Naming products before asking about the need.
- One design with no alternative.
- No mention of failure, cost or operations.
- Claiming experience you do not have. Say how you would find out.

## 14. Solution Architect decision lens
Interviewers listen for what you would ask, what you would do first and what you would deliberately not do.

## 15. Glossary
- **RPO:** how much recent data may be lost. **RTO:** how quickly service must return.
- **Idempotent:** safe to run more than once with the same result.
- **Trade-off:** what you give up to get something else.

## 16. Self-check questions and an exercise
1. Which constraint would you ask about first in scenario 1?
2. Which scenario could you not answer without notes?

**Exercise.** Change one constraint in scenario 1 (ten times the users, half the budget or a stricter regulation) and answer again.

**Answers.** 1) Compare your question with the situation and the expected points for "Charged twice". 2) Study its linked document, then retry in a week.

## 17. Further reading
The study documents linked under each scenario.

## 18. Gaps identified and filled
**Also covered:** The earlier interview documents were mainly short AI questions. This document adds situation-based questions on system design, API design and microservices.

---
**Previous:** [Scenario questions: cloud and Azure architecture](03-Scenarios-Cloud-and-Azure-Architecture.md) · **Next:** [Scenario questions: identity, security and DevSecOps](05-Scenarios-Identity-Security-and-DevSecOps.md) · [Learning path](../LEARNING-PATH.md)
