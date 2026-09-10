# Getting Started with LLVMA 🚀

Welcome to LLVMA! This guide will walk you through setting up and running your own instance of the privacy-first, AI-powered search engine.

---

## 📋 Prerequisites

Before you begin, make sure your machine meets the following requirements:

### Minimum Hardware
- **CPU**: 4 cores recommended
- **RAM**: 
  - 4 GB RAM (if using cloud AI APIs like OpenAI/Groq)
  - 8 GB - 16 GB RAM (if running local LLMs via Ollama)
- **Disk Space**: ~5 GB free space for indices and Docker containers

### Software
- [Docker](https://docs.docker.com/get-docker/) & [Docker Compose](https://docs.docker.com/compose/) (Recommended method)
- *Or for manual setup*: Python 3.11+, Node.js 20+, and Git

---

## ⚡ Quickstart with Docker (Recommended)

The fastest and easiest way to run LLVMA is with Docker Compose.

### 1. Clone the Repository

```bash
git clone https://github.com/llvma/llvma.git
cd llvma
2. Configure Environment
Copy the default environment file:

cp .env.example .env
Open .env to configure your LLM backend. By default, it is set to local inference via Ollama:

# General Settings
PORT=8080
ENVIRONMENT=production

# LLM Backend: "ollama" or "openai"
LLM_PROVIDER=ollama
OLLAMA_BASE_URL=http://ollama:11434
LLM_MODEL=llama3:8b
EMBEDDING_MODEL=nomic-embed-text

# Optional: If using OpenAI instead of Ollama
# LLM_PROVIDER=openai
# OPENAI_API_KEY=sk-your-key-here
# LLM_MODEL=gpt-4o-mini
3. Launch LLVMA
Start all services (UI, Core API, Vector Store, and Ollama):

docker compose up -d
4. Pull Models (If using local Ollama)
If you are using local Ollama, download the default models inside the container:

docker compose exec ollama ollama pull llama3:8b
docker compose exec ollama ollama pull nomic-embed-text
5. Access the Web UI
Open your browser and navigate to:

http://localhost:8080
🛠️ Manual Development Setup
If you want to contribute code or develop features locally without Docker:

1. Backend Setup
cd backend

# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Start the API server
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
The API will be available at http://localhost:8000. Interactive docs are at http://localhost:8000/docs.

2. Frontend Setup
In a new terminal:

cd frontend

# Install packages
npm install

# Run the dev server
npm run dev
The frontend will start at http://localhost:3000.

📥 Indexing Your First Document
To test the search engine, add a document to your index using the REST API:

curl -X POST http://localhost:8000/api/v1/index \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/hello-world",
    "title": "Welcome to LLVMA",
    "content": "LLVMA is an open-source, hybrid retrieval search engine with an integrated AI assistant."
  }'
Now return to your browser, search for "What is LLVMA?", and watch the AI synthesize an answer from the indexed document!

❓ Troubleshooting
Container fails to start?
Run docker compose logs -f to see detailed error output.
AI responses are slow?
Running 8B parameter models on CPU can take time. For faster responses, enable GPU passthrough in docker-compose.yml or switch LLM_PROVIDER to openai in .env.
Port conflicts?
If port 8080 is in use, change the PORT variable in your .env file.
📚 Next Steps
Check out [[Architecture]] to understand how the hybrid retrieval pipeline works.
Read [[API-Reference]] to integrate LLVMA into your own applications.
Visit [[Contributing]] to learn how to help build the project.