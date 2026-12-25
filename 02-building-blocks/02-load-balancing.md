# Load Balancing

## Overview

A **load balancer** sits in front of a group of servers and spreads incoming connections or requests across them. Clients talk to one stable address, and the load balancer picks a healthy server for each connection or request. Servers that fail health checks stop getting traffic. It is what makes a pool of identical servers look like one reliable service.

## Why it matters

- **It makes horizontal scaling work.** Adding capacity means adding a server to the pool, with no change for clients.
- **It hides failures.** Health checks take broken servers out of rotation, so one crashed instance doesn't turn into errors for users.
- **It makes deploys safe.** Servers can be drained, replaced and added back one at a time without downtime.
- **It is a natural place for shared edge work:** TLS termination, routing by host or path, connection limits and access logs.

## How it works

```mermaid
flowchart LR
    C[Clients] --> LB["Load balancer<br/>one stable address"]
    LB --> S1["Server 1<br/>healthy"]
    LB --> S2["Server 2<br/>healthy"]
    LB --> S3["Server 3<br/>healthy"]
    LB -.->|"health checks only"| S4["Server 4<br/>failing checks, no traffic"]
```

### Layer 4 vs layer 7

- **Layer 4 (transport):** balances TCP or UDP connections by addresses and ports, without reading the content. Each connection stays on one server for its whole life. It is fast and works with any protocol, but it can't route by URL and knows nothing about individual requests. AWS's Network Load Balancer, for example, hashes each TCP connection's protocol, addresses, ports and sequence number to pick one target for the life of that connection.
- **Layer 7 (application):** ends the client's connection, reads each HTTP request and sends it on over its own connections to the servers. It can route by host, path, header or cookie, terminate TLS, retry failed requests and balance individual requests rather than connections. The cost is more CPU per request and a little extra latency.

This difference matters for long-lived connections. HTTP/2 and gRPC send many requests over one TCP connection, so a layer 4 balancer pins all of a client's requests to the same server. Spreading them evenly needs a layer 7 proxy or client-side balancing.

### Choosing a server

- **Round robin:** each server in turn. Even and simple when requests cost about the same. **Weighted** round robin gives larger servers a bigger share.
- **Least connections / least outstanding requests:** send to the server with the fewest open connections or in-flight requests. It adapts when some requests take 10 ms and others take 2 s.
- **Power of two choices:** pick two servers at random and use the less busy one. It is cheap, beats pure random by a wide margin, and avoids **herd behaviour**, where several load balancers with the same stale view all rush to the server that looked idlest. NGINX offers it as `random two`.
- **Hashing on a key** (client IP, user ID or URL): the same key always reaches the same server, which helps caches and stateful backends. Plain `hash mod N` remaps most keys when a server is added or removed; consistent hashing moves only a small share.

AWS's Application Load Balancer, for example, offers round robin (the default), least outstanding requests and weighted random.

### Health checks

- **Active checks:** the load balancer probes each server on a schedule, with a TCP connect or an HTTP request to an endpoint such as `/health`. A server is marked down after several failures in a row and back up after several successes. HAProxy's defaults, for example, are a check every 2 seconds, down after 3 failures and up after 2 successes.
- **Passive checks:** watch real traffic and stop sending to a server that returns errors or refuses connections. Envoy calls this **outlier detection**: a host with too many consecutive 5xx responses is ejected for a while, and the ejection gets longer each time it happens again.

### Draining, affinity and redundancy

- **Connection draining:** a server being removed gets no new requests, but in-flight ones are allowed to finish. AWS calls this the deregistration delay, 300 seconds by default.
- **Session affinity (sticky sessions):** a cookie pins a client to one server. Useful for older apps that keep sessions in memory, but it spreads load unevenly; see [Stateless vs stateful services](../01-fundamentals/07-stateless-vs-stateful.md).
- **No single point of failure:** run load balancers as an active/standby pair that shares a floating virtual IP, run several active nodes behind DNS or anycast, or use a managed cloud load balancer that handles this for you. keepalived, for example, uses VRRP: the backup takes over the virtual IP when the primary stops sending its regular advertisements.
- **Where balancing happens:** a dedicated proxy (HAProxy, NGINX, Envoy or a cloud load balancer), a sidecar proxy next to each service in a service mesh, or the client itself, which gets the server list from service discovery and picks a server for each request.
- **Global vs local:** [DNS](01-dns.md) or anycast picks the region; a load balancer inside the region picks the server.

## Trade-offs

| | Layer 4 proxy | Layer 7 proxy | Client-side balancing |
|---|---|---|---|
| What gets balanced | Connections | Requests | Requests |
| Routing by URL, header or cookie | No | Yes | Only if the client library supports it |
| Overhead | Lowest | Higher (parses every request) | No extra network hop |
| Long-lived HTTP/2 and gRPC connections | Uneven: each connection is pinned | Even | Even |
| Visibility into status codes and latency | Little | Full, per request | Spread across every client |
| Who must be trusted | Nothing special | Nothing special | Every client, in every language used |
| Operational burden | Low | Medium | Logic and upgrades in every client |

## When to use it

- **Whenever more than one instance serves the same thing:** web and API tiers, internal services, workers that accept connections.
- **Layer 7** for websites and HTTP or gRPC APIs: path-based routing, TLS termination, per-request balancing and retries.
- **Layer 4** for non-HTTP protocols (database connections, MQTT, game servers, custom TCP or UDP), very high connection rates, or when encrypted traffic must pass through to the servers untouched.
- **Client-side or service mesh** for heavy internal service-to-service traffic, where an extra hop matters and the clients are trusted.
- **Not on its own** for spreading traffic across regions (that is DNS or anycast), and not as a fix for a bottleneck in a shared database behind the servers.

## Common pitfalls

- **Health checks that are too shallow or too deep:** a `/health` that returns 200 whenever the process is running misses a broken database connection, while a check that fails whenever a shared dependency is slow can take every server out of rotation at once.
- **Round robin with uneven requests:** a few heavy requests pile up on unlucky servers. Use least outstanding requests or power of two choices.
- **Flooding a new server:** least connections sends a burst of traffic to a freshly added server because it has zero connections, often before its caches are warm. Use a slow-start setting that ramps traffic up gradually.
- **Long-lived connections never rebalance:** after scaling out, gRPC, HTTP/2 and WebSocket clients stay on the old servers and the new ones sit idle. Balance per request, or limit connection age so clients reconnect.
- **Retries that multiply load:** retries at the load balancer, the client and each service in a chain can turn one slow server into an overload. Limit retries to one layer and use budgets.
- **Losing the client's real IP:** behind a proxy, servers see the load balancer's address. Pass it in `X-Forwarded-For` or the PROXY protocol, and trust those values only when they come from your own load balancer.
- **Draining time too short for the workload:** deploys cut off long uploads, streams or reports mid-flight.

## Examples

- **Web app behind a managed layer 7 load balancer:** HTTPS ends at the load balancer, `/api/*` goes to the API pool and everything else to the web pool, and each pool is health-checked on `/healthz`. During a deploy, each instance is drained before it is stopped.
- **gRPC services after a scale-out:** a service grows from 3 to 10 pods, but the original 3 still carry almost all traffic because clients keep their HTTP/2 connections open. Adding per-request balancing through a sidecar proxy spreads the load across all 10.
- **Self-hosted edge:** two HAProxy nodes share a floating IP through keepalived. When the active node fails, the standby takes over the IP and traffic keeps flowing.
- **Cache cluster:** requests are routed by consistent hashing on the URL, so each cache node holds its own slice of keys, and adding a node moves only a small fraction of them.

## Related topics

[Scalability](../01-fundamentals/01-scalability.md) · [Stateless vs stateful services](../01-fundamentals/07-stateless-vs-stateful.md) · [Availability, SLAs, SLOs and SLIs](../01-fundamentals/03-availability-and-slos.md) · [DNS](01-dns.md) · [Reverse proxy and API gateway](03-reverse-proxy-and-api-gateway.md) · [Consistent hashing](09-consistent-hashing.md) · Service discovery · Timeouts, retries and exponential backoff · Circuit breakers and bulkheads

## Recap

- A load balancer spreads connections or requests across a pool of servers behind one stable address, and keeps traffic away from unhealthy ones.
- Layer 4 balances connections quickly for any protocol; layer 7 understands HTTP, so it can route, terminate TLS and balance each request.
- Round robin suits uniform requests; least outstanding requests and power of two choices handle uneven load; hashing keeps a key on one server.
- Active and passive health checks, connection draining and slow start keep failures and deploys invisible to users.
- Make the load balancer itself redundant, and watch for long-lived connections, shallow health checks and stacked retries.
