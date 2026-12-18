# WhatsApp / Chat System

**Difficulty:** Hard

> **Scale note:** The numbers below are illustrative FAANG-style targets based on public-scale patterns, not confidential company measurements. Adjust them for the exact interview prompt.

## 1. Functional requirements

A functional requirement is something an authorized user or service can directly do. Before building WhatsApp / Chat System, the system should define who initiates each action, what data it changes, and what result is returned.

- The primary actor can create or update chat messages and receive a stable resource ID.
- The system can retrieve, list, search, filter, or cancel the resource by documented ownership and state rules.
- Users and downstream services receive state changes, audit events, and an operation result; retries do not create duplicate outcomes.


## 2. Non-functional requirements

A non-functional requirement describes **how well** the system must behave rather than **what** it does. WhatsApp / Chat System should be reliable enough that users do not notice partial failures and scalable enough that growth changes capacity, not correctness.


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
| DAU | 700M |
| Read requests/day | 56000M |
| Write requests/day | 10500M |
| Average read QPS | 648148 |
| Average write QPS | 121528 |
| Peak combined QPS | 6157407 (about 8x average) |
| Average record size | 2000 KB |
| Daily storage growth | 21000.00 TB |
| Yearly storage growth | 7665000.00 TB |
| Five-year storage requirement | 38325000.00 TB |
| Replication storage overhead | 63000.00 TB/day at factor 3 |
| Average ingress bandwidth | 497777.8 Mbps |
| Average egress bandwidth | 10370370.4 Mbps |
| Cache working set | 56000 GB |
| Database throughput | 769676 operations/sec average |
| Logical data shards | 64 initially |
| Application capacity | about 1232 stateless instances at 5,000 combined RPS/instance |


## Calculation walkthrough

The calculations use exact scales in the estimate table. Keep the units consistent and round only at the end.

1. **DAU and per-user activity**: start with **700M DAU**. The estimate assumes about **80 read actions/user/day** and **15 write actions/user/day**.
   - Reads/day = 700M × 80 = **56000M**.
   - Writes/day = 700M × 15 = **10500M**.

2. **Average QPS**: divide daily actions by 86,400 seconds/day.
   - Read QPS = 56000M ÷ 86,400 ≈ **648148 reads/sec**.
   - Write QPS = 10500M ÷ 86,400 ≈ **121528 writes/sec**.

3. **Peak QPS**: multiply the combined average by the chosen peak multiplier.
   - Combined average = 648148 + 121528 = **769676 RPS**.
   - Peak = (648148 + 121528) × 8 ≈ **6157407 RPS**.

4. **Record and storage size**: use the average durable record size of **2000 KB**.
   - Daily = 10500M records/day × 2000 KB = **21000.00 TB**.
   - Yearly = 21000.00 TB × 365 = **7665000.00 TB**.
   - Five-year = 7665000.00 TB × 5 = **38325000.00 TB**.

5. **Replication overhead**: multiply logical daily storage by the replica factor shown in the table.
   - Replication = **63000.00 TB/day at factor 3** for the stated replication factor.

6. **Ingress bandwidth**: convert average write QPS × write payload × 8 bits/byte.
   - Calculation: **512.0 KB/write × 121528 writes/sec × 8 bits/byte ÷ 1M** = **497777.8 Mbps**. Use peak write QPS with a safety factor for burst capacity.

7. **Egress bandwidth**: convert average read QPS × read payload × 8 bits/byte.
   - Calculation: **2000.0 KB/read × 648148 reads/sec × 8 bits/byte ÷ 1M** = **10370370.4 Mbps**. For object/CDN-heavy systems, add the CDN-origin and large-file transfer separately.

8. **Cache memory**: retain a hot working set of approximately 0.5% of the high-volume daily payload, adjusted for hit rate, object metadata, and replica overhead.
   - Starting target: **56000 GB**. Then validate it against the 95% cache-hit design target and the actual hot-key distribution.

9. **Database throughput**: add average reads and writes.
   - **769676 operations/sec average**. Plan for the peak-to-average ratio and reserve capacity for retries, reconciliation, replicas, and maintenance.

10. **Shards and application instances**:
   - Logical shards: **64 initially**. For a detailed capacity check, use 2 TB per shard and also verify IOPS, CPU, memory, and throughput.
   - Application instances: **about 1232 stateless instances at 5,000 combined RPS/instance**. This assumes roughly 5,000 combined RPS per stateless instance and should be load-tested.

### Practice rule

For an interview, show the assumptions, one formula per line, and the final rounded number. The strongest answer also states which multiplier is sensitive: **read/write ratio, peak multiplier, replica factor, cache hit ratio, or average payload size**.

**Formula checks:** reads/day = DAU × reads/user; write QPS = writes/day ÷ 86,400; peak = (read QPS + write QPS) × peak multiplier; storage = writes/day × record size; cache ≈ 0.5% of hot daily payload. Add throughput, IOPS, and five-year growth to the shard count.

## 4. API design

An API is the public conversation between **a connected sender and recipient** and the system. It should use resource-oriented URLs, stable IDs, explicit HTTP status codes, and a consistent error format. Create operations return a resource ID and current state; read operations support filtering and cursor pagination so they do not become expensive offset scans. The main endpoints for this design are:

- `POST /v1/conversations/{id}/messages`
- `GET /v1/conversations/{id}/messages?cursor=...`
- `POST /v1/conversations/{id}/read`


All mutations accept `Idempotency-Key`, return a stable resource ID, and expose an operation state. Collections use cursor pagination and return `trace_id`, rate-limit headers, and machine-readable errors.

## 5. Database schema design

Below is a **sample PostgreSQL schema** for the core durable data. It is intentionally small enough to learn from; production deployments would add tenant-specific partitioning, migrations, retention rules, and operational indexes. The database is the source of truth: Redis or another cache can be rebuilt from it.

```sql
CREATE TABLE conversations (
  conversation_id UUID PRIMARY KEY,
  conversation_type TEXT NOT NULL CHECK (conversation_type IN ('direct','group')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  last_sequence BIGINT NOT NULL DEFAULT 0
);
CREATE TABLE conversation_members (
  conversation_id UUID NOT NULL REFERENCES conversations(conversation_id),
  user_id UUID NOT NULL,
  joined_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  role TEXT NOT NULL DEFAULT 'member',
  PRIMARY KEY (conversation_id, user_id)
);
CREATE TABLE messages (
  conversation_id UUID NOT NULL,
  sequence BIGINT NOT NULL,
  message_id UUID NOT NULL UNIQUE,
  sender_id UUID NOT NULL,
  encrypted_payload BYTEA NOT NULL,
  sent_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (conversation_id, sequence)
);
CREATE INDEX messages_sender_time ON messages (sender_id, sent_at DESC);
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



![WhatsApp / Chat System - high-level architecture flow](diagrams/06-whatsapp-chat.svg)

### Step-by-step data flow

**Timing guide:** These are illustrative steady-state service-time ranges, broadly p95 targets, not guarantees. They exclude client internet latency unless noted. Steps marked async/queue/provider are not added to the synchronous response time; their end-to-end completion can be much longer.


1. **Connect.** The client establishes an authenticated WebSocket connection. **Typical time:** 5–30 ms WebSocket/API ingress.
2. **Send.** The client submits a message with conversation and stable message IDs. **Typical time:** 1–10 ms membership and idempotency check.
3. **Validate.** The chat gateway checks membership, permissions, and idempotency. **Typical time:** 2–15 ms partition sequence assignment and durable append.
4. **Order.** The chat service appends the message to the conversation partition. **Typical time:** 5–25 ms durable message-store commit.
5. **Durable write.** The message is written to the ordered store before acknowledgment. **Typical time:** 2–20 ms event publish/fanout enqueue.
6. **Fan out.** The event stream sends data to online gateways and offline inbox workers. **Typical time:** 5–50 ms push to online gateway; device network adds variable delay.
7. **Deliver.** Gateways push live messages and receipts to matching devices. **Typical time:** 5–30 ms receipt persistence after client ack.
8. **Sync.** Offline devices reconnect and fetch missing messages with a cursor. **Typical time:** 5–30 ms cursor read; offline catch-up is paged and may take longer.

This separation matters: the request path protects correctness and returns a response quickly, while queues and workers absorb slow or retryable downstream work. A failure in a worker or provider should not silently lose or duplicate the original operation; the outbox, event log, idempotency record, or reconciliation job becomes the recovery path.

## Algorithms to explain in an interview

### 1. Per-conversation sequence assignment

Messages in a conversation need a stable order even if many devices send simultaneously. Assign a sequence number at the conversation's partition/leader.

**Workflow:** (1) Validate that the sender is a conversation member. (2) The partition atomically increments `last_sequence` and stores the message at that sequence. (3) Acknowledge only after the durable append. (4) Recipients read messages by sequence and deduplicate by `message_id`.

**Pros:** Simple, deterministic order within a conversation. **Cons:** One very large group can become a hot partition; cross-conversation global ordering is not provided. **Use when:** Chat history must be ordered per room or conversation.

### 2. Online fan-out and offline inbox

Online recipients should receive messages immediately, while disconnected recipients need durable catch-up.

**Workflow:** (1) Publish a message-created event keyed by conversation. (2) Fanout workers find current online device gateways and push the message. (3) For offline users, store a durable inbox/cursor rather than holding a live connection. (4) On reconnect, the device requests records after its last acknowledged sequence.

**Pros:** Online delivery is fast and offline delivery is reliable. **Cons:** Groups with many members produce high write fanout; presence is approximate. **Use when:** A messaging system supports multiple devices and intermittent connectivity.

## AWS service mapping and illustrative monthly cost

The AWS services below are implementation options for the design, not requirements; equivalent services or self-managed components may be preferable. Keep the same correctness boundaries: a cache is not the source of truth, and durable writes/events must complete before acknowledging operations.

| Layer | AWS option | How it fits |
|---|---|---|
| Realtime edge | API Gateway WebSocket API + AWS WAF | Authenticated persistent client connections and route handling. |
| Chat services | ECS Fargate or EKS | Conversation membership, ordering, fanout, and receipts. |
| Messages | DynamoDB | Partitioned conversation history and offline cursors. |
| Presence/cache | ElastiCache for Redis | Short-lived device presence and recent conversation state. |
| Fanout | Amazon MSK or SNS/SQS | Durable message events and offline delivery workers. |
| Media | S3 + CloudFront + KMS | Encrypted objects and edge delivery for attachments. |
| Push/observability | Amazon SNS + CloudWatch | Device push notifications, metrics, and traces. |

**Illustrative MVP estimate:** **$300–$2,000/month** for a small, low-volume, single-region pilot (roughly two AZs where applicable, on-demand resources running 730 hours/month, and about 1–10 million lightweight API requests/month). This is a planning range, not a quote, and is separate from the large-scale DAU/QPS estimates above. **Excluded or especially variable:** Excludes substantial WebSocket connection-hours, message volume, media storage/egress, and push-provider charges. Prices vary by region, date, service tier, retention, requests, data transfer, and commitment discounts. Recalculate with the [AWS Pricing Calculator](https://calculator.aws/) using expected request count, storage, retention, and outbound GB before deployment.

## 7. Caching strategy

Caching is a copy of frequently used data placed closer to the request. It makes chat messages faster, but it can never become the hidden source of truth. A cache entry needs a key, a TTL, a tenant or regional scope, and a way to invalidate or replace it after a mutation. The core strategy is:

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
| `conv:{conversation_id}:recent` | Redis LIST of recent message IDs + sequence cursors | 30–120 sec | Append on new message; trim list; database is source of truth. |
| `presence:{user_id}:{device_id}` | Redis HASH: gateway_id, device_state, last_seen | 60–120 sec lease | Refresh heartbeat; expire on disconnect; presence is approximate. |
| `members:{conversation_id}` | Redis SET of member IDs and membership version | 1–5 min | Invalidate immediately on membership/role change; verify access for sensitive operations. |

Use cache-aside for reads: check Redis, load from the database on a miss, then populate Redis. On writes, commit the source-of-truth change first and invalidate or version the cache afterward. A cache outage should cause a controlled database fallback or a documented degraded response, never a false success.

## 8. Database indexing and sharding

An index helps the database find rows without scanning every row. Sharding divides rows across multiple machines by a stable partition key. For chat messages, the chosen key should place the same logical workload together and avoid a single “hot” tenant or identifier that sends all traffic to one shard. The practical rules are:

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

Horizontal scaling means adding more machines; vertical scaling means making one machine larger. Stateless APIs and workers are usually horizontal because capacity can be added or removed freely. Databases, brokers, and consensus nodes require measured vertical or partitioned scaling because they own data. This design scales chat messages as follows:

- Horizontally scale stateless APIs, gateways, stream workers, caches, brokers, and replicas.
- Vertically scale only identified leader/store bottlenecks using measured CPU, memory, IOPS, and network.
- Preprovision for launch peaks, not only average CPU. Retain 30–50% incident capacity.
- Partition or shard before a host becomes the availability and throughput ceiling.

## 11. Concurrency and consistency

Concurrency means multiple clients may read or change the same state at the same time. Consistency defines whether every reader sees the latest committed result. WhatsApp / Chat System should use strong consistency only for the operation whose correctness would be broken by a stale decision, while allowing lower latency views and analytics to lag. The concurrency model is:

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

Idempotency means repeating the same mutation has the same business outcome as doing it once. It is essential because timeouts mean a client does not know whether its first request succeeded. A Connected Sender And Recipient sends an idempotency key, and the system stores whether the operation is in progress or finished before executing side effects. The rules are:

- Scope idempotency keys by tenant, operation, and resource; retain them beyond the retry window.
- Record in-progress state before side effects. Concurrent retries wait or receive in-flight status.
- Replay only terminal responses and preserve original status, headers, and body.
- Consumer events carry immutable IDs and outbox/send keys prevent duplicate external effects.

## 14. Monitoring and observability

Monitoring answers what is happening now, while observability helps explain why it happened. Metrics show traffic and saturation, logs record event details, and distributed traces connect one request across every service. For chat messages, operators need both system health and business health. The practical setup is:

- RED metrics: request rate, error rate, and duration; add saturation, queue lag, retries, cache, and replica lag.
- Propagate trace, span, region, tenant tier, and resource IDs across calls and event headers.
- Dashboards cover SLO burn, freshness, backlog, reconciliation discrepancy, and business success.
- Alert on actionable symptoms, include runbooks, and deduplicate before paging.

## 15. Security considerations

Security is part of every request path, not a separate final step. A user or service must prove identity, receive only the permissions required for this resource, and keep sensitive data unreadable if storage or network links are compromised. WhatsApp / Chat System should apply these controls:

- Authenticate every service and user, authorize at tenant/resource scope, encrypt in transit and at rest, rotate secrets, and retain security audits
- Least-privilege IAM/workload identity, network segmentation, short-lived credentials, and mTLS.
- TLS in transit and encryption at rest; separate keys for regions or enterprise tenants when needed.
- DDoS, abuse, privacy, retention, secret rotation, and audit access reviews are part of operations.
- Security events are retained immutably and access controlled.

## 16. Bottlenecks and trade-offs

Every design chooses among latency, cost, availability, consistency, and operational complexity. A solution that scales chat messages will have one or more known pressure points, and the answer is to measure them before adding complexity. The main trade-offs are:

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
