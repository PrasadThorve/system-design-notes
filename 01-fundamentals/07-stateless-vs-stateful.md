# Stateless vs Stateful Services

## Overview

A **stateless service** keeps nothing about a client between requests: each request carries what the service needs, or the service reads it from a shared store. A **stateful service** keeps data in its own memory or on its own disk that later requests depend on, so it matters which instance handles a request. Most systems use both: a stateless application tier in front of a few stateful components such as databases, caches and message brokers.

## Why it matters

Where state lives decides how easily a component can scale, survive failures and be deployed.

- **Stateless instances are interchangeable.** A load balancer can send any request to any instance, and instances can be added, removed or replaced at any time.
- **Stateful instances are not.** Requests must reach the instance that holds the data, losing an instance can lose data, and adding one means moving data onto it.

Pushing state out of most services and into a few components built to hold it keeps the hard problems (replication, consistency, backups, failover) in one place instead of spreading them everywhere.

## How it works

```mermaid
flowchart LR
    subgraph SF["Stateful: state inside the server"]
        C1[Client] --> LB1["Load balancer<br/>(sticky sessions)"]
        LB1 --> S1["Server A<br/>holds this client's session"]
        LB1 -.-> S2["Server B<br/>holds other sessions"]
    end
    subgraph SL["Stateless: state in shared stores"]
        C2[Client] --> LB2[Load balancer]
        LB2 --> A1[App 1]
        LB2 --> A2[App 2]
        LB2 --> A3[App N]
        A1 --> ST["Session store<br/>and database"]
        A2 --> ST
        A3 --> ST
    end
```

### What counts as state

- **Session data:** who is logged in, a shopping cart, progress through a multi-step form.
- **Connection state:** an open WebSocket, a streaming response, an upload in progress, a client's subscriptions on a chat server.
- **Local data:** files on local disk, in-process caches, in-memory counters, background work not yet saved anywhere.
- **The data itself:** databases, caches, queues and search indexes are stateful by nature.

### Making a service stateless

State doesn't disappear; it moves somewhere else.

1. **A shared store:** sessions go into Redis, Memcached or a database, ideally with an expiry time. Any instance reads them on each request.
2. **The client:** a signed token (such as a JWT) or a signed cookie carries the user's identity and claims. The server checks the signature instead of looking anything up.
3. **Object storage** for uploaded files, instead of the instance's local disk.
4. **A queue or database** for background work, so a crash or redeploy doesn't lose it.

Local memory and disk are still fine as a cache, as long as the service works correctly when that cache is empty. HTTP itself is defined as a stateless protocol; cookies and tokens are how applications build sessions on top of it.

### Running stateful services

When a component must hold state, it needs extra machinery:

- **Session affinity (sticky sessions):** the load balancer pins a client to one instance, usually with a cookie. Simple, but load spreads unevenly and sessions are lost when that instance goes away.
- **Partitioning:** each instance owns a slice of the keys (for example by user ID), and a routing layer sends each request to the owner.
- **Replication:** copies on other nodes so one failure doesn't lose data, plus a way to decide which copy takes writes.
- **Stable identity and storage:** in Kubernetes, a StatefulSet gives each pod a fixed name (`db-0`, `db-1`, …) and its own persistent volume that follows it when it is rescheduled, and it starts, scales and updates pods in order. Stateless apps use a Deployment, where pods are identical and replaceable.

## Trade-offs

| | Stateless | Stateful |
|---|---|---|
| Scaling out | Add instances; any one can serve any request | Data must be moved or re-partitioned onto new nodes |
| Instance failure | Retry on another instance; nothing lost | Data in memory is lost unless replicated; needs failover |
| Load balancing | Any algorithm works | Needs affinity or key-based routing; hot spots are common |
| Deploys and autoscaling | Replace instances freely | Needs draining, handover or ordered restarts |
| Latency | Extra round trip to fetch state | State already in memory; fastest access |
| Where complexity lives | In the shared store the service depends on | Inside the service (replication, recovery, rebalancing) |
| Long-lived connections | Awkward fit | Natural fit (WebSockets, streaming, game sessions) |

## When to use it

- **Stateless by default** for web servers, API services, queue workers and serverless functions.
- **Stateful where holding data is the job:** databases, caches, message brokers, search indexes and coordination services.
- **Stateful where locality pays off:** real-time connections such as chat, multiplayer games and collaborative editing, where keeping state in memory saves a store round trip on every message.
- **Sticky sessions** as a stopgap for an older application that keeps sessions in memory, not as the long-term design.

## Common pitfalls

- **Hidden local state:** files written to local disk, scheduled jobs that run on every instance, or rate-limit counters kept in memory, so each instance only counts its own share of traffic.
- **Relying on sticky sessions:** a crash or deploy logs users out, busy clients pile onto one instance, and newly added instances only receive new users.
- **Turning the shared store into a single point of failure:** moving every session into one Redis node just moves the problem. Replicate it, and decide what happens when it is slow or down.
- **Forgetting that client tokens are hard to take back:** a signed token stays valid until it expires. Revoking it early needs a deny list, which is server-side state again. Tokens also grow with every claim and travel on every request.
- **Treating stateful nodes like stateless ones:** killing a database pod or reshuffling a cache cluster as casually as a web server can lose data or cause a flood of cache misses.
- **Calling the whole system stateless:** the services may be, but the stores behind them are not, and that is usually where the scaling limit sits.

## Examples

- **Shopping cart:** carts live in the memory of the server that first served each user, so every deploy empties them. Moving carts into Redis with a 7-day expiry lets any instance serve any user and lets the web tier autoscale.
- **Chat gateway:** each user holds a WebSocket to one gateway server, which is stateful by nature. A registry maps user ID to gateway so messages are forwarded to the right server; if a gateway dies, its clients reconnect elsewhere and register again.
- **Database on Kubernetes:** a three-node replicated database runs as a StatefulSet whose pods keep their names and volumes across restarts, while the API in front runs as a Deployment that scales from 3 to 30 pods with traffic.
- **API login:** the API issues short-lived signed access tokens that every service can check without a lookup, plus a longer-lived refresh token stored server side so a session can be revoked.

## Related topics

[Scalability](01-scalability.md) · [Availability, SLAs, SLOs and SLIs](03-availability-and-slos.md) · [Consistency models](05-consistency-models.md) · [Load balancing](../02-building-blocks/02-load-balancing.md) · [Caching strategies and eviction policies](../02-building-blocks/04-caching.md) · [Consistent hashing](../02-building-blocks/09-consistent-hashing.md) · [Replication](../03-data-and-storage/03-replication.md) · [Sharding and partitioning](../03-data-and-storage/04-sharding.md) · Authentication and authorization

## Recap

- A stateless service keeps nothing between requests; a stateful one holds data that later requests depend on.
- Stateless instances are interchangeable, which makes scaling, failover and deploys simple.
- Making a service stateless moves state into shared stores, signed client tokens, object storage or queues; it doesn't remove it.
- Stateful components need affinity or partitioned routing, replication and stable identity and storage.
- Keep most services stateless and concentrate state in a few components designed to hold it.
