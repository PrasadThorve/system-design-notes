# Sharding and Partitioning

## Overview

**Partitioning** splits one large dataset into smaller pieces, each holding a subset of the rows or keys. **Sharding** is partitioning across machines: each piece, a **shard**, lives on its own node and serves its own share of the reads, writes and storage. A **partition key** (or shard key) decides which shard each record belongs to, and a routing step sends each request to that shard. Shards are usually replicated too, so each one is a small replica set of its own. Splitting rows this way is **horizontal partitioning**; **vertical partitioning** splits columns or whole tables apart instead, such as moving one feature's tables to a separate database.

## Why it matters

- **Writes and data outgrow one machine.** Read replicas spread reads, but every replica still stores the full dataset and one leader still takes every write. Sharding divides both.
- **Smaller pieces are easier to run.** Each shard has smaller indexes that fit in memory, and backups, restores and index builds run on a fraction of the data, in parallel.
- **Failures stay contained.** When one shard is down, only the records on that shard are affected.
- **It is hard to undo.** The partition key shapes every query, and changing it later means moving most of the data. Queries, joins and transactions that span shards get slower or need extra machinery.

## How it works

```mermaid
flowchart LR
    A["App servers"] -->|"get orders for user 42"| R["Router<br/>user_id → shard"]
    M[("Shard map<br/>in a config store")] -.->|"cached copy"| R
    R -.-> S1["Shard 1<br/>primary + replicas"]
    R -->|"user 42 lives here"| S2["Shard 2<br/>primary + replicas"]
    R -.-> S3["Shard 3<br/>primary + replicas"]
```

### Choosing the partition key

- **Many distinct values**, so the data can keep being split into smaller pieces. `user_id` or `tenant_id` often fits; a country code or a status field doesn't.
- **Even spread of data and traffic**, not just of row counts. A few very active keys can overload a shard that holds an average number of rows.
- **Present in most queries**, so a request goes to one shard instead of all of them.
- **Keeps related data together**, such as a customer's orders on the same shard as the customer.

### Range partitioning

- Each shard owns a contiguous range of keys, such as `A–F` and `G–M`, and a shard map records the boundaries.
- Range scans are cheap, because keys between two values sit on one shard or a few neighbouring ones.
- Ranges split as they grow and move between nodes. CockroachDB splits a range once it passes 512 MiB, and also splits by load; MongoDB's ranged sharding moves ranges of the shard key between shards.
- The risk is keys that only ever increase, such as timestamps or auto-increment IDs: every new write lands in the last range, so one shard does all the work.

### Hash partitioning

- Hash the key and give each shard a range of hash values. Neighbouring keys land on different shards, so data and writes spread evenly, even for sequential keys.
- The cost: a range query over the original key has to ask every shard.
- Cassandra hashes the partition key with Murmur3 by default (`Murmur3Partitioner`), and its docs warn that the partitioner can't be changed without reloading all data.
- **Compound keys** give both: hash the first part to pick the partition and sort the rest inside it. In Cassandra, `PRIMARY KEY ((sensor_id), reading_time)` keeps each sensor's readings together, in time order.
- Don't assign shards with `hash(key) mod number_of_nodes`: changing the node count moves almost every key. Use many fixed logical partitions or consistent hashing.
- CockroachDB's **hash-sharded indexes** apply the same idea to sequential keys: a hidden column computed from a hash spreads inserts over buckets (16 in its examples). Scans over a range of keys must then read every bucket and merge the results.

### Directory-based partitioning

- A lookup table maps each key, or each group of keys such as a tenant, to a shard. Any placement is possible: a big customer can get its own shard, and a tenant moves by copying its data and changing one entry.
- The directory becomes a critical dependency on every request. Keep it small, replicated and cached by the routers.

### Routing requests

- **Client-side:** a library holds the shard map and connects straight to the right shard.
- **Routing tier:** a proxy looks up the shard and forwards the request, so clients stay simple. MongoDB's `mongos` routers do this, and the cluster's metadata lives on its config servers.
- **Any node:** every node knows the layout and forwards requests for keys it doesn't own, as Cassandra's coordinator nodes do.
- A query with the partition key goes to one shard. A query without it is **scatter-gather**: it goes to every shard and is as slow as the slowest reply.

### Secondary indexes

- **Local index:** each shard indexes only its own rows. Writes stay on one shard, but a lookup by the indexed field must ask every shard.
- **Global index:** the index itself is partitioned by the indexed value, so a lookup reads one index shard. A write may now touch several shards, so global indexes are often updated asynchronously and can lag behind the data.

### Rebalancing

- **Many fixed logical partitions:** create far more partitions than nodes, such as 256 on 8 nodes, and move whole partitions as nodes join. The count is chosen up front: Elasticsearch fixes an index's number of primary shards (1 by default) when the index is created, and changing it later needs the split API, which only multiplies the count and needs a read-only index, or a full reindex.
- **Split as data grows:** ranges split when they get large and move to emptier nodes. MongoDB's balancer moves ranges when two shards' data for a collection differs by three times the range size, which is 384 MB with the default 128 MB ranges.
- A live move copies the data, catches up on writes made during the copy, switches routing, then deletes the old copy. Throttle it so normal traffic doesn't suffer.

### Work that spans shards

- **Joins:** run the query on each shard and combine the results in the application, or denormalize so one shard can answer.
- **Transactions:** a single shard can use local transactions; several shards need two-phase commit or a saga.
- **IDs and uniqueness:** per-shard auto-increment IDs collide, so generate IDs that are unique across shards. Enforce a global unique field, such as an email address, with a separate table partitioned by that field.

## Trade-offs

| | Range | Hash | Directory |
|---|---|---|---|
| Range scans on the key | One or a few shards | Every shard | Depends on placement |
| Spread of data and writes | Only if keys arrive spread out | Even, including sequential keys | As even as the placement you choose |
| Sequential keys | Hotspot on the last range | Spread out | Hotspot unless placed with care |
| Adding capacity | Split and move ranges | Move logical partitions or use consistent hashing | Move entries one at a time |
| Routing state | Range boundaries | Hash function and partition map | A lookup table that must stay available |
| Typical systems | CockroachDB, MongoDB ranged sharding | Cassandra, DynamoDB, MongoDB hashed sharding | Multi-tenant apps that place tenants themselves |

## When to use it

- **When one node can't keep up** with the write rate or hold the data, after vertical scaling, read replicas, caching and archiving old data. Estimate growth early, because resharding under pressure is risky.
- **Multi-tenant SaaS:** shard by tenant, so each tenant's queries stay on one shard and large tenants can be isolated.
- **Data residency:** keep each region's users on shards in that region.
- **Prefer built-in sharding** in the database, or a sharding layer for it, over routing logic written into the application.
- **Not needed** when the data fits comfortably on one well-sized machine. The complexity is paid on every query.

## Common pitfalls

- **Low-cardinality keys:** with few distinct values, the data can't be split further. MongoDB calls a range that has grown too big but can't be split a **jumbo** chunk; the usual cause is many documents sharing one shard key value.
- **Monotonic keys with range partitioning:** timestamps or auto-increment IDs send every insert to one shard while the others sit idle.
- **Hot keys:** one popular key can exceed what a shard can serve. DynamoDB, for example, designs each partition for at most 3,000 read units and 1,000 write units per second. Split the key with a suffix (`post:123#7`) and read every suffix, or cache it.
- **Queries without the partition key:** each one loads every shard, and its latency is set by the slowest shard.
- **A key you can't change:** MongoDB can reshard a collection to a new shard key since version 5.0, but that still rewrites the whole collection, and many systems offer no such command at all.
- **Uneven growth:** tenants and users grow at different rates. Watch size and traffic per shard, not only totals.
- **Backups per shard:** backing up shards separately doesn't give one consistent point in time across all of them.

## Examples

- **Multi-tenant SaaS:** a directory maps each `tenant_id` to one of 16 PostgreSQL shards. Small tenants share shards; a tenant that grows to a fifth of all traffic is copied to its own shard and switched over by changing one directory entry.
- **Chat messages:** messages are partitioned by `(conversation_id, month)` and sorted by time inside each partition. Recent history for a conversation reads one partition, and the month in the key stops a busy conversation's partition from growing forever.
- **Daily orders in a key-value store:** a table keyed by order date sends each day's writes to one partition. Adding a suffix from 1 to 200 to the key spreads them out, which the DynamoDB docs call write sharding; reading a whole day then means querying all 200 keys and merging.

## Related topics

[Scalability: vertical vs horizontal scaling](../01-fundamentals/01-scalability.md) · [Back-of-the-envelope estimation](../01-fundamentals/06-capacity-estimation.md) · [CAP theorem and PACELC](../01-fundamentals/04-cap-and-pacelc.md) · [Consistent hashing](../02-building-blocks/09-consistent-hashing.md) · [Unique ID generation](../02-building-blocks/10-unique-id-generation.md) · [SQL vs NoSQL](01-sql-vs-nosql.md) · [Database indexing: B-trees and LSM trees](02-indexing.md) · [Replication](03-replication.md) · [Transactions, ACID and isolation levels](05-transactions-and-isolation.md) · Denormalization and read models · Search and inverted indexes · Distributed transactions: 2PC and sagas

## Recap

- Sharding splits data across machines by a partition key, so writes, storage and reads all scale out; each shard is usually replicated as well.
- The partition key matters most: it needs many values, an even spread of traffic, and a place in most queries.
- Range partitioning keeps scans cheap but turns sequential keys into hotspots; hash partitioning spreads load but scatters range queries.
- Plan rebalancing from the start with many logical partitions, splitting ranges or a directory, never `hash mod N` on physical nodes.
- Queries, joins, transactions and unique constraints that span shards cost more, so shard only when one node truly can't keep up.
