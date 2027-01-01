# SQL vs NoSQL

## Overview

**SQL databases** (relational databases) store data in tables of rows and columns with a schema that the database enforces. They link tables through keys, answer queries written in SQL, and run ACID transactions across many rows and tables. **NoSQL** is a loose label for databases built on other data models: key-value, document, wide-column or graph. Most of them give up joins and some transactional guarantees in return for a flexible schema and easy partitioning across many machines. The useful question is not "SQL or NoSQL" but which data model, query patterns and consistency the system needs.

## Why it matters

- **The database is the hardest part to change later.** Data outlives the code around it, and moving terabytes to a new model is slow and risky.
- **The model decides which queries are cheap.** A relational schema answers a new question with a new query. Many NoSQL stores answer only the questions the data was laid out for, so a new access pattern can mean a new table and a backfill.
- **It shapes how you scale and what can go wrong:** whether writes can spread across nodes, whether two updates can be made atomic, and how stale a read can be.

## How it works

```mermaid
flowchart LR
    subgraph R["Relational: normalized tables, joined at read time"]
        U["users<br/>id · name · email"] -->|"one to many"| O["orders<br/>id · user_id · status"]
        O -->|"one to many"| I["order_items<br/>order_id · product_id · qty"]
        P["products<br/>id · title · price"] -->|"one to many"| I
    end
    subgraph D["Document: one record, read and written as a whole"]
        DOC["order 1001<br/>user: id, name<br/>status: shipped<br/>items: embedded list of<br/>product, title, price, qty"]
    end
    R -.->|"same order, stored as one document"| D
```

### Relational databases

- **Schema on write:** tables, columns and types are declared up front, and the database rejects rows that don't fit. Constraints (primary key, foreign key, unique, not null, check) keep data valid whatever the application does.
- **Normalization:** each fact is stored once, and related rows point to each other by key. Joins put them back together at read time, so renaming a product updates one row.
- **Declarative queries:** SQL says what to fetch and the query planner decides how, using indexes. New questions, reports and ad-hoc analysis need no change to how data is stored.
- **Transactions:** a group of changes across rows and tables commits or rolls back as one unit.
- **Scaling:** usually a larger primary, read replicas and caching. Sharding writes across machines is possible, but joins and transactions across shards then become the application's problem. Distributed SQL databases such as Google Spanner and CockroachDB shard automatically while keeping SQL and transactions, at the cost of extra latency from coordination between nodes.
- **Examples:** PostgreSQL, MySQL, SQL Server, Oracle.

### The main NoSQL families

| Family | Data model | Strong at | Examples |
|---|---|---|---|
| Key-value | An opaque value under a unique key | Very fast get and put by key | Redis, Amazon DynamoDB |
| Document | JSON-like documents with nested fields | Records read and written whole, fields that vary | MongoDB, Couchbase, Firestore |
| Wide-column | Rows grouped by a partition key, sorted within it | Heavy writes, ordered reads within one partition | Apache Cassandra, HBase, Google Bigtable |
| Graph | Nodes and edges, both with properties | Following relationships several hops deep | Neo4j, Amazon Neptune |

Most NoSQL stores share three habits:

- **Schema on read:** the store accepts any shape, and the application decides what a record means when it reads it.
- **Partition by key:** each record's key decides which node holds it, so data and traffic spread out as the cluster grows. Queries that include the key are fast; queries that don't may scan every partition or need a secondary index.
- **Model around access patterns:** instead of normalizing, store data the way it will be read, often duplicating it (an author's name inside every post, or one table per query). Joins are limited or done in application code.

### The lines have blurred

- PostgreSQL's `jsonb` type stores documents in a column and can index them with GIN indexes, and MySQL has a native JSON type.
- MongoDB supports multi-document ACID transactions, and a DynamoDB transaction groups up to 100 items in one all-or-nothing operation.
- Cassandra's lightweight transactions (`INSERT ... IF NOT EXISTS`) are a linearizable compare-and-set built on Paxos. They need four round trips, so they suit rare cases such as claiming a username.

## Trade-offs

| | Relational (SQL) | NoSQL |
|---|---|---|
| Data model | Normalized tables with a fixed schema | Key-value, document, wide-column or graph |
| Schema changes | Migrations; the database enforces the schema | Any shape accepted; code must handle old and new shapes |
| Queries | Ad-hoc SQL, joins and aggregations | Fast for planned access patterns; joins limited or in code |
| Transactions | Multi-row, multi-table ACID as standard | Usually atomic per record; multi-record transactions where offered, with limits |
| Consistency | Strong on the primary; replicas may lag | Varies by product and setting: strong, tunable or eventual |
| Scaling writes | Vertical first; sharding is manual and hard, except in distributed SQL | Built to partition across nodes by key |
| A new access pattern | Add an index or write a new query | Often a new table or index, plus a backfill |

## When to use it

- **Relational as the default** for most business systems: users, orders, payments, inventory, bookings. The data is related, integrity matters, and future queries are hard to predict.
- **Key-value** for lookups by ID at a high rate: sessions, carts, feature flags, rate-limit counters and caches.
- **Document** for self-contained records whose fields vary: product catalogues, content pages, user profiles, settings.
- **Wide-column** for very high write volume with queries known in advance: sensor readings, metrics, message history and activity logs, partitioned by device, conversation or user and sorted by time.
- **Graph** when the relationships are the question: friends of friends, recommendations, fraud rings, permission hierarchies.
- **More than one store** is normal: a relational system of record, a cache in front of it and a search index fed from it. Each extra store adds operational work and another copy to keep in sync, so add one only for a clear need.

## Common pitfalls

- **Choosing NoSQL "for scale" too early:** one well-indexed relational database on a large machine, with read replicas, serves many products for years. Moving later is possible; repairing data that lost its integrity is much harder.
- **Believing "schemaless" means no schema:** the schema moves into application code. Without validation, documents drift and old shapes linger for years. Use the store's validation (MongoDB supports JSON Schema rules) or a schema defined in code.
- **Modelling NoSQL like a relational database:** normalizing into many collections and joining in code means many round trips per page. Design keys and tables from the list of queries.
- **Unbounded records:** embedding every comment in a post works until it hits the size limit, 16 MiB for a MongoDB document and 400 KB for a DynamoDB item. Put growing lists in separate records.
- **A poor partition key:** keying by date, or by one very popular account, sends most traffic to one node. Pick keys with many values and evenly spread traffic.
- **Assuming SQL means fully isolated transactions:** the default isolation level is Read Committed in PostgreSQL and Repeatable Read in MySQL's InnoDB, not Serializable. Reads from asynchronous replicas can also be stale.
- **Assuming NoSQL means no consistency:** many stores offer strong reads, conditional writes or transactions. Check what each operation actually promises.

## Examples

- **Online store:** orders, payments and stock live in PostgreSQL, so "take payment and reserve stock" is one transaction. Products with very different attributes (a laptop and a T-shirt) keep them in a `jsonb` column, and carts and sessions live in Redis.
- **Chat history:** messages go into a wide-column table partitioned by conversation ID plus a time bucket and sorted by send time. "The latest 50 messages in this chat" reads one partition in order, no partition grows without limit, and writes spread across the cluster.
- **Fraud checks:** a graph database links accounts, cards, devices and addresses, so finding accounts that share a device with a known fraudster is a two-hop query instead of a chain of self-joins.
- **Early-stage product:** one PostgreSQL database holds everything. A cache and a search index are added later, when measurements show the database can't keep up.

## Related topics

[Scalability: vertical vs horizontal scaling](../01-fundamentals/01-scalability.md) · [CAP theorem and PACELC](../01-fundamentals/04-cap-and-pacelc.md) · [Consistency models](../01-fundamentals/05-consistency-models.md) · [Caching strategies and eviction policies](../02-building-blocks/04-caching.md) · [Consistent hashing](../02-building-blocks/09-consistent-hashing.md) · [Database indexing: B-trees and LSM trees](02-indexing.md) · [Replication](03-replication.md) · [Sharding and partitioning](04-sharding.md) · [Transactions, ACID and isolation levels](05-transactions-and-isolation.md) · Denormalization and read models · Search and inverted indexes

## Recap

- SQL databases give a strict schema, joins, ad-hoc queries and multi-table ACID transactions; NoSQL covers other models: key-value, document, wide-column and graph.
- NoSQL stores trade flexible queries for easy partitioning: data is laid out by key around the queries you plan to run.
- The gap has narrowed: relational databases store JSON, many NoSQL stores offer transactions, and distributed SQL shards automatically.
- Default to relational for related, business-critical data, and pick a NoSQL model when its access pattern, scale or data shape clearly fits.
- Watch for drifting schemas, oversized records, hot partitions and isolation levels weaker than you assumed.
