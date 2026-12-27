# 03 Streaming and real-time data architecture

**Step 115 of 218** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 3 h


> Information reflects December 2026. Azure first; verify product names and features, which change often.

## 1. Title and learning goals
- Explain event streaming vs messaging.
- Design with Event Hubs/Kafka and stream processing.
- Handle ordering, late data and exactly-once myths.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[queues and pub/sub](../03%20System%20Design/10-Message-Queues-and-Pub-Sub.md); [Data platform](01-Data-Platform-and-Analytics-Architecture.md).

## 4. Why
Fraud checks, telemetry, personalisation and operational dashboards need seconds-level freshness.

## 5. What it is
**Plain language.** Processing events as they arrive instead of in nightly batches.
**Technical definition.** *Event streaming*: an append-only, partitioned, replayable log (Kafka, Event Hubs). Processing: windows (tumbling, hopping, sliding), watermarks for late events, stateful aggregation, joins, sinks.

**Analogy.** A river and a lake. A nightly report is a lake: everything is there, and you look at it in peace. A stream is a river: it never stops, you see each drop once as it passes, and you decide what to do **now**.

**Queue or stream?**

| | Queue (Service Bus) | Stream (Event Hubs, Kafka) |
|---|---|---|
| A message is | A task: do this once | A fact: this happened |
| After reading | It is removed | It stays for days; others can read it too |
| Example | "Send this receipt" | "The page was viewed" |

## 6. How it works
![Animated diagram: 6. How it works](../images/08-03-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    P[Producers: apps, IoT] --> EH[Event Hubs / Kafka topics partitioned by key] --> SP[Stream processing: windows + state] --> Hot[(Serving store / alerts)]
    EH --> Cap[Capture to lake] --> Lake[(Lakehouse)]
```

</details>
1. Choose partition key (ordering is per partition).
2. Consumers in groups track offsets; replay by resetting offsets.
3. Process with windows and watermarks; handle duplicates (idempotent sinks).
4. Write to lake (history) and to a serving store (fast reads).
At-least-once delivery is the norm; 'exactly-once' needs idempotent or transactional sinks.

### Walk through it: which books are popular right now?
The shop wants to show the most viewed books of the last minute.

1. **Send.** Each page view becomes a small event: `{"book":"B7","time":"10:00:12"}`.
2. **Split.** The stream has four partitions, and the key is the book. All events for B7 land in the same partition, in order.
3. **Group in time.** A *tumbling window* is a box of one minute: 10:00 to 10:01, then 10:01 to 10:02. Count the events in each box.
4. **Wait for latecomers.** A phone was in a tunnel, and its event from 10:00:50 arrives at 10:01:20. A **watermark** says how long to wait, for example 30 seconds. After that the box is closed.
5. **Write the result** to a cache for the page, and keep the raw events in cheap storage.

**Event time or arrival time?** Use the time when it happened. If you count by arrival, a phone network problem looks like a sudden wave of interest.

**Do you really need a stream?** If someone looks at the report every morning, a nightly job is simpler and cheaper. Ask: "What would you **do** differently if you knew it within a minute?"

## 7. Need and when to use it
Use for sub-minute freshness, event-driven integration, replay. **Avoid** when daily batch is acceptable (simpler, cheaper).

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Event streaming | Event Hubs (Kafka endpoint) | Kinesis Data Streams, MSK | Pub/Sub, Managed Kafka (verify) | Apache Kafka, Redpanda |
| Stream processing | Fabric Real-Time Intelligence, Stream Analytics, Databricks Structured Streaming | Managed Flink, Kinesis Analytics | Dataflow (Beam) | Flink, Spark Structured Streaming |
| Serving/analytics store | Fabric Eventhouse / Azure Data Explorer | Timestream, OpenSearch | Bigtable, BigQuery | ClickHouse, Druid |

Event Hubs for Azure-native ingestion with Kafka compatibility; choose Kafka/MSK when you need the full Kafka ecosystem (Connect, Streams).

## 9. How to use it (hands-on, Azure first)
1. Create an Event Hubs namespace and hub (partitions sized for throughput).
2. Send sample JSON events with the SDK using managed identity.
3. Create a Stream Analytics job: tumbling-window count per device.
4. Enable capture to storage.
5. Alert on anomalies via Event Grid/Logic Apps.
```sql
SELECT deviceId, COUNT(*) AS n, System.Timestamp() AS windowEnd
INTO outputAlias FROM inputAlias TIMESTAMP BY eventTime
GROUP BY deviceId, TumblingWindow(minute, 1)
```

## 10. Architecture patterns and a reference scenario
Fraud scoring:
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-03-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Tx[Transactions] --> EH[Event Hubs] --> Score[Stream job + model] --> Alert[Alert topic] --> Case[Case management]
    EH --> Lake[(Lake)]
```

</details>

### Worked failure walkthrough: the counter that counted twice
1. **What happened.** The program that counts sales was restarted during an update. That evening the total was 4 percent too high.
2. **Why.** It had handled 500 events but had not yet saved its position. After the restart it read the same 500 again.
3. **Signal.** The stream's total does not match the database of orders.
4. **Fix.** Do not add to a number. Write each sale with its event id, so that a repeated event replaces itself. Work out the total from these rows.
5. **Prevent.** Assume that every event can arrive twice. Test it: stop the program in the middle and compare the results. Compare the stream with the source every night.

**A second failure: falling behind.** One slow step made the reader later and later. After three days the oldest events were deleted before anyone had read them. **Fix:** an alert on the **delay** of the reader, and a retention time longer than your longest weekend.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Replication, replay, consumer lag alarms. |
| Security | Per-hub RBAC, private endpoints, schema validation. |
| Cost Optimization | Throughput units/partitions drive cost (check pricing). |
| Operational Excellence | Schema registry, dead-letter handling. |
| Performance Efficiency | Partitioning for parallelism; avoid hot keys. |

## 12. Security, governance and cost
Authenticate producers; encrypt; PII in events; retention policy aligned with privacy.

## 13. Common pitfalls and anti-patterns
- Hot partition from poor key.
- Assuming exactly-once end to end.
- Ignoring late events.
- No schema evolution plan.

## 14. Solution Architect decision lens
**Trade-offs:** latency vs complexity and cost. **Stakeholder questions:** How fresh must results be? What if events duplicate or arrive late? **Checklist:** [ ] partition key [ ] idempotent sink [ ] watermark [ ] lag alert [ ] schema registry.

## 15. Glossary
- **Event:** a fact: something happened.
- **Partition:** one part of a stream or a data set.
- **Offset:** a reader's position in a stream.
- **Consumer group:** readers that share the work of one stream.
- **Window:** a period of time over which events are grouped.
- **Watermark:** a mark that says up to where data has been processed.
- **CDC:** reading each change from a database as it happens.
- **Idempotent:** doing it again leaves the same result as doing it once.
- **Dead-letter:** the place for messages that could not be handled.

## 16. Self-check questions and an exercise
1. Queue vs event stream?
2. Why partition keys matter?
3. What is a watermark?

**Exercise.** Choose a partition key for ride-sharing location events.

**Answers.** 1) Queue deletes after consumption; stream retains and allows replay by many consumers. 2) They set ordering scope and parallelism. 3) Threshold marking how late events may arrive before a window closes. Exercise: driver/vehicle ID (per-entity ordering), watch for hot cities.

## 17. Further reading
- Azure Event Hubs docs (verify)
- Kleppmann, 'Designing Data-Intensive Applications' (book)
- [Azure Stream Analytics window functions](https://learn.microsoft.com/azure/stream-analytics/stream-analytics-window-functions) (Microsoft Learn, verify).

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Data mesh, data contracts and master data](02-Data-Mesh-Data-Contracts-and-Master-Data.md) · **Next:** [Integration architecture patterns (iPaaS, ESB, API-led, B2B)](04-Integration-Architecture-Patterns.md) · [Learning path](../LEARNING-PATH.md)
