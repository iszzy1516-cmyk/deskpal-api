# Deskpal API

Multi-tenant **chatbot-as-a-service backend**. Businesses upload their content and get a customer-facing AI assistant they can embed anywhere.

## Stack

- **FastAPI** (Python) — REST API, OpenAPI docs
- **JWT auth + RBAC** — per-tenant roles (owner, agent, viewer)
- **RAG pipeline** — document ingestion, chunking, retrieval, with **prompt-injection defence**
- **Multi-tenant** — isolated data and settings per business
- **LLM backend** — pluggable (local Ollama/Qwen in dev, hosted models in prod)

## Architecture

```
frontend (React) ──► FastAPI ──► auth (JWT/RBAC)
                        │
                        ├─► tenant store (per-business docs)
                        ├─► RAG: embed → retrieve → answer
                        └─► injection guard on every user turn
```

## Security notes

- Passwords hashed (bcrypt), tokens short-lived
- Retrieval is scoped per tenant — no cross-tenant leakage
- User input is treated as hostile: injection patterns are filtered before they reach the model

## Run it

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Tests: `pytest` (21 tests covering auth, tenancy, RAG and injection handling).
