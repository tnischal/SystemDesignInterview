# Design Semantic Search and a Vector Database

**Difficulty:** Hard

**Reported in interviews at:** Meta, Google, Amazon ("search ranking system with semantic search"), plus AI companies asking "design a vector database" or "design the retrieval layer for RAG". It is the building block under RAG, recommendations and image search.

> **Scale note:** The numbers below are illustrative targets based on public-scale patterns, not confidential company measurements. Per-node query throughput depends on dimension, recall target and hardware; treat it as an assumption to be benchmarked.

## 1. Functional requirements

- Index documents (text, images, products) by embedding; search by natural-language query or by example and return the top-k most similar items.
- Support **metadata filters** (tenant, language, category, time range) combined with similarity search.
- **Hybrid** search: combine semantic similarity with keyword matching, then rerank.
- Real-time **upserts and deletes**; new items searchable within seconds.
- Multiple collections with different embedding models and dimensions; safe model migration.
- Return scores, support pagination and "more like this".

## 2. Non-functional requirements

- **Latency:** p99 under 100 ms for top-10 over billions of vectors (excluding reranker).
- **Recall:** at least 95% recall@10 against exact search, measured continuously.
- **Throughput:** tens of thousands of queries per second.
- **Freshness:** indexed within seconds; deletes take effect immediately (privacy and policy).
- **Durability:** vectors and metadata survive node loss; rebuilds are possible from source data.
- **Cost:** memory is the main cost, so compression and tiering are core design tools.

## 3. Back-of-the-envelope estimation

| Metric | Estimate |
|---|---:|
| Vectors | 5B, 768 dimensions |
| Raw vectors (float16, 1.5 KB each) | 7.7 TB |
| Product-quantized codes (96 bytes each) | 480 GB |
| Graph links (degree 64 x 4 B = 256 B each) | 1.3 TB |
| Average / peak queries per second | 50k / 150k |
| Shards (about 50M vectors each) | 100 |
| Shards searched per query (cluster routing, nprobe 4) | 4 |
| Peak shard-queries per second | 600k total, 6,000 per shard |
| Per-node capacity (assumed, DiskANN at 95% recall) | about 2,000 QPS |
| Replicas per shard | 3 (about 6,000 QPS) |
| Index nodes | 300 |
| Per-node memory | 50M x 96 B = 4.8 GB codes (RAM) |
| Per-node NVMe | 50M x (1.5 KB + 256 B) = 88 GB |
| New vectors/day / per second | 100M / 1,157 |
| Query encoder GPUs (about 3,000 short queries/s each) | about 50 at peak |
| Re-embedding after a model change (16 GPUs, about 8,000 docs/s) | about 7 days |

## Calculation walkthrough

1. **Why not brute force:** 5B x 768 dims = 3.8 trillion multiply-adds per query. Approximate search touches only a tiny fraction.
2. **Memory ladder:** float32 would be 15.4 TB; float16 is 7.7 TB; **product quantization** compresses each vector to 96 bytes (16x smaller than float16), so only codes (480 GB total) must live in RAM while full vectors stay on SSD for exact re-scoring of the top candidates (the DiskANN approach).
3. **Fan-out is the hidden cost:** if every query searched all 100 shards, 150k QPS would become 15M shard-queries per second. **Cluster-based routing** (k-means centroids, query goes to the nearest 4 shards) cuts that to 600k per second, at some recall risk that you tune with nprobe.
4. **Replicas:** 6,000 peak QPS per shard divided by 2,000 per node = 3 replicas (also gives fault tolerance). 100 shards x 3 = 300 nodes.
5. **Ingestion:** 100M vectors/day is only 1,157/s, easy for the write path; the hard problem is keeping graphs healthy under deletes (compaction).

**Sensitive multipliers:** recall target (drives search effort), nprobe, vector dimension, PQ code size, filter selectivity.

## 4. API design

- `PUT /v1/collections/{c}` with `{dim, metric: cosine|dot|l2, embedding_model, index: diskann|hnsw|ivfpq, filters_schema}`.
- `POST /v1/collections/{c}/vectors:upsert` with `{items[{id, vector|text, metadata}], idempotency_key}`; `POST .../vectors:delete` with ids or a filter.
- `POST /v1/collections/{c}/query` with `{text|vector, top_k, filter, hybrid{alpha}, rerank, consistency: fast|strong}` returns `matches[{id, score, metadata}]`.
- `GET /v1/collections/{c}/stats` (counts, index state, recall probes), `POST /v1/collections/{c}/snapshots`.

## 5. Database schema design

Control plane (small, relational) and data plane (segments).

```sql
CREATE TABLE collections (
  collection_id UUID PRIMARY KEY, name TEXT UNIQUE NOT NULL,
  dim INT NOT NULL, metric TEXT NOT NULL, embedding_model TEXT NOT NULL,
  index_type TEXT NOT NULL, params JSONB NOT NULL, state TEXT NOT NULL
);
CREATE TABLE shards (
  shard_id INT NOT NULL, collection_id UUID NOT NULL,
  centroid BYTEA NOT NULL,                      -- cluster centroid used by the router
  PRIMARY KEY (collection_id, shard_id)
);
CREATE TABLE segments (
  segment_id UUID PRIMARY KEY, collection_id UUID NOT NULL, shard_id INT NOT NULL,
  state TEXT NOT NULL,                          -- building, sealed, serving, compacting, retired
  vector_count BIGINT, deleted_count BIGINT, s3_uri TEXT NOT NULL, created_at TIMESTAMPTZ
);
CREATE TABLE replica_assignments (
  shard_id INT, collection_id UUID, node_id TEXT, segment_ids UUID[], state TEXT,
  PRIMARY KEY (collection_id, shard_id, node_id)
);
```

**Segment layout (data plane):** an immutable file set with PQ codes, graph adjacency, full vectors, an ID map, a **delete bitmap** (mutable, small), and per-attribute bitmaps or sorted columns for filters. A write-ahead log (WAL) plus an in-memory **live segment** holds recent upserts.

## 6. High-level architecture

```text
Query: client -> search API -> query encoder -> coordinator -> shards (ANN) + live segment + keyword index -> fuse -> rerank
Ingest: stream -> embedding workers -> index builder -> live segment now, sealed segments to S3 -> shards load them
```

![Semantic search and vector database architecture](diagrams/08-semantic-search-vector-database.svg)

### Step-by-step data flow

**Query path (1-8)**

1. **Query.** The client sends text (or image) with filters and top-k. **Typical time:** 20-50 ms network.
2. **Encode.** The API authenticates, checks the query-embedding cache, and runs the embedding model if needed. **Typical time:** 5-20 ms on GPU.
3. **Route.** The coordinator compares the query vector with the shard centroids and selects the nearest shards (nprobe 4). **Typical time:** under 1 ms.
4. **Fan out.** In parallel, with a deadline: ANN search on each chosen shard (one replica each, hedged on slowness), the live segment (recent writes), and the keyword index for hybrid. **Typical time:** 10-40 ms.
5. **Shard-local search.** Each shard traverses its graph using PQ distances in RAM, applies filters, fetches full vectors from NVMe for the best candidates and re-scores them exactly. **Typical time:** 5-30 ms.
6. **Merge and fuse.** The coordinator merges per-shard top-k, applies delete bitmaps, fuses semantic and keyword results (reciprocal rank fusion) and keeps the top 100. **Typical time:** 1-3 ms.
7. **Rerank.** An optional cross-encoder reorders the top 100. **Typical time:** 50-150 ms (excluded from the 100 ms ANN SLO).
8. **Respond.** The API returns ranked matches with scores and metadata.

**Ingestion path (I1-I5)**

- **I1** Upserts and deletes arrive on a stream (CDC from the source of truth); text is sent to embedding workers.
- **I2** Workers batch-encode with a recorded model version; vectors go to the index builder.
- **I3** Vectors are appended to the WAL and the live segment, so they are searchable in seconds.
- **I4** When the live segment fills, it is sealed, built into an optimized segment (PQ, graph) and written to S3.
- **I5** Shard replicas download the sealed segment and swap it in atomically; background compaction merges small segments and drops deleted vectors.

## Algorithms to explain in an interview

### 1. HNSW (Hierarchical Navigable Small World)

A multi-layer proximity graph: upper layers are sparse long-range links for coarse navigation, the bottom layer is dense. Search greedily descends layers and runs a beam search (width efSearch) at the bottom.

**Workflow:** (1) Insert: choose a random top layer, connect to M nearest neighbors per layer. (2) Query: enter at the top, greedy descent, beam search at layer 0. (3) Tune M, efConstruction, efSearch for recall versus speed. **Pros:** excellent recall and latency. **Cons:** everything in RAM; deletes leave holes; build is slow. **Use when:** up to hundreds of millions of vectors per node with RAM available.

### 2. IVF-PQ and DiskANN (compressed and disk-based)

IVF partitions vectors into clusters (probe a few). Product quantization splits each vector into sub-vectors and stores a codebook index per sub-vector, giving 16-32x compression with approximate distances. DiskANN (Vamana graph) keeps PQ codes in RAM and the graph plus full vectors on SSD, then re-ranks with exact distances.

**Pros:** billion-scale at a fraction of the memory. **Cons:** lower recall unless tuned, more engineering, SSD latency. **Use when:** corpus does not fit in RAM economically.

### 3. Filtered ANN search

**Post-filter** searches first and filters after (breaks when the filter is selective: fewer than k results). **Pre-filter** restricts candidates first (accurate, but graph traversal can degrade). Practical approach: bitmap filters inside graph traversal, switch to brute force when the filter matches fewer than about 1% of vectors, and partition by high-cardinality attributes such as tenant.

### 4. Cluster-based sharding (semantic routing)

Hash sharding forces every query to visit every shard. Assigning vectors to shards by k-means cluster lets a query visit only the nearest few. Trade-offs: uneven shard sizes (rebalance by splitting hot clusters), recall loss at cluster boundaries (use nprobe above 1 and overlap boundary vectors), and re-clustering when the data drifts.

### 5. LSM-style updates with compaction

Treat the index like an LSM tree: a small mutable live segment, immutable sealed segments, background compaction. Deletes set bits in a bitmap and are physically removed at compaction. This avoids rebuilding the whole graph for each write.

## AI-specific deep dive

- **Recall is a measured SLO:** sample queries, compare with exact search nightly and after each deploy; alert on drops.
- **Embedding model upgrades** change the vector space, so a new model needs a new collection: dual-write, backfill, shadow-query both, compare quality, then switch traffic and delete the old index.
- **Hybrid search** matters in practice: exact IDs, names and rare terms need lexical match; fusion with RRF avoids score calibration.
- **Dimension and quantization trade-offs:** lower dimensions (Matryoshka-style truncation) and int8 or binary codes cut memory and latency with small quality loss; validate on your own data.
- **Evaluation:** recall@k for the index, nDCG and MRR for end-to-end relevance with labeled queries, and click-based online metrics.
- **Reranking** gives the largest quality gain per unit effort, so keep the ANN stage cheap and approximate and spend compute on the reranker.

## AWS service mapping and illustrative monthly cost

| Layer | AWS option | How it fits |
|---|---|---|
| API and coordinator | ALB + ECS/EKS | Stateless routing, fan-out, fusion. |
| Query encoder | SageMaker endpoint, EKS GPU nodes, Inferentia2, or Bedrock embeddings | Embedding queries and documents. |
| Vector index (managed) | Amazon OpenSearch Service (k-NN, hybrid) or OpenSearch Serverless, Aurora pgvector, S3 Vectors for cold or large collections | Faster to launch; fine to hundreds of millions of vectors. |
| Vector index (self-managed) | EC2 i4i (NVMe) or r7g (RAM) with DiskANN or HNSW libraries | Billion-scale, tunable cost. |
| Segments and snapshots | S3 | Durable immutable segments, restore, rebalancing. |
| Ingestion | MSK or Kinesis, Lambda/ECS workers, SQS | Upserts, deletes, backfills. |
| Control plane | DynamoDB or Aurora; Step Functions for compaction and migrations | Metadata and workflows. |
| Observability | CloudWatch, Managed Prometheus/Grafana | Recall probes, latency, compaction lag. |

**Illustrative MVP estimate:** **$1,500-$9,000/month** for a pilot with 10-100M vectors on a small managed OpenSearch domain or a few self-managed nodes, plus a small encoder endpoint. At 5B vectors the 300-node index and encoder GPUs dominate (roughly low-to-mid six figures per month depending on instance types and commitments); size it in the [AWS Pricing Calculator](https://calculator.aws/).

## 7. Caching strategy

- **Query-embedding cache** by normalized query text (high hit rate for popular queries).
- **Result cache** for hot queries with the same filters and index version, short TTL.
- **Centroid table and shard map** cached in every coordinator.
- OS page cache is the real cache for NVMe-resident full vectors; size memory so hot graph regions stay resident.

| Redis key pattern | Example value | Suggested TTL | Invalidation or safety rule |
|---|---|---|---|
| `qemb:{model}:{hash}` | Vector | 1 day | Includes model version. |
| `res:{collection}:{idx_ver}:{filter_hash}:{qhash}` | Top-k IDs + scores | 30-120 s | Index version bump on segment swap; skip for tenants with permission filters unless filter hash covers them. |
| `shardmap:{collection}` | Centroids + replica list | 5 min | Refreshed on rebalancing events. |

## 8. Database indexing and sharding

- Shard by cluster (semantic) for read efficiency; alternatively by tenant for isolation, with a small number of large tenants getting dedicated shards.
- Per-shard replicas for QPS and availability; replica placement across AZs.
- Secondary structures: attribute bitmaps (categorical), sorted columns (ranges), a keyword inverted index for hybrid.
- Rebalance by splitting oversized clusters and moving sealed segments (immutable files make moves safe and simple).

## 9. Load balancing

- Coordinators are stateless behind an L7 balancer; they pick replicas per shard by least in-flight queries and zone preference.
- **Hedged requests:** if a replica has not answered within the p95 time, send the same query to another replica and take the first answer. This cuts tail latency for a small cost.
- Separate query and ingestion/compaction resources so merges do not hurt p99.

## 10. Horizontal and vertical scaling

- Add replicas for QPS, add shards for corpus size, add coordinators for fan-out work.
- Vertical choices: nodes with more RAM for HNSW, more NVMe bandwidth for DiskANN, GPUs for brute-force on small filtered subsets.
- Re-sharding happens by splitting clusters and building new segments in the background, then swapping.

## 11. Concurrency and consistency

- Writes go to the WAL and the live segment; queries search sealed segments plus the live segment, so a read after a write sees it (read-your-writes within a coordinator session when requested with `consistency: strong`).
- Deletes are applied via bitmaps immediately on all replicas of the shard (replicated through the WAL); results are filtered at the coordinator too.
- Segment swaps are atomic (pointer flip); old segments remain until in-flight queries drain.

## 12. Failure handling and retries

- Node failure: replicas continue; a replacement node downloads segments from S3 and replays the WAL tail.
- Slow shard: hedge, then return partial results with a flag rather than failing the query.
- WAL is durable (replicated log or Kafka); embedding or builder failures retry from the last committed offset.
- Corrupt segment: checksums on load, quarantine and rebuild from the source of truth.

## 13. Idempotency

- Upsert is idempotent by vector ID plus a version number: an older version never overwrites a newer one.
- Batch upserts carry an idempotency key; builders track committed offsets to avoid double-applying.
- Delete is idempotent; re-embedding jobs record the model version so reruns are safe.

## 14. Monitoring and observability

- Latency per stage (encode, route, shard search, fuse, rerank), fan-out per query, hedge rate, cache hit rate.
- **Recall probes:** live comparison against exact search on sampled queries; alert on drops.
- Index health: segment counts, deleted ratio, compaction lag, graph connectivity, replica lag, WAL backlog.
- Capacity: RAM and NVMe bandwidth per node, QPS per shard, hot-shard detection.

## 15. Security considerations

- Authorization at the filter level: a query always carries tenant and permission filters applied inside the engine, never only in the client.
- Encrypt data at rest (S3, NVMe) and in transit; per-tenant keys for sensitive customers.
- Embeddings can leak information about source text (inversion attacks), so treat them as sensitive data with the same access controls as the documents.
- Quotas and abuse protection to stop scraping through nearest-neighbor queries.

## 16. Bottlenecks and trade-offs

- **Recall vs latency vs cost:** more graph search effort and probes raise recall and cost; pick from a measured curve.
- **Memory vs disk:** HNSW is fast and RAM-hungry; DiskANN is cheaper and slower per query.
- **Fan-out vs recall:** fewer shards per query saves compute and may miss neighbors near cluster boundaries.
- **Freshness vs index quality:** the live segment is searched with a simpler structure; compaction restores quality.
- **Delete handling:** bitmaps are cheap but degrade graph quality until compaction.

## 17. Interview discussion prompts

1. Why does a billion-vector search not scan every vector? *(Approximate nearest neighbor graphs or clustering visit a tiny fraction; PQ compresses distance computations.)*
2. How do you combine a metadata filter with similarity search? *(Bitmap filter in traversal, brute-force fallback for selective filters, partitioning by tenant.)*
3. How would you migrate to a better embedding model? *(Dual index, backfill, shadow evaluation, traffic switch, delete old.)*
4. How do you reduce p99 latency? *(Hedged requests, fewer shards per query, warm caches, avoid compaction during peak.)*
5. How do you guarantee deleted data is gone? *(Immediate bitmap, compaction to purge, snapshot expiry, verification job.)*
