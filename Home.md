Page 1: _Sidebar.md
(Create a file or page named _Sidebar so this navigation menu appears on every page)

### LLVMA Documentation

- **Overview**
  - [[Home]]
  - [[Architecture]]
- **Setup & Config**
  - [[Getting Started]]
  - [[Configuration Guide]]
- **Developer Guide**
  - [[API Reference]]
  - [[Crawler Connectors]]
- **Community**
  - [[Contributing]]
Page 2: Home.md
# Welcome to the LLVMA Wiki

**LLVMA** is an open-source, privacy-first search engine powered by integrated AI. It combines dense vector retrieval, lexical ranking, and local/remote LLM inference to deliver real-time, tamper-free answers and search results.

---

## 🧭 Documentation Map

| Guide | Description |
| :--- | :--- |
| **[[Getting Started]]** | How to install, run with Docker, and configure LLVMA. |
| **[[Architecture]]** | Deep dive into the indexing pipeline, vector store, and LLVMA AI. |
| **[[Configuration Guide]]** | Environment variables, model selection, and storage paths. |
| **[[API Reference]]** | REST and WebSocket specifications for search and indexing. |

---

## ⚡ Core Philosophy

1. **Self-Hostable**: Can run completely air-gapped on consumer hardware using local models (e.g., Ollama).
2. **Zero Telemetry**: No logging of user queries, IP tracking, or search profiling.
3. **Hybrid Retrieval**: Pairs BM25 inverted indexes with vector embeddings for high retrieval accuracy.
Page 3: Getting-Started.md
# Getting Started with LLVMA

Follow this guide to spin up a local instance of LLVMA.

---

## System Requirements

- **Memory**: Minimum 4GB RAM (8GB+ recommended if running local LLMs like Llama 3 8B).
- **Storage**: At least 5GB free disk space for indices and cache.
- **Tools**: Docker & Docker Compose (easiest method) or Python 3.11+ and Node.js 20+.

---

## 🐳 Quick Setup via Docker

### 1. Clone the repository
```bash
git clone https://github.com/llvma/llvma.git
cd llvma
2. Configure Environment
Create your .env file from the template:

cp .env.example .env
3. Start Services
docker compose up -d
Access the web search interface at http://localhost:8080.

🛠️ Local Development Setup
If running without Docker:

Backend
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --port 8000 --reload
Frontend
cd frontend
npm install
npm run dev

---

### Page 4: `Architecture.md`

```markdown
# Architecture Overview

LLVMA processes queries through a multi-stage hybrid search pipeline before synthesizing answers with the built-in LLVMA AI assistant.

---

## Pipeline Flowchart

User Query │ ▼
Query Parser (Spellcheck, Intent, Filter Extraction) │ ├───▶ Lexical Search (BM25 / Keyword Index) ──┐ │ ├─▶ 3. Hybrid Merge (RRF) └───▶ Dense Vector Search (Embeddings) ──────┘ │ ▼ 4. Cross-Encoder Reranker │ ▼ 5. LLVMA AI Synthesis │ ▼ 6. Final Search Response

---

## Subsystems

### 1. Ingestion & Indexer
- **Connectors**: Ingests markdown, web pages, and local documents.
- **Chunking**: Chunks text with sliding window tokenization.
- **Storage**: Employs an inverted index for exact text matches alongside a vector database (e.g., Qdrant) for semantic similarity.

### 2. Retrieval & Reranker
- Combines sparse and dense candidate results using **Reciprocal Rank Fusion (RRF)**.
- Reranks top 50 candidates using a cross-encoder model to surface the top 5–10 most relevant snippets.

### 3. LLVMA AI Assistant
- Synthesizes answers in real-time using context windows from the top ranked documents.
- Compatible with local providers (Ollama, vLLM) and hosted APIs (OpenAI, Anthropic).
Page 5: API-Reference.md
# API Reference

The LLVMA backend exposes a REST API for integrating search capabilities into external tools.

---

## `POST /api/v1/search`

Executes a hybrid search query with optional AI synthesis.

### Request Body
```json
{
  "query": "string (required)",
  "limit": 10,
  "ai_assist": true,
  "filters": {
    "site": "example.com"
  }
}
Response
{
  "query": "string",
  "answer": "Generated AI synthesis text...",
  "execution_time_ms": 142,
  "results": [
    {
      "id": "doc_123",
      "title": "Page Title",
      "url": "https://example.com/page",
      "snippet": "Highlighted matched snippet...",
      "score": 0.94
    }
  ]
}
POST /api/v1/index
Ingests and indexes a new document into the store.

Request Body
{
  "url": "https://example.com/doc",
  "title": "Document Title",
  "content": "Full text or markdown content here...",
  "metadata": {
    "author": "relesermton"
  }
}
Response
{
  "status": "indexed",
  "doc_id": "doc_123"
}