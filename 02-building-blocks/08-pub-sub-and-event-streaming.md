# Pub/Sub and Event Streaming

## Overview

In **publish/subscribe (pub/sub)**, a publisher sends a message to a **topic** instead of to a named receiver, and every **subscription** on that topic gets its own copy. **Event streaming** goes a step further: events are kept in a durable, ordered **log** for a set period, whether or not anyone has read them, and each consumer tracks its own position in it. A work queue gives each message to one worker; these patterns let many independent consumers each see every event, and a log also lets them go back and replay.

## Why it matters

- **One event, many reactions.** An "order placed" event matters to billing, email, inventory and analytics. Without pub/sub, the order service calls each of them and has to change every time a new one appears.
- **Publishers don't need to know their consumers.** A new team subscribes to an existing topic without touching the service that publishes to it.
- **A slow consumer slows only itself.** Each subscription or consumer group has its own backlog, so a stuck analytics job doesn't delay receipts.
- **History becomes useful.** With a log, a new service can backfill from past events, and a consumer with a bug can be fixed and rerun over the same data.
- **The catch:** nobody owns the whole flow. It is harder to trace what happened to one event, the event format becomes a contract with consumers you may not know, and delivery is usually at least once and ordered only per key.

## How it works

```mermaid
flowchart LR
    P["Order service<br/>(publisher)"] -->|"publish OrderPlaced"| T[["Topic: orders"]]
    T --> S1[["Subscription: billing"]]
    T --> S2[["Subscription: email"]]
    T --> S3[["Subscription: analytics"]]
    S1 --> B1[Billing worker 1]
    S1 --> B2[Billing worker 2]
    S2 --> E1[Email worker]
    S3 --> A1[Analytics job]
```

Copies are made **between** subscriptions; work is shared **within** one. Billing's two workers split billing's events between them, while email and analytics each get every event too.

### Three ways to build it

- **Fan-out to queues:** the broker keeps a separate backlog for each subscription and removes a message from it once that subscriber acknowledges it. Amazon SNS delivers a message published to a topic into every subscribed SQS queue, RabbitMQ's fanout exchange copies it to every bound queue, and Google Cloud Pub/Sub gives each subscription its own copy. Each subscriber gets queue features: acks, retries and dead-lettering.
- **Event log:** the broker appends events to a log and keeps them for a retention period, and reading removes nothing. Apache Kafka, Amazon Kinesis Data Streams and Redis Streams work this way. Each consumer stores an **offset**, its position in the log.
- **Live-only pub/sub:** messages go only to subscribers connected at that moment. Redis Pub/Sub is documented as at-most-once: a subscriber that is disconnected, or fails to handle a message, loses it for good.

### Inside an event log

- A topic is split into **partitions** (shards in Kinesis). Each partition is an append-only sequence, and each record gets the next offset.
- The producer picks a partition by hashing the record's **key**, so all events for one key land in one partition. Kafka gives a total order only within a partition, not across the topic. Kinesis maps partition keys to shards with an MD5 hash.
- A **consumer group** shares the work: each partition is read by exactly one consumer in the group at a time. Consumers beyond the partition count get nothing, so partitions cap a group's parallelism. Separate groups read the same partitions independently, which is the pub/sub part.
- Consumers **commit** offsets; Kafka stores them in an internal `__consumer_offsets` topic. Commit after processing for at-least-once, or before it for at-most-once.
- **Retention** is by time or size. Kafka's default is `log.retention.hours=168` (7 days) with no size limit; Kinesis keeps data for 24 hours by default, extendable up to 365 days.
- **Log compaction** in Kafka keeps at least the latest record for each key instead of deleting by age, and a record with a null value (a **tombstone**) deletes the key. A compacted topic acts as a replayable table of current state.
- Capacity is counted per partition. A Kinesis shard accepts up to 1 MB/s or 1,000 records/s of writes and serves 2 MB/s of reads shared by its consumers, unless **enhanced fan-out** gives each registered consumer its own 2 MB/s per shard.

### Delivery and ordering

- **At least once is the norm.** Kafka delivers at least once by default, and Google Cloud Pub/Sub delivers at least once with no ordering guarantee by default. Consumers must be idempotent.
- **Exactly once has a scope.** Kafka's idempotent producer stops a retried send from writing a duplicate, and its transactions make read-process-write between Kafka topics exactly once. Google Cloud Pub/Sub's exactly-once delivery covers pull subscriptions within one region. Neither covers effects outside the broker, such as sending an email.
- **Order is per key.** Kafka keeps order within a partition. Google Cloud Pub/Sub delivers messages with the same **ordering key** in order when ordering is enabled on the subscription and they were published in the same region.
- **New subscribers start somewhere.** A new Pub/Sub subscription only sees messages published after it was created. A new Kafka consumer group can start from the earliest retained offset or from the latest.

### Events as a contract

- An **event** states a fact in the past tense (`OrderPlaced`) and expects no reply. A **command** (`SendReceipt`) asks one receiver to do something, which is a queue's job.
- Change schemas by adding optional fields, never by renaming fields or changing what they mean. A schema registry (with Avro, Protobuf or JSON Schema) can reject breaking changes before they ship.
- A **thin event** (just `order_id`) makes every consumer call back for details; a **full event** saves those calls but exposes more of the publisher's data model.

## Trade-offs

| | Live-only pub/sub | Fan-out to queues | Event log |
|---|---|---|---|
| Keeps messages | No | Until each subscriber acks | For the retention period, read or not |
| Subscriber offline | Misses messages | Backlog waits | Resumes from its offset |
| Replay | No | Limited | Yes, within retention |
| Scaling one subscriber | Up to the app | Add workers to its subscription | Up to one consumer per partition |
| Ordering | No guarantee | Optional, per key | Per partition |
| A message that keeps failing | Lost | Retried, then dead-lettered | Holds up its partition until handled |
| Running effort | Low | Low, often fully managed | Higher: partitions, retention, lag |

## When to use it

- **Fan-out to queues** when a few services react to business events and each needs its own retries and dead-letter queue: order, signup and payment events.
- **An event log** for high-volume streams read by several teams (clickstream, logs, metrics, device telemetry), for change data capture, and whenever replay or backfill matters.
- **Live-only pub/sub** for updates where a missed message doesn't matter because the next one replaces it: live scores, typing indicators, cache invalidation hints between servers.
- **Not a good fit** when the caller needs an answer to continue, when exactly one worker should do each job (use a message queue), or when every event needs one strict global order.

## Common pitfalls

- **Assuming exactly once:** redeliveries and replays will happen. Deduplicate by event ID or make each handler safe to repeat.
- **Too few partitions:** they cap consumer parallelism, Kafka can't reduce them later, and adding partitions changes which partition a key hashes to, so per-key order breaks across the change. Plan headroom up front.
- **Hot keys:** one very busy key, such as a huge tenant, overloads a single partition while the others sit idle.
- **A poison event stalls a partition:** a consumer that retries the same record forever stops everything behind it. Park it on a retry or dead-letter topic and move on.
- **Breaking changes to the schema:** consumers you don't know about fail at the next deploy. Version events and keep changes additive.
- **Not watching consumer lag:** a group falling behind looks healthy until data ages out of retention and is gone. Alert on lag and on the age of the oldest unprocessed event.
- **Publishing outside the database transaction:** a crash between the commit and the publish loses or invents events. Use a transactional outbox.
- **Live-only pub/sub for events that matter:** anything a subscriber must not miss needs a durable subscription or a log.

## Examples

- **Order events:** checkout publishes `OrderPlaced` once to an SNS topic that fans out to SQS queues for billing, email and inventory, each with its own dead-letter queue. Adding fraud checks later is one new subscription and no change to checkout.
- **Clickstream sizing:** 5,000 page views per second at about 1 KB each is 5 MB/s and 5,000 records/s. At 1 MB/s or 1,000 records/s per shard, Kinesis needs at least 5 shards for writes; 8 leaves room for peaks.
- **Reprocessing after a bug:** a Kafka topic of page views keyed by user ID feeds a live dashboard group and a warehouse loader group. When the loader ships a bad transform, the team fixes it and resets that group's offsets to the previous day; the dashboard is unaffected.
- **Live scores:** score updates go to WebSocket servers over Redis Pub/Sub. A server that reconnects loads the current score from the database instead of trying to recover the messages it missed.

## Related topics

[Message queues](07-message-queues.md) · [Consistency models](../01-fundamentals/05-consistency-models.md) · [Back-of-the-envelope estimation](../01-fundamentals/06-capacity-estimation.md) · [Latency vs throughput](../01-fundamentals/02-latency-vs-throughput.md) · [Consistent hashing](09-consistent-hashing.md) · [Sharding and partitioning](../03-data-and-storage/04-sharding.md) · Idempotency and delivery guarantees · Event-driven architecture · CQRS and event sourcing · Time, clocks and ordering · Observability: logs, metrics and traces · Notification system · News feed

## Recap

- Pub/sub sends each event to every subscription; within one subscription or consumer group, the work is shared.
- Fan-out to queues gives each subscriber its own backlog with acks and dead-lettering; an event log keeps events for a retention period so consumers can replay.
- In a log, keys pick partitions, order holds only within a partition, and the partition count caps a group's parallelism.
- Delivery is usually at least once and exactly once is scoped to the broker, so consumers must be idempotent.
- Treat events as a public contract: evolve schemas additively, publish through an outbox and watch consumer lag.
