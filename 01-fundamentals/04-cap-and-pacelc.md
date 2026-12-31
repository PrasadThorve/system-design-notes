# CAP Theorem and PACELC

## Overview

The **CAP theorem** says that when a network partition cuts a replicated system in two, the system must choose between **consistency** (every read sees the latest write) and **availability** (every node keeps answering). It can't guarantee both until the partition heals. **PACELC** extends the idea to normal operation: **if** there is a **P**artition, choose **A**vailability or **C**onsistency; **E**lse, choose between **L**atency and **C**onsistency.

## Why it matters

Any system that keeps copies of data on several machines, racks or regions will at some point lose contact between those copies: a switch fails, a link is cut, or a node pauses long enough to look dead. Requests keep arriving, and CAP says no design can keep every answer up to date and every node answering at the same time. It's better to decide the behaviour for each operation up front than to discover it during an outage.

PACELC matters even more day to day. Partitions are rare, but the cost of replication is paid on every write: waiting for other replicas to confirm makes data consistent and requests slower. That trade-off drives database choice, replication settings and multi-region design.

## How it works

```mermaid
flowchart TD
    W["Write arrives<br/>x = 2"] --> Q{"Can the replicas<br/>reach each other?"}
    Q -->|"No: partition (P)"| P{"Pick one"}
    Q -->|"Yes: else (E)"| E{"Pick one"}
    P -->|"Availability (A)"| PA["Every node keeps serving<br/>stale reads, conflicting writes"]
    P -->|"Consistency (C)"| PC["Minority side refuses or waits<br/>no stale data, some errors"]
    E -->|"Latency (L)"| EL["Reply after one replica<br/>copy to the rest later"]
    E -->|"Consistency (C)"| EC["Reply after a quorum confirms<br/>slower, but reads see the write"]
```

### The three properties

Eric Brewer stated CAP as a conjecture in 2000, and Seth Gilbert and Nancy Lynch proved a formal version in 2002. In that proof the terms are narrower than their everyday meaning:

- **Consistency (C):** linearizability. The system behaves as if there were one copy of the data, so once a write completes, every later read returns it or something newer.
- **Availability (A):** every request that reaches a working node eventually gets a real answer, not an error or a timeout.
- **Partition tolerance (P):** the system keeps working even when the network loses messages between nodes, so some nodes can't reach others.

### Why "pick two of three" is misleading

In a distributed system you can't opt out of partitions; the network decides when they happen. So the real choice is between C and A, and only **while a partition lasts**. A "CA" system is really a single node, or one that assumes the network never fails. Brewer himself later wrote that the "2 of 3" framing oversimplified things: when there is no partition, a system can offer both. The choice also doesn't have to be global; it can differ per operation or per type of data.

### What each choice looks like

Picture three replicas, with a partition cutting one off from the other two.

- **Choose C (CP):** only the side with a majority (2 of 3) keeps accepting writes. The isolated node rejects or holds requests, so nobody sees stale data, but some clients get errors. Consensus-based stores such as etcd work this way: the minority side can't elect a leader or commit writes.
- **Choose A (AP):** every node keeps answering. The isolated node may return old values and accept writes that conflict with the other side. When the partition heals, replicas must reconcile using last-write-wins, version vectors or merge logic such as CRDTs.

### PACELC: the trade-off paid every day

Daniel Abadi proposed PACELC in 2012 because CAP says nothing about the normal case. Even on a healthy network, a replicated write can:

- **wait for other replicas** (all of them, or a quorum) before replying: reads stay consistent, but latency rises, especially across regions; or
- **reply after one replica** and copy to the rest in the background: latency stays low, but a read from another replica can miss the write.

Quorums make this tunable. With N replicas, writing to W of them and reading from R where **R + W > N** means every read overlaps every write, so at least one replica in the read has the latest acknowledged value. With N = 3, W = 2 and R = 2 overlap; W = 1 and R = 1 don't, but they're faster.

Systems are labelled by both choices, such as **PA/EL** (stay available, favour latency) or **PC/EC** (stay consistent, accept the latency). Abadi's paper placed the default settings of Dynamo, Cassandra and Riak in PA/EL, and fully ACID systems such as VoltDB in PC/EC. Many databases now let you change the choice per request.

## Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| CP during a partition | No stale reads, no conflicting writes | Errors or timeouts on the minority side |
| AP during a partition | Every node keeps serving | Stale reads and conflicts to resolve later |
| EC in normal operation | Reads reflect the latest write | Higher latency; more cross-zone or cross-region traffic |
| EL in normal operation | Low, predictable latency | Replication lag: recent writes can be missing on some replicas |
| Tunable per request | The right level for each operation | More to reason about and test; easy to misconfigure |

## When to use it

- **Lean to C (PC/EC)** where a wrong or duplicated answer costs more than a failed request: balances, payments, stock that must not be oversold, unique usernames, locks, leader election and configuration.
- **Lean to A (PA/EL)** where a slightly stale answer is fine but downtime is not: product catalogues, feeds, view and like counts, carts that can be merged, metrics and log ingestion.
- **Mix per operation.** Most products need both: a strongly consistent write for the order, and eventually consistent reads for "recently viewed". Decide per data type and per call, not once for the whole system.
- **Use CAP as a question, not a label.** "What should this endpoint do when it can't reach the other replicas?" is more useful than "is our database CP or AP?".

## Common pitfalls

- **Calling a distributed system "CA":** partitions can't be skipped, so "CA" usually means the behaviour during a partition was never defined.
- **Mixing up the C in CAP and the C in ACID:** CAP consistency means replicas behave like one copy; ACID consistency means a transaction keeps the database's rules, such as unique keys.
- **Equating CAP availability with uptime:** a CP system can still meet a 99.99% SLO because partitions are rare and short, and an AP system can be down for many other reasons.
- **Ignoring timeouts:** in practice a partition is detected by a timeout. Short timeouts trigger the C-or-A decision too often; long ones leave users waiting.
- **Choosing AP without a merge plan:** if both sides accept writes, something must reconcile them. Last-write-wins silently drops one of two concurrent updates, which is fine for a profile photo and wrong for a stock count.
- **Trusting one label for the whole path:** read replicas, caches and client retries all change the consistency users actually see, whatever the database's default says.

## Examples

- **Coordination store:** a 5-node etcd cluster loses contact with 2 nodes. The 3-node side has a majority and keeps serving; the 2-node side rejects writes. There is no split brain, but clients stuck on the small side get errors until the network heals.
- **Like counter:** each region counts likes locally and the counts are merged later. During a partition a post may show a slightly low number, which nobody minds, and the page keeps loading.
- **DynamoDB reads:** reads are eventually consistent by default. Setting `ConsistentRead` to true returns the latest data but uses twice the read capacity, and global secondary indexes support only eventually consistent reads. That is a PACELC choice made per request.
- **Cross-region ledger:** a transfer is confirmed only after a quorum spread across regions has it. Every write pays at least one cross-region round trip, but a confirmed transfer can't be lost if one region goes offline.

## Related topics

[Availability, SLAs, SLOs and SLIs](03-availability-and-slos.md) · [Latency vs throughput](02-latency-vs-throughput.md) · [Consistency models](05-consistency-models.md) · [Replication](../03-data-and-storage/03-replication.md) · Consensus and leader election · [Sharding and partitioning](../03-data-and-storage/04-sharding.md) · Time, clocks and ordering

## Recap

- CAP: during a network partition, a replicated system must choose between consistency (linearizable reads) and availability (every node answers).
- Partitions aren't optional, so the real choice is C or A while a partition lasts; "CA" only describes a single node.
- PACELC adds the everyday trade-off: without a partition, waiting for replicas buys consistency at the cost of latency.
- Quorums (R + W > N), synchronous or asynchronous replication and per-request settings place a system on these trade-offs.
- Decide per operation whether a stale or conflicting answer is worse than an error or a slow reply, and plan reconciliation if you choose availability.
