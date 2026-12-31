# Consistent Hashing

## Overview

**Consistent hashing** spreads keys across a set of nodes so that adding or removing a node moves only a small share of the keys, about 1/N of them, instead of almost all. Nodes and keys are hashed onto the same circular range, the **ring**, and each key belongs to the first node found by walking clockwise from the key's position. The idea comes from a 1997 paper by Karger and colleagues on spreading load across web caches, and it now sits inside many caches, load balancers and distributed databases.

## Why it matters

- **Plain `hash(key) mod N` breaks when N changes.** A key stays on the same node only if `h mod N` equals `h mod (N+1)`, which is true for 1 key in N+1. Growing from 4 to 5 nodes moves 80% of the keys; growing from 10 to 11 moves about 91%.
- **In a cache, a moved key is a miss.** Remapping most keys is close to emptying the cache, and the database behind it suddenly takes the full read load.
- **In a data store, a moved key is data to copy.** Shipping 90% of a large dataset across the network to add one node is slow and risky; shipping about 1/N of it is routine.
- **No lookup service on the request path.** Every client or router with the same node list and hash function works out the same owner on its own.
- **The catch:** it balances the number of keys, not the traffic. Uneven rings and hot keys still need care, and every party must agree on the node list.

## How it works

```mermaid
flowchart LR
    subgraph RING["Ring positions 0 to 9,999, read clockwise"]
        A(("Node A<br/>1,000")) --> B(("Node B<br/>4,000")) --> D(("Node D, new<br/>5,500")) --> C(("Node C<br/>7,000"))
        C -->|"wraps to 0"| A
    end
    K1["user:17<br/>hash 2,500"] -.->|"stays on B"| B
    K2["user:42<br/>hash 5,100"] -.->|"moves from C to D"| D
    K3["user:99<br/>hash 8,200"] -.->|"wraps around to A"| A
```

Adding node D at position 5,500 moves only the keys between 4,001 and 5,500, and all of them come from C. Keys elsewhere on the ring, such as `user:17` and `user:99`, stay where they were.

### The ring

- Use a hash with a large output range (32, 64 or 128 bits) and treat that range as a circle, where the largest value wraps back to 0. Amazon's Dynamo paper, for example, hashes keys with MD5 into a 128-bit ring.
- Hash each node's ID to a position, and hash each key with the same function.
- A key belongs to the first node at or after its position, going clockwise. Past the top of the range, wrap to the start.
- Keep node positions in a sorted array; finding a key's owner is one hash plus a binary search.
- **Adding a node** takes over only the keys between it and the node before it, all from its clockwise neighbour. **Removing a node** hands its keys to that same neighbour. Every other key stays put.

### Virtual nodes

- With one point per node, the gaps between points are random and uneven. With 10 nodes placed at random, the busiest one typically owns two to three times its fair share.
- The fix is to give each physical node many points, called **virtual nodes** or **tokens**, for example by hashing `nodeA#0`, `nodeA#1` and so on. With 100 points per node, the busiest of 10 nodes usually ends up only 15–25% above average.
- The Dynamo paper lists three gains: when a node fails, its load spreads evenly over the remaining nodes; a new node takes a roughly equal share from every existing node; and a larger machine can simply get more virtual nodes.
- **The cost:** a bigger lookup table, many small ranges to move and repair, and more peers per node. Apache Cassandra 4.0 lowered its default `num_tokens` to 16 and uses a token allocation algorithm, rather than random placement, to keep so few tokens even. Its docs note that more tokens means sharing data with more peers, which lowers availability.

### Replication on the ring

To keep R copies, store each key on the first R **distinct physical nodes** clockwise from it, skipping extra virtual nodes of a machine already chosen. Dynamo builds its "preference list" this way. Many systems also skip nodes in the same rack or zone, so one failure can't take out every copy.

### Other ways to get the same property

- **Rendezvous (highest random weight) hashing:** score every node with `hash(key, node)` and pick the highest score. There is no ring, the spread is even, and removing a node moves only that node's keys. Each lookup hashes every node, so it suits small node sets. It was published by Thaler and Ravishankar in 1996.
- **Jump consistent hash:** a few lines of code, no memory and a very even spread (Lamping and Veach, Google, 2014). Buckets must be numbered 0 to N−1, so you can only add or remove the last one. It fits the shards of a data store better than a server pool where any member can fail.
- **Maglev hashing:** fills a fixed-size table (65,537 entries by default in Envoy) with node IDs, so a lookup is one array index. Envoy's docs say it builds and looks up much faster than its ring hash, but about twice as many keys move when hosts change.
- **Bounded loads:** cap every node at a factor of the average load, say 1.25×; a key whose node is full moves on to the next node clockwise that has room. Mirrokni, Thorup and Zadimoghaddam described it in 2016, and HAProxy offers it as `hash-balance-factor`.
- **Fixed hash slots:** Redis Cluster maps each key to one of 16,384 slots with `CRC16(key) mod 16384` and keeps an explicit table of which node owns each slot. Adding a node means moving chosen slots to it, not rehashing anything. It isn't a ring, but it reaches the same goal with more control.

## Trade-offs

| | `hash mod N` | Ring with virtual nodes | Rendezvous | Fixed hash slots |
|---|---|---|---|---|
| Keys moved when one node joins | Almost all: N/(N+1) | About 1/(N+1), from many nodes | About 1/(N+1), from every node | Only the slots you choose to move |
| Balance | Even | Good with enough virtual nodes | Even | As even as the slot assignment |
| Lookup cost | One hash | One hash plus a binary search | One hash per node | One hash plus a table lookup |
| State everyone must share | Node count | Node list | Node list | Slot-to-node table |
| Weighted nodes | Awkward | More virtual nodes | Weighted scores | More slots |
| Good fit | Pools whose size never changes | Caches, Dynamo-style stores, hash-based load balancing | Small node sets, choosing replicas | Stores that want explicit control over moves |

## When to use it

- **Cache clusters** where clients pick the node for each key and nodes come and go: client-side sharding over memcached, or proxy and CDN cache tiers.
- **Partitioned data stores** that add and remove nodes without a central directory, such as Dynamo-style key-value stores and Cassandra.
- **Load balancing with affinity:** route by user ID or URL so the same backend keeps seeing the same keys and keeps a warm local cache, while backends join and leave.
- **Not needed** when the number of shards is fixed for good, or when a metadata service already maps keys or ranges to nodes.
- **Not a good fit** for range queries: hashing scatters neighbouring keys, so a scan over a key range touches every node. Range partitioning keeps keys in order.

## Common pitfalls

- **Too few virtual nodes:** a few nodes quietly carry far more than their share. Check how much of the ring each node owns, not just how many nodes there are.
- **Clients that disagree on the ring:** different node lists, hash functions or point counts send the same key to different nodes, which shows up as random misses or lost writes. Publish membership from one source.
- **Hash functions that aren't stable:** Python's built-in `hash()` for strings changes from one process to the next. Use a stable, well-mixed hash such as MurmurHash, xxHash or MD5.
- **Hot keys:** consistent hashing spreads keys, not requests. One very popular key still lands on one node; cache it locally, replicate it or split it.
- **Cascading overload:** with one point per node, a failed node's whole load lands on a single neighbour, which may fail next. Virtual nodes or bounded loads spread that load out.
- **Cold new nodes:** a node joining a cache cluster starts empty, so every key it takes over misses at once. Add nodes one at a time, outside peak hours.
- **Flapping membership:** a node that keeps dropping out and coming back moves keys back and forth each time. Wait a while before taking a node off the ring.
- **Replicas in one failure domain:** walking the ring without skipping same-host or same-rack nodes can put every copy in one place.

## Examples

- **Growing a cache tier:** a 10-node cache tier grows to 11. With `mod N`, about 91% of keys map to a different node and the hit ratio collapses; with consistent hashing, about 1 key in 11 moves and the rest stay warm. NGINX does this for proxied traffic with `hash $request_uri consistent`, which uses the ketama method.
- **Mixed hardware:** in a key-value store, standard nodes get 100 virtual nodes each and nodes with twice the memory get 200, so each machine's share of keys matches its capacity.
- **User-aware routing:** a layer 7 proxy hashes a user ID header with Envoy's ring hash or Maglev policy, so each user's requests reach the instance that already has their data cached. When an instance is replaced, only its users move.
- **A viral item:** a cache tier routed by video ID sees one video take off and overload its node. With a balance factor of 1.25, requests beyond the cap spill over to the next node clockwise, and no node carries more than 125% of the average.

## Related topics

[Load balancing](02-load-balancing.md) · [Caching strategies and eviction policies](04-caching.md) · [Content delivery networks (CDN)](05-cdn.md) · [Pub/sub and event streaming](08-pub-sub-and-event-streaming.md) · [Stateless vs stateful services](../01-fundamentals/07-stateless-vs-stateful.md) · [Scalability](../01-fundamentals/01-scalability.md) · [Sharding and partitioning](../03-data-and-storage/04-sharding.md) · [Replication](../03-data-and-storage/03-replication.md) · Service discovery · Distributed rate limiter

## Recap

- Consistent hashing places nodes and keys on one ring, and each key belongs to the next node clockwise.
- Adding or removing a node moves only about 1/N of the keys, compared with almost all of them for `hash mod N`.
- Virtual nodes even out ownership, spread a failed node's load and let bigger machines take a bigger share.
- Rendezvous, jump, Maglev and fixed hash slots reach the same goal with different costs in lookup time, memory and control.
- It balances keys, not traffic: watch for hot keys, cold new nodes and clients that disagree on the node list.
