# RAG Optimization Guide

A practitioner's lookup table for diagnosing and fixing RAG systems in production.

The structure: start with the **base architecture** — naive RAG, the thing everyone builds first — then layer in **upgrades** as your requirements get harder. The last section, **operations**, covers what keeps a RAG system healthy after it ships, since unlike a one-time upgrade, this is ongoing work.

For every fix you consider, close with:

- **Tradeoff:** what it costs vs what it buys
- **Eval signal:** how you'd know it worked

---

## Base architecture

Naive RAG, end to end: embed the query, search a vector index, pass the top-K results to an LLM, generate an answer. No reranking, no caching, no routing, one retrieval pass, one model.

This is the right starting point for a prototype and the wrong architecture for most production systems. Every section below is a response to a specific way this breaks down at scale: retrieval returns the wrong chunks, costs spike under real traffic, complex queries need multiple steps, or failures happen silently. Use the base architecture as the reference point — each upgrade should be justified by a specific symptom, not added by default.

---

## Upgrades

### 1. Retrieval quality

**Reranking**

- When: top retrieved chunks are topically related but not the most relevant ones; your LLM is working with the wrong context even though the right answer is in your corpus
- Why: vector similarity search (KNN) optimizes recall, not precision at the top; it finds documents in the right neighborhood but not necessarily the best ones
- How to add: insert a reranker between vector search and the LLM; retrieve top-K (e.g. 20), rerank, pass top-N (e.g. 5) to the LLM
- How it works: a cross-encoder directly compares the query against each candidate chunk, more accurate than embedding similarity but too slow for the full corpus — so "retrieve broad, rerank narrow"
- Production note: batch all (query, passage) pairs into a single reranker call; calling it 20 times sequentially turns a 60ms step into 800ms
- Tradeoff: added latency and cost of reranker call vs meaningfully better top results
- Eval signal: context relevance scores; rate of downstream corrections on retrieved context

**Hybrid search (vector + BM25)**

- When: queries contain exact terms that matter — SKUs, policy numbers, product names, proper nouns
- Why: embeddings blur exact identifiers by design; BM25 is exact-match and catches what embeddings miss
- How to add: run both searches in parallel, merge and fuse scores (reciprocal rank fusion works well) before passing to the LLM
- How it works: BM25 scores by term frequency and rarity, vector by embedding similarity; fusion gives both exact and semantic matching
- Tradeoff: slightly more infrastructure (two search paths) vs better precision on exact-term queries
- Eval signal: retrieval hit rate on queries containing known exact terms

**Classifier before retrieval**

- When: corpus spans multiple categories and queries mention multiple entities; a single embedding gets dominated by the wrong entity
- Why: retrieval returns wrong-category documents when the query embedding blends multiple intents
- How to add: classifier call before vector search, output feeds into a metadata filter on the DB query
- How it works: classifier extracts category or intent, search runs only within that filtered subset
- Tradeoff: one extra LLM call (~100-300ms, added cost) vs improved precision across categories
- Eval signal: retrieval precision per category, correction rate on retrieved context

**Re-chunking strategy**

- When: retrieved chunks are consistently too fragmented (missing context) or too broad (too much noise)
- Why: chunk boundaries define the smallest retrievable unit; wrong boundaries mean incomplete information even with perfect retrieval
- How to add: re-process corpus with a better strategy (fixed-size → semantic or recursive), re-embed, re-index
- How it works: semantic chunking splits at natural topic boundaries using sentence-embedding similarity, so each chunk is a coherent unit of meaning
- Tradeoff: one-time re-indexing cost and pipeline change vs better chunk coherence across all queries
- Eval signal: context relevance scores before vs after; qualitative review of chunks returned for known test queries

---

### 2. Agentic and reasoning

**Routing/classifier agent**

- When: query types require fundamentally different actions, not just different categories (e.g. "explain policy" vs "check order status" vs "escalate to human")
- Why: a fixed retrieval pipeline assumes every query needs the same steps; diverse intents need different tools and paths
- How to add: LLM with a defined set of routes and tools, decides at runtime which to invoke; each route has its own sub-pipeline
- How it works: router receives query + tool descriptions, outputs a structured decision, orchestration layer executes that route
- Tradeoff: one extra LLM call before any real work; worth it only when query space is genuinely diverse
- Failure mode: router misclassifies ambiguous queries; always add a fallback route and log misroutes for review
- Eval signal: route accuracy on a labeled test set of query types

**Hierarchical/multi-agent handoffs**

- When: tasks are diverse enough that one pipeline handles them poorly (e.g. billing vs technical support vs legal)
- Why: one large prompt trying to handle everything increases hallucination risk and cost; specialization helps
- How to add: L1 router dispatches to specialized sub-agents, each with a narrow prompt, focused tools, and relevant context
- How it works: router handles dispatch, sub-agents each focus on one task type; separation of concerns
- Tradeoff: more moving parts and harder to debug vs lower hallucination rate and cost per task type
- Eval signal: task completion rate and hallucination rate per sub-agent vs monolithic baseline

**Agentic RAG (self-correction / multi-step retrieval)**

- When: single-shot retrieval sometimes returns insufficient context, or the query needs information from multiple parts of the corpus
- Why: linear RAG is static; it cannot adapt if the first search returns weak results
- How to add: give the LLM a search tool it can call multiple times; after initial retrieval the LLM evaluates sufficiency and decides whether to refine and re-search
- How it works: retrieve → evaluate → if insufficient, generate refined query → retrieve again → repeat until satisfied or step limit hit
- Tradeoff: variable latency and cost (hard to predict per-query) vs meaningfully better answers when single-shot retrieval fails
- Eval signal: answer completeness scores, rate of queries where the system requests clarification or escalates

**Memory modules (cross-session)**

- When: users return across sessions and personalization or past case history matters for answer quality
- Why: basic RAG is stateless; it forgets everything when the session ends
- How to add: separate user profile store (metadata-tagged vector store or structured DB), queried before generation to inject personal context
- How it works: before answering, pull the user's past interactions and preferences, include in the prompt alongside retrieved docs
- Tradeoff: added storage and retrieval step, plus privacy considerations (what to store, retention policy, deletion rights)
- Eval signal: user satisfaction on returning-user queries vs first-time queries on the same topic

---

### 3. Reliability and safety

**Input guardrails (prompt injection / PII)**

- When: customer-facing deployment or handling sensitive data
- Why: this is about malicious or unsafe inputs before they touch the pipeline, distinct from output verification
- How to add: filtering layer at input stage using regex, a classifier, or a dedicated guard model (e.g. Llama Guard)
- How it works: blocks or sanitizes queries matching known attack patterns or containing PII before they reach the LLM
- Tradeoff: small added latency at input vs protection against injection attacks and data leakage
- Eval signal: false positive rate (legitimate queries blocked) vs true positive rate (attacks caught)

**Citation requirements**

- When: accuracy or compliance matters (insurance, legal, healthcare); downstream users need to verify answers quickly
- Why: forces grounding in retrieved text, gives users and auditors a fast way to check claims
- How to add: prompt the LLM to tag each claim with which retrieved chunk supports it; surface chunk references in the UI
- How it works: output format requires attribution per claim; speeds verification even if it doesn't guarantee accuracy
- Tradeoff: slightly longer and more complex output vs faster verification and reduced hallucination risk
- Eval signal: correction rate on cited vs uncited responses; hallucination rate on a held-out eval set

**Verification pass (second LLM call)**

- When: errors are costly and a single generation pass is not reliable enough
- Why: a focused second check catches hallucinations the generation step missed; "does this claim follow from the source" is a simpler task than generation
- How to add: second LLM call after generation; input is draft + retrieved chunks; output is pass/fail or flagged discrepancies
- How it works: a cheaper model can often do this verification task reliably; route failures back for regeneration or human review
- Tradeoff: one extra LLM call (cost and latency) vs meaningfully reduced error rate on high-stakes outputs
- Eval signal: hallucination rate before vs after verification pass on a labeled eval set

**Confidence scoring / graceful fallback**

- When: retrieval similarity scores vary widely and serving a low-confidence answer as reliable erodes user trust
- Why: failing gracefully is better than hallucinating, especially in high-stakes domains
- How to add: threshold on similarity scores already computed during retrieval; below threshold, show "no confident match" or route to a human
- How it works: reuses scores already computed, just adds a decision branch; no new infrastructure needed
- Tradeoff: some queries get no answer (frustrating) vs reduced hallucination risk on the answers that are shown
- Eval signal: rate of "no answer" fallbacks vs user satisfaction when answers are shown

---

### 4. Scale and cost

#### 4a. Batching

There are four independent places in a RAG pipeline where batching applies. Each amortizes a different fixed cost. They are independent — optimizing one does not optimize the others.

**Embedding batching**

- When: multiple queries arrive in overlapping time windows (high concurrency), or a single query generates multiple variants (multi-query retrieval, HyDE)
- Why: each individual encoder call pays a full network round-trip (20-50ms for hosted APIs) or GPU setup cost; batching pays it once for N queries
- How to add: micro-batch queue in front of the encoder — collect requests for up to `max_wait_ms` (10-50ms) or `max_batch_size`, then call `encoder.encode([q1, q2, ..., qN])` once
- How it works: GPU matrix operations are inherently parallel; 20 individual calls at 30ms each = 600ms, one batched call = ~40ms
- When it doesn't help: low-traffic single-user systems — if the batch window closes with one query in it, you've added latency for nothing
- Tradeoff: `max_wait_ms` imposes a latency floor on early arrivals in exchange for throughput at scale
- Eval signal: encoder throughput (queries/sec) and p95 embedding latency before vs after

**Vector search batching**

- When: a single user request generates multiple query vectors (multi-query retrieval, HyDE, multi-index search)
- Why: each search call pays a network round-trip to the vector DB; sending N vectors in one request pays it once
- How to add: collect all query vectors for a given request and call the vector DB's batch query endpoint (Pinecone, Weaviate, pgvector all support this natively)
- How it works: only valuable when one user turn produces N query vectors; a single-query system gets no benefit here
- Tradeoff: minimal — batch search is nearly free if the vectors already exist; the real cost is the query rewriter step that generates the variants
- Eval signal: retrieval round-trip latency per turn, recall improvement from multi-query vs single-query retrieval

**LLM generation batching (inference server)**

- When: self-hosting your LLM at meaningful concurrent load
- Why: a GPU runs one request at ~5-10% utilization; batching 16 requests brings it to ~80%, same hardware cost, 8-16x throughput
- How to add: configure vLLM/TGI with `--max-num-seqs` and `--max-batch-size`; use continuous batching so finished sequences free slots immediately
- Failure mode: batch poisoning — one very long request forces padding on all others causing OOM; mitigate with length-bucketed batching
- Failure mode: priority inversion — a slow low-priority request blocks fast high-priority ones; use separate batch pools per SLA tier
- Tradeoff: `max_wait_ms` trades individual latency for throughput; not applicable when using managed APIs (the provider handles this internally)
- Eval signal: GPU utilization, requests/sec, p95 time-to-first-token before vs after

**Reranker batching**

- When: using a cross-encoder reranker and retrieving top-K passages per query
- Why: 20 sequential reranker calls at ~40ms each = 800ms; one batched call = ~60ms
- How to add: send all (query, passage) pairs as a list — Cohere `/rerank`, `sentence-transformers CrossEncoder`, and `BGE-reranker-v2` all accept lists natively
- How it works: cross-encoder forward pass is not autoregressive; all pairs process in parallel on the GPU; sequential calls serialize what is inherently parallel
- Tradeoff: essentially free — no meaningful downside if you're already running reranking
- Eval signal: reranking latency per query before vs after (expect ~10x improvement at top-20)

---

#### 4b. Caching

Three distinct caching layers operate at different points in the pipeline. They are complementary — each catches a different class of repetition.

**Semantic cache (application layer)**

- When: traffic grows and many queries are near-duplicates or common variations of the same question
- Why: re-running full retrieval + generation for a question you've already answered wastes cost and latency
- How to add: after embedding the query, search a vector index of cached (query embedding, answer) pairs; if cosine similarity exceeds threshold (0.92-0.97), return the cached answer without calling the LLM; on a miss, run the full pipeline and write the result to cache
- Tools: Redis Stack, FAISS in memory, GPTCache
- Critical failure mode: staleness — if the knowledge base updates and the cache isn't invalidated, users receive stale answers that look correct; always set TTL (24h typical) and trigger invalidation on KB updates
- Tradeoff: stale answer risk vs zero LLM cost and sub-50ms latency on cache hits
- Eval signal: cache hit rate, cost and latency reduction at volume, staleness incident rate after KB updates

**KV cache (inference server layer)**

- When: self-hosting your LLM and all requests share a long static system prompt or document context
- Why: transformer attention recomputes K/V matrices for every token on every request; if the first 1,200 tokens are identical across all requests, that computation repeats for no reason
- How to add: enable `--enable-prefix-caching` on vLLM; put static content (system prompt, guidelines) first and dynamic content (query, retrieved chunks) last in the prompt
- Critical rule: if you inject per-user personalization at the top of the system prompt, the prefix never matches across users and you get zero benefit; move variable content to the end
- Tradeoff: no application code change, just a server flag and prompt discipline; time-to-first-token drops significantly (e.g. 340ms → 80ms for a 1,200-token shared prefix)
- Eval signal: time-to-first-token and KV cache hit rate before vs after (vLLM exposes this in metrics)

**Prompt cache (managed API layer)**

- When: using Anthropic/OpenAI/Google APIs and sending a long static prefix on every call (policy docs, guidelines, retrieved corpus)
- Why: you're paying full input token price for the same thousands of tokens on every request; prompt caching charges ~10% of that on cache hits
- How to add: mark the static/dynamic boundary in your API call using `cache_control: {"type": "ephemeral"}`; keep the cached prefix 100% static — any variation causes a miss
- How it works: 5-minute TTL, extended on each hit; a session with 10 queries pays full price once and ~10% on the remaining 9
- Tradeoff: infrequent users don't benefit (TTL expires between sessions); most valuable for session-based usage
- Eval signal: cache hit rate from API response usage metadata, input token cost before vs after

**Stacking the three caches**

- Semantic cache fires first — on a hit, no model call at all, sub-50ms response
- KV/prompt cache fires on a semantic cache miss — LLM call still happens but the static prefix is cheaper and faster
- The two layers are complementary: semantic cache eliminates repeated questions entirely, KV/prompt cache reduces the cost of novel questions that share a common context

---

#### 4c. Routing

Three routing patterns solve different problems. Most production systems combine all three.

**Query complexity routing**

- When: query distribution is bimodal — many simple factual lookups mixed with complex multi-step reasoning tasks
- Why: using a frontier model for every query is wasteful; 65% of queries can typically be handled by a model costing 25x less with no quality loss
- How to add: lightweight classifier before dispatch assigns the query to a model tier (small/mid/frontier); train on labeled examples from your real query log — specifically, queries the small model handled correctly vs failed at
- Failure mode: distribution shift — new query types appear that the classifier hasn't seen; small model handles them poorly; mitigate with confidence-based escalation (see fallback routing below)
- Failure mode: latency budget violation — a failed small-model attempt that escalates pays both model latencies; route conservatively if your SLA is tight
- Tradeoff: classifier infrastructure cost vs ~70% cost reduction at scale; only worth it when query distribution is genuinely bimodal
- Eval signal: cost per query, quality metrics per tier, misrouting rate on a labeled test set

**Index routing**

- When: system sits on top of heterogeneous knowledge sources (vector indexes, SQL DBs, live APIs) and different query types need different sources
- Why: sending every query to every source wastes latency and adds noise from irrelevant sources
- How to add: intent classifier before retrieval assigns the query to one or more sources; fan out to multiple in parallel when ambiguous; merge results before generation
- Tradeoff: router adds a classification step; over-routing to one source on ambiguous queries causes missed context; add a multi-source fallback for low-confidence classifications
- Eval signal: source selection accuracy on labeled queries, retrieval hit rate per source

**Fallback routing (confidence-based escalation)**

- When: you want to attempt queries with a cheaper model first but can't serve low-quality answers
- Why: upfront classification is imperfect; fallback routing catches misroutes by inspecting the model's output before serving it
- How to add: after the smaller model responds, check a confidence signal (log-probabilities, a secondary evaluator, response length heuristics, or refusal pattern matching); below threshold, re-run on the frontier model
- Latency budget warning: on the fail path you pay small model + confidence check + frontier model latency; design for this explicitly in your SLA
- Tradeoff: adds latency on the fail path vs catches misroutes before users see them; most valuable in high-stakes domains where a wrong answer is worse than a slow one
- Eval signal: escalation rate (target 15-25%), quality delta between small-model-only and fallback-enabled, p95 latency on the escalation path

---

#### 4d. Tool call optimization

Four techniques for reducing unnecessary, redundant, or inefficient tool calls in agentic RAG. Apply in combination.

**Tool manifest pruning**

- When: agent has 10+ tools and makes redundant or off-topic tool calls
- Why: a large manifest causes the model to deliberate over irrelevant options and sometimes call unnecessary tools; narrowing to 3-5 focused tools reduces noise
- How to add: embed the query at request time, compute cosine similarity against pre-computed tool description embeddings, pass only the top-k tools to the LLM; adds ~5ms, no LLM call needed
- Failure mode: over-pruning — model doesn't have the tool it needs and produces a confident wrong answer; validate thresholds against a held-out query set
- Critical dependency: tool description quality matters; vague or similar descriptions make similarity scores cluster and pruning unreliable
- Tradeoff: ~5ms embedding lookup vs meaningfully fewer unnecessary tool calls; high ROI, low implementation cost
- Eval signal: average tool calls per query before vs after, answer quality on a held-out set

**Plan-then-execute**

- When: complex multi-step queries cause the model to call tools in an inefficient or redundant order
- Why: reactive tool calling gives you no visibility into what the model intends; plan-then-execute makes the execution graph explicit so you can validate and optimize before any tool runs
- How to add: prompt the LLM to output a structured JSON plan first (tool, parameters, `depends_on` per step); validate against your tool schemas; execute with parallelism where `depends_on` permits
- Failure mode: plan hallucination — model references tools that don't exist or uses wrong parameter types; always validate the plan against tool schemas before execution
- Failure mode: missing dependency — plan marks two steps as parallel but Step B needs Step A's output; the `depends_on` field is non-negotiable for safe parallelism
- Tradeoff: one extra LLM call for planning vs full visibility, pre-execution pruning, and safe parallelism; worth it for any query making 4+ tool calls
- Eval signal: plan validity rate (schema check pass rate), reduction in total tool calls per query, wall-clock time before vs after

**Parallel tool execution (fan-out)**

- When: a single agent turn issues multiple independent tool calls sequentially
- Why: sequential calls add latency linearly; independent calls can run simultaneously; total latency becomes max(call times) instead of sum(call times)
- How to add: identify independent steps from the plan's `depends_on` graph and dispatch with `asyncio.gather(*calls, return_exceptions=True)`
- Critical detail: `return_exceptions=True` is required — without it, one failed tool call cancels the entire fan-out and you lose all results
- Failure mode: hidden dependency — two calls are parallelized but one modifies state the other reads; always derive parallelism from the plan's dependency graph, not from intuition
- Tradeoff: slightly more complex orchestration vs proportional latency improvement; a 4-call fan-out that took 4s now takes ~1s
- Eval signal: p50/p95 agent turn latency before vs after

**Result reuse (turn-scoped deduplication)**

- When: a multi-step agent turn calls the same tool with the same parameters more than once
- Why: redundant tool calls represent 15-25% of all calls in complex tasks in production logs
- How to add: turn-scoped dict on your tool executor keyed on `(tool_name, json.dumps(params, sort_keys=True))`; check dict before calling the real tool; clear at end of each agent turn
- Distinction from semantic cache: semantic cache persists across users and sessions; result reuse is ephemeral, in-memory, scoped to a single turn; they are complementary
- Tradeoff: essentially free — dict lookup is microseconds; only risk is serving a stale result if underlying data changes mid-turn (rare in practice)
- Eval signal: redundant call rate (log and flag exact-parameter duplicates), cost reduction per complex query

---

#### 4e. Other scale and cost fixes

**Cheaper model for simple steps**

- When: a routing or classification step bottlenecks at scale and a smaller model has acceptable accuracy
- Why: not every step needs the best model; smaller models are faster and cheaper with modest accuracy tradeoff on narrow tasks
- How to add: two-tier setup — fast/cheap model for routing or classification, accurate model for generation only
- Tradeoff: risk of accuracy drop on the simpler step; monitor closely after switching
- Eval signal: task accuracy of the cheaper model vs the full model on your classification test set

**Vector DB index tuning (HNSW vs FLAT)**

- When: corpus grows from thousands to millions of documents and retrieval latency degrades
- Why: FLAT search checks every vector, which is too slow at large scale
- How to add: migrate from FLAT to HNSW index (most vector DBs support this as a config option)
- How it works: HNSW builds a graph structure for approximate nearest-neighbor search, much faster at scale with minimal accuracy loss
- Tradeoff: approximate (not exact) search — small recall loss vs large latency improvement at scale
- Eval signal: retrieval latency and recall@K before vs after the index switch

**Streaming output**

- When: generation takes noticeable time and users are waiting on the full response before seeing anything
- Why: perceived latency matters as much as actual latency; showing partial output immediately changes the experience
- How to add: use the LLM API's streaming mode, render tokens as they arrive in the UI
- Tradeoff: minimal added complexity vs meaningfully better perceived latency
- Eval signal: time-to-first-token, user satisfaction scores

**Inference optimization (quantization)**

- When: latency is the primary adoption blocker and you're running models yourself
- Why: full-precision large models are slow; not every subtask needs full capacity
- How to add: apply quantization (reduce weight precision from 16-bit to 4-bit) for simpler steps like routing or classification
- Tradeoff: slight accuracy loss on quantized steps vs significant latency and cost improvement
- Eval signal: accuracy delta between full-precision and quantized model on your task-specific test set

---

### 5. Chunking and indexing

This is the upstream decision that determines whether all your retrieval optimizations have a chance to work. A perfect reranker cannot fix a broken chunking strategy.

**Parent-child chunking (small-to-big retrieval)**

- When: retrieval returns precise chunks but generation quality is poor because chunks lack surrounding context
- Why: small chunks are precise for retrieval but too narrow for the LLM to generate a complete answer; large chunks give context but are noisy for retrieval; this pattern gives you both
- How to add: index small chunks (128 tokens) for retrieval; store a pointer from each child chunk to its parent (512 tokens); on retrieval, return the parent chunk to the LLM instead of the small chunk
- How it works: retrieval precision comes from the child, generation quality comes from the parent; LlamaIndex's `HierarchicalNodeParser` implements this out of the box
- Tradeoff: more complex index structure and slightly more storage vs significantly better generation quality on precise queries
- Eval signal: answer faithfulness and completeness vs small-chunk-only baseline on the same test queries

**Document-level metadata tagging**

- When: corpus spans multiple document types, time periods, categories, or jurisdictions and embedding similarity alone isn't enough to distinguish them
- Why: embedding similarity cannot distinguish "policy effective 2022" from "policy effective 2024" if the text is otherwise similar; metadata filtering is exact
- How to add: at ingestion, extract structured metadata per chunk (doc type, date, category, jurisdiction); expose as filterable fields in your vector DB; combine with a query-time classifier that outputs the appropriate filters
- How it works: metadata pre-filter narrows the search space before any embedding comparison; this is what makes index routing reliable in practice — the router's output becomes the filter
- Tradeoff: metadata extraction adds ingestion complexity (may need an LLM extraction step for unstructured docs) vs dramatic precision improvement on filtered queries
- Eval signal: retrieval precision on queries with known metadata constraints (e.g. "2024 policy documents only")

**Index freshness strategy**

- When: the underlying knowledge base changes frequently (daily policy updates, live product catalogs, evolving documentation)
- Why: a stale index silently serves outdated information with no error signal; users trust the system and act on wrong data
- How to add: choose based on your freshness tolerance:
  - Nightly batch re-index: simple, acceptable when 24h lag is fine
  - Event-driven incremental update: webhook on document change triggers re-embed and upsert of changed chunks only; minutes of lag
  - Dual-write with versioning: new documents write to a staging index, promoted after validation; zero-downtime updates
- Failure mode: partial re-index that leaves old and new chunks for the same document; always delete old chunks by document ID before inserting new ones
- Tradeoff: freshness lag vs ingestion infrastructure complexity; event-driven is the right default for most production systems
- Eval signal: time from document update to retrieval of updated content; rate of stale answers on known-updated documents

---

---

## Operations

The upgrades above are things you build once. The three sections below are ongoing — they're how you know whether the system is actually working after you ship, not just whether it compiles.

### Observability and monitoring

A RAG system can fail silently. The LLM produces a confident, fluent, plausible-sounding answer from slightly wrong retrieved context and no alarm fires. This section covers how to catch that before your users do.

**Latency instrumentation per stage**

- When: always — from day one in production
- Why: end-to-end latency hides which stage is the bottleneck; a 3s response could be 2.5s in reranking or 2.5s in generation — the fix is completely different
- How to add: wrap each pipeline stage (embedding, vector search, reranking, LLM generation) in a timer; emit p50/p95/p99 latency per stage to your observability stack (Datadog, Prometheus, Langfuse)
- Tradeoff: ~1ms overhead per stage timer vs full pipeline visibility and the ability to diagnose regressions by stage
- Eval signal: stage-level latency trends over time; alerts when p95 exceeds SLA thresholds per stage

**Retrieval quality proxy signals**

- When: you have production traffic but no ground truth labels for every query
- Why: you can't run LLM-as-judge on every production query; you need cheap signals that correlate with retrieval quality and alert you before users notice
- What to track:
  - Top-1 similarity score distribution — consistently low scores mean queries are out-of-distribution for your corpus
  - Score gap between rank-1 and rank-2 — a small gap signals ambiguous retrieval
  - Zero-result rate — queries where nothing exceeds your similarity threshold
- How to add: log similarity scores alongside every query; alert on week-over-week distribution shifts
- Tradeoff: proxy signals are imperfect — they tell you something changed but not exactly what; use them to triage, then confirm with LLM-as-judge on a sample
- Eval signal: correlation between proxy signal shifts and LLM-as-judge score drops on a sampled subset

**Silent failure detection**

- When: any deployment where the LLM might answer from parametric knowledge instead of retrieved context
- Why: the most dangerous RAG failure is a confident hallucination that looks correct; no error is thrown, users act on wrong information
- Signals to monitor:
  - Citation coverage: if you require citations, flag responses where claims don't map to any retrieved chunk
  - Retrieval-answer divergence: embed both retrieved chunks and the final answer — low similarity means the model drifted from the context
  - Refusal rate and response length anomalies: sudden increases or decreases are worth sampling for review
- How to add: log retrieved chunk IDs alongside each response; run a nightly job that flags responses with low citation coverage or high answer-context divergence
- Tradeoff: requires logging and analysis infrastructure; each signal is a proxy — use to surface candidates for human review, not as ground truth
- Eval signal: flagged response rate, human review accuracy on flagged sample (what % were actually wrong)

---

### Context window management

Context window management is the set of decisions about what goes into the prompt and what gets left out. At small scale it's invisible. At production scale — long documents, multi-turn conversations, many tool call results — it becomes a primary engineering constraint.

**Token budget management**

- When: your retrieved chunks + system prompt + conversation history + user query approaches the context limit
- Why: exceeding the context window hard-fails the request; approaching it degrades quality due to "lost in the middle" — models attend less reliably to content in the middle of very long prompts
- How to add: define a token budget per component (e.g. system prompt: 800, history: 1,000, retrieved context: 2,500, query: 200, output reserve: 1,500); enforce at runtime; if retrieved context exceeds budget, truncate to top-N chunks by reranker score
- Failure mode: not reserving output tokens — the prompt fits in the window but leaves only 100 tokens for generation, producing truncated answers
- Tradeoff: tighter budgets reduce noise but risk dropping a relevant chunk; always truncate by relevance score, not arbitrarily
- Eval signal: rate of context truncation events, answer completeness on queries that require many chunks

**Conversation history compression**

- When: multi-turn systems where users have extended sessions (5+ turns)
- Why: naively including full conversation history grows the prompt linearly with turns; by turn 10 you may be spending 3,000 tokens on context that adds little value
- Strategies:
  - Sliding window: keep last N turns only — simple but loses early context
  - Summarization: after every K turns, compress history into a 200-token summary with a cheap LLM call; include summary instead of raw turns
  - Entity memory: extract named entities and attributes per turn, maintain a structured store, inject only relevant entities into the current prompt
- When to use each: sliding window for short tasks, summarization for long research sessions, entity memory for personalized assistants
- Tradeoff: summarization adds an LLM call every K turns vs unbounded prompt growth
- Eval signal: answer coherence on multi-turn test cases, prompt token usage per turn over session length

**Prompt assembly order**

- When: any production RAG system — this is a free, high-impact optimization
- Why: models attend more reliably to content at the beginning and end of the context than to content in the middle; this is an empirical finding ("lost in the middle") not a theoretical one
- Recommended order:
  1. System prompt and instructions (always first; benefits from KV cache)
  2. Most relevant retrieved chunks (high attention near the top)
  3. Conversation history summary (middle — lower stakes if attended to less)
  4. Less relevant retrieved chunks
  5. User query (always last — model generates from here; high attention on final tokens)
- Failure mode: putting the user query sandwiched between chunks — the model anchors on nearby context rather than the actual question
- Tradeoff: zero cost — this is a prompt template change only
- Eval signal: answer relevance with different assembly orders on a held-out test set; A/B in production

---

### Evaluation pipeline

This is not optional. Every fix you ship should have a measurement signal. Without it you don't know if the fix helped, hurt, or did nothing.

**LLM-as-judge evaluation**

- When: you've shipped a change and need to know if it actually improved things without manual review at scale
- Why: human evaluation doesn't scale; you need automated metrics for retrieval relevance and answer faithfulness
- How to add: offline pipeline where a stronger model (e.g. GPT-4o) grades your system's outputs against a golden dataset of query/expected-answer pairs
- How it works: judge receives query + retrieved context + answer, outputs a score and reasoning
- Key metrics: context relevance (did retrieval return the right chunks), answer faithfulness (did the LLM stay grounded in retrieved text), answer completeness
- Tradeoff: cost of running a stronger model as judge vs scalable quality measurement

**Golden dataset**

- When: any time you want to evaluate changes systematically
- How to build: collect a representative sample of real queries with known correct answers; have domain experts label them; cover the edge cases and failure modes you already know about
- Use for: regression testing when you change chunking, embedding model, retrieval strategy, or prompts — any change to the pipeline should run against this before shipping

**Human-in-the-loop feedback**

- When: you have production traffic and downstream users are reviewing or acting on system outputs
- How to add: log every case where a user significantly edited, rejected, or immediately rephrased after a response; use this as a signal for low-quality outputs
- How it works: user corrections become implicit labels; over time this dataset surfaces which query types and domains still need improvement

---

## Quick reference: symptom to fix

Use this when requirements change or a new problem surfaces and you need a fast starting point.

| Symptom | Reach for... | Watch out for... |
|---|---|---|
| Too expensive at scale | Semantic cache first, then complexity routing | Cache staleness on KB updates |
| Too slow, users are waiting | Parallel fan-out, KV/prompt cache, streaming | Hidden dependencies in fan-out |
| Inconsistent quality | Fallback routing, verification pass | Escalation latency on the fail path |
| Hitting rate limits | Batching (embedding + generation), result reuse | Batch poisoning on long sequences |
| Agent makes too many tool calls | Manifest pruning + plan-then-execute | Over-pruning, plan hallucination |
| New query types we didn't anticipate | Fallback routing + index routing | Router distribution shift |
| Works in dev, slow in prod | LLM generation batching, HNSW index tuning | Priority inversion across SLA tiers |
| Retrieval returns wrong chunks | Re-chunking + metadata tagging | Re-indexing cost and freshness lag |
| Right topic but missing key detail | Parent-child chunking, larger top-K + reranker | Token budget blown by larger context |
| How do you know it's working in prod? | Stage latency instrumentation + retrieval proxy signals | Proxy signals lag ground truth |
| Quality degraded but no errors thrown | Silent failure detection, retrieval score monitoring | Distribution shift may be gradual |
| Prompt is getting too long | Token budget management + prompt assembly order | Truncating a relevant chunk |
| Users have long multi-turn sessions | Conversation history compression | Summarization loses nuance |
| Model ignores context, uses own knowledge | Prompt assembly order + citation logging | Hard to detect without instrumentation |
