# Design a Short-Video Recommendation System (TikTok / Reels Feed)

**Difficulty:** Hard

**Reported in interviews at:** Meta (News Feed ranking, Reels), Google (YouTube Shorts), TikTok, Snap, Pinterest; "real-time short-form video recommendation" and "Facebook News Feed ranking" appear in 2026 AI system design lists. The same skeleton answers feed, ads and "people you may know" questions.

> **Scale note:** The numbers below are illustrative FAANG-style targets based on public-scale patterns, not confidential company measurements. Model compute is deliberately described in terms of lookups and latency, because feature fetching, not matrix math, usually limits ranking.

## 1. Functional requirements

- Return an endless, personalized feed of short videos; each request returns a page (about 10 items) and the client prefetches the next page.
- Use the user's history, real-time behavior in the current session, and video and creator signals.
- Blend sources: interests (two-tower retrieval), followed creators, trending, fresh uploads, similar-to-recently-liked.
- Never repeat videos the user already saw; respect blocks, age and region rules, and content policy.
- Give new videos and new creators a fair chance (cold start) and keep the feed diverse.
- Log every impression and interaction for training and analytics.

## 2. Non-functional requirements

- **Latency:** feed response p99 under 300 ms server-side; ranking stage under 100 ms.
- **Freshness:** a like or a skip should influence the next page (seconds); new videos become recommendable within minutes.
- **Availability:** always return something; fall back to popular or cached feeds.
- **Quality:** optimize long-term satisfaction (retention), not only clicks; stay safe and diverse.
- **Scale:** hundreds of millions of DAU, tens of billions of impressions per day, billion-scale candidate corpus.
- **Experimentation:** every change runs as an A/B test with guardrail metrics.

## 3. Back-of-the-envelope estimation

| Metric | Estimate |
|---|---:|
| DAU | 500M |
| Videos viewed per user per day | 60 |
| Impressions/day | 30B |
| Feed requests/day (10 items per page) | 3B |
| Average / peak feed QPS | 34,722 / about 104,000 (3x) |
| Candidates retrieved per request | about 2,000, pre-ranked to 500 |
| Candidate scorings/day | 1.5T (17.4M/s average, about 52M/s peak) |
| ANN queries per request (several interest vectors and sources) | about 3 |
| Video corpus | 1B, 128-d int8 embeddings = 128 GB |
| ANN deployment (each query fans out to all 16 shards) | 16 shards x 24 replicas = 384 nodes, about 5M shard-queries/s at peak (about 13k per node) |
| Interaction events per impression | about 5 |
| Events/day | 150B (1.7M/s) |
| Event bytes/day (about 200 B each) | 30 TB |
| Training examples/day (about 1 KB features each) | about 30 TB, 30-day retention = 900 TB |
| Hot video feature cache (100M x 2 KB) | about 200 GB |
| User embedding store (500M x 256 B) | about 128 GB |
| Video metadata (1B x 2 KB) | 2 TB |

## Calculation walkthrough

1. **Requests:** 500M x 60 views / 10 per page = 3B pages/day = 34,722/s; peak about 3x because regions overlap in the evening.
2. **Scoring work:** 3B x 500 candidates = 1.5T scorings/day = 17.4M/s. At this rate the system is **bound by feature lookups**: each scoring needs video features (stats, embedding, creator) plus user features. Co-locate hot video features with ranker nodes and keep them in memory.
3. **Funnel:** corpus 1B, retrieval 2,000 (cheap, ANN), pre-rank 500 (light model), rank 500 (heavy multi-task model), re-rank to 10. Each stage cuts candidates by 4-500x and increases per-item cost.
4. **Events:** 30B impressions x 5 events = 150B/day; 1.7M events/s is sustained Kafka traffic (about 350 MB/s) and the source of both real-time features and training labels.
5. **Index memory:** 1B x 128 bytes = 128 GB per replica set, so RAM is cheap; query throughput sets the replica count: 3 ANN queries per request at 104k requests/s = 312k ANN QPS at peak, and each fans out to 16 shards, which is about 5M shard-queries per second, or about 13k per node across 384 nodes.

**Sensitive multipliers:** candidates per request, number of retrieval sources, feature bytes per candidate, peak multiplier.

## 4. API design

- `GET /v1/feed?cursor=&count=10&session_id=` returns `{items[{video_id, cdn_url, ...}], next_cursor, request_id}`; the client prefetches the next page while the user watches.
- `POST /v1/events` (batched, idempotent by `event_id`): `{request_id, video_id, event: impression|view_progress|like|share|comment|skip|not_interested|report, watch_ms, ts}`.
- `POST /v1/videos` (creator upload hook) triggers embedding and indexing; `POST /v1/feedback/not-interested`.
- Internal: `Retrieve(user_ctx)`, `Rank(user, candidates)`, `Rerank(scored)` gRPC services.

## 5. Database schema design

```sql
CREATE TABLE videos (
  video_id BIGINT PRIMARY KEY, creator_id BIGINT NOT NULL,
  duration_ms INT NOT NULL, language TEXT, region_mask BIGINT,
  created_at TIMESTAMPTZ NOT NULL, status TEXT NOT NULL,        -- processing, live, limited, removed
  policy_flags INT NOT NULL DEFAULT 0, embedding_version INT
);
CREATE TABLE impression_log (                                    -- columnar warehouse table, partitioned by day
  request_id UUID, user_id BIGINT, video_id BIGINT, position SMALLINT,
  model_version TEXT, features_snapshot_ref TEXT, ts TIMESTAMPTZ
);
CREATE TABLE interaction_log (
  event_id UUID PRIMARY KEY, request_id UUID, user_id BIGINT, video_id BIGINT,
  event TEXT, watch_ms INT, ts TIMESTAMPTZ
);
```

**Online feature store (key-value):**

- `user:{id}` gives a 64-d user embedding, last 50 watched IDs, topic affinities, 1h/24h counters.
- `video:{id}` gives embedding, impressions and watch-completion rates over 1h and 24h windows, creator ID, language, age.
- `seen:{user}` holds a Bloom filter or compact set of recently seen video IDs.
Log the exact features used at serving time (features snapshot) to avoid training-serving skew.

## 6. High-level architecture

```text
App -> Feed service -> Candidate generation (ANN + graph + trending + fresh) -> Ranking (multi-task)
     -> Re-ranker (diversity, policy, exploration) -> top 10 -> app
Feedback loop: events -> Kafka -> stream processing -> features (seconds) and training data (hours)
```

![Short-video recommendation architecture](diagrams/07-short-video-recommendation-system.svg)

### Step-by-step data flow

1. **Request.** The app asks for a page with user, session and device context. The previous page's prefetch hides most latency. **Typical time:** 20-60 ms network.
2. **Understand the user.** The feed service calls candidate generation, which reads the user's embedding, recent session history and interests from the feature store. **Typical time:** 5-15 ms.
3. **Retrieve.** Several sources run in parallel: two-tower ANN search over the video index (multiple interest vectors), followed creators, trending, fresh uploads, and "similar to recent likes". Results are merged, deduplicated and filtered (seen, blocked, policy). **Typical time:** 30-60 ms.
4. **Pass candidates on.** About 2,000 candidates are pre-ranked by a light model down to about 500.
5. **Fetch features.** The ranker batch-reads user, video and cross features (from memory-resident, co-located stores). **Typical time:** 10-25 ms.
6. **Rank.** A multi-task model predicts probabilities (watch more than a threshold, complete, like, share, follow, skip, report) and combines them into a value score. **Typical time:** 40-80 ms.
7. **Explore.** A small share of slots is reserved for cold-start videos and exploration (bandit style). **Typical time:** under 5 ms.
8. **Re-rank.** Enforce diversity (topic, creator caps, no repeats), policy and safety rules, and pacing. Return the top 10 with a request ID. **Typical time:** 5-10 ms.
9. **Respond and prefetch.** The feed returns the page; the client prefetches video bytes from the CDN and requests the next page early.

**Feedback loop (F1-F6)**

- **F1** The app sends impression, watch-time, like, share, skip events in batches.
- **F2** Events land in Kafka; **F3** stream processing updates real-time counters and session features in the feature store within seconds.
- **F4** Labels are joined with logged serving features (wait a window for late events) to build training data.
- **F5** The trainer produces a new model nightly or hourly (or incrementally); offline metrics and an A/B gate decide promotion.
- **F6** The model registry deploys through shadow scoring, canary and full rollout.

## Algorithms to explain in an interview

### 1. Two-tower retrieval with ANN

A user tower and a video tower map each to the same vector space; relevance is a dot product. Video embeddings are precomputed and indexed (HNSW or IVF-PQ); at request time only the user tower runs.

**Workflow:** (1) Train with in-batch negatives plus hard negatives on (user, watched-video) pairs. (2) Refresh video embeddings and rebuild or delta-update the ANN index. (3) At serving, compute user vectors (long-term and session) and query top-k. **Pros:** fast, scales to a billion items. **Cons:** no user-item feature interaction, so the ranker is needed. **Use when:** the first stage over a huge corpus.

### 2. Multi-task ranking and value model

One network with shared layers and task heads (MMoE or similar) predicts watch, like, share, follow, skip and report. The final score is a weighted combination, for example value = w1 x P(complete) + w2 x P(like) + w3 x P(share) - w4 x P(skip) - w5 x P(report). Weights are product decisions tuned by A/B tests toward long-term retention.

### 3. Re-ranking for diversity and policy

Greedy selection with a marginal-relevance penalty (do not show three videos of the same sound, topic or creator in a row), freshness and creator caps, policy demotion for borderline content, and pacing rules (for example, minors' protections).

### 4. Exploration and cold start

A new video has no engagement data. Use content embeddings (audio, visual, text) for retrieval, then give it a small guaranteed audience, measure early signals, and expand or stop (a bandit with Thompson sampling or an upper-confidence rule). Reserve a fixed share of slots so the system does not collapse into a rich-get-richer loop.

### 5. Training-serving consistency and delayed feedback

Log the features used at serving time and train on those. Handle delayed labels (a watch finishes later) by a fixed attribution window and, for conversions, correction logic; otherwise the model underestimates slow signals.

## AI-specific deep dive

- **Objective choice is the product.** Optimizing only watch time can favor clickbait; add satisfaction surveys, follow-through, diversity and negative feedback as signals.
- **Offline vs online metrics:** AUC, log loss and calibration offline; retention, session length, creator health and safety guardrails online. Offline gains often do not transfer, so A/B test everything.
- **Position bias and feedback loops:** items shown first get more engagement; use position as a training feature (then fix it at serving) or inverse-propensity weighting; keep exploration traffic for unbiased data.
- **Freshness:** embedding tables and ANN indexes update in minutes (delta indexes); ranker weights hourly or daily.
- **Safety and integrity:** run classifiers at upload and in re-ranking; add manual review queues; make sure demotions are explainable and reversible.
- **Generative-recsys note:** large sequence models can replace stages (retrieval or ranking), but the funnel, features, logging and experimentation framework remain.

## AWS service mapping and illustrative monthly cost

| Layer | AWS option | How it fits |
|---|---|---|
| Edge and API | CloudFront, ALB, EKS | Feed service, CDN for video bytes. |
| Retrieval | OpenSearch (k-NN) or self-managed ANN on EC2/EKS memory-optimized nodes (r7g, i4i) | Embedding search at scale. |
| Online features | ElastiCache for Redis / MemoryDB, DynamoDB (DAX) | Sub-10 ms feature lookups. |
| Ranking | EKS with GPU or CPU pools, SageMaker endpoints | Multi-task model serving. |
| Events | MSK (Kafka) or Kinesis; Flink on Managed Service for Apache Flink | Real-time features and label joins. |
| Offline data | S3 data lake, EMR/Spark or Glue, Athena or Redshift | Training data, metrics. |
| Training | SageMaker training, EKS with GPUs, SageMaker Pipelines | Scheduled training and evaluation. |
| Experimentation | Custom service + CloudWatch Evidently style flags, QuickSight | A/B assignment and dashboards. |

**Illustrative MVP estimate:** **$8,000-$40,000/month** for a pilot with about 1M DAU (small ANN cluster, Redis, Kafka, Spark jobs, a few GPU hours per day for training). At the scale above, feature memory, GPU training and CDN egress dominate; model them in the [AWS Pricing Calculator](https://calculator.aws/).

## 7. Caching strategy

- **Feature cache:** hot video features co-located on ranker nodes; user features in Redis; refresh by streaming updates.
- **Candidate cache:** for popular, non-personalized sources (trending per region) cache for seconds to minutes.
- **Prefetched pages:** the feed service can precompute the next page while the user watches.
- **Embedding cache** for the user tower output within a session.

| Redis key pattern | Example value | Suggested TTL | Invalidation or safety rule |
|---|---|---|---|
| `u:{user}:emb` | 64-d vector + version | 10 min | Updated by session events. |
| `v:{video}:stats` | counters over 1h/24h | 1-5 min | Streaming updates overwrite. |
| `trend:{region}:{lang}` | Top 500 video IDs | 60 s | Rebuilt by a streaming job. |
| `seen:{user}` | Bloom filter | 30 days | Append-only; bounded size. |

## 8. Database indexing and sharding

- ANN index: shard by video ID range or hash with replicas; maintain a small **delta index** for new videos merged hourly.
- Feature store: partition by entity ID (user or video); hot videos replicated to every ranker node.
- Logs: partition by day, cluster by user ID for fast training-set joins; use columnar formats (Parquet).
- Metadata store partitioned by video ID; secondary index on creator ID for creator pages.

## 9. Load balancing

- Geo-routing to regional stacks; within a region, consistent hashing of user ID to ranker nodes improves feature-cache locality.
- Fan-out calls to retrieval sources use deadlines and hedged requests; a slow source is skipped, not awaited.
- Separate pools for latency-critical ranking and offline/batch scoring.

## 10. Horizontal and vertical scaling

- Retrieval and ranking services scale horizontally; memory per node (feature cache) is the vertical dimension.
- Add ANN replicas for QPS and shards for corpus size.
- Plan for events (new-year, sports finals): pre-warm caches, raise replica counts, and use a degraded mode (fewer candidates, lighter ranker).

## 11. Concurrency and consistency

- Feature updates are eventually consistent (seconds); ranking tolerates slightly stale features.
- The **seen set** must be updated promptly to avoid repeats: write on impression with a short TTL fast path.
- Model and index versions are pinned per request so a response is internally consistent; features are versioned with the model.
- Removal of a video (policy or creator delete) is a high-priority path: tombstone in the ANN index and filter at re-rank so removal is effective within seconds.

## 12. Failure handling and retries

- Each stage has a deadline and a fallback: if ranking fails, return pre-ranked candidates; if retrieval fails, return trending for the region; if everything fails, serve a cached feed.
- Event ingestion is at-least-once with idempotent event IDs; the client buffers events offline.
- Backfills and retraining jobs are checkpointed and idempotent.

## 13. Idempotency

- `event_id` dedupes duplicated client uploads; `request_id` ties impressions to the exact ranked list and model version.
- Training pipelines are reproducible from the same inputs (data snapshots, seeds, code versions).

## 14. Monitoring and observability

- Serving: latency per stage, candidate counts after each filter, fallback rate, feature miss rate, cache hit ratio.
- Model health: score distributions, calibration, feature drift, prediction-vs-outcome gaps by cohort.
- Product: watch time, completion, retention, diversity, creator reach distribution, report and block rates.
- Experiments: guardrail dashboards with automatic stop rules.

## 15. Security considerations

- Privacy: minimize personal data in features, honor consent and deletion (remove from stores and from training sets), differential retention windows by region.
- Protect minors: age-appropriate ranking, no sensitive-topic personalization where regulations apply.
- Abuse: bot and engagement-farming detection to keep metrics and training data clean; rate limits on event endpoints.
- Access control and audit on model and feature changes.

## 16. Bottlenecks and trade-offs

- **Feature fetch volume** (tens of millions of lookups per second) is the ranker's bottleneck; co-location and compact features help.
- **Freshness vs stability:** faster updates react to trends but add noise and complexity.
- **Exploitation vs exploration:** more exploration hurts short-term metrics and helps long-term health.
- **Accuracy vs diversity and safety:** pure engagement maximization can narrow the feed or amplify harmful content.
- **Model size vs latency:** bigger models need distillation, caching and candidate pruning.

## 17. Interview discussion prompts

1. Why retrieve, pre-rank, rank and re-rank in stages? *(Cost grows with model complexity; the funnel spends compute where it matters.)*
2. How do you fix training-serving skew? *(Log serving features, shared feature definitions, point-in-time joins.)*
3. How do you launch a creator's first video fairly? *(Content embeddings, exploration quota, early-signal evaluation.)*
4. What do you do when engagement is up and retention is down? *(Revisit the objective, add long-term and satisfaction signals, check diversity and quality.)*
5. How would you add ads into the feed? *(Separate auction and ranking with pacing and frequency caps; blend at the re-rank stage.)*
