# RAG Optimization Lookup Table

A practitioner's reference for diagnosing and fixing RAG systems in production.

Built by [Nil Beserler](https://www.linkedin.com/in/nilbeserler) — Associate Data Scientist working on ML pipelines, NLP, and RAG systems.

---

## What this is

Most RAG guides cover the basics: embed, retrieve, generate. This guide starts where those leave off.

When your system is in production and something isn't working — retrieval is returning the wrong chunks, costs are spiking, latency is too high, quality is degrading silently — you need to quickly identify the right fix and understand the tradeoffs before you build it. That's what this lookup table is for.

The structure follows how a real system evolves: start with the **base architecture** (naive RAG), then reach for **upgrades** as specific requirements or failures demand them, and maintain **operations** (observability, context management, evaluation) on an ongoing basis once the system is live.

Each entry follows the same structure:

- **When** to reach for it (the symptom)
- **Why** it helps (the root cause it addresses)
- **How to add it** (concrete implementation steps)
- **Tradeoff** (what it costs vs what it buys)
- **Eval signal** (how you'd know it worked)

---

## Structure

| Section | What it covers |
|---|---|
| Base architecture | Naive RAG — the reference point every upgrade improves on |
| 1. Retrieval quality | Reranking, hybrid search, routing, re-chunking |
| 2. Agentic and reasoning | Multi-step retrieval, multi-agent handoffs, memory |
| 3. Reliability and safety | Guardrails, citations, verification, confidence scoring |
| 4. Scale and cost | Batching, caching, routing, tool call optimization |
| 5. Chunking and indexing | Parent-child chunking, metadata tagging, freshness |
| Observability and monitoring | Latency instrumentation, proxy signals, silent failure detection |
| Context window management | Token budgets, history compression, prompt assembly |
| Evaluation pipeline | LLM-as-judge, golden datasets, human feedback loops |

At the end of the guide: a **quick reference table** mapping common symptoms to fixes.

---

## How to use it

1. Start from the base architecture and identify the symptom your system is showing
2. Find the matching upgrade, or use the quick reference at the end of the guide
3. Pick ONE fix, read the tradeoff, confirm you have an eval signal before you build

Resist the urge to apply multiple fixes at once. You won't know what worked.

---

## The full guide

→ [RAG_optimization_guide.md](./RAG_optimization_guide.md)

---

## Contributing

Found an error, want to add an entry, or have a production failure mode worth documenting? PRs welcome. Please follow the existing entry format so the table stays scannable.

---

## License

MIT
