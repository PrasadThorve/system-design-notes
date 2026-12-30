# Object Storage

## Overview

**Object storage** keeps data as whole **objects** in a flat namespace. Each object is a run of bytes plus metadata, stored under a unique **key** inside a **bucket**, and reached through an HTTP API (PUT, GET, LIST, DELETE) instead of being mounted as a disk. It gives up in-place edits and file-system behaviour in return for practically unlimited capacity, very high durability and a low price per gigabyte. Amazon S3 is the best-known service, and its API has become a common interface that many other stores, such as MinIO, also implement.

## Why it matters

- **Most bytes in a system are blobs.** Images, video, uploads, backups, logs, datasets and build outputs are large, written once and read many times. In a database they bloat tables and slow backups; on a server's local disk they are tied to one machine.
- **Stateless servers need a shared place for files.** If an upload lands on one app server's disk, the next request may reach a server that doesn't have it. Object storage gives every server, job and client the same place to read from.
- **Capacity and durability are handled for you.** There are no disks to size or replace. S3 storage classes are designed for 99.999999999% (eleven nines) durability, and all but the single-zone classes are designed to survive the loss of a whole Availability Zone.
- **The catch:** every operation is a network request, far slower than a local disk. Objects are replaced, not edited, and the bill counts requests and data transfer as well as storage.

## How it works

```mermaid
flowchart LR
    C[Client] -->|"1. ask to upload"| A[App server]
    A -->|"2. presigned PUT URL"| C
    C -->|"3. PUT bytes directly"| API["Object store API<br/>(auth, routing)"]
    API --> M["Metadata index<br/>bucket + key → version, size, location"]
    API --> D["Storage nodes<br/>data + parity shards"]
    API -.->|"4. object-created event"| Q[Queue]
    Q --> W["Worker<br/>(thumbnails, scanning)"]
```

### The data model

- **Bucket:** a named container with its own region, access policy, versioning and lifecycle settings.
- **Key:** the object's full name, such as `users/42/avatar.png`. The namespace is flat: slashes are ordinary characters, and the "folders" in a console are just shared prefixes. Listing with a `prefix` and a `/` delimiter groups keys into `CommonPrefixes`, which is how a folder view is built.
- **Object:** the bytes (from zero up to 50 TB in S3 since December 2025, up from 5 TB), system metadata such as size, content type, `ETag` and last-modified time, and a small set of user-defined metadata.
- **No partial edits:** changing one byte means uploading the whole object again. Reads can ask for a byte range (`Range: bytes=0-1048575`), so a video player or a query engine fetches only the part it needs.

### Writing large objects

- A single PUT to S3 takes up to 5 GB. Larger objects use **multipart upload**: start an upload, send parts of 5 MiB to 5 GiB (the last part can be smaller, up to 10,000 parts) in parallel and in any order, then complete it. A failed part is retried on its own.
- Parts of an upload that is never completed are kept, and stored, until it is aborted. A lifecycle rule with `AbortIncompleteMultipartUpload` (for example after 7 days) cleans them up.

### Durability: replication vs erasure coding

- **Replication:** keep full copies on three nodes. Simple, and fast to repair, but it needs 3× the raw storage.
- **Erasure coding:** split an object into k data shards, compute m parity shards, and place all k + m on different drives or nodes. Any k shards can rebuild the object. MinIO's default for a 16-drive set is 12 data plus 4 parity shards: it can lose 4 drives and still serve reads, using 16 / 12 ≈ 1.33× raw storage instead of 3×. Reads and repairs cost more CPU and network, especially for small objects.
- In most designs the metadata index, which maps each key to its versions and shard locations, is a separate, replicated and partitioned store. It is the part that must stay strongly consistent.

### Consistency and concurrent writers

- S3 has given strong read-after-write consistency for every request since December 2020: after a successful PUT or overwrite, the next GET returns the new data, and LIST reflects it. Guides that warn about eventual consistency in S3 are out of date. Other stores differ, so check yours.
- **Conditional writes** stop two writers overwriting each other. `If-None-Match: *` lets a PUT succeed only if the key doesn't exist yet; `If-Match: <ETag>` only if the object is unchanged since you read it. A failed condition returns `412 Precondition Failed`. That is compare-and-swap on one key, with no transactions across keys.

### Access and cost controls

- **Presigned URLs:** keep buckets private, and let the server sign a URL for one key, one method and a short time. In S3 it can last up to 7 days, but never longer than the credentials that signed it. Anyone holding the URL can use it until then.
- **Storage classes** trade price per GB against retrieval cost and speed. S3 Standard has no minimums; Standard-IA has a 30-day minimum charge, a 128 KB minimum billable size and a per-GB retrieval fee; Glacier Flexible Retrieval restores in minutes to hours, and Deep Archive in hours with a 180-day minimum. **Lifecycle rules** move or delete objects by age.
- **Versioning** keeps earlier versions when an object is overwritten or deleted, and **object lock** (write once, read many) blocks deletion for a set period, which protects backups from mistakes and ransomware.

## Trade-offs

| | Block storage | File storage | Object storage |
|---|---|---|---|
| Interface | A raw volume, mounted by one server | A shared file system (NFS, SMB) | HTTP API: PUT, GET, LIST, DELETE |
| Unit of data | Fixed-size blocks | Files in directories | Whole objects under keys |
| Changing data | Any byte, in place | In place, with locks | Replace the whole object |
| Latency | Lowest | Low | Higher, one network request per call |
| Scale | Size of one volume | Large, one namespace to manage | Practically unlimited |
| Sharing | Usually one server at a time | Many servers | Any client with permission, from anywhere |
| Cost model | Pay for provisioned size | Pay for stored or provisioned size | Cheapest per GB, plus request and transfer fees |
| Good fit | Database files, boot disks | Shared app files, legacy tools | Media, backups, logs, data lakes, static assets |

## When to use it

- **User uploads and media:** photos, video and documents. Keep the key and metadata in the database and the bytes in the bucket.
- **Static assets and downloads,** with a CDN in front and the bucket as its origin.
- **Backups, archives and logs:** write-once data that must last for years, moved to colder classes by lifecycle rules.
- **Data lakes and training data:** large columnar files (Parquet, for example) that many jobs read in parallel with range requests.
- **Not for:** small records that change often (a counter, a session, a row), updates that must be atomic across several items, low-latency random writes such as database data files, or tools that expect a POSIX file system with renames and appends.

## Common pitfalls

- **Public buckets by accident:** a common cause of data leaks. Block public access at the account level, and share through presigned URLs or a CDN with signed URLs.
- **Streaming uploads through app servers:** every byte crosses your servers twice and ties up their bandwidth. Let clients upload directly with presigned URLs, then check what arrived.
- **Millions of tiny objects:** every object costs a request to write and read, and infrequent-access classes bill small objects as 128 KB. Batch small records into larger files.
- **Treating prefixes as directories:** "renaming a folder" means copying and deleting every object under it, and LIST returns at most 1,000 keys per call. Keep an index in a database if you need to search keys.
- **Hot prefixes:** S3 supports at least 3,500 writes and 11,000 reads per second per partitioned prefix, and scales beyond that gradually, returning `503 Slow Down` while it does. Retry with backoff and spread heavy traffic across prefixes; adding slashes alone doesn't add capacity.
- **Forgotten costs:** data transfer out, unfinished multipart uploads, old versions kept by versioning, and early-deletion charges in cold classes. Add lifecycle rules from the start.
- **Treating the ETag as an MD5 checksum:** for multipart uploads it isn't one. Use the store's checksum options to verify content, and the ETag only to detect change.

## Examples

- **Photo sharing app:** the client asks the API for an upload URL and PUTs the image straight to the bucket. An object-created event queues a job that writes thumbnails under `thumbs/`. The database stores only keys and metadata, and a CDN serves the images.
- **Nightly database backups:** dumps go to a versioned bucket with a 30-day object lock. A lifecycle rule moves them to an archive class after 30 days and deletes them after a year.
- **Analytics data lake:** events land as hourly Parquet files under keys like `events/date=2026-12-27/hour=14/`. Query engines read only the dates and byte ranges a query needs.
- **Retried batch job:** the job writes its result with `If-None-Match: *`. If a retry finishes second, its write fails with `412` instead of replacing the first result.

## Related topics

[Content delivery networks (CDN)](05-cdn.md) · [Caching strategies and eviction policies](04-caching.md) · [Message queues](07-message-queues.md) · [Stateless vs stateful services](../01-fundamentals/07-stateless-vs-stateful.md) · [Consistency models](../01-fundamentals/05-consistency-models.md) · [Availability, SLAs, SLOs and SLIs](../01-fundamentals/03-availability-and-slos.md) · [Back-of-the-envelope estimation](../01-fundamentals/06-capacity-estimation.md) · [Replication](../03-data-and-storage/03-replication.md) · Backups and disaster recovery · File storage and sync · Video streaming platform

## Recap

- Object storage keeps whole objects under keys in a flat namespace, behind an HTTP API, with practically unlimited scale and very high durability.
- Objects are replaced, not edited: large ones are uploaded in parallel parts, and reads can fetch byte ranges.
- Durability comes from replication or erasure coding; erasure coding survives several lost drives for far less than 3× the space.
- S3 is strongly consistent per key, and conditional writes add compare-and-swap, but there are no transactions across keys.
- Keep buckets private, upload directly with presigned URLs, avoid tiny objects and hot prefixes, and control cost with lifecycle rules.
