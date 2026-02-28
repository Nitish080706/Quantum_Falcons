# Adaptive Hybrid Retrieval Optimizer with Dynamic Strategy Selection, MMR Diversification, Tree Search, Re-ranking, and Benchmarking Framework

---

## Overview

This project is a self-optimizing retrieval engine designed for high-performance semantic and keyword-based search. It dynamically selects the most appropriate retrieval strategy based on dataset characteristics, query type, and user-defined performance priorities. Rather than relying on a fixed pipeline, the system profiles each query and dataset at runtime and routes through the optimal combination of retrieval, scoring, diversification, and re-ranking stages.

The primary domain is job and resume matching, chosen because it demands hybrid search, metadata boosting, ranking intelligence, and structured document handling simultaneously.

---

## Problem Statement

Most retrieval systems use fixed pipelines such as vector-only search, BM25-only search, or static hybrid configurations. This creates several problems in production:

- Fixed pipelines are slow on small datasets due to unnecessary overhead
- They produce low accuracy on large datasets due to lack of diversification
- They incur high token costs from indiscriminate re-ranking
- They offer no mechanism to compare strategies or auto-tune weights
- They provide no visibility into why a result was selected

This framework addresses all of these by introducing a query-aware, dataset-aware, and mode-aware retrieval engine that benchmarks itself continuously.

---

## System Pipeline

```
User Query
   |
Mode Selector
   |
Cache Check
   |
Query Analyzer
   |
Dataset Profiler
   |
Strategy Selector
   |
Retrieval Stage
   |
Hybrid Scoring
   |
MMR (if large data)
   |
Re-ranking
   |
Explainability
   |
Benchmark Tracking
   |
Store Results
   |
Leaderboard Update
   |
Final Output
```

---

## Project Structure

```
retrieval_optimizer/

core/
    embedding.py          # SentenceTransformer + FAISS dense retrieval
    bm25.py               # BM25 keyword search
    hybrid_search.py      # Combined dense + sparse search
    scorer.py             # Unified scoring with metadata boost

optimizer/
    strategy_selector.py  # Chooses retrieval method based on dataset size
    mmr.py                # Maximal Marginal Relevance for diversity
    tree_search.py        # KDTree / BallTree for small datasets
    weight_optimizer.py   # Auto-tunes hybrid scoring weights
    dataset_profiler.py   # Analyzes dataset before retrieval
    topk_selector.py      # Dynamic top-k threshold selection

rerank/
    cross_encoder.py      # Cross-encoder re-ranking
    llm_reranker.py       # LLM-based re-ranking

analyzer/
    query_analyzer.py     # Classifies query type and adjusts weights

cache/
    query_cache.py        # Caches results for repeated queries

benchmark/
    latency.py            # Measures time per stage
    token_usage.py        # Tracks input/output tokens and cost
    accuracy.py           # Measures retrieval accuracy

leaderboard/
    compare.py            # Compares strategies across runs
    results.json          # Stored benchmark results

explain/
    explain.py            # Outputs per-result explanation

mode/
    mode_selector.py      # FAST / BALANCED / ACCURATE / CHEAP modes

pipeline/
    pipeline_manager.py   # Orchestrates all stages end-to-end

data/
    documents.json        # Candidate and job documents
    queries.json          # Test queries

main.py
```

---

## Retrieval Methods

### Dense Search

Uses SentenceTransformer embeddings with FAISS indexing for semantic similarity. Best suited for queries that require understanding of meaning rather than exact keyword overlap.

### BM25 Search

Traditional keyword-based retrieval. Best for skill matching, title matching, and queries where exact term presence is important.

### Hybrid Search

Combines dense and sparse signals with a metadata boost component.

```
score = (0.5 * cosine_similarity) + (0.3 * bm25_score) + (0.2 * metadata_boost)
```

Metadata boost factors include skill match, experience level, job title alignment, and location.

---

## Core Components

### Strategy Selector

Automatically selects the retrieval method based on dataset size and user priority.

| Dataset Size | Strategy |
|---|---|
| N < 5,000 | Tree Search |
| N < 50,000 | FAISS Dense |
| N < 100,000 | Hybrid Search |
| N >= 100,000 | Hybrid + MMR + Re-ranking |

Priority modes (latency, accuracy, cost) further influence the final strategy.

### Tree Search

Used for small datasets where FAISS indexing overhead is unnecessary. Implements KDTree and BallTree structures for fast nearest-neighbor lookup with lower memory usage and latency.

### MMR (Maximal Marginal Relevance)

Used on large datasets to reduce result duplication and increase diversity.

```
MMR = (lambda * similarity(query, doc)) - ((1 - lambda) * similarity(doc, selected_docs))
```

Operates as a post-retrieval filter: retrieves top 100 candidates, then selects the top 10 with maximum relevance and minimum redundancy.

### Query Analyzer

Classifies each query as keyword-heavy, semantic, or mixed, then adjusts scoring weights accordingly.

| Query Type | BM25 Weight | Cosine Weight |
|---|---|---|
| Keyword | High | Low |
| Semantic | Low | High |
| Mixed | Balanced | Balanced |

### Auto Weight Optimizer

Instead of fixed hybrid weights, the optimizer tests multiple weight combinations and selects the configuration that produces the highest benchmark score. Results are stored and reused for similar queries.

### Dataset Profiler

Analyzes the document corpus before retrieval to inform strategy selection. Checks document count, average length, token distribution, and metadata availability.

### Re-ranking Module

Applies after initial retrieval to improve precision on the final result set.

- Cross-encoder re-ranking
- BGE-based re-ranking
- LLM-based re-ranking

Pipeline: Top 20 candidates from retrieval are re-ranked to produce final Top 5.

### Cache System

Stores query-to-result mappings to avoid redundant computation. Tracks cache hit rate and latency savings per session.

### Mode Selector

Users can select an operating mode that controls the pipeline depth and resource usage.

| Mode | Strategy Used |
|---|---|
| FAST | Tree Search only |
| BALANCED | Hybrid Search |
| ACCURATE | Hybrid + MMR + Re-ranking |
| CHEAP | BM25 only |

### Explainability Module

Produces a per-result explanation showing the contribution of each scoring signal.

```
Result: Candidate A
  cosine similarity : 0.62
  bm25 score        : 0.41
  skill boost       : applied
  title match       : yes

Reason: High semantic similarity, skill set matched query terms, title aligned with role.
```

### Benchmark Tracking

Measures and stores per-stage latency, token usage, and accuracy for every query run. Data feeds directly into the leaderboard.

Tracked metrics include: embedding time, search time, MMR time, re-ranking time, LLM call time, total pipeline time, input tokens, output tokens, and estimated cost.

---

## Leaderboard

Compares all retrieval strategies across queries and stores results in `results.json`.

| Method | Accuracy Score | Latency | Cost |
|---|---|---|---|
| Dense Only | 0.62 | 120ms | Low |
| BM25 Only | 0.55 | 40ms | Low |
| Hybrid | 0.71 | 150ms | Low |
| Hybrid + MMR | 0.78 | 200ms | Medium |
| Hybrid + MMR + Rerank | 0.85 | 320ms | High |

---

## Multi-Stage Pipeline Flow

```
Stage 1  : Fast retrieval          (100 candidates)
Stage 2  : Hybrid scoring          (30 candidates)
Stage 3  : MMR diversification     (10 candidates)
Stage 4  : Re-ranking              (5 candidates)
Stage 5  : Explainability output
```

---

## Why This System Is Designed This Way

Fixed pipelines cannot serve diverse workloads efficiently. A query on a 500-document dataset does not need FAISS indexing or cross-encoder re-ranking. A query on a 500,000-document dataset cannot rely on linear tree traversal. This framework eliminates the assumption that one configuration fits all scenarios.

By benchmarking every run and storing results in a leaderboard, the system continuously builds a record of which strategies perform best under which conditions, enabling data-driven decisions about pipeline configuration over time.

---

## Target Domain

The framework is built around job and resume matching. Documents represent candidates and job postings. Queries represent hiring requirements or candidate searches. Metadata includes skills, years of experience, job titles, and location. This domain naturally exercises every component of the system: keyword matching for skills, semantic search for role descriptions, metadata boosting for structured filters, and diversity enforcement to avoid surfacing near-duplicate candidates.

---

## Dependencies

- sentence-transformers
- faiss-cpu or faiss-gpu
- rank-bm25
- scikit-learn (KDTree, BallTree)
- transformers (cross-encoder)
- numpy
- tiktoken (token tracking)

---
