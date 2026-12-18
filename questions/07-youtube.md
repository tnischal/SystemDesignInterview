# YouTube

**Difficulty:** Hard

> **Scale note:** The numbers below are illustrative FAANG-style targets based on public-scale patterns, not confidential company measurements. Adjust them for the exact interview prompt.

## 1. Functional requirements

A functional requirement is something an authorized user or service can directly do. Before building YouTube, the system should define who initiates each action, what data it changes, and what result is returned.

- The primary actor can create or update video objects and receive a stable resource ID.
- The system can retrieve, list, search, filter, or cancel the resource by documented ownership and state rules.
- Users and downstream services receive state changes, audit events, and an operation result; retries do not create duplicate outcomes.


## 2. Non-functional requirements

A non-functional requirement describes **how well** the system must behave rather than **what** it does. YouTube should be reliable enough that users do not notice partial failures and scalable enough that growth changes capacity, not correctness.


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
| DAU | 2000M |
| Read requests/day | 60000M |
| Write requests/day | 40M |
| Average read QPS | 694444 |
| Average write QPS | 463 |
| Peak combined QPS | 6949074 (about 10x average) |
| Average record size | 2000 KB |
| Daily storage growth | 80.00 TB |
| Yearly storage growth | 29200.00 TB |
| Five-year storage requirement | 146000.00 TB |
| Replication storage overhead | 240.00 TB/day at factor 3 |
| Average ingress bandwidth | 7407.4 Mbps |
| Average egress bandwidth | 11111111.1 Mbps |
| Cache working set | 60000 GB |
| Database throughput | 694907 operations/sec average |
| Logical data shards | 128 initially |
| Application capacity | about 1390 stateless instances at 5,000 combined RPS/instance |


## Calculation walkthrough

The calculations use exact scales in the estimate table. Keep the units consistent and round only at the end.

1. **DAU and per-user activity**: start with **2000M DAU**. The estimate assumes about **30 read actions/user/day** and **0 write actions/user/day**.
   - Reads/day = 2000M × 30 = **60000M**.
   - Writes/day = 2000M × 0 = **40M**.

2. **Average QPS**: divide daily actions by 86,400 seconds/day.
   - Read QPS = 60000M ÷ 86,400 ≈ **694444 reads/sec**.
   - Write QPS = 40M ÷ 86,400 ≈ **463 writes/sec**.

3. **Peak QPS**: multiply the combined average by the chosen peak multiplier.
   - Combined average = 694444 + 463 = **694907 RPS**.
   - Peak = (694444 + 463) × 10 ≈ **6949074 RPS**.

4. **Record and storage size**: use the average durable record size of **2000 KB**.
   - Daily = 40M records/day × 2000 KB = **80.00 TB**.
   - Yearly = 80.00 TB × 365 = **29200.00 TB**.
   - Five-year = 29200.00 TB × 5 = **146000.00 TB**.

5. **Replication overhead**: multiply logical daily storage by the replica factor shown in the table.
   - Replication = **240.00 TB/day at factor 3** for the stated replication factor.

6. **Ingress bandwidth**: convert average write QPS × write payload × 8 bits/byte.
   - Calculation: **1999.8 KB/write × 463 writes/sec × 8 bits/byte ÷ 1M** = **7407.4 Mbps**. Use peak write QPS with a safety factor for burst capacity.

7. **Egress bandwidth**: convert average read QPS × read payload × 8 bits/byte.
   - Calculation: **2000.0 KB/read × 694444 reads/sec × 8 bits/byte ÷ 1M** = **11111111.1 Mbps**. For object/CDN-heavy systems, add the CDN-origin and large-file transfer separately.

8. **Cache memory**: retain a hot working set of approximately 0.5% of the high-volume daily payload, adjusted for hit rate, object metadata, and replica overhead.
   - Starting target: **60000 GB**. Then validate it against the 95% cache-hit design target and the actual hot-key distribution.

9. **Database throughput**: add average reads and writes.
   - **694907 operations/sec average**. Plan for the peak-to-average ratio and reserve capacity for retries, reconciliation, replicas, and maintenance.

10. **Shards and application instances**:
   - Logical shards: **128 initially**. For a detailed capacity check, use 2 TB per shard and also verify IOPS, CPU, memory, and throughput.
   - Application instances: **about 1390 stateless instances at 5,000 combined RPS/instance**. This assumes roughly 5,000 combined RPS per stateless instance and should be load-tested.

### Practice rule

For an interview, show the assumptions, one formula per line, and the final rounded number. The strongest answer also states which multiplier is sensitive: **read/write ratio, peak multiplier, replica factor, cache hit ratio, or average payload size**.

**Formula checks:** reads/day = DAU × reads/user; write QPS = writes/day ÷ 86,400; peak = (read QPS + write QPS) × peak multiplier; storage = writes/day × record size; cache ≈ 0.5% of hot daily payload. Add throughput, IOPS, and five-year growth to the shard count.

## 4. API design

An API is the public conversation between **a creator uploading a video** and the system. It should use resource-oriented URLs, stable IDs, explicit HTTP status codes, and a consistent error format. Create operations return a resource ID and current state; read operations support filtering and cursor pagination so they do not become expensive offset scans. The main endpoints for this design are:

- `POST /v1/videos`
- `PUT /v1/videos/{id}/parts`
- `POST /v1/videos/{id}/publish`
- `GET /v1/videos/{id}`


All mutations accept `Idempotency-Key`, return a stable resource ID, and expose an operation state. Collections use cursor pagination and return `trace_id`, rate-limit headers, and machine-readable errors.

## 5. Database schema design

Below is a **sample PostgreSQL schema** for the core durable data. It is intentionally small enough to learn from; production deployments would add tenant-specific partitioning, migrations, retention rules, and operational indexes. The database is the source of truth: Redis or another cache can be rebuilt from it.

```sql
CREATE TABLE videos (
  video_id UUID PRIMARY KEY,
  owner_id UUID NOT NULL,
  title TEXT NOT NULL,
  visibility TEXT NOT NULL,
  state TEXT NOT NULL,
  object_key TEXT NOT NULL,
  duration_seconds INTEGER,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  published_at TIMESTAMPTZ
);
CREATE TABLE video_formats (
  video_id UUID NOT NULL REFERENCES videos(video_id),
  codec TEXT NOT NULL,
  height INTEGER NOT NULL,
  object_key TEXT NOT NULL,
  bitrate_kbps INTEGER NOT NULL,
  PRIMARY KEY (video_id, codec, height)
);
CREATE TABLE video_stats_daily (
  video_id UUID NOT NULL REFERENCES videos(video_id),
  day DATE NOT NULL,
  views BIGINT NOT NULL DEFAULT 0,
  watch_seconds BIGINT NOT NULL DEFAULT 0,
  PRIMARY KEY (video_id, day)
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



![YouTube - high-level architecture flow](diagrams/07-youtube.svg)

### Step-by-step data flow

**Timing guide:** These are illustrative steady-state service-time ranges, broadly p95 targets, not guarantees. They exclude client internet latency unless noted. Steps marked async/queue/provider are not added to the synchronous response time; their end-to-end completion can be much longer.


1. **Create.** The creator starts an upload and receives a resumable upload session. **Typical time:** 5–30 ms upload-session API; client upload duration excluded.
2. **Upload.** Chunks are streamed directly to durable object storage through signed URLs. **Typical time:** 10–100 ms session authorization/control-plane setup.
3. **Commit.** A manifest commit atomically records upload state and original object location. **Typical time:** 10–100 ms multipart manifest commit after upload.
4. **Transcode.** A transcoding DAG produces adaptive HLS/DASH formats and thumbnails. **Typical time:** 1–30 min transcoding depending on duration, codec, resolution, and queue; not request latency.
5. **Publish.** The metadata service switches the video to published after required jobs succeed. **Typical time:** 5–30 ms publish-state transaction after required renditions complete.
6. **Serve.** The CDN caches video segments and serves them from the nearest edge. **Typical time:** 10–100 ms CDN cache hit; 50–500 ms origin miss before first segment.
7. **Search.** Metadata/index streams update title, description, topic, and moderation records. **Typical time:** 1–30 s for search/index propagation.
8. **Observe.** View and engagement events are aggregated asynchronously for counts and ranking. **Typical time:** 1–10 s counter aggregation windows; playback is not blocked.

This separation matters: the request path protects correctness and returns a response quickly, while queues and workers absorb slow or retryable downstream work. A failure in a worker or provider should not silently lose or duplicate the original operation; the outbox, event log, idempotency record, or reconciliation job becomes the recovery path.

## Algorithms to explain in an interview

### 1. Asynchronous transcoding DAG

A video cannot be played efficiently on every device directly from the original upload. A directed acyclic graph (DAG) describes independent processing tasks and their dependencies.

**Workflow:** (1) Validate and persist the upload. (2) Create jobs for probing, thumbnail extraction, and each codec/resolution. (3) Run independent jobs in parallel and retry failed tasks from their inputs. (4) Publish a manifest only after required renditions are ready.

**Pros:** Parallel work improves throughput; failed renditions can be retried independently. **Cons:** Transcoding is compute-heavy and produces many objects; orchestration and partial completion need tracking. **Use when:** Media must be converted into multiple playback formats.

### 2. Adaptive bitrate selection

HLS/DASH manifests offer several segment qualities. The player chooses quality based on estimated bandwidth and buffer health.

**Workflow:** (1) Player downloads a small segment and measures throughput. (2) It compares throughput with rendition bitrates and safety margin. (3) It chooses a quality that is likely to finish before the playback buffer empties. (4) It increases/decreases quality as network conditions change.

**Pros:** Playback adapts to varied devices and networks, reducing stalls. **Cons:** Quality can oscillate; estimates lag sudden bandwidth changes. **Use when:** Streaming video over variable networks.

## AWS service mapping and illustrative monthly cost

The AWS services below are implementation options for the design, not requirements; equivalent services or self-managed components may be preferable. Keep the same correctness boundaries: a cache is not the source of truth, and durable writes/events must complete before acknowledging operations.

| Layer | AWS option | How it fits |
|---|---|---|
| Upload/media | S3 multipart upload + KMS | Resumable source video and rendition storage. |
| Transcode | AWS Elemental MediaConvert + Step Functions | Managed rendition jobs and workflow orchestration. |
| Delivery | CloudFront + Origin Access Control | Adaptive bitrate segments delivered from edge locations. |
| API/metadata | API Gateway + ECS Fargate + DynamoDB or Aurora | Video state, ownership, manifests, and metadata. |
| Search | Amazon OpenSearch Service | Searchable titles, tags, and descriptions. |
| Events/monitoring | Kinesis Data Streams + CloudWatch | Engagement events, processing metrics, and alarms. |

**Illustrative MVP estimate:** **$400–$3,000/month** for a small, low-volume, single-region pilot (roughly two AZs where applicable, on-demand resources running 730 hours/month, and about 1–10 million lightweight API requests/month). This is a planning range, not a quote, and is separate from the large-scale DAU/QPS estimates above. **Excluded or especially variable:** Excludes video-minute transcoding, large S3 footprint, and especially CloudFront internet egress, which can dominate cost. Prices vary by region, date, service tier, retention, requests, data transfer, and commitment discounts. Recalculate with the [AWS Pricing Calculator](https://calculator.aws/) using expected request count, storage, retention, and outbound GB before deployment.

## 7. Caching strategy

Caching is a copy of frequently used data placed closer to the request. It makes video objects faster, but it can never become the hidden source of truth. A cache entry needs a key, a TTL, a tenant or regional scope, and a way to invalidate or replace it after a mutation. The core strategy is:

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
| `video:{video_id}:metadata` | JSON: title, owner_id, visibility, state, manifest_version | 1–5 min | Invalidate on metadata/privacy change; purge or version CDN manifests after publish changes. |
| `manifest:{video_id}:{version}` | JSON: available formats and segment object paths | 5–30 min | Immutable versioned key; publish new version instead of mutating in place. |
| `popular:{region}:{video_id}:stats` | JSON: approximate views/likes bucket | 10–60 sec | Eventual counter refresh; never use cache count for billing or ownership decisions. |

Use cache-aside for reads: check Redis, load from the database on a miss, then populate Redis. On writes, commit the source-of-truth change first and invalidate or version the cache afterward. A cache outage should cause a controlled database fallback or a documented degraded response, never a false success.

## 8. Database indexing and sharding

An index helps the database find rows without scanning every row. Sharding divides rows across multiple machines by a stable partition key. For video objects, the chosen key should place the same logical workload together and avoid a single “hot” tenant or identifier that sends all traffic to one shard. The practical rules are:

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

Horizontal scaling means adding more machines; vertical scaling means making one machine larger. Stateless APIs and workers are usually horizontal because capacity can be added or removed freely. Databases, brokers, and consensus nodes require measured vertical or partitioned scaling because they own data. This design scales video objects as follows:

- Horizontally scale stateless APIs, gateways, stream workers, caches, brokers, and replicas.
- Vertically scale only identified leader/store bottlenecks using measured CPU, memory, IOPS, and network.
- Preprovision for launch peaks, not only average CPU. Retain 30–50% incident capacity.
- Partition or shard before a host becomes the availability and throughput ceiling.

## 11. Concurrency and consistency

Concurrency means multiple clients may read or change the same state at the same time. Consistency defines whether every reader sees the latest committed result. YouTube should use strong consistency only for the operation whose correctness would be broken by a stale decision, while allowing lower latency views and analytics to lag. The concurrency model is:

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

Idempotency means repeating the same mutation has the same business outcome as doing it once. It is essential because timeouts mean a client does not know whether its first request succeeded. A Creator Uploading A Video sends an idempotency key, and the system stores whether the operation is in progress or finished before executing side effects. The rules are:

- Scope idempotency keys by tenant, operation, and resource; retain them beyond the retry window.
- Record in-progress state before side effects. Concurrent retries wait or receive in-flight status.
- Replay only terminal responses and preserve original status, headers, and body.
- Consumer events carry immutable IDs and outbox/send keys prevent duplicate external effects.

## 14. Monitoring and observability

Monitoring answers what is happening now, while observability helps explain why it happened. Metrics show traffic and saturation, logs record event details, and distributed traces connect one request across every service. For video objects, operators need both system health and business health. The practical setup is:

- RED metrics: request rate, error rate, and duration; add saturation, queue lag, retries, cache, and replica lag.
- Propagate trace, span, region, tenant tier, and resource IDs across calls and event headers.
- Dashboards cover SLO burn, freshness, backlog, reconciliation discrepancy, and business success.
- Alert on actionable symptoms, include runbooks, and deduplicate before paging.

## 15. Security considerations

Security is part of every request path, not a separate final step. A user or service must prove identity, receive only the permissions required for this resource, and keep sensitive data unreadable if storage or network links are compromised. YouTube should apply these controls:

- Authenticate every service and user, authorize at tenant/resource scope, encrypt in transit and at rest, rotate secrets, and retain security audits
- Least-privilege IAM/workload identity, network segmentation, short-lived credentials, and mTLS.
- TLS in transit and encryption at rest; separate keys for regions or enterprise tenants when needed.
- DDoS, abuse, privacy, retention, secret rotation, and audit access reviews are part of operations.
- Security events are retained immutably and access controlled.

## 16. Bottlenecks and trade-offs

Every design chooses among latency, cost, availability, consistency, and operational complexity. A solution that scales video objects will have one or more known pressure points, and the answer is to measure them before adding complexity. The main trade-offs are:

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
