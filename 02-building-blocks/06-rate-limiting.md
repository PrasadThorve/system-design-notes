# Rate Limiting Algorithms

## Overview

**Rate limiting** caps how many requests a client can make in a given time, such as 100 requests per minute per API key. Requests over the limit are rejected (usually with `429 Too Many Requests`), delayed or queued. The algorithm decides how requests are counted over time, and with that, how much bursting is allowed, how exact the limit is and how much state each client needs.

## Why it matters

- **It protects shared capacity.** One client stuck in a retry loop, a scraper or a bad deploy can use up the capacity that every other client depends on.
- **It keeps tenants fair.** In a multi-tenant system, per-client limits stop one noisy customer from slowing down everyone else.
- **It controls cost.** Some calls are expensive: sending an SMS, calling a paid third-party API or running a large model. A limit puts a ceiling on the bill.
- **It slows abuse.** Brute-force logins, credential stuffing and data enumeration all need many requests. A limiter does not stop a large flood on its own, though, because every request still reaches it; that work belongs further upstream, at the CDN or network edge.

## How it works

```mermaid
flowchart LR
    C[Client] --> L["Rate limiter<br/>(gateway or middleware)"]
    L -->|"1. atomic update for key<br/>API key + route"| S[("Shared store<br/>counters or buckets")]
    S -->|"2. new state"| L
    L -->|"3a. within limit"| A[Service]
    L -->|"3b. over limit"| R["429 Too Many Requests<br/>+ Retry-After"]
```

Every request maps to a **key**: a user ID, API key, IP address, route, or a mix such as "API key + route". The limiter updates the state for that key and decides. Limits can apply at several layers: the CDN or WAF, the API gateway, inside a service for one expensive endpoint, and on outbound calls to a provider that has its own limits.

### Fixed window counter

Count requests per key in fixed slots, such as one counter per calendar minute. In Redis this is an `INCR` on a key like `rl:{client}:{minute}` with an `EXPIRE` to clean up.

- One small counter per key, and very cheap.
- **Boundary bursts:** with a limit of 100 per minute, a client can send 100 at 0:59 and 100 more at 1:00, which is 200 requests in about two seconds.

### Sliding window log

Store the timestamp of each accepted request, for example in a Redis sorted set. On each request, drop timestamps older than the window, count the rest and compare with the limit.

- Exact: no point in time ever has more than the limit in the trailing window.
- Memory grows with the limit, because a limit of 1,000 per hour can mean 1,000 timestamps per key. Log only accepted requests, or a client that keeps retrying never gets out.

### Sliding window counter

Keep the fixed-window counters for the current and previous windows, and estimate the trailing count by weighting the previous one by how much of it still overlaps:

`estimate = current + previous × (1 − elapsed fraction of current window)`

With a limit of 100 per minute, 80 requests last minute and 30 so far, 25% into this minute: 30 + 80 × 0.75 = 90, so the request is allowed. It assumes the previous window's requests were spread evenly. Cloudflare reported in 2017 that this approach, with two numbers per counter, wrongly allowed or limited 0.003% of requests in an analysis of 400 million requests.

### Token bucket

Each key has a bucket that holds up to **capacity** tokens and refills at a steady **rate**. A request takes one token (or more, if it costs more); with no tokens left, it is rejected.

- **Bursts up to the capacity, then the refill rate on average.** Capacity 20 and rate 5 per second lets a client send 20 at once, then 5 per second.
- Two values per key: the token count and the last refill time. Refill lazily on each request (`tokens = min(capacity, tokens + elapsed × rate)`), so no background timer is needed.
- The time until the next token, `(cost − tokens) / rate`, gives an exact `Retry-After`.

### Leaky bucket and GCRA

- **Leaky bucket as a queue:** requests join a queue that is drained at a fixed rate, and new requests are dropped when the queue is full. Output is perfectly smooth, but queued requests wait. NGINX's `limit_req` uses this "leaky bucket" method: `burst` sets how many excess requests may wait, `nodelay` serves them at once while still counting them, and anything beyond the burst gets an error, `503` by default (`limit_req_status` changes it).
- **Leaky bucket as a meter:** the bucket fills by one per request and drains at a fixed rate, and a request that would overflow it is rejected. This is the token bucket turned around and behaves the same way.
- **GCRA** (generic cell rate algorithm, from ATM telecom networks) is a form of the meter that stores one timestamp per key, the **theoretical arrival time (TAT)**. A request is allowed if the TAT is no more than the burst allowance ahead of now, and each allowed request pushes the TAT forward by one interval (1 / rate), starting from now if the TAT has passed. Let's Encrypt moved its rate limits to GCRA on Redis in 2025.

### Telling clients what happened

- Return **429 Too Many Requests** (RFC 6585). It may include `Retry-After`, and the RFC says 429 responses must not be stored by a cache.
- Many APIs add non-standard headers such as `X-RateLimit-Remaining`. The IETF is standardising `RateLimit-Policy` and `RateLimit` fields, still a draft at the end of 2026.

### Limiting across many servers

- **Shared store:** every limiter instance updates the same keys in a fast store such as Redis. A read, a change in application code and a write is a race under load; use atomic commands such as `INCR`, or a Lua script, which Redis runs atomically.
- **Local limits:** split the global limit across N nodes with no coordination. It is cheap, but only accurate when the load balancer spreads each client evenly. A middle ground keeps local counts and syncs them to the store every few hundred milliseconds, accepting a small overshoot.
- **One clock:** timestamp-based algorithms break when servers' clocks disagree, so take the time from the store (Redis `TIME`) or from one source.
- **Store outage:** **fail open** keeps the product up but drops protection; **fail closed** protects backends but turns a limiter outage into a full outage. Failing open with a looser per-node limit is a common compromise.

## Trade-offs

| | Fixed window | Sliding log | Sliding counter | Token bucket / GCRA | Leaky bucket (queue) |
|---|---|---|---|---|---|
| State per key | One counter | One timestamp per request | Two counters | Two values / one timestamp | A queue |
| Accuracy | Up to 2× at window edges | Exact | Close estimate | Exact for its model | Exact output rate |
| Bursts | Uncontrolled at edges | None above the limit | Small | Up to the capacity | Absorbed by waiting |
| Added latency | None | None | None | None | Queued requests wait |
| Cost per check | Lowest | Highest | Low | Low | Low, plus a worker to drain |
| Good fit | Daily or monthly quotas | Low-volume, strict limits | High-volume APIs | APIs that allow short bursts | Smoothing traffic to a fragile backend |

## When to use it

- **Token bucket or GCRA** as the default for APIs: cheap, exact and friendly to clients that send small batches.
- **Sliding window counter** when a limit is stated as "N per minute", traffic is high and the 2× edge bursts of fixed windows are not acceptable.
- **Sliding window log** for small, strict limits where every request counts, such as login or password-reset attempts.
- **Fixed window** for long quotas (per day or month), where edge bursts don't matter and counters line up with billing.
- **Leaky bucket queue** for outbound calls to a dependency that needs an even pace, such as a provider limited to 50 calls per second.
- **Not a substitute** for load shedding. A limiter enforces per-client fairness; when the service itself is overloaded, it still needs to shed work whoever sent it.

## Common pitfalls

- **Limiting only by IP address:** many users can share one address behind NAT or a mobile carrier, while attackers rotate through many. Key on the authenticated identity, and use IP for anonymous traffic.
- **Trusting `X-Forwarded-For` from clients:** a client can put any address in it. Use the address your own proxy added, or the limit can be bypassed or aimed at someone else.
- **Synchronised resets:** with fixed windows, every blocked client retries at the top of the minute. Return `Retry-After`, and have clients add backoff with jitter.
- **Silent limits:** without a 429, `Retry-After` and remaining-quota headers, clients can't slow down and just retry harder.
- **Counting the wrong thing:** one request can cost 100× another (a bulk export, a long model prompt). Charge more tokens for expensive calls, or limit the real resource, such as tokens per minute.
- **A limiter that is slower than the service:** an extra round trip to a distant store on every request adds latency. Keep the store close and set a short timeout on the check.

## Examples

- **Public API:** each API key gets a token bucket with capacity 50 and a refill of 10 per second. A client can upload a batch of 50 at once, then 10 per second, and a rejected call gets the exact wait in `Retry-After`.
- **Login form:** a sliding window log keyed by username allows 5 failed attempts in 15 minutes, with a looser per-IP limit. Only failures are logged, so normal sign-ins never use up the limit.
- **Per-IP limit at the proxy:** NGINX with `limit_req_zone $binary_remote_addr zone=perip:10m rate=20r/s` and `limit_req zone=perip burst=40 nodelay`, plus `limit_req_status 429`. NGINX's docs say a 1 MB zone holds about 16,000 states of 64 bytes or 8,000 of 128 bytes, so `10m` tracks roughly 80,000 to 160,000 addresses.
- **LLM API:** each customer has separate limits for requests per minute and model tokens per minute. A call takes its estimated token count from the bucket up front, and the difference is settled when the response reports actual usage.

## Related topics

[Reverse proxy and API gateway](03-reverse-proxy-and-api-gateway.md) · [Load balancing](02-load-balancing.md) · [Content delivery networks (CDN)](05-cdn.md) · [Caching strategies and eviction policies](04-caching.md) · [Stateless vs stateful services](../01-fundamentals/07-stateless-vs-stateful.md) · [Availability, SLAs, SLOs and SLIs](../01-fundamentals/03-availability-and-slos.md) · Distributed rate limiter · Timeouts, retries and exponential backoff · Circuit breakers and bulkheads · Time, clocks and ordering · Authentication and authorization

## Recap

- Rate limiting caps requests per key over time, protecting capacity, fairness and cost; the algorithm sets how bursts and accuracy behave.
- Fixed windows are cheapest but let up to 2× through at window edges; sliding logs are exact but heavy; sliding counters give a close, cheap estimate.
- Token bucket and GCRA allow controlled bursts with tiny per-key state, which makes them the usual default for APIs.
- Across many servers, keep state in a fast shared store, update it atomically, use one clock and decide whether to fail open or closed.
- Return 429 with `Retry-After`, key on real identity rather than raw IP, and charge expensive requests more than cheap ones.
