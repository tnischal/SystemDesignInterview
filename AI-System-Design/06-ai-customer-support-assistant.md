# Design an AI Customer Support Assistant (with Human Handoff)

**Difficulty:** Hard

**Reported in interviews at:** Amazon, Microsoft, Sierra, and AI startups ("LLM-powered customer support assistant" appears in several 2026 candidate lists); closely related prompts include "design a RAG system for customer support" and "support agent with tools, memory and human handoff".

> **Scale note:** The numbers below are illustrative targets based on public-scale patterns, not confidential company measurements. Token prices are assumptions; use your provider's real prices.

## 1. Functional requirements

- Customers chat on web, mobile, email, voice, WhatsApp or SMS; the assistant answers from each company's own knowledge base and policies.
- The assistant can **take actions** through company APIs: look up an order, change an address, issue a refund within limits, reset access.
- It recognizes when to **escalate** to a human, and hands over the full context (transcript, summary, intent, customer data).
- Multi-tenant: each business configures its knowledge, tone, tools, escalation rules and languages.
- Agents get suggested replies and summaries; managers get analytics (resolution rate, CSAT, knowledge gaps).

## 2. Non-functional requirements

- **Latency:** first token under 2 s for chat; under 1 s turn-around for voice (needs streaming speech).
- **Accuracy and safety:** never invent policies, prices or promises; refuse out-of-scope requests; protect personal data.
- **Availability:** if AI fails, customers still reach a human; never a dead end.
- **Scale:** millions of conversations per day with sharp peaks (outages, sales, holidays).
- **Auditability:** every answer and action is traceable to its sources and decisions.
- **Cost:** cost per **resolved** conversation is the business metric.

## 3. Back-of-the-envelope estimation

| Metric | Estimate |
|---|---:|
| Conversations/day | 5M (about 500 business tenants) |
| Turns per conversation | 6 |
| Turns/day | 30M |
| Average / peak turns per second | 347 / about 1,390 (4x) |
| LLM calls per turn (router, generator, guardrail) | 2.2 |
| LLM calls/day | 66M |
| Input tokens per turn | 5,500 (system 1,000 + history 2,000 + retrieved 2,500) |
| Output tokens per turn | 150 |
| Tokens/day | 165B input, 4.5B output |
| Cost at an assumed $1 / $4 per million input / output tokens | about $0.037 per conversation, about $183k/day |
| Containment target / handoffs | 60% / 2M per day |
| Tool calls per turn | about 1.5 (order, account, policy APIs) |
| Knowledge base | 500 tenants x 5,000 articles x 8 chunks = 20M chunks |
| Human handling time per handoff (assumed 8 min) | about 267k agent-hours/day (about 33k agents at 8 hours) |
| Stored transcripts | 30M turns x 2 KB = 60 GB/day |

## Calculation walkthrough

1. **Turns:** 5M x 6 = 30M/day = 347/s; support traffic is spiky (an outage can multiply it 10x), so peak planning uses 4x and an overload plan.
2. **Tokens:** input dominates (5,500 vs 150 output). Each turn re-sends history and retrieved passages, so context size is the lever: summarize history, retrieve fewer and better passages, cache the static prompt prefix.
3. **Cost per conversation:** 6 turns x (5,500 x $1/1M + 150 x $4/1M) = 6 x $0.0061 = $0.037. Compare with a human-handled conversation (many times more expensive). Track **cost per resolved conversation** = total cost / contained conversations.
4. **Human load:** 40% handoff means 2M conversations/day still reach people, so handoff quality and agent assist reduce handling time too.
5. **Storage is small;** the hard parts are quality and safety, not capacity.

**Sensitive multipliers:** containment rate, retrieved tokens per turn, model price, handoff handling time.

## 4. API design

- `POST /v1/conversations` (tenant, channel, customer identity) returns `conversation_id`.
- `POST /v1/conversations/{id}/messages` (text, attachments) returns a streamed reply (SSE) or webhook callbacks per channel.
- `POST /v1/conversations/{id}/escalate` (reason) and `GET /v1/handoffs/{id}` (agent desk view with summary).
- `POST /v1/actions/{name}` for tool execution with `{conversation_id, args, idempotency_key, confirmation_token}`.
- Admin: `PUT /v1/tenants/{id}/config` (tone, tools, escalation rules), `POST /v1/tenants/{id}/knowledge` (sync sources), `GET /v1/analytics/...`.
- Channel webhooks: `POST /v1/channels/{type}/webhook`.

## 5. Database schema design

```sql
CREATE TABLE conversations (
  conversation_id UUID PRIMARY KEY, tenant_id UUID NOT NULL,
  customer_id TEXT, channel TEXT NOT NULL, status TEXT NOT NULL,  -- bot, waiting_agent, with_agent, resolved, abandoned
  intent TEXT, language TEXT, resolved_by TEXT,                   -- ai, human
  csat SMALLINT, created_at TIMESTAMPTZ NOT NULL DEFAULT now(), closed_at TIMESTAMPTZ
);
CREATE TABLE messages (
  conversation_id UUID NOT NULL, seq INT NOT NULL, sender TEXT NOT NULL,  -- customer, ai, agent, system
  text_redacted TEXT NOT NULL, citations JSONB, tool_calls JSONB,
  confidence REAL, created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (conversation_id, seq)
);
CREATE TABLE handoffs (
  handoff_id UUID PRIMARY KEY, conversation_id UUID NOT NULL, reason TEXT NOT NULL,
  summary TEXT, queue TEXT, priority INT, assigned_agent TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(), accepted_at TIMESTAMPTZ
);
CREATE TABLE action_log (
  action_id UUID PRIMARY KEY, tenant_id UUID NOT NULL, conversation_id UUID NOT NULL, tool TEXT NOT NULL,
  args JSONB NOT NULL, status TEXT NOT NULL, idempotency_key TEXT NOT NULL,
  confirmed_by_customer BOOLEAN, created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, idempotency_key)
);
```

Add `tenant_id` to every table in practice (omitted above for brevity). Knowledge chunks live in the tenant-scoped vector index (see the enterprise RAG design).

## 6. High-level architecture

```text
Customer -> channel adapter -> dialog manager (intent, state, budget, escalation)
   |-> knowledge base (RAG)   |-> tool layer (order, refund, account APIs)
   |-> response LLM + guardrails      |-> handoff queue -> agent desk -> analytics -> eval and retraining
```

![AI customer support assistant architecture](diagrams/06-ai-customer-support-assistant.svg)

### Step-by-step data flow

1. **Receive.** A channel adapter normalizes the message (web, email, WhatsApp, voice transcript), resolves the customer identity and attaches the session. **Typical time:** 10-50 ms (plus speech-to-text for voice).
2. **Understand.** The dialog manager redacts PII for the model where policy requires, runs a small **intent classifier**, loads conversation state and tenant configuration. **Typical time:** 20-80 ms.
3. **Retrieve knowledge.** It searches the tenant's knowledge base (hybrid search, rerank) for policy and help articles. **Typical time:** 80-200 ms.
4. **Fetch facts.** If the intent needs data (order status), it calls tools through the tool layer with the customer's identity; **read tools** run immediately. **Typical time:** 50-400 ms.
5. **Generate.** The response model receives instructions, retrieved passages, tool results and history, and drafts a grounded answer with citations; it may propose an action. **Typical time:** 500-1,500 ms to first token.
6. **Check.** Guardrails verify groundedness (claims supported by passages), policy (no promises beyond rules), PII, tone and confidence. Failing checks regenerate once or escalate. **Typical time:** 50-300 ms.
7. **Reply.** The answer streams back through the adapter to the customer. For **write actions** the assistant first states what it will do and waits for explicit confirmation, then executes with an idempotency key.
8. **Escalate when needed.** Low confidence, repeated failure, negative sentiment, a legal or safety topic, a high-value customer or an explicit request creates a handoff.
9. **Hand over.** The queue routes by skill, language and priority; the agent desk shows the transcript, an AI summary, intent, customer data, and suggested replies.
10. **Measure.** Resolution, CSAT, handling time and agent edits flow into analytics.
11. **Improve.** Sampled conversations and knowledge-gap reports feed evaluation, content fixes and prompt or model updates.

## Algorithms to explain in an interview

### 1. Intent routing with confidence thresholds

A small, cheap classifier (or a small LLM) chooses the path: FAQ answer, tool flow, sensitive topic (always human), or chit-chat. Use thresholds: high confidence proceeds automatically; medium asks a clarifying question; low escalates.

**Workflow:** (1) Classify intent and extract slots. (2) If required slots are missing, ask. (3) Route to the matching flow with its own tools and rules. (4) Record the confidence for evaluation. **Pros:** cheaper and safer than one giant prompt. **Cons:** classifier errors need monitoring. **Use when:** many different flows with different risk.

### 2. Grounded generation and answerability

Answer only from retrieved passages and tool results. Before generating, check **answerability**: if retrieval scores are below a threshold, say that the information was not found and offer a human. After generating, run a groundedness check (each claim has a supporting passage) and attach citations.

### 3. Two-phase actions

Propose, confirm, execute: the model proposes a structured action; the system validates it against policy (refund limit, eligibility, fraud flags); the customer confirms; the tool layer executes with an idempotency key and writes an action log. The model never calls a write API directly.

### 4. Escalation policy

Escalate on: low confidence, two failed attempts at the same issue, explicit request for a human, negative sentiment trend, regulated topics (legal, medical, safety), high-value accounts, and tool failures. Use a **warm handoff** with a summary so the customer never repeats themselves.

### 5. Conversation summarization and memory

Keep recent turns verbatim, summarize older ones, and store key facts (order ID, issue, promises made) as structured state. This bounds tokens and gives agents a reliable summary.

## AI-specific deep dive

- **Measure resolution honestly:** *containment* (no human) is not *resolution* (problem solved). Use follow-up contact rate, CSAT and sampled review.
- **Evaluation:** golden conversations per tenant, regression runs on every prompt or model change, LLM-judge scoring calibrated against human labels, and adversarial tests (refund pressure, jailbreaks, policy loopholes).
- **Knowledge freshness:** version articles, stamp answers with the article version, and alert owners when answers cite outdated content; surface top unanswered questions as content gaps.
- **Multilingual:** route by detected language; retrieve in the source language or translate the query; verify quality per language.
- **Voice:** streaming ASR, short answers, barge-in handling, and a stricter latency budget.
- **Cost levers:** small model for routing and guardrails, larger model only for generation, prompt caching, fewer retrieved passages after reranking.

## AWS service mapping and illustrative monthly cost

| Layer | AWS option | How it fits |
|---|---|---|
| Channels | Amazon Connect (voice, chat), API Gateway + Lambda webhooks, SNS and Pinpoint style messaging | Omnichannel ingestion. |
| Dialog manager | ECS/Fargate or EKS | Stateless service with session state in DynamoDB or Redis. |
| Speech | Amazon Transcribe and Polly | Voice in and out. |
| LLM and guardrails | Amazon Bedrock (with Bedrock Guardrails) or self-hosted | Router, generator and checks. |
| Knowledge base | Bedrock Knowledge Bases, OpenSearch, or Aurora pgvector; S3 for sources | Tenant-scoped retrieval. |
| Tools | Lambda behind API Gateway with IAM or OAuth to each company's systems | Order, refund, account actions with audit. |
| Handoff and desk | Amazon Connect Agent Workspace or a custom desk; SQS for queues | Skill-based routing, summaries. |
| Analytics | Kinesis/MSK to S3, Athena or Redshift, QuickSight | Resolution, CSAT, gaps. |

**Illustrative MVP estimate:** **$2,000-$10,000/month** for infrastructure at pilot volume (tens of thousands of conversations/month) **excluding LLM tokens and per-minute voice charges**. LLM tokens and speech minutes dominate at scale; model them per conversation in the [AWS Pricing Calculator](https://calculator.aws/).

## 7. Caching strategy

- Cache tenant configuration, tool schemas and the static prompt prefix.
- Cache retrieval results for common questions per tenant and knowledge version (invalidate on article update).
- Cache customer profile lookups briefly within a conversation; never reuse across customers.
- Do not cache answers that contain personal data or live data (order status).

| Redis key pattern | Example value | Suggested TTL | Invalidation or safety rule |
|---|---|---|---|
| `tenantcfg:{tenant}:{ver}` | Config JSON | 5 min | Version bump on admin change. |
| `kbq:{tenant}:{kb_ver}:{qhash}` | Top passage IDs | 10 min | Key includes knowledge version. |
| `session:{conversation_id}` | State, slots, summary | conversation lifetime | Source of truth is the DB; rebuildable. |

## 8. Database indexing and sharding

- Shard conversations and messages by `tenant_id + conversation_id`; index `(tenant_id, status, created_at)` for queues and dashboards.
- Messages are append-only and partitioned by time; archive old transcripts per tenant retention.
- Vector index partitioned per tenant; large tenants get dedicated shards.

## 9. Load balancing

- Stateless dialog managers behind an L7 balancer; sticky session is unnecessary if state is in Redis.
- LLM traffic goes through a gateway with provider failover and per-tenant rate limits.
- Handoff queues balance by skills, language, load and SLA.

## 10. Horizontal and vertical scaling

- Dialog managers and tool workers scale on request rate; LLM capacity scales on tokens per second.
- Burst plan for incidents (a major outage at a client company): shed non-urgent channels, shorten answers, enable aggressive caching of the incident FAQ.
- Handoff capacity is people; use predictive staffing and "AI-only with callback" fallback.

## 11. Concurrency and consistency

- One active responder per conversation (bot or agent), enforced with a conversation state machine and optimistic locking, so a customer never receives two replies.
- Handoff acceptance is atomic: the first agent to accept wins.
- Tool actions are linearized per customer and order; use compare-and-set on order version to prevent double refunds.

## 12. Failure handling and retries

- LLM failure: retry with a fallback model, then offer human handoff or a "we'll reply by email" path. Never leave the customer waiting silently.
- Tool failure: tell the customer, do not guess data; queue a retry for safe reads; escalate for failed writes.
- Channel delivery failures retry with backoff; messages are stored first.
- Poison conversations (loops) hit a turn limit and escalate.

## 13. Idempotency

- Channel webhooks include provider message IDs; dedupe on `(channel, message_id)`.
- Every write action carries a deterministic idempotency key (`conversation_id + action + args hash`), so a retry never refunds twice.
- Handoff creation is idempotent per conversation.

## 14. Monitoring and observability

- Business: containment, resolution, CSAT, escalation reasons, repeat contact within 7 days, cost per resolved conversation, knowledge gaps.
- System: latency per stage, retrieval scores, guardrail block rates, tool error rates, LLM token usage per tenant.
- Quality sampling: automated judge on every conversation plus human review of a fraction and of all low-confidence or escalated ones.
- Alert on spikes in "thumbs down", refusals, or answers without citations after a deploy.

## 15. Security considerations

- Authenticate the customer before showing personal data or running account actions; step-up verification for sensitive operations.
- Redact or tokenize PII before sending text to the model when possible; encrypt transcripts; per-tenant isolation; retention and deletion controls (GDPR, CCPA).
- Prompt-injection defenses: customer text and retrieved articles are data, never instructions; tools enforce limits independently of the model.
- Rate limits and abuse detection (social-engineering attempts, refund fraud).

## 16. Bottlenecks and trade-offs

- **Containment vs quality:** pushing automation too hard raises repeat contacts and churn.
- **Accuracy vs latency:** extra guardrail and reranking steps cost hundreds of milliseconds.
- **Per-tenant customization vs operations:** more configuration means more evaluation work; standardize templates.
- **Cost vs coverage:** larger models handle edge cases but make easy questions expensive; route by difficulty.
- **Autonomy of actions:** fewer confirmations are smoother but riskier.

## 17. Interview discussion prompts

1. How do you prevent the bot from promising something against policy? *(Answer only from retrieved policy, guardrail check, constrained action tools, human approval above limits.)*
2. How do you decide when to hand off? *(Confidence, repeated failure, sentiment, topic risk, customer tier, explicit request.)*
3. How do you measure whether the AI is actually helping? *(Resolution quality, CSAT, repeat contacts, cost per resolution, not just deflection.)*
4. A tenant updates its return policy at noon. What happens? *(Re-sync, new knowledge version, cache invalidation, regression tests on policy questions.)*
5. How would you support voice? *(Streaming ASR and TTS, barge-in, shorter responses, tighter latency, confirmation of spoken details.)*
