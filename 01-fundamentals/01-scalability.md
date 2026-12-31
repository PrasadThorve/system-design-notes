# Scalability: Vertical vs Horizontal Scaling

## Overview

**Scalability** is a system's ability to handle more load (users, requests or data) by adding resources, while keeping performance acceptable. There are two basic ways to add resources: make one machine bigger (**vertical scaling**) or add more machines (**horizontal scaling**).

## Why it matters

Load rarely stays flat. A product grows, a sale brings a traffic spike, or data piles up over the years. A system that can't scale either slows down, fails under load, or needs a costly redesign at the worst possible time.

Before choosing how to scale, define the **load parameters** that matter for the system:

- Requests per second (and the peak, not just the average)
- Read-to-write ratio
- Number of concurrent users or connections
- Total data size and how fast it grows

## How it works

```mermaid
flowchart LR
    subgraph V["Vertical scaling (scale up)"]
        U1[Clients] --> S1["One larger server<br/>8 vCPU → 64 vCPU"]
    end
    subgraph H["Horizontal scaling (scale out)"]
        U2[Clients] --> LB[Load balancer]
        LB --> A1[Server 1]
        LB --> A2[Server 2]
        LB --> A3[Server N]
    end
```

### Vertical scaling (scale up)

Move to a machine with more CPU, memory, faster disks or a better network.

- No code changes, and no new components to run.
- Data stays on one machine, so transactions and consistency stay simple.
- Every machine has a ceiling, and the largest instances cost far more per unit of capacity.
- One machine is still a **single point of failure**, and upgrading often needs downtime.

### Horizontal scaling (scale out)

Run several machines and spread the load across them, usually behind a **load balancer**.

- Capacity grows by adding nodes, often automatically (**autoscaling**).
- If one node fails, the others keep serving, which improves availability.
- Brings distributed-system problems: routing, shared state, data partitioning, consistency and network failures.

### What horizontal scaling needs

1. **Stateless application servers:** any server can handle any request. Session data lives in a shared store (such as Redis or a database), not in a server's memory.
2. **A load balancer** to spread requests and remove unhealthy nodes.
3. **A data tier that can keep up**, using caching, read replicas and eventually sharding.
4. **Idempotent operations**, so a retried request on another node doesn't cause duplicate side effects.

## Trade-offs

| | Vertical scaling | Horizontal scaling |
|---|---|---|
| Complexity | Low | High (distributed system) |
| Upper limit | Size of the largest machine | Practically very high |
| Fault tolerance | Single point of failure | Survives node failures |
| Cost curve | Rises steeply at the top end | Grows roughly with nodes added |
| Downtime to scale | Often needed | Usually none |
| Data consistency | Simple (one node) | Harder (many nodes) |

## When to use it

- **Vertical first** for early-stage systems, small teams and databases. It's the quickest win and avoids complexity you don't need yet.
- **Horizontal** for stateless web and API tiers early on (it's cheap to do there), and for any component whose load can outgrow one machine or that must stay up when a node fails.
- **Common real-world pattern:** scale the application tier horizontally, scale the primary database vertically, then add read replicas and caching, and shard only when writes or data size outgrow one machine.

## Common pitfalls

- **Keeping sessions in server memory:** users get logged out when the load balancer sends them to a different server. Use a shared session store or stateless tokens.
- **Scaling the wrong tier:** adding application servers doesn't help if the database is the bottleneck. Measure first.
- **Assuming linear gains:** shared resources, locks and coordination mean 10× the servers rarely gives 10× the throughput.
- **Autoscaling too slowly:** new instances take time to start. For sudden spikes, keep headroom or pre-scale before known events.
- **Confusing scalability with performance:** a system can be fast for one user and still collapse under load, or scale well while each request is slow.

## Examples

- **Online store during a sale:** the web tier autoscales from 4 to 40 instances behind a load balancer, while a cache absorbs repeated product-page reads.
- **Reporting database:** a single relational database is moved to a larger instance and given read replicas for heavy reports, instead of being sharded early.

## Related topics

[Load balancing](../02-building-blocks/02-load-balancing.md) · [Caching](../02-building-blocks/04-caching.md) · [Stateless vs stateful services](07-stateless-vs-stateful.md) · [Replication](../03-data-and-storage/03-replication.md) · [Sharding and partitioning](../03-data-and-storage/04-sharding.md)

## Recap

- Scalability means handling more load by adding resources without losing acceptable performance.
- Vertical scaling is simple but has a hard ceiling and a single point of failure.
- Horizontal scaling removes the ceiling and adds fault tolerance, at the cost of distributed-system complexity.
- Horizontal scaling works best with stateless servers, a load balancer and a data tier that can keep up.
- Measure where the bottleneck is before deciding what to scale.
