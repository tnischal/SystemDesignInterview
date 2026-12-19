# Design an LLM Inference Serving Platform

**Difficulty:** Hard

**Reported in interviews at:** Google ("design a system for an LLM responding to user queries"), Anthropic (reviewing an inference batching design), OpenAI and AI-infrastructure roles; LLM serving prompts now appear in general software engineer loops, not only ML roles.

> **Scale note:** The numbers below are illustrative targets based on public hardware specs and common serving patterns, not confidential measurements. Hardware and model assumptions are stated so you can redo the math for the exact prompt.

## 1. Functional requirements

- Product teams call a model by name and receive generated text, either **streamed** or as a complete response.
- Support several models and versions at once (chat, code, embedding, small and large), with per-tenant routing.
- Priority classes: **interactive** (chat), **standard** API, and **batch** (offline, cheap, can wait hours).
- Per-tenant quotas in requests and in **tokens per minute**; clear 429 responses with retry hints.
- Deploy a new model version with canary, shadow traffic and fast rollback.
- Report usage per tenant for billing and chargeback.

## 2. Non-functional requirements

- **Latency:** interactive TTFT p95 under 500 ms for 1-2k token prompts; time per output token (TPOT) p95 under 50 ms.
- **Throughput and cost:** maximize tokens per GPU-second at the latency SLO ("goodput"). GPUs are the cost.
- **Availability:** survive node, rack and zone loss; no single replica holds unrecoverable state.
- **Isolation:** one noisy tenant cannot starve others.
- **Elasticity:** GPU nodes take minutes to become ready (weights are tens of GB), so scaling must be predictive plus reactive.

## 3. Back-of-the-envelope estimation

Assume a dense 70B-parameter model in FP8 served on replicas of 2 x 80 GB GPUs (tensor parallel 2), grouped-query attention with 80 layers, 8 KV heads, head dimension 128.

| Metric | Estimate |
|---|---:|
| Average / peak request rate | 2,000 / 5,000 req/s |
| Prompt / output tokens per request | 1,500 / 300 |
| KV cache per token (FP16) | 2 x 80 x 8 x 128 x 2 B = 320 KB |
| KV cache for a 4,000-token sequence | 1.31 GB |
| Memory per replica | 160 GB x 0.9 = 144 GB usable |
| Weights (70B at FP8) + runtime overhead | 70 GB + 10 GB |
| KV budget per replica | about 64 GB, so about 48 concurrent 4k sequences |
| Decode speed per sequence (realistic) | about 30 tokens/s |
| Decode throughput per replica | about 1,440 tokens/s (about 720 per GPU) |
| Output tokens/s average / peak | 600k / 1.5M |
| Decode replicas average / peak | 417 / 1,042 (833 / 2,083 GPUs) |
| Prefill speed (140 GFLOP/token, FP8, about 40% MFU) | about 5,600 tokens/s per GPU |
| New prefill tokens/s (50% prefix hit) | 1.5M average, 3.75M peak |
| Prefill replicas average / peak | about 135 / 335 (270 / 670 GPUs) |
| Fleet at peak with 15% headroom | about 3,200 GPUs |

## Calculation walkthrough

1. **KV cache per token:** 2 (K and V) x 80 layers x 8 KV heads x 128 dims x 2 bytes = 327,680 B, about 320 KB. Grouped-query attention is why this is not 8x larger.
2. **Concurrency per replica:** 144 GB usable - 80 GB weights and overhead = 64 GB; 64 / 1.31 GB = about 48 sequences. **Memory, not compute, limits decode batch size.**
3. **Decode step time (roofline):** every step reads all weights plus every active sequence's KV: 70 GB / 6.7 TB/s (2 GPUs) = about 10 ms, plus 63 GB KV / 6.7 TB/s = about 9 ms, so about 20 ms per step. That is about 50 tokens/s per sequence in theory; use 30 in practice.
4. **Throughput:** 48 sequences x 30 tokens/s = 1,440 tokens/s per replica.
5. **Fleet:** 1.5M peak tokens/s / 1,440 = 1,042 replicas = 2,083 GPUs for decode; add prefill replicas and headroom.
6. **Why MoE and FP8 KV matter:** halving KV precision doubles concurrency; MoE models read only active experts per token, so per-GPU throughput can be several times higher than this dense example.

**Sensitive multipliers:** average context length, KV precision, prefix-hit ratio, model architecture.

## 4. API design

- `POST /v1/chat/completions` with `{model, messages, max_tokens, stream, temperature}`; headers `X-Tenant`, `X-Priority: interactive|standard|batch`, `Idempotency-Key`.
- `POST /v1/batches` (JSONL input in S3) returns a batch ID; `GET /v1/batches/{id}` for status and result location.
- `GET /v1/models` lists model names, context limits and prices.
- Internal gRPC `Generate(stream)` between gateway and replicas, with deadline and cancellation propagation.
- Admin: `POST /v1/deployments` (model, version, replicas, hardware), `POST /v1/deployments/{id}/promote`, `.../rollback`.

Responses include `usage{input_tokens, output_tokens, cached_tokens}` and rate-limit headers (remaining requests and tokens).

## 5. Database schema design

Serving state lives in memory and in the scheduler; the database holds configuration and accounting.

```sql
CREATE TABLE models (
  model_id TEXT PRIMARY KEY,
  family TEXT NOT NULL, params_b NUMERIC, context_limit INT NOT NULL
);
CREATE TABLE deployments (
  deployment_id UUID PRIMARY KEY,
  model_id TEXT NOT NULL REFERENCES models(model_id),
  version TEXT NOT NULL,
  weights_uri TEXT NOT NULL,         -- s3://models/llama-70b/fp8/v12
  hardware TEXT NOT NULL,            -- p5.48xlarge, g6e.12xlarge, inf2...
  tp_degree INT NOT NULL,
  min_replicas INT, max_replicas INT,
  traffic_weight INT NOT NULL DEFAULT 100,   -- canary weights
  state TEXT NOT NULL                -- canary, live, draining, retired
);
CREATE TABLE tenant_quotas (
  tenant_id UUID NOT NULL, model_id TEXT NOT NULL,
  rpm INT NOT NULL, tpm INT NOT NULL, priority_class TEXT NOT NULL,
  PRIMARY KEY (tenant_id, model_id)
);
CREATE TABLE usage_hourly (
  tenant_id UUID NOT NULL, model_id TEXT NOT NULL, hour TIMESTAMPTZ NOT NULL,
  requests BIGINT, input_tokens BIGINT, output_tokens BIGINT, cached_tokens BIGINT,
  PRIMARY KEY (tenant_id, model_id, hour)
);
```

Per-request records (tokens, latency, replica) stream to Kafka and a columnar store, not to this database.

## 6. High-level architecture

```text
Clients -> Inference gateway (auth, quota, admission)
        -> Scheduler / router (queue + KV-cache aware)
        -> Prefill pool -> KV transfer -> Decode pool -> token stream back
Side systems: prefix cache tier, model registry, autoscaler, metrics, canary gate
```

![LLM inference serving platform architecture](diagrams/02-llm-inference-serving-platform.svg)

### Step-by-step data flow

1. **Request.** A product service calls the gateway with model, priority and a token limit. **Typical time:** 1-5 ms.
2. **Admit.** The gateway authenticates, checks the tenant's requests-per-minute and tokens-per-minute buckets, and applies admission control: interactive traffic enters the fast queue, batch traffic is parked. **Typical time:** 1-3 ms.
3. **Cache lookup.** The scheduler hashes the prompt in blocks and asks the prefix cache tier which blocks already exist (GPU, CPU RAM or NVMe). **Typical time:** 1-2 ms.
4. **Place prefill.** It picks a prefill replica with a short queue (preferring one that holds the prefix) and sends only the uncached tokens. **Typical time:** about 1 ms.
5. **Prefill.** The replica computes KV blocks for the new tokens, using **chunked prefill** so a long prompt does not stall other requests. **Typical time:** 50-300 ms for 1-2k tokens.
6. **Transfer.** KV blocks move over RDMA or NVLink to a decode replica chosen for free KV memory (disaggregated serving). **Typical time:** 5-30 ms.
7. **Decode and stream.** The decode replica runs continuous batching and streams tokens through the gateway to the caller. **Typical time:** 20-40 ms per token.
8. **Measure.** Every request emits TTFT, TPOT, queue time, token counts and cache hits to the metrics pipeline.
9. **Decide.** The autoscaler consumes queue time, KV utilization and tokens per second (not CPU).
10. **Scale.** It adds or drains decode and prefill replicas, pulling weights from the model registry into a pre-warmed GPU pool.

## Algorithms to explain in an interview

### 1. Continuous batching and chunked prefill

At each iteration the scheduler builds a batch that mixes decode tokens (one per running sequence) with a bounded chunk of prefill tokens. Chunking keeps decode latency steady while new prompts are absorbed.

**Workflow:** (1) Fix a per-iteration token budget. (2) Fill it with all running decodes first. (3) Add prefill chunks from waiting requests until the budget is full. (4) Free finished sequences immediately. **Pros:** high utilization and predictable TPOT. **Cons:** a larger chunk lowers TTFT but raises TPOT for everyone. **Use when:** mixed long and short prompts on shared replicas.

### 2. PagedAttention and prefix sharing

KV memory is split into fixed blocks with a block table per sequence. Sequences that share a prefix point at the same blocks (copy-on-write). This removes fragmentation (naive allocation wastes 60-80% of KV memory) and makes prefix caching almost free.

### 3. Prefill/decode disaggregation

Prefill is compute-bound and decode is memory-bandwidth-bound. Running them on separate pools lets each be sized and tuned independently and removes prefill interference from decode latency, at the cost of moving KV blocks between nodes. **Use when:** long prompts and strict TPOT SLOs.

### 4. Speculative decoding and quantization

A small draft model proposes several tokens; the large model verifies them in one pass and accepts the matching prefix, giving 1.5-3x faster decoding with identical output. Quantization (FP8 weights, FP8 or INT8 KV) increases both batch size and speed with a small quality cost that must be measured.

### 5. Weighted fair queuing with token-based quotas

Charge tenants by **tokens**, not requests, because one request can cost 100x another. Use token buckets per tenant and priority queues so batch work only uses idle capacity and can be preempted.

## AI-specific deep dive

- **Goodput, not utilization:** a GPU at 95% utilization that violates TTFT SLOs is failing. Track the share of requests meeting both TTFT and TPOT targets.
- **Model rollout:** shadow traffic compares outputs and latency before users see them; canary at 1%, 5%, 25%; automatic rollback on error, latency or quality regression.
- **Quality vs speed knobs:** quantization level, speculative decoding, max batch size and context limits; each needs an eval run, because throughput gains can hide quality loss.
- **Cost accounting:** attribute GPU-seconds to tenants via tokens processed; show cached-token discounts.
- **Warm start:** weights load from S3 or a node-local NVMe cache; keep a pool of GPU nodes with the base image and popular weights preloaded.

## AWS service mapping and illustrative monthly cost

| Layer | AWS option | How it fits |
|---|---|---|
| Gateway | ALB or NLB + ECS/EKS services (or API Gateway for control plane) | Authentication, quotas, admission control, streaming proxy. |
| Compute | EKS with GPU node groups (P5 H100, G6e L40S) or AWS Inferentia2 and Trainium | Replicas of the serving engine (vLLM, TensorRT-LLM, SGLang or Neuron). |
| Managed alternative | Amazon Bedrock or SageMaker real-time and asynchronous endpoints | Offload fleet management when custom scheduling is not needed. |
| Weights | S3 + FSx for Lustre or instance NVMe cache | Fast cold start; versioned artifacts. |
| Interconnect | EFA (Elastic Fabric Adapter) | Low-latency KV transfer and multi-node tensor parallelism. |
| Config and quotas | DynamoDB or Aurora PostgreSQL + ElastiCache Redis | Deployments, quotas, token buckets. |
| Metrics | CloudWatch + Amazon Managed Prometheus/Grafana, DCGM exporter | GPU, queue and latency signals. |

**Illustrative MVP estimate:** a small pilot with 2-4 GPU instances running continuously costs on the order of **$10,000-$60,000/month** depending on instance type and commitment; the control plane (gateway, Redis, database, monitoring) is a few hundred to a few thousand dollars. GPU price per hour varies widely by region, instance family and savings plan, so check the [AWS Pricing Calculator](https://calculator.aws/) and use Savings Plans or Capacity Blocks for steady load.

## 7. Caching strategy

- **Prefix (KV) cache** in tiers: GPU HBM (fastest), CPU RAM, then NVMe; evict by LRU on block granularity with reference counts.
- **Response cache** only for deterministic, non-personalized requests (temperature 0, same prompt and params); key includes model version.
- **Config cache** for quotas and routes with short TTLs.

| Cache key pattern | Value | TTL | Safety rule |
|---|---|---|---|
| `kv:{model_ver}:{block_hash}` | KV block (per layer tensors) | minutes to hours (LRU) | Include model version and tokenizer in the hash. |
| `resp:{model_ver}:{params_hash}:{prompt_hash}` | Response text | 1 hour | Never share across tenants unless the prompt is public. |
| `quota:{tenant}:{model}` | Token-bucket state | 1 minute | Atomic Redis Lua update. |

## 8. Database indexing and sharding

- Configuration tables are small; one regional database with read replicas is enough.
- Usage data is append-heavy: write events to Kafka, aggregate hourly into the usage table, keep raw events in S3 as Parquet partitioned by date and tenant.
- Shard the scheduler by model deployment, not by request, so each scheduler instance owns a replica set.

## 9. Load balancing

- Two levels: a standard L7 balancer in front of gateways, then the **scheduler** as a content-aware balancer.
- Score replicas by queue depth, free KV blocks and prefix match; use "power of two choices" to avoid herding.
- Keep sticky routing off for decode (the KV state already moved) but use prefix affinity for prefill.

## 10. Horizontal and vertical scaling

- Scale replicas horizontally; scale **up** (more GPUs per replica via tensor parallelism) only when the model does not fit or per-token latency must drop.
- Keep prefill and decode pools independent; scale decode on KV utilization and TPOT, prefill on queue time.
- Scale ahead of known daily peaks; use a warm pool because a cold GPU node takes minutes.

## 11. Concurrency and consistency

- Each replica owns its in-flight sequences; the scheduler tracks assignments in memory with periodic reconciliation.
- Deployment changes use versioned configs and compare-and-set so two operators cannot promote different versions.
- Usage counts are eventually consistent; quotas use atomic counters and accept small over-admission.

## 12. Failure handling and retries

- A replica crash loses its in-flight sequences: the scheduler retries the request on another replica (prompt is still known), with the client-visible stream restarting or resuming from the last token if the gateway buffered output.
- GPU faults (ECC errors, NCCL hangs) trigger cordon and drain via health checks.
- Backpressure: if queue time exceeds the SLO, reject batch work first, then shed lowest-priority tenants with 429 and `Retry-After`.
- Zone failure: capacity headroom per zone, with cross-zone spillover for stateless gateways.

## 13. Idempotency

- `Idempotency-Key` lets the gateway return the same completion or reattach to an in-flight generation when a client retries.
- Batch jobs are idempotent by `custom_id` per line so a restarted job skips finished lines.

## 14. Monitoring and observability

- TTFT, TPOT, queue time, goodput, tokens per second, KV-cache utilization, prefix hit ratio, preemption and eviction counts, per-tenant 429 rate.
- GPU health: utilization, memory, temperature, ECC and XID errors, NVLink and network errors.
- Trace each request across gateway, scheduler, prefill and decode with one ID.
- Alert on SLO burn and on a sudden drop in prefix hit ratio (often a bad deploy or hashing change).

## 15. Security considerations

- Tenant isolation: per-tenant quotas and separate queues; never mix cached KV or responses across tenants without an explicit shared-prefix policy.
- Weights are valuable IP: encrypt at rest, restrict IAM, use signed artifacts and image scanning.
- Network: private subnets, mTLS between gateway and replicas, no direct GPU node access.
- Prompts are sensitive: redact logs, short retention, access control on traces.

## 16. Bottlenecks and trade-offs

- **KV memory** limits batch size; FP8 KV, GQA/MQA models and paging all attack it.
- **Prefill vs decode interference:** chunked prefill is cheap, disaggregation is powerful but adds a network hop and complexity.
- **Latency vs throughput:** larger batches raise throughput and also per-token latency; set the batch limit from the SLO.
- **Utilization vs headroom:** running hot saves money and breaks tail latency; keep 15-25% headroom.
- **Build vs buy:** managed endpoints reduce operations; custom scheduling wins at large scale.

## 17. Interview discussion prompts

1. Why is decode memory-bandwidth-bound and prefill compute-bound? *(Decode reads all weights per generated token; prefill amortizes weights over many tokens.)*
2. How do you size KV cache memory? *(Per-token KV x context x concurrency; show the 320 KB figure.)*
3. A tenant sends 100k-token prompts. What breaks? *(KV memory, prefill stalls; add per-tenant context limits, chunked prefill and token-based quotas.)*
4. How do you add a model version without downtime? *(Warm replicas, shadow, canary weights, rollback.)*
5. How do you choose between more small replicas and fewer big ones? *(Tensor parallel only as needed; smaller replicas fail more gracefully and pack better.)*
