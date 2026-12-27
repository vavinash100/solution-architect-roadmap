# 10 Message queues and publish/subscribe

**Step 34 of 218** · [Stage 3: System design](../LEARNING-PATH.md#stage-3-system-design) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Choose between a queue, a topic (pub/sub) and an event stream.
- Design a consumer that tolerates duplicates and poison messages.
- Select Azure Service Bus, Event Grid or Event Hubs for a scenario.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Application architecture](02-Application-Architecture-and-Boundaries.md).

## 4. Why
Doing slow work (emails, PDFs, payments follow-ups) inside the request makes users wait and couples availability. A queue absorbs bursts and lets workers proceed at their own pace. Without durable messaging, a crash loses work silently.

## 5. What it is
**Plain language.** A queue holds jobs until a worker takes one. Pub/sub sends one event to every interested subscriber.
**Analogy.** A kitchen order rail (queue) vs a stadium announcement (pub/sub).
**Technical definition.** A *queue* delivers each message to one competing consumer. A *topic* with subscriptions delivers copies to each subscription. An *event stream/log* retains ordered events per partition for replay. Delivery is typically *at-least-once*, so consumers must be idempotent.

## 6. How it works
1. Producer writes a message (after the database commit; see the outbox in [Workflows, sagas and outbox](13-Workflows-Sagas-and-Outbox.md)).
2. Broker stores it durably and delivers with a lock/lease.
3. Consumer processes, then acknowledges (completes). If it crashes, the lease expires and the message is redelivered.
4. After N failed attempts, the message goes to a *dead-letter queue* (DLQ) for inspection.
5. Ordering is guaranteed only within a partition or session; design for out-of-order arrival.

![Animated diagram: 6. How it works](../images/03-10-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    P[Producer: Orders] --> T{{Topic: order-confirmed}}
    T --> S1[Subscription: email] --> W1[Email worker]
    T --> S2[Subscription: analytics] --> W2[Analytics worker]
    S1 -.after N failures.-> DLQ[(Dead-letter queue)]
```

</details>
*One event, independent consumers, and a safe place for poison messages.*

## 7. Need and when to use it
**Use** for slow or unreliable downstream work, traffic smoothing, decoupling teams, and fan-out.
**Do not** use a queue when the user needs the result before continuing (use a synchronous call), or for strict global ordering at high throughput.

## 8. Alternatives comparison

| Capability | Azure | AWS | GCP | Other / open-source |
|---|---|---|---|---|
| Enterprise queues/topics | Service Bus | SQS, SNS, Amazon MQ | Pub/Sub | RabbitMQ, ActiveMQ |
| Reactive event routing | Event Grid | EventBridge | Eventarc | CloudEvents + NATS |
| High-throughput stream | Event Hubs (Kafka endpoint) | Kinesis, MSK | Pub/Sub, Managed Kafka | Apache Kafka, Redpanda |
| Storage queue (simple) | Queue Storage | SQS | Cloud Tasks | Redis streams |

**Choose Service Bus** for transactional business messages (sessions, DLQ, scheduled delivery); **Event Grid** for discrete reactive events from Azure resources; **Event Hubs** for telemetry and replayable streams. **AWS:** SQS+SNS or EventBridge. **GCP:** Pub/Sub covers most cases.

## 9. How to use it (hands-on, Azure first)
1. Create a Service Bus namespace, queue and DLQ settings:
```bash
az servicebus namespace create -g rg-demo-weu -n sb-demo-weu --sku Standard
az servicebus queue create -g rg-demo-weu --namespace-name sb-demo-weu -n order-emails \
  --max-delivery-count 5 --lock-duration PT1M --enable-dead-lettering-on-message-expiration true
```
2. Send and receive using Entra auth and managed identity (role *Azure Service Bus Data Sender/Receiver*), not connection strings with keys.
3. Consumer pattern (pseudo-C#):
```csharp
await using var processor = client.CreateProcessor("order-emails",
    new ServiceBusProcessorOptions { MaxConcurrentCalls = 8, AutoCompleteMessages = false });
processor.ProcessMessageAsync += async a => { await HandleAsync(a.Message); await a.CompleteMessageAsync(a.Message); };
```
4. Scale consumers on queue length (Container Apps KEDA `azure-servicebus` scaler).
5. Create an alert on DLQ depth > 0.
- AWS: `aws sqs create-queue` with a redrive policy. GCP: Pub/Sub subscription with dead-letter topic.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/03-10-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    API --> SQL[(SQL: orders + outbox)]
    SQL --> Relay[Outbox relay]
    Relay --> SB{{Service Bus topic}}
    SB --> Email[Email worker]
    SB --> Inv[Inventory updater]
    SB --> DLQ[(DLQ + alert)]
```

</details>
*Durable decoupling after commit; failures are visible.*

### Worked failure walkthroughs: queues under stress

**Scenario 1: the backlog grows.** A queue receives 500 messages/s but the consumer handles 300/s. Queue depth and *message age* rise. What to do: (1) confirm with metrics (depth rising, oldest message age); (2) scale consumers out (on Container Apps use KEDA with a Service Bus queue-length scaler; on Functions the platform scales for you); (3) check that the **downstream** (database, API) can take more load, or you only move the bottleneck; (4) if the load is a temporary spike, accept the delay; if permanent, increase capacity.

**Scenario 2: backpressure.** If producers can outrun consumers forever, the queue becomes a hidden outage. Set a maximum queue size or time-to-live, and when the queue is too deep make producers slow down or reject new work with a clear response (for example HTTP 429 or 503 with `Retry-After`).

**Scenario 3: poison message.** One bad message fails repeatedly, wasting capacity. After the maximum delivery count it moves to the dead-letter queue; alert on its depth and resubmit after the fix (full steps in [Event-driven communication](../06%20Integration%20and%20Microservices/09-Event-Driven-Communication.md)).

**Scenario 4: queue versus pub/sub failure behaviour.**
- *Queue* (competing consumers): each message goes to **one** worker; a failed worker's message is redelivered to another.
- *Topic with subscriptions* (pub/sub): each subscriber has its **own** copy and its own backlog and dead-letter queue, so one slow subscriber does not stop the others.

![Animated diagram: Animated diagram: consumer scaling on queue depth](../images/03-10-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    P["Producers"] --> Q["Queue"]
    Q --> W1["Worker 1"]
    Q --> W2["Worker 2"]
    Q -.->|"depth over threshold"| K["Autoscaler KEDA"]
    K -.->|"add workers"| W3["Worker 3 and more"]
    Q --> W3
    W1 --> DB[("Database: the real limit")]
    W2 --> DB
    W3 --> DB
```

</details>

| Symptom | Likely cause | First action |
|---|---|---|
| Depth rising, workers idle | Consumers stuck or not receiving | Check connection, locks, errors |
| Depth rising, workers busy | Not enough capacity | Scale out, check downstream limits |
| Same messages processed repeatedly | Handler fails after side effects, lock expires | Make idempotent, increase lock duration, fix the bug |
| Messages disappear | Time-to-live expired | Lengthen TTL or enable dead-lettering on expiry |

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Buffers failures and spikes; DLQ stops poison loops. |
| Security | Entra RBAC per queue; private endpoints; encrypt messages. |
| Cost optimization | Right tier; avoid polling storms. |
| Operational excellence | Monitor depth, age, DLQ. |
| Performance efficiency | Parallel consumers; partitioning. |

## 12. Security, governance and cost
- Do not put secrets or unneeded personal data in messages; use claims-check (store payload in Blob, send a reference).
- Private endpoints and disable key-based auth where possible.
- Cost: messaging units/throughput units, operations. Check current pricing.

## 13. Common pitfalls and anti-patterns
- Publishing before the database commit (lost or phantom events).
- Non-idempotent consumers.
- Unbounded retries with no DLQ.
- Assuming ordering across partitions.
- Using the queue as a database.

## 14. Solution Architect decision lens
**Trade-offs:** decoupling vs eventual consistency and debugging difficulty; throughput vs ordering.
**Ask:** What must be ordered? Max acceptable delay? Message size? Replay needed? Who owns the schema?
**Checklist:**
- [ ] Delivery semantics documented (at-least-once).
- [ ] Consumers idempotent.
- [ ] DLQ with owner and alert.
- [ ] Message schema versioned.
- [ ] Queue age monitored.

## 15. Glossary
- **Queue / topic / subscription.**
- **Competing consumers:** workers sharing one queue.
- **At-least-once / at-most-once / exactly-once (effect):** delivery semantics.
- **DLQ:** dead-letter queue.
- **Visibility lock / lease.**
- **Partition / session:** unit of ordering.
- **Claim check:** pass a reference instead of a large payload.

## 16. Self-check questions and an exercise
1. Queue vs topic: which one fans out?
2. Why must consumers be idempotent?
3. What triggers a dead-letter?
4. When use Event Hubs over Service Bus?

**Exercise.** Design the flow for sending ticket PDFs after payment.

**Answers.** 1) Topic. 2) Redelivery can happen after crashes or lock expiry. 3) Exceeding max delivery count or expiry. 4) High-volume telemetry, replay, ordered partitions. Exercise: order-confirmed event → PDF worker → store PDF in Blob → email link; DLQ alert.

## 17. Further reading
- Microsoft Learn: [Choose between Azure messaging services](https://learn.microsoft.com/azure/service-bus-messaging/compare-messaging-services) (verify URL).
- Microsoft Learn: Service Bus documentation (verify).
- Gregor Hohpe, *Enterprise Integration Patterns* (book).

## 18. Gaps identified and filled
**Also covered:** DLQ, ordering, claim check, service selection, KEDA scaling, security.
**Verify:** CLI flags, Service Bus tier features.

---
**Previous:** [Sharding, partitioning, consistent hashing](09-Sharding-Partitioning-and-Consistent-Hashing.md) · **Next:** [Backpressure and rate limiting](11-Backpressure-and-Rate-Limiting.md) · [Learning path](../LEARNING-PATH.md)
