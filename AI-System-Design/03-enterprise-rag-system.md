# Design an Enterprise RAG (Document Q&A) System

**Difficulty:** Hard

**Reported in interviews at:** Google (AI infrastructure loops), OpenAI ("LLM-powered enterprise search"), Anthropic, Salesforce, Scale AI and Glean-style companies. RAG is the single most repeated GenAI design topic in 2026 candidate reports.

> **Scale note:** The numbers below are illustrative FAANG-style targets based on public-scale patterns, not confidential company measurements. Token prices are assumptions; plug in your provider's real prices.

## 1. Functional requirements

- Connect company sources (Drive, SharePoint, Confluence, Slack, email, S3) and keep an index in sync with changes and deletions.
- Employees ask natural-language questions and get a **grounded answer with citations** to the source documents.
- Results respect the **permissions of the asking user** (a document the user cannot open must never influence the answer).
- Support follow-up questions in a chat, filters (source, date, team) and "I don't know" when evidence is missing.
- Admins can see sync health, delete data, and set retention per tenant.

## 2. Non-functional requirements

- **Latency:** first token under 1.5 s p95; retrieval plus rerank under 300 ms.
- **Freshness:** a changed document is searchable within minutes; a deleted or newly restricted document disappears within about a minute.
- **Correctness:** answers are supported by retrieved text; hallucinations and citation errors are measured and bounded.
- **Isolation:** strict multi-tenant separation; no cross-tenant retrieval, caching or training.
- **Scale:** billions of chunks, thousands of tenants, bursty ingestion (initial backfills).
- **Cost:** LLM tokens usually dominate cost, so context size is a budgeted resource.

## 3. Back-of-the-envelope estimation

| Metric | Estimate |
|---|---:|
| Tenants / employees | 2,000 / 5M |
| Questions per employee per day | 10 |
| Questions/day | 50M |
| Average / peak QPS | 579 / about 2,900 (5x) |
| Indexed chunks (512 tokens, about 2 KB each) | 5B |
| Chunk text | about 10 TB |
| Embedding dimension | 1,024 |
| Vectors, float32 / int8 | 20.5 TB / 5.1 TB |
| ANN index (DiskANN: PQ codes in RAM, full vectors on NVMe) | about 640 GB RAM for 128 B codes, plus 20 TB NVMe |
| ANN shards of about 50M vectors | about 100, x3 replicas = 300 nodes |
| Document updates/day | 20M, about 8 chunks each |
| Chunks to embed/day | 160M, about 1,850/s |
| Embedding GPUs (about 500 chunks/s each) | about 4 steady, 16 for backfill bursts |
| Initial backfill of 5B chunks at 16 GPUs | about 7 days |
| LLM input per question | 5,000 tokens (8 chunks x 512 + prompt and history) |
| LLM output per question | 400 tokens |
| LLM tokens/day | 250B input, 20B output |
| Cost at an assumed $3 / $12 per million in/out tokens | about $0.02 per question, about $1M/day |

## Calculation walkthrough

1. **Traffic:** 5M x 10 = 50M questions/day; 50M / 86,400 = 579 QPS; peak 5x because workdays concentrate in a few hours.
2. **Index size:** 5B x 1,024 dims x 4 B = 20.5 TB in float32. Quantizing to int8 cuts it 4x; product quantization (PQ) cuts it further and enables DiskANN-style indexes where only compressed codes live in RAM.
3. **Ingestion:** 20M updates x 8 chunks = 160M chunks/day = about 1,850 chunks/s. Dedupe by content hash first, since most updates change few chunks.
4. **Backfill:** a new tenant's whole corpus must be embedded; 5B chunks at 8,000 chunks/s (16 GPUs) takes about 625,000 s, about 7 days. Plan queues, priorities and per-tenant fairness.
5. **LLM cost:** 5,000 input tokens is the lever. Cutting to 3 chunks and a smaller model can cut cost 5-10x; this is the first trade-off interviewers probe.

**Sensitive multipliers:** chunks sent to the LLM, model price, cache hit rate, update rate.

## 4. API design

- `POST /v1/query` with `{question, conversation_id, filters, top_k}` streams an answer with `citations[{doc_id, chunk_id, title, url, quote}]`.
- `POST /v1/connectors` (type, credentials reference, scope), `GET /v1/connectors/{id}/status` (lag, errors).
- `POST /v1/feedback` (answer id, rating, reason) and `GET /v1/documents/{id}` (admin view of indexed chunks).
- `DELETE /v1/documents/{id}` and `DELETE /v1/tenants/{id}/data` for erasure.

All mutating calls accept `Idempotency-Key`; queries carry the end-user identity from SSO so permissions can be enforced.

## 5. Database schema design

```sql
CREATE TABLE documents (
  doc_id UUID PRIMARY KEY, tenant_id UUID NOT NULL,
  source TEXT NOT NULL, source_uri TEXT NOT NULL, source_version TEXT,
  content_hash TEXT NOT NULL, acl_hash TEXT NOT NULL,
  title TEXT, updated_at TIMESTAMPTZ NOT NULL, deleted_at TIMESTAMPTZ,
  UNIQUE (tenant_id, source, source_uri)
);
CREATE TABLE chunks (
  chunk_id UUID PRIMARY KEY, doc_id UUID NOT NULL REFERENCES documents(doc_id),
  tenant_id UUID NOT NULL, ordinal INT NOT NULL, token_count INT NOT NULL,
  text_hash TEXT NOT NULL, text_ref TEXT NOT NULL,       -- S3 key or inline text
  embedding_model TEXT NOT NULL, indexed_at TIMESTAMPTZ,
  UNIQUE (doc_id, ordinal, embedding_model)
);
CREATE TABLE doc_acl (
  doc_id UUID NOT NULL, principal TEXT NOT NULL,         -- user:alice or group:eng
  PRIMARY KEY (doc_id, principal)
);
CREATE TABLE group_members (
  tenant_id UUID NOT NULL, group_id TEXT NOT NULL, user_id TEXT NOT NULL,
  PRIMARY KEY (tenant_id, group_id, user_id)
);
```

**Vector index record:** `{id: chunk_id, vector[1024], tenant_id, doc_id, acl_groups[], source, updated_at}`. Store the ACL as a small list of group IDs on each vector so filters run inside the ANN search. The relational store remains the source of truth.

## 6. High-level architecture

```text
Ingestion: sources -> connectors (+ACLs) -> parse/chunk -> embed -> vector+keyword index
Query:     user -> RAG orchestrator -> hybrid search (ACL-filtered) -> rerank -> LLM -> cited answer
```

![Enterprise RAG architecture](diagrams/03-enterprise-rag-system.svg)

### Step-by-step data flow

**Ingestion path (I1-I5)**

- **I1 Sync.** Connectors read an incremental change feed (webhooks, delta tokens or polling) and fetch changed documents with their permissions. **Typical time:** seconds to minutes per change.
- **I2 Parse and chunk.** Extract text (OCR for scans, table-aware for spreadsheets), split on document structure (headings, paragraphs) into about 512-token chunks with small overlap, keep a parent link for context. **Typical time:** 50-500 ms per document.
- **I3 Embed.** Skip chunks whose content hash is unchanged; batch the rest on GPUs. **Typical time:** about 2 ms per chunk amortized.
- **I4 Index.** Upsert vectors and keyword postings with tenant and ACL metadata; deletes are tombstones. **Typical time:** under 1 s to become searchable.
- **I5 Permissions.** ACLs and group memberships sync to the metadata store on their own, faster cadence than content.

**Query path (1-8)**

1. **Ask.** The UI sends the question with the user's SSO identity to the orchestrator. **Typical time:** 20-60 ms.
2. **Retrieve.** The orchestrator rewrites the question using chat history (small model, about 100-150 ms), embeds it, and runs **hybrid search** (vector plus BM25) with a tenant and ACL filter. **Typical time:** 40-100 ms.
3. **Candidates.** The index returns top-50 by fused rank. **Typical time:** included above.
4. **Permission check.** The candidate document IDs are checked against the live ACL store, closing the window where the index is stale. **Typical time:** 5-15 ms.
5. **Rerank.** A cross-encoder scores query-chunk pairs and keeps the top 8 above a threshold; if none pass, the system answers "not found". **Typical time:** 60-150 ms.
6. **Generate.** The orchestrator builds a prompt with instructions, numbered chunks and history, within a token budget, and calls the LLM. **Typical time:** 400-800 ms to first token.
7. **Stream.** Tokens stream back to the user; a post-check verifies each citation maps to a retrieved chunk.
8. **Learn.** The trace (query, retrieved IDs, scores, answer, feedback) goes to the evaluation pipeline.

## Algorithms to explain in an interview

### 1. Hybrid retrieval with Reciprocal Rank Fusion

Vector search finds meaning but misses exact identifiers (ticket IDs, error codes, names); BM25 finds exact terms but misses paraphrases. Run both and fuse by rank.

**Workflow:** (1) Run top-k vector and BM25 searches in parallel. (2) For each document compute RRF score = sum over lists of 1 / (60 + rank). (3) Sort by fused score and take the top 50. **Pros:** robust, no score calibration. **Cons:** two indexes to maintain. **Use when:** enterprise text with codes, names and natural language.

### 2. Chunking strategy

Fixed-size chunks are simple but split ideas. Structure-aware chunking follows headings and paragraphs; **parent-child** indexing embeds small chunks for precision and returns their larger parent for context. Add the document title and section path to each chunk's text so it stands alone.

### 3. ANN index choice

HNSW gives excellent recall and latency but needs the whole graph and vectors in RAM. IVF-PQ compresses well with some recall loss. **DiskANN** keeps compressed codes in RAM and full vectors on NVMe, which is why it fits billions of vectors. Mention tuning knobs: `efSearch`/`M`, number of probes, PQ bytes, and always measure recall@10 against exact search.

### 4. Permission-aware (filtered) search

**Pre-filtering** applies the ACL inside the ANN traversal (correct, but restrictive filters can hurt recall and speed); **post-filtering** searches first and removes forbidden results (fast but may return too few). Common answer: partition by tenant (hard isolation), pre-filter by group within a tenant, and re-verify candidates against the live ACL before the LLM sees anything.

### 5. Reranking and query rewriting

A bi-encoder embeds query and chunk independently (fast, approximate). A cross-encoder reads both together (slow, accurate), so use it only on the top 50. Rewrite follow-ups ("what about last year?") into standalone queries; for vague queries try multi-query expansion or HyDE (embed a hypothetical answer).

## AI-specific deep dive

- **Evaluate retrieval and generation separately.** Retrieval: recall@k, MRR, nDCG on a labeled question set. Generation: groundedness (every claim supported), citation accuracy, answer relevance, refusal correctness. "Correct document exists but answer is wrong" is debugged by checking recall first, then prompt and reranking.
- **Prompt injection through documents:** retrieved text is untrusted. Delimit it, tell the model to treat it as data, never give the RAG path write tools, and scan for instruction-like content.
- **Freshness vs cost:** event-driven incremental sync, with periodic full reconciliation to catch missed deletes.
- **When not to use RAG:** small, stable corpora may fit in context (long-context plus prompt caching); behavior and style changes need fine-tuning, not retrieval.
- **Cost control:** fewer, better chunks (rerank threshold), a smaller model for simple questions, semantic caching of frequent questions per tenant, and prompt caching of instructions.

## AWS service mapping and illustrative monthly cost

| Layer | AWS option | How it fits |
|---|---|---|
| Connectors | ECS/Fargate or Lambda + EventBridge + SQS | Webhook and polling workers, per-tenant rate limits. |
| Parsing | Lambda/Fargate + Amazon Textract | OCR and table extraction. |
| Embeddings | SageMaker endpoint, GPU nodes on EKS, or Amazon Bedrock embeddings | Batch and online embedding. |
| Vector and keyword index | Amazon OpenSearch Service (k-NN, hybrid) or Aurora PostgreSQL with pgvector (smaller scale) or self-managed DiskANN on EC2 i4i | Hybrid search with filters. |
| Metadata and ACLs | Aurora PostgreSQL or DynamoDB | Source of truth for documents and permissions. |
| Raw and parsed text | S3 | Durable chunk text and originals. |
| LLM | Amazon Bedrock or self-hosted on EKS | Answer generation and rewriting. |
| Orchestrator and API | ECS/EKS + ALB, Cognito or enterprise SSO | Query path. |
| Observability | CloudWatch, OpenTelemetry, S3 + Athena for traces | Evaluation data. |

**Illustrative MVP estimate:** **$2,500-$12,000/month** for a pilot (one tenant group, tens of millions of chunks, a small OpenSearch cluster, a modest embedding endpoint) **excluding LLM token charges**, which scale with question volume. At production scale, LLM tokens and vector-index memory are the two largest lines; use the [AWS Pricing Calculator](https://calculator.aws/) with your question volume.

## 7. Caching strategy

- **Query-embedding cache** (hash of normalized question) and **retrieval-result cache** per tenant, short TTL, invalidated by an index version number.
- **Semantic cache** for frequently repeated questions inside a tenant (embedding similarity above a strict threshold). Never share across tenants or across users with different permissions.
- **Prompt cache** for the static instruction prefix.
- ACL and group-membership cache with a short TTL (about 60 s) to bound permission staleness.

| Redis key pattern | Example value | Suggested TTL | Invalidation or safety rule |
|---|---|---|---|
| `qemb:{model}:{hash}` | 1,024-float vector | 1 day | Includes embedding model version. |
| `retr:{tenant}:{acl_hash}:{qhash}:{index_ver}` | Top-50 chunk IDs | 5 min | Key includes the caller's ACL hash, so users never share results. |
| `groups:{tenant}:{user}` | List of group IDs | 60 s | Refreshed on membership change events. |

## 8. Database indexing and sharding

- Vector index: shard by tenant (large tenants get dedicated shards, small tenants share one with a tenant filter) and then by hash of chunk ID inside a tenant.
- Metadata: index on `(tenant_id, source, source_uri)` for upserts and `(doc_id)` for ACL joins; partition by tenant.
- Keep the tombstone and compaction lifecycle explicit so deleted content actually leaves the index.
- Re-embedding with a new model means a **parallel index** (dual write, shadow query, atomic switch), never in-place mutation.

## 9. Load balancing

- Stateless orchestrators behind an L7 balancer; embedding and rerank services are GPU pools with queue-aware balancing.
- Query coordinators fan out to shards in parallel with a deadline; return partial results rather than failing if one shard is slow (hedged requests).
- Separate ingestion workers from the query path so a backfill never slows user questions.

## 10. Horizontal and vertical scaling

- Add query shards and replicas for QPS; add shards for corpus size; scale embedding workers from queue depth.
- Vertical scaling matters for the index nodes (RAM for PQ codes, NVMe bandwidth).
- Per-tenant ingestion fairness (weighted queues) so one backfill cannot starve others.

## 11. Concurrency and consistency

- The index is eventually consistent with the source; the **ACL check at query time** is the correctness guard, so stale index entries can only cause fewer results, never a leak.
- Document updates are versioned; stale writes are rejected by comparing source versions.
- Delete propagation is a priority path: tombstone first, physical removal later.

## 12. Failure handling and retries

- Connector failures retry with backoff and surface in the status API; revoked credentials pause the connector and alert the admin.
- If the reranker is down, serve fused results with a smaller top-k; if the LLM is down, fall back to another model or return the cited passages without a generated answer.
- Poison documents (corrupt PDFs) go to a DLQ with the reason; they must not block the queue.

## 13. Idempotency

- Chunk IDs derive from `(doc_id, ordinal, text_hash)`, so replaying a change event upserts the same vectors instead of duplicating them.
- Connector sync tokens are stored after processing, so at-least-once delivery is safe.

## 14. Monitoring and observability

- Pipeline: sync lag per connector, queue depth, parse failures, embedding throughput, index freshness.
- Query: latency by stage (rewrite, retrieve, rerank, LLM), no-answer rate, citation click-through, thumbs-down rate.
- Quality: nightly recall@k on a golden set, groundedness sampling with an LLM judge calibrated on human labels, drift alerts when the embedding model or chunker changes.

## 15. Security considerations

- **Authorization at retrieval time** is the central security control; log which chunks were used for each answer for audits.
- Tenant isolation in storage, keys (per-tenant KMS keys for enterprise customers) and indexes.
- No customer data used for model training by default; configurable retention and deletion with proof of erasure.
- Defend against prompt injection and data exfiltration through rendered links or images in answers.
- Mask secrets and PII on ingestion if policy requires.

## 16. Bottlenecks and trade-offs

- **Recall vs latency** in ANN (probes, efSearch); measure, do not guess.
- **Chunk size:** small chunks retrieve precisely but lose context; large chunks dilute embeddings and cost tokens.
- **Freshness vs cost:** real-time sync costs more than hourly batches; pick per source.
- **Permission accuracy vs speed:** denormalized ACLs on vectors are fast but can go stale; the live check fixes correctness.
- **Single index vs per-tenant indexes:** per-tenant is safer and simpler to delete, but wasteful for thousands of tiny tenants.

## 17. Interview discussion prompts

1. The right document exists but the answer is wrong. How do you debug? *(Check retrieval recall, then chunking, rerank threshold, prompt, and model; fix the first failing stage.)*
2. How do you guarantee a user never sees content they cannot access? *(ACL filter in search plus live check plus per-tenant isolation plus audit logs.)*
3. How would you migrate to a new embedding model? *(Dual index, backfill, shadow evaluation, switch, delete old.)*
4. How do you answer questions that need several documents (compare, summarize)? *(Multi-query retrieval, map-reduce summarization, or an agent loop with a retrieval tool.)*
5. How do you keep LLM cost bounded? *(Token budgets, rerank threshold, smaller model routing, caching.)*
