# 01 Azure messaging and eventing: Event Grid, Event Hubs, Service Bus and Storage Queues

**Step 75 of 204** · [Stage 6: Integration and microservices](../LEARNING-PATH.md#stage-6-integration-and-microservices) · about 4 h


> Information reflects December 2026. Written from stable platform knowledge and the load-balancing and messaging guidance reviewed earlier; Azure features, tiers, limits and CLI names marked "verify" were not web-checked this round. No prices or limits are stated: check current pricing and quotas. Extends [Serverless and event-driven](../08%20Data%20Hybrid%20Migration%20and%20Other%20Clouds/04-Serverless-and-Event-Driven-Architecture-on-Azure.md) and [Event-driven communication](09-Event-Driven-Communication.md).

## 1. Title and learning goals
- Tell an event from a message and a command, and know why it matters.
- Choose between Event Grid, Event Hubs, Service Bus and Storage Queues, and combine them.
- Design for at-least-once delivery: retries, dead-lettering, idempotency, ordering and poison messages.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
**Read first:** [Resources, URLs, HTTP methods](../01%20Start%20Here/10-Resources-URLs-and-HTTP-Methods.md). **Later, to go deeper:** [Event-driven communication](09-Event-Driven-Communication.md) (step 83).

## 4. Why
Distributed systems talk through messages. The wrong service gives lost events, duplicated orders, or a bill for streaming capacity you do not need. Interview and design reviews constantly ask 'Event Grid or Service Bus or Event Hubs?'. The answer is rarely 'one': they complement each other.

## 5. What it is
**Post-office analogy (novice).**
- **Event** = a news bulletin: 'a blob was created'. The sender does not care who reads it or whether anyone acts. (Event Grid)
- **Message / command** = a registered letter with a task: 'charge this card'. It must be delivered, processed once, and failures tracked. (Service Bus)
- **Stream** = a ticker tape of a huge number of readings that many readers replay at their own pace. (Event Hubs)
- **Simple queue** = a plain mailbox. (Storage Queues)

| Service | Model | Typical shape | Delivery | Ordering | Replay | Best for |
|---|---|---|---|---|---|---|
| **Event Grid** | Event routing; push (and pull in namespaces); MQTT broker in namespaces | Discrete events, reactive | At least once with retry and dead-letter | Not guaranteed | No (not a log) | Reacting to things that happened: Azure resource events, app events, serverless triggers, IoT MQTT |
| **Event Hubs** | Partitioned event stream (log); Kafka-compatible endpoint | Millions of events per second telemetry | At least once to consumer groups | Within a partition | Yes, within retention; Capture to storage | Telemetry, logs, clickstream, streaming analytics |
| **Service Bus** | Enterprise message broker: queues and topics/subscriptions | Commands and business messages | At least once (peek-lock) or at most once; transactions | FIFO with sessions | No (messages are consumed) | Order processing, payments, workflows, decoupling services |
| **Storage Queues** | Simple queue in a storage account | Large backlogs, simple work items | At least once | Best effort | No | Cheap, simple background work |

**Event Grid concepts.** *Event source* (publisher), *topic* (endpoint receiving events: system topics for Azure services, custom topics, partner topics, domains for many tenants), *event subscription* (who gets what, with filters), *handler/destination* (Functions, Logic Apps, Event Hubs, Service Bus, Storage Queues, webhooks), *CloudEvents* schema (standard format; Event Grid schema also exists). *Namespaces* (newer model) add pull delivery and an MQTT broker (v3.1.1 and v5, verify).
**Event Hubs concepts.** *Namespace*, *event hub*, *partitions* (ordered logs), *consumer groups* (independent readers), *checkpointing* (reader's bookmark), *retention*, *Capture* (auto-archive to Blob/Data Lake), Kafka protocol support, *schema registry* (verify).
**Service Bus concepts.** *Queue* (one consumer group competes), *topic with subscriptions* (each subscription gets a copy; filter rules), *peek-lock* (message locked while processing, then completed or abandoned), *dead-letter queue (DLQ)*, *sessions* (ordered groups), *duplicate detection*, *scheduled delivery*, *transactions*, *auto-forwarding*; Premium tier for isolation and larger messages (verify).

## 6. How it works
**1. Where each fits in one system.**
![Animated diagram: 6. How it works](../images/06-01-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Blob[Blob Storage: file uploaded] -->|system event| EG[Event Grid]
    EG -->|filter: .pdf only| Fn[Function: start processing]
    Web[Web app: place order] -->|command| SB[Service Bus queue: orders]
    SB --> OrderSvc[Order service: peek-lock, complete]
    OrderSvc -->|OrderPlaced event| Topic[Service Bus topic]
    Topic --> Pay[Payments subscription]
    Topic --> Ship[Shipping subscription]
    Devices[IoT devices and app logs] -->|high volume stream| EH[Event Hubs]
    EH --> SA[Stream Analytics or Databricks]
    EH -->|Capture| Lake[(Data Lake)]
```

</details>
**2. Event Grid push delivery with retry.**
![Animated diagram: 6. How it works](../images/06-01-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
sequenceDiagram
    participant P as Publisher
    participant T as Event Grid topic
    participant H as Handler endpoint
    participant D as Dead-letter storage
    P->>T: publish event (CloudEvent)
    T->>T: match subscriptions and filters
    T->>H: POST event
    H-->>T: 500 error
    T->>T: wait with exponential backoff
    T->>H: retry
    H-->>T: 200 OK
    Note over T,D: after max attempts or time-to-live, event goes to dead-letter storage (if configured)
```

</details>
Endpoint validation: when you create a webhook subscription, Event Grid sends a validation event the endpoint must answer, so only owners receive events.

**3. Service Bus peek-lock and dead-lettering.**
![Animated diagram: 6. How it works](../images/06-01-3.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
stateDiagram-v2
    [*] --> Active: message sent
    Active --> Locked: receiver peeks and locks
    Locked --> Completed: processing OK, Complete()
    Locked --> Active: Abandon() or lock expires, delivery count + 1
    Active --> DeadLetter: max delivery count reached
    Locked --> DeadLetter: DeadLetter() poison or business rule
    Active --> DeadLetter: TTL expired (if enabled)
    DeadLetter --> Active: fixed and resubmitted by operator
    Completed --> [*]
```

</details>
**4. Event Hubs partitions and consumer groups.**
![Animated diagram: 6. How it works](../images/06-01-4.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Prod[Producers] -->|partition key = device id| P0[Partition 0]
    Prod --> P1[Partition 1]
    Prod --> P2[Partition 2]
    P0 & P1 & P2 --> CG1[Consumer group A: analytics, own checkpoints]
    P0 & P1 & P2 --> CG2[Consumer group B: alerts, own checkpoints]
```

</details>
Order is guaranteed *inside* a partition only: choose a partition key (for example device id) so related events stay together.

**5. Choosing (decision flow).**
![Animated diagram: 6. How it works](../images/06-01-5.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TD
    S[Something must be communicated] --> Q1{Is it a fact that already happened, fire and forget?}
    Q1 -->|yes| Q2{Very high volume stream needing replay and ordering per key?}
    Q2 -->|yes| EH[Event Hubs]
    Q2 -->|no| EG[Event Grid]
    Q1 -->|no, it is work that must be done| Q3{Need FIFO, transactions, topics, dead-letter, duplicates control?}
    Q3 -->|yes| SB[Service Bus]
    Q3 -->|no, simple backlog, very cheap| SQ[Storage Queues]
```

</details>
**6. Delivery guarantees and idempotency.**
![Animated diagram: 6. How it works](../images/06-01-6.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    M[Message delivered at least once] --> C{Seen this message id before?}
    C -->|yes| Skip[Acknowledge and skip]
    C -->|no| Do[Process and store id in same transaction]
    Do --> Ack[Acknowledge]
```

</details>
Every service above can deliver a message more than once, so consumers must be **idempotent**.

## 7. Need and when to use it
| Service | Use when | Avoid when |
|---|---|---|
| Event Grid | React to Azure or app events; serverless triggers; fan-out notifications; MQTT for devices; webhook-style delivery with filtering | You need replay, strict ordering, or guaranteed business processing with transactions |
| Event Hubs | Telemetry, logs, clickstreams, CDC, big-data pipelines, Kafka-compatible apps | Low volume command processing; need per-message settlement and DLQ semantics |
| Service Bus | Commands, orders, payments, workflows; need sessions, transactions, dead-letter, scheduled delivery, topics | Huge telemetry volumes (cost, throughput) |
| Storage Queues | Simple, huge, cheap work backlogs; no advanced features | Ordering, topics, transactions, DLQ |

**Events vs commands.** Event = past tense ('OrderPlaced'), many unknown consumers, publisher indifferent. Command = imperative ('ChargeCard'), one consumer, sender cares about the outcome. Use events to decouple, commands for guaranteed work.

**Related patterns.** Outbox (write DB change and message in one transaction, publish later), inbox/idempotent receiver, saga (long business transaction by messages), competing consumers, claim check (send big payload to Blob, message holds a pointer), dead-letter handling.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Event routing (reactive events) | Event Grid (basic topics, namespaces) | Amazon EventBridge | Eventarc | Knative Eventing, NATS |
| Event streaming | Event Hubs (+ Kafka endpoint), Fabric Real-Time Intelligence | Kinesis Data Streams, Amazon MSK | Pub/Sub, Managed Service for Apache Kafka (verify) | Apache Kafka, Redpanda, Pulsar |
| Enterprise messaging queue and topics | Service Bus | SQS, SNS, Amazon MQ | Pub/Sub | RabbitMQ, ActiveMQ, IBM MQ |
| Simple queue | Storage Queues | SQS | Cloud Tasks, Pub/Sub | Redis lists, Beanstalkd |
| MQTT for devices | Event Grid MQTT broker, IoT Hub | IoT Core | (partner brokers on GCP, verify) | EMQX, Mosquitto, HiveMQ |
| Workflow orchestration with messages | Logic Apps, Durable Functions, Dapr workflows | Step Functions | Workflows, Cloud Composer | Temporal, Camunda, Airflow |
| Dead-letter and retry | Built into Event Grid, Service Bus | SQS DLQ, EventBridge DLQ | Pub/Sub dead-letter topics | Broker features |

**Choose Azure** services by job, not brand: Event Grid for reactions, Service Bus for reliable work, Event Hubs for streams. **Choose AWS** EventBridge/SNS/SQS/Kinesis equivalents when the platform is AWS; **choose GCP** Pub/Sub when one service covering queue and fan-out is attractive. **Choose Kafka (managed or Event Hubs' Kafka endpoint)** when you need the Kafka ecosystem or portability. Keep message contracts (CloudEvents, schemas) independent of the broker.

## 9. How to use it (hands-on, Azure first)
1. **Event Grid system topic:** create a storage account; add an Event Grid subscription for `BlobCreated` filtered to `.pdf` with an Azure Function (or webhook.site-style test URL) as the endpoint; upload a file and see the event JSON.
2. **Retries and dead-letter:** make the endpoint return 500 for the first calls; configure a dead-letter container; observe retries and the dead-lettered event.
3. **Service Bus queue:** create a namespace and a queue `orders`; send 10 messages; write a receiver using peek-lock that fails the 3rd message repeatedly; set max delivery count 3 and inspect the dead-letter queue.
4. **Topic with filters:** create topic `order-events` with subscriptions `payments` (filter `type='OrderPlaced'`) and `audit` (all); publish both types and compare.
5. **Sessions:** send messages with a `SessionId`; show ordered per-session processing by two competing consumers.
6. **Event Hubs:** create an event hub with 4 partitions; produce 1,000 events with a partition key; run two consumer groups; stop one consumer and restart to see checkpoint resume; enable Capture to storage.
7. **Idempotency:** deliver a duplicate message on purpose and prove your handler ignores it.
8. **Identity:** use managed identity and Azure RBAC data roles (for example Data Sender/Receiver) instead of connection strings; placeholders only: `<namespace>`, `<queue>`.
- AWS: EventBridge rule → Lambda; SQS with DLQ; Kinesis stream. GCP: Eventarc trigger; Pub/Sub with dead-letter topic.

## 10. Architecture patterns and a reference scenario
**Reference scenario: order platform.**
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/06-01-7.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    UI[Web and mobile] --> API[Orders API on Container Apps]
    API -->|outbox then publish| SB[Service Bus topic: order-events]
    SB --> Pay[Payments service] -->|result event| SB
    SB --> Inv[Inventory service]
    SB --> Notif[Notification service] --> Email[Email and SMS]
    Pay -.poison.-> DLQ[Dead-letter queue and alert]
    Storage[Blob: invoices] -->|BlobCreated| EG[Event Grid] --> FnPdf[Function: index invoice]
    Telemetry[Service logs and clickstream] --> EH[Event Hubs] --> Analytics[Stream analytics and Data Lake]
    SB --> Hook[Event Grid or webhook publisher to partners]
```

</details>
Patterns: *transactional outbox*, *saga with compensation*, *competing consumers*, *claim check*, *event-carried state transfer*, *fan-out*, *dead-letter and replay tooling*, *schema versioning*.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Zone redundancy, geo-disaster recovery pairing for namespaces (verify), retries with backoff, DLQ monitoring, idempotent consumers. |
| Security | Managed identity and RBAC, private endpoints, disable shared keys where possible, validate webhook sources, encrypt with customer-managed keys if required. |
| Cost Optimization | Pay per operation or capacity unit depending on service and tier: right-size partitions and throughput, avoid Event Hubs for tiny volumes, check current pricing. |
| Operational Excellence | Alert on DLQ depth, age of oldest message, consumer lag, failed deliveries; dashboards; replay runbooks; infrastructure as code. |
| Performance Efficiency | Partition for parallelism, batch send and receive, prefetch, keep messages small with claim check. |

## 12. Security, governance and cost
Prefer Entra ID and managed identity to SAS keys; scope permissions per queue/topic; use private endpoints and firewall rules; never put secrets or personal data in event payloads without need; validate event signatures and schemas; protect against replay with ids and timestamps; monitor for anomalous publishers; align retention with data-protection duties.

## 13. Common pitfalls and anti-patterns
- Using Event Grid as a durable queue.
- Using Service Bus for millions of telemetry events.
- Assuming exactly-once delivery.
- No dead-letter monitoring, so poison messages rot silently.
- Ordering assumed across partitions or without sessions.
- Huge payloads in messages instead of claim check.
- Connection strings and SAS keys in code.
- Tight coupling through shared event schemas without versioning.

## 14. Solution Architect decision lens
**Trade-offs:** reliability and decoupling vs operational and cognitive cost: each broker adds failure modes; use the lightest one that meets delivery needs. **Stakeholder questions:** Is it an event or a command? Volume? Ordering? Replay? Who consumes, and can they handle duplicates? What is the failure and retry policy? What is the data classification? **Checklist:** [ ] event/command/stream classified [ ] service chosen with reason [ ] idempotent consumers [ ] DLQ and alerts [ ] schema versioning [ ] identity-based access [ ] capacity and cost estimated.

## 15. Glossary
- **Event:** a fact: something happened.
- **Message:** data sent from one system to another.
- **Command:** a request to do something.
- **Stream:** an ordered, continuing flow of events.
- **Topic:** a named channel to which many can subscribe.
- **Subscription:** a reader's own copy of the messages sent to a topic.
- **Partition:** one part of a stream or a data set.
- **Consumer group:** readers that share the work of one stream.
- **Checkpoint:** the saved position up to which work is done.
- **Peek-lock:** a message is hidden while you work on it, and removed only when you confirm.
- **Dead-letter queue:** the place for messages that could not be handled.
- **Poison message:** a message that fails every time.
- **Idempotency:** the property that repeating an action adds nothing new.
- **At-least-once:** a message may arrive more than once, but is not lost.
- **CloudEvents:** a standard format for describing events.
- **Outbox:** a table that saves messages in the same transaction as the data, to be sent afterwards.
- **Saga:** a chain of local transactions, each with a way to undo it.
- **Claim check:** store the large content elsewhere, and send only a reference.
- **Backpressure:** telling the sender to slow down.
- **Fan-out:** one message leads to many pieces of work.

## 16. Self-check questions and an exercise
1. What is the difference between an event and a command?
2. Which Azure service would you use for 200,000 telemetry events per second, and why?
3. How does Service Bus peek-lock prevent message loss?
4. What does Event Grid do when a handler is down?
5. How do you keep order in Event Hubs?
6. Why must consumers be idempotent?

**Exercise.** Design the messaging for an e-commerce platform with order processing, invoice PDF indexing, IoT delivery trackers and partner notifications. Choose a service per flow, justify, and list failure handling.

**Answers.** 1) Event: something happened, many unknown listeners; command: a request for one consumer to do work. 2) Event Hubs: partitioned streaming log built for that throughput, with Capture and Kafka support. 3) The message is locked, not deleted, until the receiver completes it; if it fails or the lock expires it reappears and eventually dead-letters. 4) Retries with exponential backoff, then dead-letters or drops after expiry. 5) Use a partition key so related events share a partition; ordering holds only per partition. 6) Delivery is at-least-once; retries and redelivery produce duplicates. Exercise: orders → Service Bus topic (sessions per order if ordering matters); invoice PDF → Event Grid BlobCreated → Function; trackers → Event Hubs (or Event Grid MQTT broker for device messaging); partner notices → webhook subscriptions with signing, retry and DLQ.

## 17. Further reading
- Microsoft: [Choose between Azure messaging services](https://learn.microsoft.com/azure/service-bus-messaging/compare-messaging-services) ([learn.microsoft.com/azure/service-bus-messaging/compare-messaging-services](https://learn.microsoft.com/azure/service-bus-messaging/compare-messaging-services), verify)
- Microsoft documentation for Event Grid, Event Hubs and Service Bus (learn.microsoft.com, verify)
- CloudEvents specification ([cloudevents.io](https://cloudevents.io), verify)
- Enterprise Integration Patterns ([enterpriseintegrationpatterns.com](https://enterpriseintegrationpatterns.com))

## 18. Gaps identified and filled
**Also covered:** the full comparison of Event Grid, Event Hubs, Service Bus and Storage Queues, namespaces and MQTT, delivery semantics, dead-lettering, idempotency, decision flow, patterns and lab.

---
**Previous:** [Front-end architecture decisions](../05%20Building%20Applications/14-Front-End-Architecture-Decisions.md) · **Next:** [Azure Functions and Durable Functions: hosting plans and orchestration patterns](02-Azure-Functions-and-Durable-Functions-Deep-Dive.md) · [Learning path](../LEARNING-PATH.md)
