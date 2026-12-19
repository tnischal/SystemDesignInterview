# Design an AI Coding Assistant (GitHub Copilot Style)

**Difficulty:** Hard

**Reported in interviews at:** Microsoft, OpenAI, Apple (candidate reports 2025-26); the "design an AI code reviewer" variant is also common. It combines low-latency ML serving, retrieval and privacy, so it is a favorite for senior loops.

> **Scale note:** The numbers below are illustrative FAANG-style targets based on public-scale patterns, not confidential company measurements. Model sizes and GPU throughput are assumptions you should state out loud.

## 1. Functional requirements

- **Inline completion:** as the developer types, show ghost text for the rest of the line or block; Tab accepts, Esc rejects.
- **Chat and edit:** ask questions about the code, request a refactor or a multi-file change, and review a diff before applying.
- Understand context: current file, open tabs, recent edits, symbols, and the wider repository.
- Organization controls: block suggestions matching public code, exclude paths from context, no-retention and no-training modes.
- Usage analytics and admin policies per organization.

## 2. Non-functional requirements

- **Latency (inline):** p50 under 200 ms and p95 under 400 ms end to end, or the suggestion arrives after the developer has typed past it.
- **Throughput:** tens of thousands of requests per second, most of them cancelled before they matter.
- **Quality:** high acceptance rate with low "annoyance" (wrong or irrelevant suggestions).
- **Privacy:** source code is sensitive; enterprise customers need zero-retention and data residency.
- **Availability:** the assistant failing must never break the editor; degrade silently.
- **Cost:** completions are tiny but extremely frequent, so a small, fast model dominates inline traffic.

## 3. Back-of-the-envelope estimation

| Metric | Estimate |
|---|---:|
| Daily active developers | 10M |
| Inline requests per developer per day (after debounce) | 150 |
| Inline requests/day | 1.5B |
| Average / peak QPS | 17,361 / about 60,800 (3.5x, overlapping time zones) |
| Prompt size / output size | 1,000 tokens / about 30 tokens |
| Prefix reuse between consecutive requests | about 50%, so 500 new prefill tokens |
| New prefill tokens/day | 750B (8.7M tokens/s average) |
| Prefill GPUs (small 7B-class model, FP8, about 60k tokens/s each) | about 145 average, 510 peak |
| Output tokens/day | 45B (520k tokens/s) |
| Decode GPUs (about 6,000 tokens/s each, large batches) | about 90 average, 305 peak |
| Inline fleet at peak with 20% headroom | about 1,000 GPUs |
| Chat requests | 3M users x 20 = 60M/day (694 QPS) |
| Chat tokens/day | 360B input, 36B output (larger model) |
| Indexed repositories / chunks | 3M / 6B |
| Embedding storage (768-d int8) | about 4.6 TB |
| Chunks re-embedded/day | about 200M (2,300/s) |
| Telemetry events/day | 2B at 300 B = 600 GB |
| Accepted suggestions/day (about 27% of shown) | about 0.4B |

## Calculation walkthrough

1. **Requests:** 10M x 150 = 1.5B/day = 17,361 QPS. Roughly half are cancelled by further typing, so **cancellation propagation** (client to gateway to GPU) saves a large part of GPU work.
2. **Prefill dominates inline cost:** each request carries about 1,000 tokens of context but generates about 30 tokens. 1.5B x 500 new tokens = 750B prefill tokens/day versus 45B decode tokens. Prefix caching and short, stable prompts matter most.
3. **GPUs:** 8.7M tokens/s / 60k = 145 prefill GPUs on average; multiply by the 3.5x peak. Decode adds roughly 60% on top.
4. **Latency budget (p50 200 ms):** network 40 ms + gateway 10 + context build 20 + queue 10 + prefill 60 + decode (30 tokens x 2 ms with speculative decoding) 60 = 200 ms.
5. **Telemetry:** only counts, timings and accept or reject flags, not code, unless the customer opts in.

**Sensitive multipliers:** cancellation rate, prompt length, prefix reuse, model size, acceptance rate.

## 4. API design

- `POST /v1/completions` with `{language, prefix, suffix, file_path, neighbors[], cursor_context, max_tokens, request_id}` returns `{completions[{text, score}], request_id}`. A new request with the same `session_id` cancels the previous one (or the client closes the connection).
- `POST /v1/chat` (streaming SSE) with `{messages, selections[], workspace_id, mode: ask|edit|agent}`.
- `POST /v1/telemetry` with `{request_id, event: shown|accepted|rejected|edited, latency_ms}` batched on the client.
- `POST /v1/index/repos/{id}/sync` (admin or webhook), `GET /v1/policies` (org settings the client should enforce locally).

## 5. Database schema design

Request-time data is mostly stateless. Persistent data is policy, index metadata and aggregated telemetry.

```sql
CREATE TABLE org_policies (
  org_id UUID PRIMARY KEY,
  retention_mode TEXT NOT NULL,            -- none, 30d, standard
  allow_training BOOLEAN NOT NULL DEFAULT false,
  block_public_code_match BOOLEAN NOT NULL DEFAULT true,
  excluded_globs TEXT[] NOT NULL DEFAULT '{}',
  allowed_models TEXT[] NOT NULL
);
CREATE TABLE repo_index (
  repo_id UUID PRIMARY KEY, org_id UUID NOT NULL,
  default_branch TEXT, last_indexed_commit TEXT, state TEXT, chunk_count BIGINT
);
CREATE TABLE completion_events_daily (       -- aggregated, no code stored
  org_id UUID, day DATE, language TEXT, model TEXT,
  shown BIGINT, accepted BIGINT, rejected BIGINT, p50_ms INT, p95_ms INT,
  PRIMARY KEY (org_id, day, language, model)
);
```

Chunk records live in the vector store: `{chunk_id, repo_id, path, symbol, start_line, end_line, embedding, commit}`. Raw telemetry streams to Kafka and a warehouse, partitioned by day.

## 6. High-level architecture

```text
IDE -> Gateway (auth, policy, output filters) -> Context builder -> Completion model (small, FIM)
                                   |-> prompt/result cache, repo index (retrieval)
Chat/agent: Context builder -> larger model (+tools)     Telemetry -> eval and tuning loop
```

![AI coding assistant architecture](diagrams/05-ai-coding-assistant.svg)

### Step-by-step data flow

1. **Trigger.** The IDE plugin debounces keystrokes (about 75-150 ms), cancels the previous request, collects the prefix, suffix, language, path and snippets from open tabs, and sends the request. **Typical time:** 5-15 ms client work, 20-60 ms network.
2. **Admit.** The gateway authenticates, enforces org policy (excluded paths, allowed models), rate limits and routes to the nearest region. **Typical time:** 2-8 ms.
3. **Gather context.** The context builder checks the prompt and result cache by prefix hash, and retrieves relevant snippets from the repo index (lexical plus embedding) within a token budget. **Typical time:** 5-25 ms.
4. **Generate.** It builds a **fill-in-the-middle** prompt (prefix, suffix, then the model fills the middle) and calls the small completion model with a short max length and stop sequences. **Typical time:** 60-150 ms with speculative decoding.
5. **Return candidates.** The model returns one or a few candidates. **Typical time:** included above.
6. **Post-process.** Trim at a syntactic boundary, drop duplicates, rank, and apply confidence thresholds so low-confidence suggestions are not shown at all. **Typical time:** 2-10 ms.
7. **Filter and respond.** The gateway applies the output filters (syntax check with tree-sitter, secret scanning, public-code matching) and returns the result. **Typical time:** 3-15 ms.
8. **Show and learn.** The IDE renders ghost text and reports shown, accepted, rejected or edited events in batches.
9. **Improve.** Aggregated telemetry feeds offline metrics and, only with opt-in, training data selection.

**Chat path (C1)** goes through the same gateway and context builder but uses a larger model with streaming, tool calls (search, run tests, read files) and an edit-and-apply loop. **Index path (I1)** keeps the repo index fresh from push webhooks.

## Algorithms to explain in an interview

### 1. Fill-in-the-middle prompting

Train and prompt the model with special tokens: `<PRE> prefix <SUF> suffix <MID>`. This lets it use code after the cursor, which makes completions fit the surrounding code.

**Workflow:** (1) Cut the file at the cursor. (2) Truncate prefix and suffix to a token budget, keeping the lines nearest the cursor. (3) Add retrieved snippets as comments or a separate section at the top. (4) Generate until a stop condition (end of block or line). **Pros:** accurate local completions. **Cons:** truncation can drop important definitions. **Use when:** inline completion.

### 2. Context assembly under a budget

Rank candidate context by usefulness: imports and type definitions of symbols near the cursor, recently edited files, similar open tabs (by token overlap or embeddings), and retrieved repo chunks. Pack greedily into about 1,000 tokens. Cheap lexical similarity often beats a heavy retriever at this latency.

### 3. Speculative decoding for code

Code is repetitive: much of the output is copied from the prompt. "Prompt lookup" decoding proposes tokens by matching the recent output against the prompt, and a draft model proposes the rest; the main model verifies several tokens per pass. Output is identical to normal decoding but 2-3x faster.

### 4. Cancellation and debouncing

Every keystroke can invalidate the in-flight request. Propagate cancellation to the GPU scheduler so work stops, and debounce on the client so rapid typing sends fewer requests. Also **cache by prefix hash** because deleting a character returns to a previous prefix.

### 5. Repo indexing

Chunk by syntax tree (functions, classes) instead of fixed windows, embed chunks, and update incrementally by file hash on push. Keep a per-branch or per-commit view for correctness, and enforce read permissions per repository.

## AI-specific deep dive

- **Metrics:** acceptance rate, characters retained after acceptance, time saved per developer, suggestion latency, and a "regret" metric (accepted then deleted quickly). Optimize the whole experience, not just acceptance.
- **Offline evaluation:** execution-based benchmarks (pass@k on unit tests), repository-level tasks, and held-out completions replay from consented data; then A/B tests online.
- **Routing:** a small fast model for inline, a larger model for chat and edits, a still larger or agentic setup for multi-file changes; route by request type and complexity.
- **Safety and compliance:** filter suggestions that match large verbatim public-code snippets, scan for secrets and insecure patterns, and respect license rules set by the organization.
- **Agent mode** adds tools (read files, run commands and tests in a sandbox) and a human review step before changes are applied; reuse the agent platform safeguards.

## AWS service mapping and illustrative monthly cost

| Layer | AWS option | How it fits |
|---|---|---|
| Edge and gateway | CloudFront or Global Accelerator + NLB/ALB + EKS | Low-latency regional entry, TLS, auth. |
| Context builder | EKS (stateless services) + ElastiCache Redis | Prompt assembly, caches. |
| Completion model | EKS GPU nodes (G6e L40S or P5) running vLLM or TensorRT-LLM, or SageMaker | Small FIM model with speculative decoding. |
| Chat and agent model | Amazon Bedrock or self-hosted on EKS | Larger models with streaming. |
| Repo index | OpenSearch (vector + lexical) or Aurora pgvector; S3 for snapshots | Incremental code search. |
| Policies | DynamoDB or Aurora | Org settings, fast reads cached at the edge. |
| Telemetry | Kinesis Data Streams or MSK, Firehose to S3, Athena or Redshift | Aggregated product metrics. |
| Sandboxes (agent mode) | Fargate or Firecracker on EC2 | Run tests and commands in isolation. |

**Illustrative MVP estimate:** **$3,000-$20,000/month** for a pilot with a few thousand developers (a couple of GPU instances for the completion model, small Redis and index, telemetry pipeline) **excluding chat model tokens**. At scale, GPU hours for inline completion dominate; use the [AWS Pricing Calculator](https://calculator.aws/) with your instance type and commitment.

## 7. Caching strategy

- **Prefix-hash cache** of recent completions (the user types, deletes, retypes), TTL of seconds to a minute.
- **KV prefix cache** inside the model server for the shared file prefix.
- **Policy and entitlement cache** at the gateway.
- **Embedding cache** for unchanged chunks (keyed by content hash).

| Redis key pattern | Example value | Suggested TTL | Invalidation or safety rule |
|---|---|---|---|
| `cmp:{org}:{model}:{prefix_hash}:{suffix_hash}` | Candidate list | 30 s | Never shared across orgs; includes model version. |
| `policy:{org}` | Policy JSON | 60 s | Invalidated on admin change. |
| `emb:{content_hash}:{model}` | Vector | 7 days | Content-addressed, safe to reuse. |

## 8. Database indexing and sharding

- Repo index: shard by `repo_id` (or org for small orgs); keep the vector filter on `repo_id` and `branch`.
- Telemetry: partition by day and org; roll up hourly then daily; raw events retained for a short period.
- Policies are tiny and replicated broadly (read-mostly).

## 9. Load balancing

- Geo-routing to the nearest region; within a region, route inline requests to GPU replicas by queue depth, with **prefix affinity** so repeated prefixes hit warm KV caches.
- Separate pools for inline (strict latency) and chat or batch (throughput), so a chat burst never delays ghost text.
- Overflow policy: under overload, drop low-value inline requests (cheapest to lose) before chat.

## 10. Horizontal and vertical scaling

- Inline GPU pools scale horizontally on queue time; the model is small so one replica fits one GPU.
- Chat models may need tensor parallelism across several GPUs.
- Pre-scale before regional morning peaks; developers follow the sun, so capacity can shift between regions.

## 11. Concurrency and consistency

- Completions are stateless and read-only, so consistency concerns are small: a late result for an old cursor position must be discarded (compare request IDs and cursor state on the client).
- Index updates are eventually consistent with the repository; the IDE's open files are always sent fresh, so local edits are never stale.
- Agent edits are applied as patches against a known base commit, and conflicts are surfaced to the user.

## 12. Failure handling and retries

- Short timeouts (about 300 ms) and **no retries** for inline completions; a late suggestion is worthless.
- Chat retries once with a fallback model; show a clear error otherwise.
- Circuit breakers: if the model tier is unhealthy, the plugin silently stops requesting for a short backoff period.
- Index outages fall back to local context only, with slightly lower quality.

## 13. Idempotency

- `request_id` makes telemetry events idempotent (dedupe on the server).
- Agent actions that change files or run commands carry action IDs so a replay does not apply the same patch twice.

## 14. Monitoring and observability

- Latency by stage (client, network, queue, prefill, decode, filter), cancellation rate, cache hit rate, GPU utilization.
- Product: acceptance rate by language, model and org; suggestion volume; error rate per IDE version.
- Quality guardrails: alert if acceptance or retained-characters drops after a model change; automatic rollback.
- Privacy audit: verify in tests that no-retention orgs never write code to logs.

## 15. Security considerations

- Source code is confidential: TLS everywhere, no prompt logging for no-retention orgs, encryption at rest for any index, per-org isolation.
- Respect repository permissions in retrieval (a developer must not receive snippets from repos they cannot read).
- Prompt injection from repository content (comments or README text telling the model to leak secrets or run commands) must not trigger tools; require confirmation for command execution.
- Secret scanning on inputs and outputs; license and public-code filters configured per org.

## 16. Bottlenecks and trade-offs

- **Latency vs quality:** a bigger model completes better and arrives too late; use the smallest model that meets the acceptance target.
- **Context size vs speed:** more retrieved context helps, but prefill time and cost grow.
- **Acceptance vs annoyance:** showing fewer, higher-confidence suggestions can raise satisfaction while lowering raw volume.
- **Privacy vs improvement:** no-retention modes limit learning; use opt-in data, synthetic data and evals.
- **Self-host vs managed models:** control and cost at scale versus speed to launch.

## 17. Interview discussion prompts

1. Why is cancellation a first-class feature? *(Most requests become obsolete; propagating cancel saves GPU and avoids stale UI.)*
2. How do you reduce prefill cost? *(Short stable prompts, prefix caching, lexical retrieval, trimming context.)*
3. How would you design "explain this repo" or a code reviewer? *(Index plus agent loop, chunk-level citations, diff-aware context, comment ranking to avoid noise.)*
4. How do you stop the assistant from leaking one customer's code to another? *(Tenant-isolated indexes, no cross-org caches, no shared training without consent, audits.)*
5. How do you know a new model is better? *(Offline benchmark, shadow, canary, A/B on acceptance and retained characters.)*
