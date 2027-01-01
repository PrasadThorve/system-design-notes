# System Design Notes

Concise, practical notes on system design: core concepts, building blocks, trade-offs and real-world architectures.

Each note explains one idea in plain language, shows how it works with a diagram where it helps, and focuses on the trade-offs that drive real design decisions.

## How each note is organised

| Section | What it covers |
|---|---|
| **Overview** | The idea in two or three lines |
| **Why it matters** | The problem it solves |
| **How it works** | The mechanics, with a diagram where useful |
| **Trade-offs** | What you gain and what you give up |
| **When to use it** | Where it fits, and where it doesn't |
| **Common pitfalls** | Mistakes that show up in real systems |
| **Recap** | The key points, for quick review |

## Contents

### 01 · Fundamentals
- [Scalability: vertical vs horizontal scaling](01-fundamentals/01-scalability.md)
- [Latency vs throughput](01-fundamentals/02-latency-vs-throughput.md)
- [Availability, SLAs, SLOs and SLIs](01-fundamentals/03-availability-and-slos.md)
- [CAP theorem and PACELC](01-fundamentals/04-cap-and-pacelc.md)
- [Consistency models](01-fundamentals/05-consistency-models.md)
- [Back-of-the-envelope estimation](01-fundamentals/06-capacity-estimation.md)
- [Stateless vs stateful services](01-fundamentals/07-stateless-vs-stateful.md)

### 02 · Building Blocks
- [DNS](02-building-blocks/01-dns.md)
- [Load balancing](02-building-blocks/02-load-balancing.md)
- [Reverse proxy and API gateway](02-building-blocks/03-reverse-proxy-and-api-gateway.md)
- [Caching strategies and eviction policies](02-building-blocks/04-caching.md)
- [Content delivery networks (CDN)](02-building-blocks/05-cdn.md)
- [Rate limiting algorithms](02-building-blocks/06-rate-limiting.md)
- [Message queues](02-building-blocks/07-message-queues.md)
- [Pub/sub and event streaming](02-building-blocks/08-pub-sub-and-event-streaming.md)
- [Consistent hashing](02-building-blocks/09-consistent-hashing.md)
- [Unique ID generation](02-building-blocks/10-unique-id-generation.md)
- [Object storage](02-building-blocks/11-object-storage.md)

### 03 · Data and Storage
- [SQL vs NoSQL](03-data-and-storage/01-sql-vs-nosql.md)
- [Database indexing: B-trees and LSM trees](03-data-and-storage/02-indexing.md)
- [Replication](03-data-and-storage/03-replication.md)
- [Sharding and partitioning](03-data-and-storage/04-sharding.md)
- [Transactions, ACID and isolation levels](03-data-and-storage/05-transactions-and-isolation.md)

### 04 · Distributed Systems
_Coming soon_

### 05 · Reliability and Operations
_Coming soon_

### 06 · Case Studies
_Coming soon_

### 07 · AI Systems
_Coming soon_

See the [roadmap](ROADMAP.md) for the full list of planned topics.

### Quick revision notes
- [Short notes on core concepts](system-design-interview-an-insiders-guide/): brief notes for fast review

## Contributing

New notes are added regularly. If you spot a mistake or have a suggestion, feel free to open an issue.

## License

Licensed under the [Apache License 2.0](LICENSE).
