# Design an LLM Gateway (Multi-Provider AI Platform Layer)

**Difficulty:** Hard

**Reported in interviews at:** Reddit-style candidate reports on handling "LLM provider downtime", Scale AI ("control LLM and token cost"), Sierra and Glean-style platform teams, and general backend loops where the question is phrased as "design a platform so every team can call LLMs safely". It is the most practical AI design for backend engineers.

> **Scale note:** The numbers below are illustrative targets based on public-scale patterns, not confidential company measurements. Token prices are assumptions; plug in your providers' real prices.

## 1. Functional requirements

- One internal API (OpenAI-compatible is a common choice) for chat, completion, embeddings and batch jobs, regardless of the underlying provider.
- **Routing:** choose provider and model by policy (cost, latency, quality tier, region, data classification), with **fallback chains** when a provider fails.
- **Quotas and budgets:** requests per minute, tokens per minute and monthly spend per team and per use case.
- **Caching:** exact-match and optional semantic caching to cut cost and latency.
- **Guardrails:** PII redaction, prompt policy checks, output moderation, and data-handling rules (some data may only go to approved providers).
- **Observability and chargeback:** every call is traced and its cost is attributed to a team.
- **Streaming** responses, tool/function-call normalization, and safe model migrations (aliases and traffic splitting).

## 2. Non-functional requirements

- **Overhead:** the gateway adds under 20 ms p99 on top of provider latency.
- **Availability:** higher than any single provider (target 99.95%+) through multi-provider failover.
- **Fairness:** one team's burst cannot exhaust provider quotas for everyone else.
- **Cost control:** hard budget stops, anomaly alerts, and visible savings from caching and routing.
- **Security:** provider keys never reach callers; tenant data handling is enforced centrally.
- **Evolvability:** adding a provider or model requires configuration, not application changes.

## 3. Back-of-the-envelope estimation

| Metric | Estimate |
|---|---:|
| Internal callers | 3,000 services across 400 teams |
| Requests/day | 100M |
| Average / peak QPS | 1,157 / about 3,470 (3x) |
| Tokens per request | 2,000 input, 300 output |
| Input / output tokens/day | 200B / 30B |
| Average / peak tokens per minute | 160M / about 480M |
| Average response time (streaming) | about 8 s |
| Open streams, average / peak | about 9,300 / about 27,800 |
| Gateway nodes (about 5,000 streams each, N+2) | 6 at peak plus 2 spare = 8 |
| Cost at an assumed $3 / $12 per million in/out tokens | about $960k/day, about $29M/month |
| Cache hit rates (exact 8% + semantic 20%) | 28% of requests |
| Savings from caching | about $270k/day |
| Usage records | 100M/day x 600 B = 60 GB/day |
| Semantic cache | 50M entries x (384-d int8 vector + 2 KB response) = about 120 GB |
| Embedding calls for semantic cache | 1,157/s average (small encoder, 2-3 GPUs or CPU) |

## Calculation walkthrough

1. **QPS:** 100M / 86,400 = 1,157/s; peak 3x = 3,470/s. QPS is modest; the hard parts are **long-lived streams** and **token-based limits**.
2. **Concurrency (Little's law):** 1,157 x 8 s = 9,260 open streams on average; 27,800 at peak. Connection count, not CPU, sizes the fleet.
3. **Tokens per minute:** (200B + 30B) / 1,440 min = 160M TPM average, 480M at peak. Providers enforce **TPM and RPM quotas per account and model**, so the gateway must pool, spread and monitor them.
4. **Cost:** 200B x $3/M = $600k plus 30B x $12/M = $360k, about $960k per day. A 28% cache hit rate avoids roughly $270k per day, which is why caching, routing to cheaper models and budgets are first-class features.
5. **Admission by reservation:** before calling a provider, reserve estimated tokens (prompt tokens plus max output tokens) in the team's bucket; after the response, reconcile with actual usage and release the difference.

**Sensitive multipliers:** cache hit rate, average tokens, price per token, share of traffic routed to cheaper models.

## 4. API design

- `POST /v1/chat/completions` (OpenAI-compatible): `{model: "chat-default", messages, stream, temperature, max_tokens, tools}`; headers `Authorization: Bearer <team key>`, `X-Use-Case`, `X-Data-Class: public|internal|restricted`, `Idempotency-Key`.
- `POST /v1/embeddings`, `POST /v1/batches` (cheap offline processing), `GET /v1/models` (aliases and capabilities).
- Admin: `PUT /v1/routes/{alias}` (policy), `PUT /v1/budgets/{team}`, `POST /v1/providers/{id}/drain`, `GET /v1/usage?team=&from=&to=`.
- Errors follow one schema: `429` with `retry_after` and which limit was hit; `503` only when all fallbacks failed.

## 5. Database schema design

```sql
CREATE TABLE teams (
  team_id UUID PRIMARY KEY, name TEXT NOT NULL, cost_center TEXT NOT NULL,
  monthly_budget_usd NUMERIC NOT NULL, hard_stop BOOLEAN NOT NULL DEFAULT true
);
CREATE TABLE api_keys (
  key_id UUID PRIMARY KEY, team_id UUID NOT NULL, key_hash BYTEA NOT NULL UNIQUE,
  scopes TEXT[] NOT NULL, allowed_data_classes TEXT[] NOT NULL, expires_at TIMESTAMPTZ
);
CREATE TABLE model_aliases (
  alias TEXT PRIMARY KEY,
  policy JSONB NOT NULL
  -- {"targets":[{"provider":"A","model":"m1","weight":90},{"provider":"B","model":"m2","weight":10}],
  --  "fallbacks":["B/m2","self/open-70b"], "max_cost_per_1k":0.02, "regions":["us","eu"],
  --  "allowed_data_classes":["public","internal"]}
);
CREATE TABLE rate_limits (
  team_id UUID NOT NULL, alias TEXT NOT NULL, rpm INT NOT NULL, tpm BIGINT NOT NULL,
  PRIMARY KEY (team_id, alias)
);
CREATE TABLE usage_daily (
  day DATE, team_id UUID, use_case TEXT, provider TEXT, model TEXT,
  requests BIGINT, input_tokens BIGINT, output_tokens BIGINT, cached_requests BIGINT, cost_usd NUMERIC,
  PRIMARY KEY (day, team_id, use_case, provider, model)
);
```

Hot limit counters live in Redis; per-request usage events go to Kafka and the warehouse, then roll up into `usage_daily`.

## 6. High-level architecture

```text
Services -> Gateway (auth, normalize, stream proxy) -> Quota -> Guardrails -> Cache
         -> Routing engine -> Circuit breakers -> Provider A / Provider B / Self-hosted models
Side paths: observability and cost ledger, config store, health prober
```

![LLM gateway architecture](diagrams/10-llm-gateway.svg)

### Step-by-step data flow

1. **Call.** A service sends a request with its team key and a model **alias** (not a vendor model). **Typical time:** 1-3 ms inside the datacenter.
2. **Authorize and limit.** The gateway maps the key to team and scopes, then atomically **reserves** estimated tokens from the team's RPM/TPM buckets and checks the monthly budget; failures return 429 with retry hints. **Typical time:** 1-2 ms (Redis Lua script).
3. **Guard.** Policy checks run: PII redaction or blocking, prompt rules, and data-class enforcement, which restricts the set of allowed providers (restricted data may go only to self-hosted or contractually approved models). **Typical time:** 2-15 ms.
4. **Cache.** Exact cache (hash of alias, messages, parameters) is checked first; if enabled and temperature is low, a semantic lookup follows. A hit returns immediately and is billed as cached. **Typical time:** 1-3 ms exact, 8-20 ms semantic.
5. **Route.** On a miss, the routing engine selects a target from the alias policy using weights, current provider health and quota headroom, latency, cost and region. **Typical time:** under 1 ms.
6. **Protect.** Circuit breakers and bulkheads per provider and model decide whether to call, hedge the first token or skip to a fallback. **Typical time:** under 1 ms.
7. **Call the provider.** The gateway converts the request to the provider's format (messages, tools, system prompt), streams the response and counts tokens. **Typical time:** provider TTFT of 300-1,500 ms, then streaming.
8. **Return and learn.** Tokens stream back to the caller; on completion the response is written to the cache (if cacheable), and reserved tokens are reconciled with actual usage. On provider errors before the first token, the router retries on the next fallback.
9. **Record.** A usage event (team, use case, provider, model, tokens, latency, cost, trace ID, cache status) is published to the observability pipeline and the cost ledger, which drives dashboards, chargeback and anomaly alerts.

## Algorithms to explain in an interview

### 1. Token-aware rate limiting with reservation

Requests differ by 1,000x in cost, so limit tokens as well as requests.

**Workflow:** (1) Estimate cost = prompt tokens (counted locally) + max_tokens. (2) Atomically subtract from the team's token bucket and the shared provider bucket (Redis Lua). (3) If insufficient, return 429 with a computed retry time. (4) After the response, refund the difference between reserved and actual tokens. **Pros:** prevents overload and bill shock. **Cons:** estimates can over-reserve; tune max_tokens defaults. **Use when:** any shared, metered upstream.

### 2. Health-aware weighted routing with circuit breakers

Maintain per-provider and per-model rolling error rate and latency. Open the breaker when errors exceed a threshold (for example 5% over 30 s or repeated 429s), send a few probe requests in a half-open state, and close after successes. Weights shift traffic during migrations (90/10 canary) and away from slow targets (latency-aware, "power of two choices").

### 3. Fallback chains and hedging

Pre-approve equivalent models per use case (verified by evaluation, because models are not interchangeable). Retry on the next target only for transient errors and **before the first streamed token**; once streaming has begun, you cannot transparently switch. Optionally hedge: after a p95 wait, send the same request to a second target and take whichever answers first, accepting the extra cost for latency-critical flows.

### 4. Exact plus semantic caching

Exact caching is safe and cheap for deterministic calls (temperature 0). Semantic caching embeds the request and returns a stored answer if similarity exceeds a strict threshold; use it only for FAQ-like, non-personalized prompts, scope it per team, set short TTLs, and measure wrong-hit rate.

### 5. Provider-quota pooling

Providers limit tokens per minute per key. Use several provider accounts or regions, spread by weighted round-robin with headroom awareness, and queue or shed lowest-priority traffic (batch, then internal experiments) before interactive traffic.

## AI-specific deep dive

- **Alias-based migrations:** teams call `chat-default`; platform owners shift it from model X to Y with a canary, shadow comparison and quality evaluations before moving traffic.
- **Normalization is subtle:** tokenizers differ (cost estimates), tool-call formats differ, system prompts and safety refusals behave differently; keep a compatibility test suite per provider.
- **Quality gates for fallbacks:** a cheaper or failover model must be evaluated on the use case's golden set; otherwise failover "works" and quality silently drops.
- **Data governance:** classify data at the gateway, enforce provider allow-lists, log only redacted prompts, support zero-retention agreements and regional processing.
- **Cost optimization levers:** caching, routing easy requests to smaller models, prompt compression, batch APIs for offline work, and budgets with alerts.
- **Provider downtime playbook:** automatic breaker plus fallback for interactive traffic, queued retry for asynchronous jobs, and a clear incident status page; never lose accepted async work.

## AWS service mapping and illustrative monthly cost

| Layer | AWS option | How it fits |
|---|---|---|
| Ingress | ALB (long idle timeout for streaming) + AWS WAF; internal NLB for service-to-service | Entry for internal callers. |
| Gateway fleet | ECS Fargate or EKS, Graviton instances | Stateless streaming proxy. |
| Limits and exact cache | ElastiCache for Redis (Lua scripts, cluster mode) | Token buckets, counters, exact cache. |
| Semantic cache | OpenSearch k-NN, MemoryDB vector search or Aurora pgvector | Similarity lookup. |
| Config and policy | DynamoDB or Aurora; AppConfig for safe rollout | Aliases, budgets, routes. |
| Providers | Amazon Bedrock (cross-region inference, multiple model families), third-party APIs via NAT or PrivateLink where offered, self-hosted models on EKS GPU | Multiple targets. |
| Secrets | AWS Secrets Manager with rotation | Provider keys. |
| Events and cost | MSK or Kinesis to Firehose to S3; Athena, Redshift, QuickSight | Usage ledger and chargeback. |
| Observability | CloudWatch, X-Ray or OpenTelemetry, Managed Grafana | Traces and SLO dashboards. |

**Illustrative MVP estimate:** **$1,200-$6,000/month** for the gateway fleet, Redis, config store and the event pipeline at pilot volume (a few million requests per month) **excluding provider usage**, which is the dominant cost; see the [AWS Pricing Calculator](https://calculator.aws/) for infrastructure and your providers' price lists for tokens.

## 7. Caching strategy

- **Exact cache:** key includes alias resolved to a concrete model version, normalized messages, tools and sampling parameters; only for temperature 0 (or an explicit opt-in).
- **Semantic cache:** per team and use case, similarity threshold tuned for very low wrong-hit rate, short TTL, never for prompts containing personal data.
- **Config cache:** routes and quotas in memory with versioned refresh.
- **Provider prompt caching:** use providers' native prefix caching by keeping the static prefix first and stable.

| Redis key pattern | Example value | Suggested TTL | Invalidation or safety rule |
|---|---|---|---|
| `exact:{team}:{model_ver}:{hash}` | Response + usage | 1-24 h | Key includes model version; skip when data class is restricted. |
| `tpm:{team}:{alias}:{minute}` | Integer tokens used | 2 min | Atomic update via Lua. |
| `prov:{provider}:{model}:health` | Error rate, p95, breaker state | 30 s | Updated by the health prober and live traffic. |
| `budget:{team}:{yyyymm}` | Spend so far | month + 1 day | Authoritative copy in the ledger. |

## 8. Database indexing and sharding

- Config tables are tiny; a single regional database with replicas is enough, cached aggressively in gateways.
- Usage events: partition by day and team in the warehouse; keep raw events briefly and rolled-up aggregates for the long term.
- Semantic cache index sharded by team or use case; separate from the raw response store.

## 9. Load balancing

- External L7 balancer to the gateway fleet with least-outstanding-requests and generous idle timeouts for streams; connection draining on deploy.
- **Provider-side balancing** is the interesting layer: weighted selection with health, headroom and latency signals across accounts and regions.
- Isolation by priority class: interactive, standard, batch have separate concurrency limits and queues.

## 10. Horizontal and vertical scaling

- Gateways are stateless; scale on open connections and CPU (TLS and JSON parsing).
- Redis scales by sharding keys per team; keep Lua scripts single-key where possible.
- Self-hosted model pools scale like the inference serving design; use the gateway to spill over to providers when capacity is short.

## 11. Concurrency and consistency

- Limits use atomic Redis operations; small over-admission during failover is acceptable, silent under-counting is not (reconcile from usage events).
- Budget enforcement is eventually consistent (a few seconds); use soft thresholds with alerts plus hard stops at a margin.
- Route configuration changes are versioned and applied atomically; each request records the config version it used.

## 12. Failure handling and retries

- Retry only transient errors (timeouts, 429, 5xx) with exponential backoff and jitter; never retry non-idempotent tool executions blindly.
- Circuit breakers per provider, per model and per region; automatic fallback to the next target; global timeout budget per request.
- Redis failure: fall back to local in-memory limits (conservative) and keep serving; log the degradation.
- Provider outage during streaming: surface a clean stream error with a retryable flag; async clients re-submit using the idempotency key.

## 13. Idempotency

- `Idempotency-Key` stores the completed response (or an in-progress marker) so client retries do not call the provider twice or double-charge.
- Usage events carry a unique `request_id`, and the ledger dedupes on it, so Kafka redelivery cannot double-count spend.
- Batch jobs are idempotent per input line ID.

## 14. Monitoring and observability

- Golden signals per provider and model: request rate, error rate by type, latency (TTFT and total), tokens per second, rate-limit rejections.
- Platform: cache hit rate, wrong-hit audits, guardrail block rate, fallback rate, budget utilization per team, quota headroom per provider.
- Cost: spend by team, use case and model; anomaly detection on sudden spikes; savings dashboard (caching, routing).
- Distributed tracing with a request ID propagated to callers and, where supported, to providers.

## 15. Security considerations

- Provider API keys live only in the gateway (secrets manager, rotated); callers use revocable team keys with scopes.
- Enforce data classification and provider allow-lists centrally; support regional routing (EU data stays in EU).
- Redact PII and secrets in logs; short retention; encrypted storage and strict access to prompt logs.
- Protect against abuse: per-key limits, anomaly alerts, and prompt-injection-aware tool handling for agentic callers.
- Supply-chain hygiene: pin SDKs, scan containers, restrict egress to known provider endpoints.

## 16. Bottlenecks and trade-offs

- **Single point of failure risk:** the gateway is critical infrastructure; run it multi-AZ, deploy gradually, keep the hot path simple.
- **Abstraction vs capability:** a lowest-common-denominator API hides useful provider features; allow explicit passthrough options.
- **Cache risk vs savings:** semantic caching can return a wrong answer confidently; use conservative thresholds and per-use-case opt-in.
- **Failover quality:** fallback models may behave differently; require evaluation and communicate the policy to teams.
- **Central control vs team velocity:** guardrails and approvals protect the company but must stay self-service.

## 17. Interview discussion prompts

1. Provider A is down. What exactly happens to in-flight and new requests? *(Breaker opens, new requests go to fallbacks before first token, in-flight streams fail cleanly with retryable errors, async work is queued.)*
2. How do you rate-limit when cost varies per request? *(Token-based buckets with reservation and reconciliation.)*
3. How do you roll out a new model for 400 teams safely? *(Alias, canary weights, shadow evaluation, per-use-case gates, instant rollback.)*
4. How do you keep one team from spending the whole budget overnight? *(Per-team budgets, hard stops, anomaly alerts, per-key limits.)*
5. What would you log, and what would you never log? *(Metadata and token counts always; prompts only redacted or sampled with consent and short retention; never secrets.)*
