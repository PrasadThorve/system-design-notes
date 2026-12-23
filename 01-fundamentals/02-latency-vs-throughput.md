# Latency vs Throughput

## Overview

**Latency** is how long one request takes, from the moment it is sent until the response arrives. **Throughput** is how much work a system completes per unit of time, such as requests per second or megabytes per second. Think of a motorway: latency is how long one car takes to make the trip, throughput is how many cars pass per hour. Adding lanes raises throughput but doesn't make any single car faster.

## Why it matters

Users feel latency; the bill is driven by throughput. A checkout page that takes four seconds loses customers even if the servers handle thousands of requests per second. A nightly job that processes a million records cares about throughput, and nobody notices if one record takes a second.

Most design choices push these two numbers in different directions, so it helps to know which one each component is tuned for, and to set a target for both:

- **Latency target:** a percentile, for example "p99 under 300 ms" (99% of requests finish within 300 ms).
- **Throughput target:** the peak load to sustain, for example "5,000 requests per second at peak".

## How it works

```mermaid
flowchart LR
    C["Clients<br/>(arrival rate)"] --> N["Network<br/>(travel time)"]
    N --> Q["Queue<br/>(waiting time)"]
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    Q --> W3[Worker N]
    W1 --> R["Responses<br/>(completed per second)"]
    W2 --> R
    W3 --> R
```

### What makes up latency

For one request, latency is roughly the sum of three parts:

1. **Network time:** travel between client and server, including connection setup such as TCP and TLS handshakes.
2. **Queueing time:** waiting for a free worker, thread, connection or lock.
3. **Service time:** the actual work, such as running code, reading from disk or calling a database.

Under light load, queueing time is close to zero. Under heavy load, it is often the largest part.

### What limits throughput

Throughput is capped by the **bottleneck**, the slowest stage on the path. If the database can serve 2,000 queries per second, adding web servers won't push the whole system past that. Throughput is also different from **bandwidth**: bandwidth is the most a link or component *could* carry, throughput is what it actually delivers.

### How the two connect

- **Little's law:** average requests in the system = arrival rate × average time each one spends there (L = λW). A service receiving 1,000 requests per second with 50 ms latency has about 1,000 × 0.05 = 50 requests in flight at any moment. This is handy for sizing thread pools and connection pools.
- **Utilisation and queueing:** as a resource gets busier, waiting time grows sharply, not linearly. In the simplest single-server queue model (M/M/1), average time in the system = service time ÷ (1 − utilisation). At 50% busy a request takes about 2× its service time, at 90% about 10×, at 95% about 20×. Real systems differ in detail, but the shape is the same: the last few percent of utilisation cost a lot of latency.

### Percentiles, not averages

Latency is a distribution, so describe it with percentiles: **p50** (the median, a typical request), and **p95** or **p99** (the slow tail). Averages hide the tail: 98 requests at 20 ms and 2 requests at 2 s average about 60 ms, a number that matches no real request.

The tail matters more when a request **fans out**. If a page waits on 50 backend calls in parallel and each call has a 1% chance of being slow, the chance that at least one is slow is 1 − 0.99⁵⁰ ≈ 40%. A rare slow call becomes a common slow page.

## Trade-offs

| Technique | Throughput | Latency |
|---|---|---|
| Batching | Higher: fixed costs are shared across items | Higher: items wait for the batch to fill |
| Queues and background workers | Higher: spikes are smoothed, workers stay busy | Higher end to end, but the caller gets a fast reply |
| Running servers near full utilisation | Higher per server | Much higher queueing delay and a worse tail |
| Adding replicas | Higher | Lower queueing delay; service time unchanged |
| Caching | Higher: less work per request | Lower on hits; misses unchanged |
| Fanning out one request in parallel | Same or lower: more total work per request | Lower median, but exposed to the slowest call |
| Compression | Higher on bandwidth-limited links | Adds CPU time to compress and decompress |

## When to use it

- **Optimise for latency** on interactive paths: page loads, search, checkout and any API called while a user waits. Set percentile targets and keep spare capacity.
- **Optimise for throughput** for background and bulk work: batch jobs, data pipelines, log ingestion, media processing and reports. Use large batches, queues and high utilisation, since single items can wait.
- **Separate the two** when one system does both. Move slow or bulk work off the request path onto a queue, and give interactive and batch traffic separate pools or priorities so one doesn't starve the other.

## Common pitfalls

- **Reporting only the average:** the tail is where users give up and timeouts fire. Track p50, p95 and p99, and the maximum for critical paths.
- **Load tests that hide queueing:** a test client that waits for each response before sending the next request slows down whenever the server does, so the worst delays are never recorded (known as **coordinated omission**). Send load at a fixed rate and measure from when each request *should* have been sent.
- **Running too hot:** above roughly 80–90% utilisation, a small rise in traffic causes a large jump in latency. Leave headroom, and autoscale on latency or queue depth, not only on CPU.
- **Fixing the wrong number:** more servers raise throughput but won't speed up a slow query; an index or a cache will. Measure where the time goes first.
- **Ignoring physics:** light in optical fibre covers roughly 200 km per millisecond, so a round trip between two places 10,000 km apart takes at least 100 ms. No amount of throughput fixes that; only serving data closer to users does.

## Examples

- **Search API:** a p99 target of 200 ms. The team keeps servers at about 50–60% CPU at peak and caches popular queries, accepting more servers than the raw load needs.
- **Log pipeline:** agents buffer events and send them in batches every second. Each event takes a few seconds to become searchable, but each server handles far more events than it could one at a time.
- **Order placement:** the checkout API saves the order and replies right away. Emails, invoices and analytics go onto a queue for background workers.
- **Dashboard with fan-out:** a page calls 30 services. To limit the tail, it sets tight per-call timeouts, shows partial results when a call is late, and sends a backup request to another replica when the first one is slower than usual.

## Related topics

[Scalability](01-scalability.md) · [Availability, SLAs, SLOs and SLIs](03-availability-and-slos.md) · [Back-of-the-envelope estimation](06-capacity-estimation.md) · [Load balancing](../02-building-blocks/02-load-balancing.md) · [Caching](../02-building-blocks/04-caching.md) · [Message queues](../02-building-blocks/07-message-queues.md) · Timeouts, retries and exponential backoff

## Recap

- Latency is how long one request takes; throughput is how much work completes per second.
- Latency is network time plus queueing time plus service time, and queueing grows sharply as utilisation nears 100%.
- Throughput is capped by the bottleneck, and Little's law links the two: requests in flight = arrival rate × latency.
- Measure latency with percentiles, not averages; fan-out makes the slow tail matter much more.
- Batching, queues and high utilisation raise throughput at the cost of latency, so set targets for both and tune each path for the one it needs.
