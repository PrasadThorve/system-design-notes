# Back-of-the-Envelope Estimation

## Overview

**Back-of-the-envelope estimation** is a quick calculation, done with round numbers and stated assumptions, to size a system before building it: how many requests per second, how much storage, bandwidth and memory, and roughly how many servers. The goal is the right **order of magnitude**, not an exact figure. Knowing that a feature needs 50 requests per second rather than 50,000 is enough to rule whole designs in or out.

## Why it matters

Scale decides architecture. A service that fits on one database needs a very different design from one that must be split across dozens of machines, and a few minutes of arithmetic tells you which one you are building. Estimates also:

- Catch designs that can't work, such as a cache that would need 40 TB of memory, before anyone writes code.
- Prevent over-engineering: if the whole dataset fits on one disk, sharding is a cost with no benefit.
- Give a baseline for cost, capacity planning and load tests, so real measurements have something to be compared against.
- Show which resource is the bottleneck (CPU, storage, network or memory), so effort goes to the right place.

## How it works

```mermaid
flowchart LR
    A["Assumptions<br/>users · actions · sizes"] --> T["Traffic<br/>average and peak per second"]
    T --> S["Storage<br/>per day × retention × copies"]
    T --> B["Bandwidth<br/>rate × payload size"]
    T --> M["Memory<br/>hot data to cache"]
    T --> N["Servers<br/>peak ÷ capacity per server"]
    S --> C{"Sanity check<br/>does it fit?"}
    B --> C
    M --> C
    N --> C
```

### The steps

1. **Write down the assumptions:** daily active users, actions per user per day, average object size, read-to-write ratio, how long data is kept and expected growth. Every later number depends on these, so make them visible and easy to challenge.
2. **Traffic:** average requests per second = requests per day ÷ 86,400. Then apply a **peak factor** for the busiest hour, ideally from real traffic graphs; without them, state an assumption such as 2–3×. Split reads from writes, since they usually load different components.
3. **Storage:** new data per day = writes per day × size per write. Multiply by the retention period, the number of copies (replicas, backups) and an allowance for indexes and metadata.
4. **Bandwidth:** requests per second × payload size, separately for incoming and outgoing traffic. Network links are rated in bits, so multiply bytes by 8.
5. **Memory:** if a small share of items gets most of the reads, estimate the size of that hot set to see whether a cache can hold it.
6. **Servers:** peak requests per second ÷ what one server handles at the target latency (from a load test, not a guess) ÷ the utilisation you want to run at. Then add spare capacity to survive losing a server or a zone. For thread and connection pools, Little's law gives the concurrency: requests in flight = rate × latency.
7. **Sanity check:** compare each result with what one machine can do. If a number looks surprising, recheck the units before changing the design.

### Handy numbers

| Quantity | Exact | Shortcut |
|---|---|---|
| Seconds in a day | 86,400 | ≈ 10⁵ (rates come out about 14% low, fine for estimates) |
| Seconds in a 30-day month | 2,592,000 | ≈ 2.5 million |
| Seconds in a year | 31,536,000 | ≈ 3 × 10⁷ (close to π × 10⁷) |
| 1 million requests per day | ≈ 11.6 per second | ≈ 12 per second |
| 1 billion requests per day | ≈ 11,600 per second | ≈ 12,000 per second |
| Powers of two | 2¹⁰ = 1,024 | KB, MB, GB, TB, PB ≈ 10³, 10⁶, 10⁹, 10¹², 10¹⁵ bytes |
| 1 Gbps link | 125 MB/s | 10 Gbps ≈ 1.25 GB/s |

Rough latencies help too. Exact values change with hardware, so remember the gaps rather than the digits: reading main memory takes about 100 ns, a small random read from an SSD is on the order of 100 µs, a random read from a spinning disk takes several milliseconds, and a network round trip between the US and Europe about 150 ms.

### A worked example: photo sharing

Assumptions: 10 million daily active users, each viewing 50 photos a day; 10% upload one photo a day; originals average 2 MB and views serve a resized copy of about 200 KB; photos are kept forever in 3 copies; peak traffic is 3× the average.

| Quantity | Arithmetic | Result |
|---|---|---|
| Reads | 10M × 50 = 500M per day ÷ 86,400 | ≈ 5,800/s average, ≈ 17,000/s at peak |
| Writes | 1M per day ÷ 86,400 | ≈ 12/s average, ≈ 35/s at peak |
| New storage | 1M × 2 MB | 2 TB/day, ≈ 730 TB/year, ≈ 2.2 PB/year with 3 copies |
| Peak outgoing bandwidth | 17,000 × 200 KB | ≈ 3.4 GB/s ≈ 27 Gbps |

What the numbers say: writes are tiny, storage grows by petabytes a year (object storage, not a database), and serving images is the heavy part (a CDN in front).

## Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Round numbers (powers of ten) | Fast mental maths, easy for others to follow | Errors of 10–20% per step can stack up |
| Pessimistic assumptions | Headroom for surprises and growth | Paying for capacity that may sit idle |
| Optimistic assumptions | Cheaper, simpler first design | Outages or a rushed redesign if traffic beats the guess |
| Sizing for the average | Lower cost | Fails at the daily peak or during a spike |
| Sizing for the peak | Survives busy hours and planned events | Idle capacity off-peak, unless it autoscales |
| Estimating from first principles | Works before any system exists | Rests on guesses; replace with measurements later |
| Detailed spreadsheet model | Captures more factors | Slower, and precise-looking numbers can hide weak assumptions |

## When to use it

- **At the start of a design**, before choosing databases, caches or a sharding scheme, to learn which parts face real scale.
- **Comparing options**, such as "can one database hold this?" or "is a cache worth it?".
- **Before launches and planned events**, and in regular capacity and cost planning.
- **Reviewing a proposal**, to check whether its numbers add up.
- **Not as a replacement for measurement:** once the system runs, load tests and production metrics win. Skip detailed estimates when the load is obviously tiny.

## Common pitfalls

- **Designing for the average:** traffic has daily peaks and sudden spikes. Size for the peak, or for what autoscaling can reach in time.
- **Forgetting multipliers:** replicas, backups, indexes, metadata, logs and growth can turn 1 TB of raw data into several terabytes of disk.
- **Mixing units:** bits vs bytes (a 1 Gbps link moves 125 MB/s, not 1 GB/s), per day vs per second, KB (1,000 bytes) vs KiB (1,024 bytes).
- **False precision:** "11,574.07 requests per second" suggests accuracy that isn't there. Round to one or two significant figures.
- **Hidden assumptions:** a number without its assumptions can't be checked. Write them next to the result.
- **Ignoring fan-out:** one user request can trigger many internal calls and database queries. Estimate load per component, not only at the front door.
- **Assuming linear scaling:** shared databases, locks and coordination mean 10× the servers rarely gives 10× the capacity.
- **Never revisiting:** compare the estimate with real metrics after launch, and update the assumptions.

## Examples

- **Chat service:** 50 million daily users sending 40 messages each is 2 billion messages a day, about 23,000 per second on average and roughly 46,000 at a 2× peak. At about 100 bytes per message that is 200 GB a day, about 73 TB a year before replication: a write-heavy store that will need partitioning.
- **API fleet sizing:** peak load is 20,000 requests per second, and a load test shows one instance handles 800 at the target p99 latency. Running at 60% utilisation needs 20,000 ÷ (800 × 0.6) ≈ 42 instances. To survive losing one of three zones, the other two must carry the full load, so the plan is 42 × 3 ÷ 2 = 63.
- **Product cache:** a store has 5 million products and most views go to the top 20%. Caching those 1 million at about 10 KB each needs about 10 GB, which one cache node holds easily, plus a replica for availability.
- **Log pipeline:** 2,000 servers each send 100 log lines per second of about 500 bytes, so 100 MB/s (0.8 Gbps) comes in, or about 8.6 TB a day. Keeping 30 days in 2 copies needs about 520 TB, so retention and compression matter more than ingest speed.

## Related topics

[Latency vs throughput](02-latency-vs-throughput.md) · [Scalability](01-scalability.md) · [Availability, SLAs, SLOs and SLIs](03-availability-and-slos.md) · [Caching strategies and eviction policies](../02-building-blocks/04-caching.md) · [Content delivery networks (CDN)](../02-building-blocks/05-cdn.md) · [Object storage](../02-building-blocks/11-object-storage.md) · [Sharding and partitioning](../03-data-and-storage/04-sharding.md) · [Replication](../03-data-and-storage/03-replication.md)

## Recap

- Back-of-the-envelope estimation sizes a system with round numbers and written-down assumptions; the aim is the right order of magnitude.
- Work from assumptions to traffic (average and peak), then storage, bandwidth, memory and server count.
- Divide daily totals by 86,400 (≈ 10⁵) to get per-second rates, and size for the peak, not the average.
- Remember the multipliers (replicas, indexes, retention, growth) and keep bits, bytes and time units straight.
- Use estimates to choose between designs early, then replace them with load tests and production metrics.
