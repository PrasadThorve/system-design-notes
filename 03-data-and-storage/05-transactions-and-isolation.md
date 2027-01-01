# Transactions, ACID and Isolation Levels

## Overview

A **transaction** groups several reads and writes into one unit that either takes effect completely or not at all. **ACID** names the four promises a transactional database makes about that unit: **atomicity**, **consistency**, **isolation** and **durability**; Härder and Reuter coined the acronym in 1983. **Isolation levels** decide how much concurrent transactions can see of each other's work. Weaker levels block less and abort less, but allow specific anomalies that the application then has to prevent itself.

## Why it matters

- **Partial failures:** a crash between "debit account A" and "credit account B" must not leave money missing. Without transactions, every multi-step change needs its own cleanup logic.
- **Concurrency bugs are silent:** two requests changing the same data at the same moment can lose an update or break a business rule without raising any error. They appear only under load and are hard to reproduce.
- **Defaults are weaker than many assume:** PostgreSQL defaults to Read Committed and MySQL's InnoDB to Repeatable Read, not Serializable. Knowing which anomalies a level allows shows where code needs locks, constraints or retries.
- **It shapes the architecture:** a transaction is cheap on one node and expensive across shards or services, so where transaction boundaries fall affects how data should be split.

## How it works

```mermaid
sequenceDiagram
    participant A as Txn A (Alice)
    participant DB as Database
    participant B as Txn B (Bob)
    Note over A,B: Rule: team 9 must keep at least one admin
    A->>DB: BEGIN, count admins of team 9
    B->>DB: BEGIN, count admins of team 9
    DB-->>A: 2 admins, safe to leave
    DB-->>B: 2 admins, safe to leave
    A->>DB: remove admin role from Alice
    B->>DB: remove admin role from Bob
    A->>DB: COMMIT
    B->>DB: COMMIT
    Note over A,B: Snapshot isolation: both commit and the team has 0 admins<br/>Serializable: one fails with SQLSTATE 40001, retries, sees 1 admin and stops
```

### The four ACID properties

- **Atomicity:** all of a transaction's writes happen, or none do. On an error or a `ROLLBACK`, the database undoes the partial changes. This is about recovering from faults, not about concurrency.
- **Consistency:** each transaction moves the data from one valid state to another. The database enforces the rules you declare (primary keys, foreign keys, unique and check constraints); other rules, such as "an order total equals the sum of its lines", hold only if the application writes correct transactions. It is not the C in CAP.
- **Isolation:** concurrent transactions don't interfere with each other. The ideal, **serializable**, means the result is the same as running them one at a time in some order. Most databases default to something weaker.
- **Durability:** once a commit returns, the change survives a crash. Databases usually write the change to a **write-ahead log** and flush it to disk before acknowledging the commit; replication extends this to the loss of a whole machine.

### Anomalies

- **Dirty read:** seeing another transaction's write before it commits, even though it may still roll back.
- **Non-repeatable read:** reading the same row twice in one transaction and getting different values, because another transaction committed a change in between.
- **Phantom read:** re-running a query with a condition and getting a different set of rows, because another transaction inserted or deleted matching rows.
- **Lost update:** two transactions read the same value, both change it in application code and write it back; the second write silently replaces the first.
- **Write skew:** two transactions read overlapping data, check a rule, then update different rows. Each is correct alone; together they break the rule, as in the diagram above.

The SQL standard defines its four levels by the first three phenomena only. "A Critique of ANSI SQL Isolation Levels" (Berenson, Bernstein, Gray and others, SIGMOD 1995) showed those definitions are ambiguous and miss anomalies such as write skew, and defined **snapshot isolation**.

### The isolation levels

- **Read uncommitted:** may see uncommitted writes. PostgreSQL accepts the name but behaves as Read Committed.
- **Read committed:** each statement sees only data committed before that statement started, so two queries in one transaction can see different data. In InnoDB, each consistent read takes its own fresh snapshot.
- **Repeatable read (snapshot isolation):** the whole transaction reads from one snapshot, taken at its first statement in PostgreSQL and at its first read in InnoDB. Non-repeatable reads go away, and PostgreSQL's implementation also rules out phantoms, but write skew is still possible.
- **Serializable:** the outcome matches some serial order. Lock-based designs make readers and writers wait for each other; InnoDB, for example, turns plain `SELECT`s into `SELECT ... FOR SHARE` when autocommit is off. PostgreSQL (since 9.1) uses **Serializable Snapshot Isolation**: transactions read from snapshots without blocking, the database tracks read/write dependencies between them, and it aborts one when they could form a non-serial result.

### How databases provide it

- **Row locks:** a writer holds locks on the rows it changed until commit. A reader can lock rows explicitly with `SELECT ... FOR UPDATE` or `FOR SHARE`. For locking reads over a range, InnoDB's Repeatable Read also locks the gaps between index records (gap and next-key locks), so no one can insert into the range it just read.
- **MVCC (multi-version concurrency control):** the database keeps several versions of each row, so plain reads see a snapshot, readers don't block writers and writers don't block readers. PostgreSQL and InnoDB both work this way.
- **Aborting on conflict:** at Repeatable Read, PostgreSQL rejects an update to a row that a concurrent transaction has already changed and committed (`could not serialize access due to concurrent update`). Serialization failures use SQLSTATE `40001`, and the application must retry the whole transaction.

### Preventing anomalies at weaker levels

- **Atomic updates:** `UPDATE stock SET qty = qty - 1 WHERE id = 7 AND qty > 0` does the read, check and write in one statement, so no update is lost.
- **Explicit locks:** `SELECT ... FOR UPDATE` on every row the decision depends on, so a concurrent transaction waits instead of reading stale data.
- **Optimistic version check:** keep a `version` column and write with `WHERE id = ? AND version = ?`. If no row changed, someone else got there first: reload and retry.
- **Constraints:** a unique index or check constraint turns a race into a clean error. It is the only simple guard when the conflicting row doesn't exist yet, because `FOR UPDATE` can't lock a row that isn't there.

## Trade-offs

| | Read committed | Repeatable read / snapshot | Serializable |
|---|---|---|---|
| Dirty reads | Prevented | Prevented | Prevented |
| Non-repeatable reads | Possible | Prevented | Prevented |
| Phantoms | Possible | Allowed by the standard; prevented in PostgreSQL | Prevented |
| Lost updates | Possible with read-modify-write in code | Prevented where the database aborts the second writer, as PostgreSQL does | Prevented |
| Write skew | Possible | Possible | Prevented |
| Blocking and aborts | Fewest | Some aborts on write conflicts | Most; every transaction needs a retry path |
| Default in | PostgreSQL | MySQL InnoDB | Chosen per transaction where needed |

## When to use it

- **Read Committed** for most request-handling work, combined with atomic updates, constraints and `FOR UPDATE` wherever a write depends on something just read.
- **Repeatable Read** for reports, exports and any group of queries that must agree with each other, such as a summary and its detail rows.
- **Serializable** for rules that span many rows and are hard to guard with locks: scheduling, quotas, ledgers, stock spread across locations. It also protects code paths nobody has audited for races, as long as every caller retries on `40001`.
- **Keep transactions short:** never hold one open across user think time or a call to another service.
- **Across shards or services,** a local ACID transaction no longer covers the whole change; that needs two-phase commit or a saga.

## Common pitfalls

- **Assuming the default is Serializable:** most databases default to a weaker level, so read-then-write logic can race unless something else protects it.
- **Read-modify-write in application code:** reading a balance, adding to it in code and writing it back loses updates under Read Committed. Use an atomic `UPDATE`, a row lock or a version check.
- **No retry loop:** Repeatable Read and Serializable abort transactions under contention. Retry the whole transaction with backoff, not only the failed statement.
- **Side effects inside the transaction:** an email or HTTP call made before commit still happens if the transaction rolls back or is retried. Record it in an outbox table and send it after commit.
- **Long or idle transactions:** they hold locks and block others, and in PostgreSQL an open transaction stops vacuum from removing dead row versions, so tables bloat. `idle_in_transaction_session_timeout` ends such sessions, but it is off by default.
- **Deadlocks:** two transactions lock the same rows in opposite orders and wait for each other. The database detects the cycle and aborts one (PostgreSQL checks after `deadlock_timeout`, 1 second by default). Lock rows in a consistent order, such as by ID.
- **Trading durability away unknowingly:** PostgreSQL's `synchronous_commit = off` can lose the most recent commits in a crash (up to three times `wal_writer_delay`), though it doesn't corrupt data. Fine for activity logs, not for payments.

## Examples

- **Money transfer:** one transaction debits one account, credits another and inserts a ledger row. A `CHECK (balance >= 0)` constraint makes an overdraft fail and roll back all three writes, and locking both accounts in ID order avoids deadlocks between opposite transfers.
- **Ticket sales:** `UPDATE events SET seats_left = seats_left - 2 WHERE id = 42 AND seats_left >= 2` either reserves the seats or changes zero rows, which means sold out. It is safe under Read Committed with no explicit lock.
- **Month-end report:** the summary and the detail queries run in one Repeatable Read transaction, so the totals match the line items even while new orders keep arriving.
- **Team admins:** removing an admin runs at Serializable with up to three retries. When two admins leave at once, one transaction fails with `40001`, retries, sees only one admin left and returns an error instead of leaving the team without an admin.

## Related topics

[Consistency models](../01-fundamentals/05-consistency-models.md) · [CAP theorem and PACELC](../01-fundamentals/04-cap-and-pacelc.md) · [SQL vs NoSQL](01-sql-vs-nosql.md) · [Database indexing: B-trees and LSM trees](02-indexing.md) · [Replication](03-replication.md) · [Sharding and partitioning](04-sharding.md) · Distributed transactions: 2PC and sagas · Idempotency and delivery guarantees · Timeouts, retries and exponential backoff

## Recap

- A transaction makes a group of writes all-or-nothing; ACID adds that it keeps declared rules, is isolated from concurrent work and survives crashes once committed.
- Isolation levels trade safety for concurrency: Read Committed allows non-repeatable reads, lost updates and write skew; snapshot isolation still allows write skew; Serializable allows none.
- Defaults are weak (Read Committed in PostgreSQL, Repeatable Read in InnoDB), so guard read-then-write logic with atomic updates, row locks, version checks or constraints.
- Databases use locks and MVCC, and at stronger levels abort conflicting transactions with SQLSTATE `40001`, so every caller needs a retry loop.
- Keep transactions short, lock rows in a consistent order, move side effects after commit, and remember local transactions don't span shards or services.
