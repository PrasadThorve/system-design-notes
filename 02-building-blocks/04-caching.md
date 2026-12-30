# Caching Strategies and Eviction Policies

## Overview

A **cache** is a small, fast store that keeps copies of data that is slow or expensive to fetch, so later requests can be answered without going back to the source. A **caching strategy** decides how the cache and the source of truth stay in step on reads and writes. An **eviction policy** decides which entries to throw out when the cache is full.

## Why it matters

- **Lower latency.** A lookup in an in-memory cache on the same network usually takes about a millisecond or less, while a database query that joins tables or reads from disk can take tens of milliseconds.
- **Less load on the source.** Every hit is a request the database never sees. Raising the hit ratio from 90% to 99% cuts the reads reaching the database by 10×.
- **Cheaper scaling.** One cache node can often absorb reads that would otherwise need several database replicas.
- **The catch:** a cache is a second copy of the data. It can be stale, and the system starts to depend on it in ways that only show up when it is empty or down.

## How it works

```mermaid
sequenceDiagram
    participant App as Application
    participant C as Cache
    participant DB as Database
    App->>C: GET product 42
    C-->>App: miss
    App->>DB: read product 42
    DB-->>App: row
    App->>C: SET product 42 with a 10 min TTL
    Note over App,DB: On update, write the database first, then delete the cache key
```

### Read strategies

- **Cache-aside (lazy loading):** the application checks the cache, and on a miss reads the database and fills the cache itself. Only data that is actually read gets cached, and if the cache is down the application can still read from the database, just more slowly. The first read of every key is a miss, and every caller has to repeat the same cache logic. This is the most common pattern with a shared cache such as Redis or Memcached.
- **Read-through:** the application only talks to the cache, and on a miss the cache (or a library in front of it) loads the value from the source. The behaviour matches cache-aside, but the loading logic lives in one place. In-process loading caches and CDNs, which fetch from the origin on a miss, work this way.
- **Refresh-ahead:** popular entries are reloaded shortly before they expire, so readers rarely hit a miss on hot keys. It wastes work on keys that would not have been read again.

### Write strategies

- **Write-through:** each write updates the cache and the database in the same operation, and succeeds only when both do. The cache stays fresh for written keys, but writes get slower and data that is written yet never read takes up space.
- **Write-around:** writes go only to the database, and the cache entry is deleted or left to expire, then refilled on the next read. It suits data that is rarely read soon after it is written, and pairs naturally with cache-aside.
- **Write-back (write-behind):** writes go to the cache and are acknowledged at once, and the cache flushes them to the database later, often in batches. Writes are very fast and the database sees fewer of them, but anything not yet flushed is lost if the cache node fails. Hardware caches in CPUs and storage controllers often work this way.

### Keeping the cache fresh

- **TTL (time to live):** every entry expires after a set time. It is simple and puts an upper bound on staleness, but the value is a guess: too short wastes hits, too long serves old data.
- **Invalidate on write:** after the database commit, delete the key. Deleting is safer than setting the new value, because two writers can set values in the wrong order. Even with deletes, a slow reader can put an old value back just after the delete, so keep a TTL as a safety net.
- **Versioned keys:** put a version in the key (`product:42:v7`). A write bumps the version, readers move to the new key, and old entries age out on their own.
- **Change data capture:** a consumer reads the database's change log and deletes the matching keys, so freshness doesn't depend on every code path remembering to invalidate.

### Eviction policies

- **LRU (least recently used):** evict what hasn't been read for the longest time. A sound default for most workloads, but one large scan of rarely used data can push out the whole hot set.
- **LFU (least frequently used):** evict what has been read the fewest times. It keeps popular items through scans, but needs some form of aging so yesterday's popular items don't stay forever.
- **FIFO and random:** cheap, with no bookkeeping on reads. Random is reasonable when no key is much hotter than the rest.
- **Shortest TTL first:** evict entries that are about to expire anyway.
- **Scan-resistant hybrids:** combine recency and frequency so one-off reads don't displace the hot set. Memcached (since 1.5.0) splits each LRU into HOT, WARM and COLD segments: new items start in HOT, items that are hit again move to WARM, and evictions come from the tail of COLD. Caffeine, a Java cache library, uses Window TinyLFU: a small LRU window feeds a larger segmented LRU, and a compact frequency sketch decides whether a new entry is worth keeping over the one it would replace.

Real systems approximate these policies to keep them cheap. Redis samples a few keys at random and evicts the best candidate among them, which its documentation describes as close to true LRU for most applications. Its policies include `allkeys-lru`, `allkeys-lfu`, `allkeys-random`, `volatile-*` versions that only consider keys with a TTL, `volatile-ttl` and `noeviction`, and the documentation suggests `allkeys-lru` as a good default.

### Where caches live

A request can pass several caches: the browser or app, a CDN, a reverse proxy, an in-process cache in the application, a shared cache such as Redis, and the database's own buffer cache. An in-process cache has no network hop but gives each instance its own copy, which can disagree with the others. A shared cache is one copy for every instance, at the cost of a round trip.

For HTTP, `Cache-Control: max-age=600, stale-while-revalidate=30` makes a response fresh for 600 seconds, then lets caches serve it stale for up to 30 more seconds while they fetch a new copy in the background. `stale-if-error` lets a cache serve a stale copy when the origin fails with a 500, 502, 503 or 504. Both are defined in RFC 5861.

### Hit ratio arithmetic

Average read time = hit ratio × hit time + miss ratio × miss time. With a 1 ms cache and a 20 ms database, a miss costs 21 ms (the cache check plus the database read):

- 95% hits: 0.95 × 1 + 0.05 × 21 = **2.0 ms**
- 80% hits: 0.80 × 1 + 0.20 × 21 = **5.0 ms**

Misses dominate the average, so small gains in hit ratio matter a lot.

## Trade-offs

| | Cache-aside | Read-through | Write-through | Write-back |
|---|---|---|---|---|
| Who fills the cache | Application, on a miss | Cache layer, on a miss | Write path, on every write | Write path, on every write |
| Data right after a write | Stale until deleted or expired | Stale until deleted or expired | Fresh | Fresh in cache, database behind |
| Write latency | Database only | Database only | Cache and database | Cache only (fastest) |
| Data loss if a cache node fails | None | None | None | Unflushed writes |
| What the cache holds | Only data that was read | Only data that was read | Everything written | Everything written |
| If the cache is down | Reads fall back to the database | Reads fail without a fallback | Writes fail without a fallback | Writes fail, unflushed data at risk |
| Complexity | In every caller | In one cache layer | Moderate | High: flushing, ordering, recovery |

## When to use it

- **Cache** data that is read far more often than it changes, is expensive to fetch, and can be slightly stale: product pages, profiles, configuration, rendered fragments, and results of slow queries or calls to other services.
- **Cache-aside with a TTL and delete-on-write** as the default for a shared cache in front of a database.
- **Write-through** when reads right after a write must see the new value and the write path can afford the extra step.
- **Write-back** only where losing recent writes is acceptable, such as counters, metrics and view counts.
- **LRU** as the default eviction policy; LFU or a scan-resistant policy when a stable set of popular keys is mixed with one-off reads.
- **Not for** data that must be exactly current (a balance during payment, stock at checkout), data that is rarely read twice, or a slow query that really needs an index.

## Common pitfalls

- **Cache stampede (thundering herd):** a hot key expires and hundreds of requests miss at once and all hit the database. Let one request rebuild the value while others wait or get the old copy, refresh hot keys early, and add random jitter to TTLs so keys don't expire together.
- **Depending on the cache for capacity:** if the database only survives at a 95% hit ratio, a cache outage or a cold restart becomes a database outage. Know what the source can take on its own, warm caches before sending full traffic, and protect the database with rate limits or load shedding.
- **Missing fields in the cache key:** leaving out the user, language or permission level serves one person's data to another. Build keys from everything the response depends on.
- **Stale data from races:** writing the cache before the database commits, or setting values instead of deleting them, can leave old data in place until the TTL. Delete after the commit and always keep a TTL.
- **Hot keys:** one very popular key lands on one cache node and overloads it. Copy it to several nodes, add a small in-process cache in front, or split the key.
- **Repeated misses for missing data:** lookups for keys that don't exist go to the database every time. Cache a short-lived "not found" marker.
- **No eviction policy set:** under Redis's `noeviction` policy, writes start failing once `maxmemory` is reached. Choose a policy such as `allkeys-lru` for cache workloads.

## Examples

- **Product pages:** a store caches product details in Redis for 10 minutes using cache-aside. A price change deletes the key after the database commit, so the next view loads the new price.
- **Busy front page:** a news site rebuilds its front-page query every 30 seconds. At peak, thousands of requests arrive just as it expires, so one request rebuilds it while the rest keep getting the previous copy.
- **API responses at the edge:** a public catalogue API returns `Cache-Control: max-age=600, stale-while-revalidate=30`, and a CDN serves most requests without reaching the origin.
- **View counts:** a video service increments counts in the cache and flushes them to the database in batches every few seconds. Losing a few seconds of counts in a crash is acceptable.
- **Two-level cache:** each API instance keeps feature flags in memory for 30 seconds in front of a shared Redis, cutting network calls for data that rarely changes.

## Related topics

[Latency vs throughput](../01-fundamentals/02-latency-vs-throughput.md) · [Consistency models](../01-fundamentals/05-consistency-models.md) · [Back-of-the-envelope estimation](../01-fundamentals/06-capacity-estimation.md) · [Stateless vs stateful services](../01-fundamentals/07-stateless-vs-stateful.md) · [DNS](01-dns.md) · [Reverse proxy and API gateway](03-reverse-proxy-and-api-gateway.md) · [Content delivery networks (CDN)](05-cdn.md) · [Consistent hashing](09-consistent-hashing.md) · [Replication](../03-data-and-storage/03-replication.md) · Denormalization and read models · Semantic caching

## Recap

- A cache keeps copies of expensive data in a fast store, and its hit ratio decides how much latency and database load it saves.
- Cache-aside with a TTL and delete-after-commit is the usual default; write-through keeps the cache fresh at the cost of slower writes; write-back is fastest but can lose unflushed writes.
- TTLs bound staleness, invalidation shortens it, and versioned keys or change data capture make invalidation harder to forget.
- LRU is a sound default eviction policy; LFU and scan-resistant hybrids protect a stable hot set, and real systems approximate them by sampling.
- Plan for stampedes, hot keys, cold starts and cache outages, and make sure the source can survive without the cache.
