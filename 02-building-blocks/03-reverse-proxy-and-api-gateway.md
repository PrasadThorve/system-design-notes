# Reverse Proxy and API Gateway

## Overview

A **reverse proxy** is a server that sits in front of one or more backend servers and accepts requests on their behalf. Clients connect to the proxy, the proxy forwards each request to a backend and passes the response back, and clients never talk to the backends directly. An **API gateway** is a reverse proxy built for APIs: on top of forwarding, it handles authentication, rate limits, routing across many services and per-client usage tracking.

## Why it matters

- **One front door.** Clients see a single address, while the servers behind it can be added, moved, split or replaced without clients noticing.
- **Shared work in one place.** TLS, authentication, rate limiting, compression and access logs are handled once at the edge instead of in every service, in every language.
- **Protection for backends.** The proxy hides internal hosts, absorbs slow or abusive clients and rejects bad traffic before it reaches application code.
- **A stable API over a changing backend.** With many services, the gateway keeps one public API while the services behind it are split, renamed or versioned.

## How it works

```mermaid
flowchart LR
    C["Clients<br/>web, mobile, partners"] --> G["Reverse proxy / API gateway<br/>TLS, auth, rate limits, routing"]
    G -->|"/users/*"| U[User service]
    G -->|"/orders/*"| O[Order service]
    G -->|"/search/*"| S[Search service]
    G -.->|"token signing keys"| A[Identity provider]
    G -.->|"shared counters"| R[("Rate limit store")]
```

### Forward proxy vs reverse proxy

- A **forward proxy** acts for clients: a company's outbound proxy sends employees' requests to the internet and can filter or log them. The destination sees the proxy, not the client.
- A **reverse proxy** acts for servers: it receives traffic from the internet and passes it inward. The client sees the proxy, not the servers.

### What a reverse proxy does

- **TLS termination:** decrypts HTTPS at the proxy, so certificates live in one place. Traffic to the backends can be encrypted again where the internal network isn't trusted.
- **Load balancing and routing:** picks a healthy backend and routes by host or path; see [Load balancing](02-load-balancing.md).
- **Caching and compression:** serves static files and repeated responses itself, and compresses responses for clients.
- **Buffering:** reads a slow client's upload, or holds a response for a client on a slow mobile link, so a backend worker isn't tied up for the whole transfer.
- **Forwarding headers:** backends see only the proxy's address, so the proxy passes the client's real address and original protocol in `X-Forwarded-For` and `X-Forwarded-Proto`, or in the standard `Forwarded` header (RFC 7239).
- **Limits:** caps request size, connection counts and timeouts. NGINX, for example, rejects request bodies over 1 MB by default with a 413 (Request Entity Too Large) error, set by `client_max_body_size`.

### What an API gateway adds

- **Authentication:** checks API keys, OAuth 2.0 access tokens or JWTs, rejects bad ones, and passes a verified identity (such as a user ID) to services in a header.
- **Rate limiting and quotas:** per client, per API key or per plan. Amazon API Gateway, for example, throttles with a token bucket, allows 10,000 requests per second per account in most Regions by default (with a bucket of 5,000 for bursts), and returns `429 Too Many Requests` when the limit is hit. Its usage plans set per-client limits tied to API keys.
- **Routing across services and versions:** `/v1/orders` to one service, `/v2/orders` to another, or a small share of traffic to a canary.
- **Request and response changes:** add or remove headers and fields, or translate between protocols, such as JSON over HTTP outside and gRPC inside.
- **Aggregation:** one client call fans out to several services and returns a combined response, saving mobile clients several round trips.
- **Per-route observability:** request counts, error rates and latency per API and per client, plus a trace ID added to each request.

### Backend for frontend (BFF)

Instead of one general gateway, each type of client gets its own thin gateway: one for the web app, one for the mobile app, one for partners. Each one shapes responses for its client, and the team that owns the client usually owns its BFF.

### Where they sit

A typical path is DNS → CDN → load balancer → API gateway → services. The layers often merge: a managed layer 7 load balancer can terminate TLS and route by path, and many gateway products also balance load. The gateway handles **north-south** traffic (clients to services). Traffic between services (**east-west**) usually uses client-side balancing or a service mesh instead. In Kubernetes, the Ingress API is frozen, and the project recommends the newer Gateway API for configuring this kind of proxy.

## Trade-offs

| | Clients call services directly | Reverse proxy | API gateway |
|---|---|---|---|
| Client knows the internal layout | Yes | No | No |
| TLS, compression, buffering | In every service | At the proxy | At the gateway |
| Auth, quotas, API keys | In every service | Basic, if any | Built in |
| Routing across many services | Client must know each one | By host or path | By path, version, client or plan |
| Extra network hop | None | One | One, with more work per request |
| Main risk | Duplicated, inconsistent logic | Proxy must be redundant | Bottleneck, or a shared monolith |
| Operational burden | Spread across services | Low | Medium to high |

## When to use it

- **Reverse proxy:** in front of almost any web application or API, even a single monolith, for TLS, static files, buffering, limits and zero-downtime deploys.
- **API gateway:** for public or partner APIs that need keys, quotas and usage tracking, and when many services should look like one API to clients.
- **BFF:** when web, mobile and partner clients need very different response shapes, or are owned by different teams.
- **Not needed** for a small internal app with one client, where a plain reverse proxy is enough. Not the right tool for service-to-service calls inside the system; use service discovery with client-side balancing or a service mesh.

## Common pitfalls

- **Business logic in the gateway:** orchestration, pricing rules or data joins creep in until every change waits on the gateway team. Keep it to cross-cutting concerns.
- **A single gateway instance:** the front door becomes a single point of failure and a bottleneck. Run several stateless instances behind a load balancer, with shared state such as rate limit counters in a fast shared store.
- **Trusting identity headers from clients:** if services trust a header such as `X-User-Id`, the gateway must strip any copy the client sent and set its own, and services must accept traffic only from the gateway.
- **Mismatched timeouts:** if the gateway gives up before the backend, the client gets a 504 while the backend still finishes the work, and a retry may repeat it. Each inner layer should time out before the layer in front of it, and retried operations should be idempotent.
- **Broken streaming and WebSockets:** a proxy that buffers responses delivers server-sent events and streamed LLM output in bursts, and WebSocket upgrades fail unless the proxy passes them on. NGINX, for example, needs the `Upgrade` and `Connection` headers set explicitly to proxy WebSockets.
- **Surprise defaults:** default body size limits reject large uploads, and default timeouts cut off long requests and idle connections. Set limits per route on purpose.
- **Retries and limits at every layer:** when the CDN, gateway and services each retry or each rate-limit on their own, load multiplies and clients get confusing errors. Decide which layer owns each job.

## Examples

- **Monolith behind NGINX:** NGINX terminates HTTPS, serves `/static/` from disk, compresses responses and forwards everything else to the app on port 8000, setting `X-Forwarded-For` so the app logs real client addresses.
- **Public API with plans:** a managed gateway checks each request's API key, applies the free plan's 10 requests per second or the paid plan's 500, routes `/v1/payments/*` and `/v1/invoices/*` to separate services, and reports usage per customer for billing.
- **Mobile home screen:** a mobile BFF turns one app request into parallel calls to the profile, recommendations and notifications services, and returns only the fields the screen shows.
- **Moving off a monolith:** the gateway sends `/search/*` to a new search service and everything else to the monolith. More paths move over one at a time, with no change for clients.

## Related topics

[Load balancing](02-load-balancing.md) · [DNS](01-dns.md) · [Stateless vs stateful services](../01-fundamentals/07-stateless-vs-stateful.md) · [Scalability](../01-fundamentals/01-scalability.md) · [Caching strategies and eviction policies](04-caching.md) · [Content delivery networks (CDN)](05-cdn.md) · [Rate limiting algorithms](06-rate-limiting.md) · Monolith vs microservices · Service discovery · Authentication and authorization · Timeouts, retries and exponential backoff · Observability: logs, metrics and traces

## Recap

- A reverse proxy accepts requests for a group of servers, hides them behind one address, and handles TLS, routing, buffering and limits.
- An API gateway is a reverse proxy for APIs that adds authentication, rate limits and quotas, routing across services, transformation and per-client metrics.
- A backend for frontend gives each client type its own thin gateway shaped to its needs.
- Gateways handle client-to-service traffic; service-to-service traffic usually goes through client-side balancing or a service mesh.
- Keep the gateway thin, redundant and stateless, strip untrusted identity headers, and line up timeouts, retries and limits across layers.
