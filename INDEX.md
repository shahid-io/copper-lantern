# AI Engineering: the study index

A book-style table of contents for [ROADMAP.md](ROADMAP.md). Each chapter says what you study, how it
helps you, what is inside, what to build, and when to do it. Chapters are in study order (the 12-week
plan); the § number points to the full section in the roadmap.

**Time budget:** 3 hours a day, about 20 hours a week, about 240 hours over 12 weeks.
Each day: 60 min concepts, 90 min coding, 20 min notes, 10 min architecture and debugging.

**Plus the maths track:** 45 min a day, about 60 hours, in 12 modules timed to land just before the
chapter that needs them. See [MATHS.md](MATHS.md); each chapter below names its maths week.

## Contents

| Ch | Topic | Roadmap | Week | Hours | Depth |
|---|---|---|---|---|---|
| | **Book I. Foundation + RAG** (month 1) | | | | |
| 1 | Python and ML fundamentals | §13 | 1 | 8 | Strong |
| 2 | Foundation models | §2 | 1 | 8 | Strong |
| 3 | Compute and inference | §1 | 1 | 4 | Fundamentals |
| 4 | Prompt engineering and LLM APIs | §3 | 2 | 20 | Strong |
| 5 | Data engineering and RAG | §4 | 3 and 4 | 40 | Very strong |
| | **Book II. Advanced AI applications** (month 2) | | | | |
| 6 | Memory | §5 | 5 | 20 | Strong |
| 7 | Agents and tools | §7 | 6 | 20 | Very strong |
| 8 | Guardrails and AI security | §8 | 7 | 8 | Strong |
| 9 | Model routing and caching | §9 | 7 | 6 | Working knowledge |
| 10 | Multimodal AI | §14 | 7 | 6 | Working knowledge |
| 11 | Fine-tuning and model adaptation | §6 | 8 | 20 | Fundamentals + one exercise |
| | **Book III. Production AI engineering** (month 3) | | | | |
| 12 | Evals and testing | §11 | 9 | 20 | Strong |
| 13 | Observability and tracing | §10 | 10 | 20 | Strong |
| 14 | Deployment, infrastructure and LLMOps | §15 | 11 | 12 | Strong |
| 15 | AI architecture and system design | §16 | 11 | 8 | Very strong |
| 16 | Application layer (final project) | §12 | 12 | 16 | Very strong |
| 17 | Governance, privacy and compliance | §17 | 12 | 4 | Awareness |
| | **Total** | | 12 weeks | **240** | |

Depth comes from the roadmap's priority table (Part 7). Routing, multimodal and governance are not
ranked there, so their depth is an estimate.

---

# Book I. Foundation + RAG

Month 1 deliverable: a document-based AI knowledge assistant with citations (Project 1).

## Chapter 1. Python and ML fundamentals
**Roadmap [§13](ROADMAP.md#13-python-and-machine-learning-fundamentals) · Week 1 · 8 h · Strong**

- **What you study:** the language of the AI ecosystem and the maths behind models.
- **How it helps you:** almost every AI library, example and model tool is Python first. Basic maths makes later chapters (embeddings, fine-tuning) easy to follow.
- **Inside:**
  - Python: async, type hints, Pydantic, virtual environments, generators, decorators.
  - Data: NumPy, Pandas, Jupyter.
  - Maths: vectors, matrices, probability, statistics, derivatives, gradient descent, loss functions.
  - ML: supervised and unsupervised learning, classification, regression, clustering, neural networks.
- **Build:** a small Pandas and Scikit-learn classifier in a notebook.
- **Maths:** [MATHS.md](MATHS.md) week 1 (notation, logs); the whole maths track replaces the maths part of this chapter.

## Chapter 2. Foundation models
**Roadmap [§2](ROADMAP.md#2-foundation-models) · Week 1 · 8 h · Strong**

- **What you study:** what an LLM is and how it produces text.
- **How it helps you:** you can explain why models hallucinate, why context windows matter, and pick a model as an engineering decision instead of "the biggest one".
- **Inside:**
  - Transformers, attention, self-attention, positional encoding, next-token prediction.
  - Tokens, tokenization, embeddings.
  - Pre-training, instruction tuning, base vs instruct, reasoning models.
  - Multimodal and vision models, speech models.
  - Open-weight vs proprietary, limits, hallucinations.
  - Providers: OpenAI, Claude, Gemini, Llama, Mistral, Qwen, DeepSeek, Cohere.
- **Build:** the same small app on three providers; compare quality, latency, tokens, price, structured output.
- **Maths:** [MATHS.md](MATHS.md) weeks 3 and 5 (matrices, probability); week 12 for the full transformer.

## Chapter 3. Compute and inference
**Roadmap [§1](ROADMAP.md#1-compute-and-inference) · Week 1 · 4 h · Fundamentals**

- **What you study:** the hardware and process that run a model.
- **How it helps you:** compute decides the cost, speed and scale of every AI feature you ship. You don't need to be a GPU engineer, just able to reason about it.
- **Inside:**
  - CPU vs GPU vs TPU, VRAM vs RAM, CUDA, parameters.
  - Inference vs training, prefill vs decode.
  - Speed: tokens per second, TTFT, throughput, latency.
  - Efficiency: batching, continuous batching, quantization, KV cache.
  - Context window, distributed inference, model serving.
  - Tools: Ollama, vLLM, llama.cpp, Hugging Face, TensorRT-LLM.
- **Build:** run a small model with Ollama; compare quantized versions on latency and memory.
- **Maths:** [MATHS.md](MATHS.md) week 12 (parameter count, memory, KV cache, FLOPs).

## Chapter 4. Prompt engineering and LLM APIs
**Roadmap [§3](ROADMAP.md#3-prompt-engineering) · Week 2 · 20 h · Strong**

- **What you study:** controlling model behaviour through instructions, context, examples and output schemas.
- **How it helps you:** turns "sometimes good" answers into reliable, predictable, machine-readable output your backend can trust.
- **Inside:**
  - Prompt layers: system, developer and user prompts; context vs behaviour.
  - Techniques: zero, one and few-shot, role, chain-of-thought, chaining.
  - Engineering: templates, variables, dynamic construction, versioning, optimization.
  - Output: JSON mode, structured outputs, function calling, schema-constrained generation.
  - Limits: prompt injection awareness, context window and long-context management, prompt evaluation.
  - Tools: OpenAI, Anthropic and Gemini APIs, LangChain, DSPy, Promptfoo.
- **Build:** a support assistant that classifies a question, extracts details and returns validated JSON.
- **Maths:** [MATHS.md](MATHS.md) week 6 (softmax, temperature, top-k, top-p, logprobs).

## Chapter 5. Data engineering and RAG
**Roadmap [§4](ROADMAP.md#4-data-engineering-and-rag) · Weeks 3 and 4 · 40 h · Very strong**

- **What you study:** connecting a model to private, live knowledge it was never trained on.
- **How it helps you:** this is the heart of most real AI products (company docs, user records, fresh data). It is also where your SQL and Postgres skills pay off most.
- **Inside:**
  - **A. Ingestion:** parsing PDF, HTML, DOCX and Excel; OCR; cleaning; metadata; deduplication; incremental sync.
  - **B. Processing:** chunking strategies (fixed, recursive, semantic, parent-child, overlap), indexing.
  - **C. Embeddings:** similarity measures (cosine, dot, Euclidean); dense, sparse and hybrid; versioning and re-embedding.
  - **D. Search:** ANN, HNSW, IVF, BM25, hybrid search, top-K, query rewriting, reranking, compression.
  - **E. Architectures:** basic, advanced, agentic, multi-hop, graph, corrective, self-RAG, multimodal.
  - **F. Private data:** permission-aware retrieval, tenant isolation, row-level security, text-to-SQL.
  - Tools: pgvector, Qdrant, Pinecone, Elasticsearch, Unstructured, Docling, LlamaIndex.
- **Build:** Project 1. Upload docs, chunk, embed into pgvector, retrieve, answer with citations and per-document permissions.
- **Maths:** [MATHS.md](MATHS.md) weeks 2, 3 and 4 (vectors and similarity, matrices, BM25 and ranking metrics).

---

# Book II. Advanced AI applications

Month 2 deliverable: a tool-using AI agent with memory, RAG and human approval (Project 2).

## Chapter 6. Memory
**Roadmap [§5](ROADMAP.md#5-memory) · Week 5 · 20 h · Strong**

- **What you study:** keeping information about a user and a conversation across sessions.
- **How it helps you:** makes assistants feel personal and continuous. You learn the line between memory (about the user) and RAG (about the world).
- **Inside:**
  - Types: short-term, long-term, working; episodic, semantic, procedural.
  - Lifecycle: extraction, summarization, consolidation, retrieval, updates, conflicts, expiry, deletion.
  - Engineering: session management, state persistence, cross-session continuity.
  - Safety: isolation between users, privacy and consent.
  - Tools: Postgres, Redis, MongoDB, LangGraph checkpointers, Mem0, Zep, Letta.
- **Build:** an assistant that remembers preferences, projects and decisions after you close and reopen it.
- **Maths:** [MATHS.md](MATHS.md) week 5 (probability).

## Chapter 7. Agents and tools
**Roadmap [§7](ROADMAP.md#7-agents-and-tools) · Week 6 · 20 h · Very strong**

- **What you study:** systems that plan, call tools, observe results and loop until a goal is done.
- **How it helps you:** moves AI from "writes text" to "does work" (APIs, databases, browsers, code). This is the most in-demand AI engineering skill.
- **Inside:**
  - **A. Fundamentals:** planning, task decomposition, action, observation, feedback loops, termination.
  - **B. Tool calling:** schemas, selection, parallel and sequential calls, error handling, permissions.
  - **C. Architectures:** ReAct, plan-and-execute, reflection, router, supervisor, hierarchical, multi-agent.
  - **D. Orchestration:** state machines, graphs, checkpointing, retries, timeouts, idempotency, resumability.
  - **E. Protocols:** MCP (clients, servers, tools, resources, prompts, transports), A2A.
  - Tools: LangGraph, OpenAI Agents SDK, Pydantic AI, CrewAI, AutoGen, MCP SDK.
- **Build:** Project 2. A research agent that searches, reads, extracts, cites and asks for approval before external actions.
- **Maths:** [MATHS.md](MATHS.md) week 5 (probability of multi-step success).

## Chapter 8. Guardrails and AI security
**Roadmap [§8](ROADMAP.md#8-guardrails-and-ai-security) · Week 7 · 8 h · Strong**

- **What you study:** protecting AI apps from malicious input, leaks, unsafe output and runaway agents.
- **How it helps you:** you cannot trust the model to protect itself. This is what makes an AI feature safe to ship.
- **Inside:**
  - **A. Input:** direct and indirect prompt injection, jailbreaks, malicious documents, rate limiting.
  - **B. Output:** validation, PII detection and redaction, toxicity, hallucination detection, moderation.
  - **C. Agents:** least privilege, tool authorization, sandboxing, SSRF, secrets, audit trails.
  - **D. AI-specific:** OWASP Top 10 for LLMs, data and retrieval poisoning, excessive agency, tenant isolation.
  - Tools: NeMo Guardrails, Guardrails AI, LLM Guard, Lakera, Presidio, Pydantic.
- **Build:** attack your own RAG app (cross-user leaks, injected docs, key exposure) and add checks for each.
- **Maths:** [MATHS.md](MATHS.md) week 9 (precision and recall of detectors).

## Chapter 9. Model routing and caching
**Roadmap [§9](ROADMAP.md#9-model-routing-and-caching) · Week 7 · 6 h · Working knowledge**

- **What you study:** sending each request to the right model and not paying twice for the same answer.
- **How it helps you:** cuts cost and latency sharply. It uses the Redis and backend performance skills you already have.
- **Inside:**
  - **A. Routing:** rule, complexity and semantic routing; small vs large models; fallback, cascading and failover.
  - **B. Caching:** exact-match, semantic, prompt, response, embedding and retrieval caches; invalidation; hit ratio.
  - **C. Performance:** token optimization, streaming, batching, pooling, deduplication, backoff.
  - Tools: Redis, LiteLLM, Portkey, GPTCache, provider prompt caching.
- **Build:** a router (simple to small model, hard to strong model, failure to fallback) with Redis caching; measure the savings.
- **Maths:** [MATHS.md](MATHS.md) weeks 6 and 10 (logprob confidence, cost and cache-hit maths).

## Chapter 10. Multimodal AI
**Roadmap [§14](ROADMAP.md#14-multimodal-ai) · Week 7 · 6 h · Working knowledge**

- **What you study:** apps that understand and produce images, audio and video, not just text.
- **How it helps you:** many real products start from a photo, a scan, a call or a video. You'll know what's possible and how to wire it in.
- **Inside:**
  - Vision: VLMs, image understanding, OCR, object detection, image generation.
  - Audio: speech-to-text, text-to-speech, voice agents, real-time voice.
  - Video: understanding, summarization, frame extraction.
  - Retrieval: multimodal embeddings, cross-modal retrieval, multimodal RAG.
  - Tools: Whisper, ElevenLabs, Gemini, Qwen-VL, CLIP.
- **Build:** upload an image and ask questions about it; then add audio transcription and summary.
- **Maths:** [MATHS.md](MATHS.md) week 2 (embeddings shared across text and images).

## Chapter 11. Fine-tuning and model adaptation
**Roadmap [§6](ROADMAP.md#6-fine-tuning-and-model-adaptation) · Week 8 · 20 h · Fundamentals + one exercise**

- **What you study:** changing a model's weights to fit a task, format or domain.
- **How it helps you:** you'll know when prompting and RAG are not enough, and when fine-tuning is the wrong tool (frequently changing facts belong in RAG).
- **Inside:**
  - Basics: SFT, instruction tuning, domain adaptation, dataset preparation and labelling.
  - Training: epochs, batch size, learning rate, loss, overfitting, catastrophic forgetting.
  - Efficient methods: LoRA, QLoRA, PEFT, adapters.
  - Advanced: RLHF, DPO, reward models, synthetic data, distillation, model merging.
  - Tools: Hugging Face Transformers and Datasets, TRL, PEFT, Unsloth, Axolotl, Weights & Biases.
- **Build:** LoRA-tune a small open model to follow one strict output format or classify one task.
- **Maths:** [MATHS.md](MATHS.md) weeks 7, 8 and 11 (chain rule, optimizers, LoRA, cross-entropy and KL).

---

# Book III. Production AI engineering

Month 3 deliverable: a deployed AI application with monitoring, evals, security and a production backend
(Project 3).

## Chapter 12. Evals and testing
**Roadmap [§11](ROADMAP.md#11-evals-and-testing) · Week 9 · 20 h · Strong**

- **What you study:** measuring AI quality when the same input can give different outputs.
- **How it helps you:** the most overlooked skill. It lets you change prompts, models or code and prove nothing got worse.
- **Inside:**
  - **A. Fundamentals:** golden datasets, ground truth, evaluation pipelines, human vs automated evaluation.
  - **B. Model:** accuracy, precision, recall, F1, exact match, instruction following, structured output correctness.
  - **C. RAG:** context precision and recall, faithfulness, groundedness, citation accuracy.
  - **D. Agents:** task completion, tool selection accuracy, trajectory, unnecessary calls, recovery.
  - **E. Security:** injection, jailbreak, PII leakage and data isolation tests.
  - **F. Strategies:** unit, integration, end-to-end, load, adversarial, A/B, online vs offline.
  - Tools: Ragas, DeepEval, Promptfoo, Inspect AI, OpenAI Evals, LangSmith.
- **Build:** 100 questions with expected answers for your RAG app; rerun them after every change.
- **Maths:** [MATHS.md](MATHS.md) weeks 9 and 11 (confidence intervals, paired tests, perplexity).

## Chapter 13. Observability and tracing
**Roadmap [§10](ROADMAP.md#10-observability-and-tracing) · Week 10 · 20 h · Strong**

- **What you study:** seeing inside an AI request in production: prompts, retrieval, model calls, tools, cost.
- **How it helps you:** normal backend monitoring can't tell you why an answer was wrong or expensive. This can.
- **Inside:**
  - **A. Logging:** structured logs; model, tool, retrieval, prompt-version and token logs.
  - **B. Tracing:** trace and span IDs, end-to-end, model, agent, tool and RAG pipeline tracing.
  - **C. Metrics:** latency, TTFT, tokens per second, cost per request and per user, error and cache hit rates.
  - **D. Production monitoring:** spikes, provider outages, token budgets, cost alerts, dashboards, incidents.
  - **E. AI-specific:** prompt and context inspection, agent trajectories, hallucination and feedback monitoring.
  - Tools: Langfuse, LangSmith, Arize Phoenix, OpenTelemetry, Prometheus, Grafana, Helicone.
- **Build:** Langfuse on one full request (input, prompt, retrieval, model, tools, response); find where time and money go.
- **Maths:** [MATHS.md](MATHS.md) week 10 (percentiles, Little's law, cost per request).

## Chapter 14. Deployment, infrastructure and LLMOps
**Roadmap [§15](ROADMAP.md#15-ai-deployment-infrastructure-and-mlops--llmops) · Week 11 · 12 h · Strong**

- **What you study:** taking an AI app from your laptop to thousands of users and keeping it running.
- **How it helps you:** a demo is not a product. This is how your work becomes something people can use.
- **Inside:**
  - Containers: Docker, Docker Compose, Linux, Nginx, reverse proxies, API gateways.
  - Cloud: AWS, Azure or GCP; GPU infrastructure, serverless, Kubernetes basics.
  - Delivery: CI/CD with GitHub Actions, environments, secrets, Infrastructure as Code.
  - Models: deployment, versioning, registries, lifecycle; canary and blue-green releases; autoscaling.
  - Reliability: disaster recovery, backups, incident management.
  - MLOps vs LLMOps: training lifecycle vs prompt, RAG and agent lifecycle.
  - Tools: Docker, AWS, Kubernetes, GitHub Actions, MLflow, Terraform.
- **Build:** containerize Project 3, deploy it to AWS, and ship it through a CI/CD pipeline.
- **Maths:** [MATHS.md](MATHS.md) week 12 (sizing GPU memory).

## Chapter 15. AI architecture and system design
**Roadmap [§16](ROADMAP.md#16-ai-architecture-and-system-design) · Week 11 · 8 h · Very strong**

- **What you study:** designing AI systems that scale, recover from failure and stay affordable.
- **How it helps you:** this is where your backend experience becomes your edge. You can draw the system and defend every box.
- **Inside:**
  - Shape: monolith vs microservices, event-driven design, queues (Kafka, RabbitMQ).
  - Scale and resilience: load balancing, horizontal scaling, circuit breakers, idempotency, backpressure, high availability.
  - Data: database design, caching strategies, multi-tenancy, consistency.
  - AI-specific: multi-model architecture, provider abstraction, vendor lock-in, capacity planning, cost.
  - 8 patterns: basic LLM app, RAG, agentic workflow, multi-agent, hybrid RAG + agent, human-in-the-loop, multi-model routing, event-driven AI.
- **Build:** draw the architecture of Project 3 and write one line on why each component is there.
- **Maths:** [MATHS.md](MATHS.md) week 10 (throughput and capacity).

## Chapter 16. Application layer (final project)
**Roadmap [§12](ROADMAP.md#12-application-layer) · Week 12 · 16 h (plus all project weeks) · Very strong**

- **What you study:** the product users actually touch, tying every layer together.
- **How it helps you:** AI engineering is still software engineering. Your React, Node, TypeScript and Postgres skills carry the whole stack.
- **Inside:**
  - **A. Frontend:** chat UI, streaming (SSE, WebSockets), markdown and code rendering, uploads, approval screens.
  - **B. Backend:** FastAPI or NestJS, auth (JWT, OAuth2, RBAC), multi-tenancy, background jobs, webhooks.
  - **C. Database:** Postgres, pgvector, Redis, migrations, conversation and agent state storage.
  - **D. Workflows:** job queues, scheduling, retries, long-running tasks, recovery.
  - **E. Streaming:** token streaming, streaming tool calls, cancellation, reconnection, backpressure.
  - **F. Human-in-the-loop:** approval, review, escalation, interrupt and resume.
  - **G. Product:** UX, cost visibility, feedback, usage limits, billing, accessibility.
  - Tools: Next.js, TypeScript, FastAPI, NestJS, Prisma, LangGraph, Vercel AI SDK.
- **Build:** Project 3. Full AI SaaS with auth, upload, RAG, agents, streaming chat, history, per-user access, routing, guardrails, evals and Langfuse.

## Chapter 17. Governance, privacy and compliance
**Roadmap [§17](ROADMAP.md#17-ai-governance-privacy-and-compliance) · Week 12 · 4 h · Awareness**

- **What you study:** making AI systems responsible, transparent and legally compliant.
- **How it helps you:** enterprise clients ask about this first. Knowing it lets you design for it from day one instead of retrofitting.
- **Inside:**
  - Principles: responsible AI, ethics, bias, fairness, human oversight.
  - Privacy: consent, retention, deletion, data residency.
  - Law: GDPR fundamentals, India's DPDP Act, regulatory compliance.
  - Accountability: auditability, explainability, model documentation, data lineage, third-party model risk.
- **Build:** a one-page data and privacy note for Project 3 (what is stored, for how long, who can see it).

---

## The three projects at a glance

| Project | Month | Chapters it covers |
|---|---|---|
| 1. Enterprise knowledge assistant | 1 | 1 to 5 |
| 2. AI research and workflow agent | 2 | 6 to 11 (grows out of Project 1) |
| 3. Production AI SaaS platform | 3 | 12 to 17 (grows out of Project 2) |

## Avoid at first

Training an LLM from scratch, weeks of GPU programming, multi-agent systems before single agents, five
orchestration frameworks at once, fine-tuning before prompting and RAG, complex Kubernetes before a simple
deploy.

## Checklist

The 28-point competency checklist is in [ROADMAP.md, Part 6](ROADMAP.md#part-6-what-you-should-be-able-to-explain-after-three-months).
Tick items there as you finish each chapter.
