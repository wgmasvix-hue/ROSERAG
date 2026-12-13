# ROSERAG architecture

This document describes the services and flow represented by the current repository configuration. It is an implementation-oriented overview, not a guarantee that every optional provider or deployment topology is production-ready.

## Service topology

```mermaid
flowchart TB
    Browser[User browser] -->|HTTP / reverse proxy| Web[Next.js platform :3000]
    Web -->|API requests| API[FastAPI backend :8000]
    API -->|vectors / retrieval| Qdrant[(Qdrant :6333)]
    API -->|supporting cache service| Redis[(Redis :6379)]
    API -->|chat and embeddings| Provider[Ollama or configured API provider]
    API -->|document extraction| Extract[PyMuPDF]
    Extract -->|chunks and metadata| Qdrant
    API -->|uploaded source files| Data[(Persistent data directory)]
```

## Components

| Component | Responsibility | Current configuration |
|---|---|---|
| Next.js platform | Browser-facing application | `platform/`, port 3000 |
| FastAPI backend | HTTP API and application orchestration | `backend/`, port 8000 |
| Qdrant | Vector storage and similarity retrieval | Qdrant container, port 6333 |
| Redis | Supporting cache/service | Redis 7 Alpine container, port 6379 |
| LLM/embedding provider | Generation and vectorisation | Configurable through `.env` |
| Document processing | PDF text extraction | PyMuPDF dependency |

## Request and ingestion flow

1. A user interacts with the Next.js platform.
2. The platform sends requests to the FastAPI service.
3. For ingestion, the backend accepts a document, extracts text and prepares content for retrieval.
4. Embeddings and document chunks are stored in Qdrant.
5. For a question, the backend retrieves relevant material and calls the configured language model.
6. The API returns the response and available supporting metadata to the platform.

The precise chunking, metadata and citation behaviour is implemented in backend services and should be checked against the current code before making claims about guarantees.

## Configuration and local development

The root `.env.example` is the configuration reference. The Compose file sets Qdrant and Redis service hostnames for the backend and mounts `./data` into the backend container.

For local Ollama mode, the Compose file currently uses `http://host.docker.internal:11434`. On Linux, verify that this hostname resolves from the backend container; if it does not, add a host-gateway mapping or use an appropriate reachable host address.

## Operational considerations

- Qdrant and Redis use named volumes; deleting volumes can permanently remove their data.
- The Compose file currently publishes Qdrant, Redis, backend and platform ports on host interfaces. Use firewall rules or a hardened production Compose/proxy configuration so internal services are not publicly reachable.
- The FastAPI application currently configures permissive CORS. Set explicit trusted origins before public deployment.
- Uploaded documents and vector records are separate assets. A recovery plan must account for both.
