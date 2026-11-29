# The complete AI Engineering Stack

First, one important thing: **AI Engineering is not just learning how to call an LLM API. It is about designing, building, deploying, securing, evaluating, and maintaining applications powered by AI models.**

The 12 topics collected from the reel (see [the reel notes](sources/reel-ai-engineering-stack.md)) are a very good starting point. However, they need more depth, and some important areas are missing.

This expands that list into a more complete **AI Engineering Stack**, including the concepts, subtopics, technologies, and practical engineering responsibilities to understand.

It keeps existing backend development experience in mind: Node.js, TypeScript, SQL, PostgreSQL, MongoDB, Redis, APIs, and backend architecture. You don't need to start programming from zero.

For the short, book-style table of contents with timings, see [INDEX.md](INDEX.md).

- 12 core layers expanded
- Additional engineering layers included

**How an AI application works**

```
12.   Application Layer           UI, APIs, streaming, workflows, human-in-the-loop
7.    Agents & Tools              Execution, planning, tool calling, orchestration
3-6.  Intelligence & Knowledge    Prompting, RAG, memory, fine-tuning
1-2.  Model Infrastructure        Compute, inference, foundation models

Cross-cutting engineering: Guardrails · Routing · Caching · Observability · Evals · Deployment
```

This is a conceptual view, not a strict execution sequence. The layers interact with one another.

# Part 1. The 12 core layers

## 1. Compute and Inference

*(Understanding the hardware, infrastructure, and process responsible for running AI models and generating responses.)*

This is where you understand what happens when an AI model receives an input and produces an output.

**Topics to learn:**

- CPU vs GPU vs TPU (differences in processing workloads).
- GPU architecture (CUDA cores, tensor cores, VRAM).
- NVIDIA CUDA (GPU programming ecosystem).
- RAM vs VRAM (system memory vs GPU memory).
- Model parameters (billions of learned numerical weights).
- Model loading and unloading.
- Inference (running a trained model to generate predictions or responses).
- Training vs inference (learning weights vs using learned weights).
- Tokens per second (generation speed).
- Time to First Token, TTFT (how quickly the first response token arrives).
- Throughput (how many requests a system handles).
- Latency (time taken to process a request).
- Batch inference (processing multiple inputs together).
- Continuous batching (dynamically grouping incoming requests).
- Quantization (reducing model precision to decrease memory and compute requirements).
- KV Cache (reusing previously calculated attention information).
- Context window (maximum tokens a model can process in its context).
- Prefill vs decode (processing input vs generating output).
- Distributed inference (running models across multiple GPUs or machines).
- Model serving (making models accessible through APIs).

**Technologies to explore:**

- NVIDIA CUDA
- PyTorch
- Hugging Face
- vLLM
- Ollama
- llama.cpp
- NVIDIA TensorRT-LLM

**Hands-on:**

- Run a small open-source model locally using Ollama.
- Experiment with different quantized model versions.
- Compare response latency and memory consumption.
- Run an open model through vLLM.

You don't need to become a GPU engineer. You need to understand how compute affects the cost, speed, and scalability of AI applications.

## 2. Foundation Models

*(Understanding the models that provide the intelligence behind AI applications.)*

Foundation models are large models trained on massive datasets that can be adapted to perform different tasks.

**Topics to learn:**

- What are LLMs (Large Language Models)?
- Transformer architecture.
- Neural networks fundamentals.
- Deep learning fundamentals.
- Tokens and tokenization.
- Embeddings (numerical representations of text, images, or other data).
- Attention mechanism.
- Self-attention and multi-head attention.
- Positional encoding.
- Encoder vs decoder architecture.
- Next-token prediction.
- Pre-training (initial large-scale model training).
- Supervised fine-tuning.
- Instruction-tuned models.
- Instruct vs base models.
- Reasoning models.
- Multimodal models (text, image, audio, video).
- Vision Language Models (VLMs).
- Speech-to-text and text-to-speech models.
- Open-weight vs proprietary models.
- Model capabilities and limitations.
- Hallucinations (confidently generated but incorrect information).
- Context windows and model limits.

**Models and providers to understand:**

- OpenAI GPT models
- Anthropic Claude
- Google Gemini
- Meta Llama
- Mistral
- Qwen
- DeepSeek
- Cohere Command

**Hands-on:**

Build the same application using three different model providers.

Compare:

- Response quality.
- Reasoning capabilities.
- Latency.
- Token consumption.
- API pricing.
- Structured output support.

Understand that choosing a model is an engineering decision, not simply choosing the most powerful model.

## 3. Prompt Engineering

*(Controlling model behaviour through instructions, context, examples, and structured outputs.)*

Prompt engineering is more than writing a question and expecting a good answer.

You need to understand how to design prompts that produce reliable, predictable outputs.

**Topics to learn:**

- System prompts (global instructions and model behaviour).
- Developer instructions (application-level rules).
- User prompts (individual user requests).
- Context layer (information supplied to the model).
- Behaviour layer (how the model should respond).
- Role prompting.
- Zero-shot prompting.
- One-shot prompting.
- Few-shot prompting.
- Chain-of-thought prompting (reasoning-oriented prompting techniques).
- Structured prompting.
- Prompt templates.
- Prompt variables.
- Prompt chaining.
- Context injection.
- Dynamic prompt construction.
- Prompt versioning.
- Prompt optimization.
- Output formatting.
- JSON mode.
- Structured Outputs.
- Function calling.
- Schema-constrained generation.
- Prompt injection awareness.
- Context window management.
- Long-context prompting.
- Prompt evaluation.

**Important distinction:**

- Prompting tells the model what to do.
- Context provides information to work with.
- Output schemas define the expected response structure.
- Guardrails enforce restrictions beyond relying on instructions alone.

**Technologies:**

- OpenAI API
- Anthropic API
- Google Gemini API
- LangChain
- DSPy
- Promptfoo

**Hands-on:**

Build a prompt-based customer support assistant that:

1. Receives a customer question.
2. Classifies the question.
3. Extracts relevant information.
4. Returns a structured JSON response.
5. Handles invalid or incomplete inputs.

## 4. Data Engineering and RAG

*(Retrieval-Augmented Generation: connecting LLMs with external knowledge, private datasets, and real-time information.)*

**Extremely important.**

This is one of the most important areas for building production AI applications.

An LLM has pretrained knowledge, but it doesn't automatically know your company's private documents, database records, or latest business information.

RAG helps provide that information when generating responses.

**A. Data ingestion pipeline**

- Data ingestion.
- Data extraction.
- Data cleaning.
- Data transformation.
- Data normalization.
- Data validation.
- Document parsing.
- Document loaders.
- PDF parsing.
- HTML parsing.
- Markdown parsing.
- Word and Excel document extraction.
- OCR (extracting text from scanned images).
- Metadata extraction.
- Data deduplication.
- Incremental ingestion.
- Data synchronization.
- Change detection.

**B. Document processing**

- Document splitting.
- Chunking strategies.
- Fixed-size chunking.
- Recursive chunking.
- Semantic chunking.
- Parent-child chunking.
- Overlapping chunks.
- Metadata tagging.
- Document indexing.

**C. Embeddings**

- What are embeddings?
- Text embeddings.
- Image embeddings.
- Embedding dimensions.
- Semantic similarity.
- Cosine similarity.
- Dot product.
- Euclidean distance.
- Dense embeddings.
- Sparse embeddings.
- Hybrid embeddings.
- Embedding model selection.
- Embedding versioning.
- Re-embedding and index migration.

**D. Vector databases and search**

- Vector indexing.
- Vector storage.
- Similarity search.
- Approximate Nearest Neighbor (ANN).
- HNSW.
- IVF indexes.
- Metadata filtering.
- Hybrid search (keyword + semantic search).
- BM25.
- Full-text search.
- Top-K retrieval.
- Similarity thresholds.
- Multi-query retrieval.
- Query expansion.
- Query rewriting.
- Metadata-based retrieval.
- Reranking.
- Cross-encoder reranking.
- Context compression.
- Retrieval evaluation.

**E. RAG architectures**

- Basic RAG.
- Advanced RAG.
- Modular RAG.
- Agentic RAG.
- Multi-hop RAG.
- Graph RAG.
- Corrective RAG.
- Self-RAG.
- Contextual retrieval.
- Hybrid retrieval.
- Multimodal RAG.

**F. Injecting private and live information**

- Connecting PostgreSQL and MongoDB.
- Retrieving user-specific records.
- Live API integrations.
- Real-time business data.
- Permission-aware retrieval.
- Tenant isolation.
- Row-level security.
- Metadata-based access control.
- Database query generation.
- Text-to-SQL.
- Knowledge graph integration.
- Data freshness and synchronization.

**Technologies:**

| Area               | Technologies                               |
| ------------------ | ------------------------------------------ |
| Embeddings         | OpenAI, Cohere, BGE, Sentence Transformers |
| Vector DB          | Qdrant, Pinecone, Weaviate, Milvus         |
| Existing databases | PostgreSQL + pgvector                      |
| Search             | Elasticsearch, OpenSearch                  |
| Parsing            | Unstructured, Docling                      |
| Frameworks         | LlamaIndex, LangChain                      |

**Hands-on:**

Build a company knowledge assistant:

1. Upload PDFs and DOCX files.
2. Extract and clean the content.
3. Split documents into chunks.
4. Generate embeddings.
5. Store vectors in PostgreSQL with pgvector or Qdrant.
6. Retrieve relevant information.
7. Send the retrieved context to an LLM.
8. Generate an answer with document citations.
9. Implement document-level permissions.

This will teach you a substantial part of practical AI engineering.

## 5. Memory

*(Maintaining information about users, conversations, preferences, tasks, and application state across interactions and sessions.)*

Memory and RAG are related, but they solve different problems.

- RAG retrieves relevant knowledge from an external information source.
- Memory maintains relevant information about a user or an ongoing interaction.

**Topics to learn:**

- Short-term memory.
- Long-term memory.
- Conversation history.
- Session management.
- User profiles.
- Persistent memory.
- Episodic memory (specific past interactions and events).
- Semantic memory (general facts and knowledge).
- Procedural memory (learned preferences and ways of performing tasks).
- Working memory.
- Memory summarization.
- Memory extraction.
- Memory consolidation.
- Memory retrieval.
- Memory expiration.
- Memory updates.
- Memory conflicts.
- Memory deletion.
- Context management.
- State persistence.
- Cross-session continuity.
- User-specific personalization.
- Memory isolation between users.
- Privacy and consent.

**Important engineering concepts:**

- What should be remembered?
- What should not be remembered?
- When should memory be updated?
- How should conflicting information be handled?
- How do you retrieve the correct memory?
- How do you prevent one user's memory from leaking to another?

**Technologies:**

- PostgreSQL
- Redis
- MongoDB
- LangGraph Checkpointers
- Mem0
- Zep
- Letta

**Hands-on:**

Build an AI assistant that remembers:

- User preferences.
- Previous projects.
- Frequently asked questions.
- Ongoing tasks.
- Previous decisions.

Close the application, start another session, and check whether it can retrieve the relevant information.

## 6. Fine-tuning and Model Adaptation

*(Adapting pretrained models to specific tasks, domains, behaviours, and output requirements.)*

Prompting and RAG aren't always sufficient.

Sometimes you need to modify a model's learned weights to improve performance on a particular task.

**Topics to learn:**

- Pre-training vs fine-tuning.
- Supervised Fine-Tuning (SFT).
- Instruction tuning.
- Domain adaptation.
- Task-specific adaptation.
- Training datasets.
- Dataset preparation.
- Data labeling.
- Data quality.
- Training and validation splits.
- Training epochs.
- Batch size.
- Learning rate.
- Loss functions.
- Gradient descent.
- Backpropagation fundamentals.
- Model weights.
- Parameters.
- Checkpoints.
- Overfitting.
- Underfitting.
- Catastrophic forgetting.
- Evaluation after fine-tuning.

**Parameter-efficient fine-tuning:**

- Full fine-tuning.
- LoRA (Low-Rank Adaptation).
- QLoRA (Quantized LoRA).
- PEFT (Parameter-Efficient Fine-Tuning).
- Adapters.
- Quantization-aware considerations.

**Other important concepts:**

- RLHF (Reinforcement Learning from Human Feedback).
- DPO (Direct Preference Optimization).
- Reward models.
- Synthetic data generation.
- Knowledge distillation.
- Model merging.
- Continued pre-training.

**Technologies:**

- Hugging Face Transformers
- Hugging Face Datasets
- TRL
- PEFT
- PyTorch
- Unsloth
- Axolotl
- Weights & Biases

**Hands-on:**

Fine-tune a small open-weight model to:

- Follow a specific response format.
- Perform a classification task.
- Answer domain-specific questions.
- Follow a particular instruction style.

**Important:** Don't confuse RAG with fine-tuning. RAG provides external knowledge at inference time. Fine-tuning changes model weights to adapt its behaviour or capabilities. Fine-tuning is not necessarily the best way to inject frequently changing private facts.

## 7. Agents and Tools

**Major AI engineering skill.**

*(Building AI systems that can reason about tasks, select tools, execute actions, observe results, and continue until a goal is reached.)*

This is where AI applications move beyond simply generating text.

An agent can interact with external systems and perform actions.

**A. Agent fundamentals**

- What is an AI agent?
- Agent architecture.
- Agent lifecycle.
- Goals and objectives.
- Planning.
- Task decomposition.
- Reasoning and decision-making.
- Action execution.
- Observation.
- Feedback loops.
- State management.
- Context management.
- Agent autonomy.
- Agent boundaries.
- Agent termination conditions.

**B. Tool calling**

- Function calling.
- Tool definitions.
- Tool schemas.
- Tool selection.
- Tool execution.
- Tool responses.
- Sequential tool calls.
- Parallel tool calls.
- Tool error handling.
- Tool permissions.
- External API integration.
- Database tools.
- File system tools.
- Browser tools.
- Search tools.
- Code execution tools.

**C. Agent architectures**

- ReAct (Reasoning + Acting).
- Plan-and-Execute.
- Reflection patterns.
- Tool-using agents.
- Router agents.
- Supervisor agents.
- Hierarchical agents.
- Multi-agent systems.
- Agent collaboration.
- Agent delegation.
- Human approval workflows.

**D. Agent orchestration**

- State machines.
- Directed graphs.
- Nodes and edges.
- Conditional transitions.
- Cycles and loops.
- Checkpointing.
- State persistence.
- Workflow orchestration.
- Parallel execution.
- Retry policies.
- Timeout handling.
- Failure recovery.
- Idempotency.
- Interruptions and resumability.

**E. Agent communication protocols**

- MCP (Model Context Protocol).
- MCP clients.
- MCP servers.
- MCP tools.
- MCP resources.
- MCP prompts.
- MCP transports.
- A2A (Agent2Agent protocol).
- Agent-to-agent communication.
- Authentication and authorization.

**Technologies:**

- LangGraph
- LangChain
- OpenAI Agents SDK
- Pydantic AI
- CrewAI
- AutoGen
- Semantic Kernel
- MCP SDK

**Hands-on:**

Build an AI research agent that:

1. Receives a research topic.
2. Searches the web.
3. Reads relevant pages.
4. Extracts useful information.
5. Stores findings.
6. Produces a structured report.
7. Cites its sources.

Then add human approval before it sends an email or performs another external action.

## 8. Guardrails and AI Security

*(Protecting AI applications against malicious inputs, unauthorized actions, data leaks, and unsafe outputs.)*

This is a critical production engineering area.

You cannot depend entirely on the model to follow instructions or protect sensitive information.

**A. Input security**

- Input validation.
- Prompt injection.
- Direct prompt injection.
- Indirect prompt injection.
- Jailbreaking.
- Malicious document injection.
- Untrusted content isolation.
- Adversarial inputs.
- Rate limiting.
- Abuse detection.

**B. Output security**

- Output validation.
- Structured output validation.
- PII detection.
- PII redaction.
- Sensitive information filtering.
- Toxicity detection.
- Harmful content detection.
- Hallucination detection.
- Content moderation.
- Policy enforcement.

**C. Agent security**

- Tool permission boundaries.
- Least privilege principle.
- Tool authorization.
- Human approval for sensitive actions.
- Preventing unauthorized database access.
- SQL injection protection.
- Code execution sandboxing.
- File access restrictions.
- SSRF protection.
- Credential management.
- Secret management.
- Audit trails.

**D. AI-specific security**

- OWASP Top 10 for LLM Applications.
- OWASP Agentic AI security guidance.
- Data leakage.
- Training data poisoning.
- Model extraction.
- Model denial of service.
- Insecure output handling.
- Excessive agency.
- Supply chain vulnerabilities.
- Retrieval poisoning.
- Tenant isolation.

**Technologies:**

- NeMo Guardrails
- Guardrails AI
- LLM Guard
- Lakera
- Presidio
- Pydantic
- OWASP guidance

**Hands-on:**

Take your RAG application and test:

- Can a user retrieve another user's private documents?
- Can a malicious document override the system instructions?
- Can a user trick the agent into exposing API keys?
- Can the agent execute unauthorized operations?
- Can invalid model output break your backend?

Build explicit security checks around these scenarios.

## 9. Model Routing and Caching

*(Optimizing model selection, inference costs, latency, and application performance.)*

Every request doesn't need your most expensive and capable model.

An intelligent application can route requests to different models based on complexity and requirements.

**A. Model routing**

- Model selection.
- Rule-based routing.
- Complexity-based routing.
- Intent classification.
- Semantic routing.
- Model fallback.
- Provider fallback.
- Model cascading.
- Small Language Models (SLMs).
- Large Language Models (LLMs).
- Task-specific model selection.
- Cost-aware routing.
- Latency-aware routing.
- Load balancing.
- Rate-limit handling.
- Provider failover.

**B. Caching**

- Exact-match caching.
- Semantic caching.
- Prompt caching.
- Response caching.
- Embedding caching.
- Retrieval caching.
- Database caching.
- Distributed caching.
- Cache invalidation.
- Cache expiration.
- Cache hit ratio.
- Cache miss handling.
- Cache consistency.

**C. Performance optimization**

- Token optimization.
- Context compression.
- Response streaming.
- Parallel requests.
- Asynchronous execution.
- Batching.
- Connection pooling.
- Concurrency management.
- Request deduplication.
- Retry strategies.
- Exponential backoff.

**Technologies:**

- Redis
- GPTCache
- LiteLLM
- Portkey
- Semantic caching solutions
- Provider-native prompt caching

**Hands-on:**

Build a model router:

- Simple questions → smaller, cheaper model.
- Complex reasoning → stronger model.
- Embedding requests → embedding model.
- Failed provider → fallback provider.

Add Redis caching and measure the cost and latency differences.

## 10. Observability and Tracing

*(Understanding what happens inside an AI application, tracking requests, identifying failures, and monitoring production performance.)*

Traditional backend monitoring is not enough for AI applications.

You need visibility into the model, prompts, retrieval process, agent execution, and generated responses.

**A. Logging**

- Application logs.
- Request logs.
- Response logs.
- Structured logging.
- Error logging.
- Model request logging.
- Tool execution logging.
- Retrieval logs.
- Prompt version logging.
- Token usage logging.

**B. Tracing**

- Distributed tracing.
- End-to-end request tracing.
- Trace IDs.
- Span IDs.
- Parent-child spans.
- Model call tracing.
- Agent execution tracing.
- Tool call tracing.
- RAG pipeline tracing.
- Retrieval tracing.
- Workflow tracing.

**C. Metrics**

- Request latency.
- Time to First Token.
- Tokens per second.
- Input token consumption.
- Output token consumption.
- Cost per request.
- Cost per user.
- Model error rate.
- API failure rate.
- Retrieval latency.
- Tool failure rate.
- Cache hit rate.
- Agent success rate.
- Throughput.
- Concurrency.

**D. Production monitoring**

- Latency spikes.
- Error spikes.
- Model provider outages.
- Rate-limit errors.
- Token budget monitoring.
- Unexpected cost increases.
- Failed workflows.
- Model degradation.
- Alerting.
- Incident investigation.
- Production dashboards.

**E. AI-specific observability**

- Prompt inspection.
- Retrieved context inspection.
- Model output inspection.
- Tool execution inspection.
- Agent trajectory inspection.
- Hallucination monitoring.
- Feedback monitoring.

**Technologies:**

- Langfuse
- LangSmith
- Arize Phoenix
- OpenTelemetry
- Grafana
- Prometheus
- Datadog
- Helicone

**Hands-on:**

Integrate Langfuse into your AI application.

Track one complete request from:

User input → Prompt → Retrieval → Model → Tool calls → Final response.

Identify where latency and cost are coming from.

## 11. Evals and Testing

*(Systematically measuring AI quality, correctness, reliability, safety, and performance.)*

This is one of the most overlooked parts of AI engineering.

Traditional software tests often expect deterministic outputs.

LLM outputs can vary, even when the same question is asked multiple times.

You need evaluation systems designed for probabilistic behaviour.

**A. Evaluation fundamentals**

- What are LLM evaluations?
- Evaluation datasets.
- Golden datasets.
- Test cases.
- Expected outputs.
- Ground-truth answers.
- Evaluation criteria.
- Evaluation pipelines.
- Regression testing.
- Benchmarking.
- Human evaluation.
- Automated evaluation.

**B. Model evaluation**

- Accuracy.
- Precision.
- Recall.
- F1 score.
- Exact match.
- Semantic similarity.
- Classification metrics.
- Generation quality.
- Reasoning evaluation.
- Instruction following.
- Structured output correctness.

**C. RAG evaluation**

- Context precision.
- Context recall.
- Context relevance.
- Faithfulness.
- Answer relevancy.
- Answer correctness.
- Retrieval quality.
- Citation accuracy.
- Groundedness.
- Reranker evaluation.

**D. Agent evaluation**

- Task completion rate.
- Tool selection accuracy.
- Tool execution correctness.
- Planning quality.
- Workflow completion.
- Number of unnecessary tool calls.
- Agent trajectory evaluation.
- Failure recovery.
- Human intervention rate.

**E. Security evaluation**

- Prompt injection testing.
- Jailbreak testing.
- PII leakage testing.
- Unauthorized tool execution.
- Data isolation tests.
- Toxicity and policy compliance.

**F. Testing strategies**

- Unit testing.
- Integration testing.
- End-to-end testing.
- Load testing.
- Stress testing.
- Adversarial testing.
- A/B testing.
- Regression testing.
- Online evaluation.
- Offline evaluation.

**Technologies:**

- Ragas
- DeepEval
- Promptfoo
- Inspect AI
- OpenAI Evals
- LangSmith
- Arize Phoenix

**Hands-on:**

Create 100 questions with expected answers for your RAG application.

Run them against different prompt versions and models.

Measure retrieval quality, answer correctness, hallucinations, and latency.

Whenever you change your implementation, rerun the evaluation suite.

## 12. Application Layer

*(Building the actual software product that users interact with and that connects all the underlying AI components.)*

This is where your existing full-stack and backend experience becomes particularly valuable.

AI engineering still requires strong conventional software engineering.

**A. Frontend engineering**

- React.
- Next.js.
- TypeScript.
- Chat interfaces.
- Streaming UI.
- Server-Sent Events (SSE).
- WebSockets.
- Markdown rendering.
- Code rendering.
- File uploads.
- Image and document previews.
- Conversation history.
- Loading and error states.
- AI response feedback.
- Human-in-the-loop interfaces.
- Tool execution visibility.
- Approval interfaces.

**B. Backend engineering**

- FastAPI.
- Python.
- Node.js.
- NestJS.
- REST APIs.
- GraphQL.
- API versioning.
- Authentication.
- Authorization.
- JWT.
- OAuth2.
- RBAC.
- Multi-tenancy.
- Session management.
- Background jobs.
- Asynchronous processing.
- Webhooks.
- Rate limiting.
- Request validation.
- Error handling.

**C. Database architecture**

- PostgreSQL.
- MongoDB.
- Redis.
- pgvector.
- Vector databases.
- Database migrations.
- Indexing.
- Transactions.
- Connection pooling.
- Data modeling.
- User-specific storage.
- Conversation storage.
- Agent state storage.

**D. Workflow engineering**

- Multi-step workflows.
- Background processing.
- Job queues.
- Task scheduling.
- Workflow orchestration.
- Retry mechanisms.
- State persistence.
- Workflow recovery.
- Human approval.
- Long-running tasks.
- Event-driven architecture.

**E. Streaming and real-time communication**

- Token streaming.
- Server-Sent Events.
- WebSockets.
- Streaming tool calls.
- Partial responses.
- Cancellation.
- Reconnection.
- Backpressure.
- Real-time notifications.

**F. Human-in-the-loop**

- Human approval.
- Human review.
- Human feedback.
- Manual intervention.
- Escalation workflows.
- Agent interruption.
- Resume after approval.
- Sensitive action confirmation.

**G. Product engineering**

- User experience.
- Error handling.
- Accessibility.
- Conversation design.
- AI interaction design.
- Cost visibility.
- User feedback.
- Usage limits.
- Subscription and billing.
- Multi-user support.

**Technologies:**

- React / Next.js
- TypeScript
- Python / FastAPI
- Node.js / NestJS
- PostgreSQL
- Redis
- Prisma / SQLAlchemy
- LangGraph
- Vercel AI SDK

**Hands-on:**

Build a complete AI-powered SaaS application with authentication, document upload, RAG, chat streaming, conversation history, and user-specific access control.

# Part 2. Important areas missing from the original 12 topics

The original list is good, but it is not a complete AI engineering roadmap without the following additional areas.

These are important enough to deserve their own study modules.

## 13. Python and Machine Learning Fundamentals

*(Understanding the programming and mathematical foundations behind modern AI systems.)*

Even if you primarily work with TypeScript and Node.js, Python is extremely important in the AI ecosystem.

**Python:**

- Python fundamentals.
- Data structures.
- Functions and decorators.
- OOP.
- Iterators and generators.
- List comprehensions.
- Asyncio and asynchronous programming.
- Type hints.
- Pydantic.
- Virtual environments.
- Package management.
- NumPy.
- Pandas.
- Jupyter Notebooks.

**Mathematics and ML fundamentals:**

- Linear algebra.
- Vectors and matrices.
- Matrix multiplication.
- Probability.
- Statistics.
- Distributions.
- Mean, median and variance.
- Derivatives.
- Gradient descent.
- Loss functions.
- Supervised learning.
- Unsupervised learning.
- Classification.
- Regression.
- Clustering.
- Neural networks.
- Deep learning.

**Libraries:**

- NumPy
- Pandas
- Scikit-learn
- PyTorch
- TensorFlow

You don't need advanced mathematics to start building LLM applications, but understanding the fundamentals will make the deeper concepts much easier.

## 14. Multimodal AI

*(Building applications that understand and generate different types of data, not just text.)*

Modern AI applications increasingly work with images, audio, video, and structured data.

**Topics:**

- Vision Language Models.
- Image understanding.
- Image classification.
- Object detection.
- Image generation.
- Image embeddings.
- OCR.
- Speech recognition.
- Speech-to-text.
- Text-to-speech.
- Audio understanding.
- Audio generation.
- Voice agents.
- Real-time voice interactions.
- Speaker identification.
- Video understanding.
- Video summarization.
- Frame extraction.
- Multimodal embeddings.
- Cross-modal retrieval.
- Multimodal RAG.

**Technologies:**

- OpenAI multimodal APIs.
- Gemini.
- Whisper.
- ElevenLabs.
- Hugging Face.
- Qwen-VL.
- CLIP.

**Hands-on:** Build an application where users upload an image, ask questions about it, and receive an answer. Then extend it to audio transcription and summarization.

## 15. AI Deployment, Infrastructure and MLOps / LLMOps

*(Taking AI applications from development to production and maintaining them reliably.)*

An AI application working on your laptop is very different from one serving thousands of users.

**Topics:**

- Docker.
- Docker Compose.
- Containerization.
- Linux fundamentals.
- Nginx.
- Reverse proxies.
- API gateways.
- Cloud infrastructure.
- AWS.
- Azure.
- Google Cloud.
- GPU infrastructure.
- Serverless deployment.
- Kubernetes fundamentals.
- CI/CD.
- GitHub Actions.
- Environment management.
- Secret management.
- Model deployment.
- Model versioning.
- Model registries.
- Model lifecycle management.
- Canary deployments.
- Blue-green deployments.
- Autoscaling.
- Infrastructure as Code.
- Disaster recovery.
- Backup and recovery.
- Production incident management.

**MLOps vs LLMOps:**

| MLOps                    | LLMOps                        |
| ------------------------ | ----------------------------- |
| Model training lifecycle | LLM application lifecycle     |
| Dataset management       | Prompt and context management |
| Model versioning         | Model and prompt versioning   |
| Model deployment         | LLM serving and orchestration |
| Model monitoring         | AI tracing and evaluations    |
| Training pipelines       | RAG and agent pipelines       |

**Technologies:**

- Docker
- AWS
- Kubernetes
- GitHub Actions
- MLflow
- Weights & Biases
- Hugging Face
- Terraform

## 16. AI Architecture and System Design

*(Designing scalable, maintainable, reliable, and cost-efficient AI systems.)*

This is where your existing software engineering and backend knowledge will help you.

**Topics:**

- AI application architecture.
- LLM application design patterns.
- Monolithic vs microservices architecture.
- Event-driven architecture.
- Distributed systems.
- Message queues.
- Kafka.
- RabbitMQ.
- Asynchronous processing.
- API gateways.
- Load balancing.
- Horizontal scaling.
- Database design.
- Caching strategies.
- Multi-tenancy.
- Fault tolerance.
- Circuit breakers.
- Retry mechanisms.
- Idempotency.
- Rate limiting.
- Backpressure.
- Service discovery.
- Data consistency.
- High availability.
- Disaster recovery.
- Cost optimization.
- Multi-model architecture.
- Model provider abstraction.
- Vendor lock-in.
- AI system capacity planning.

**Architecture patterns to understand:**

1. Basic LLM application.
2. RAG architecture.
3. Agentic workflow.
4. Multi-agent architecture.
5. Hybrid RAG + agent architecture.
6. Human-in-the-loop architecture.
7. Multi-model routing architecture.
8. Event-driven AI architecture.

You should be able to draw an architecture diagram and explain why you selected each component.

## 17. AI Governance, Privacy and Compliance

*(Ensuring AI systems are responsible, transparent, privacy-aware, and compliant with applicable requirements.)*

**Topics:**

- Responsible AI.
- AI ethics.
- Data privacy.
- Consent management.
- Data retention.
- Data deletion.
- GDPR fundamentals.
- India's Digital Personal Data Protection Act.
- Auditability.
- Explainability.
- Model transparency.
- Bias detection.
- Fairness.
- Human oversight.
- Risk classification.
- Data residency.
- Regulatory compliance.
- AI governance frameworks.
- Model documentation.
- Data lineage.
- Third-party model risk.

For enterprise AI applications, this becomes particularly important.

# Part 3. The technologies you should become familiar with

Don't try to learn every framework. Learn the underlying concepts and become productive with a carefully selected set of tools.

Here is a consolidated technology map.

| Engineering area    | Recommended tools           |
| ------------------- | --------------------------- |
| Programming         | Python, TypeScript          |
| AI APIs             | OpenAI, Anthropic, Gemini   |
| ML fundamentals     | NumPy, Pandas, Scikit-learn |
| Deep learning       | PyTorch                     |
| Model ecosystem     | Hugging Face                |
| Local inference     | Ollama, vLLM                |
| Embeddings          | Sentence Transformers       |
| RAG                 | LlamaIndex, LangChain       |
| Agent orchestration | LangGraph                   |
| Agent protocols     | MCP, A2A                    |
| Vector database     | Qdrant, pgvector            |
| Relational database | PostgreSQL                  |
| Caching             | Redis                       |
| Backend             | FastAPI, NestJS             |
| Frontend            | React, Next.js              |
| Validation          | Pydantic                    |
| AI evaluation       | Ragas, DeepEval             |
| Observability       | Langfuse, LangSmith         |
| Security            | OWASP, Presidio             |
| Model routing       | LiteLLM                     |
| Deployment          | Docker, AWS                 |
| CI/CD               | GitHub Actions              |
| Monitoring          | Prometheus, Grafana         |
| Testing             | Pytest, Vitest, Playwright  |

# Part 4. Your three-month learning and implementation roadmap

**12-week execution plan.**

One thing to emphasize: **three months is enough to become productive in AI application engineering and build substantial projects. It is not enough to master every topic in this roadmap.**

Your objective should be to develop working knowledge, build real applications, understand architecture, and be able to explain your engineering decisions.

The three months divide into phases.

## Month 1: Foundation + RAG (weeks 1 to 4)

| Week | Focus                                                                 |
| ---- | --------------------------------------------------------------------- |
| 1    | Python, ML fundamentals, LLMs, tokens, transformers, inference        |
| 2    | OpenAI / Gemini APIs, prompting, structured outputs, function calling |
| 3    | Embeddings, vector databases, chunking, retrieval, similarity search  |
| 4    | Complete RAG pipeline, document processing, hybrid search, reranking  |

**Deliverable:** Build a document-based AI knowledge assistant with citations.

## Month 2: Advanced AI application engineering (weeks 5 to 8)

| Week | Focus                                                  |
| ---- | ------------------------------------------------------ |
| 5    | Memory, sessions, conversation persistence, user state |
| 6    | Agents, tool calling, LangGraph, workflows, MCP        |
| 7    | Guardrails, security, routing, caching, multimodal AI  |
| 8    | Fine-tuning fundamentals, LoRA, model evaluation       |

**Deliverable:** Build a tool-using AI agent with memory, RAG, and human approval.

## Month 3: Production AI engineering (weeks 9 to 12)

| Week | Focus                                                           |
| ---- | --------------------------------------------------------------- |
| 9    | Evals, RAG evaluation, agent evaluation, regression testing     |
| 10   | Observability, tracing, logging, latency and cost optimization  |
| 11   | Docker, AWS deployment, CI/CD, production architecture          |
| 12   | Final project, testing, documentation, architecture explanation |

**Deliverable:** Deploy a complete AI application with monitoring, evaluations, security, and production-ready backend architecture.

## Suggested daily study schedule

Assuming around 3 hours daily:

| Activity                           | Time        |
| ---------------------------------- | ----------- |
| Learning concepts                  | 60 minutes  |
| Coding and experimentation         | 90 minutes  |
| Notes and revision                 | 20 minutes  |
| Reviewing architecture / debugging | 10 minutes  |
| **Total**                          | **3 hours** |

Spend more time coding than watching tutorials.

# Part 5. Three projects you should build

Don't build 15 disconnected mini-projects. Build three progressively more capable applications.

**Project 1: Enterprise Knowledge Assistant (Month 1)**

- Document ingestion.
- PDF / DOCX parsing.
- Embeddings.
- PostgreSQL + pgvector.
- RAG.
- Semantic search.
- Source citations.
- Authentication and permissions.

**Project 2: AI Research and Workflow Agent (Month 2)**

- LangGraph.
- Tool calling.
- Web search.
- MCP.
- Memory.
- Multi-step execution.
- Agent state persistence.
- Human approval.

**Project 3: Production AI SaaS Platform (Month 3)**

- React / Next.js.
- FastAPI.
- PostgreSQL.
- Redis.
- RAG + Agents.
- Model routing.
- Guardrails.
- Evals.
- Langfuse.
- Docker.
- AWS deployment.
- CI/CD.

Evolve Project 1 into Project 2 and eventually into Project 3, instead of creating three completely unrelated codebases.

# Part 6. What you should be able to explain after three months

Use this as your competency checklist (28 items).

**1. AI fundamentals**

- [ ] Explain how LLMs work at a high level.
- [ ] Explain tokens, context windows and inference.
- [ ] Understand model parameters and transformer architecture.
- [ ] Compare proprietary and open-weight models.
- [ ] Explain GPU, VRAM, quantization and KV cache.

**2. LLM application development**

- [ ] Integrate multiple LLM providers.
- [ ] Design system and developer prompts.
- [ ] Implement structured outputs and function calling.
- [ ] Build streaming AI APIs.
- [ ] Manage conversation history and state.

**3. RAG and data**

- [ ] Build an end-to-end document ingestion pipeline.
- [ ] Generate and store embeddings.
- [ ] Implement vector similarity search.
- [ ] Implement hybrid search and reranking.
- [ ] Build permission-aware RAG with citations.
- [ ] Evaluate retrieval and answer quality.

**4. Agents and memory**

- [ ] Build agents using LangGraph.
- [ ] Implement tool calling and MCP.
- [ ] Build multi-step workflows.
- [ ] Implement persistent user memory.
- [ ] Implement human approval and failure recovery.

**5. Production engineering**

- [ ] Implement guardrails and security checks.
- [ ] Implement model routing and caching.
- [ ] Monitor latency, tokens and cost.
- [ ] Implement LLM and RAG evaluations.
- [ ] Deploy using Docker and AWS.
- [ ] Build CI/CD and production monitoring.
- [ ] Explain AI architecture and trade-offs.

# Part 7. Recommendations on what to prioritize

There is a difference between knowing the entire AI stack and being able to build something with it.

For a three-month timeline, prioritize these areas:

| Priority | Area                                    | Depth                                 |
| -------- | --------------------------------------- | ------------------------------------- |
| 1        | Python + LLM APIs                       | Strong                                |
| 2        | Prompt engineering + structured outputs | Strong                                |
| 3        | Embeddings + RAG                        | Very strong                           |
| 4        | Vector databases + retrieval            | Very strong                           |
| 5        | Agents + LangGraph + tools              | Very strong                           |
| 6        | Memory + state management               | Strong                                |
| 7        | Evals + observability                   | Strong                                |
| 8        | AI security + guardrails                | Strong                                |
| 9        | Backend + AI architecture               | Very strong                           |
| 10       | Deployment + LLMOps                     | Strong                                |
| 11       | Multimodal AI                           | Working knowledge                     |
| 12       | Fine-tuning                             | Fundamentals + one practical exercise |
| 13       | GPU infrastructure                      | Fundamentals                          |

**A few things to deliberately avoid initially:**

- Trying to train an LLM from scratch.
- Spending weeks learning advanced GPU programming.
- Implementing complicated multi-agent systems before understanding single agents.
- Learning five orchestration frameworks simultaneously.
- Jumping into fine-tuning before understanding prompting and RAG.
- Building complex Kubernetes infrastructure before successfully deploying a simpler AI application.

You can explore these later.

# Final perspective

Approach this as an engineer, not as someone collecting AI buzzwords.

For every technology you learn, ask yourself:

1. What problem does this solve?
2. Why does this component exist?
3. What happens internally?
4. What alternatives are available?
5. What are its limitations?
6. How does it communicate with other components?
7. How would I implement it in a production application?
8. How would I test, monitor, secure, and optimize it?

And one particularly important recommendation: **don't abandon your backend engineering strengths to become an AI engineer. Combine them.**

Python + LLMs + RAG + Agents + Backend Architecture + Production Engineering is a strong direction.

Your existing Node.js, TypeScript, SQL, PostgreSQL, Redis, API and system-design knowledge gives you a foundation to build on. Use that advantage rather than starting an entirely new engineering journey.

**Your three-month target should be this:**

Be capable of independently designing and building an AI-powered application, explaining its architecture, integrating models and data, implementing agents, evaluating quality, securing the system, and deploying it to production.

That is a much more meaningful milestone than saying you have completed 20 AI courses.
