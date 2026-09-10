# LLVMA API Reference

The LLVMA Core API allows developers to perform hybrid searches, stream AI-synthesized answers, ingest documents, and trigger web crawling jobs.

---

## Base URL & Authentication

- **Base URL**: `http://localhost:8000/api/v1`
- **Headers**:
  - `Content-Type: application/json`
  - *(Optional)* `Authorization: Bearer <API_AUTH_TOKEN>` (if `API_AUTH_TOKEN` is set in your `.env`)

---

## 🔍 Search Endpoints

### 1. Hybrid Search with AI Synthesis

Executes a hybrid search (sparse BM25 + dense vector embeddings) and optionally passes the retrieved context to LLVMA AI for synthesis.

- **Method**: `POST`
- **Endpoint**: `/search`

#### Request Body

| Field | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `query` | `string` | **Yes** | — | Search query text |
| `limit` | `integer`| No | `10` | Maximum search results to return |
| `ai_assist` | `boolean`| No | `true` | Synthesize a direct answer using LLVMA AI |
| `filters` | `object` | No | `{}` | Key-value metadata filters (e.g., `{"domain": "docs.example.com"}`) |

#### Request Example

```bash
curl -X POST http://localhost:8000/api/v1/search \
  -H "Content-Type: application/json" \
  -d '{
    "query": "how does hybrid search work",
    "limit": 3,
    "ai_assist": true
  }'
Response Example (200 OK)
{
  "query": "how does hybrid search work",
  "answer": "Hybrid search combines dense vector embeddings with sparse keyword indexing (like BM25). It uses algorithms such as Reciprocal Rank Fusion (RRF) to merge both candidate lists into a single ranked output.",
  "execution_time_ms": 118,
  "results": [
    {
      "id": "doc_9812",
      "title": "Understanding Hybrid Retrieval Systems",
      "url": "https://example.com/hybrid-retrieval",
      "snippet": "Hybrid search bridges lexical keyword searching with semantic vector search...",
      "score": 0.94,
      "metadata": {
        "author": "Engineering Team",
        "published_at": "2024-01-15"
      }
    }
  ]
}
2. Streaming Search Response (SSE)
Streams the LLVMA AI answer token-by-token using Server-Sent Events (SSE).

Method: POST
Endpoint: /search/stream
Request Body
Same schema as POST /search.

Response Stream Format
event: results
data: [{"id": "doc_9812", "title": "Understanding Hybrid Retrieval Systems", "url": "..."}]

event: token
data: "Hybrid"

event: token
data: " search combines"

event: done
data: [DONE]
📥 Indexing Endpoints
3. Ingest / Index Document
Adds or updates a document in both the vector database and the lexical index.

Method: POST
Endpoint: /index
Request Body
{
  "url": "https://example.com/guide/getting-started",
  "title": "Getting Started with Vector Stores",
  "content": "Full text or markdown contents of the document...",
  "metadata": {
    "tags": ["guide", "database"],
    "visibility": "public"
  }
}
Response Example (201 Created)
{
  "status": "indexed",
  "doc_id": "doc_4418a",
  "chunks_created": 3
}
4. Delete Document
Removes a document and all associated embedding chunks from the index.

Method: DELETE
Endpoint: /index/{doc_id}
Response Example (200 OK)
{
  "status": "deleted",
  "doc_id": "doc_4418a"
}
🕷️ Crawler Endpoints
5. Trigger Web Crawler
Starts an asynchronous crawling job for a specified base URL.

Method: POST
Endpoint: /crawl
Request Body
{
  "base_url": "https://docs.example.com",
  "max_depth": 2,
  "max_pages": 50
}
Response Example (202 Accepted)
{
  "job_id": "crawl_job_7719",
  "status": "queued",
  "base_url": "https://docs.example.com"
}
🩺 System Endpoints
6. Health & Status Check
Verifies status of backend components: vector store, indexer, and LLM inference engine.

Method: GET
Endpoint: /health
Response Example (200 OK)
{
  "status": "healthy",
  "version": "0.2.0",
  "services": {
    "vector_store": "connected",
    "lexical_index": "ready",
    "llm_provider": "ollama (llama3:8b)"
  }
}
⚠️ Error Responses
LLVMA returns standard HTTP status codes:

| Code | Status | Meaning | | :--- | :--- | :--- | | 400 | Bad Request | Missing required parameters or malformed JSON | | 401 | Unauthorized | Missing or invalid Bearer token | | 422 | Unprocessable Entity | Payload validation failure | | 500 | Internal Server Error | Vector DB or LLM inference failure |

Standard Error Body
{
  "error": {
    "code": "INVALID_QUERY",
    "message": "Field 'query' cannot be empty."
  }
}
