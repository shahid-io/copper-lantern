# Source: the AI engineering stack reel

Notes from an Instagram reel by Saloni Rakholiya (@bhookhdiaries), posted 2026-11-29:
https://www.instagram.com/reel/DgUQhjyJyjC/

> "Here's the entire AI engineering stack explained in 60 seconds with zero fluff."

Her caption: "looking to start getting into ai? here's the stack: go over each of them and pick what
you want to go deeper into."

She builds it bottom up, in four layers and twelve parts.


## Layer 1: The foundation

| # | Part | What she said |
|---|---|---|
| 1 | **Compute and inference** | The GPUs and the serving engines running the math. |
| 2 | **Foundation models** | Your core reasoning engine: open weights, or an API. |

## Layer 2: Context and behaviour

| # | Part | What she said |
|---|---|---|
| 3 | **Prompting** | Your instruction layer for behaviour and formatting. |
| 4 | **Data and RAG** | Pipelines, embeddings and vector search, injecting live, private facts. |
| 5 | **Memory** | Tracks user state across sessions. |
| 6 | **Fine-tuning** | Adapting weights for niche styles, jargon or strict schemas. |

## Layer 3: Execution and control

| # | Part | What she said |
|---|---|---|
| 7 | **Agents and tools** | Giving the model APIs and multi-step orchestration to take action. |
| 8 | **Guardrails** | Hard code blocking prompt injections, PII and bad outputs. |
| 9 | **Routing and caching** | Sending simple tasks to smaller models and reusing responses to cut latency and cost. |

## Layer 4: Visibility and delivery

| # | Part | What she said |
|---|---|---|
| 10 | **Observability and tracing** | Logging every token, latency spike and failure in production. |
| 11 | **Evals** | Automated testing to catch regressions before users do. |
| 12 | **The application layer** | The actual UI, streaming and human-in-the-loop workflows users actually touch. |

> "That is the whole stack."

## The stack at a glance

```
  4  VISIBILITY AND DELIVERY   10 observability + tracing   11 evals   12 application layer
  3  EXECUTION AND CONTROL      7 agents + tools   8 guardrails   9 routing + caching
  2  CONTEXT AND BEHAVIOUR      3 prompting   4 data + RAG   5 memory   6 fine-tuning
  1  FOUNDATION                 1 compute + inference   2 foundation models
```

## Full transcript

Transcribed from the reel's audio (faster-whisper medium.en) and checked against her on-screen
captions. Her captions write #4 as "data and drag"; from what she describes (pipelines, embeddings,
vector search), the word is RAG.

```
[  0.0]  Here's the entire AI engineering stack explained in 60 seconds with zero fluff.
[  4.9]  Save this cheat sheet for later.
[  7.2]  Start at the foundation.
[  8.4]  1. Compute and inference.
[ 10.7]  These are the GPUs and the serving engines running the math.
[ 13.7]  2. The foundation models.
[ 15.8]  These are your core reasoning engine, open weights, or API.
[ 19.5]  Next is the context and behavior layers, which brings me to
[ 22.3]  3. Prompting.
[ 24.3]  Your instruction layer for behavior and formatting.
[ 26.8]  4. Data and RAG.
[ 28.8]  Pipelines, embeddings, and vector search injecting live, private facts.
[ 33.2]  5. Memory.
[ 35.2]  To track user state across sessions.
[ 37.2]  6. Fine-tuning.
[ 39.2]  Adapting weights for niche styles, jargon, or strict schemas.
[ 42.8]  Then comes execution and control, which includes
[ 45.6]  7. Agents and tools.
[ 47.8]  Giving the model APIs and multi-step orchestration to take action.
[ 51.7]  8. Guardrails.
[ 53.7]  Hard code blocking prompt injections, PII, and bad outputs.
[ 57.4]  9. Routing and caching.
[ 60.0]  Sending simple tasks to smaller models and reusing responses to cut latency and cost.
[ 65.0]  Finally, the visibility and delivery, which brings me to
[ 68.1]  10. Observability and tracing.
[ 70.7]  Logging every token, latency spike, and failure in production.
[ 74.5]  11. Evals.
[ 76.5]  Automated testing to catch regressions before users do.
[ 80.1]  And 12. The application layer.
[ 82.1]  The actual UI, streaming, and human-in-the-loop workflows users actually touch.
[ 87.1]  That is the whole stack.
[ 88.1]  Follow for more.
```
