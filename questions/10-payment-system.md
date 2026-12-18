# Payment System

**Difficulty:** Hard

> **Scale note:** The numbers below are illustrative FAANG-style targets based on public-scale patterns, not confidential company measurements. Adjust them for the exact interview prompt.

## 1. Functional requirements

A functional requirement is something an authorized user or service can directly do. Before building Payment System, the system should define who initiates each action, what data it changes, and what result is returned.

- The primary actor can create or update payments and ledger entries and receive a stable resource ID.
- The system can retrieve, list, search, filter, or cancel the resource by documented ownership and state rules.
- Users and downstream services receive state changes, audit events, and an operation result; retries do not create duplicate outcomes.


## 2. Non-functional requirements

A non-functional requirement describes **how well** the system must behave rather than **what** it does. Payment System should be reliable enough that users do not notice partial failures and scalable enough that growth changes capacity, not correctness.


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
| DAU | 150M |
| Read requests/day | 6000M |
| Write requests/day | 1200M |
| Average read QPS | 69444 |
| Average write QPS | 13889 |
| Peak combined QPS | 666667 (about 8x average) |
| Average record size | 2000 KB |
| Daily storage growth | 2400.00 TB |
| Yearly storage growth | 876000.00 TB |
| Five-year storage requirement | 4380000.00 TB |
| Replication storage overhead | 7200.00 TB/day at factor 3 |
| Average ingress bandwidth | 222222.2 Mbps |
| Average egress bandwidth | 1111111.1 Mbps |
| Cache working set | 6000 GB |
| Database throughput | 83333 operations/sec average |
| Logical data shards | 40 initially |
| Application capacity | about 134 stateless instances at 5,000 combined RPS/instance |


## Calculation walkthrough

The calculations use exact scales in the estimate table. Keep the units consistent and round only at the end.

1. **DAU and per-user activity**: start with **150M DAU**. The estimate assumes about **40 read actions/user/day** and **8 write actions/user/day**.
   - Reads/day = 150M × 40 = **6000M**.
   - Writes/day = 150M × 8 = **1200M**.

2. **Average QPS**: divide daily actions by 86,400 seconds/day.
   - Read QPS = 6000M ÷ 86,400 ≈ **69444 reads/sec**.
   - Write QPS = 1200M ÷ 86,400 ≈ **13889 writes/sec**.

3. **Peak QPS**: multiply the combined average by the chosen peak multiplier.
   - Combined average = 69444 + 13889 = **83333 RPS**.
   - Peak = (69444 + 13889) × 8 ≈ **666667 RPS**.

4. **Record and storage size**: use the average durable record size of **2000 KB**.
   - Daily = 1200M records/day × 2000 KB = **2400.00 TB**.
   - Yearly = 2400.00 TB × 365 = **876000.00 TB**.
   - Five-year = 876000.00 TB × 5 = **4380000.00 TB**.

5. **Replication overhead**: multiply logical daily storage by the replica factor shown in the table.
   - Replication = **7200.00 TB/day at factor 3** for the stated replication factor.

6. **Ingress bandwidth**: convert average write QPS × write payload × 8 bits/byte.
   - Calculation: **2000.0 KB/write × 13889 writes/sec × 8 bits/byte ÷ 1M** = **222222.2 Mbps**. Use peak write QPS with a safety factor for burst capacity.

7. **Egress bandwidth**: convert average read QPS × read payload × 8 bits/byte.
   - Calculation: **2000.0 KB/read × 69444 reads/sec × 8 bits/byte ÷ 1M** = **1111111.1 Mbps**. For object/CDN-heavy systems, add the CDN-origin and large-file transfer separately.

8. **Cache memory**: retain a hot working set of approximately 0.5% of the high-volume daily payload, adjusted for hit rate, object metadata, and replica overhead.
   - Starting target: **6000 GB**. Then validate it against the 95% cache-hit design target and the actual hot-key distribution.

9. **Database throughput**: add average reads and writes.
   - **83333 operations/sec average**. Plan for the peak-to-average ratio and reserve capacity for retries, reconciliation, replicas, and maintenance.

10. **Shards and application instances**:
   - Logical shards: **40 initially**. For a detailed capacity check, use 2 TB per shard and also verify IOPS, CPU, memory, and throughput.
   - Application instances: **about 134 stateless instances at 5,000 combined RPS/instance**. This assumes roughly 5,000 combined RPS per stateless instance and should be load-tested.

### Practice rule

For an interview, show the assumptions, one formula per line, and the final rounded number. The strongest answer also states which multiplier is sensitive: **read/write ratio, peak multiplier, replica factor, cache hit ratio, or average payload size**.

**Formula checks:** reads/day = DAU × reads/user; write QPS = writes/day ÷ 86,400; peak = (read QPS + write QPS) × peak multiplier; storage = writes/day × record size; cache ≈ 0.5% of hot daily payload. Add throughput, IOPS, and five-year growth to the shard count.

## 4. API design

An API is the public conversation between **a customer or merchant starting a payment** and the system. It should use resource-oriented URLs, stable IDs, explicit HTTP status codes, and a consistent error format. Create operations return a resource ID and current state; read operations support filtering and cursor pagination so they do not become expensive offset scans. The main endpoints for this design are:

- `POST /v1/payments`
- `POST /v1/payments/{id}/captures`
- `POST /v1/payments/{id}/refunds`


All mutations accept `Idempotency-Key`, return a stable resource ID, and expose an operation state. Collections use cursor pagination and return `trace_id`, rate-limit headers, and machine-readable errors.

## 5. Database schema design

Below is a **sample PostgreSQL schema** for the core durable data. It is intentionally small enough to learn from; production deployments would add tenant-specific partitioning, migrations, retention rules, and operational indexes. The database is the source of truth: Redis or another cache can be rebuilt from it.

```sql
CREATE TABLE payments (
  payment_id UUID PRIMARY KEY,
  merchant_id UUID NOT NULL,
  amount_minor BIGINT NOT NULL CHECK (amount_minor > 0),
  currency CHAR(3) NOT NULL,
  state TEXT NOT NULL,
  provider_ref TEXT,
  idempotency_key TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (merchant_id, idempotency_key)
);
CREATE TABLE ledger_entries (
  entry_id UUID PRIMARY KEY,
  payment_id UUID NOT NULL REFERENCES payments(payment_id),
  account_id UUID NOT NULL,
  direction TEXT NOT NULL CHECK (direction IN ('debit','credit')),
  amount_minor BIGINT NOT NULL CHECK (amount_minor > 0),
  currency CHAR(3) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE TABLE refunds (
  refund_id UUID PRIMARY KEY,
  payment_id UUID NOT NULL REFERENCES payments(payment_id),
  amount_minor BIGINT NOT NULL CHECK (amount_minor > 0),
  state TEXT NOT NULL,
  idempotency_key TEXT NOT NULL,
  UNIQUE (payment_id, idempotency_key)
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



![Payment System - high-level architecture flow](diagrams/10-payment-system.svg)

### Step-by-step data flow

**Timing guide:** These are illustrative steady-state service-time ranges, broadly p95 targets, not guarantees. They exclude client internet latency unless noted. Steps marked async/queue/provider are not added to the synchronous response time; their end-to-end completion can be much longer.


1. **Initiate.** The merchant or client sends a payment with an idempotency key. **Typical time:** 5–20 ms API ingress.
2. **Validate.** The API checks amount, currency, token, fraud/risk policy, and key scope. **Typical time:** 5–30 ms validation/risk checks; external fraud provider may add 20–200 ms.
3. **Ledger.** The payment service starts a database transaction and records pending state plus ledger intent. **Typical time:** 5–30 ms local payment and ledger transaction.
4. **Outbox.** The same transaction writes an outbox event before acknowledging the request. **Typical time:** 2–10 ms outbox insert included in transaction; broker relay often 5–50 ms async.
5. **Provider.** A worker relays the payment to the PSP/acquirer and records provider references. **Typical time:** 100–2000 ms PSP authorization call; timeout policy may be several seconds.
6. **Reconcile.** Callbacks, polling, and settlement files reconcile uncertain provider outcomes. **Typical time:** 1–60 min for callback/settlement reconciliation; asynchronous.
7. **Finalize.** A capture/refund state transition updates the ledger and emits domain events. **Typical time:** 5–30 ms final local state/ledger transaction after provider result.
8. **Report.** A daily reconciliation job detects differences and routes failures to review. **Typical time:** Minutes to hours for batch reconciliation; not part of payment API latency.

This separation matters: the request path protects correctness and returns a response quickly, while queues and workers absorb slow or retryable downstream work. A failure in a worker or provider should not silently lose or duplicate the original operation; the outbox, event log, idempotency record, or reconciliation job becomes the recovery path.

## Algorithms to explain in an interview

### 1. Idempotency-key state machine

A timeout does not tell a client whether a charge succeeded. An idempotency key lets the same request safely retrieve the first operation's result.

**Workflow:** (1) Scope key by merchant and operation and hash the request body. (2) Atomically create `IN_PROGRESS` if the key is new. (3) If it already exists, reject a different request hash or return/wait for the stored result. (4) Persist terminal response and provider reference before marking complete.

**Pros:** Prevents duplicate charges from client retries. **Cons:** Keys need retention, concurrency control, and careful handling of ambiguous provider outcomes. **Use when:** Any payment, refund, or capture endpoint can be retried.

### 2. Saga and reconciliation

A payment crosses systems that cannot share one database transaction. A saga coordinates local steps and compensating actions; reconciliation repairs unknown outcomes.

**Workflow:** (1) Record a durable payment state and outbox event. (2) Call the provider with a stable request ID. (3) On success/failure, transition state and append a ledger event; on timeout, mark outcome unknown rather than retrying blindly. (4) Query provider callbacks/settlement data and reconcile discrepancies.

**Pros:** Coordinates independent systems without distributed transactions. **Cons:** Temporary partial states and compensations are normal; reconciliation is operationally necessary. **Use when:** A workflow spans the payment database, PSP, and ledger.

## AWS service mapping and illustrative monthly cost

The AWS services below are implementation options for the design, not requirements; equivalent services or self-managed components may be preferable. Keep the same correctness boundaries: a cache is not the source of truth, and durable writes/events must complete before acknowledging operations.

| Layer | AWS option | How it fits |
|---|---|---|
| Entry/security | API Gateway or ALB + AWS WAF + Shield | Secure public payment endpoints and absorb abuse. |
| Payment services | ECS Fargate in private subnets | Orchestration, ledger, PSP adapters, and reconciliation workers. |
| Ledger database | Aurora PostgreSQL Multi-AZ | Transactional payment and double-entry ledger records. |
| Async/outbox | Amazon SQS or MSK | Durable provider calls, callbacks, and reconciliation tasks. |
| Secrets/keys | AWS KMS + Secrets Manager | Encryption keys and PSP credentials; never cache secrets. |
| Audit/ops | CloudTrail + CloudWatch | Administrative audit, alarms, traces, and operational dashboards. |

**Illustrative MVP estimate:** **$400–$2,500/month** for a small, low-volume, single-region pilot (roughly two AZs where applicable, on-demand resources running 730 hours/month, and about 1–10 million lightweight API requests/month). This is a planning range, not a quote, and is separate from the large-scale DAU/QPS estimates above. **Excluded or especially variable:** Excludes payment-network/PSP fees, PCI audit costs, transaction volume, and fraud-provider charges. Prices vary by region, date, service tier, retention, requests, data transfer, and commitment discounts. Recalculate with the [AWS Pricing Calculator](https://calculator.aws/) using expected request count, storage, retention, and outbound GB before deployment.

## 7. Caching strategy

Caching is a copy of frequently used data placed closer to the request. It makes payments and ledger entries faster, but it can never become the hidden source of truth. A cache entry needs a key, a TTL, a tenant or regional scope, and a way to invalidate or replace it after a mutation. The core strategy is:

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
| `merchant-config:{merchant_id}` | JSON: provider routing, enabled methods, risk policy version | 30–120 sec | Invalidate on merchant configuration change; never include secret keys. |
| `payment-status:{payment_id}` | JSON: state, currency, amount_minor, updated_at | 2–10 sec | Invalidate on every state transition; read source of truth for financial decisions. |
| `idem:{merchant_id}:{key}` | JSON: operation hash, state, response reference | 24–72 hours | Use durable idempotency table as authority; cached response is only acceleration. |

Use cache-aside for reads: check Redis, load from the database on a miss, then populate Redis. On writes, commit the source-of-truth change first and invalidate or version the cache afterward. A cache outage should cause a controlled database fallback or a documented degraded response, never a false success.

## 8. Database indexing and sharding

An index helps the database find rows without scanning every row. Sharding divides rows across multiple machines by a stable partition key. For payments and ledger entries, the chosen key should place the same logical workload together and avoid a single “hot” tenant or identifier that sends all traffic to one shard. The practical rules are:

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

Horizontal scaling means adding more machines; vertical scaling means making one machine larger. Stateless APIs and workers are usually horizontal because capacity can be added or removed freely. Databases, brokers, and consensus nodes require measured vertical or partitioned scaling because they own data. This design scales payments and ledger entries as follows:

- Horizontally scale stateless APIs, gateways, stream workers, caches, brokers, and replicas.
- Vertically scale only identified leader/store bottlenecks using measured CPU, memory, IOPS, and network.
- Preprovision for launch peaks, not only average CPU. Retain 30–50% incident capacity.
- Partition or shard before a host becomes the availability and throughput ceiling.

## 11. Concurrency and consistency

Concurrency means multiple clients may read or change the same state at the same time. Consistency defines whether every reader sees the latest committed result. Payment System should use strong consistency only for the operation whose correctness would be broken by a stale decision, while allowing lower latency views and analytics to lag. The concurrency model is:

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

Idempotency means repeating the same mutation has the same business outcome as doing it once. It is essential because timeouts mean a client does not know whether its first request succeeded. A Customer Or Merchant Starting A Payment sends an idempotency key, and the system stores whether the operation is in progress or finished before executing side effects. The rules are:

- Scope idempotency keys by tenant, operation, and resource; retain them beyond the retry window.
- Record in-progress state before side effects. Concurrent retries wait or receive in-flight status.
- Replay only terminal responses and preserve original status, headers, and body.
- Consumer events carry immutable IDs and outbox/send keys prevent duplicate external effects.

## 14. Monitoring and observability

Monitoring answers what is happening now, while observability helps explain why it happened. Metrics show traffic and saturation, logs record event details, and distributed traces connect one request across every service. For payments and ledger entries, operators need both system health and business health. The practical setup is:

- RED metrics: request rate, error rate, and duration; add saturation, queue lag, retries, cache, and replica lag.
- Propagate trace, span, region, tenant tier, and resource IDs across calls and event headers.
- Dashboards cover SLO burn, freshness, backlog, reconciliation discrepancy, and business success.
- Alert on actionable symptoms, include runbooks, and deduplicate before paging.

## 15. Security considerations

Security is part of every request path, not a separate final step. A user or service must prove identity, receive only the permissions required for this resource, and keep sensitive data unreadable if storage or network links are compromised. Payment System should apply these controls:

- Authenticate every service and user, authorize at tenant/resource scope, encrypt in transit and at rest, rotate secrets, and retain security audits
- Least-privilege IAM/workload identity, network segmentation, short-lived credentials, and mTLS.
- TLS in transit and encryption at rest; separate keys for regions or enterprise tenants when needed.
- DDoS, abuse, privacy, retention, secret rotation, and audit access reviews are part of operations.
- Security events are retained immutably and access controlled.

## 16. Bottlenecks and trade-offs

Every design chooses among latency, cost, availability, consistency, and operational complexity. A solution that scales payments and ledger entries will have one or more known pressure points, and the answer is to measure them before adding complexity. The main trade-offs are:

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
