# Design a Distributed LLM Training Platform

**Difficulty:** Hard

**Reported in interviews at:** OpenAI ("an efficient system for training an LLM under compute and data constraints"), Robinhood ("a highly distributed training system"), Meta, Google and AI-infrastructure teams. Even for non-ML roles it tests whether you can reason about failures, networks and throughput at scale.

> **Scale note:** The numbers below are illustrative targets based on public hardware specs and published training reports, not confidential measurements. Always state the model size, token count, GPU type and utilization you assume.

## 1. Functional requirements

- Train a transformer language model (for example 70B parameters on 15T tokens) across thousands of GPUs.
- Prepare, version and stream training data (filtering, deduplication, tokenization, mixture control).
- Support data, tensor and pipeline parallelism plus sharded optimizer state, configured per experiment.
- **Checkpoint** regularly and **resume exactly** after any failure (weights, optimizer, data position, random state).
- Run evaluations during training, track metrics, and detect divergence early.
- Provide an experiment registry: configs, code versions, datasets, results, lineage.
- Hand finished checkpoints to post-training (SFT, preference tuning, safety evaluation).

## 2. Non-functional requirements

- **Throughput:** maximize **MFU** (model FLOPs utilization); 35-45% is a strong result at scale.
- **Resilience:** at this scale hardware fails every few hours; the system must restart in minutes with little lost work.
- **Reproducibility and determinism:** the same data order and seeds after a restart; versioned data and code.
- **Efficiency:** topology-aware placement, overlap of communication and compute, no idle GPUs.
- **Security:** training data and weights are the most valuable assets.
- **Cost visibility:** every GPU-hour is attributed to an experiment.

## 3. Back-of-the-envelope estimation

| Metric | Estimate |
|---|---:|
| Parameters (N) / training tokens (D) | 70B / 15T |
| Training compute (6 x N x D) | 6.3 x 10^24 FLOPs |
| H100 dense BF16 peak | about 989 TFLOPs per GPU |
| Assumed MFU | 40% (about 396 TFLOPs effective) |
| GPU-hours | about 4.4M |
| Time on 8,192 GPUs / 16,384 GPUs | about 22.5 days / 11.2 days |
| Cost at an assumed $3 per GPU-hour | about $13M |
| Global batch (4,096 sequences x 4,096 tokens) | about 16M tokens |
| Optimizer steps / step time (8,192 GPUs) | about 940k / about 2.1 s |
| Parallelism plan | tensor 8 x pipeline 4 x data 256 = 8,192 GPUs |
| Training state per parameter (BF16 weights, FP32 master, Adam m and v, BF16 grads) | 16 bytes, 1.1 TB total |
| Checkpoint (weights + optimizer, no grads), 14 bytes per parameter | about 980 GB |
| Data per GPU rank per checkpoint (8,192 shards) | about 120 MB |
| Tokenized data size (15T tokens x 4 B) | about 60 TB (raw crawl before filtering maybe 10x) |
| Data loading rate | 7.7M tokens/s = about 31 MB/s cluster-wide |
| Gradient traffic per GPU per step (bf16, ring all-reduce about 2x) | about 8.8 GB, about 34 Gbps if overlapped over 2.1 s |
| Failure rate (Llama 3 reported about 419 unexpected interruptions in 54 days on 16k GPUs) | about 1 per 3 hours at 16k GPUs |

## Calculation walkthrough

1. **Compute budget:** training FLOPs are about 6 x parameters x tokens (2 for the forward pass, 4 for the backward pass): 6 x 70e9 x 15e12 = 6.3e24.
2. **Time:** FLOPs / (GPUs x peak x MFU) = 6.3e24 / (8,192 x 989e12 x 0.40) = about 1.94M seconds = 22.5 days. Doubling GPUs halves time only if the network keeps efficiency up.
3. **Memory per GPU:** mixed-precision Adam needs 16 bytes per parameter = 1.12 TB. Sharding across tensor (8) and pipeline (4) = 32-way model parallelism leaves about 35 GB per GPU before optimizer sharding across data-parallel ranks; with ZeRO-1 or FSDP the optimizer state shrinks further, leaving room for activations (use activation checkpointing).
4. **Step time:** 940k steps in 22.5 days means about 2.1 s per step; each GPU processes about 2,000 tokens per step. Communication must hide inside that window.
5. **Data is not the bottleneck for text:** 7.7M tokens/s x 4 B = 31 MB/s for the entire cluster. The data problem is **quality, deduplication and determinism**, not bandwidth (multimodal data changes this).
6. **Failures dominate operations:** at one interruption per 3 hours, a 30-minute checkpoint interval loses about 15 minutes of work plus a 10-minute restart per failure, about 14% of wall time. Checkpointing every 10 minutes asynchronously with a 5-minute restart cuts this to about 6%. **Effective training time ratio** is the metric to optimize.

**Sensitive multipliers:** MFU, failure rate, checkpoint interval, restart time, GPU count.

## 4. API design

- `POST /v1/experiments` with `{name, model_config, dataset_manifest, parallelism{tp,pp,dp}, hyperparams, seed, code_ref}`.
- `POST /v1/runs` (start or resume from a checkpoint), `POST /v1/runs/{id}/stop`, `GET /v1/runs/{id}/metrics` (loss, grad norm, MFU, tokens per second).
- `GET /v1/runs/{id}/checkpoints`, `POST /v1/checkpoints/{id}/evaluate`, `POST /v1/checkpoints/{id}/promote`.
- `POST /v1/datasets` (manifest with shard URIs, hashes, mixture weights, version), `GET /v1/datasets/{id}/lineage`.
- Admin: `GET /v1/cluster/nodes`, `POST /v1/cluster/nodes/{id}/cordon`.

## 5. Database schema design

```sql
CREATE TABLE datasets (
  dataset_id UUID PRIMARY KEY, name TEXT NOT NULL, version INT NOT NULL,
  manifest_uri TEXT NOT NULL,         -- list of shard files, token counts, content hashes
  token_count BIGINT, mixture JSONB,  -- {"web":0.55,"code":0.2,"books":0.1,...}
  filters JSONB, created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (name, version)
);
CREATE TABLE experiments (
  experiment_id UUID PRIMARY KEY, name TEXT NOT NULL, model_config JSONB NOT NULL,
  dataset_id UUID REFERENCES datasets(dataset_id), parallelism JSONB NOT NULL,
  hyperparams JSONB NOT NULL, code_commit TEXT NOT NULL, seed BIGINT NOT NULL
);
CREATE TABLE runs (
  run_id UUID PRIMARY KEY, experiment_id UUID NOT NULL, attempt INT NOT NULL,
  state TEXT NOT NULL,                -- queued, running, restarting, failed, completed
  started_from_checkpoint UUID, gpu_count INT, started_at TIMESTAMPTZ, ended_at TIMESTAMPTZ
);
CREATE TABLE checkpoints (
  checkpoint_id UUID PRIMARY KEY, run_id UUID NOT NULL, step BIGINT NOT NULL,
  tokens_seen BIGINT NOT NULL, uri TEXT NOT NULL, size_bytes BIGINT,
  data_cursor JSONB NOT NULL,         -- shard, offset, epoch, sampler state
  rng_state_uri TEXT, validated BOOLEAN DEFAULT false, created_at TIMESTAMPTZ
);
CREATE TABLE node_health_events (
  node_id TEXT, ts TIMESTAMPTZ, kind TEXT, detail JSONB, action TEXT   -- ecc, xid, nccl_timeout, thermal, straggler
);
```

High-frequency metrics (loss per step) go to a time-series store, not to this database.

## 6. High-level architecture

```text
Data lake -> data pipeline -> tokenized, versioned shards -> trainers (GPU cluster, 3D parallel)
Job controller (gang scheduling, restarts) + health monitor (cordon/replace nodes)
Trainers -> checkpoints (NVMe then S3) -> eval harness -> metrics -> post-training
```

![Distributed LLM training platform architecture](diagrams/09-llm-training-platform.svg)

### Step-by-step data flow

1. **Prepare data.** Batch jobs (Spark or Ray) filter low-quality text, remove duplicates (MinHash LSH plus exact), scrub PII, remove benchmark contamination and tokenize. **Typical time:** days for the full corpus, done offline.
2. **Version data.** Output is sharded, tokenized files with a manifest (hashes, token counts, mixture weights); every training run points at an immutable dataset version. **Typical time:** minutes to publish.
3. **Stream batches.** Each data-parallel rank reads its assigned shards with a deterministic sampler (shard order and offsets derived from seed and step), prefetching from S3 to local NVMe. **Typical time:** hidden by prefetch.
4. **Launch.** The job controller gang-schedules all nodes at once on a topology-aware placement (nodes under the same fabric block), starts one process per GPU and initializes communication groups. **Typical time:** 2-10 minutes.
5. **Train.** Each step: forward and backward across pipeline stages with tensor-parallel all-reduces on NVLink, gradient reduce-scatter and all-gather across data-parallel replicas on the InfiniBand/EFA fabric overlapped with compute, then the optimizer update. Every 10-30 minutes ranks write their shard of the checkpoint asynchronously to local NVMe, then upload to S3. **Typical time:** about 2 s per step; checkpoint stall under 10 s.
6. **Watch health.** Agents track GPU ECC and XID errors, temperature, link errors, NCCL timeouts, and per-rank step times to find stragglers. **Typical time:** continuous, seconds to detect.
7. **Recover.** On failure the controller cordons the bad node, swaps in a hot spare, kills the job and restarts every rank. **Typical time:** 3-10 minutes.
8. **Resume exactly.** Ranks load weights, optimizer state, RNG state and the data cursor from the last validated checkpoint, so the run continues as if nothing happened (up to the lost interval).
9. **Evaluate.** The eval harness runs benchmarks and held-out loss on new checkpoints in a separate small cluster so training is not slowed.
10. **Track.** Loss, gradient norm, learning rate, tokens per second and MFU stream to the metrics system; spike detectors alert or trigger rollback.
11. **Promote.** The best checkpoint is handed to post-training (supervised fine-tuning, preference optimization, safety evaluations).

## Algorithms to explain in an interview

### 1. 3D parallelism plus sharded optimizer

- **Data parallel (DP):** replicate the model, split the batch, all-reduce gradients. Simple, limited by memory.
- **Tensor parallel (TP):** split each layer's matrices across GPUs; needs very fast links, so keep within a node (NVLink).
- **Pipeline parallel (PP):** split layers into stages; micro-batches keep stages busy; the idle "bubble" shrinks with more micro-batches or interleaved schedules.
- **FSDP / ZeRO:** shard optimizer state (stage 1), gradients (2) and parameters (3) across DP ranks to save memory at the cost of extra communication.

**Rule of thumb:** TP within a node, PP across nodes, DP across the rest; choose the smallest model parallelism that fits memory, because communication costs grow with it.

### 2. Overlapping communication with compute

Start gradient reductions for early layers while later layers are still computing the backward pass; prefetch the next layer's parameters under FSDP. Good overlap is the difference between 25% and 45% MFU.

### 3. Fast, asynchronous, sharded checkpointing

Each rank writes only its shard (about 120 MB here) to local NVMe in seconds, training continues, and a background process uploads to S3 and validates checksums. A checkpoint becomes "valid" only after all shards are durable. Keep the last few plus periodic long-term ones.

### 4. Failure detection and elastic recovery

Use heartbeat and NCCL watchdog timeouts, health probes before and after each job start, a pool of hot spare nodes, and automatic restart. Straggler detection (compare per-rank step time) matters because one slow GPU slows all.

### 5. Deterministic, resumable data loading

Define the data order as a pure function of (seed, step, rank). Store the cursor in each checkpoint. After restart, the same examples appear in the same order, and no data is skipped or repeated. Mixture weights are applied by the sampler, not by changing files.

## AI-specific deep dive

- **Loss spikes and divergence:** monitor loss, gradient norm and weight norm; on a spike, skip the offending batches, roll back to an earlier checkpoint, or lower the learning rate. Keep gradient clipping and warm-up.
- **Silent data corruption:** a faulty GPU can produce wrong numbers without crashing; detect with cross-replica checks and periodic deterministic reference steps.
- **Scaling laws:** choose model size and tokens together for a compute budget; smaller models trained on more tokens are cheaper to serve (the "inference-aware" trade-off).
- **Data quality dominates:** classifiers for quality, deduplication, domain mixture, and decontamination against evaluation sets; run small proxy models to test data choices cheaply before the big run.
- **Evaluation:** loss on held-out domains, benchmark suites at fixed intervals, and safety and capability evaluations before release.
- **Smaller-scale variant:** for fine-tuning on a few GPUs, use LoRA or QLoRA, gradient checkpointing, mixed precision and a managed training service; the same checkpoint, data versioning and evaluation ideas apply.

## AWS service mapping and illustrative monthly cost

| Layer | AWS option | How it fits |
|---|---|---|
| Compute | Amazon EC2 P5/P5e/P6 UltraClusters (H100/H200/B200 class), Trn1/Trn2 (Trainium) | GPU or accelerator nodes with EFA networking, placed in a cluster placement group. |
| Capacity | EC2 Capacity Blocks for ML or reserved capacity | Guaranteed GPUs for fixed windows. |
| Orchestration and resilience | SageMaker HyperPod (Slurm or EKS) or self-managed Slurm/EKS | Gang scheduling, health checks, automatic node replacement. |
| Network | Elastic Fabric Adapter (EFA) | High-bandwidth, low-latency collectives (NCCL/OFI). |
| Storage | S3 (datasets, checkpoints) + FSx for Lustre (hot data, checkpoints) | High-throughput shared file system backed by S3. |
| Data processing | EMR/Spark, Glue, Ray on EKS | Filtering, dedupe, tokenization. |
| Tracking and metrics | SageMaker Experiments or MLflow, CloudWatch, Managed Prometheus/Grafana | Run metadata and live dashboards. |
| Eval and post-training | SageMaker training jobs or a smaller GPU pool | Isolated from the main run. |

**Illustrative cost:** a 1-GPU-node **fine-tuning pilot** can run **$2,000-$15,000/month**. A full 8,192-GPU, 22-day pretraining run is on the order of **$10M-$20M** in compute at typical on-demand or committed GPU-hour prices, plus storage and data processing; price it with the [AWS Pricing Calculator](https://calculator.aws/) and Capacity Blocks, because GPU pricing varies widely by instance, region and commitment.

## 7. Caching strategy

- **Data caching:** prefetch shards from S3 to local NVMe; keep a rolling window ahead of the training cursor; cache tokenized shards across restarts.
- **Compilation and kernel caches** (graph compilation, autotuning results) persisted so restarts do not re-tune for minutes.
- **Checkpoint tiers:** local NVMe (fast, short-lived) then S3 (durable).
- Never cache across dataset versions without the version in the key.

| Cache location | Content | Retention | Rule |
|---|---|---|---|
| Node NVMe | Next shards, latest checkpoint shard | hours | Evict by cursor position; verify hashes. |
| FSx for Lustre | Hot shards and recent checkpoints | days | Lazy-load from S3, export to S3. |
| Controller memory | Node health state, placement map | live | Rebuilt from agents on restart. |

## 8. Database indexing and sharding

- The metadata database is small; index runs by `(experiment_id, attempt)` and checkpoints by `(run_id, step)`.
- Training data is "sharded" as files: aim for 100 MB to 1 GB shards, shuffled across shards and within a shuffle buffer; assign shards to ranks by deterministic hash.
- Metrics use a time-series database partitioned by run, downsampled for long-term storage.

## 9. Load balancing

- There is no request load balancing; the equivalent is **placement and balance inside the job**: equal tokens per rank, balanced pipeline stages (equal layers or equal measured time), and topology-aware rank mapping so that heavy traffic stays on short network paths.
- Sequence packing keeps every micro-batch full length, avoiding padding waste and imbalance.
- Multi-job scheduling uses priorities, quotas and preemption policies across teams.

## 10. Horizontal and vertical scaling

- Scale out by adding data-parallel replicas (near-linear when the network keeps up); scale up with larger tensor or pipeline groups only when memory demands it.
- Larger global batches have limits (diminishing returns beyond the critical batch size), so more GPUs eventually need smarter parallelism, not just more replicas.
- Keep a **hot-spare pool** (about 2-5% of nodes) so a failure costs minutes instead of waiting for new capacity.

## 11. Concurrency and consistency

- Training is synchronous: all ranks must be in the same step; a slow or hung rank stalls everyone, hence aggressive health checks and timeouts.
- Checkpoints are written with a two-phase protocol: shards first, then an atomic manifest; readers only trust manifests marked complete.
- Only one run may own a given experiment attempt (lease in the controller) so two restarts cannot write to the same checkpoint path.

## 12. Failure handling and retries

- Detect (heartbeat, watchdog, ECC and link errors) then isolate (cordon the node) then replace (hot spare) then restart (all ranks from the last valid checkpoint).
- Retry restarts with backoff and a maximum count; repeated failure on the same step suggests bad data or code, so alert humans and skip the shard if configured.
- Network partitions or storage outages: training pauses safely; checkpoints written locally continue to upload later.
- Run a pre-flight burn-in (GEMM and all-reduce benchmarks) on every new node to catch weak hardware before it joins a job.

## 13. Idempotency

- Dataset builds are content-addressed (hash of inputs and code), so reruns produce identical versions.
- Checkpoint writes are idempotent by `(run_id, step)`; a repeated upload overwrites the same object with the same bytes.
- Evaluation jobs record the checkpoint ID and harness version so results are reproducible and not double-counted.

## 14. Monitoring and observability

- Training: loss, gradient norm, learning rate, tokens per second, MFU, step-time distribution per rank, communication time share.
- Hardware: GPU utilization and power, memory, temperature, ECC and XID errors, NVLink and fabric errors, NIC counters.
- Operations: time lost to failures, restart time, checkpoint duration, effective training time ratio.
- Alerts on loss spikes, NaNs, stragglers, and a falling MFU (often a network or placement problem).

## 15. Security considerations

- Control who can read raw data, tokenized data and weights; separate accounts and VPCs for training, strong IAM, KMS encryption, audit logs.
- Protect the supply chain: signed container images and pinned dependencies; no outbound internet from training nodes except approved mirrors.
- Data governance: license and consent tracking in the dataset manifest, PII removal, retention and deletion rules.
- Model weight exfiltration controls (egress limits, access reviews) because weights are the crown jewels.

## 16. Bottlenecks and trade-offs

- **Network:** all-reduce time and topology limit scaling; poor placement can cost double-digit MFU points.
- **Reliability vs speed:** frequent checkpoints reduce lost work and add I/O; async sharding makes this cheap.
- **Parallelism choice:** more tensor or pipeline parallelism fits larger models but adds communication and bubbles.
- **Large batch vs convergence:** very large global batches shorten wall time but may need more tokens or learning-rate tuning.
- **Spot vs reserved GPUs:** spot is cheaper but incompatible with long synchronous runs unless restart is very fast.
- **Build vs buy:** managed clusters (HyperPod) reduce operations; custom stacks can squeeze extra utilization.

## 17. Interview discussion prompts

1. How long will the run take? *(Show 6 x N x D, peak FLOPs, MFU, GPU count; state the assumptions.)*
2. What happens when one GPU out of 8,192 fails at 3 a.m.? *(Detect, cordon, hot spare, restart from the last checkpoint, minimal loss.)*
3. How do you decide the parallelism layout? *(Fit memory first, keep TP inside NVLink, minimize PP bubbles, scale DP for the rest.)*
4. The loss suddenly spikes. What do you do? *(Pause, inspect data and gradient norm, roll back, skip batches, adjust learning rate.)*
5. How would you design this with only 64 GPUs? *(Smaller model or fine-tuning, FSDP, LoRA, managed training, same data versioning and checkpoint discipline.)*
