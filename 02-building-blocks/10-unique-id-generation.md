# Unique ID Generation

## Overview

Every record needs an ID that no other record will ever share. On one database, an auto-increment column handles it. Once writes are spread over many servers or shards, the IDs must still be unique, but there is no longer one place that can hand out the next number on every insert. The main options are a **central counter**, **blocks of IDs** handed out in advance, **random IDs** (UUIDv4), and **time-ordered IDs** that combine a timestamp with something unique to each generator (Snowflake-style IDs, UUIDv7, ULID).

## Why it matters

- **IDs last forever.** They end up in primary keys, foreign keys, URLs, logs and other teams' databases. Changing the format later means a long migration.
- **One counter doesn't scale out.** Two shards that each count from 1 produce the same IDs. A single shared counter turns every insert into a call to one node, which is both a bottleneck and a single point of failure.
- **Order is useful.** IDs that grow with time let you page through "newest first" by ID and keep B-tree inserts at the right-hand end of the index. Random keys land anywhere in the index, which spreads writes over many pages and hurts caching.
- **Size adds up.** A 64-bit ID fits in a `BIGINT`. A 128-bit UUID is twice as large in every index and every foreign key that points at it.
- **IDs leak information.** Sequential IDs reveal how many orders or users you have, and let anyone walk through records by counting.
- **The catch:** no scheme is short, sorted, coordination-free and unguessable all at once. You pick the properties you need.

## How it works

```mermaid
flowchart LR
    subgraph ID["Snowflake-style 64-bit ID, most significant bit first"]
        B1["1 bit<br/>sign, always 0"] --- B2["41 bits<br/>milliseconds since a custom epoch"] --- B3["10 bits<br/>generator ID"] --- B4["12 bits<br/>sequence within the millisecond"]
    end
    REG["Config or coordinator<br/>assigns generator IDs"] -.->|"once, at startup"| B3
    CLK["Local clock"] -.->|"read for every ID"| B2
```

With this split, 41 bits of milliseconds last 2^41 ms ≈ 2.2 × 10^12 ms ≈ 69.7 years from the chosen epoch. 10 bits allow 1,024 generators, and 12 bits allow 4,096 IDs per millisecond per generator, about 4.1 million per second.

### Central counter

- **Database sequence or auto-increment:** compact, increasing and simple. Every insert depends on that one database.
- **Ticket server:** a dedicated database whose only job is handing out numbers. Flickr described this in 2010: each request writes to a one-row MySQL table with `REPLACE INTO` and reads back `LAST_INSERT_ID()`. To avoid a single point of failure they ran two servers, one issuing odd numbers and one even, by setting `auto_increment_increment` to 2 and `auto_increment_offset` to 1 and 2. The two counters drift apart, so IDs stay unique but are no longer in strict time order.
- MySQL documents those two variables as intended for circular (source-to-source) replication. They apply to every `AUTO_INCREMENT` column on the server, not to one table.

### Blocks of IDs

- A central store hands each app server a range, say 1,000 IDs at a time. The server issues them from memory and asks for a new block when it runs out, so the store sees one request per 1,000 IDs.
- A crash throws away the rest of a block, leaving gaps. IDs from different servers interleave, so order is only rough.

### Random IDs: UUIDv4

- 128 bits, of which 122 are random; the other 6 mark the version and variant. Any process can create one without asking anyone.
- **Collision odds:** with n IDs, the chance of any collision is about n² / 2^123. A one-in-a-billion chance needs n² ≈ 10^-9 × 2^123 ≈ 1.06 × 10^28, so n ≈ 10^14, about 100 trillion IDs.
- The costs are size (16 bytes, or 36 characters as text) and random index positions. The odds also hold only with a good random source.

### Time-ordered IDs

- **Snowflake (Twitter, 2010):** a 64-bit ID made of a timestamp, a worker number and a sequence number. Twitter's announcement says IDs are "roughly sortable" (k-sorted, aiming for within about a second) and that worker numbers were chosen at startup through ZooKeeper. The bit split in the diagram is the common one; Discord documents the same shape as a 42-bit timestamp, 5-bit worker ID, 5-bit process ID and 12-bit increment, with an epoch at the start of 2015.
- **Generating one:** read the clock. If it is the same millisecond as the last ID, increment the sequence, and if the sequence passes 4,095, wait for the next millisecond. If it is a new millisecond, reset the sequence to 0. If the clock is *behind* the last timestamp, wait or fail; never issue an ID. Then join the fields with bit shifts.
- **UUIDv7 (RFC 9562, May 2024, which replaced RFC 4122):** a 48-bit Unix timestamp in milliseconds, then the version and variant bits, then 74 random bits. It sorts by creation time to the millisecond and needs no generator IDs, at 128 bits. The RFC recommends v7 over the older time-based v1 and v6, and describes optional ways to keep IDs in order within one millisecond. PostgreSQL 18 includes a `uuidv7()` function.
- **ULID:** a 48-bit millisecond timestamp plus 80 random bits, written as 26 characters of Crockford's Base32, so the string form sorts by time. IDs made in the same millisecond are in random order unless the library offers a monotonic mode.
- **MongoDB ObjectId:** 12 bytes: a 4-byte timestamp in seconds, a 5-byte random value fixed per process, and a 3-byte counter that starts at a random value.

## Trade-offs

| | Auto-increment | Ticket server or blocks | UUIDv4 | Snowflake-style | UUIDv7 or ULID |
|---|---|---|---|---|---|
| Size | 8 bytes | 8 bytes | 16 bytes | 8 bytes | 16 bytes |
| Coordination | Every insert hits one database | One call per ID or per block | None | Generator ID set once | None |
| Ordered by time | Increasing, as issued | Roughly | No | Roughly | Roughly, to the millisecond |
| Index inserts | At the end | Mostly at the end | Random positions | Mostly at the end | Mostly at the end |
| Reveals | Volume and order | Volume and order | Nothing | Creation time, generator | Creation time |
| Main risk | Bottleneck, single point of failure | Allocator outage, gaps | Bigger indexes, weak randomness | Clock going backwards, reused generator IDs | Clock going backwards |
| Good fit | One database | Moderate scale on SQL | IDs made on clients, merging datasets | High-volume 64-bit keys | Default for new distributed keys |

## When to use it

- **One database:** use its sequence or auto-increment. Don't build an ID service you don't need yet.
- **Many writers, 64-bit keys required:** a Snowflake-style scheme, with a reliable way to hand out generator IDs.
- **Many writers, 128 bits acceptable:** UUIDv7. It sorts well in indexes and needs no generator IDs.
- **IDs made on phones, browsers or offline devices,** or data merged from many sources: UUIDv7 or UUIDv4, which any client can create safely.
- **Gapless numbering** (invoice numbers, say): none of the distributed schemes give it. Use one counter updated inside the same transaction as the record.
- **Not as a secret:** an ID tells you which record, not who may see it. RFC 9562 warns against assuming UUIDs are hard to guess. Check permissions on every request, and use a separate random token for unlisted links.

## Common pitfalls

- **Clock moving backwards:** an NTP correction or VM migration can rewind the clock and repeat timestamps. The generator must remember its last timestamp and wait or refuse.
- **Two generators with the same ID:** autoscaling, copied config or a restarted container reusing a slot gives duplicates that look valid. Lease generator IDs and expire the lease.
- **64-bit IDs in JavaScript:** a JavaScript `Number` is exact only up to 2^53. A Snowflake-style ID passes that once the timestamp reaches 2^31 ms, about 25 days after the epoch. Send IDs as strings in JSON; Discord's API does this for that reason.
- **Using 1970 as the epoch:** 41 bits of milliseconds from 1970 run out in 2039. Pick an epoch near launch.
- **Random UUIDs as clustered keys:** in databases that store rows in primary-key order, such as MySQL's InnoDB, random keys scatter inserts across the table. Prefer time-ordered IDs.
- **Storing UUIDs as text:** 36 characters instead of 16 bytes doubles index size. Use the native `uuid` or binary type.
- **Treating ID order as event order:** across machines, clocks differ, so time-ordered IDs are only roughly ordered. Don't use them to decide which of two writes happened first.
- **Weak randomness:** seeding from the time, or cloning a VM with its generator state, breaks the collision maths. Use the operating system's secure random source.

## Examples

- **Sharded order service:** each instance leases a generator ID from a coordination store at startup and creates 64-bit Snowflake-style order IDs locally. Orders sort roughly by time, and no database is touched to get an ID.
- **IDs inside each shard:** Instagram's engineering blog describes making IDs inside PostgreSQL with a PL/pgSQL function: 41 bits of milliseconds, 13 bits of logical shard ID and a 10-bit sequence, so 1,024 IDs per shard per millisecond. The shard can be read straight from the ID. They wrote that a separate Snowflake service came closest to their needs but added moving parts.
- **Offline drafts in a mobile app:** the app creates a UUIDv7 for each draft and sends it on upload. If the upload is retried, the server sees the same ID and doesn't create a duplicate.
- **Public API:** a service with 64-bit IDs returns them as strings in JSON, so browser clients don't silently round them.

## Related topics

[Consistent hashing](09-consistent-hashing.md) · [Message queues](07-message-queues.md) · [Back-of-the-envelope estimation](../01-fundamentals/06-capacity-estimation.md) · [Stateless vs stateful services](../01-fundamentals/07-stateless-vs-stateful.md) · [Sharding and partitioning](../03-data-and-storage/04-sharding.md) · [Database indexing: B-trees and LSM trees](../03-data-and-storage/02-indexing.md) · Idempotency and delivery guarantees · Time, clocks and ordering · URL shortener

## Recap

- Distributed systems need IDs that are unique without a central counter on every insert.
- Central counters and ID blocks are simple and compact, but depend on one allocator and drift out of order.
- UUIDv4 needs no coordination and almost never collides, but is large and scatters index writes.
- Snowflake-style IDs and UUIDv7 put the timestamp first, so they sort roughly by time and insert well into indexes.
- Guard against clocks moving backwards, reused generator IDs and 64-bit precision loss in JavaScript, and never treat an ID as a secret.
