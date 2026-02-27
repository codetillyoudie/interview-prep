# 90-Day Plan: AI Infrastructure & LLM Expertise for Staff/Principal Engineers

**Audience:** Staff or Principal engineers with strong backend and distributed systems background.  
**Goal:** Become expert-level in AI infrastructure, LLMs, and related advancements—enough to lead design, build production systems, and make informed trade-offs.

**How this plan uses your strengths:** Your experience with consistency, scaling, fault tolerance, and distributed data pipelines maps directly to training clusters, inference serving, and MLOps. This plan builds on that instead of starting from zero.

---

## Overview

| Phase | Days | Focus | Outcome |
|-------|------|--------|---------|
| **1. Foundations** | 1–30 | ML/LLM basics, infra concepts, first models | Speak the language; run and reason about models locally |
| **2. Deep dive** | 31–60 | Training infra, inference, RAG, fine-tuning | Design and implement production-grade AI components |
| **3. Expert & current** | 61–90 | Production systems, agents, multimodal, ecosystem | Lead AI infra decisions and stay current |

---

## Phase 1: Foundations (Days 1–30)

**Objective:** Solid mental model of how LLMs and AI infra work; no black boxes. Use your distributed-systems lens (data flow, bottlenecks, failure domains).

### Week 1 (Days 1–7): ML basics & transformer architecture

- **Concepts**
  - Supervised learning: loss, gradients, optimization (SGD, Adam). Think “distributed optimization” later.
  - Transformers: self-attention, multi-head attention, position encodings, decoder-only (GPT-style) vs encoder-decoder.
  - Tokenization: BPE, vocabulary size, context length and why it matters for memory and latency.
- **Leverage your background:** Compare attention to “query over a key-value store”; tokenization pipelines to ETL.
- **Resources**
  - [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (skim; focus on diagrams and equations).
  - Andrej Karpathy: [State of GPT](https://www.youtube.com/watch?v=bZQun8Y4L2A) or similar high-level LLM talk.
  - Jay Alammar: [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/).
- **Hands-on**
  - Run a small model locally (e.g., Llama 3.2 small or Phi-3 mini via Ollama or Hugging Face `transformers`).
  - Use Python notebook: load model, run inference, inspect tokenization and logits.
- **Checkpoint:** Explain in one page: input → tokenize → embedding → N layers (attention + FFN) → logits → decode. Draw the data flow.

### Week 2 (Days 8–14): LLM scaling and training at a high level

- **Concepts**
  - Scaling laws: loss vs compute/data/model size (Chinchilla, LLaMA-style).
  - Pretraining vs fine-tuning vs in-context learning (prompting).
  - Memory and compute: why LLMs are memory-bound; FLOPs vs memory bandwidth.
- **Leverage your background:** Map “training run” to a long-running distributed job; “checkpoint” to durable state; “data pipeline” to your existing ETL/batch systems.
- **Resources**
  - [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) (Kaplan et al.); [Chinchilla](https://arxiv.org/abs/2203.15556) (Hoffmann et al.).
  - Blog: [Efficient Memory Management for LLM Training](https://developer.nvidia.com/blog/) (search for “Megatron memory” or “activation checkpointing”).
- **Hands-on**
  - Read Megatron-LM or Hugging Face `accelerate`/`peft` docs: how data parallelism (DP), tensor parallelism (TP), pipeline parallelism (PP) are combined.
  - Optional: run a tiny fine-tuning example (e.g., LoRA on a 1B model) on a single GPU or free-tier Colab.
- **Checkpoint:** Write a one-pager: “How would I scale training from 1 GPU to 64 GPUs?” (data vs tensor vs pipeline parallelism and when each is the bottleneck).

### Week 3 (Days 15–21): Inference and serving

- **Concepts**
  - Decode step: autoregressive generation; KV-cache; why latency and throughput differ (time to first token vs tokens/sec).
  - Batching: continuous batching, dynamic batching; trade-off with latency.
  - Quantization: int8/int4, GPTQ/AWQ; accuracy vs memory and speed.
- **Leverage your background:** Inference server = stateless service + stateful cache (KV-cache); batching = your load balancer and request coalescing.
- **Resources**
  - [vLLM](https://github.com/vllm-project/vllm) and [SGLang](https://github.com/sgl-project/sglang) docs and blogs (PagedAttention, RadixAttention).
  - [Efficient Memory Management for LLM Serving with PagedAttention](https://arxiv.org/abs/2309.06180).
  - One blog on quantization (e.g., [LLM.int8()](https://arxiv.org/abs/2208.07339) or AWQ).
- **Hands-on**
  - Serve a 7B model with vLLM or SGLang: measure time to first token and throughput at different batch sizes.
  - Compare same model with and without quantization (e.g., AWQ); note memory and latency.
- **Checkpoint:** Design a “request path” for an inference API: from HTTP request to batched forward pass and back; where are the bottlenecks (network, CPU, GPU memory, GPU compute)?

### Week 4 (Days 22–30): Data and evaluation

- **Concepts**
  - Training data: quality, diversity, deduplication; data pipelines for pretraining and fine-tuning.
  - Evaluation: perplexity, benchmarks (MMLU, HumanEval, etc.), evals as “tests” for model behavior.
  - Basic safety and alignment: RLHF/DPO at a high level; why it matters for production.
- **Leverage your background:** Data pipeline = your event streams and batch jobs; evals = your integration and canary tests.
- **Resources**
  - LLaMA / Mistral data disclosure blogs; [Deduplication](https://arxiv.org/abs/2107.06499) (e.g. CCNet).
  - Hugging Face [Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) and what each benchmark measures.
- **Hands-on**
  - Run a small set of evals (e.g., with `lm-evaluation-harness` or a simple script) on a model you’re serving.
  - Sketch a “data flywheel” for your company: logs → annotations → fine-tuning → evals → deploy.
- **Checkpoint:** Document a “minimal production loop”: data ingestion → training/fine-tuning → eval → deployment → monitoring. Where would you add idempotency, retries, and backpressure?

---

## Phase 2: Deep dive (Days 31–60)

**Objective:** Design and implement training infra, inference clusters, RAG, and fine-tuning with production-grade trade-offs.

### Week 5 (Days 31–37): Distributed training in depth

- **Concepts**
  - Data parallelism: all-reduce, gradient accumulation, ZeRO (stage 1/2/3).
  - Tensor parallelism: splitting attention and FFN across GPUs; communication patterns.
  - Pipeline parallelism: micro-batches; bubble overhead; scheduling.
  - Combined 3D parallelism; when to use which.
  - Checkpointing: distributed checkpoints, resumable training.
- **Leverage your background:** Same concepts as distributed batch jobs—sharding, consensus, failure recovery.
- **Resources**
  - [Megatron-LM](https://github.com/NVIDIA/Megatron-LM) papers and docs; [DeepSpeed](https://www.deepspeed.ai/) tutorials.
  - [Efficient Large-Scale Language Model Training on GPU Clusters](https://arxiv.org/abs/2104.04473) (Megatron).
- **Hands-on**
  - Run multi-GPU training (real or simulated with `accelerate`) and profile: where is time spent (compute vs all-reduce vs loading)?
  - Sketch architecture for “training cluster as a platform”: job scheduler, data staging, checkpoint store, monitoring.
- **Checkpoint:** Propose a “training platform” for 8–64 GPUs: hardware topology, parallelism strategy, storage for data and checkpoints, and failure handling.

### Week 6 (Days 38–44): Inference at scale

- **Concepts**
  - Multi-node inference: tensor parallelism across nodes; load balancing and health checks.
  - Autoscaling: scale-to-zero vs warm pools; latency SLOs vs cost.
  - Caching: prompt caching, semantic caching; cache invalidation and consistency.
  - Multi-tenancy: isolation, quotas, fairness.
- **Leverage your background:** Same as scaling any stateful or semi-stateful service: sharding, replication, caching, capacity planning.
- **Resources**
  - vLLM distributed serving; TensorRT-LLM; OpenAI/Anthropic inference blog posts if available.
  - [Speculative decoding](https://arxiv.org/abs/2211.17192) and non-speculative batching (e.g. Orca).
- **Hands-on**
  - Deploy a 70B (or large) model with tensor parallelism across 2+ GPUs; measure latency and throughput.
  - Design an “inference tier”: when to use small vs large models; when to cache; how to do canary and rollback.
- **Checkpoint:** Write an “inference runbook”: how you’d add capacity, debug high latency, and handle a model update with zero downtime.

### Week 7 (Days 45–51): RAG and retrieval

- **Concepts**
  - RAG pipeline: chunking, embedding, vector store, retrieval, prompt construction, generation.
  - Embedding models: training vs off-the-shelf; dimensions and normalization.
  - Vector stores: approximate nearest neighbor (ANN); HNSW, IVF; consistency and freshness.
  - Chunking strategies: fixed vs semantic; overlap; impact on recall and latency.
- **Leverage your background:** RAG = read path (DB + cache) + optional write path (indexing); vector DB = another data store with different access pattern.
- **Resources**
  - [RAG survey](https://arxiv.org/abs/2312.10997) or similar; LangChain/LlamaIndex RAG docs (concepts, not necessarily the code).
  - One vector DB deep-dive (e.g., Milvus, pgvector, or Pinecone architecture).
- **Hands-on**
  - Build a minimal RAG: documents → chunks → embeddings → vector DB (e.g., Chroma or pgvector) → query → top-k → prompt → LLM → answer.
  - Experiment with chunk size and k; measure retrieval quality and latency.
- **Checkpoint:** Design RAG for “internal docs with frequent updates”: schema, indexing pipeline, consistency (eventual vs strong), and how you’d detect retrieval failures.

### Week 8 (Days 52–60): Fine-tuning and adaptation

- **Concepts**
  - Full fine-tuning vs parameter-efficient (LoRA, QLoRA, adapter layers): when and why.
  - Data format: instruction/response pairs; preference data for DPO/RLHF.
  - Training stability: learning rate, warmup, gradient clipping; overfitting and eval.
  - Serving fine-tuned models: merging adapters vs runtime adapter loading.
- **Leverage your background:** Fine-tuning = “partial deploy”; versioning and rollout same as for any service.
- **Resources**
  - [LoRA](https://arxiv.org/abs/2106.09685); [QLoRA](https://arxiv.org/abs/2305.14314); Hugging Face PEFT and TRL.
  - [Direct Preference Optimization (DPO)](https://arxiv.org/abs/2305.18290) (high level).
- **Hands-on**
  - Fine-tune a 7B model with LoRA on a custom dataset (e.g., task-specific or synthetic); run evals before/after.
  - Deploy the LoRA adapter with vLLM (or similar) and compare latency vs base model.
- **Checkpoint:** Propose a “model adaptation pipeline”: data collection → formatting → training (LoRA) → eval → approval → deploy. Include rollback and A/B testing.

---

## Phase 3: Expert & current (Days 61–90)

**Objective:** Production-grade systems, agents, multimodal, and a habit of staying current.

### Week 9 (Days 61–67): Production AI systems

- **Concepts**
  - Reliability: retries, fallbacks, circuit breakers; timeouts and partial failures in long generations.
  - Observability: latency percentiles (ttft, tbt, total); token usage; error rates; cost per request.
  - Security: prompt injection, PII in prompts and logs; model access control.
  - Cost: GPU vs CPU offload; quantization; caching; capacity planning.
- **Leverage your background:** Same as any critical backend: SLOs, incident response, cost attribution.
- **Resources**
  - Production ML blogs (e.g., Netflix, Uber, Anthropic/OpenAI engineering where public).
  - OSS: OpenTelemetry for LLM spans; LangSmith or similar for tracing.
- **Hands-on**
  - Add tracing and metrics to your RAG or inference service; define one SLO (e.g., p99 latency) and a simple alert.
  - Run a simple red-team on your RAG: prompt injection, out-of-scope questions, PII handling.
- **Checkpoint:** Write a “production checklist” for shipping an LLM feature: reliability, observability, security, cost, and rollback.

### Week 10 (Days 68–74): Agents and tool use

- **Concepts**
  - Agents: reasoning (ReAct, plan-and-execute, etc.), tool use, multi-step execution.
  - Tool use: function calling API design; validation and safety.
  - Orchestration: when to use an agent vs a single call; error handling and retries.
- **Leverage your background:** Agent = workflow engine + LLM as “router” and “executor”; same consistency and failure concerns as any workflow.
- **Resources**
  - [ReAct](https://arxiv.org/abs/2210.03629); OpenAI/Anthropic function-calling docs; LangGraph or similar (concepts).
  - One “agentic” framework (e.g., LangGraph, CrewAI, or AutoGen) and its execution model.
- **Hands-on**
  - Build a small agent: LLM + 2–3 tools (e.g., search, calculator); handle tool errors and timeouts.
  - Compare “single prompt” vs “agent with tools” on a task that needs retrieval or computation.
- **Checkpoint:** Design an “agent platform”: tool registry, auth, rate limits, audit log, and how you’d limit blast radius of a bad tool or prompt.

### Week 11 (Days 75–81): Multimodal and frontier topics

- **Concepts**
  - Vision-language models (VLMs): image encoding, fusion with LLM; use cases (OCR, charts, UI).
  - Multimodal inference: batching images + text; latency and cost.
  - Audio/speech: STT/TTS in pipelines; streaming.
  - Frontier: long context (1M tokens), Mixture of Experts (MoE), and how they change infra (memory, communication).
- **Leverage your background:** Multimodal = more data types in the same pipeline; long context = larger “working set” and cache design.
- **Resources**
  - One VLM paper (e.g., LLaVA or GPT-4V style); one MoE or long-context system (e.g., Mistral, or recent MoE blog).
  - Short industry summaries (e.g., The Batch, TLDR AI) for context.
- **Hands-on**
  - Run a VLM (e.g., LLaVA or similar) on a few images; measure latency and compare to text-only.
  - Read about one “frontier” system (e.g., 1M context or MoE) and summarize infra implications.
- **Checkpoint:** One-pager: “How would our inference and RAG design change if we added vision and 1M-token context?” (storage, indexing, batching, cost).

### Week 12–13 (Days 82–90): Integration and staying current

- **Concepts**
  - Integrate everything: one “reference design” that includes ingestion, training/fine-tuning, RAG, inference, agents, and observability.
  - Staying current: key conferences (NeurIPS, ICML, MLSys); key teams (OpenAI, Anthropic, Meta, Google, NVIDIA); newsletters and feeds.
- **Leverage your background:** Reference design = your “target architecture” doc; staying current = your RFC and tech-radar process.
- **Resources**
  - MLSys and OSDI/SOSP papers on training and inference; company engineering blogs.
  - Curate: 2–3 newsletters (e.g., The Batch, Benedict’s Newsletter); 1–2 Twitter/X or LinkedIn follows for AI infra.
- **Hands-on**
  - Document your “ideal” AI platform: from raw data to production model + RAG + agents, with failure modes and trade-offs.
  - Write a “quarterly learning list”: 3 papers and 3 blogs you’ll read each quarter to stay current.
- **Checkpoint:** Present (or write) a 15-minute “AI infra for backend engineers” talk: what you’d tell your team about when to use what, and what you’d build first.

---

## How to use this plan

- **Time:** Assume 8–12 hours per week (e.g., 1–1.5 h/day). Adjust depth so you hit checkpoints; skip or shorten sections you already know.
- **Order:** Follow the sequence within each week; you can swap weeks only if dependencies are clear (e.g., RAG before agents).
- **Depth:** Staff/Principal level = you should be able to design and critique systems, not only use APIs. For every “hands-on,” ask: “How would this behave at 10x scale? Where does it break?”
- **Leverage your background:** For each topic, write one paragraph: “How is this like [distributed system X] I know?” (e.g., “Training is like a distributed batch job with checkpointing.”)

---

## Quick reference: where your skills map

| Your strength | AI infra analog |
|---------------|------------------|
| Distributed storage & replication | Checkpointing, model registry, vector DB replication |
| Consistency (strong vs eventual) | Training reproducibility; RAG index freshness; cache invalidation |
| Load balancing & autoscaling | Inference batching, replica scaling, queue-based backpressure |
| Message queues & streaming | Training data pipelines; async inference; event-driven evals |
| Observability & SRE | Latency (ttft/tbt), token/cost metrics, eval dashboards |
| API design & versioning | Model versions, adapter versions, prompt schemas |
| Security & auth | Prompt injection, PII, model and tool access control |

---

## Optional: 90-day deliverables (for accountability)

1. **Day 30:** One-pager: “LLM from request to response” + “Training from data to checkpoint.”
2. **Day 60:** Design doc: “Production RAG + inference service” with scaling, failure handling, and observability.
3. **Day 90:** Either (a) internal “AI infra for backend engineers” talk, or (b) a small OSS contribution or blog post on one topic (e.g., “Running vLLM on Kubernetes” or “RAG consistency trade-offs”).

By day 90 you should be able to lead design of AI infra components, choose between training vs inference vs RAG vs agents for a product need, and stay current with confidence.
