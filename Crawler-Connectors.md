# Crawler Connectors Guide

Crawler connectors ingest data from various sources (the web, local document directories, markdown vaults, or APIs), parse the content, and push it directly into LLVMA's hybrid indexing pipeline.

---

## 🔌 Supported Built-In Connectors

| Connector | Type | Source | Supported Formats |
| :--- | :--- | :--- | :--- |
| **Web Spider** | `web` | Live websites, recursive crawling | HTML, XML |
| **Sitemap** | `sitemap` | Fast indexing via XML sitemaps | `sitemap.xml` |
| **Local Files** | `filesystem` | Local folders and document vaults | `.md`, `.txt`, `.pdf`, `.docx` |
| **GitHub** | `github` | Repositories, documentation, and wikis | Code, Markdown |

---

## 🛠️ The Connector Architecture

Every connector follows a standard pipeline:

[ Data Source ] │ ▼

Fetch & Parse (Extract text, strip boilerplates & scripts) │ ▼
Normalize & Metadata Extraction (URL, Title, Author, Date) │ ▼
Chunking (Token-based sliding window: 512 tokens + 64 overlap) │ ▼
LLVMA Indexer (Simultaneous write to BM25 and Vector DB)

---

## 🚀 How to Build a Custom Connector

All connectors extend the base `BaseConnector` class. Here is an example of creating a custom connector in Python:

```python
# backend/app/connectors/custom_connector.py

from typing import AsyncGenerator, Dict, Any
from app.connectors.base import BaseConnector, IngestDocument

class CustomAPIConnector(BaseConnector):
    def __init__(self, api_url: str, api_token: str):
        self.api_url = api_url
        self.api_token = api_token

    async def fetch(self) -> AsyncGenerator[IngestDocument, None]:
        """
        Fetches records and yields IngestDocument objects.
        """
        records = await self._query_api()

        for item in records:
            yield IngestDocument(
                url=item["link"],
                title=item["title"],
                content=item["body"],
                metadata={
                    "author": item.get("author", "unknown"),
                    "source": "custom_api",
                    "tags": item.get("tags", [])
                }
            )

    async def _query_api(self) -> list:
        # Implementation of HTTP fetch logic here
        return []
⚙️ Connector Configuration (config/crawler.yaml)
Define your crawling targets and schedules in crawler.yaml:

connectors:
  # 1. Web Crawling Target
  - name: "tech-docs"
    type: "web"
    base_url: "https://docs.example.com"
    max_depth: 3
    max_pages: 500
    respect_robots_txt: true
    rate_limit_delay: 1.0  # seconds

  # 2. Sitemap Target
  - name: "company-blog"
    type: "sitemap"
    sitemap_url: "https://example.com/sitemap.xml"
    include_patterns:
      - "^https://example.com/blog/.*"

  # 3. Local Files Target
  - name: "internal-knowledgebase"
    type: "filesystem"
    path: "/data/docs"
    file_extensions:
      - ".md"
      - ".pdf"
💻 Running Connectors
Via CLI
Run a specific crawler directly from your terminal:

# Run web spider on a single target
python -m app.crawler.cli run --target "tech-docs"

# Ingest all files from a local directory
python -m app.crawler.cli ingest-folder --path ./my-markdown-docs/
Via REST API
Trigger a crawl programmatically using the API:

curl -X POST http://localhost:8000/api/v1/crawl \
  -H "Content-Type: application/json" \
  -d '{
    "type": "web",
    "base_url": "https://example.com",
    "max_depth": 2,
    "max_pages": 50
  }'
🛡️ Crawler Safety & SSRF Protections
When deploying web crawlers, security precautions are enabled by default:

Private Network Blocking (SSRF Prevention):
The crawler automatically denies requests to internal or non-routable IP addresses:
127.0.0.0/8 (Loopback)
10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 (Private RFC 1918)
169.254.169.254 (Cloud metadata endpoints)
Robots.txt Enforcement: Respects Disallow directives and crawling delay requests.
Circuit Breakers: Aborts downloads for files exceeding 25 MB or requests that hang longer than 15 seconds.