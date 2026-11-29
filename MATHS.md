# Maths track

The maths behind AI engineering, precisely, in 12 weekly modules that run alongside the main plan.

- **Time:** 45 min a day on top of the 3-hour plan, about 5 h a week, 60 h in total.
- **Timing:** each module lands just before the AI chapter that uses it (chapter numbers point to
  [INDEX.md](INDEX.md)).
- **Method:** for every module, (1) watch or read the resource, (2) work the formulas by hand on paper
  with tiny numbers, (3) implement them in NumPy from scratch, (4) check against a library.
- **Rule:** never move on from a formula you can't compute by hand for a 2 by 2 or 3-element example.

## The 12 modules at a glance

| Wk | Module | Feeds into |
|---|---|---|
| 1 | Notation, functions, exponentials and logs | everything |
| 2 | Vectors, norms, dot product, similarity | ch 5 embeddings |
| 3 | Matrices and linear layers | ch 2 transformers, ch 5 vector search |
| 4 | Retrieval maths: TF-IDF, BM25, ranking metrics | ch 5 hybrid search, reranking |
| 5 | Probability foundations | ch 6 memory, ch 7 agents |
| 6 | Softmax and sampling | ch 4 prompting, ch 9 routing |
| 7 | Calculus: derivatives, chain rule, gradients | ch 11 fine-tuning |
| 8 | Optimization, loss and low-rank matrices | ch 11 fine-tuning, LoRA |
| 9 | Statistics for evals | ch 12 evals |
| 10 | Production numbers: percentiles, throughput, cost | ch 13 observability, ch 9 caching |
| 11 | Information theory | ch 11 fine-tuning, ch 12 evals |
| 12 | Transformer maths, end to end | ch 3 inference, ch 14 deployment |

## Core resources (all free)

| Short name | Resource |
|---|---|
| **MML** | Deisenroth, Faisal and Ong, *Mathematics for Machine Learning* (Cambridge, 2020), free PDF at mml-book.github.io |
| **3B1B** | 3Blue1Brown video series: *Essence of linear algebra*, *Essence of calculus*, *Neural networks* (includes GPT and attention) |
| **Strang** | Gilbert Strang, MIT 18.06 Linear Algebra, MIT OpenCourseWare |
| **Stat 110** | Blitzstein and Hwang, *Introduction to Probability*, free PDF at probabilitybook.net, with Harvard Stat 110 lectures |
| **IIR** | Manning, Raghavan and Schutze, *Introduction to Information Retrieval*, free online at nlp.stanford.edu/IR-book |
| **Karpathy** | Andrej Karpathy, *Neural Networks: Zero to Hero* (YouTube), starting with the micrograd video |
| **Olah** | Chris Olah, *Visual Information Theory* (colah.github.io) |
| **StatQuest** | Josh Starmer's StatQuest videos, for statistics |

---

## Week 1. Notation, functions, exponentials and logs

**Learn**
- Sets, functions $f: \mathbb{R}^n \to \mathbb{R}$, domain and range.
- Summation and product notation: $\sum_{i=1}^{n} x_i$, $\prod_{i=1}^{n} p_i$.
- Exponentials and logarithms: $e^{a+b} = e^a e^b$, $\log(ab) = \log a + \log b$, $\log(a^k) = k \log a$.
- Why logs turn products into sums: $\log \prod_i p_i = \sum_i \log p_i$ (this is why models work with log-probabilities, so tiny numbers don't underflow).
- Sigmoid $\sigma(x) = \frac{1}{1 + e^{-x}}$, output in $(0, 1)$.
- Reading Greek letters and subscripts fluently: $\theta$ (parameters), $\eta$ (learning rate), $\mu$, $\sigma$.

**Why for AI:** every later formula uses this notation. Log-probabilities appear in sampling, loss functions, perplexity and API `logprobs`.

**Practice:** multiply 50 probabilities of 0.01 in Python and watch it underflow toward 0; then sum their logs instead.

**Resource:** MML ch 1 and 2.1; Khan Academy "Exponential and logarithmic functions".

## Week 2. Vectors, norms, dot product, similarity

**Learn**
- A vector $\mathbf{x} \in \mathbb{R}^n$; addition, scaling, linear combinations.
- Norms: $\lVert \mathbf{x} \rVert_1 = \sum_i |x_i|$, $\lVert \mathbf{x} \rVert_2 = \sqrt{\sum_i x_i^2}$.
- Dot product: $\mathbf{a} \cdot \mathbf{b} = \sum_i a_i b_i = \lVert \mathbf{a} \rVert \lVert \mathbf{b} \rVert \cos\theta$.
- Cosine similarity: $\cos\theta = \dfrac{\mathbf{a} \cdot \mathbf{b}}{\lVert \mathbf{a} \rVert \, \lVert \mathbf{b} \rVert}$, in $[-1, 1]$.
- Euclidean distance: $d(\mathbf{a}, \mathbf{b}) = \lVert \mathbf{a} - \mathbf{b} \rVert_2$.
- Key identity for unit vectors: $\lVert \mathbf{a} - \mathbf{b} \rVert^2 = 2 - 2\cos\theta$. So on normalized embeddings, cosine, dot product and Euclidean distance give the **same ranking**.
- Projection, orthogonality ($\mathbf{a} \cdot \mathbf{b} = 0$), unit vectors and normalization.

**Why for AI:** embeddings are vectors; "semantic search" is ranking by cosine or dot product (ch 5). The identity above tells you which distance setting in a vector database actually matters.

**Practice:** implement `cosine`, `dot` and `euclidean` in NumPy; embed 10 sentences with a small Sentence Transformers model; show all three metrics rank the same after normalizing.

**Resource:** 3B1B *Essence of linear algebra* ep 1 to 3 and 9 (dot products); MML ch 3.1 to 3.4.

## Week 3. Matrices and linear layers

**Learn**
- Matrix $A \in \mathbb{R}^{m \times n}$; matrix-vector $A\mathbf{x}$ as a linear transformation.
- Matrix multiplication: $(AB)_{ij} = \sum_k A_{ik} B_{kj}$; shapes $(m \times n)(n \times p) = (m \times p)$; cost $m \cdot n \cdot p$ multiply-adds.
- Transpose, identity, inverse, rank, linear independence, span, basis.
- A neural network layer: $\mathbf{y} = W\mathbf{x} + \mathbf{b}$; a batch of inputs as rows of a matrix $Y = XW^\top + \mathbf{b}$.
- Similarity of one query against a whole index in one step: $\mathbf{s} = E\mathbf{q}$ (rows of $E$ are document embeddings).
- Broadcasting and shape reasoning in NumPy.

**Why for AI:** a transformer is mostly matrix multiplications; GPUs exist to do them fast (ch 2, ch 3). Brute-force vector search is a single matrix-vector product (ch 5).

**Practice:** build a 2-layer network forward pass by hand in NumPy; then score 10,000 random embeddings against one query with `E @ q` and take the top 5 with `argpartition`.

**Resource:** 3B1B *Essence of linear algebra* ep 4 to 8; Strang 18.06 lectures 1 to 3; MML ch 2.

## Week 4. Retrieval maths: TF-IDF, BM25, ranking metrics

**Learn**
- Term frequency and inverse document frequency: $\text{tf-idf}(t, d) = \text{tf}(t, d) \cdot \log \frac{N}{\text{df}(t)}$.
- BM25:
  $$\text{score}(D, Q) = \sum_{q_i \in Q} \text{IDF}(q_i) \cdot \frac{f(q_i, D)\,(k_1 + 1)}{f(q_i, D) + k_1 \left(1 - b + b \frac{|D|}{\text{avgdl}}\right)}$$
  with typical $k_1 \in [1.2, 2.0]$, $b = 0.75$. Understand what $k_1$ (term saturation) and $b$ (length normalization) do.
- Ranking metrics: precision@k, recall@k, MRR $= \frac{1}{|Q|} \sum_i \frac{1}{\text{rank}_i}$,
  $\text{DCG@}k = \sum_{i=1}^{k} \frac{rel_i}{\log_2(i+1)}$, $\text{NDCG@}k = \frac{\text{DCG@}k}{\text{IDCG@}k}$.
- Hybrid search fusion, for example Reciprocal Rank Fusion: $\text{RRF}(d) = \sum_r \frac{1}{k + \text{rank}_r(d)}$, commonly $k = 60$.
- Intuition for approximate nearest neighbour (ANN) search: trade a little recall for a lot of speed (HNSW graphs, IVF clusters).

**Why for AI:** hybrid search, reranking and retrieval evaluation in ch 5 are exactly these formulas.

**Practice:** implement BM25 and RRF from scratch over 50 short documents; compute recall@5 and MRR for 10 queries with known answers; compare BM25, embeddings and RRF.

**Resource:** IIR ch 6 (tf-idf), ch 8 (evaluation), ch 11.4.3 (BM25).

## Week 5. Probability foundations

**Learn**
- Sample space, events, random variables (discrete and continuous).
- Joint, marginal and conditional probability: $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$.
- Bayes' rule: $P(A \mid B) = \frac{P(B \mid A)\,P(A)}{P(B)}$.
- Independence: $P(A \cap B) = P(A)P(B)$.
- Distributions: Bernoulli, binomial, categorical, uniform, Gaussian $\mathcal{N}(\mu, \sigma^2)$.
- Expectation $\mathbb{E}[X] = \sum_x x\,p(x)$, variance $\text{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2$, linearity of expectation.
- Chain rule of probability: $P(x_1, \ldots, x_T) = \prod_{t=1}^{T} P(x_t \mid x_{<t})$. **This is literally how an LLM defines the probability of a text.**

**Why for AI:** an LLM is a conditional probability model over the next token (ch 2). Agent success rates, flaky tool calls and retries are probability questions (ch 7): if a step succeeds with $p = 0.95$, ten independent steps all succeed with $0.95^{10} \approx 0.60$.

**Practice:** simulate a 10-step agent with per-step success 0.95, 10,000 times; check the simulated rate against $0.95^{10}$. Work three Bayes problems by hand.

**Resource:** Stat 110 book ch 1 to 4 (or lectures 1 to 12); MML ch 6.1 to 6.5.

## Week 6. Softmax and sampling

**Learn**
- Logits and softmax: $\text{softmax}(\mathbf{z})_i = \frac{e^{z_i}}{\sum_j e^{z_j}}$.
- Numerical stability: subtract $\max_j z_j$ before exponentiating (same result, no overflow).
- Temperature: $p_i = \text{softmax}(\mathbf{z}/T)_i$. $T \to 0$ approaches greedy argmax; $T > 1$ flattens the distribution.
- Greedy decoding vs sampling; top-k (keep the $k$ most likely tokens); top-p or nucleus sampling (keep the smallest set whose cumulative probability $\geq p$), then renormalize.
- Log-probabilities from APIs: confidence signals, and $\log p(\text{sequence}) = \sum_t \log p(x_t \mid x_{<t})$.
- Why the same prompt gives different answers, and what "deterministic" really requires.

**Why for AI:** every generation setting you pass to an API is this maths (ch 4). Routing and confidence-based fallbacks can use logprobs (ch 9).

**Practice:** implement softmax, temperature, top-k and top-p on a hand-made logit vector of 8 tokens; plot the distribution at $T = 0.2, 1, 2$; sample 1,000 times and check the frequencies.

**Resource:** 3B1B *Neural networks* ch 5 ("But what is a GPT?"), softmax section; MML ch 6.

## Week 7. Calculus: derivatives, chain rule, gradients

**Learn**
- Derivative as rate of change; rules: power, product, quotient, $\frac{d}{dx} e^x = e^x$, $\frac{d}{dx} \log x = \frac{1}{x}$.
- Chain rule: $\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}$.
- Partial derivatives and the gradient $\nabla_\theta L = \left(\frac{\partial L}{\partial \theta_1}, \ldots, \frac{\partial L}{\partial \theta_n}\right)$, which points uphill.
- Sigmoid derivative: $\sigma'(x) = \sigma(x)(1 - \sigma(x))$.
- Computational graphs and backpropagation: the chain rule applied backwards through every operation.
- Matrix calculus essentials: for $\mathbf{y} = W\mathbf{x}$, $\frac{\partial L}{\partial W} = \frac{\partial L}{\partial \mathbf{y}} \mathbf{x}^\top$. Jacobians at a reading level.

**Why for AI:** training and fine-tuning (ch 11) are "compute the gradient of the loss, step downhill". Backprop is just this chain rule, automated.

**Practice:** follow Karpathy's micrograd video and build micrograd yourself (a tiny autograd engine, about 100 lines); verify one gradient numerically with $\frac{f(x+h) - f(x-h)}{2h}$.

**Resource:** 3B1B *Essence of calculus* ep 1 to 4; Karpathy micrograd video; MML ch 5.

## Week 8. Optimization, loss and low-rank matrices

**Learn**
- Gradient descent: $\theta \leftarrow \theta - \eta \nabla_\theta L(\theta)$. Learning rate too high diverges, too low crawls.
- Stochastic and mini-batch gradient descent; epochs; batch size and gradient noise.
- Momentum, and Adam:
  $m_t = \beta_1 m_{t-1} + (1 - \beta_1) g_t$, $v_t = \beta_2 v_{t-1} + (1 - \beta_2) g_t^2$,
  $\hat{m}_t = \frac{m_t}{1 - \beta_1^t}$, $\hat{v}_t = \frac{v_t}{1 - \beta_2^t}$,
  $\theta_t = \theta_{t-1} - \eta \frac{\hat{m}_t}{\sqrt{\hat{v}_t} + \epsilon}$.
- Loss functions: mean squared error, binary and categorical cross-entropy $L = -\sum_i y_i \log \hat{y}_i$.
- Overfitting, regularization (weight decay), learning-rate schedules (warmup, cosine decay).
- Eigenvalues $A\mathbf{v} = \lambda \mathbf{v}$; singular value decomposition $A = U \Sigma V^\top$; the best rank-$r$ approximation keeps the top $r$ singular values (Eckart and Young theorem).
- **LoRA maths:** $W' = W + \Delta W$, $\Delta W = BA$, $B \in \mathbb{R}^{d \times r}$, $A \in \mathbb{R}^{r \times k}$, $r \ll \min(d, k)$.
  Trainable parameters drop from $dk$ to $r(d + k)$. For $d = k = 4096$, $r = 8$: from 16,777,216 to 65,536, about **0.39%**.

**Why for AI:** this is everything inside fine-tuning (ch 11): the optimizer, the loss, the learning rate you set, and why LoRA fits on small GPUs.

**Practice:** fit a line with plain gradient descent, then with Adam, from scratch; take the SVD of a 100 by 100 matrix and plot reconstruction error against rank $r$.

**Resource:** MML ch 4 (decompositions) and ch 7 (optimization); 3B1B *Neural networks* ch 2; LoRA paper (Hu et al., 2021), sections 1 to 4.

## Week 9. Statistics for evals

**Learn**
- Descriptive statistics: mean, median, variance, standard deviation, quantiles.
- Sampling distributions and the standard error of a proportion: $SE = \sqrt{\frac{p(1-p)}{n}}$.
- 95% confidence interval $\approx \hat{p} \pm 1.96 \cdot SE$.
  **Worked example:** 80% on 100 eval questions gives $SE = 0.04$, so the interval is about 72% to 88%. A new prompt scoring 84% on the same 100 is **not** a proven improvement.
- Paired comparisons: run both versions on the same questions; McNemar's test or a paired bootstrap.
- Hypothesis tests, p-values, and what they do not mean; multiple comparisons.
- Bootstrap resampling to get intervals for any metric.
- Classification metrics: confusion matrix, precision $= \frac{TP}{TP + FP}$, recall $= \frac{TP}{TP + FN}$, $F_1 = \frac{2PR}{P + R}$, accuracy and why it misleads on imbalanced data.
- Inter-rater agreement for LLM-as-judge (Cohen's kappa) at a reading level.

**Why for AI:** evals (ch 12) are statistics. Without this you will ship "improvements" that are noise.

**Practice:** take two sets of 100 pass/fail eval results; compute both accuracies, a bootstrap 95% interval for the difference, and McNemar's test; decide if the change is real.

**Resource:** StatQuest videos on confidence intervals, p-values and the bootstrap; Stat 110 ch 10 (limit theorems).

## Week 10. Production numbers: percentiles, throughput, cost

**Learn**
- Why averages lie: p50, p95 and p99 latency; long tails; percentiles do not average across servers.
- Throughput vs latency; Little's law $L = \lambda W$ (requests in flight = arrival rate times time in system).
- Tokens per second and time to first token; how prefill and decode split latency.
- Cost per request: $\text{cost} = \frac{n_{in} \cdot p_{in} + n_{out} \cdot p_{out}}{10^6}$ with prices per million tokens.
- Expected cost with caching at hit rate $h$: $\mathbb{E}[c] = h \cdot c_{hit} + (1 - h) \cdot c_{miss}$.
- Routing savings: if a fraction $f$ of traffic goes to a model costing a fraction $r$ of the big one, cost becomes $f r + (1 - f)$ of the original.
- Error budgets and rates: success rate over a window, retries and their effect on load.

**Why for AI:** observability dashboards (ch 13) and routing and caching decisions (ch 9) are these numbers.

**Practice:** generate 10,000 synthetic latencies from a log-normal distribution; compute the mean, p50, p95 and p99; model the monthly cost of 1 million requests with and without a 40% cache hit rate.

**Resource:** Google SRE book, ch 4 ("Service Level Objectives"), free at sre.google; any queueing primer on Little's law.

## Week 11. Information theory

**Learn**
- Information content of an event: $-\log_2 p$ bits.
- Entropy: $H(p) = -\sum_x p(x) \log p(x)$ (average surprise; maximal for uniform).
- Cross-entropy: $H(p, q) = -\sum_x p(x) \log q(x)$.
- KL divergence: $D_{KL}(p \parallel q) = \sum_x p(x) \log \frac{p(x)}{q(x)} \geq 0$, and $H(p, q) = H(p) + D_{KL}(p \parallel q)$.
- **The LLM training loss** is the average negative log-likelihood of the next token:
  $L(\theta) = -\frac{1}{T} \sum_{t=1}^{T} \log p_\theta(x_t \mid x_{<t})$.
- Perplexity: $\text{PPL} = \exp(L)$ (the effective number of choices the model is unsure between).
- Where KL appears: the penalty in RLHF and DPO that keeps a tuned model close to the original, and knowledge distillation.

**Why for AI:** this is what "loss" means when you fine-tune (ch 11), what perplexity measures in evals (ch 12), and why tuned models are held close to their base.

**Practice:** compute entropy, cross-entropy and KL for two small hand-made distributions; compute the perplexity of a small open model on a paragraph using its token log-probabilities.

**Resource:** Olah, *Visual Information Theory*; MacKay, *Information Theory, Inference, and Learning Algorithms* (free), ch 2; DPO paper (Rafailov et al., 2023), section 4, for the KL term.

## Week 12. Transformer maths, end to end

**Learn**
- Embedding lookup and positional information: sinusoidal $PE_{(pos, 2i)} = \sin\left(\frac{pos}{10000^{2i/d}}\right)$, $PE_{(pos, 2i+1)} = \cos\left(\frac{pos}{10000^{2i/d}}\right)$; modern models mostly use rotary embeddings (RoPE).
- Scaled dot-product attention:
  $$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right) V$$
  **Why $\sqrt{d_k}$:** if query and key entries have mean 0 and variance 1, $\mathbf{q} \cdot \mathbf{k}$ has variance $d_k$; dividing by $\sqrt{d_k}$ keeps it near 1 so the softmax does not saturate.
- Causal masking; multi-head attention as several attentions in parallel subspaces, concatenated and projected.
- Layer norm: $y = \gamma \frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}} + \beta$; residual connections $x + f(x)$.
- **Parameter count** of a standard GPT-style block with a 4x feed-forward layer: about $12 d_{model}^2$ per layer, so about $12 \, n_{layers} \, d_{model}^2$ in total (plus embeddings). For $d = 4096$, 32 layers: about 6.4 billion.
- **Memory:** weights $\approx$ parameters times bytes per parameter. A 7B model: about 14 GB in fp16 (2 bytes), about 3.5 GB in 4-bit (0.5 bytes), plus overhead.
- **KV cache:** bytes $= 2 \times n_{layers} \times n_{kv\_heads} \times d_{head} \times \text{seq\_len} \times \text{batch} \times \text{bytes}$.
  Llama 2 7B (32 layers, 32 heads, $d_{head} = 128$, fp16) needs 0.5 MB per token, about **2 GB for a 4,096-token context**.
- Compute rules of thumb: about $2N$ FLOPs per token to run a model with $N$ parameters, about $6N$ per token to train it.

**Why for AI:** you can now read the attention formula, size a GPU for a model (ch 3), explain why long contexts are expensive, and plan deployment memory (ch 14).

**Practice:** implement single-head causal attention in NumPy for 4 tokens with $d_k = 8$ and check the masking; then write a small calculator that, given a model's config, prints parameter count, weight memory in fp16 and 4-bit, and KV-cache size per 1,000 tokens.

**Resource:** 3B1B *Neural networks* ch 6 ("Attention in transformers"); Vaswani et al., *Attention Is All You Need* (2017), section 3; Karpathy "Let's build GPT: from scratch, in code, spelled out".

---

## After week 12: going deeper (optional, about 8 weeks)

| Area | Go deeper with |
|---|---|
| Linear algebra | Strang 18.06 in full, plus the problem sets |
| Probability | Stat 110 book and lectures in full |
| ML maths | MML part II: ch 8 to 12 (models and data, regression, PCA, mixture models, SVMs) |
| Neural networks | Karpathy *Zero to Hero* in full, up to building a GPT tokenizer |
| Information theory | MacKay, *Information Theory, Inference, and Learning Algorithms* (free), ch 1, 2 and 4 |
| Optimization | Boyd and Vandenberghe, *Convex Optimization* (free), ch 1 to 3, for depth only |

## Maths checklist

- [ ] I can compute cosine similarity, dot product and Euclidean distance by hand and explain why they rank normalized embeddings the same.
- [ ] I can multiply matrices by hand, state the shapes and the cost, and write a layer as $W\mathbf{x} + \mathbf{b}$.
- [ ] I can compute BM25, recall@k, MRR and NDCG for a small example.
- [ ] I can apply Bayes' rule and compute the success rate of a multi-step agent.
- [ ] I can compute softmax with temperature, top-k and top-p by hand.
- [ ] I can apply the chain rule through a small computational graph and built micrograd.
- [ ] I can write the gradient descent and Adam updates and compute LoRA's parameter savings.
- [ ] I can tell whether an eval improvement is real, using a confidence interval or a paired test.
- [ ] I can compute p95 latency and the cost effect of caching and routing.
- [ ] I can define entropy, cross-entropy, KL and perplexity, and explain the LLM training loss.
- [ ] I can write the attention formula, explain $\sqrt{d_k}$, and size a model's weights and KV cache.
