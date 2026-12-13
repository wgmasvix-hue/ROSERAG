# Security and operations notes

This is a deployment checklist for operators. It records risks visible in the repository configuration and actions to take before serving real institutional data.

## Before public deployment

- [ ] Put the application behind HTTPS using a maintained reverse proxy.
- [ ] Ensure Qdrant (6333) and Redis (6379) are not publicly reachable.
- [ ] Restrict the backend API (8000) to the reverse proxy or trusted network where possible.
- [ ] Configure explicit CORS origins. The current FastAPI application allows all origins.
- [ ] Add institution-appropriate authentication, authorisation and tenant isolation before storing private or restricted documents.
- [ ] Store API keys in a secrets manager or deployment environment, never in Git.
- [ ] Review upload limits, file-type validation, malware scanning and document retention.
- [ ] Define access logging and an audit-retention policy.
- [ ] Back up uploaded source documents and Qdrant data; test restore procedures.
- [ ] Review the GitHub Actions deployment workflow, SSH credentials, environment protection and rollback process.

## Current Compose port bindings

| Service | Host port |
|---|---:|
| Qdrant | 6333 and 6334 |
| Redis | 6379 |
| FastAPI backend | 8000 |
| Next.js platform | 3000 |

These bindings are convenient for development, but must not be assumed safe for a public server. Restrict them at the host firewall or use a production-specific Compose override with internal-only service networking and a reverse proxy.

## Secrets

The `.env.example` file is a template. Copy it to `.env` for local work, use unique strong credentials and ensure `.env` is ignored by Git. If a real credential is ever committed, rotate it; deleting the line in a later commit does not invalidate the exposed key.

## Incident and recovery basics

1. Isolate the affected service if a credential or data exposure is suspected.
2. Rotate affected provider and infrastructure credentials.
3. Preserve relevant logs and identify the exposure window.
4. Restore only from known-good backups.
5. Document the incident and corrective action.
