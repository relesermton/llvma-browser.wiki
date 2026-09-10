# LLVMA Architecture

This document details the architectural design, subsystems, and data flows of the **LLVMA** open-source search engine.

---

## 1. High-Level Overview

LLVMA is designed around a **modular, hybrid retrieval-augmented architecture**. It unifies exact keyword matching, semantic vector search, neural reranking, and an integrated LLM synthesis engine into an end-to-end, privacy-focused pipeline.

                ┌────────────────────────┐
                │      Client / UI       │
                └───────────┬────────────┘
                            │ HTTP / WebSocket
                            ▼
┌─────────────────────────────────────────────────────────────┐ │ LLVMA Core API │ │ │ │ ┌──────────────────┐ ┌──────────────────┐ │ │ │ Query Parser │ ────────────▶ │ Pipeline Manager │ │ │ └──────────────────┘ └─────────┬────────┘ │ └────────────────────────────────────────────────┼────────────┘ │ ┌──────────────────────────────────────┴──────────────────────────────────────┐ ▼ ▼ ┌───────────────────────────────┐ ┌─────────────────────────────────┐ │ Lexical Index (BM25) │ │ Dense Vector Store │ │ (Tantivy / Inverted Index) │ │ (Qdrant / Embedded HNSW) │ └──────────────┬────────────────┘ └────────────────┬────────────────┘ │ │ └───────────────────────────────┬───────────────────────────────┘ │ ▼ ┌───────────────────────────────┐ │ Hybrid Merge Engine (RRF) │ └───────────────┬───────────────┘ │ ▼ ┌───────────────────────────────┐ │ Cross-Encoder Reranker │ └───────────────┬───────────────┘ │ Top-K Candidates ▼ ┌───────────────────────────────┐ │ LLVMA AI Engine │ │ (Local Ollama / Remote LLM) │ └───────────────┬───────────────┘ │ ▼ ┌───────────────────────────────┐ │ Formatted Response │ │ (Direct Answer + Results) │ └───────────────────────────────┘


---

## 2. Core Subsystems

### A. Query Parser & Normalizer
- **Sanitization**: Strips malicious payloads, normalizes whitespace, and extracts search operators (e.g., `site:`, `filetype:`, `"exact phrase"`).
- **Intent Detection**: Determines whether the query requires direct factual synthesis, navigational links, or raw document matching.

### B. Hybrid Retrieval Layer
To prevent vector hallucination and lexical blindness, LLVMA queries two independent stores simultaneously:
1. **Lexical Retrieval (Sparse)**: Uses an inverted index based on the BM25 scoring algorithm for exact keyword matches, technical terms, and acronyms.
2. **Semantic Retrieval (Dense)**: Computes query embeddings on-the-fly and runs an Approximate Nearest Neighbor (ANN) search across dense vector collections.

### C. Fusion & Reranking
1. **Reciprocal Rank Fusion (RRF)**: Merges sparse and dense search results into a unified candidate pool without needing to normalize disparate raw score scales:
   $$RRF(d) = \sum_{m \in M} \frac{1}{k + r_m(d)}$$
2. **Neural Reranking**: Passes the top $N$ candidates (default: 50) through a lightweight cross-encoder model to compute precise query-document relevance scores, producing the final top-10 list.

### D. LLVMA AI Assistant (Synthesis Engine)
- Formulates a system prompt using retrieved snippets as grounded context.
- Streams real-time synthesized answers back to the UI.
- Enforces strict citation mappings to direct the user to original sources.

---

## 3. Data Ingestion Pipeline

Documents and web pages enter the system via the ingestion pipeline:

Source Data (HTML, PDF, Markdown) │ ▼

Document Loader & Parser (Cleans DOM, strips noise/boilerplate) │ ▼
Semantic Chunking (Sliding window tokenization: ~512 tokens with overlap) │ ├───▶ 3a. Inverted Index Writer (Generates keyword tokens & postings) │ └───▶ 3b. Embedding Worker (Computes vector representations) │ ▼ 4b. Vector Store Upsert (Writes vector + document payload)

---

## 4. Privacy & Threat Model

LLVMA is engineered to run securely in self-hosted and air-gapped environments:

- **Local Inference Isolation**: The LLM and embedding pipelines run fully locally (via Ollama, llama.cpp, or vLLM), preventing external telemetry leaks.
- **SSRF Hardening**: Crawlers and URL fetchers reject non-routable IP blocks (e.g., `127.0.0.1`, `169.254.169.254`, `10.0.0.0/8`).
- **No Query Storage**: Queries are processed strictly in-memory by default; no user session or query text is written to persistent disks.

---

## 5. Technology Stack

| Layer | Component | Implementation / Tool |
| :--- | :--- | :--- |
| **Frontend** | Search UI | Next.js / React, Tailwind CSS |
| **Backend API**| Application Core | Python (FastAPI) or Go / Rust |
| **Lexical Engine**| Inverted Index | Tantivy / SQLite FTS5 |
| **Vector Engine** | Vector Database | Qdrant / embedded LanceDB |
| **Embeddings** | Dense Model | `nomic-embed-text` / `bge-small-en-v1.5` |
| **Inference** | Local AI Engine | Ollama / vLLM / OpenAI-compatible API |