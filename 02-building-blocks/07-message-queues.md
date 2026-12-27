# Message Queues

## Overview

A **message queue** is a durable buffer between services. **Producers** send messages to it, **consumers** take them off and process them, and the two sides don't have to run at the same speed or even at the same time. In a work queue, each message is handled by one consumer, so adding consumers spreads the work. Sending every message to many subscribers is a different pattern, covered under pub/sub and event streaming.

## Why it matters

- **Users don't wait for slow work.** Sending an email, resizing an image or building a report can take seconds. The web server puts a job on the queue, replies in milliseconds, and a worker does the rest in the background.
- **Spikes become a backlog, not an outage.** If 10,000 orders arrive in one minute and the workers handle 2,000 a minute, the queue holds the rest and drains once the spike passes. The downstream service sees the steady load it was sized for.
- **Failures stay contained.** If the email provider is down, messages wait and are retried later, instead of failing the checkout that triggered them.
- **Each side scales on its own.** Producers and consumers are deployed, scaled and restarted separately, and the number of workers can follow the backlog.
- **The catch:** the work now happens later and somewhere else. The caller can't get a result straight back, messages can arrive twice or out of order, and a growing backlog can hide a problem for hours.

## How it works

```mermaid
flowchart LR
    P1["Producer<br/>(web server)"] -->|send| Q[["Queue"]]
    P2["Producer<br/>(another service)"] -->|send| Q
    Q -->|receive| W1[Worker 1]
    Q -->|receive| W2[Worker 2]
    Q -->|receive| W3[Worker N]
    W1 -.->|"ack: delete message"| Q
    Q -->|"too many failed attempts"| DLQ[["Dead-letter queue"]]
```

### The life of a message

1. A producer **sends** a small payload, such as `{"order_id": 42, "task": "send_receipt"}`, usually with an ID and some metadata. The broker stores it, often on disk and on more than one node, before confirming. RabbitMQ calls that confirmation a **publisher confirm**.
2. A consumer **receives** the message. The broker doesn't delete it yet; it hides it from other consumers while the work is in progress. Amazon SQS calls this the **visibility timeout** (30 seconds by default, up to 12 hours). In RabbitMQ it is an unacknowledged delivery on the consumer's channel.
3. When the work succeeds, the consumer **acknowledges** (acks) the message and the broker deletes it.
4. If the consumer crashes, or the timeout runs out first, the message becomes available again and another consumer picks it up. RabbitMQ requeues unacked messages when the consumer's channel or connection closes.

### Delivery guarantees

- **At most once:** ack as soon as the message arrives, then process it. Nothing runs twice, but a crash mid-task loses the message. RabbitMQ's automatic acknowledgement mode behaves like this, and its docs call that mode unsafe.
- **At least once:** process first, then ack. Nothing is lost, but a crash after the work and before the ack means the work runs again. This is the usual default; SQS standard queues are documented as at-least-once.
- **Exactly once** end to end is not something a broker can promise alone, because the side effect (charging a card, sending an email) happens outside it. In practice it means at-least-once delivery plus an **idempotent consumer**: record each processed message ID, or make the operation safe to repeat. SQS FIFO queues drop repeated sends with the same deduplication ID within a 5-minute window, which stops duplicate sends, not repeated processing.

### Ordering

- Many competing consumers break strict order even when the broker hands messages out in order: worker 2 can finish message 5 before worker 1 finishes message 4, and a retried message comes back later. SQS standard queues offer only best-effort ordering.
- Order usually matters per entity, not globally. Give each message a key, such as an order or account ID, and process one key's messages one at a time. SQS FIFO queues do this with a **message group ID**: messages in a group are processed one at a time in strict order, while different groups run in parallel.

### Failures and dead-letter queues

A **poison message** (bad data, or input that triggers a bug) fails every time. Without a limit it is retried forever, keeps workers busy and, in an ordered group, blocks everything behind it.

- Cap the attempts and move the message to a **dead-letter queue (DLQ)** for inspection. In SQS, a redrive policy's `maxReceiveCount` sets how many receives are allowed before the move. RabbitMQ quorum queues have a `delivery-limit`, 20 by default since RabbitMQ 4.0; past it, a message is dropped, or dead-lettered if a dead-letter exchange is configured.
- Alert on DLQ size, and keep a way to replay messages once the bug is fixed. SQS can redrive messages from a DLQ back to their source queue.
- Treat temporary failures (a timeout from a dependency) differently from permanent ones (invalid input): retry the first with backoff, and send the second straight to the DLQ.

### Flow control

- **Pull or push:** SQS consumers poll, and **long polling** keeps a request open for up to 20 seconds until a message arrives, which avoids a stream of empty responses. RabbitMQ pushes messages to subscribed consumers.
- **Prefetch:** a pushed consumer should not be sent more than it can work on. RabbitMQ's prefetch caps how many unacknowledged messages a consumer holds; its docs say values of 100 to 300 usually give the best throughput, and 1 is the most conservative.
- **Scale on the backlog:** add workers based on queue depth and the age of the oldest message, not CPU. The age tells you directly how late the work is running.

### Sending reliably: the outbox

A service that commits to its database and then sends a message has a gap: a crash between the two leaves an order with no "order placed" message, and the reverse order can announce an order that was rolled back. With a **transactional outbox**, the service writes the message into an `outbox` table in the same transaction as the data, and a separate relay reads that table, sends each row to the queue and marks it sent. The relay may send a row twice, which idempotent consumers already handle.

## Trade-offs

| | Synchronous call | Queue table in your database | Dedicated message broker |
|---|---|---|---|
| Caller waits for the work | Yes | No | No |
| Traffic spikes | Callee must keep up | Absorbed, up to the database's write capacity | Absorbed; built for it |
| Getting a result back | Immediate | Status check or callback | Status check or callback |
| Downstream outage | Caller fails too | Work waits | Work waits |
| Consistency with your data | Simple | Same transaction as the data | Needs an outbox |
| Throughput | Limited by the callee | Moderate | High |
| Extra infrastructure | None | None | A broker, or a managed service |

## When to use it

- **Slow or unreliable side work** triggered by a request: emails, notifications, image and video processing, webhooks to third parties, report generation.
- **Smoothing load** into a service or provider that can only take a fixed rate.
- **Large batch jobs** split into many small tasks that a pool of workers shares.
- **A database table as the queue** when volume is modest and jobs belong with your data. PostgreSQL's `SELECT ... FOR UPDATE SKIP LOCKED` (since 9.5) lets many workers each claim a different row without blocking one another. It gets harder at high volume, because every status change leaves dead rows for vacuum to clean up.
- **Not a good fit** when the caller needs the answer to continue (checking a balance, loading a page), or when every consumer needs its own copy of every message, which is pub/sub or an event stream.

## Common pitfalls

- **Consumers that aren't idempotent:** with at-least-once delivery, duplicates will happen. Store processed message IDs or use idempotency keys, so a restarted worker doesn't charge a card twice.
- **A visibility timeout shorter than the work:** if a job takes two minutes and the timeout is 30 seconds, a second worker starts the same job while the first is still running. Set it above the slowest normal run, and extend it for long jobs (`ChangeMessageVisibility` in SQS).
- **No dead-letter queue:** one bad message is retried forever and wastes workers, or holds up every message behind it in its group.
- **Retrying in a tight loop:** instant retries hammer a dependency that is already down. Add backoff with jitter, or a delay before the message is visible again.
- **Large payloads:** queues are built for small messages; SQS raised its limit from 256 KiB to 1 MiB only in 2025. Put files in object storage and send a reference.
- **Watching only queue length:** a short queue can still hold a message stuck for an hour. Alert on the oldest message's age and on DLQ size as well.
- **Dual writes without an outbox:** writing to the database and the queue as two separate steps loses or invents messages whenever a crash lands between them.

## Examples

- **Order receipts:** checkout commits the order and an outbox row in one transaction. A relay sends the row to the queue, and an email worker sends the receipt and records the message ID, so a redelivery doesn't send a second email.
- **Photo uploads:** the client uploads to object storage and the API queues a job with the file's key. During a holiday spike the backlog reaches 50,000 jobs; the autoscaler adds workers based on the oldest message's age, and the backlog clears in about 20 minutes.
- **Calls to a provider limited to 50 per second:** a fixed pool of workers with a shared rate limit drains the queue at that pace, however fast requests arrive.
- **Account balance updates:** each message uses the account ID as its group key, so one account's updates apply in order while thousands of accounts are processed in parallel.

## Related topics

[Latency vs throughput](../01-fundamentals/02-latency-vs-throughput.md) · [Stateless vs stateful services](../01-fundamentals/07-stateless-vs-stateful.md) · [Back-of-the-envelope estimation](../01-fundamentals/06-capacity-estimation.md) · [Rate limiting algorithms](06-rate-limiting.md) · [Pub/sub and event streaming](08-pub-sub-and-event-streaming.md) · [Object storage](11-object-storage.md) · Idempotency and delivery guarantees · Distributed transactions: 2PC and sagas · Event-driven architecture · Timeouts, retries and exponential backoff · Notification system

## Recap

- A message queue is a durable buffer: producers send now, consumers process later, and in a work queue each message goes to one consumer.
- It spares users from waiting on slow work, turns spikes into a backlog and keeps a downstream outage from failing the caller.
- Messages are hidden while in flight and deleted on ack; a crash or timeout brings them back, so delivery is at least once and consumers must be idempotent.
- Order holds only per key, processed one at a time; cap retries and send poison messages to a dead-letter queue that someone watches.
- Scale workers on backlog age, keep payloads small, and use an outbox so messages always match what was committed to the database.
