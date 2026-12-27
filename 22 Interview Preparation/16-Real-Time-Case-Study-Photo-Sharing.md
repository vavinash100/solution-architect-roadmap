# Real-time case study: photo sharing app (Instagram style)

**Step 198 of 204** · [Stage 12: Interview preparation](../LEARNING-PATH.md#stage-12-interview-preparation) · about 3 h


> Information reflects December 2026. A practice design for a photo sharing app like Instagram, with 5 real-time challenges. Written for practice; not collected from real interviews, and not a description of how any real company builds its system.

## 1. Title and learning goals
- Design a photo sharing app like Instagram from requirements to patterns.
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

![Animated diagram: Real-time case study: photo sharing app (Instagram style)](../images/22-16-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U[User] --> API --> B[(Blob)] --> Pr[Processing] --> Po[Post event] --> Fa[Feed fan-out] --> Fd[(Feed store)]
    U --> CDN --> B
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

- Upload photos and videos, follow people, see a feed, like, comment and get notifications.
- Quality goals: fast feed, reliable upload, privacy respected, cheap media delivery.

### Questions to ask first

- How many followers can one account have?
- Is the feed by time or ranked?
- How fast must a post appear to followers?

### Which pattern, and when not

| Part | Choice | Why | Not needed when |
|---|---|---|---|
| Upload | Direct to blob storage, then event-driven processing | Keeps large files off the API | Tiny files, low volume |
| Feed | Hybrid fan-out: push for most, pull for very large accounts | Balances write cost and read speed | Small audience: compute on read |
| Likes and counts | Asynchronous aggregation | Very hot writes | Exact immediate count is a rule |
| Media delivery | CDN in front of storage | Global and cacheable | One office of users |

**Design patterns in the code:** Pipeline (chain of steps) for media processing, strategy for feed ranking, observer for notifications, proxy or signed links for protected media.

### Real-time challenges

### Scenario 1: A celebrity posts

**Situation.** An account with 50 million followers publishes a photo.

**Question.** What happens to the feed?

<details><summary>What a strong answer covers</summary>

- Writing 50 million feed entries at once is slow and costly.
- Do not push for such accounts; merge their posts in when followers read.
- Cache the post itself heavily.

**Follow-up:** Where is the threshold?<br>**Answer:** A measured setting that you tune, not a fixed number.

**Weak answer:** Fans out to everyone in the request.

</details>

### Scenario 2: Upload fails on mobile data

**Situation.** Large videos fail at 90% and start again.

**Question.** Design upload.

<details><summary>What a strong answer covers</summary>

- Short-lived upload link direct to storage.
- Upload in blocks and resume from the last completed one.
- Process after completion: scan, resize, transcode, then publish.

**Follow-up:** The same completion event arrives twice?<br>**Answer:** Processing is idempotent by media ID.

**Weak answer:** Streams the file through the API server.

</details>

### Scenario 3: Like counter melts the database

**Situation.** A viral post gets thousands of likes per second.

**Question.** Redesign the counter.

<details><summary>What a strong answer covers</summary>

- Record each like once per user and post.
- Aggregate counts through a stream or sharded counters.
- Show an approximate count that catches up.

**Follow-up:** A user likes then unlikes quickly?<br>**Answer:** Key by user and post and apply the latest state in order.

**Weak answer:** Updates one row for every like.

</details>

### Scenario 4: I blocked them but they still see it

**Situation.** A blocked user still sees cached posts.

**Question.** What is the design flaw?

<details><summary>What a strong answer covers</summary>

- Permission was applied only when the feed was built.
- Check access at read time and use short-lived media links.
- Invalidate caches on block or privacy change.

**Follow-up:** Can you recall an image already downloaded?<br>**Answer:** No. State that honestly.

**Weak answer:** Waits for the cache to expire in a week.

</details>

### Scenario 5: Notification storm

**Situation.** A popular user gets thousands of push messages in a minute.

**Question.** Improve it.

<details><summary>What a strong answer covers</summary>

- Group similar events over a short window.
- Respect user preferences and rate limits.
- Deliver from a queue with retry and drop of stale items.

**Follow-up:** Which must not be grouped or dropped?<br>**Answer:** Security messages such as a new sign-in.

**Weak answer:** Sends one push per event.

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
**Previous:** [Real-time case study: cab booking service](15-Real-Time-Case-Study-Cab-Booking.md) · **Next:** [Scenario questions: platform, data and engineering fundamentals](17-Scenarios-Platform-Data-and-Engineering-Fundamentals.md) · [Learning path](../LEARNING-PATH.md)
