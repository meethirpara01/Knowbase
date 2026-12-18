# Knowbase — System Architecture

**Architecture Style:** Modular Monolith with Asynchronous Background Workers  
**Primary Runtime:** Python 3.12+ (FastAPI + Celery), PostgreSQL 16 (`pgvector`), Redis, React (Vite)

---

## 1. High-Level Architecture

Knowbase is deployed as a **modular monolith**: a single backend codebase organized into strictly bounded domain modules, running as two runtime processes built from the same image/codebase:
1. **API Server (FastAPI):** Serves versioned REST endpoints (`/api/v1/...`), handles authentication, enforces tenant and document authorization, executes synchronous search and RAG Q&A, and enqueues ingestion jobs.
2. **Background Worker (Celery):** Consumes document ingestion tasks from Redis, performs CPU/IO-heavy extraction, chunking, and OpenAI embedding calls, and persists chunks to PostgreSQL.

Both processes share:
- **PostgreSQL + `pgvector`:** System of record for users, organizations, memberships, document metadata, ACLs, text chunks, `tsvector` full-text indexes, `vector(1536)` embeddings, and conversations.
- **Redis:** Message broker (and lightweight task state/rate-limit store) for Celery.
- **Shared Document Storage Volume (MVP):** Abstracted behind a `StorageBackend` interface (`LocalVolumeStorage` in Docker Compose; swappable to S3-compatible object storage without domain changes).

```mermaid
flowchart TB
    User["User Browser (React + Vite SPA)"]
    API["FastAPI Modular Monolith (/api/v1)"]
    Worker["Celery Worker (Ingestion Module)"]
    DB[("PostgreSQL 16 + pgvector")]
    Redis[("Redis (Broker)")]
    Storage[("Shared File Volume / Object Store")]
    OpenAI["OpenAI API (Embeddings & Chat LLM)"]

    User -->|"HTTPS / JSON + JWT"| API
    API -->|"SQLAlchemy (Tenant & ACL Scoped)"| DB
    API -->|"Enqueue Task"| Redis
    API -->|"Read / Write Raw Files"| Storage
    API -->|"Query Embedding & Answer Generation"| OpenAI

    Redis -->|"Consume Ingestion Jobs"| Worker
    Worker -->|"Read Raw Files"| Storage
    Worker -->|"Batch Embeddings"| OpenAI
    Worker -->|"Persist Chunks & Status"| DB
```

---

## 2. Backend Module Structure & Responsibilities

The backend codebase follows a modular monolith layout under `backend/app/`:

```text
backend/app/
├── core/                  # Cross-cutting infrastructure (no business rules)
│   ├── config.py          # Pydantic BaseSettings
│   ├── database.py        # SQLAlchemy engine, session lifecycle
│   ├── security.py        # Argon2id password hashing, JWT encode/decode
│   ├── storage.py         # StorageBackend protocol + LocalVolumeStorage
│   ├── logging.py         # Structured JSON logging + request_id context
│   └── exceptions.py      # Domain exception hierarchy & HTTP error mapper
├── modules/
│   ├── auth/              # Identity, login, token rotation, user profile
│   ├── organizations/     # Tenants, memberships, RBAC role management
│   ├── documents/         # Document lifecycle, upload/download, ACLs, job dispatch
│   ├── ingestion/         # Text extraction, normalization, chunking, embedding
│   ├── retrieval/         # AuthZ-filtered hybrid search (pgvector + FTS + RRF)
│   └── qa/                # Conversations, RAG prompt assembly, LLM & citations
├── api/
│   └── v1/                # FastAPI routers, Pydantic schemas, auth dependencies
└── workers/
    └── celery_app.py      # Celery app wiring & task registration
```

### Module Boundaries & Rules

1. **API Layer (`api/v1/`) Contains Zero Business Logic:** Routers only parse HTTP inputs via Pydantic, resolve auth/org dependencies, invoke a module service method, and serialize the response DTO.
2. **Domain Services Own Business Rules & Transactions:** Each module exposes a public service/facade (e.g., `DocumentService`, `RetrievalService`, `QAService`) with clear input/output schemas.
3. **No Cross-Module ORM Coupling:** Modules must not query or mutate another module's internal tables directly via ad-hoc SQL joins when a service contract exists. The intentional exception is **`retrieval`**, which reads `documents` and `document_permissions` (or uses a `DocumentAccessFilter` predicate provided by `documents`) inside a single SQL query to guarantee atomic permission filtering at retrieval time.
4. **Shared Core Only for Infrastructure:** `core/` holds config, DB session management, cryptographic helpers, storage protocols, and error types—never domain entities.

| Module | Owns Tables | Primary Responsibilities | Depends On |
| :--- | :--- | :--- | :--- |
| `auth` | `users`, `refresh_tokens` | Registration, credential verification, JWT issuance, refresh token rotation & revocation | `core` |
| `organizations` | `organizations`, `organization_memberships` | Tenant creation, slug management, member lookup, RBAC role enforcement | `core`, `auth` (user lookup) |
| `documents` | `documents`, `document_permissions` | Upload validation, file storage, visibility & per-user ACLs, deletion, ingestion dispatch | `core`, `organizations` (membership checks) |
| `ingestion` | `document_chunks` (writes) | Text extraction (`PDF`, `DOCX`, `TXT`, `MD`), chunking, OpenAI embedding batches, atomic chunk persistence | `core`, `documents` (status transitions) |
| `retrieval` | `document_chunks` (reads) | Query embedding, SQL permission-filtered vector + FTS search, Reciprocal Rank Fusion (RRF) | `core`, `documents` (ACL filter spec) |
| `qa` | `conversations`, `messages`, `message_citations` | Conversation CRUD, prompt context assembly, OpenAI LLM completion, citation verification | `core`, `retrieval`, `organizations` |

---

## 3. Component Communication

- **Synchronous In-Process Calls:** Within the FastAPI process, `qa` calls `retrieval.search_authorized_chunks(...)` directly as a Python method returning typed DTOs (`RetrievedChunk`). There is no HTTP or RPC serialization overhead between modules.
- **Asynchronous Task Dispatch:** `documents` commits the `documents` record (`status = 'pending'`) **before** publishing `ingest_document(document_id, organization_id, ingestion_version)` to Redis via Celery. This prevents race conditions where a worker picks up a task before the database transaction is visible.
- **Frontend-to-Backend:** The React + Vite SPA communicates exclusively over JSON/multipart REST APIs under `/api/v1`, carrying `Authorization: Bearer <access_token>` and specifying the active tenant in the URL path (`/api/v1/orgs/{org_id}/...`).

---

## 4. Document Ingestion Workflow

Document ingestion is fully asynchronous to keep API uploads fast and isolate transient OpenAI or parsing failures.

```mermaid
sequenceDiagram
    actor User
    participant API as FastAPI (documents)
    participant Store as StorageBackend
    participant DB as PostgreSQL
    participant Broker as Redis / Celery
    participant Worker as Ingestion Worker
    participant OpenAI as OpenAI Embeddings

    User->>API: POST /api/v1/orgs/{org_id}/documents (multipart file)
    API->>API: Verify JWT, org membership, role >= member
    API->>API: Validate MIME, extension, size (<= 25 MB), SHA-256
    API->>Store: Write raw file to storage_key
    API->>DB: INSERT documents (status='pending', ingestion_version=1)
    DB-->>API: Commit
    API->>Broker: Enqueue ingest_document(doc_id, org_id, version=1)
    API-->>User: 202 Accepted (document metadata, status='pending')

    Broker->>Worker: Deliver ingest_document task
    Worker->>DB: UPDATE documents SET status='processing' WHERE id=doc_id AND status IN ('pending','failed')
    Worker->>Store: Read raw bytes from storage_key
    Worker->>Worker: Extract text + page numbers, normalize, chunk (e.g. 500 tokens, 75 overlap)
    Worker->>OpenAI: Create embeddings in batches (retry w/ backoff on 429/5xx)
    OpenAI-->>Worker: Vector embeddings (1536 dims)
    Worker->>DB: BEGIN TX: DELETE old chunks for doc_id -> BULK INSERT document_chunks -> UPDATE documents SET status='ready', chunk_count=N
    DB-->>Worker: Commit
```

### Reliability & Idempotency Rules
- **Version Guard:** Every ingestion run carries `ingestion_version`. If a document is deleted or re-uploaded while a stale task is queued, the worker aborts if the DB record no longer matches `ingestion_version`.
- **Atomic Chunk Replacement:** Deletion of stale chunks and insertion of new chunks + status transition to `ready` happen in a single database transaction.
- **Failure Handling:** After max Celery retries (e.g., 3 retries with exponential backoff), the worker records `status = 'failed'` and a sanitized `error_message` (never exposing API keys or stack traces to end users).

---

## 5. Question-Answering & Hybrid Retrieval Workflow

```mermaid
sequenceDiagram
    actor User
    participant API as FastAPI (qa)
    participant Retrieval as Retrieval Service
    participant DB as PostgreSQL + pgvector
    participant OpenAI as OpenAI API

    User->>API: POST /api/v1/orgs/{org_id}/conversations/{conv_id}/messages
    API->>API: Verify JWT & org membership (any active role)
    API->>DB: Verify conversation belongs to (org_id, user_id)
    API->>DB: Fetch recent N turns of conversation history
    API->>Retrieval: search_authorized_chunks(org_id, user_id, role, query, top_k=8)
    Retrieval->>OpenAI: Generate query embedding
    OpenAI-->>Retrieval: query_vector
    Retrieval->>DB: Hybrid SQL: authZ CTE + Top-K Vector (<=>) + Top-K FTS (tsvector) + RRF
    DB-->>Retrieval: Authorized ranked chunks + document metadata
    Retrieval-->>API: List[RetrievedChunk]

    alt No authorized chunks meet minimum relevance threshold
        API->>DB: Save user message + refusal assistant message (0 citations)
        API-->>User: 201 Created (grounded refusal)
    else Authorized chunks found
        API->>OpenAI: Chat completion (system grounding prompt + chunks [1..K] + recent history + question)
        OpenAI-->>API: Answer text + citation indices + token usage
        API->>API: Validate cited indices exist in retrieved chunks
        API->>DB: TX: Save user message, assistant message, and message_citations
        API-->>User: 201 Created (message + verified citations)
    end
```

### Hybrid Search Strategy (PostgreSQL Native)
1. **Authorization Pre-Filter CTE:** Restricts candidate documents strictly to `organization_id = :org_id`, `status = 'ready'`, and user visibility (`owner`/`admin` see all org docs; `member`/`viewer` see `org_wide`, own `uploaded_by`, or docs with matching `document_permissions`).
2. **Dense Vector Search:** Uses `pgvector` cosine distance (`embedding <=> :query_vector`) over an HNSW index, selecting the top 30 authorized candidates.
3. **Lexical Keyword Search:** Uses PostgreSQL `websearch_to_tsquery('english', :query)` against a stored `GIN`-indexed `tsvector` column (`search_vector`), selecting the top 30 authorized candidates ranked by `ts_rank_cd`.
4. **Reciprocal Rank Fusion (RRF):** Combines vector rank $r_v$ and lexical rank $r_l$ via:
   $$\text{RRF}(c) = \frac{1}{k + r_v(c)} + \frac{1}{k + r_l(c)}, \quad k = 60$$
   Top $K$ (default 8) fused chunks are returned for answer synthesis.

---

## 6. Authentication & Authorization Flow

### Authentication
- **Access Tokens:** Short-lived JWTs (e.g., 15 minutes) signed with `HS256` (MVP) or `RS256`, containing `sub` (user UUID), `exp`, `iat`, and `type="access"`.
- **Refresh Tokens:** Opaque cryptographically random tokens (32+ bytes), returned to the client on login/refresh and stored as a **SHA-256 hash** in `refresh_tokens`. Every refresh rotates the token and revokes the previous one; reuse of a revoked token triggers revocation of the user's active token family.
- **No Tenant Claim Hardcoded in JWT:** Because a user can belong to multiple organizations with different roles (and roles can change immediately), the JWT identifies **only the user**. Active tenant role is resolved per request from `organization_memberships` for `{org_id}` in the URL path.

### Defense-in-Depth Tenant & Document Authorization
> **Security Invariant:** Hiding UI buttons, filtering citations client-side, or filtering results *after* top-K vector retrieval is **never** acceptable.

1. **Tenant Isolation:** Every tenant-scoped endpoint is mounted under `/api/v1/orgs/{org_id}/...`. A FastAPI dependency (`require_org_membership`) verifies the user belongs to `{org_id}` before entering route logic; otherwise it returns `403 Forbidden` (or `404` when avoiding org enumeration—consistent policy documented in `API_DESIGN.md`).
2. **Role Check:** Endpoints declare minimum required roles (`require_org_role(OrganizationRole.ADMIN)`).
3. **Document ACL Enforcement in SQL:**
   - Upload, download, metadata update, ACL management, and deletion check `can_access_document` / `can_manage_document` on the backend.
   - RAG retrieval embeds the permission predicate directly into the SQL candidate filter **before** `ORDER BY` and `LIMIT`. Thus, a `viewer` asking about a confidential HR document they lack access to will never have its chunks retrieved, ranked, or sent to OpenAI.

---

## 7. Architectural Risks & Unresolved Decisions

| Risk / Open Decision | Impact | Engineering Recommendation |
| :--- | :--- | :--- |
| **Shared Volume Storage in Multi-Node Deployments** | `LocalVolumeStorage` requires API and Celery containers to share a mounted volume (works in Docker Compose, breaks across separate hosts). | Keep `StorageBackend` as an abstract protocol from day one; migrate to S3/MinIO when scaling across multiple hosts. |
| **PostgreSQL RLS vs Application-Layer Filtering** | Relying solely on app-layer `WHERE organization_id = :org_id` risks developer omission. | Enforce tenant-scoped repository base methods in CI tests *and* evaluate enabling PostgreSQL Row-Level Security (`SET LOCAL app.current_org_id`) in v1.1 once connection pooling (`psycopg` async + PgBouncer transaction pooling) interactions are tested. |
| **Driver Consistency (FastAPI Async vs Celery Sync)** | `asyncpg` cannot be used cleanly in standard sync Celery workers without bridging event loops. | Standardize on **`psycopg` (v3)**, which supports both `psycopg+async` for FastAPI and `psycopg` sync for Celery using the same SQLAlchemy 2.0 models. |
| **OpenAI Cost, Latency & Rate Limits** | High upload bursts can hit OpenAI TPM/RPM limits; large contexts inflate latency and token spend. | Batch embeddings (e.g., 100 chunks/call), cap per-org/per-request context tokens, configure Celery rate limits/backoff, and log `token_usage` per message for future quota controls. |
| **PDF Extraction Quality** | Complex multi-column PDFs or scanned image PDFs yield poor text with basic extractors. | Start with `pypdf` / `pymupdf` (clarify licensing—prefer `pypdf` MIT/BSD or `pdfplumber` MIT for permissive licensing) and document scanned-PDF OCR as explicitly out-of-MVP. |
| **Chunking Granularity vs Context Window** | Too-small chunks lose context; too-large chunks dilute vector similarity. | Default to ~500 tokens with 75-token overlap and section/paragraph boundary preference; store `chunk_index` and `ingestion_version` to support future re-indexing. |
