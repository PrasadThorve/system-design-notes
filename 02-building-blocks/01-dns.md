# DNS (Domain Name System)

## Overview

**DNS** turns names people can remember, such as `www.example.com`, into the addresses and other details machines need, such as `203.0.113.10`. It is a distributed, hierarchical database: no single server knows every name, but each server knows who to ask next. Almost every request in a system starts with a DNS lookup, so DNS is both a building block and a tool for steering traffic.

## Why it matters

- **It decouples names from servers.** Clients keep using the same name while the addresses behind it change during scaling, migrations and failovers.
- **It is the first hop of every request.** A slow or broken DNS setup makes a healthy system look down, and lookup time adds to every new connection.
- **It steers traffic.** DNS can send users to the nearest region, split traffic between versions, or move users away from a failed data center.
- **Its caching shapes how fast changes take effect.** Every answer is cached for a set time, which keeps DNS fast and cheap but means a change is never instant.

## How it works

```mermaid
sequenceDiagram
    participant C as Client<br/>(stub resolver)
    participant R as Recursive resolver
    participant Root as Root server
    participant TLD as .com TLD server
    participant Auth as Authoritative server<br/>for example.com
    C->>R: Address of www.example.com?
    R->>Root: www.example.com?
    Root-->>R: Ask the .com servers (referral)
    R->>TLD: www.example.com?
    TLD-->>R: Ask ns1.example.com (referral)
    R->>Auth: www.example.com?
    Auth-->>R: 203.0.113.10, TTL 300 s
    R-->>C: 203.0.113.10 (cached for up to 300 s)
```

### Names, zones and delegation

A name is read from right to left: the root, then a **top-level domain (TLD)** such as `com`, then `example.com`, then `www.example.com`. Each part of the tree is a **zone** served by **authoritative name servers**. A parent zone hands a child zone to its own servers with **NS records**; when those servers sit inside the child zone itself, the parent also stores their addresses (**glue records**) so resolvers can reach them.

### Resolving a name

1. The application asks the operating system, which checks the hosts file and any local cache, then hands the query to its **stub resolver**.
2. On a miss, the stub asks a **recursive resolver**: the ISP's, a company's, a cloud network's, or a public one.
3. If the resolver has nothing cached, it walks the tree: a **root server** refers it to the TLD servers, the TLD servers refer it to the domain's authoritative servers, and those return the answer. There are 13 named root server identities (`a` to `m`), and each is run as many anycast copies around the world.
4. Every layer caches the answer for its **TTL** (time to live, in seconds). Most lookups never leave the resolver's cache, so the full walk is rare.

Resolvers also cache "this name doesn't exist" (**NXDOMAIN**) answers, for the lower of two values taken from the zone's SOA record (its TTL and its MINIMUM field).

### Common record types

- **A / AAAA:** the IPv4 / IPv6 address for a name.
- **CNAME:** "this name is an alias of that name". A name with a CNAME can't have any other records, so it can't be used at the zone apex (`example.com` itself, which must hold SOA and NS records). Many DNS providers offer an alias-style record or "CNAME flattening" for the apex instead.
- **NS:** which servers are authoritative for a zone.
- **MX:** the mail servers for a domain, with priorities.
- **TXT:** free text, used for domain ownership checks and email policies such as SPF and DKIM.
- **SRV:** the host and port of a named service.
- **SOA:** zone metadata, including the values used for negative caching.
- **CAA:** which certificate authorities may issue TLS certificates for the domain.

### Transport and security

Most queries are a single UDP packet to port 53. If an answer is too large, the server sets the **truncated** flag and the resolver repeats the query over TCP, so TCP support is required, not optional. DNS Flag Day 2020 recommended an EDNS buffer size of 1,232 bytes to avoid IP fragmentation. **DNS over TLS** (port 853) and **DNS over HTTPS** encrypt queries between a client and its resolver. **DNSSEC** signs records so resolvers can detect forged answers, but it does not encrypt anything.

### DNS as a traffic tool

- **Round robin:** several A records for one name spread clients across addresses.
- **Policy-based answers:** managed DNS services can answer differently per client: weighted (canary releases), latency-based or geolocation (nearest region), and failover backed by health checks. Amazon Route 53, for example, offers all of these as routing policies.
- **Service discovery:** inside a Kubernetes cluster, each Service gets a DNS name such as `orders.shop.svc.cluster.local` that resolves to a stable cluster IP, while the pods behind it come and go.

## Trade-offs

| | Short TTL (about 30–300 s) | Long TTL (hours to a day) |
|---|---|---|
| Speed of changes and failover | Fast: most clients see a new answer within minutes | Slow: old answers live on for hours |
| Lookup latency for users | More cache misses and full lookups | Mostly served from cache |
| Load on authoritative servers | Many more queries (and higher cost where the provider bills per query) | Few queries |
| During a DNS provider outage | Cached answers expire quickly, so users lose access sooner | Cached answers keep working for a while |
| Good fit | Records behind failover, migrations and cutovers | Stable records such as NS, MX and verification TXT |

## When to use it

- **Use DNS** to map stable names to entry points (load balancers, CDNs, gateways), to pick a region for each user, for coarse failover between regions, and for service discovery inside a cluster.
- **Use a load balancer, not DNS,** to spread load across individual servers and remove unhealthy ones within seconds. DNS answers are cached, clients may pin the first address they get, and DNS knows nothing about server load. A common split: DNS chooses the region, the load balancer chooses the server.
- **Use a CNAME** to point at a hostname you don't control, such as a CDN or SaaS endpoint, and an A/AAAA or alias-style record at the apex.
- **Use a managed, anycast DNS provider** for public domains, and consider a second provider for domains the business can't afford to lose.

## Common pitfalls

- **Expecting changes to be instant:** with a one-day TTL, some users keep the old address for a day. Lower the TTL at least one old-TTL period before a planned change, then raise it again afterwards.
- **Clients that cache beyond the TTL:** long-running processes, connection pools and some runtimes keep an old address far longer than the TTL. Test failover with real clients, not just `dig`.
- **DNS as the only health check:** DNS failover reacts in minutes, not seconds, and some clients never re-resolve. Pair it with load balancer health checks.
- **Negative caching surprises:** querying a name before it exists caches the "doesn't exist" answer, so a record created a moment later can still fail for a while.
- **Blocking TCP port 53:** small queries work, but large answers (many records, DNSSEC signatures) fail in confusing ways.
- **A single point of failure at the edge:** one DNS provider, a lapsed domain registration, or NS records at the registrar still pointing to an old provider can take everything offline while the servers are healthy.

## Examples

- **Region failover:** `api.example.com` uses failover routing with health checks and a 60-second TTL. When the primary region's load balancer fails its checks, DNS starts returning the secondary region's address, and most clients move within a few minutes.
- **Moving to a new host:** two days before the switch, the team lowers the A record's TTL from 86,400 to 300 seconds. They change the record, keep the old servers running until traffic to them drains, then raise the TTL again.
- **Serving through a CDN:** `www.example.com` is a CNAME to the CDN's hostname, and the apex `example.com` uses the DNS provider's alias-style record (or redirects to `www`), because a CNAME can't sit at the apex.
- **Internal service calls:** a checkout pod calls `orders.shop.svc.cluster.local`. Cluster DNS returns the Service's stable IP, so pods behind it can be replaced or rescaled without any client changes.

## Related topics

[Availability, SLAs, SLOs and SLIs](../01-fundamentals/03-availability-and-slos.md) · [Latency vs throughput](../01-fundamentals/02-latency-vs-throughput.md) · [Stateless vs stateful services](../01-fundamentals/07-stateless-vs-stateful.md) · [Load balancing](02-load-balancing.md) · [Content delivery networks (CDN)](05-cdn.md) · [Caching strategies and eviction policies](04-caching.md) · Service discovery

## Recap

- DNS maps names to addresses through a hierarchy of root, TLD and authoritative servers, with recursive resolvers doing the lookups for clients.
- Every answer is cached for its TTL, which makes DNS fast but means changes and failovers spread gradually.
- Short TTLs give faster changes at the cost of more queries; long TTLs give speed and resilience at the cost of slow changes.
- DNS is good for coarse routing (regions, failover, canaries) and service discovery, but per-server load balancing belongs in a load balancer.
- Plan record changes ahead, allow TCP for DNS, avoid a single DNS provider for critical domains, and test failover with real clients.
