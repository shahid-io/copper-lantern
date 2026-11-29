# copper-lantern

My AI engineering study track: 17 chapters, 3 projects and a 12-module maths track, over 12 weeks at
about 3 hours 45 minutes a day.

The goal: by the end, independently design and build an AI-powered application, explain its
architecture, integrate models and data, implement agents, evaluate quality, secure it and deploy it to
production.

## Start here

| File | Open it when |
|---|---|
| [INDEX.md](INDEX.md) | You want to know **what to study next**: 17 short chapters in study order, each with what, why, what's inside, what to build, week and hours. |
| [MATHS.md](MATHS.md) | You do your **daily 45 minutes of maths**: 12 weekly modules with exact formulas, where each is used in AI, a practice task and a free resource. |
| [ROADMAP.md](ROADMAP.md) | You are **inside a topic** and want every subtopic, technology and hands-on task, plus the 28-point checklist. |
| [sources/](sources/reel-ai-engineering-stack.md) | You want the **original 12-point reel** this started from, with its full transcript. |
| [notes/](notes/TEMPLATE.md) | You **finish a study day or week**: copy the template to `notes/week-NN.md`. |

## 12-week tracker

Tick a week when its deliverable works. Chapter numbers point to [INDEX.md](INDEX.md).

### Month 1: Foundation + RAG

- [ ] **Week 1:** Python and ML basics, foundation models, compute and inference (ch 1 to 3, 20 h)
- [ ] **Week 2:** Prompt engineering, LLM APIs, structured outputs, function calling (ch 4, 20 h)
- [ ] **Week 3:** Embeddings, vector databases, chunking, retrieval (ch 5 part 1, 20 h)
- [ ] **Week 4:** Full RAG pipeline, hybrid search, reranking, permissions (ch 5 part 2, 20 h)
- [ ] **Deliverable:** Project 1, a document knowledge assistant with citations

### Month 2: Advanced AI applications

- [ ] **Week 5:** Memory, sessions, user state (ch 6, 20 h)
- [ ] **Week 6:** Agents, tool calling, LangGraph, MCP (ch 7, 20 h)
- [ ] **Week 7:** Guardrails and security, routing and caching, multimodal (ch 8 to 10, 20 h)
- [ ] **Week 8:** Fine-tuning fundamentals, LoRA, evaluating a tuned model (ch 11, 20 h)
- [ ] **Deliverable:** Project 2, a tool-using agent with memory, RAG and human approval

### Month 3: Production AI engineering

- [ ] **Week 9:** Evals: RAG, agent and regression testing (ch 12, 20 h)
- [ ] **Week 10:** Observability, tracing, latency and cost (ch 13, 20 h)
- [ ] **Week 11:** Docker, AWS, CI/CD, architecture and system design (ch 14 and 15, 20 h)
- [ ] **Week 12:** Final application, governance and privacy, documentation (ch 16 and 17, 20 h)
- [ ] **Deliverable:** Project 3, a deployed AI SaaS with monitoring, evals and security

### Maths track (45 min a day, alongside)

Details and formulas in [MATHS.md](MATHS.md).

- [ ] **Week 1:** Notation, functions, exponentials and logs
- [ ] **Week 2:** Vectors, norms, dot product, cosine similarity
- [ ] **Week 3:** Matrices and linear layers
- [ ] **Week 4:** Retrieval maths: TF-IDF, BM25, ranking metrics
- [ ] **Week 5:** Probability foundations
- [ ] **Week 6:** Softmax and sampling
- [ ] **Week 7:** Calculus: derivatives, chain rule, gradients (build micrograd)
- [ ] **Week 8:** Optimization, loss, SVD and LoRA maths
- [ ] **Week 9:** Statistics for evals
- [ ] **Week 10:** Production numbers: percentiles, throughput, cost
- [ ] **Week 11:** Information theory: entropy, cross-entropy, KL, perplexity
- [ ] **Week 12:** Transformer maths: attention, parameter count, memory, KV cache

## The three projects

One codebase that grows, not three throwaway ones.

| Project | Month | What it is |
|---|---|---|
| 1. Enterprise knowledge assistant | 1 | Upload docs, parse, chunk, embed into pgvector, answer with citations and per-document permissions. |
| 2. AI research and workflow agent | 2 | Project 1 plus LangGraph, tools, web search, MCP, memory and human approval. |
| 3. Production AI SaaS platform | 3 | Project 2 plus Next.js, FastAPI, Redis, routing, guardrails, evals, Langfuse, Docker, AWS, CI/CD. |

## Daily routine (3 hours 45 minutes)

| Activity | Time |
|---|---|
| Learn concepts | 60 min |
| Code and experiment | 90 min |
| Maths: by hand first, then in NumPy | 45 min |
| Notes and revision | 20 min |
| Architecture review and debugging | 10 min |

More coding than tutorials.

## Ask this of every technology

1. What problem does it solve?
2. Why does this component exist?
3. What happens internally?
4. What are the alternatives?
5. What are its limits?
6. How does it talk to the other components?
7. How would I run it in production?
8. How would I test, monitor, secure and optimize it?

## The edge

Don't drop backend strengths to become an AI engineer: combine them. Node.js, TypeScript, SQL,
PostgreSQL, Redis, APIs and system design are the foundation; Python, LLMs, RAG, agents and production
engineering go on top.
