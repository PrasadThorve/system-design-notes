# Consistency Models

## Overview

A **consistency model** is the contract between a data store and its clients about what a read is allowed to return when data is copied across several nodes or changed by several clients at once. Strong models make many replicas behave like one copy. Weaker models allow stale or out-of-order reads in return for lower latency and better availability.

## Why it matters

As soon as data lives in more than one place (replicas, caches, regions), a read can land on a copy that hasn't seen the latest write. That causes bugs that never happen on a single machine: a user saves a profile and sees the old one, a reply shows up before the comment it answers, or a counter goes backwards on refresh.

Knowing which model a store gives, and which one each feature needs, tells you which of these anomalies the database rules out and which your code has to handle. It also explains where latency goes: every step up in strength means more coordination between replicas.

## How it works

```mermaid
flowchart TD
    LIN["Linearizable<br/>behaves like one copy, respects real time"] -->|implies| SEQ["Sequential<br/>one order that every client agrees on"]
    SEQ -->|implies| CAU["Causal<br/>an effect is never seen before its cause"]
    CAU -->|implies| SES["Session guarantees<br/>read your writes · monotonic reads<br/>monotonic writes · writes follow reads"]
    SES -.->|"drop the ordering promises"| EV["Eventual<br/>replicas converge once writes stop"]
```

### The main models, strongest first

- **Linearizability (strong consistency):** every operation appears to take effect at a single instant between its start and its finish, and all clients see one shared order. Once a write is acknowledged, every later read, from any client, returns it or something newer. Herlihy and Wing defined it in 1990, and it is the C in CAP.
- **Sequential consistency:** all clients see operations in the same order, and each client's own operations appear in the order it issued them. Unlike linearizability, that order doesn't have to match real time, so a read can return a slightly old value as long as everyone agrees on the sequence.
- **Causal consistency:** operations that are causally related are seen in the same order by everyone. If you read a comment and then reply, no one sees your reply without the comment. Writes that are unrelated (concurrent) may appear in different orders on different replicas.
- **Eventual consistency:** if writes stop, all replicas eventually hold the same value. Nothing is promised in the meantime: a read can return any version, including one older than you saw a moment ago.

### Session guarantees

Researchers at Xerox PARC described four per-client guarantees in 1994 that sit between causal and eventual. They are cheap to provide and remove the anomalies users notice most:

| Guarantee | Promise to one client | Prevents |
|---|---|---|
| Read your writes | Reads include your own earlier writes | "I saved it, but my change disappeared" |
| Monotonic reads | You never see an older state than one you've already read | A like count going down on refresh |
| Monotonic writes | Your writes are applied in the order you made them | "Rename, then delete" arriving as "delete, then rename" |
| Writes follow reads | A write is ordered after the writes you read before making it | A reply appearing before the comment it answers |

### How systems provide each level

- **Linearizable:** a consensus protocol such as Raft or Paxos, or a single leader that confirms it is still the leader before serving a read. Every write, and often every read, waits for a majority of replicas.
- **Causal:** each write carries its dependencies, tracked with logical clocks or version vectors. A replica applies a write only after the writes it depends on.
- **Session guarantees:** the client remembers the version of the latest data it wrote or read and sends it with each request. A replica that is behind that version waits, forwards the request or refuses it. Pinning each user to one replica (sticky routing) is a simpler, weaker substitute.
- **Eventual:** asynchronous replication plus a rule for conflicts, such as last-write-wins, version vectors or CRDTs.

## Trade-offs

| Model | What a read can return | Coordination cost | During a network partition |
|---|---|---|---|
| Linearizable | Always the latest acknowledged write | Highest: quorum or leader on every operation | Not every node can keep serving |
| Sequential | A value in one agreed order, possibly a little old | High: still needs a single global order | Not every node can keep serving |
| Causal | Never an effect without its cause | Medium: track and check dependencies | Available if each client stays with one replica |
| Session guarantees | Nothing older than what this client wrote or saw | Low: compare a version per request | Read your writes needs the client to stay with one replica |
| Eventual | Any version, even older than the last read | Lowest | Every node keeps serving |

## When to use it

- **Linearizable** where two clients must never disagree about the current value: unique usernames, locks, leader election, account balances, stock that must not be oversold, and configuration.
- **Causal** where related events must appear in order but global order doesn't matter: comment threads, chat messages, collaborative editing and activity feeds.
- **Session guarantees** as a sensible default for user-facing reads. Users mostly notice their own data going missing or going backwards, and these guarantees fix exactly that without global coordination.
- **Eventual** for data where a short delay is harmless: view counts, analytics, search indexes, recommendations and caches of slow-changing data.
- **Mix per operation.** One product often needs a linearizable write for a payment and eventually consistent reads for "recently viewed". Choose per data type and per call.

## Common pitfalls

- **Trusting the word "strong":** vendors use it for different guarantees, for example per key or across keys, within one region or across all regions. Read what the docs actually promise.
- **Writing to the leader, then reading from a replica:** the replica may lag, so the user doesn't see their own change. Read just-written data from the leader for a short window, or pass the write's version with the read.
- **Load balancing reads across replicas at random:** each refresh can hit a replica at a different point in time, so data appears to go back and forth. Use version tokens or sticky routing.
- **Adding a cache and keeping the old assumptions:** a linearizable database behind a cache is no longer linearizable to clients unless the cache is updated or invalidated as part of the write.
- **Confusing linearizability with transactions:** linearizability is about single objects. Keeping several keys consistent together needs transactions and isolation levels.
- **Treating eventual as "consistent within a second":** there is no upper bound on lag unless the store offers one, and lag grows exactly when the system is under stress.

## Examples

- **Profile edit:** a user renames themselves, the write goes to the primary database, and the page reload reads from a replica that is 2 seconds behind, so the old name appears. Routing that user's profile reads to the primary for a few seconds after a write gives read your writes.
- **Comment thread:** with only eventual consistency, a replica can receive a reply before the comment it answers, and some readers see an orphaned reply. Causal consistency rules this out without ordering unrelated threads.
- **Amazon S3:** since December 2020, S3 gives strong read-after-write consistency for new objects, overwrites and list operations, automatically and at no extra cost. Code that once waited or retried after an upload to handle stale reads no longer needs to.
- **Azure Cosmos DB:** offers five levels, from strongest to weakest: strong, bounded staleness, session, consistent prefix and eventual. Session level uses a session token to give read your writes and writes follow reads within a client session. For the same request units, strong and bounded staleness reads get half the read throughput of the other levels, a direct price tag on stronger consistency.

## Related topics

[CAP theorem and PACELC](04-cap-and-pacelc.md) · [Latency vs throughput](02-latency-vs-throughput.md) · [Replication](../03-data-and-storage/03-replication.md) · [Transactions, ACID and isolation levels](../03-data-and-storage/05-transactions-and-isolation.md) · Consensus and leader election · Time, clocks and ordering · [Caching strategies and eviction policies](../02-building-blocks/04-caching.md)

## Recap

- A consistency model defines what reads may return when data is replicated or updated concurrently.
- From strongest to weakest: linearizable, sequential, causal, session guarantees, eventual.
- Stronger models remove anomalies but need more coordination, which costs latency and availability during partitions.
- Session guarantees (read your writes, monotonic reads, monotonic writes, writes follow reads) fix the problems users notice most at low cost.
- Choose the level per operation, and check that caches, replicas and routing don't quietly weaken it.
