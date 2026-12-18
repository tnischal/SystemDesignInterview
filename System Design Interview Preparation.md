# System Design Interview Preparation

## 1. Common System Design Questions

| # | System Design Question | Key Concepts | Difficulty |
|---|---|---|---|
| 1 | Design TinyURL / URL Shortener | Base62, ID generation, caching, sharding | Easy |
| 2 | Design Distributed Rate Limiter | Redis, token bucket, concurrency | Medium |
| 3 | Design Notification System | Kafka, SQS, retries, DLQ | Medium |
| 4 | Design Distributed Cache | Redis, eviction, consistent hashing | Medium |
| 5 | Design Unique ID Generator | Snowflake, timestamps, worker IDs | Medium |
| 6 | Design WhatsApp / Chat System | WebSocket, message ordering, delivery | Hard |
| 7 | Design YouTube | CDN, transcoding, object storage | Hard |
| 8 | Design Instagram / News Feed | Fan-out, caching, pagination | Hard |
| 9 | Design Uber / Ride Matching | Geospatial indexing, real-time location | Hard |
| 10 | Design Payment System | Idempotency, transactions, consistency | Hard |
| 11 | Design Ticketmaster | Concurrency, reservations, distributed locking | Hard |
| 12 | Design Dropbox / Google Drive | Chunking, synchronization, object storage | Hard |
| 13 | Design Search Autocomplete | Trie, indexing, ranking, caching | Medium |
| 14 | Design Web Crawler | Queues, deduplication, scheduling | Medium |
| 15 | Design Distributed Message Queue | Kafka, partitions, replication, offsets | Hard |

---

## 2. Enterprise Backend System Design Questions

| # | System Design Question | Key Concepts |
|---|---|---|
| 16 | Design an Order Management System | Order lifecycle, Kafka, transactions |
| 17 | Design an Inventory Management System | Stock consistency, reservations, locking |
| 18 | Design an API Gateway | Authentication, routing, rate limiting |
| 19 | Design an Idempotency Service | Redis, PostgreSQL, retries |
| 20 | Design a Job Scheduling System | Distributed workers, retries, leader election |
| 21 | Design an Audit Logging System | Kafka, immutable records, retention |
| 22 | Design a Distributed Logging System | Kafka, OpenSearch, indexing |
| 23 | Design a Metrics & Monitoring System | Prometheus, time-series databases |
| 24 | Design a File Upload Service | S3, multipart uploads, presigned URLs |
| 25 | Design a Multi-Tenant SaaS Application | Tenant isolation, database partitioning |
| 26 | Design an Authentication System | OAuth 2.0, OIDC, JWT, session management |
| 27 | Design a Workflow Engine | State machines, orchestration, retries |
| 28 | Design an Event-Driven Microservices System | Kafka, outbox, sagas, DLQ |
| 29 | Design a Distributed Locking Service | Redis, fencing tokens, failure handling |
| 30 | Design a Real-Time Analytics Pipeline | Kafka, stream processing, aggregation |

---

## 3. System Design Interview Checklist

For each system design problem, cover:

- [ ] Functional requirements
- [ ] Non-functional requirements
- [ ] Back-of-the-envelope estimation
- [ ] API design
- [ ] Database schema design
- [ ] High-level architecture
- [ ] Caching strategy
- [ ] Database indexing and sharding
- [ ] Load balancing
- [ ] Horizontal and vertical scaling
- [ ] Concurrency and consistency
- [ ] Failure handling and retries
- [ ] Idempotency
- [ ] Monitoring and observability
- [ ] Security considerations
- [ ] Bottlenecks and trade-offs

---

## 4. Back-of-the-Envelope Estimation Checklist

For every system, calculate:

- [ ] Daily active users (DAU)
- [ ] Read requests per day
- [ ] Write requests per day
- [ ] Average read QPS
- [ ] Average write QPS
- [ ] Peak QPS
- [ ] Average record size
- [ ] Daily storage growth
- [ ] Yearly storage growth
- [ ] Five-year storage requirement
- [ ] Replication storage overhead
- [ ] Ingress bandwidth
- [ ] Egress bandwidth
- [ ] Cache memory requirement
- [ ] Database throughput
- [ ] Number of shards
- [ ] Application server capacity

### Important Formulas

**Average QPS**

QPS = Total requests per day / 86,400

**Peak QPS**

Peak QPS = Average QPS × Peak multiplier

**Storage**

Storage = Number of records × Average record size

**Ingress Bandwidth**

Ingress = Incoming requests/sec × Request size × 8

**Egress Bandwidth**

Egress = Outgoing responses/sec × Response size × 8

**Concurrent Requests**

Concurrency = QPS × Average request duration (seconds)

**Cache Miss QPS**

Database QPS = Read QPS × (1 - Cache hit ratio)

**Number of Shards**

Shards = Total storage / Target storage per shard

Note: Shard count must also consider throughput, IOPS,
memory, replication
