# Quick Revision Notes

Short notes on core system design concepts, kept brief for quick review. Each topic has the key idea, a small diagram where it helps, and a one-line summary.

## Topics

1. [CDN (Content Delivery Network)](#cdn-content-delivery-network)
2. [Stateful vs Stateless Architecture](#stateful-vs-stateless-architecture)
3. [Stateless Web Tier](#stateless-web-tier)
4. [Data Centers](#data-centers)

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
