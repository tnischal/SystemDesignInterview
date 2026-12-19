# Design an AI Agent Platform (LLM That Takes Actions)

**Difficulty:** Hard

**Reported in interviews at:** Anthropic, OpenAI, Google, Salesforce ("architect an agent system: loop, tools, memory, orchestration, safety"), Scale AI, Sierra, Glean. Exponent lists "design safeguards for an AI system that can take actions on behalf of a user" among 2026 questions.

> **Scale note:** The numbers below are illustrative targets based on public-scale patterns, not confidential company measurements. Agent runs vary enormously in length; always ask how many steps and how long a run lasts.

## 1. Functional requirements

- A user or a trigger (schedule, webhook, email) gives an agent a goal; the agent **plans, calls tools, observes results and repeats** until done or blocked.
- Tools include search, code execution, internal APIs, email, calendar and ticketing. Developers register tools with typed schemas.
- Long-running runs can **pause, resume, be cancelled and be inspected** step by step.
- Risky actions (send money, send external email, delete data) require **human approval**; low-risk actions run automatically.
- Memory: short-term (run context) and long-term (user preferences, past outcomes).
- Every action is auditable and replayable.

## 2. Non-functional requirements

- **Reliability:** a run survives worker crashes and deploys (durable state, resume from the last checkpoint).
- **Safety:** least privilege, policy checks before every side effect, sandboxed code execution, budget limits (steps, tokens, dollars, time).
- **Latency:** each LLM step 1-5 s; the platform adds under 100 ms overhead per step.
- **Scale:** tens of thousands of concurrent runs; thousands of tool executions per second.
- **Cost control:** token and tool budgets per run, per user and per tenant.

## 3. Back-of-the-envelope estimation

| Metric | Estimate |
|---|---:|
| Runs/day | 10M |
| Average run rate | 116 runs/s |
| LLM calls per run | 8 |
| LLM calls/day | 80M (926/s average) |
| Tool calls per run | 6 |
| Average run duration | 45 s (long tail up to hours) |
| Concurrent runs, average / peak (4x) | 5,200 / 20,800 |
| Average LLM input per call (grows as context accumulates) | 6,000 tokens |
| LLM input tokens/day | 480B |
| Checkpoint per step | 20 KB |
| Checkpoint storage/day | 1.6 TB (8 steps x 20 KB x 10M) |
| Sandbox sessions/day (30% of tool calls run code) | 18M |
| Audit events/day | about 200M at 500 B = 100 GB |

## Calculation walkthrough

1. **Concurrency (Little's law):** 116 runs/s x 45 s = 5,200 runs in flight on average. Most are *waiting* (LLM or tool latency), so workers must be async; one worker can hold thousands of runs.
2. **LLM calls:** 10M x 8 = 80M calls/day = 926/s average. Peak 4x = 3,700 calls/s.
3. **Context growth is the cost trap:** every step re-sends the whole transcript. A 10-step run with 1,000 new tokens per step sends 1k + 2k + ... + 10k = 55k input tokens, not 10k. Prompt caching and observation truncation are mandatory.
4. **State:** checkpoint after each step so that any worker can resume; 1.6 TB/day is manageable in a key-value store if retained 30 days (48 TB) and then archived.
5. **Budget per run:** if a run is allowed 50k tokens and the blended price is $5 per million, the ceiling is about $0.25 per run, which is how a runaway loop is bounded.

**Sensitive multipliers:** steps per run, context growth, share of runs that need a sandbox or human approval.

## 4. API design

- `POST /v1/runs` with `{agent_id, input, budget{max_steps, max_tokens, max_seconds, max_cost}, idempotency_key}` returns `run_id` and state.
- `GET /v1/runs/{id}` (state, steps, cost), `GET /v1/runs/{id}/events` (SSE of steps), `POST /v1/runs/{id}/cancel`.
- `POST /v1/runs/{id}/approvals/{approval_id}` with `{decision: approve|reject|edit, edited_args}`.
- `POST /v1/tools` registers a tool (name, JSON schema for arguments, risk tier, auth type, timeout).
- `POST /v1/agents` defines an agent (system prompt, allowed tools, model, default budget, memory scope).

## 5. Database schema design

```sql
CREATE TABLE runs (
  run_id UUID PRIMARY KEY, tenant_id UUID NOT NULL, user_id UUID NOT NULL,
  agent_id UUID NOT NULL, state TEXT NOT NULL,   -- queued, running, waiting_approval, waiting_tool, done, failed, cancelled
  budget JSONB NOT NULL, spent JSONB NOT NULL DEFAULT '{}',
  idempotency_key TEXT, created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, idempotency_key)
);
CREATE TABLE run_steps (
  run_id UUID NOT NULL, step_no INT NOT NULL,
  kind TEXT NOT NULL,                -- llm_call, tool_call, approval, observation
  request JSONB, response JSONB, tokens_in INT, tokens_out INT,
  started_at TIMESTAMPTZ, finished_at TIMESTAMPTZ, status TEXT,
  PRIMARY KEY (run_id, step_no)
);
CREATE TABLE approvals (
  approval_id UUID PRIMARY KEY, run_id UUID NOT NULL, step_no INT NOT NULL,
  action JSONB NOT NULL, risk_tier TEXT NOT NULL, status TEXT NOT NULL,
  decided_by UUID, decided_at TIMESTAMPTZ
);
CREATE TABLE tools (
  tool_id TEXT PRIMARY KEY, schema JSONB NOT NULL, risk_tier TEXT NOT NULL,
  auth_kind TEXT NOT NULL, timeout_ms INT NOT NULL, version INT NOT NULL
);
```

Long-term memory lives in a vector store keyed by `(tenant_id, user_id)`. The step table is an **append-only event log**, so state can be rebuilt by replay.

## 6. High-level architecture

```text
User/trigger -> Agent API -> Orchestrator (durable state machine) <-> LLM planner
                                  |-> Policy engine -> [Human approval]
                                  |-> Tool gateway -> sandbox / external APIs (scoped credentials)
                                  |-> Run state, memory, audit log
```

![AI agent platform architecture](diagrams/04-ai-agent-platform.svg)

### Step-by-step data flow

1. **Start.** A request creates a run with a budget and an idempotency key. **Typical time:** 10-30 ms.
2. **Schedule.** The API validates the agent definition and enqueues the run; an orchestrator worker picks it up and loads state. **Typical time:** 10-50 ms.
3. **Plan.** The orchestrator builds the prompt (instructions, allowed tool schemas, memory, history) and asks the LLM for the next action. **Typical time:** 1-5 s.
4. **Decide.** The model returns either a final answer or a structured tool call; arguments are validated against the tool's JSON schema.
5. **Check policy.** Before any side effect, the policy engine evaluates the action: allow, deny or ask, using the tool's risk tier, the user's permissions, the run's remaining budget and argument rules (for example, payment amount over a limit). **Typical time:** 2-10 ms.
6. **Ask a human (if needed).** The run moves to `waiting_approval` and is parked with no worker held; the user gets a push, Slack or email with the exact action. **Typical time:** seconds to days.
7. **Resume.** The decision (possibly with edited arguments) is recorded and the run is re-queued.
8. **Approve and dispatch.** The policy engine passes the action to the tool gateway.
9. **Execute.** The gateway fetches a short-lived scoped credential, runs the tool with a timeout (code runs in a no-network microVM sandbox; APIs are called with the user's delegated token), and normalizes the result. **Typical time:** 50 ms to 30 s.
10. **Observe.** The result is checked, truncated and size-limited, then returned to the orchestrator as an observation (marked as untrusted data).
11. **Checkpoint and repeat.** The step, cost and state are appended to the log, memory is updated, an audit event is emitted, and the loop returns to step 3 until done, failed or out of budget.

## Algorithms to explain in an interview

### 1. The agent loop as a durable state machine

Treat each run as a workflow, not a long-lived process. After every step, persist state; any worker can continue from the log.

**Workflow:** (1) Load run and last checkpoint. (2) Execute one step (LLM call or tool call). (3) Append the result atomically with the new state. (4) Re-enqueue or finish. **Pros:** survives crashes and deploys; enables pause, replay and debugging. **Cons:** extra storage and serialization; must make steps idempotent. **Use when:** runs last more than a few seconds or involve side effects. (Compare with the workflow engine design in the main questions folder.)

### 2. Policy engine with risk tiers

Classify tools as **read-only**, **reversible write**, **irreversible or external** and **privileged**. Default rules: read-only auto-allow; reversible auto-allow within budget and logged; irreversible require approval; privileged are denied unless explicitly granted. Policies are code or data evaluated outside the model, so a prompt injection cannot rewrite them.

### 3. Budgeting and loop detection

Cap steps, tokens, wall time and cost; detect repeated identical tool calls and no-progress loops; on budget exhaustion return a partial result with a clear reason instead of silently continuing.

### 4. Context management

Keep the transcript bounded: truncate large observations, summarize old steps, store big artifacts (files, tables) in object storage and pass references. Use prompt caching for the stable prefix (instructions and tool schemas).

### 5. Sandboxed code execution

Run model-written code in a microVM (Firecracker) or gVisor container with no network by default, read-only base image, CPU, memory and time limits, an ephemeral filesystem and egress only through an allow-listed proxy.

## AI-specific deep dive

- **Agent questions are risk-management questions.** Say it explicitly, then design the human fallback: confidence thresholds, escalation, approval UX showing exact arguments.
- **Prompt injection is the main threat.** Anything read from the web, email or files is untrusted. Keep a strict separation: the LLM reasons, the orchestrator controls flow, the policy engine governs, the sandbox executes. Tools that read untrusted data and tools that can exfiltrate data should not both be available in one run without approval (the "lethal trifecta" idea: private data + untrusted content + external communication).
- **Evaluation:** task success rate on scenario suites, step efficiency, cost per success, rate of policy blocks and human overrides; replay recorded runs against new prompts or models before rollout.
- **Reliability tactics:** typed tool schemas with validation and repair retries, deterministic tools where possible, smaller models for routing and summarizing, and "plan then act" for expensive tasks.
- **Multi-agent designs** add coordination cost; start with one agent plus tools and justify each added agent.

## AWS service mapping and illustrative monthly cost

| Layer | AWS option | How it fits |
|---|---|---|
| API and auth | API Gateway or ALB + Cognito | Run creation, approvals, tool registry. |
| Orchestration | AWS Step Functions (Standard) or Temporal on ECS/EKS | Durable state machine; waits for human approval cheaply. |
| Workers | ECS Fargate or Lambda | Async step executors (LLM and tool calls). |
| LLM | Amazon Bedrock (including Bedrock Agents and AgentCore) or self-hosted | Planner and summarizer models. |
| Run state and steps | DynamoDB | Append-only step log, run table with conditional writes. |
| Queues and events | SQS, EventBridge, MSK | Run queue, approval events, audit stream. |
| Sandbox | Lambda or Fargate with isolation, or Firecracker on EC2 bare-metal | Code execution. |
| Secrets | AWS Secrets Manager + STS short-lived credentials | Scoped tool credentials. |
| Memory | OpenSearch Serverless or Aurora pgvector | Long-term vector memory. |
| Audit | Kinesis Firehose to S3 (Object Lock) + Athena | Immutable audit trail. |

**Illustrative MVP estimate:** **$1,500-$8,000/month** for orchestration, state, queues and sandboxes at pilot volume (about 10k-100k runs/month) **excluding LLM tokens**; tokens usually dominate and scale with steps per run. Check the [AWS Pricing Calculator](https://calculator.aws/) for Step Functions state transitions, which can become a significant line at high step counts.

## 7. Caching strategy

- Prompt cache for instructions and tool schemas (cuts input cost and latency on every step).
- Cache idempotent, read-only tool results briefly per run (same search query twice).
- Cache tool definitions and policy rules with version keys.
- Never cache results of writes or anything permission-scoped across users.

| Redis key pattern | Example value | Suggested TTL | Invalidation or safety rule |
|---|---|---|---|
| `toolres:{run}:{tool}:{argshash}` | JSON result | 5 min | Only for tools flagged read-only and deterministic. |
| `tooldef:{tool}:{version}` | Schema | 10 min | Version in key. |
| `budget:{run}` | Counters (steps, tokens, cost) | run lifetime | Atomic increments; authoritative copy in the run table. |

## 8. Database indexing and sharding

- Partition runs by `tenant_id` and steps by `run_id`; one run's steps stay together.
- Index runs on `(tenant_id, state, created_at)` for dashboards and on `(user_id, created_at)`.
- Archive completed runs older than 30 days to S3; keep audit records per compliance policy.

## 9. Load balancing

- Orchestrator workers pull from queues (pull-based balancing); separate queues per priority and per tenant tier to prevent noisy neighbors.
- LLM calls go through a gateway that load-balances across providers and enforces rate limits (see the LLM gateway design).
- Sandbox pool with pre-warmed microVMs to hide start-up time.

## 10. Horizontal and vertical scaling

- Workers scale on queue depth and age of the oldest message; because runs are mostly waiting, concurrency per worker is high.
- Sandbox capacity scales independently and is the most expensive per-step component.
- State store scales by partition; approvals and long waits cost almost nothing because no worker is held.

## 11. Concurrency and consistency

- **One active step per run:** a lease or conditional write on `(run_id, step_no)` prevents two workers from executing the same step.
- Step results are appended with a condition on the expected previous step number (optimistic concurrency).
- Approvals are linearized per run; a rejected or expired approval moves the run to a defined state, never "unknown".

## 12. Failure handling and retries

- Worker crash: the lease expires and another worker resumes from the last checkpoint.
- Tool call timeouts are classified as **retry-safe** (reads, idempotent writes with keys) or **ambiguous** (non-idempotent write; check the external system before retrying, or ask a human).
- LLM errors: retry with backoff, fall back to another model; malformed tool calls get one or two repair attempts with the validation error in context.
- Dead-letter queue for runs that exceed retries, with an operator console to resume or cancel.

## 13. Idempotency

- Run creation uses a client idempotency key.
- Each tool call gets a deterministic `call_id = hash(run_id, step_no)` sent to external APIs that support idempotency keys, so a retry after a crash does not send the email twice.
- Approvals are idempotent by `approval_id`.

## 14. Monitoring and observability

- Per-run trace tree: every LLM call, tool call, policy decision and approval with latency, tokens and cost.
- Metrics: success rate, steps per run, cost per run, policy block rate, approval latency, sandbox start time, loop-detection triggers.
- Alerts on cost anomalies (spend per tenant per hour), stuck runs and error spikes per tool.
- Replay UI for debugging: re-run a recorded trace against a new prompt in dry-run mode (tools stubbed).

## 15. Security considerations

- **Least privilege:** each tool call uses a short-lived credential scoped to that user and action; agents never see long-lived secrets.
- Egress control and allow-lists for the sandbox and for HTTP tools; block access to cloud metadata endpoints.
- Validate and encode tool arguments (SQL, shell, URLs) as untrusted input from a model.
- Per-tenant isolation of memory and logs; encrypt at rest; retention rules for transcripts.
- Immutable audit log of who approved what and what the agent actually did.

## 16. Bottlenecks and trade-offs

- **Autonomy vs safety:** more approvals reduce risk and user value; tier by risk and let users raise limits explicitly.
- **Latency vs reliability:** checkpointing every step costs milliseconds but makes recovery trivial.
- **Cost growth** from repeated context; mitigate with caching, truncation and summaries.
- **Determinism:** the model is probabilistic, so make everything around it deterministic and replayable.
- **Single vs multi-agent:** more agents mean more tokens, more failure modes and harder debugging.

## 17. Interview discussion prompts

1. How do you stop an agent from emailing the wrong person because of a malicious document? *(Untrusted-data handling, policy engine, approval for external sends, least-privilege tools.)*
2. What happens if a worker dies after calling a payment API but before saving the result? *(Idempotency key on the call, reconcile with the provider, mark ambiguous steps for review.)*
3. How do you test an agent? *(Scenario suites, trace replay, simulated tools, regression thresholds on success and cost.)*
4. How do you cap cost? *(Budgets per run, user and tenant; loop detection; smaller models for routing.)*
5. When would you not use an agent? *(When a fixed workflow or a single LLM call meets the need; agents add risk and cost.)*
