# Database Indexing: B-trees and LSM Trees

## Overview

An **index** is an extra, sorted structure that lets a database find rows by a column's value without reading the whole table. It trades write work and disk space for fast lookups. Two designs sit under most storage engines: **B-trees**, which keep sorted keys in fixed-size pages and change them in place, and **LSM trees** (log-structured merge trees), which collect writes in memory, write them out as sorted files and merge those files in the background. B-trees favour fast, predictable reads; LSM trees favour high write rates.

## Why it matters

- **Without an index, a lookup is a full scan.** Its cost grows with the table. With a B-tree it stays at a few page reads, whether the table holds a thousand rows or a billion.
- **Every index slows down writes.** An insert or update must change the table and every index on it, and each index takes disk space and memory.
- **The engine shapes the workload it handles well.** Read-heavy business data and write-heavy logs, metrics and event streams want different structures underneath.

## How it works

```mermaid
flowchart TB
    subgraph BT["B-tree: find the page, change it in place"]
        direction TB
        R["Root page<br/>separator keys 40 · 80<br/>(leaves are linked in key order)"] --> P1["Leaf page<br/>keys 1–39 → rows"]
        R --> P2["Leaf page<br/>keys 40–79 → rows"]
        R --> P3["Leaf page<br/>keys 80–120 → rows"]
    end
    subgraph LSM["LSM tree: append now, merge later"]
        direction LR
        W["Write"] --> WAL["Write-ahead log<br/>(on disk, for recovery)"]
        W --> MT["Memtable<br/>(sorted, in memory)"]
        MT -->|"flush when full"| L0["Level 0<br/>newest sorted files"]
        L0 -->|"compaction"| LV1["Level 1<br/>about 10× larger"]
        LV1 -->|"compaction"| LV2["Level 2<br/>about 10× larger"]
    end
```

### What an index holds

- **Keys in sorted order, each with a way to reach the row.** Sorting is what makes both exact lookups and ranges (`BETWEEN`, `>`, `ORDER BY`) cheap.
- **Clustered vs secondary:** InnoDB (MySQL) stores the rows themselves inside the primary key index, the **clustered index**. Each secondary index entry holds the primary key columns, so a lookup by a secondary index searches two trees, and a long primary key makes every secondary index bigger. PostgreSQL keeps rows in a separate heap, and every index points into it.
- **Composite indexes** such as `(customer_id, created_at)` sort by the first column, then the second. They are most efficient when the query constrains the leading (leftmost) columns, so `WHERE created_at > ...` alone can't use this index well.
- **Covering indexes:** when the index holds every column a query needs, the table is skipped. In PostgreSQL, `CREATE INDEX ON orders (customer_id) INCLUDE (status)` adds `status` as payload that isn't searched on but enables an **index-only scan**. That scan still visits table pages that the visibility map doesn't mark as all-visible.

### B-trees

- **Pages:** the tree is made of fixed-size pages, 8 kB by default in PostgreSQL and 16 KB in InnoDB. Internal pages hold separator keys and pointers to child pages; leaf pages hold the keys and row references. In the common B+tree form, leaves link to their neighbours, so a range scan walks along them in order.
- **Shallow trees:** a page holds a few hundred entries, so the tree fans out fast. At 500 entries per page, three levels reach 500³ = 125 million keys. The upper levels stay cached, so a lookup is often one or two disk reads.
- **Writes in place:** find the right leaf and change it. A full page **splits** in two and its parent gains a key. The change is first recorded in a write-ahead log (the redo log in InnoDB), so a crash halfway through a split can be repaired.
- **Key order matters:** increasing keys are added at the right-hand edge of the tree. Random keys, such as UUIDv4, land on random leaves, causing more splits, half-empty pages and a colder cache.

### LSM trees

- **Write path:** append the change to a write-ahead log for crash recovery and insert it into the **memtable**, a sorted structure in memory (a skip list by default in RocksDB). No page on disk is read or rewritten.
- **Flush:** when the memtable fills, it is written out as an immutable sorted file (an **SSTable**). In RocksDB these land in level 0, which holds the newest data.
- **Compaction:** background jobs merge sorted files, keep only the newest version of each key and drop deleted data. **Leveled** compaction keeps each level about 10× larger than the one before (RocksDB's default multiplier), and below level 0 no two files in a level overlap in key range. **Size-tiered** compaction merges files of similar size: less rewriting, but more files to check per read and more free disk space needed. Cassandra uses size-tiered by default and recommends its newer unified strategy for new workloads.
- **Read path:** check the memtable, then the files from newest to oldest, and stop at the first match. A **Bloom filter** per file answers "definitely not here" for most files; at 10 bits per key, RocksDB's filter gives about a 1% false-positive rate.
- **Deletes** write a marker called a **tombstone**, and the data disappears only when compaction reaches it. Cassandra keeps tombstones for `gc_grace_seconds`, 864,000 seconds (10 days) by default, so a replica that missed the delete can't bring the data back.

### Three costs to balance

- **Write amplification:** bytes written to storage divided by bytes written to the database.
- **Read amplification:** disk reads needed per query.
- **Space amplification:** size of the files on disk divided by the size of the data.

No engine keeps all three low at once. B-trees pay in page rewrites and fragmentation; LSM trees pay in compaction and in reads that may touch several files.

## Trade-offs

| | B-tree | LSM tree |
|---|---|---|
| Write path | Read the leaf page, change it in place | Append to log and memtable; sorted files written in sequence |
| Write cost | Random page writes; a small change rewrites a whole page | Cheap up front; compaction rewrites data again later |
| Point reads | One root-to-leaf path, predictable | Memtable plus several files; Bloom filters skip most |
| Range scans | Walk linked leaves in order | Merge sorted runs from several levels |
| Space | Pages left partly empty by splits | Compresses well; old versions and tombstones linger until compaction |
| Latency | Steady | Spikes or write stalls when compaction falls behind |
| Typical engines | PostgreSQL, MySQL InnoDB, SQL Server, SQLite | RocksDB, LevelDB, Cassandra, HBase |

## When to use it

- **B-tree** as the default for transactional data with mixed reads and writes, range queries, unique constraints and a need for steady latency.
- **LSM tree** for write-heavy data that is mostly appended: events, metrics, time series, message history and high-ingest key-value stores.
- **Index what your frequent queries filter, join and sort on.** In a composite index, put the columns tested for equality first and the range or sort column last.
- **Skip indexes** on small tables, on columns with few distinct values (a status flag) unless a partial index covers the rare value, and on tables that are written far more than they are read.
- **Other index types** fit other queries. In PostgreSQL, GIN suits `jsonb`, arrays and full-text search, and BRIN suits very large tables whose values follow the physical order, such as an append-only log keyed by time.

## Common pitfalls

- **Too many indexes:** each one slows every write and competes for memory. Find unused ones (in PostgreSQL, `idx_scan` in `pg_stat_user_indexes`) and drop them.
- **Wrong column order:** an index on `(created_at, user_id)` doesn't help `WHERE user_id = ?`.
- **Hiding the column in an expression:** `WHERE lower(email) = ?` can't use a plain index on `email`; create an expression index on `lower(email)`. `LIKE '%term'` can't use a B-tree at all; use a full-text or trigram index.
- **Locking a busy table:** in PostgreSQL, a normal `CREATE INDEX` blocks writes until it finishes. `CREATE INDEX CONCURRENTLY` doesn't, but it scans the table twice, can't run inside a transaction, and leaves an invalid index behind if it fails, so drop that and retry.
- **Random clustered keys:** UUIDv4 primary keys in InnoDB scatter inserts across the table itself. Prefer time-ordered IDs.
- **Ignoring compaction:** when an LSM engine's compaction falls behind, reads touch more files and writes get throttled. Delete-heavy, queue-like tables pile up tombstones that every range read must skip.
- **Assuming the index is used:** the planner may choose a full scan when a query matches a large share of rows. Check with `EXPLAIN`.

## Examples

- **Customer order history:** "this customer's orders, newest first" uses an index on `(customer_id, created_at DESC)`. Adding `INCLUDE (status, total)` lets the list page come from the index alone.
- **Case-insensitive login:** a unique index on `lower(email)` both blocks duplicate sign-ups and serves the lookup.
- **Sensor metrics:** an LSM-based store takes a steady stream of writes as sequential appends. Time-window compaction groups data by time, so expiring old readings removes whole files instead of rewriting them.
- **Adding an index in production:** the team builds it with `CONCURRENTLY` during a quiet hour, checks it is valid, then confirms with `EXPLAIN` that the slow query now uses it.

## Related topics

[SQL vs NoSQL](01-sql-vs-nosql.md) · [Unique ID generation](../02-building-blocks/10-unique-id-generation.md) · [Caching strategies and eviction policies](../02-building-blocks/04-caching.md) · [Latency vs throughput](../01-fundamentals/02-latency-vs-throughput.md) · [Replication](03-replication.md) · [Sharding and partitioning](04-sharding.md) · [Transactions, ACID and isolation levels](05-transactions-and-isolation.md) · Search and inverted indexes · Bloom filters

## Recap

- An index is a sorted structure that turns a full scan into a few page reads, paid for with slower writes and extra space.
- B-trees keep keys in fixed-size pages, update them in place and give steady reads and efficient range scans.
- LSM trees log writes, buffer them in memory and merge sorted files in the background, which suits heavy write traffic.
- Every engine balances write, read and space amplification; compaction strategy and Bloom filters are the main LSM levers.
- Index the columns frequent queries filter and sort on, in the right order, and check with `EXPLAIN` that the index is used.
