# CDN (Content Delivery Network)

> **Book:** System Design Interview – An Insider's Guide (Alex Xu) · **Chapter 1:** Scale from zero to millions of users

## In one line

A CDN is a set of servers spread across many cities that keep copies of **static files** (images, videos, CSS, JavaScript), so users download them from a server near them instead of from your main server.

## How it works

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

## Things to keep in mind

| Point | What to remember |
|---|---|
| **Cost** | CDN vendors charge for data transfer. Don't put rarely used files on the CDN. |
| **TTL** | Too long → users see old files. Too short → the CDN keeps going back to the origin. |
| **Fallback** | If the CDN goes down, clients should notice and load files from the origin. |
| **Invalidation** | Remove a file early through the vendor's API, or change the URL with a version: `logo.png?v=2`. |

## What changes in the design

- Static files are no longer served by the web servers; the CDN serves them.
- Web servers and the database get less load, and pages load faster for users everywhere.
- Some CDNs can also cache dynamic content, keyed on the URL path, query string, cookies or headers.

## Simple example

A shopping site hosted in Mumbai has customers in the US. With a CDN, product images load from a US edge server, so a shopper in New York doesn't wait for every image to cross the ocean.

## Say it in one breath

> "I'll put static assets like images, JS, CSS and videos behind a CDN so they're served from locations close to users. That cuts latency and takes load off the web servers. I'll set sensible TTLs, use versioned file names to invalidate old files, and fall back to the origin if the CDN is down."
