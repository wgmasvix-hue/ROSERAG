# ROSERAG

**Retrieve · Reason · Respond**

ROSERAG is an institutional knowledge and research assistant platform. It combines document ingestion, semantic retrieval and LLM-assisted responses so users can explore an organisation's own knowledge base with supporting source material.

The repository contains a FastAPI service, a Next.js web platform, a Qdrant vector database and a Redis service, orchestrated with Docker Compose.

> **Project status:** active development. The repository includes application components and deployment workflows, but production readiness, security controls and end-to-end behaviour should be independently verified for each deployment.

## Architecture

```mermaid
flowchart LR
    U[Researcher / Staff] --> UI[Next.js Platform]
    UI --> API[FastAPI API]
    API --> ING[Document ingestion]
    ING --> V[(Qdrant vector store)]
    API --> R[(Redis service)]
    API --> LLM[LLM provider]
    V --> API
    LLM --> API
    API --> UI
```

See [architecture notes](docs/architecture.md) and the [security checklist](docs/security-and-operations.md).

## Repository layout

| Path | Purpose |
|---|---|
| `backend/` | FastAPI application, API routers, connectors and services |
| `platform/` | Next.js web application |
| `ui/` | Additional UI assets/build output used by the backend's static-serving fallback |
| `frontend/` | Legacy static frontend fallback |
| `k8s/` | Kubernetes-related deployment material |
| `docker-compose.yml` | Local multi-service development stack |
| `.env.example` | Environment configuration reference |
| `.github/workflows/` | CI, release and deployment workflows |

## Technology

- **API:** Python, FastAPI, Uvicorn and Pydantic
- **Web platform:** Next.js, React and TypeScript
- **Retrieval:** Qdrant and configurable embedding providers
- **LLM providers:** local Ollama or OpenAI-compatible API configuration
- **Supporting services:** Redis and Docker Compose
- **Document processing:** PyMuPDF

## Run locally with Docker Compose

### Prerequisites

- Git
- Docker Engine and Docker Compose plugin
- An LLM provider configured for the deployment (local Ollama or a compatible API)
- Sufficient memory and disk for the selected models and document collection

### 1. Clone and configure

```bash
git clone https://github.com/wgmasvix-hue/ROSERAG.git
cd ROSERAG
cp .env.example .env
```

Edit `.env`. Never commit real API keys or credentials.

### 2. Start the services

```bash
docker compose up --build -d
docker compose ps
```

### 3. Check the API and open the platform

```bash
curl http://localhost:8000/api/health
```

The Compose file maps the web platform to port `3000` and the API to port `8000`. Open `http://localhost:3000` in a browser.

For local Ollama use, ensure Ollama is reachable from the backend container at the configured `OLLAMA_BASE_URL`. The current Compose file points to `host.docker.internal:11434`; Linux hosts may need an explicit host-gateway mapping. See [architecture and troubleshooting](docs/architecture.md).

### Useful commands

```bash
docker compose logs -f backend
docker compose logs -f platform
docker compose ps
docker compose down
```

Qdrant and Redis data use named Docker volumes. Review backup and restore procedures before using the stack for valuable institutional content.

## API surface

The FastAPI application registers routers for document management, search, chat, ask, history, analytics, graph, copilot, DSpace bridge, drive and collections.

- Health check: `GET /api/health`
- Configuration: `GET /api/config`
- Interactive API schema: `/docs` (FastAPI Swagger UI, when enabled)

Use the running OpenAPI schema as the authoritative reference for request and response models; route contracts may evolve during development.

## Configuration

Start with [`.env.example`](.env.example). Important settings include:

- `LLM_PROVIDER`: local Ollama or compatible cloud API mode
- `OLLAMA_BASE_URL`, `OLLAMA_CHAT_MODEL`, `OLLAMA_EMBED_MODEL`
- `LLM_API_KEY`, `LLM_API_BASE`, `CHAT_MODEL`
- `EMBED_API_KEY`, `EMBED_API_BASE`, `EMBED_MODEL`
- `QDRANT_HOST`, `QDRANT_PORT`, `QDRANT_API_KEY`
- `CHUNK_SIZE`, `CHUNK_OVERLAP`, `TOP_K`

## Security and production deployment

The current Compose file publishes service ports for development convenience. Before exposing an instance to the internet:

1. Put the web platform and API behind a TLS-terminating reverse proxy.
2. Restrict Qdrant and Redis to private/internal access; do not expose their ports publicly.
3. Restrict API access and configure explicit CORS origins instead of wildcard origins.
4. Store provider keys in deployment secrets, not in Git.
5. Configure authentication and authorisation appropriate to the institution.
6. Back up the vector database and uploaded source documents, and test restoration.
7. Review CI deployment secrets and approval gates before enabling automatic deployment.

See [Security and operations](docs/security-and-operations.md).

## CI/CD

The repository includes GitHub Actions workflows for validation, container image publishing and deployment. A workflow file is configuration, not proof that a pipeline has passed. Check the [Actions tab](https://github.com/wgmasvix-hue/ROSERAG/actions) for current run results before relying on a release.

## Roadmap

The project points toward stronger repository integrations, knowledge graph capabilities, multi-user access controls, persistent audit history and research analytics. Treat these as roadmap items unless implementation and tests demonstrate otherwise.

## Contributing

1. Open an issue describing the problem or proposed change.
2. Create a feature branch.
3. Include tests or reproducible validation steps where practical.
4. Update documentation when behaviour, configuration or deployment steps change.
5. Open a pull request with a concise summary and verification notes.

## License

A `LICENSE` file is not currently present in this repository. The project owner should select and add an explicit open-source license before inviting reuse or external contributions.
