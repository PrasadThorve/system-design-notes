# Replication

## Overview

**Replication** keeps copies of the same data on several machines, called **replicas**, so the data survives a failed node and can be read from more than one place. Every replication design answers three questions: which nodes accept writes (one **leader**, several leaders, or any replica), when a write counts as done (as soon as one node has it, or only after others confirm), and how changes travel from one copy to the next. The answers decide how much data can be lost in a failure, how stale a read can be and how fast writes are.

## Why it matters

- **Durability:** a dead disk or machine doesn't take the only copy of the data with it.
- **Availability:** when a node fails, another copy takes over (**failover**) and the service keeps running.
- **Read scaling and latency:** reads spread across replicas, and a replica close to users in each region answers faster.
- **It is where many outages happen:** replicas fall behind, failovers lose recent writes, and two nodes can both believe they are the leader. Knowing the mechanics tells you which of these your design allows.

## How it works

```mermaid
flowchart TB
    subgraph LL["Leaderless"]
        CO["Client or coordinator"] -->|"send to all N,<br/>wait for W"| R1["Replica 1"]
        CO --> R2["Replica 2"]
        CO --> R3["Replica 3"]
    end
    subgraph ML["Multi-leader"]
        LA["Leader<br/>region A"] <-->|"async, conflicts possible"| LB["Leader<br/>region B"]
    end
    subgraph SL["Single leader"]
        C1["Clients"] -->|"writes"| L["Leader"]
        L -->|"change log"| F1["Follower"]
        L -->|"change log"| F2["Follower"]
        C1 -.->|"reads"| F2
    end
```

### Single leader

- One node, the **leader** (primary), accepts all writes. It records each change in a log and streams that log to the **followers** (replicas), which apply the changes in the same order. Reads can go to the leader or to any follower.
- There are no write conflicts, because one node orders every write. This is the usual setup in PostgreSQL, MySQL and MongoDB replica sets.
- The limits: write throughput is capped by one machine, and a failed leader needs a failover before writes can resume.

### When is a write "done"?

- **Asynchronous:** the leader commits, replies, and ships the change afterwards. Fast, and a slow follower never blocks the leader, but writes not yet shipped are lost if the leader dies. PostgreSQL streaming replication and MySQL replication are asynchronous by default.
- **Synchronous:** the leader waits for one or more followers to confirm before replying. A confirmed write survives the loss of the leader, but every commit pays a network round trip and stalls if the synchronous follower is slow or gone. A common setup is one synchronous follower and the rest asynchronous.
- **How far to wait** is often a setting. PostgreSQL's `synchronous_commit` can wait until the standby has written the change to its file system (`remote_write`), flushed it to durable storage (`on`, the default), or applied it so queries there can see it (`remote_apply`). `synchronous_standby_names` picks standbys by priority (`FIRST 1 (s1, s2)`) or as a quorum (`ANY 1 (s1, s2)`).
- **Semi-synchronous (MySQL):** the source waits until at least one replica has written the change to its relay log and flushed it to disk, not until the replica has applied it. If no replica answers within the timeout, the source falls back to asynchronous replication until a replica catches up.
- **Majority:** MongoDB's default write concern is `w: "majority"` for most deployments since 5.0, so a write is acknowledged once most voting members have it.

### How changes travel

- **Physical log shipping:** send the storage engine's write-ahead log, byte for byte (PostgreSQL streaming replication). Followers are exact copies, but they generally must run the same major version as the leader.
- **Logical (row-based) log:** send the rows each transaction changed. It works across versions, can replicate a subset of tables and can feed other systems (change data capture). PostgreSQL logical replication and MySQL's row-based binary log work this way.
- **Statement-based:** replay each SQL statement. Compact, but statements with non-deterministic results, such as the current time or a random number, can leave replicas different from the leader.

### Failover

1. **Detect** that the leader is gone, usually by missed heartbeats. Too short a timeout causes needless failovers under load; too long a timeout means a long outage.
2. **Promote** the most up-to-date follower. With asynchronous replication, it may be missing writes the old leader had already confirmed.
3. **Redirect** clients and other followers to the new leader, and **fence** the old one so it can't accept writes if it comes back. PostgreSQL's docs note that the database doesn't detect primary failure itself, so external tooling does this, and that without a way to tell the old primary it was replaced, both nodes can act as primary and data is lost.
4. **Reconcile** the old leader when it rejoins: writes it never shipped are thrown away. MongoDB calls this a **rollback** and saves the reverted documents to files; majority writes with journaling avoid rolling back acknowledged writes.

### Multi-leader

- Several nodes accept writes, typically one per region or data center, and replicate to each other asynchronously. Each region writes with local latency and keeps working if the link between regions fails. Offline-first apps follow the same pattern: each device accepts writes and syncs later.
- The cost is **write conflicts**: two leaders can change the same record at the same time. Options are last-write-wins (simple, but silently drops one update), merging (per field, or with CRDTs), or keeping both versions for the application or user to resolve. Giving each record a **home region** that handles all its writes avoids most conflicts.

### Leaderless

- Any replica accepts writes. The client or a coordinator node sends each write to all N replicas and waits for W of them; a read asks R replicas and keeps the newest version. In Cassandra, writes always go to all replicas, and the consistency level (`ONE`, `QUORUM`, `LOCAL_QUORUM`, `ALL` and others) only sets how many replies to wait for.
- Replicas that missed a write catch up in three ways: **read repair** fixes a stale copy found during a read; **hinted handoff** has the coordinator keep the write for a replica that is down (Cassandra keeps hints for up to 3 hours by default); and **anti-entropy repair** compares replicas using Merkle trees, which are trees of hashes, and streams the differences.
- Cassandra resolves concurrent writes with last-write-wins on per-write timestamps, so clock synchronization matters.

## Trade-offs

| | Single leader | Multi-leader | Leaderless |
|---|---|---|---|
| Who accepts writes | One node | One leader per region or site | Any replica |
| Write conflicts | None | Yes; need a resolution rule | Yes, on concurrent writes to one key |
| Write latency | One trip to the leader, possibly far away | Local in each region | Wait for W of N replicas |
| Node failure | Failover before writes resume | Other leaders keep writing | No failover while W and R replicas respond |
| Read freshness | Leader is current; followers lag | Regions lag each other | Fresher with R + W > N, but edge cases remain |
| Typical systems | PostgreSQL, MySQL, MongoDB replica sets | Active-active multi-region setups, offline-first apps | Cassandra and other Dynamo-style stores |

## When to use it

- **Single leader with asynchronous followers** as the default: it gives read scaling and a standby for failover with little complexity.
- **Add a synchronous follower or majority writes** where losing a confirmed write is unacceptable, such as orders, payments and balances. Use a quorum of standbys so one slow replica doesn't stall every commit.
- **Read from the leader** for data the user just changed, and from followers for reports, search pages and other reads that tolerate lag.
- **Multi-leader** only when several regions must accept writes locally or survive being cut off from each other, and the data merges cleanly or has a home region.
- **Leaderless** for high write availability across many nodes, with data where last-write-wins or merging is acceptable: events, metrics, message history, carts.

## Common pitfalls

- **Treating replicas as backups:** an accidental `DELETE`, a bad migration or corrupted data reaches every replica within seconds. Keep point-in-time backups as well.
- **Not watching replication lag:** lag grows with bulk writes, long queries on followers and network trouble. Monitor it and alert before it reaches what users would notice.
- **Split brain:** two nodes accepting writes after a failover. Fence the old leader (cut its access, power it off or reject its stale fencing tokens) before promoting a new one.
- **Assuming semi-synchronous means synchronous:** after a timeout, MySQL quietly falls back to asynchronous, so the extra durability disappears exactly when trouble starts.
- **Waiting for every follower:** with full synchronous replication, one slow or dead replica stops all writes.
- **Trusting last-write-wins with skewed clocks:** a node with a fast clock wins every conflict, and newer updates are silently dropped.
- **Skipping anti-entropy repair:** Cassandra doesn't run it automatically. If a replica misses a delete and repair doesn't run before the tombstone is purged (`gc_grace_seconds`, 10 days by default), the deleted data can come back.

## Examples

- **Order database:** a PostgreSQL primary with two standbys in other availability zones and `synchronous_standby_names = 'ANY 1 (s1, s2)'`. A commit returns once either standby has flushed it, so losing the primary loses no confirmed order, and one slow standby doesn't hold up commits. An asynchronous replica serves reports.
- **Replica set failover:** a three-member MongoDB replica set loses contact with its primary. The other two elect a new primary and keep serving. When the old primary rejoins, it rolls back the few writes only it had; with `w: "majority"`, none of those had been confirmed to clients.
- **Metrics cluster:** Cassandra with three replicas per data center, writing and reading at `LOCAL_QUORUM`. A node taken down for a two-hour upgrade gets its missed writes from hints when it returns, and a weekly repair keeps all replicas in line.
- **Multi-region user settings:** each user is assigned a home region that takes their writes, and other regions hold read-only copies. Conflicts are rare, and a region outage affects writes only for users homed there.

## Related topics

[Consistency models](../01-fundamentals/05-consistency-models.md) · [CAP theorem and PACELC](../01-fundamentals/04-cap-and-pacelc.md) · [Availability, SLAs, SLOs and SLIs](../01-fundamentals/03-availability-and-slos.md) · [Stateless vs stateful services](../01-fundamentals/07-stateless-vs-stateful.md) · [Consistent hashing](../02-building-blocks/09-consistent-hashing.md) · [SQL vs NoSQL](01-sql-vs-nosql.md) · [Database indexing: B-trees and LSM trees](02-indexing.md) · [Sharding and partitioning](04-sharding.md) · Consensus and leader election · Time, clocks and ordering · Backups and disaster recovery

## Recap

- Replication keeps copies of data on several nodes for durability, availability, read scaling and lower latency.
- Single-leader replication avoids write conflicts but needs failover; multi-leader and leaderless designs keep accepting writes and must resolve conflicts.
- Asynchronous replication is fast but can lose confirmed writes on failover; synchronous, semi-synchronous and majority writes trade latency for durability.
- Failover means detecting the failure, promoting the most current follower, redirecting traffic and fencing the old leader to prevent split brain.
- Replicas are not backups: monitor lag, plan for conflicts and repair, and keep point-in-time backups.
