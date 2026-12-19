# AI System Design Interview Questions

Ten system design questions that are reported again and again in recent FAANG and AI-company interview loops (Google, Meta, Amazon, Microsoft, Apple, OpenAI, Anthropic and similar). Each guide follows the same 17-section format as the 30 classic questions in [../questions/](../questions/), and adds a **Reported in interviews at** line, an **AI-specific deep dive**, and short answer hints for the discussion prompts.

| # | Question | Core ideas |
|---:|---|---|
| 1 | [ChatGPT / LLM Chat Service](01-chatgpt-llm-chat-service.md) | Streaming, KV cache, continuous batching, conversation storage |
| 2 | [LLM Inference Serving Platform](02-llm-inference-serving-platform.md) | Prefill/decode split, paged KV cache, autoscaling on tokens/s |
| 3 | [Enterprise RAG System](03-enterprise-rag-system.md) | Chunking, hybrid retrieval, reranking, ACL-aware search |
| 4 | [AI Agent Platform](04-ai-agent-platform.md) | Durable orchestration, tool gateway, sandbox, human approval |
| 5 | [AI Coding Assistant (Copilot-style)](05-ai-coding-assistant.md) | Fill-in-the-middle, latency budget, repo index, acceptance rate |
| 6 | [AI Customer Support Assistant](06-ai-customer-support-assistant.md) | Grounded answers, tool actions, escalation, evaluation |
| 7 | [Short-Video Recommendation System](07-short-video-recommendation-system.md) | Retrieval, ranking, re-ranking, feedback loop, cold start |
| 8 | [Semantic Search / Vector Database](08-semantic-search-vector-database.md) | HNSW, DiskANN, PQ, filtered ANN, sharding, hybrid search |
| 9 | [Distributed LLM Training Platform](09-llm-training-platform.md) | 3D parallelism, checkpointing, failures, MFU, data pipeline |
| 10 | [LLM Gateway (Multi-Provider)](10-llm-gateway.md) | Token-aware rate limits, routing, failover, caching, cost control |

## How to use these guides

1. Read the **requirements and estimation** sections first and redo the arithmetic yourself; interviewers care more about how you size the system than the final numbers.
2. Redraw the **architecture diagram** from memory, then walk the numbered data flow out loud.
3. Practice the **"Algorithms to explain"** and **"AI-specific deep dive"** sections as 2-minute talks.
4. Finish with the **discussion prompts**; they are the follow-up questions interviewers actually ask.

## A reusable framework for any AI system design question

1. **Clarify the product:** users, scale, latency target, quality bar, what the model must never do.
2. **Split the system:** online request path, offline data and training path, evaluation and feedback loop.
3. **Estimate:** requests, tokens, GPUs or vector memory, storage, cost. State every assumption.
4. **Pick the model strategy:** hosted API vs self-hosted, big vs small model, retrieval vs fine-tuning.
5. **Design for failure:** timeouts, fallbacks, provider outages, degraded modes, human escalation.
6. **Evaluate and monitor:** offline eval sets, online metrics, drift, safety, cost per request.
7. **Secure it:** data access, prompt injection, PII, tenant isolation, audit trails.

## Notes

- Numbers are illustrative FAANG-style planning targets, not measurements from any company.
- Diagrams in [diagrams/](diagrams/) are generated SVGs; the numbers on the arrows match the "Step-by-step data flow" in each guide.
- The question list was chosen from public interview-prep sources and candidate reports (callsphere.ai, tryexponent.com, igotanoffer.com, kdnuggets.com, datatalks.club, teamblind.com). Question frequency changes, so treat the list as a strong starting set, not a guarantee.
