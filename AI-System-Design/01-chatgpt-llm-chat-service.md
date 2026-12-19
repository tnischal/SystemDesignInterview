# Design ChatGPT (LLM Chat Service)

**Difficulty:** Hard

**Reported in interviews at:** Google, OpenAI, Anthropic, Microsoft (candidate reports 2025-26). It is the most frequently reported AI system design prompt.

> **Scale note:** The numbers below are illustrative FAANG-style targets based on public-scale patterns, not confidential company measurements. GPU throughput figures depend heavily on model size, quantization and hardware: here we assume a large mixture-of-experts model (tens of billions of active parameters) in FP8 with big decode batches. A dense 70B model on 2-GPU replicas would be roughly 2-3x lower per GPU; the inference serving design works that case out. State your assumptions out loud and adjust them for the exact prompt.

## 1. Functional requirements

- A user can start a conversation, send a message, and see the answer **stream token by token**.
- A conversation keeps context across turns; users can list, rename, delete, regenerate and branch conversations.
- Users can stop generation mid-stream; the partial answer is saved.
- Optional features to ask about: file or image attachments, tools (search, code execution), memory across conversations, model selection, sharing a conversation link.
- Feedback (thumbs up or down) and abuse reports are recorded for quality and safety review.

## 2. Non-functional requirements

- **Latency:** time to first token (TTFT) p95 under 1 s; inter-token latency about 25-40 ms so text appears faster than people read.
- **Availability:** 99.9%+ for chat, with graceful degradation (smaller model, queueing) instead of hard failures.
- **Durability:** a message the user saw must not disappear; the stored history is the source of truth, never the cache.
- **Scale:** hundreds of thousands of concurrent open streams, bursty traffic (launch days, daily peaks).
- **Cost:** GPU time is the dominant cost, so batching, caching and routing decisions are part of the design, not an afterthought.
- **Safety:** input and output moderation, abuse and rate limiting, per-region data handling rules.

## 3. Back-of-the-envelope estimation

| Metric | Estimate |
|---|---:|
| DAU | 100M |
| Prompts/day | 1,000M (10 per user) |
| Average QPS | 11,574 |
| Peak QPS | about 34,700 (3x average) |
| Input tokens per prompt (full context) | 3,000, of which about 80% is a prefix-cache hit |
| New prefill tokens/day | 600B |
| Output tokens per answer | 400 |
| Output tokens/day | 400B |
| Average / peak output tokens per second | 4.63M / 13.9M |
| Decode GPUs (about 2,000 tok/s per GPU, batched) | about 2,300 average, 6,900 peak |
| Prefill GPUs (about 10,000 tok/s per GPU) | about 700 average, 2,080 peak |
| GPU fleet at peak with 20% headroom | about 10,800 |
| Open SSE streams (about 12 s per answer) | about 139k average, 417k peak |
| Gateway nodes (about 20k connections each) | about 21 at peak, plus N+2 |
| Stored text per turn (user + assistant) | about 3 KB |
| Storage growth | 3 TB/day, 1.1 PB/year, 5.5 PB over 5 years |
| Replication overhead (factor 3) | 9 TB/day |
| Conversation DB operations | about 23k writes/s and 6k reads/s average |
| Hot conversation cache (100M x 8 KB) | about 800 GB |
| Initial logical shards (2 TB each, 1 year) | about 550 |

## Calculation walkthrough

1. **Requests:** 100M DAU x 10 prompts = 1,000M/day. Divide by 86,400 to get 11,574 QPS; multiply by 3 for the peak.
2. **Tokens:** 1,000M x 400 output tokens = 400B/day, which is 4.63M tokens/s on average. Decode is memory-bandwidth bound, so GPU count is driven by tokens per second per GPU after batching.
3. **Prefix caching matters:** each prompt re-sends the whole history (3,000 tokens), but 80% is identical to the previous turn, so only 600 new tokens need prefill. Without prefix caching, prefill work is 5x larger.
4. **Concurrency:** by Little's law, open streams = QPS x duration = 11,574 x 12 s = about 139k. This (not QPS) sizes the gateway and connection memory.
5. **Storage:** store only text, 3 KB per turn. Tokens, KV cache and logs are not durable data.

**Sensitive multipliers:** tokens per GPU per second, prefix-cache hit ratio, average answer length, peak multiplier.

## 4. API design

- `POST /v1/conversations` returns `conversation_id`.
- `POST /v1/conversations/{id}/messages` with `{content, model, parent_message_id, client_message_id}` returns a `text/event-stream`: `message_start`, many `delta` events (each with a sequence number), `message_stop` (with finish reason and token usage).
- `POST /v1/conversations/{id}/messages/{mid}/stop` cancels generation and saves the partial answer.
- `GET /v1/conversations?cursor=` and `GET /v1/conversations/{id}/messages?cursor=` use cursor pagination.
- `PATCH /v1/conversations/{id}` (rename), `DELETE /v1/conversations/{id}`, `POST /v1/messages/{id}/feedback`.
- Reconnect with the `Last-Event-ID` header to resume a dropped stream.

Mutations accept `client_message_id` as the idempotency key. Errors use a stable machine-readable format with `retry_after` for 429 and 503.

## 5. Database schema design

Conversations are read by user and written by conversation, so partition on `conversation_id` and keep a secondary index for "my conversations".

```sql
CREATE TABLE conversations (
  conversation_id UUID PRIMARY KEY,
  user_id UUID NOT NULL,
  title TEXT,
  model TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  deleted_at TIMESTAMPTZ
);
CREATE INDEX conv_by_user ON conversations (user_id, updated_at DESC);

CREATE TABLE messages (
  conversation_id UUID NOT NULL,
  message_id UUID NOT NULL,
  parent_message_id UUID,            -- tree: supports regenerate and edit-and-branch
  role TEXT NOT NULL CHECK (role IN ('user','assistant','tool','system')),
  content JSONB NOT NULL,            -- text parts, attachment refs, tool calls
  status TEXT NOT NULL,              -- pending, streaming, complete, stopped, failed
  model TEXT,
  input_tokens INT, output_tokens INT,
  client_message_id TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (conversation_id, message_id),
  UNIQUE (conversation_id, client_message_id)
);

CREATE TABLE memory_facts (
  user_id UUID NOT NULL, fact_id UUID NOT NULL, fact TEXT NOT NULL,
  source_message_id UUID, created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, fact_id)
);
```

**Why a tree:** "regenerate" and "edit a previous message" create siblings under the same parent. The active branch is the path from the leaf to the root. Never store the KV cache or token streams durably.

## 6. High-level architecture

```text
Client -> CDN/WAF -> API gateway (auth, rate limit) -> Chat orchestrator (stateless)
                                                     |-> Conversation store + cache
                                                     |-> Safety classifiers
                                                     |-> Model router -> GPU inference pool
                                                     |-> Kafka (usage, feedback, moderation)
```

![ChatGPT-style chat service architecture](diagrams/01-chatgpt-llm-chat-service.svg)

### Step-by-step data flow

1. **Send.** The client POSTs the prompt with a `client_message_id` and keeps the response open as an SSE stream. **Typical time:** 20-60 ms network and TLS.
2. **Admit.** The gateway authenticates (JWT), applies per-user and per-tier rate limits, and routes to a nearby region; the stream stays pinned to one orchestrator node. **Typical time:** 2-10 ms.
3. **Load history.** The orchestrator reads recent messages from the cache or conversation store and writes the user message as `pending` (idempotent on `client_message_id`). **Typical time:** 3-15 ms.
4. **Input safety.** A fast classifier checks the prompt for policy violations and injection patterns, in parallel with step 3. **Typical time:** 5-30 ms.
5. **Build prompt and route.** The orchestrator assembles system prompt, memory facts, tools and as much history as fits the token budget (older turns summarized), then hashes the prefix and asks the router for a replica. **Typical time:** 2-10 ms.
6. **Inference.** The router prefers replicas that already hold this prefix in their KV cache and have short queues. The GPU pool prefills the new tokens and decodes with continuous batching. **Typical time:** 150-700 ms to first token; then 25-40 ms per token.
7. **Stream and moderate.** Tokens flow back to the orchestrator; an output classifier scans a sliding window and can stop the stream. **Typical time:** adds under 10 ms per chunk.
8. **Deliver.** Deltas are forwarded through the gateway as SSE events with sequence numbers; the last few seconds are buffered in Redis so a reconnect can resume.
9. **Persist.** On completion the assistant message and token usage are committed, then an event is published to Kafka (outbox pattern).
10. **Async work.** Consumers generate a title with a small model, extract memory facts, meter billing, sample for moderation and write to the eval data lake.

The request path only does what the user must wait for. Everything else is asynchronous, and a failure in any consumer never loses a message.

## Algorithms to explain in an interview

### 1. Continuous batching with a paged KV cache

Static batching waits for the slowest sequence in the batch. Continuous (in-flight) batching admits new requests and retires finished ones at every decode step, so the GPU stays full. PagedAttention stores the KV cache in fixed-size blocks, like virtual memory pages, which removes fragmentation and lets many sequences of different lengths share GPU memory.

**Workflow:** (1) New request joins the waiting queue. (2) The scheduler admits it when enough KV blocks are free. (3) Prefill processes the prompt (compute-bound). (4) Each decode step generates one token for every active sequence (memory-bandwidth bound). (5) Finished sequences free their blocks immediately. **Pros:** 2-4x higher throughput than static batching. **Cons:** scheduling complexity; long sequences can starve short ones without fairness rules. **Use when:** serving any autoregressive model at scale.

### 2. Prefix caching with affinity routing

Multi-turn chat repeats the same prefix every turn. If a replica still holds that prefix's KV blocks, prefill is nearly free.

**Workflow:** (1) Hash the prompt in fixed-size token blocks. (2) The router looks up which replicas hold the longest matching prefix. (3) It routes there unless that replica's queue is too long (then it accepts a cache miss). **Pros:** large cut in prefill compute and TTFT. **Cons:** can create hot replicas; needs a load-aware fallback. **Use when:** shared system prompts, long histories, RAG with repeated documents.

### 3. Context window management

History grows without bound but the context window does not. Keep the system prompt and recent turns verbatim, summarize older turns with a small model, and cap tool outputs. Track a token budget per request so a long conversation degrades gracefully instead of failing.

### 4. Resumable streaming

Give every delta a monotonically increasing sequence number and keep a short Redis log per active message. A client that reconnects sends `Last-Event-ID` and the server replays missing events, so a flaky mobile network does not duplicate or lose text.

## AI-specific deep dive

- **Metrics that matter:** TTFT (prefill plus queueing), TPOT (time per output token), goodput (requests that met their latency SLO), and cost per 1,000 tokens.
- **Quality:** offline golden sets and red-team sets before every model change, then shadow traffic and a canary, then online A/B on user feedback. LLM-as-judge scores are useful only if calibrated against human labels.
- **Safety layers:** input classifier, system-prompt hardening, output classifier with stream cut-off, and post-hoc sampling for review. Say that no single layer is enough.
- **Load shedding order:** free-tier queueing first, then a smaller model, then shorter max output, and only last reject requests.
- **Cost levers:** prefix caching, quantization (FP8 or INT4), speculative decoding, routing easy prompts to smaller models, and batching background jobs.

## AWS service mapping and illustrative monthly cost

The AWS services below are implementation options, not requirements. The correctness boundaries stay the same: the database is the source of truth and the cache can always be rebuilt.

| Layer | AWS option | How it fits |
|---|---|---|
| Edge | CloudFront + AWS WAF + Shield | TLS termination, bot and DDoS protection. |
| Gateway | ALB (supports SSE, long idle timeout) or API Gateway for non-streaming | Authenticated routing to orchestrators. |
| Orchestrator | ECS on Fargate or EKS | Stateless containers, autoscaled on connections and CPU. |
| Conversations | DynamoDB (partition on conversation_id, GSI on user_id) | Single-digit ms reads and writes, auto-scaling. |
| Cache and stream log | ElastiCache for Redis | Hot history, rate-limit counters, resumable stream buffer. |
| Events | Amazon MSK (Kafka) or Kinesis | Usage, feedback, moderation, billing. |
| Inference | EKS with GPU nodes (P5 or G6e), SageMaker endpoints, or Amazon Bedrock | Self-hosted open models or managed models. |
| Analytics | S3 + Athena or Redshift | Eval data lake. |

**Illustrative MVP estimate:** **$2,000-$10,000/month** for a single-region pilot **excluding model inference** (two AZs, small Redis and Kafka, a few Fargate tasks). **Inference cost scales with tokens and dominates the bill**; price it separately per million tokens or per GPU-hour. Prices vary by region and commitment, so recalculate with the [AWS Pricing Calculator](https://calculator.aws/).

## 7. Caching strategy

- Cache recent messages per conversation (cache-aside, write-through on new messages) so the hot path avoids the database.
- Cache user entitlements, rate-limit state and model configuration with short TTLs.
- The **KV cache** on GPUs is the most valuable cache: protect it with prefix-affinity routing.
- Do not cache completions across users unless prompts are public and deterministic; personalization and safety make this risky.
- Target hit ratio: **90%+** on history reads.

### Example cache schema

| Redis key pattern | Example value | Suggested TTL | Invalidation or safety rule |
|---|---|---|---|
| `conv:{id}:recent` | JSON list of last 20 messages | 1 hour | Updated on every message commit. |
| `stream:{message_id}` | Redis Stream of delta events | 2 minutes after completion | Deleted after the message is persisted. |
| `ratelimit:{user}:{window}` | Integer counter | window length | Atomic INCR with expiry. |
| `route:prefix:{hash}` | Replica ID | 10 minutes | Dropped when the replica restarts. |

## 8. Database indexing and sharding

- Partition messages by `conversation_id` so one conversation lives on one partition and reads are single-partition.
- A secondary index on `(user_id, updated_at)` serves the sidebar; use keyset pagination, never offset.
- Very long conversations: page messages by `message_id` range; archive cold conversations to S3 after a retention period.
- Hot partitions are rare here (one user, one conversation), which is why this key works.

## 9. Load balancing

- L7 balancing with least-outstanding-requests for orchestrators; connection draining on deploys so open streams finish.
- The **model router** is the smart balancer: it weighs queue depth, GPU memory headroom and prefix affinity, not round-robin.
- Regional routing sends users to the nearest region with spare GPU capacity; spill over to another region only for non-sensitive traffic.

## 10. Horizontal and vertical scaling

- Orchestrators and gateways scale horizontally on open connections and CPU.
- Inference scales horizontally in replica units; one replica may span several GPUs (tensor parallelism) for large models, which is a vertical choice made per model.
- Autoscale on queue time and tokens per second, not CPU. GPU nodes take minutes to start, so keep a warm pool and scale ahead of daily peaks.

## 11. Concurrency and consistency

- One active generation per conversation branch; a second send while streaming is rejected or queued.
- Messages use conditional writes on status transitions (`pending → streaming → complete`) so a retry cannot overwrite a finished answer.
- Conversation history reads are strongly consistent for the owner (read-your-writes); the sidebar list and analytics can lag.

## 12. Failure handling and retries

- If a GPU replica dies mid-stream, the router retries on another replica from the saved prefix and the client sees a short pause; mark the message `failed` only after the retry budget is spent.
- Provider or replica brownouts: circuit breakers, hedged requests for the first token only, and fallback to a smaller model.
- Retries use exponential backoff with jitter and honor `retry_after`.
- Kafka consumers are idempotent; poison events go to a DLQ.

## 13. Idempotency

- `client_message_id` is unique per conversation; a retried POST returns the existing message (or reattaches to the running stream) instead of generating twice.
- Billing events carry the message ID as a dedupe key so a replay does not double-charge.

## 14. Monitoring and observability

- Golden signals plus AI signals: TTFT, TPOT, queue time, tokens per second, KV-cache utilization, prefix-hit ratio, preemption rate, refusal rate, safety-block rate.
- Trace one request across gateway, orchestrator, router and GPU with a single trace ID.
- Alert on SLO burn for TTFT p95 and on error budget, not on single-node CPU.
- Dashboards: cost per conversation and GPU utilization by model.

## 15. Security considerations

- Authenticate every request; scope data access to the owner; encrypt in transit and at rest; per-region storage for data residency.
- **Prompt injection:** treat tool outputs and retrieved web text as untrusted input; never let them change system instructions or trigger privileged tools without a policy check.
- Do not log raw prompts by default; if you do, redact PII and set short retention; make training use opt-in.
- Abuse controls: per-account and per-IP limits, expensive-prompt limits, and bot detection.

## 16. Bottlenecks and trade-offs

- **GPU capacity** is the hard ceiling; everything else scales cheaply. Plan for peak, then shed load by priority.
- **Long context vs cost:** longer histories raise KV-cache memory and prefill cost; summarization trades quality for cost.
- **Big vs small model:** routing easy prompts to a small model saves money but adds a routing error rate.
- **Stateful streams** complicate deploys and failover; resumable streams reduce the pain.
- **Safety latency:** output moderation on every chunk adds latency; moderate on windows and rely on fast classifiers.

## 17. Interview discussion prompts

1. Why does TTFT depend on prefill and queueing, while TPOT depends on decode? *(Prefill is compute-bound over the whole prompt; decode is memory-bound, one token at a time.)*
2. How do you stop a conversation with 100k tokens of history from degrading everyone else? *(Token budgets, summarization, prefix caching, per-tier limits.)*
3. What happens when the user closes the tab mid-answer? *(Detect disconnect, decide to cancel or finish and persist; cancel saves GPU time.)*
4. How would you add tool use (web search, code) safely? *(Orchestrator loop with a policy engine; see the AI agent platform design.)*
5. How do you roll out a new model with no quality regression? *(Offline evals, shadow traffic, canary, automatic rollback on SLO or quality metrics.)*
