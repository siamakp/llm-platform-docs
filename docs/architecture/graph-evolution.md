# Evolution of the LLM State Graph

This document explains how a simple chat graph can evolve into the current
blueprint in `ChatBlueprint`, and how it can continue to grow for advanced,
high-accuracy use cases.

Current implementation reference:
- `src/llm_app_foundry/blueprints/chat_blueprint.py`

## 1. Minimal Chat Graph

At the beginning, the graph can be just one model call:

- `START -> llm -> END`

```mermaid
flowchart TD
  A([START]) --> B[llm]
  B --> C([END])
```

When this is enough:
- General chat
- No external APIs or tools
- No private knowledge retrieval

Main limitation:
- The model only knows what is in its prompt and pretraining.

## 2. Add Tool Calling

Next step: allow the model to call tools (API clients, calculators, internal
functions, workflow actions).

- `START -> llm`
- `llm -> tools -> llm` (loop while tool calls are needed)
- `llm -> END` (when no tool call is needed)

```mermaid
flowchart TD
  A([START]) --> B[llm]
  B -->|tool call| D[tools]
  D --> B
  B -->|final answer| C([END])
```

In this repository, that loop is implemented with LangGraph's
`tools_condition` and `ToolNode`.

## 3. Add Retriever (RAG)

Then add retrieval so the assistant can use private or domain-specific data.

- `START -> retriever -> llm -> END`
- Plus optional tool loop from `llm`.

Conceptually:
- Retriever queries one or more stores.
- Retrieved documents are added to context.
- LLM answers with grounded information.

```mermaid
flowchart TD
  A([START]) --> R[retriever]
  R --> B[llm]
  B -->|tool call| D[tools]
  D --> B
  B -->|final answer| C([END])
```

## 4. Add Mixer (Separate Step)

Retriever and mixer are best treated as separate evolution steps.

Why separate:
- Sometimes retriever output is already in the right format and can be passed
  directly to the model.
- In more controlled systems, you need a deterministic place to normalize,
  trim, annotate, and inject context.

With a mixer:
- `START -> retriever -> mixer -> llm -> END`

```mermaid
flowchart TD
  A([START]) --> R[retriever]
  R --> M[mixer]
  M --> B[llm]
  B -->|tool call| D[tools]
  D --> B
  B -->|final answer| C([END])
```

When a mixer is especially important:
- You retrieve from multiple stores and need consistent formatting.
- You must merge, deduplicate, or compress retrieved passages.
- You want strict prompt structure (for example, context blocks and source
  labels).
- You need policy controls before LLM usage (masking sensitive fields,
  filtering low-quality snippets).

In this project, `MixerNode` injects formatted retrieval context as a system
message before the LLM step.

## 5. Add Planner First (Current Blueprint)

A planner-first design is the current state in `chat_blueprint.py`:

- `START -> planner -> router_after_planner`
- Router decides:
  - `retriever -> mixer -> llm`
  - or directly `llm`
- Then `llm -> tools -> llm` loop when needed
- End at `END`

```mermaid
flowchart TD
  A([START]) --> P[planner]
  P --> Q{router_after_planner}
  Q -->|needs RAG| R[retriever]
  R --> M[mixer]
  M --> B[llm]
  Q -->|no RAG needed| B
  B -->|tool call| D[tools]
  D --> B
  B -->|final answer| C([END])
```

Common reasons to start with planner:
- Cost control: skip retrieval when unnecessary.
- Latency reduction: avoid retrieval and extra nodes for simple queries.
- Better routing: choose relevant stores instead of querying everything.
- Higher precision: retrieval is intentional, not automatic noise.
- Clearer state: planner can write structured retrieval intent into graph
  state.
- Better observability: explicit decision point for debugging and analytics.

Planner implementation note:
- The planner itself typically uses an LLM for reasoning and routing logic.
- That planner LLM can usually be a smaller, cheaper model because the task is
  narrow (classify intent, select stores, emit retrieval queries).
- Keep the stronger model for answer generation in `llm` when quality demands
  it.

In this codebase:
- `PlannerNode` produces structured retrieval intent (`rag_queries`).
- `_route_after_planner` routes to `retriever` only when `rag_queries` exist.
- Otherwise, the request goes directly to `llm`.

## 6. Beyond the Current Blueprint

For advanced use cases, especially when accuracy requirements are strict,
additional nodes can be added after retrieval or before final answer:

- Re-ranker: reorder retrieved chunks by relevance.
- Grader: score grounding quality, faithfulness, or answer completeness.
- Rewriter: reformulate user query for better retrieval recall/precision.
- Citation builder: attach evidence links per claim.
- Safety/policy checker: enforce domain or compliance constraints.
- Self-critique/reflection node: detect uncertainty and trigger another pass.

One possible high-accuracy extension:

This extended graph is mostly the same as the current planner-first blueprint.
The main additions are `rewriter`, `re-ranker`, and `grader` nodes in the
RAG path.

Why these nodes were added and how they improve accuracy:
- `rewriter` reformulates the query into retrieval-friendly language,
  improving recall and precision for store searches.
- `re-ranker` improves context precision by promoting the most relevant
  retrieved passages before they are mixed into the prompt.
- `grader` evaluates answer quality and grounding, then decides whether the
  result is good enough or should trigger another retrieval/rewriting cycle.
- Together, they reduce low-signal context and catch weak answers before they
  are returned, improving factual reliability in high-stakes scenarios.

```mermaid
flowchart TD
  A([START]) --> P[planner]
  P --> Q{route}
  Q -->|RAG path| W[rewriter]
  W --> R[retriever]
  R --> K[re-ranker]
  K --> M[mixer]
  M --> B[llm]
  B --> G[grader]
  G --> H{grade gate}
  H -->|insufficient| W
  H -->|good enough| C([END])
  Q -->|direct path| B
  B -->|tool call| D[tools]
  D --> B
```

Design guidance:
- Keep nodes single-purpose.
- Keep router decisions explicit and auditable.
- Add loops only where they improve quality measurably.
- Track latency, token cost, and quality metrics per node.

## Summary

The graph evolution is a progression from a single-model call to a routed,
stateful workflow:

1. `START -> llm -> END`
2. Add tools with `llm <-> tools`
3. Add retriever for RAG
4. Add mixer when context shaping/control is needed
5. Add planner-first routing (current blueprint)
6. Add quality-control nodes (re-ranker, grader, rewriter, etc.) for
   high-stakes accuracy
