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

## 3. Detailed System Design Solutions

The 30 detailed solutions use illustrative FAANG-style scale assumptions and cover the estimation and architecture checklist. [Browse the solution directory](questions/).

| # | Solution |
|---:|---|
| 1 | [TinyURL / URL Shortener](questions/01-tinyurl-url-shortener.md) |
| 2 | [Distributed Rate Limiter](questions/02-distributed-rate-limiter.md) |
| 3 | [Notification System](questions/03-notification-system.md) |
| 4 | [Distributed Cache](questions/04-distributed-cache.md) |
| 5 | [Unique ID Generator](questions/05-unique-id-generator.md) |
| 6 | [WhatsApp / Chat System](questions/06-whatsapp-chat.md) |
| 7 | [YouTube](questions/07-youtube.md) |
| 8 | [Instagram / News Feed](questions/08-instagram-news-feed.md) |
| 9 | [Uber / Ride Matching](questions/09-uber-ride-matching.md) |
| 10 | [Payment System](questions/10-payment-system.md) |
| 11 | [Ticketmaster](questions/11-ticketmaster.md) |
| 12 | [Dropbox / Google Drive](questions/12-dropbox-google-drive.md) |
| 13 | [Search Autocomplete](questions/13-search-autocomplete.md) |
| 14 | [Web Crawler](questions/14-web-crawler.md) |
| 15 | [Distributed Message Queue](questions/15-distributed-message-queue.md) |
| 16 | [Order Management System](questions/16-order-management.md) |
| 17 | [Inventory Management System](questions/17-inventory-management.md) |
| 18 | [API Gateway](questions/18-api-gateway.md) |
| 19 | [Idempotency Service](questions/19-idempotency-service.md) |
| 20 | [Job Scheduling System](questions/20-job-scheduling.md) |
| 21 | [Audit Logging System](questions/21-audit-logging.md) |
| 22 | [Distributed Logging System](questions/22-distributed-logging.md) |
| 23 | [Metrics & Monitoring System](questions/23-metrics-monitoring.md) |
| 24 | [File Upload Service](questions/24-file-upload.md) |
| 25 | [Multi-Tenant SaaS Application](questions/25-multi-tenant-saas.md) |
| 26 | [Authentication System](questions/26-authentication.md) |
| 27 | [Workflow Engine](questions/27-workflow-engine.md) |
| 28 | [Event-Driven Microservices System](questions/28-event-driven-microservices.md) |
| 29 | [Distributed Locking Service](questions/29-distributed-locking.md) |
| 30 | [Real-Time Analytics Pipeline](questions/30-real-time-analytics.md) |

---

### Bonus: 10 AI System Design Solutions

Recently reported AI-era questions, in the same format. [Browse the AI-System-Design folder](AI-System-Design/).

| # | Solution |
|---:|---|
| A1 | [ChatGPT / LLM Chat Service](AI-System-Design/01-chatgpt-llm-chat-service.md) |
| A2 | [LLM Inference Serving Platform](AI-System-Design/02-llm-inference-serving-platform.md) |
| A3 | [Enterprise RAG System](AI-System-Design/03-enterprise-rag-system.md) |
| A4 | [AI Agent Platform](AI-System-Design/04-ai-agent-platform.md) |
| A5 | [AI Coding Assistant (Copilot-style)](AI-System-Design/05-ai-coding-assistant.md) |
| A6 | [AI Customer Support Assistant](AI-System-Design/06-ai-customer-support-assistant.md) |
| A7 | [Short-Video Recommendation System](AI-System-Design/07-short-video-recommendation-system.md) |
| A8 | [Semantic Search / Vector Database](AI-System-Design/08-semantic-search-vector-database.md) |
| A9 | [Distributed LLM Training Platform](AI-System-Design/09-llm-training-platform.md) |
| A10 | [LLM Gateway (Multi-Provider)](AI-System-Design/10-llm-gateway.md) |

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
