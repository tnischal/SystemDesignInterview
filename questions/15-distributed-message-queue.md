# Distributed Message Queue

**Difficulty:** Hard

> **Scale note:** The numbers below are illustrative FAANG-style targets based on public-scale patterns, not confidential company measurements. Adjust them for the exact interview prompt.

## 1. Functional requirements

- Distributed Message Queue exposes a clear primary API and stable resource IDs.
- It supports the core happy path and must handle users, mutations, reads, and operational management.
- It emits events for audit, reconciliation, analytics, and downstream processing.
- It supports pagination, filtering, expiration, cancellation, and safe retries.

## 2. Non-functional requirements

- Target 99.99% read availability and 99.95% write availability across two or more regions.
- P95 read latency below 100 ms and P95 mutation latency below 300 ms, excluding user networks or third-party providers.
- No acknowledged mutation is silently lost; region loss is tolerated through replication and tested failover.
- Horizontal scalability, tenant isolation, privacy controls, and end-to-end observability are mandatory.

## 3. Back-of-the-envelope estimation

| Metric | Estimate |
|---|---:|
| DAU | 500M |
| Read requests/day | 250000M |
| Write requests/day | 250000M |
| Average read QPS | 2893519 |
| Average write QPS | 2893519 |
| Peak combined QPS | 46296296 (about 8x average) |
| Average record size | 4000 KB |
| Daily storage growth | 1000000.00 TB |
| Yearly storage growth | 365000000.00 TB |
| Five-year storage requirement | 1825000000.00 TB |
| Replication storage overhead | 3000000.00 TB/day at factor 3 |
| Average ingress bandwidth | 92592592.6 Mbps |
| Average egress bandwidth | 92592592.6 Mbps |
| Cache working set | 500000 GB |
| Database throughput | 5787037 operations/sec average |
| Logical data shards | 96 initially |
| Application capacity | about 9260 stateless instances at 5,000 combined RPS/instance |


## Calculation walkthrough

The calculations use exact scales in the estimate table. Keep the units consistent and round only at the end.

1. **DAU and per-user activity**: start with **500M DAU**. The estimate assumes about **500 read actions/user/day** and **500 write actions/user/day**.
   - Reads/day = 500M × 500 = **250000M**.
   - Writes/day = 500M × 500 = **250000M**.

2. **Average QPS**: divide daily actions by 86,400 seconds/day.
   - Read QPS = 250000M ÷ 86,400 ≈ **2893519 reads/sec**.
   - Write QPS = 250000M ÷ 86,400 ≈ **2893519 writes/sec**.

3. **Peak QPS**: multiply the combined average by the chosen peak multiplier.
   - Combined average = 2893519 + 2893519 = **5787038 RPS**.
   - Peak = (2893519 + 2893519) × 8 ≈ **46296296 RPS**.

4. **Record and storage size**: use the average durable record size of **4000 KB**.
   - Daily = 250000M records/day × 4000 KB = **1000000.00 TB**.
   - Yearly = 1000000.00 TB × 365 = **365000000.00 TB**.
   - Five-year = 365000000.00 TB × 5 = **1825000000.00 TB**.

5. **Replication overhead**: multiply logical daily storage by the replica factor shown in the table.
   - Replication = **3000000.00 TB/day at factor 3** for the stated replication factor.

6. **Ingress bandwidth**: convert average write QPS × write payload × 8 bits/byte.
   - Calculation: **4000.0 KB/write × 2893519 writes/sec × 8 bits/byte ÷ 1M** = **92592592.6 Mbps**. Use peak write QPS with a safety factor for burst capacity.

7. **Egress bandwidth**: convert average read QPS × read payload × 8 bits/byte.
   - Calculation: **4000.0 KB/read × 2893519 reads/sec × 8 bits/byte ÷ 1M** = **92592592.6 Mbps"**. For object/CDN-heavy systems, add the CDN-origin and large-file transfer separately.

8. **Cache memory**: retain a hot working set of approximately 0.5% of the high-volume daily payload, adjusted for hit rate, object metadata, and replica overhead.
   - Starting target: **500000 GB**. Then validate it against the 95% cache-hit design target and the actual hot-key distribution.

9. **Database throughput**: add average reads and writes.
   - **5787037 operations/sec average**. Plan for the peak-to-average ratio and reserve capacity for retries, reconciliation, replicas, and maintenance.

10. **Shards and application instances**:
   - Logical shards: **96 initially**. For a detailed capacity check, use 2 TB per shard and also verify IOPS, CPU, memory, and throughput.
   - Application instances: **about 9260 stateless instances at 5,000 combined RPS/instance**. This assumes roughly 5,000 combined RPS per stateless instance and should be load-tested.

### Practice rule

For an interview, show the assumptions, one formula per line, and the final rounded number. The strongest answer also states which multiplier is sensitive: **read/write ratio, peak multiplier, replica factor, cache hit ratio, or average payload size**.

**Formula checks:** reads/day = DAU × reads/user; write QPS = writes/day ÷ 86,400; peak = (read QPS + write QPS) × peak multiplier; storage = writes/day × record size; cache ≈ 0.5% of hot daily payload. Add throughput, IOPS, and five-year growth to the shard count.

## 4. API design

- `POST /v1/topics/{topic}/messages`
- `POST /v1/topics/{topic}/subscribe`
- `GET /v1/partitions/{topic}/{partition}?offset=...`


All mutations accept `Idempotency-Key`, return a stable resource ID, and expose an operation state. Collections use cursor pagination and return `trace_id`, rate-limit headers, and machine-readable errors.

## 5. Database schema design

- `topics(...)`
- `partitions(...)`
- `consumer_offsets(...)`
- `producer_keys(...)`


Use UTC timestamps, monotonic versions, soft deletes for sensitive resources, append-only event tables, and outbox records. Sensitive values are encrypted or tokenized.

## 6. High-level architecture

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

## 7. Caching strategy

- Cache hot resources and configuration in a regional Redis/edge layer; use TTL, schema/version keys, request coalescing, and stale-while-revalidate where reads tolerate it
- Target cache hit ratio: **95%**.
- Cache keys include tenant, region, resource, and schema version.
- Use stale-while-revalidate for tolerant reads and request coalescing for cold misses.
- Cache TTL and invalidation tokens prevent old-region/config values from surviving a failover.
- Never cache secrets or authoritative mutable financial, inventory, or identity state.

## 8. Database indexing and sharding

- Partition by the dominant stable key, add composite indexes for API query shapes and keyset pagination, and keep hot range/key lookups out of cross-shard joins
- Use composite indexes that match complete query predicates and keyset pagination.
- Replica lag is bounded for reads; critical reads use primary or require confirmed lag.
- Avoid cross-shard joins in request paths; use denormalized views or stream-built materialized reads.
- Automate split/merge and rebalance while preserving stable partition keys.

## 9. Load balancing

- DNS/edge routes traffic to the nearest healthy region; L7 routes services and retries safely.
- L4 spreads connections across zones; health checks remove non-serving instances.
- Weighted canary rollouts, zone-independent capacity, and automatic rollback are mandatory.
- Autoscale APIs and workers on p95 latency and queue depth, plus hard CPU/concurrency limits.

## 10. Horizontal and vertical scaling

- Horizontally scale stateless APIs, gateways, stream workers, caches, brokers, and replicas.
- Vertically scale only identified leader/store bottlenecks using measured CPU, memory, IOPS, and network.
- Preprovision for launch peaks, not only average CPU. Retain 30–50% incident capacity.
- Partition or shard before a host becomes the availability and throughput ceiling.

## 11. Concurrency and consistency

- Strong consistency protects mutations and resource invariants; fan-out, analytics, and provider outcomes remain asynchronous and reconciled
- Mutations use compare-and-set or conditional writes with monotonically increasing versions.
- Stable resource and event IDs make retries replay-safe.
- Cross-region operations define an explicit consistency mode and read-after-write boundary.
- Quorum or transaction boundaries protect invariants; analytics and fan-out remain asynchronous.

## 12. Failure handling and retries

- Retry transient failures with exponential backoff and full jitter, fence stale workers/leaders, send poison messages to a DLQ, and replay from durable state
- Retry only transient failures with exponential backoff, full jitter, and bounded attempts.
- Circuit breakers and bulkheads isolate provider/dependency failures; queues use DLQ and replay.
- Durable writes come before acknowledgments. A multi-region failover runbook fences old leaders.
- Run chaos tests for broker loss, database promotion, cache loss, and partial provider failure.

## 13. Idempotency

- Scope idempotency keys by tenant, operation, and resource; retain them beyond the retry window.
- Record in-progress state before side effects. Concurrent retries wait or receive in-flight status.
- Replay only terminal responses and preserve original status, headers, and body.
- Consumer events carry immutable IDs and outbox/send keys prevent duplicate external effects.

## 14. Monitoring and observability

- RED metrics: request rate, error rate, and duration; add saturation, queue lag, retries, cache, and replica lag.
- Propagate trace, span, region, tenant tier, and resource IDs across calls and event headers.
- Dashboards cover SLO burn, freshness, backlog, reconciliation discrepancy, and business success.
- Alert on actionable symptoms, include runbooks, and deduplicate before paging.

## 15. Security considerations

- Authenticate every service and user, authorize at tenant/resource scope, encrypt in transit and at rest, rotate secrets, and retain security audits
- Least-privilege IAM/workload identity, network segmentation, short-lived credentials, and mTLS.
- TLS in transit and encryption at rest; separate keys for regions or enterprise tenants when needed.
- DDoS, abuse, privacy, retention, secret rotation, and audit access reviews are part of operations.
- Security events are retained immutably and access controlled.

## 16. Bottlenecks and trade-offs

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
