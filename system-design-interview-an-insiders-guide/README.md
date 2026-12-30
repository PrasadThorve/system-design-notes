# Quick Revision Notes

Short notes on core system design concepts, kept brief for quick review. Each topic has the key idea, a small diagram where it helps, and a one-line summary.

## Topics

1. [CDN (Content Delivery Network)](#cdn-content-delivery-network)
2. [Stateful vs Stateless Architecture](#stateful-vs-stateless-architecture)
3. [Stateless Web Tier](#stateless-web-tier)
4. [Data Centers](#data-centers)
5. [Decoupling](#decoupling)
6. [Message Queue](#message-queue)
7. [Database Scaling](#database-scaling)
8. [4-Step Interview Framework](#4-step-interview-framework)
9. [Rate Limiting and Algorithms](#rate-limiting-and-algorithms)
10. [Race Condition in Rate Limiting](#race-condition-in-rate-limiting)
11. [Consistent Hashing](#consistent-hashing)

---

## CDN (Content Delivery Network)

### In one line

A CDN is a set of servers spread across many cities that keep copies of **static files** (images, videos, CSS, JavaScript), so users download them from a server near them instead of from your main server.

### How it works

```mermaid
sequenceDiagram
    participant U as User
    participant E as CDN edge (nearby)
    participant O as Origin (web server / S3)
    U->>E: GET logo.png
    alt Cache hit
        E-->>U: logo.png (fast)
    else Cache miss
        E->>O: GET logo.png
        O-->>E: logo.png + TTL header
        E-->>U: logo.png (cached until TTL expires)
    end
```

1. The user asks for a file using the CDN's URL.
2. **Hit:** the edge server already has it and returns it straight away.
3. **Miss:** the edge fetches it from the origin, keeps it for the **TTL** (time-to-live) the origin sends, then returns it. Later users near that edge get the cached copy.

Closer server → shorter distance → lower latency.

### Things to keep in mind

| Point | What to remember |
|---|---|
| **Cost** | CDN vendors charge for data transfer. Don't put rarely used files on the CDN. |
| **TTL** | Too long → users see old files. Too short → the CDN keeps going back to the origin. |
| **Fallback** | If the CDN goes down, clients should notice and load files from the origin. |
| **Invalidation** | Remove a file early through the vendor's API, or change the URL with a version: `logo.png?v=2`. |

### What changes in the design

- Static files are no longer served by the web servers; the CDN serves them.
- Web servers and the database get less load, and pages load faster for users everywhere.
- Some CDNs can also cache dynamic content, keyed on the URL path, query string, cookies or headers.

### Simple example

A shopping site hosted in Mumbai has customers in the US. With a CDN, product images load from a US edge server, so a shopper in New York doesn't wait for every image to cross the ocean.

### Say it in one breath

> "I'll put static assets like images, JS, CSS and videos behind a CDN so they're served from locations close to users. That cuts latency and takes load off the web servers. I'll set sensible TTLs, use versioned file names to invalidate old files, and fall back to the origin if the CDN is down."

---

## Stateful vs Stateless Architecture

### In one line

**State** is data about a user that must be remembered between requests, such as a login session or a shopping cart. The question is *where* that data lives: inside the web server (**stateful**) or in a shared store outside it (**stateless**).

### Stateful server

The server keeps each user's session in its own memory.

```mermaid
flowchart LR
    A[User A] --> S1["Server 1<br/>(has A's session)"]
    B[User B] --> S2["Server 2<br/>(has B's session)"]
```

- Every request from User A **must** go back to Server 1. If it lands on Server 2, A looks logged out.
- Load balancers handle this with **sticky sessions**, which add overhead.
- Adding or removing servers is harder, and if Server 1 crashes, A's session is lost.

### Stateless server

The server keeps nothing about the user. Session data lives in a **shared store** (Redis, Memcached, a NoSQL or SQL database), and every server reads from it.

- Any server can handle any request.
- Servers can be added, removed or restarted freely.

### Quick comparison

| | Stateful | Stateless |
|---|---|---|
| Where session lives | Inside one web server | Shared store outside the servers |
| Request routing | Same user → same server (sticky) | Any server |
| Scaling out | Hard | Easy |
| Server crash | Users on it lose their session | No session lost |
| Complexity | Hidden in the load balancer | Extra store to run, but simpler overall |

### Simple example

Two cashiers in a shop. If each cashier keeps your bill in their head (stateful), you must return to the same cashier. If the bill is on a shared screen (stateless), any free cashier can serve you.

### Say it in one breath

> "I'll keep the web servers stateless by moving session data into a shared store like Redis. Then any server can handle any request, and scaling or replacing servers is simple."

---

## Stateless Web Tier

### In one line

Move all user state out of the web servers into a shared store, so the web tier becomes a pool of identical servers you can grow or shrink with traffic.

### How it works

```mermaid
flowchart LR
    U[Users] --> LB[Load balancer]
    LB --> W1[Web server 1]
    LB --> W2[Web server 2]
    LB --> W3[Web server N]
    W1 & W2 & W3 --> S[("Shared session store<br/>Redis / NoSQL")]
    W1 & W2 & W3 --> DB[(Database)]
```

1. The load balancer sends each request to any healthy web server.
2. The server reads the user's session from the shared store, does the work, and writes back any change.
3. No server holds anything that can't be lost.

### Why it matters

- **Autoscaling:** add servers when traffic rises, remove them when it drops, with no session problems.
- **Fault tolerance:** a crashed server is simply replaced; users don't notice.
- **Simpler load balancing:** no sticky sessions needed.

### Things to keep in mind

- The shared session store is now critical: make it fast (in-memory) and highly available (replicated).
- Keep session data small, since every request reads it.
- A NoSQL store is a common choice because it scales easily.

### Simple example

A food delivery app sees a spike at dinner time. Because sessions sit in Redis, it adds 10 more web servers at 7 PM and removes them at 11 PM. Users stay logged in the whole time.

### Say it in one breath

> "I'll make the web tier stateless by storing sessions in a shared store like Redis. That lets me autoscale web servers up and down with traffic and replace failed ones without users noticing."

---

## Data Centers

### In one line

Run the system in **more than one data center** in different regions, so users are served from a nearby location and the system keeps working if one location fails.

### How it works

```mermaid
flowchart TB
    U[Users] --> G[GeoDNS]
    G -->|users near Mumbai| DC1["Data center 1<br/>Mumbai"]
    G -->|users near Frankfurt| DC2["Data center 2<br/>Frankfurt"]
    DC1 -. data replication .- DC2
```

1. **GeoDNS** looks at where a user is and returns the address of the nearest data center.
2. Each data center has its own web servers, caches and databases.
3. Data is **replicated** between data centers so each has what it needs.
4. **Failover:** if one data center goes down, all traffic is sent to the healthy one.

### Main challenges

| Challenge | What to do |
|---|---|
| **Traffic routing** | Use GeoDNS to send users to the nearest healthy data center. |
| **Data sync** | Replicate data across data centers (usually asynchronously), so a failover doesn't send users to a location with missing data. |
| **Testing and deployment** | Use automated deployment so every data center runs the same version, and test from different regions. |

### Things to keep in mind

- Asynchronous replication means a user may briefly see slightly old data after a failover.
- Running several data centers costs more; weigh it against the need for low latency and high availability.

### Simple example

A video app runs one data center in Mumbai for Indian users and one in Frankfurt for European users. When the Mumbai site has a power failure, GeoDNS sends Indian users to Frankfurt. Pages are a bit slower, but the app stays up.

### Say it in one breath

> "To improve availability and latency, I'll deploy in multiple data centers and use GeoDNS to route users to the nearest one. Data is replicated across sites, and if one data center fails, traffic fails over to the others."

---

## Decoupling

### In one line

Design the parts of a system so they depend on each other as little as possible and talk only through simple interfaces (queues, events, APIs). Then one part can change, slow down or fail without breaking the others.

### Tight vs loose coupling

```mermaid
flowchart TB
    subgraph T["Tightly coupled: web server waits for every service"]
        direction LR
        W1[Web server] --> E1[Email]
        W1 --> I1[Invoice]
        W1 --> A1[Analytics]
    end
    subgraph D["Decoupled: web server drops a message and moves on"]
        direction LR
        W2[Web server] --> Q[[Queue]]
        Q --> E2[Email]
        Q --> I2[Invoice]
        Q --> A2[Analytics]
    end
```

- **Tightly coupled:** after an order, the web server calls email, invoice and analytics directly and waits. One slow service makes checkout slow; one service down makes checkout fail.
- **Decoupled:** the web server puts an "order placed" message on a queue and replies to the user right away. Each service processes the message in its own time.

### Common ways to decouple

| Technique | How it decouples |
|---|---|
| **Message queue** | Sender and receiver don't wait for each other |
| **Pub/sub events** | The publisher doesn't know or care who is listening |
| **Clear APIs / contracts** | Services can change their internals freely |
| **Stateless web tier** | Web servers aren't tied to user sessions |
| **Database per service** | One service's schema change doesn't break another |

### Gains and costs

| Gains | Costs |
|---|---|
| Scale each part on its own | More infrastructure to run (queues, brokers) |
| Failures stay contained | Results can arrive a little later (eventual consistency) |
| Teams deploy independently | Harder to debug; needs logs and tracing across services |
| | Messages can arrive twice, so consumers must be **idempotent** (processing twice = processing once) |

### Simple example

In a restaurant, the waiter pins the order ticket on the kitchen rail and goes back to customers. They don't stand beside the cook until the dish is ready. If the kitchen is busy, tickets wait in line; to go faster, add a cook, and the waiters change nothing.

### Say it in one breath

> "Decoupling means components depend on each other as little as possible and communicate through queues, events or clear APIs. That lets each part scale, fail and deploy on its own. The cost is more infrastructure, eventual consistency and the need for idempotent consumers."

---

## Message Queue

### In one line

A message queue is a durable buffer between services: **producers** put messages in, **consumers** take them out and process them, and neither has to wait for the other.

### How it works

```mermaid
flowchart LR
    P1["Producer<br/>(web server)"] -->|publish| Q[[Message queue]]
    P2["Producer<br/>(web server)"] -->|publish| Q
    Q -->|consume| C1[Worker 1]
    Q -->|consume| C2[Worker 2]
    Q -->|consume| C3[Worker N]
```

1. A producer publishes a message, such as "resize photo 123", and moves on.
2. The queue stores it (in memory or on disk) until a consumer is ready.
3. A consumer pulls the message, does the work, and **acknowledges** it so it is removed.

Producers can keep publishing while consumers are down, and consumers can keep working through the backlog while producers are offline.

### Why it matters

- **Faster responses:** slow work moves off the request path, so users get a quick reply.
- **Absorbs spikes:** during a burst the queue grows, and workers catch up later.
- **Independent scaling:** queue keeps growing → add workers; queue mostly empty → remove some.

### Things to keep in mind

| Point | What to remember |
|---|---|
| **Delivery** | Most queues deliver *at least once*, so the same message can arrive twice. Make consumers idempotent. |
| **Ordering** | Not always guaranteed across the whole queue. Kafka keeps order only within a partition. |
| **Failed messages** | After a few retries, move a failing message to a **dead-letter queue (DLQ)** instead of retrying forever. |
| **Monitoring** | Watch queue length and message age. A growing backlog means consumers can't keep up. |
| **Availability** | The queue is now a critical component, so run it replicated. |

Popular tools: **Kafka**, **RabbitMQ**, **Amazon SQS**.

### Simple example

A photo app: when a user uploads a photo, the web server saves it and publishes a "make thumbnails" job. Workers pick up jobs and create the thumbnails. During a festival, uploads triple, the queue grows, and the team adds more workers until the backlog clears.

### Say it in one breath

> "I'll put slow or bursty work like emails or image processing on a message queue. The web server publishes a job and replies right away, and workers process the queue in the background. I'll scale workers based on queue length, make consumers idempotent, and send repeated failures to a dead-letter queue."

---

## Database Scaling

### In one line

When one database can't keep up, either make the machine bigger (**vertical scaling**) or split the data across many machines (**horizontal scaling**, also called **sharding**).

### Vertical scaling (scale up)

Give the database server more CPU, more RAM and faster disks.

- **Pros:** simple, no code changes.
- **Cons:** hardware has an upper limit, the server is still a single point of failure, and very large machines are expensive.

### Horizontal scaling: sharding (scale out)

Split one large database into smaller pieces called **shards**. Every shard has the same schema but holds different rows.

```mermaid
flowchart TB
    App[Application] --> R{"shard = user_id % 4"}
    R --> S0[(Shard 0)]
    R --> S1[(Shard 1)]
    R --> S2[(Shard 2)]
    R --> S3[(Shard 3)]
```

1. Pick a **shard key** (partition key), such as `user_id`.
2. A function maps each key to a shard, for example `user_id % 4`.
3. Every query for that user goes to that one shard.

The shard key is the most important choice: it should spread data evenly and appear in most queries.

### Sharding challenges

| Challenge | What it means | Common fix |
|---|---|---|
| **Resharding** | A shard fills up or data becomes uneven, so data has to move to new shards | **Consistent hashing**, so adding a shard moves only a small part of the data |
| **Hotspot (celebrity) key** | One shard gets far more traffic than the others | Give hot keys their own shard, or split them further, and cache them |
| **Joins across shards** | Joining data that lives on different shards is slow or unsupported | **Denormalize** so a query can be answered from one shard |

### Things to keep in mind

- Try cheaper steps before sharding: indexes, caching, and **read replicas** for read-heavy load.
- Sharding adds lasting complexity to queries, transactions and operations, so do it only when one machine truly isn't enough.

### Simple example

A social app with 100 million users can't fit all profiles on one server, so it splits users into 4 shards by `user_id % 4`; user 10 goes to shard 2. Later, a famous actor's profile gets millions of views and overloads shard 2, so that profile is moved to its own shard and cached heavily.

### Say it in one breath

> "I'll start by scaling the database vertically and adding read replicas and caching. When data or writes outgrow one machine, I'll shard by a key like user_id that spreads data evenly. I'll use consistent hashing to make resharding easier, watch for hotspot keys, and denormalize to avoid cross-shard joins."

---

## 4-Step Interview Framework

### Time allocation (45-minute interview)

| Step | Time | What to do |
|---|---|---|
| **1. Understand the problem and set the scope** | 3–10 min | Ask questions before designing: key features, number of users, expected growth, read vs write load. Write down your assumptions. |
| **2. Propose a high-level design and get buy-in** | 10–15 min | Draw the main boxes (clients, load balancer, servers, cache, database). Walk through one use case. Ask: "Does this look good before I go deeper?" |
| **3. Design deep dive** | 10–25 min | Agree with the interviewer on 2–3 key parts and go deep: bottlenecks, trade-offs, alternatives. |
| **4. Wrap up** | 3–5 min | Summarise, name the bottlenecks, what you'd improve, how to handle failures and 10× growth. |

### Dos and don'ts

- **Do:** ask clarifying questions, think out loud, treat the interviewer as a teammate, discuss trade-offs.
- **Don't:** jump into a solution, go deep too early, stay silent, or say the design is perfect.

### Simple example: URL shortener

1. **Clarify (5 min):** shorten a URL and redirect; 100 million new links a day; far more reads than writes.
2. **High level (12 min):** two APIs (create a short link, redirect), web servers, a cache and a database.
3. **Deep dive (20 min):** how to generate short codes, caching popular links, avoiding collisions.
4. **Wrap up (5 min):** summarise; next steps are rate limiting, analytics and sharding.

---

## Rate Limiting and Algorithms

### In one line

Rate limiting caps how many requests a client can make in a given time, such as 100 per minute per user. Extra requests are rejected with **429 Too Many Requests**, or made to wait.

### Why it matters

- **Protects servers** from overload, retry loops and scrapers.
- **Keeps it fair**, so one heavy user doesn't slow down everyone else.
- **Controls cost** for paid calls such as SMS or LLM APIs.

### How it works

```mermaid
flowchart LR
    C[Client] --> L["Rate limiter<br/>(API gateway)"]
    L <-->|check and update count| R[("Redis")]
    L -->|within limit| S[Service]
    L -->|over limit| E["429 + Retry-After"]
```

Each request maps to a **key** (user ID, API key or IP address). The counts live in a shared store like Redis, so all servers see the same numbers.

### The five algorithms

| Algorithm | How it works | Good | Bad |
|---|---|---|---|
| **Token bucket** | A bucket refills with tokens at a steady rate. Each request takes one; no token means rejected. | Allows short bursts, little memory | Two settings to tune (bucket size, refill rate) |
| **Leaky bucket** | Requests join a queue that is processed at a fixed rate. Queue full means rejected. | Smooth, steady output | Requests wait, and a burst can fill the queue |
| **Fixed window counter** | Count requests in fixed slots, such as each minute. Reset at the next slot. | Simplest, very little memory | Up to 2× the limit can pass around the edge of a window |
| **Sliding window log** | Store the time of every accepted request and count those in the last minute. | Exact | Uses a lot of memory |
| **Sliding window counter** | Current count + a weighted part of the previous window's count. | Little memory, smooths out edge bursts | A close estimate, not exact |

**Fixed window edge problem:** with a limit of 100 per minute, a client sends 100 at 0:59 and 100 more at 1:00. That is 200 requests in about two seconds.

**Sliding window counter example:** limit 100, previous minute 80, current minute 30, and we are 25% into the current minute. Estimate = 30 + 80 × 75% = 90, so the request is allowed.

### Which one to pick

- **Most APIs:** token bucket.
- **Steady flow to a slow or fragile service:** leaky bucket.
- **Daily or monthly quotas:** fixed window.
- **Small, strict limits such as login attempts:** sliding window log.
- **High traffic with "N per minute" limits:** sliding window counter.

### Things to keep in mind

- Update the count in one atomic step, or requests can slip past the limit (see [Race Condition in Rate Limiting](#race-condition-in-rate-limiting)).
- Decide what happens if Redis is down: **fail open** (allow everything) or **fail closed** (block everything).
- Limiting only by IP can block many users who share one address.

### Simple example

Token bucket with size 20 and a refill of 5 per second: a user can send 20 requests at once, then 5 per second after that. If they stop for 4 seconds, the bucket is full again.

### Say it in one breath

> "I'll put a rate limiter at the API gateway, keyed by user or API key, with counts in Redis. I'd use token bucket because it allows short bursts and needs little memory. Updates must be atomic, and rejected requests get a 429 with Retry-After."

More detail: [Rate limiting algorithms](../02-building-blocks/06-rate-limiting.md)

---

## Race Condition in Rate Limiting

### In one line

Two requests read the same counter before either one updates it, so both pass and more requests get through than the limit allows.

### How it happens

Limit is 10 requests per minute, and the counter in Redis is at 9.

```mermaid
sequenceDiagram
    participant A as Request A
    participant R as Redis counter
    participant B as Request B
    Note over R: count = 9
    A->>R: read
    R-->>A: 9
    B->>R: read
    R-->>B: 9
    A->>R: 9 < 10, allow, write 10
    B->>R: 9 < 10, allow, write 10
    Note over R: 11 allowed, counter says 10
```

"Read, check, write" is three separate steps, so another request can slip in between them.

### Fix: one atomic step

Redis runs a Lua script without letting any other command in between:

```lua
local n = redis.call('INCR', KEYS[1])
if n == 1 then redis.call('EXPIRE', KEYS[1], ARGV[1]) end
return n   -- allow the request if n <= limit
```

| Option | What to remember |
|---|---|
| **`INCR`** | Atomic on its own, so each request gets a unique number. Enough for a simple counter. |
| **Lua script** | Use it when several steps must happen together: `INCR` + `EXPIRE`, token bucket, sliding window. |
| **Distributed lock** | Works, but adds latency and contention to every request. |

### Things to keep in mind

- A lock inside one app server doesn't help when many servers share the same Redis.
- If `EXPIRE` is sent separately and the app crashes before it, the counter never resets. The script avoids that.

### Simple example

Two people see "1 seat left" at the same moment and both book it. The fix is to check and book the seat in one step.

### Say it in one breath

> "Check-then-increment isn't atomic, so concurrent requests can both pass on a stale count. I'd use an atomic Redis INCR, or a Lua script when there are several steps. A distributed lock also works, but it slows down every request."

More detail: [Rate limiting algorithms](../02-building-blocks/06-rate-limiting.md)

---

## Consistent Hashing

### In one line

A way to spread keys across servers so that adding or removing a server moves only a **small share of the keys** (about 1/N), not almost all of them.

### The rehashing problem

The simple way to pick a server is `server = hash(key) % N`, where N is the number of servers. It works well until N changes. Say one of 4 servers goes down:

| hash(key) | 4 servers: `% 4` | 3 servers: `% 3` | Result |
|---|---|---|---|
| 2 | Server 2 | Server 2 | Stays |
| 5 | Server 1 | Server 2 | **Moves** |
| 7 | Server 3 | Server 1 | **Moves** |
| 8 | Server 0 | Server 2 | **Moves** |

- About **75% of all keys move**, even though only the failed server's 25% had to.
- **In a cache:** a moved key is a cache miss, so most requests suddenly hit the database (a **cache stampede**).
- **In a sharded database:** a moved key is data that must be copied to another machine.
- Adding a server causes the same problem.

### How consistent hashing fixes it

Servers and keys are hashed onto the same circle, called the **hash ring**. From a key's position, go **clockwise**; the first server you meet owns the key.

```mermaid
flowchart LR
    A(("Server A<br/>at 10")) --> B(("Server B<br/>at 40")) --> C(("Server C<br/>at 70"))
    C -->|"wraps from 99 to 0"| A
    K1["key at 25"] -.-> B
    K2["key at 55"] -.-> C
    K3["key at 85"] -.-> A
```

- **Add server D at 60:** only keys from 41 to 60 move, from C to D. Everything else stays.
- **Remove server B:** only B's keys (11 to 40) move, to C.

### Virtual nodes

With one point per server, the gaps on the ring are uneven, so some servers get far more keys than others. The fix is to place each server on the ring many times (A1, A2, A3...). These points are **virtual nodes**.

- Keys spread more evenly.
- When a server fails, its keys are shared by many servers, not dumped on one neighbour.
- A bigger machine can get more virtual nodes.
- **Cost:** a larger ring table to store.

### Things to keep in mind

- It balances **keys, not traffic**. One very popular key (**hotspot**) still lands on one server, so cache it or split it.
- All clients must use the same server list and hash function, or they look for the same key in different places.
- Used in Amazon's Dynamo design, Apache Cassandra, and cache clusters.

### Simple example

A cache tier grows from 10 servers to 11. With `hash % N`, about 91% of keys map to a different server, and the database gets flooded. With consistent hashing, only about 9% of keys move.

### Say it in one breath

> "With hash mod N, changing the number of servers remaps almost every key, which causes a wave of cache misses. Consistent hashing puts servers and keys on a ring, and each key goes to the next server clockwise, so only about 1/N of the keys move. I'd add virtual nodes to keep the load even."

More detail: [Consistent hashing](../02-building-blocks/09-consistent-hashing.md)
