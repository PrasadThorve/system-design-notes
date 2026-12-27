# Content Delivery Networks (CDN)

## Overview

A **content delivery network (CDN)** is a group of servers in many locations that sits between users and your own servers (the **origin**). Each location, called an **edge** or **point of presence (PoP)**, keeps copies of content and answers nearby users directly. Users get shorter round trips, and the origin sees only a fraction of the traffic.

## Why it matters

- **Distance costs time.** A new HTTPS connection over TCP and TLS 1.3 takes about three round trips before the first byte of the response arrives. At 100 ms per round trip to a distant origin that is 300 ms; at 10 ms to a nearby edge it is 30 ms.
- **The origin does less work.** At a 95% hit ratio the origin handles 5 requests out of every 100. At 99% it handles 1, which is 5× less load from a small gain in hit ratio.
- **Spikes land on the edge.** A product launch or a viral link is absorbed by a large shared network instead of your own servers. The same capacity helps soak up many denial-of-service attacks.
- **The catch:** a CDN is a shared cache outside your own servers. A wrong header can keep old content alive for hours, or show one user's private page to another.

## How it works

```mermaid
flowchart LR
    U1[Users in Europe] --> E1["Edge PoP<br/>Frankfurt"]
    U2[Users in Asia] --> E2["Edge PoP<br/>Singapore"]
    U3[Users in the Americas] --> E3["Edge PoP<br/>São Paulo"]
    E1 -->|miss| S["Shield cache<br/>(one shared layer)"]
    E2 -->|miss| S
    E3 -->|miss| S
    S -->|miss| O["Origin<br/>(web servers or object storage)"]
```

### Getting users to a nearby edge

- **DNS-based routing:** the CDN's DNS returns the address of an edge that suits the user. The CDN keeps direct control of the choice, but it usually sees the location of the user's DNS resolver rather than the user, and moving traffic away from a failed edge has to wait for cached answers to expire. Amazon CloudFront's documentation describes this model.
- **Anycast routing:** every edge announces the same IP address, and internet routing (BGP) carries each user to one of them. If an edge goes down, its route is withdrawn and traffic moves to another. The path follows network topology, though, which is not always the lowest latency, and a route change in the middle of a connection can break it.

### Hits, misses and cache layers

1. The edge builds a **cache key** from the request, usually the host and path, plus any query parameters, headers or cookies you choose to include.
2. On a **hit**, it answers straight away. On a **miss**, it fetches the object, returns it and stores it. This is a **pull** CDN, the most common kind. With a **push** model you upload files to the CDN's storage ahead of time, which suits large files released on a schedule.
3. When a stored copy expires, the edge can **revalidate** it: it sends the saved `ETag` in `If-None-Match`, and the origin replies `304 Not Modified` with no body if nothing changed.
4. A **shield** (or tiered cache) is an extra layer that all edges go through on a miss, so an object missing in 50 locations is not fetched from the origin 50 times.
5. **Request collapsing** merges simultaneous misses for the same object into one request to the next layer, while the others wait for its result. It protects the origin when a popular object expires.

### Controlling what gets cached

The origin controls caching mainly through the `Cache-Control` response header:

- **`public, max-age=31536000, immutable`:** keep for a year and don't revalidate while fresh. Right for files whose name changes with their content.
- **`max-age=60, s-maxage=600`:** browsers keep it for one minute, shared caches such as a CDN for ten. The CDN copy can be purged, a browser copy can't, so a short browser lifetime is safer.
- **`no-cache`:** may be stored, but must be revalidated before every reuse.
- **`private`:** only the user's browser may store it, never a shared cache.
- **`no-store`:** nobody stores it.

`CDN-Cache-Control` (RFC 9213) has the same syntax but is aimed only at CDNs, and a CDN that supports it uses it instead of `Cache-Control`. Without explicit headers, provider defaults apply, and they differ. Cloudflare, for example, decides by file extension, does not cache HTML or JSON by default, and keeps a `200` response for a cacheable extension for 120 minutes.

### Updating content before it expires

- **Versioned URLs:** put a hash of the content in the name (`app.3f9a1c.js`). A release uses new names, so old and new versions never mix, browser caches are handled too, and rolling back means pointing at the old name.
- **Purge (invalidation):** tell the CDN to drop objects by URL, by path pattern, by tag, or all at once. Tags (Fastly calls them surrogate keys) let one call clear every page that shows product 42.
- **Soft purge:** mark objects stale instead of deleting them, so the edge can serve the old copy while it fetches a new one.

### Content that can't be cached

Dynamic requests still gain from a CDN. The user's TCP and TLS handshakes finish at the nearby edge, and the edge forwards the request over a connection to the origin that is already open. With the numbers above, that is about 30 ms at the edge plus one 100 ms round trip to the origin, instead of 300 ms. Many CDNs can also run small functions at the edge for redirects, header changes, A/B splits and token checks.

## Trade-offs

| | Origin only | CDN for static files | CDN for all traffic |
|---|---|---|---|
| Latency for distant users | High for every request | Low for assets, high for pages and APIs | Low for cached content, better for the rest |
| Load on the origin | All traffic | Pages and API calls only | Misses and dynamic requests |
| Freshness | Always current | Simple with versioned URLs | Needs careful headers and purging |
| Risk of leaking private data | None from shared caching | Low | Real if cache rules are wrong |
| Cost | Origin bandwidth and servers | CDN fees, less origin bandwidth | More CDN fees, smallest origin |
| Dependency on the provider | None | Assets fail if the CDN fails | Whole site fails if the CDN fails |

## When to use it

- **Static assets** (images, scripts, styles, fonts, downloads): almost always, with versioned URLs and long TTLs.
- **Video:** adaptive streaming usually splits a video into small files, which cache like any other static asset.
- **Public pages and API responses** that are the same for many users: even a 10–60 second TTL removes most of the load on a busy URL.
- **Dynamic traffic** when users are far from the origin, or when you want TLS, filtering and attack protection at the edge.
- **Less useful** when all users are close to the origin (an internal tool in one office), when nearly every response is personal and never reused, or when each object is requested so rarely that it expires before the second request.

## Common pitfalls

- **Caching personal responses:** a page with a user's name or a `Set-Cookie` header gets stored and served to others. Mark personal responses `private` or `no-store`, and cache only paths you have explicitly allowed.
- **Web cache deception:** the application answers `/account/x.jpg` with the `/account` page, and the CDN stores it as an image that anyone can then fetch. Return 404 for paths that don't exist, and don't let the file extension alone decide what is cached.
- **A cache key that is too wide:** tracking parameters such as `utm_source`, or every cookie, in the key turn one object into thousands of copies and ruin the hit ratio. Include only what changes the response.
- **A cache key that is too narrow:** if the response depends on language or encoding and the key doesn't, users get the wrong version.
- **Relying on purges for every release:** a purge doesn't reach browser caches, and a purge of everything sends full traffic to the origin at once. Use versioned URLs for assets and purge narrowly.
- **An origin that is still open to the internet:** attackers who find its address can bypass the CDN. Accept traffic only from the CDN, using private connectivity, an allowlist or a signed header.
- **An origin sized for the hit ratio:** a cold cache, a full purge or a configuration change can send it many times its normal traffic. Use a shield, request collapsing and rate limits, and know what the origin can take.

## Examples

- **Web application release:** the build creates hashed file names cached for a year, while `index.html` is served with `no-cache`. After a deployment, the next page load picks up the new HTML, which points at the new files. Nothing needs purging.
- **News home page:** the page is cached at the edge for 30 seconds and may be served stale while it refreshes. During breaking news, millions of views become a few origin requests per minute from the shield.
- **Paid downloads:** files sit in private object storage, and the application gives buyers a **signed URL** that expires in 15 minutes. The edge checks the signature, so the files can still be cached without being public.
- **Product catalogue API:** responses are tagged `product-42` and cached for an hour. When the price changes, the service purges that tag, and every list and detail response that includes the product is refreshed.

## Related topics

[DNS](01-dns.md) · [Load balancing](02-load-balancing.md) · [Reverse proxy and API gateway](03-reverse-proxy-and-api-gateway.md) · [Caching strategies and eviction policies](04-caching.md) · [Latency vs throughput](../01-fundamentals/02-latency-vs-throughput.md) · [Availability, SLAs, SLOs and SLIs](../01-fundamentals/03-availability-and-slos.md) · [Rate limiting algorithms](06-rate-limiting.md) · [Object storage](11-object-storage.md) · Video streaming platform

## Recap

- A CDN answers users from nearby edge locations, which cuts round-trip time and takes most of the load off the origin.
- Users reach an edge through DNS-based routing or anycast; misses go through a shield layer and request collapsing before they touch the origin.
- `Cache-Control` decides what is stored and for how long: `s-maxage` for shared caches, `private` or `no-store` for personal data.
- Versioned URLs with long TTLs are the safest way to update assets; purge by URL or tag for content whose address can't change.
- Watch the cache key, keep personal responses out of the shared cache, lock down the origin, and plan for a cold cache.
