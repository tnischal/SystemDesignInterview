# File Upload Service

**Difficulty:** Hard

> **Scale note:** The numbers below are illustrative FAANG-style targets based on public-scale patterns, not confidential company measurements. Adjust them for the exact interview prompt.

## 1. Functional requirements

A functional requirement is something an authorized user or service can directly do. Before building File Upload Service, the system should define who initiates each action, what data it changes, and what result is returned.

- The primary actor can create or update large file uploads and receive a stable resource ID.
- The system can retrieve, list, search, filter, or cancel the resource by documented ownership and state rules.
- Users and downstream services receive state changes, audit events, and an operation result; retries do not create duplicate outcomes.


## 2. Non-functional requirements

A non-functional requirement describes **how well** the system must behave rather than **what** it does. File Upload Service should be reliable enough that users do not notice partial failures and scalable enough that growth changes capacity, not correctness.


- **Availability:** design for 99.99% read availability and 99.95% write availability across multiple regions and zones.

- **Latency:** target sub-100 ms p95 reads and sub-300 ms p95 writes, excluding unavoidable external provider or network delays.

- **Durability:** never report a successful mutation unless its durable state and event/outbox commit have been made safely.

- **Scale:** use stateless services and partitioned state so traffic growth is handled by adding machines or shards.

- **Safety:** isolate tenants and regions, provide least-privilege access, and degrade by serving a bounded stale or queued result.

- **Recoverability:** define backups, replay, region failover, reconciliation, and runbooks for every critical dependency.


## 3. Back-of-the-envelope estimation

Back-of-the-envelope estimation is a lightweight way to test whether the design is feasible. A developer makes a few visible assumptions, converts those assumptions into QPS and bytes, and uses the result to choose approximate caches, servers, shards, and storage tiers. The estimates below are illustrative, not confidential FAANG measurements.

| Metric | Estimate |
|---|---:|
| DAU | 600M |
| Read requests/day | 12000M |
| Write requests/day | 3000M |
| Average read QPS | 138889 |
| Average write QPS | 34722 |
| Peak combined QPS | 1215278 (about 7x average) |
| Average record size | 4000 KB |
| Daily storage growth | 12000.00 TB |
| Yearly storage growth | 4380000.00 TB |
| Five-year storage requirement | 21900000.00 TB |
| Replication storage overhead | 36000.00 TB/day at factor 3 |
| Average ingress bandwidth | 1111111.1 Mbps |
| Average egress bandwidth | 4444444.4 Mbps |
| Cache working set | 24000 GB |
| Database throughput | 173611 operations/sec average |
| Logical data shards | 48 initially |
| Application capacity | about 244 stateless instances at 5,000 combined RPS/instance |


## Calculation walkthrough

The calculations use exact scales in the estimate table. Keep the units consistent and round only at the end.

1. **DAU and per-user activity**: start with **600M DAU**. The estimate assumes about **20 read actions/user/day** and **5 write actions/user/day**.
   - Reads/day = 600M × 20 = **12000M**.
   - Writes/day = 600M × 5 = **3000M**.

2. **Average QPS**: divide daily actions by 86,400 seconds/day.
   - Read QPS = 12000M ÷ 86,400 ≈ **138889 reads/sec**.
   - Write QPS = 3000M ÷ 86,400 ≈ **34722 writes/sec**.

3. **Peak QPS**: multiply the combined average by the chosen peak multiplier.
   - Combined average = 138889 + 34722 = **173611 RPS**.
   - Peak = (138889 + 34722) × 7 ≈ **1215278 RPS**.

4. **Record and storage size**: use the average durable record size of **4000 KB**.
   - Daily = 3000M records/day × 4000 KB = **12000.00 TB**.
   - Yearly = 12000.00 TB × 365 = **4380000.00 TB**.
   - Five-year = 4380000.00 TB × 5 = **21900000.00 TB**.

5. **Replication overhead**: multiply logical daily storage by the replica factor shown in the table.
   - Replication = **36000.00 TB/day at factor 3** for the stated replication factor.

6. **Ingress bandwidth**: convert average write QPS × write payload × 8 bits/byte.
   - Calculation: **4000.0 KB/write × 34722 writes/sec × 8 bits/byte ÷ 1M** = **1111111.1 Mbps**. Use peak write QPS with a safety factor for burst capacity.

7. **Egress bandwidth**: convert average read QPS × read payload × 8 bits/byte.
   - Calculation: **4000.0 KB/read × 138889 reads/sec × 8 bits/byte ÷ 1M** = **4444444.4 Mbps**. For object/CDN-heavy systems, add the CDN-origin and large-file transfer separately.

8. **Cache memory**: retain a hot working set of approximately 0.5% of the high-volume daily payload, adjusted for hit rate, object metadata, and replica overhead.
   - Starting target: **24000 GB**. Then validate it against the 95% cache-hit design target and the actual hot-key distribution.

9. **Database throughput**: add average reads and writes.
   - **173611 operations/sec average**. Plan for the peak-to-average ratio and reserve capacity for retries, reconciliation, replicas, and maintenance.

10. **Shards and application instances**:
   - Logical shards: **48 initially**. For a detailed capacity check, use 2 TB per shard and also verify IOPS, CPU, memory, and throughput.
   - Application instances: **about 244 stateless instances at 5,000 combined RPS/instance**. This assumes roughly 5,000 combined RPS per stateless instance and should be load-tested.

### Practice rule

For an interview, show the assumptions, one formula per line, and the final rounded number. The strongest answer also states which multiplier is sensitive: **read/write ratio, peak multiplier, replica factor, cache hit ratio, or average payload size**.

**Formula checks:** reads/day = DAU × reads/user; write QPS = writes/day ÷ 86,400; peak = (read QPS + write QPS) × peak multiplier; storage = writes/day × record size; cache ≈ 0.5% of hot daily payload. Add throughput, IOPS, and five-year growth to the shard count.

## 4. API design

An API is the public conversation between **a client starting a multipart upload** and the system. It should use resource-oriented URLs, stable IDs, explicit HTTP status codes, and a consistent error format. Create operations return a resource ID and current state; read operations support filtering and cursor pagination so they do not become expensive offset scans. The main endpoints for this design are:

- `POST /v1/uploads`
- `PUT /v1/uploads/{id}/parts/{number}`
- `POST /v1/uploads/{id}/complete`


All mutations accept `Idempotency-Key`, return a stable resource ID, and expose an operation state. Collections use cursor pagination and return `trace_id`, rate-limit headers, and machine-readable errors.

## 5. Database schema design

Below is a **sample PostgreSQL schema** for the core durable data. It is intentionally small enough to learn from; production deployments would add tenant-specific partitioning, migrations, retention rules, and operational indexes. The database is the source of truth: Redis or another cache can be rebuilt from it.

```sql
CREATE TABLE uploads (
  upload_id UUID PRIMARY KEY,
  owner_id UUID NOT NULL,
  object_key TEXT NOT NULL UNIQUE,
  expected_size BIGINT NOT NULL CHECK (expected_size > 0),
  expected_checksum TEXT,
  state TEXT NOT NULL,
  expires_at TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE TABLE upload_parts (
  upload_id UUID NOT NULL REFERENCES uploads(upload_id),
  part_number INTEGER NOT NULL,
  etag TEXT NOT NULL,
  size_bytes BIGINT NOT NULL,
  PRIMARY KEY (upload_id, part_number)
);
CREATE TABLE stored_objects (
  object_id UUID PRIMARY KEY,
  owner_id UUID NOT NULL,
  object_key TEXT NOT NULL UNIQUE,
  size_bytes BIGINT NOT NULL,
  scan_state TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**How to read it:** a primary key uniquely identifies a row; foreign keys connect related records; `CHECK` and `UNIQUE` constraints protect important rules even if application code has a bug. Store money as integer minor units, timestamps in UTC, and sensitive credentials as references to a secret manager rather than plain text.

## 6. High-level architecture

The numbered flow below describes the complete request path. Read it from left to right for the first request, then follow the event or worker steps for later asynchronous work.

```text
Global DNS -> edge/WAF/CDN -> regional L4/L7 load balancers
                                  |
                         API / stream gateways
                                  |
             stateless services and worker pools
              /            |             \
     partitioned stores  event bus  object storage
              |             |             |
          cache replicas   stream jobs  analytics/WORM
```

**Core design:** a regional, stateless request and worker plane backed by partitioned stores, an event bus, and object storage. At least three AZs exist per region. Services are stateless; databases, logs, and object storage own durable state.



![File Upload Service - high-level architecture flow](diagrams/24-file-upload.svg)

### Step-by-step data flow

**Timing guide:** These are illustrative steady-state service-time ranges, broadly p95 targets, not guarantees. They exclude client internet latency unless noted. Steps marked async/queue/provider are not added to the synchronous response time; their end-to-end completion can be much longer.


1. **Initialize.** The client creates an upload record and receives an object key/upload ID. **Typical time:** 5–20 ms upload-init API.
2. **Authorize.** The API issues presigned URL capabilities limited by object and size. **Typical time:** 1–10 ms authorization and quota checks.
3. **Upload.** The client sends parts directly to object storage and receives ETags. **Typical time:** Part transfer depends on network; control/ack typically 10–100 ms after each part.
4. **Record.** Each successful part is committed in the multipart/upload state. **Typical time:** 2–15 ms part metadata commit.
5. **Complete.** The client asks the API to combine parts and verify size/checksum. **Typical time:** 5–30 ms multipart completion request; object-store assembly can add 10–500 ms.
6. **Validate.** Object storage creates the final file and malware/content workers scan it. **Typical time:** 1–30 sec antivirus/content scan; large media can take minutes.
7. **Publish.** A metadata commit changes state to READY and emits a file-ready event. **Typical time:** 5–30 ms READY metadata commit.
8. **Download.** Authorized clients receive scoped, short-lived download URLs. **Typical time:** 1–10 ms signed URL creation; download time is client/network-dependent.

This separation matters: the request path protects correctness and returns a response quickly, while queues and workers absorb slow or retryable downstream work. A failure in a worker or provider should not silently lose or duplicate the original operation; the outbox, event log, idempotency record, or reconciliation job becomes the recovery path.

## Algorithms to explain in an interview

### 1. Resumable multipart upload

Large files are sent in independent parts so a network interruption does not force the entire file to restart.

**Workflow:** (1) Create an upload session with expected size and checksum. (2) Split bytes into numbered parts and upload each with a retryable part ID. (3) Store each part's ETag/checksum. (4) Complete only when the expected parts are present and final size/checksum validates.

**Pros:** Parallel throughput and recovery from partial failures. **Cons:** Requires cleanup of abandoned parts and careful part ordering/completion. **Use when:** Files are large or clients have unreliable networks.

### 2. Checksum verification

A checksum confirms that uploaded bytes match what the client intended.

**Workflow:** (1) Client calculates per-part and/or whole-object checksum. (2) Storage records checksum with each part. (3) Completion assembles parts and compares final checksum. (4) Mismatch leaves upload unpublishable and prompts retransmission.

**Pros:** Detects corruption and wrong/missing chunks. **Cons:** Whole-file hashing can be CPU-heavy; checksums do not prove file safety. **Use when:** Integrity matters for file storage, backups, and media uploads.

## AWS service mapping and illustrative monthly cost

The AWS services below are implementation options for the design, not requirements; equivalent services or self-managed components may be preferable. Keep the same correctness boundaries: a cache is not the source of truth, and durable writes/events must complete before acknowledging operations.

| Layer | AWS option | How it fits |
|---|---|---|
| Upload API | API Gateway + Lambda | Create upload sessions, enforce quotas, and issue presigned URLs. |
| Object data | Amazon S3 multipart upload + KMS | Durable parts, checksums, and final objects. |
| Processing | S3 Event Notifications + SQS + ECS/Lambda | Scan, transcode, or extract metadata asynchronously. |
| Malware | GuardDuty Malware Protection for S3 (where available) | Managed malware scanning workflow. |
| Downloads | CloudFront + signed URLs/cookies | Secure global delivery. |
| Metadata | DynamoDB | Upload state, part records, ownership, and scan status. |

**Illustrative MVP estimate:** **$100–$1,000/month** for a small, low-volume, single-region pilot (roughly two AZs where applicable, on-demand resources running 730 hours/month, and about 1–10 million lightweight API requests/month). This is a planning range, not a quote, and is separate from the large-scale DAU/QPS estimates above. **Excluded or especially variable:** Excludes stored GB-months, internet download egress, GuardDuty scan volume, and large-object transfer. Prices vary by region, date, service tier, retention, requests, data transfer, and commitment discounts. Recalculate with the [AWS Pricing Calculator](https://calculator.aws/) using expected request count, storage, retention, and outbound GB before deployment.

## 7. Caching strategy

Caching is a copy of frequently used data placed closer to the request. It makes large file uploads faster, but it can never become the hidden source of truth. A cache entry needs a key, a TTL, a tenant or regional scope, and a way to invalidate or replace it after a mutation. The core strategy is:

- Cache hot resources and configuration in a regional Redis/edge layer; use TTL, schema/version keys, request coalescing, and stale-while-revalidate where reads tolerate it
- Target cache hit ratio: **95%**.
- Cache keys include tenant, region, resource, and schema version.
- Use stale-while-revalidate for tolerant reads and request coalescing for cold misses.
- Cache TTL and invalidation tokens prevent old-region/config values from surviving a failover.
- Never cache secrets or authoritative mutable financial, inventory, or identity state.



### Example cache schema

Redis does not require fixed columns like SQL, so define a predictable key, value shape, expiration, and invalidation event. These are **cache examples**, not authoritative records. Values should be JSON or typed Redis structures, kept small, and scoped by tenant/region where applicable.

| Redis key pattern | Example value / Redis type | Suggested TTL | Invalidation or safety rule |
|---|---|---|---|
| `upload:{upload_id}:state` | JSON: expected parts, uploaded bytes, state, expiry | 1–5 min; absolute expiry from DB | Refresh after each part; reject once durable upload expires. |
| `upload:{upload_id}:part:{n}` | JSON: ETag, size, checksum | Until upload expiry | Persist part record in SQL; storage provider remains source for actual object bytes. |
| `download:{object_id}:metadata` | JSON: size, content type, scan state, access policy version | 30–120 sec | Invalidate on ACL/scan state change; issue signed URLs only after fresh authorization. |

Use cache-aside for reads: check Redis, load from the database on a miss, then populate Redis. On writes, commit the source-of-truth change first and invalidate or version the cache afterward. A cache outage should cause a controlled database fallback or a documented degraded response, never a false success.

## 8. Database indexing and sharding

An index helps the database find rows without scanning every row. Sharding divides rows across multiple machines by a stable partition key. For large file uploads, the chosen key should place the same logical workload together and avoid a single “hot” tenant or identifier that sends all traffic to one shard. The practical rules are:

- Partition by the dominant stable key, add composite indexes for API query shapes and keyset pagination, and keep hot range/key lookups out of cross-shard joins
- Use composite indexes that match complete query predicates and keyset pagination.
- Replica lag is bounded for reads; critical reads use primary or require confirmed lag.
- Avoid cross-shard joins in request paths; use denormalized views or stream-built materialized reads.
- Automate split/merge and rebalance while preserving stable partition keys.

## 9. Load balancing

A load balancer acts as a traffic director. It receives many requests and sends each request to a healthy service instance. It also removes unhealthy instances, spreads traffic across zones, and protects a regional deployment during deployments or failures. The core balancing decisions are:

- DNS/edge routes traffic to the nearest healthy region; L7 routes services and retries safely.
- L4 spreads connections across zones; health checks remove non-serving instances.
- Weighted canary rollouts, zone-independent capacity, and automatic rollback are mandatory.
- Autoscale APIs and workers on p95 latency and queue depth, plus hard CPU/concurrency limits.

## 10. Horizontal and vertical scaling

Horizontal scaling means adding more machines; vertical scaling means making one machine larger. Stateless APIs and workers are usually horizontal because capacity can be added or removed freely. Databases, brokers, and consensus nodes require measured vertical or partitioned scaling because they own data. This design scales large file uploads as follows:

- Horizontally scale stateless APIs, gateways, stream workers, caches, brokers, and replicas.
- Vertically scale only identified leader/store bottlenecks using measured CPU, memory, IOPS, and network.
- Preprovision for launch peaks, not only average CPU. Retain 30–50% incident capacity.
- Partition or shard before a host becomes the availability and throughput ceiling.

## 11. Concurrency and consistency

Concurrency means multiple clients may read or change the same state at the same time. Consistency defines whether every reader sees the latest committed result. File Upload Service should use strong consistency only for the operation whose correctness would be broken by a stale decision, while allowing lower latency views and analytics to lag. The concurrency model is:

- Strong consistency protects mutations and resource invariants; fan-out, analytics, and provider outcomes remain asynchronous and reconciled
- Mutations use compare-and-set or conditional writes with monotonically increasing versions.
- Stable resource and event IDs make retries replay-safe.
- Cross-region operations define an explicit consistency mode and read-after-write boundary.
- Quorum or transaction boundaries protect invariants; analytics and fan-out remain asynchronous.

## 12. Failure handling and retries

A distributed system must assume that processes, networks, providers, and regions fail. A retry is a second attempt after uncertainty: it should happen only for a likely transient failure and must never create a second business result. This design handles failure with bounded retries, backoff, isolation, and durable replay. The recovery flow is:

- Retry transient failures with exponential backoff and full jitter, fence stale workers/leaders, send poison messages to a DLQ, and replay from durable state
- Retry only transient failures with exponential backoff, full jitter, and bounded attempts.
- Circuit breakers and bulkheads isolate provider/dependency failures; queues use DLQ and replay.
- Durable writes come before acknowledgments. A multi-region failover runbook fences old leaders.
- Run chaos tests for broker loss, database promotion, cache loss, and partial provider failure.

## 13. Idempotency

Idempotency means repeating the same mutation has the same business outcome as doing it once. It is essential because timeouts mean a client does not know whether its first request succeeded. A Client Starting A Multipart Upload sends an idempotency key, and the system stores whether the operation is in progress or finished before executing side effects. The rules are:

- Scope idempotency keys by tenant, operation, and resource; retain them beyond the retry window.
- Record in-progress state before side effects. Concurrent retries wait or receive in-flight status.
- Replay only terminal responses and preserve original status, headers, and body.
- Consumer events carry immutable IDs and outbox/send keys prevent duplicate external effects.

## 14. Monitoring and observability

Monitoring answers what is happening now, while observability helps explain why it happened. Metrics show traffic and saturation, logs record event details, and distributed traces connect one request across every service. For large file uploads, operators need both system health and business health. The practical setup is:

- RED metrics: request rate, error rate, and duration; add saturation, queue lag, retries, cache, and replica lag.
- Propagate trace, span, region, tenant tier, and resource IDs across calls and event headers.
- Dashboards cover SLO burn, freshness, backlog, reconciliation discrepancy, and business success.
- Alert on actionable symptoms, include runbooks, and deduplicate before paging.

## 15. Security considerations

Security is part of every request path, not a separate final step. A user or service must prove identity, receive only the permissions required for this resource, and keep sensitive data unreadable if storage or network links are compromised. File Upload Service should apply these controls:

- Authenticate every service and user, authorize at tenant/resource scope, encrypt in transit and at rest, rotate secrets, and retain security audits
- Least-privilege IAM/workload identity, network segmentation, short-lived credentials, and mTLS.
- TLS in transit and encryption at rest; separate keys for regions or enterprise tenants when needed.
- DDoS, abuse, privacy, retention, secret rotation, and audit access reviews are part of operations.
- Security events are retained immutably and access controlled.

## 16. Bottlenecks and trade-offs

Every design chooses among latency, cost, availability, consistency, and operational complexity. A solution that scales large file uploads will have one or more known pressure points, and the answer is to measure them before adding complexity. The main trade-offs are:

- The dominant risks are hot partitions, stale caches, event/provider retries, regional failover, and cross-shard fan-out
- Strict consistency improves correctness but raises latency and reduces partition tolerance; document exact boundaries.
- Push reduces read fan-out but raises write fan-out; pull or hybrid models improve hot-user resilience.
- Favor proven SQL/KV/object/stream primitives over a custom distributed state engine.
- Start from measured data; expand shards and replicas only from actual CPU, IOPS, lag, and request skew.

## 17. Interview discussion prompts

1. What invariant is strict and what can be eventually consistent?
2. How does the partition key distribute the dominant traffic and avoid hot spots?
3. What is replay-safe under duplicate delivery and client retry?
4. What happens during cache, broker, regional, or provider loss?
5. Which p99 bottleneck should trigger scale-out first?
