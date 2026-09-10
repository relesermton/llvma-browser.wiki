# LLVMA Configuration Guide

LLVMA is designed to be highly configurable. You can adapt it to run on a local laptop using embedded stores and local LLMs, or scale it to a cluster using external vector databases and cloud APIs.

All core settings are controlled via environment variables defined in a `.env` file at the repository root.

---

## ⚙️ Environment Variables Reference

### 1. General Server Settings

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `8080` | Port for the main Web UI and gateway |
| `API_PORT` | `8000` | Port for the backend API service |
| `ENVIRONMENT` | `production` | Set to `development` for hot-reload and debug logs |
| `LOG_LEVEL` | `info` | Logging verbosity: `debug`, `info`, `warn`, `error` |
| `ENABLE_TELEMETRY` | `false` | Always `false` by default for strict privacy |

---

### 2. LLM Provider (LLVMA AI Assistant)

LLVMA supports multiple LLM backends. Change `LLM_PROVIDER` to switch between them.

#### Option A: Local Ollama (Default & Privacy-focused)
```env
LLM_PROVIDER=ollama
OLLAMA_BASE_URL=http://localhost:11434
LLM_MODEL=llama3:8b
EMBEDDING_PROVIDER=ollama
EMBEDDING_MODEL=nomic-embed-text
Option B: OpenAI or Compatible API (vLLM, Groq, LiteLLM)
LLM_PROVIDER=openai
OPENAI_API_BASE=https://api.openai.com/v1
OPENAI_API_KEY=sk-proj-your-api-key-here
LLM_MODEL=gpt-4o-mini
EMBEDDING_PROVIDER=openai
EMBEDDING_MODEL=text-embedding-3-small
3. Search & Hybrid Retrieval Tuning
Adjust these parameters to balance search accuracy and speed:

| Variable | Default | Description | | :--- | :--- | :--- | | VECTOR_STORE | qdrant | Vector backend: qdrant, lancedb, or memory | | VECTOR_STORE_URL | http://localhost:6333 | Endpoint for the vector store instance | | RRF_K | 60 | Constant for Reciprocal Rank Fusion formula | | TOP_K_CANDIDATES | 50 | Raw matches gathered before reranking | | FINAL_TOP_K | 10 | Top results returned to the user or passed to the LLM | | ENABLE_RERANKER | true | Enables neural cross-encoder reranking | | RERANKER_MODEL | bge-reranker-base | Lightweight cross-encoder model for ranking |

4. Crawler & Ingestion Pipeline
Control how LLVMA crawls and processes documents:

# Maximum pages to crawl per domain
CRAWLER_MAX_PAGES_PER_DOMAIN=100

# Crawl depth limit
CRAWLER_MAX_DEPTH=3

# Concurrent crawler requests
CRAWLER_CONCURRENCY=5

# Delay between requests to the same domain (in seconds)
CRAWLER_RATE_LIMIT_DELAY=1.0

# Chunking settings
CHUNK_SIZE=512
CHUNK_OVERLAP=64
5. Security & Network Protections
Prevent network-level attacks and unauthorized local network access:

# Block the crawler from accessing internal IP addresses (SSRF prevention)
BLOCK_PRIVATE_IPS=true

# Comma-separated list of allowed CORS origins (Frontend access)
CORS_ORIGINS=http://localhost:3000,http://localhost:8080

# Optional API token to protect write/index endpoints
API_AUTH_TOKEN=
📄 Complete Example .env File
Copy this directly into .env to get started:

# --- General ---
PORT=8080
API_PORT=8000
ENVIRONMENT=production
LOG_LEVEL=info
ENABLE_TELEMETRY=false

# --- LLM & AI Assistant ---
LLM_PROVIDER=ollama
OLLAMA_BASE_URL=http://localhost:11434
LLM_MODEL=llama3:8b
LLM_TEMPERATURE=0.2

# --- Embeddings ---
EMBEDDING_PROVIDER=ollama
EMBEDDING_MODEL=nomic-embed-text
EMBEDDING_DIMENSION=768

# --- Storage & Retrieval ---
VECTOR_STORE=qdrant
VECTOR_STORE_URL=http://localhost:6333
INDEX_STORAGE_PATH=./data/indices
ENABLE_RERANKER=true
FINAL_TOP_K=10

# --- Security ---
BLOCK_PRIVATE_IPS=true
CORS_ORIGINS=http://localhost:3000,http://localhost:8080