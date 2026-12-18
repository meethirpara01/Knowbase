# ADR 0001: Adopt a Modular Monolith Architecture

**Status:** Accepted  
**Date:** 2026-12-18  
**Deciders:** Engineering Architecture  

---

## 1. Context

Knowbase is a multi-tenant Enterprise Knowledge Intelligence Platform combining:
- Authentication, multi-organization RBAC, and document-level ACLs (`auth`, `organizations`, `documents`)
- Asynchronous document extraction, chunking, and OpenAI embedding generation (`ingestion`)
- Permission-aware hybrid search (`retrieval`)
- Grounded RAG Q&A with citations and conversation history (`qa`)

A core engineering constraint is **transactional and security consistency across domains**—especially ensuring that document permissions, tenant isolation, chunk indexing, and retrieval filtering never drift out of sync—while keeping operational complexity low enough for a lean team deploying via Docker Compose and GitHub Actions.

---

## 2. Decision

We will build the Knowbase backend as a **Modular Monolith** in Python/FastAPI with a companion Celery worker runtime built from the same codebase:

- **Single deployable codebase** organized into explicit domain modules (`auth`, `organizations`, `documents`, `ingestion`, `retrieval`, `qa`) under `backend/app/modules/`.
- **Single PostgreSQL + `pgvector` database** using shared-schema multi-tenancy with composite tenant-scoped foreign keys (`organization_id`) and SQL-level ACL filtering.
- **Process separation only where workload profiles diverge:** FastAPI handles low-latency HTTP requests and Q&A orchestration; Celery workers execute CPU/IO-intensive document ingestion via Redis.
- **In-process module boundaries:** Modules communicate via typed Python service facades and DTOs rather than HTTP/gRPC calls, while strictly forbidding ad-hoc cross-module table mutations or business logic inside FastAPI route handlers.

---

## 3. Alternatives Considered

### Alternative A: Microservices from Day One
Splitting `auth-service`, `document-service`, `ingestion-service`, `search-service`, and `qa-service` into independent services with separate databases and API gateways.

- **Rejected because:**
  1. **Cross-service ACL enforcement becomes fragile and slow:** Either `search-service` must make synchronous RPC calls to `document-service` on every query or replicate `document_permissions` via eventual-consistency event streams—creating a dangerous window where revoked permissions still allow RAG retrieval.
  2. **Operational overhead:** Multiple Docker images, separate Alembic migration pipelines, distributed tracing, contract testing, and inter-service auth tokens slow down MVP delivery without solving any current scale bottleneck.

### Alternative B: Unstructured Layered ("Big Ball of Mud") Monolith
Organizing code purely by technical layer (`models/`, `routes/`, `utils/`) with route handlers directly running SQLAlchemy queries and calling OpenAI.

- **Rejected because:**
  1. Mixing authorization checks, SQL queries, and LLM orchestration inside route handlers makes unit testing difficult and increases the risk of accidentally omitting `organization_id` or document ACL filters on a new endpoint.
  2. Refactoring or extracting an asynchronous worker later becomes painful when business logic is coupled to FastAPI request objects.

### Alternative C: Separate Vector Database (e.g., Pinecone/Qdrant) Alongside PostgreSQL
Using PostgreSQL for relational metadata/ACLs and a dedicated external vector store for embeddings.

- **Rejected because:**
  1. Introduces dual-write consistency problems when documents are deleted, re-ingested, or have permissions modified.
  2. Adds an extra infrastructure dependency outside the agreed stack when PostgreSQL + `pgvector` handles both HNSW vector search and `tsvector` keyword search transactionally in one SQL query.

---

## 4. Trade-Offs

### Positive Trade-Offs
- **Atomic Security & Data Consistency:** Document permissions, `status = 'ready'` transitions, and chunk vectors live in one ACID database. Retrieval filters permissions in the exact same SQL query as vector/FTS ranking.
- **Zero Network Hop Between Domains:** `qa` invokes `retrieval` in memory via a Python interface with full type checking and sub-millisecond call overhead.
- **Simple Local Dev & CI:** `docker compose up` starts Postgres, Redis, FastAPI, Celery, and Vite cleanly; integration tests run against one database schema managed by Alembic.
- **Clear Evolution Path:** Because `ingestion` already runs asynchronously in Celery and `retrieval` is behind a clean service interface, either module can be extracted into a standalone service later if compute or vector scale requires it.

### Negative Trade-Offs / Costs
- **Shared Failure Domain in API Process:** A memory spike or uncaught crash in the FastAPI process affects all HTTP endpoints (mitigated by offloading heavy file parsing/embedding to Celery workers and enforcing upload size limits).
- **Discipline Required to Preserve Boundaries:** Python does not enforce module privacy at compile time; developers could bypass module services and import another module's SQLAlchemy models directly unless prevented by code review and lint/import-linter checks.
- **Shared Database Scaling Ceiling:** Heavy ingestion writes and HNSW searches share PostgreSQL CPU/IOPS (mitigated with connection pooling, batch inserts, HNSW tuning, and read replicas post-MVP if needed).

---

## 5. Consequences & Guardrails

1. **Module Boundary Enforcement:** Add an architectural import check (e.g., `import-linter` or pytest architecture test) in GitHub Actions CI so `api/` only calls module services and modules only access their own tables (with `retrieval`'s read-only ACL query explicitly documented).
2. **Async vs Sync Worker Compatibility:** All domain logic in `ingestion` must remain framework-agnostic of FastAPI so Celery workers execute the exact same domain code without HTTP dependencies.
3. **Tenant Scope Discipline:** Every repository method on a tenant-owned table must require `organization_id` as an explicit parameter—never optional—so cross-tenant data leakage cannot happen by omission.
4. **Re-evaluation Trigger:** Revisit splitting `ingestion` or `retrieval` out of the monolith only when independent scaling metrics (e.g., sustained > 5M chunks exceeding single-node Postgres memory for HNSW, or multi-minute ingestion queue backlogs requiring isolated GPU/OCR nodes) justify distributed complexity.
