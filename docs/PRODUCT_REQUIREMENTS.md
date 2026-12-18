# Knowbase — Product Requirements Document (PRD)

**Status:** Draft (Foundation)  
**Target Release:** v1.0 (MVP)  
**Architecture Style:** Multi-Tenant Modular Monolith  

---

## 1. Product Overview

**Knowbase** is a multi-tenant Enterprise Knowledge Intelligence Platform that enables organizations to centralize internal documents and allow employees to ask natural-language questions over that knowledge base using an AI-powered Retrieval-Augmented Generation (RAG) pipeline.

Unlike generic LLM chat tools, Knowbase:
- Grounds answers strictly in an organization's uploaded documents.
- Returns explicit, verifiable **citations** (document title, page/section reference, and supporting excerpt) for every claim.
- Enforces **strict tenant isolation** and **document-level access control** prior to retrieval so unauthorized content is never exposed to the user or passed to the LLM.

---

## 2. Target Users & Personas

| Persona | Organization Role | Primary Goals | Key Pain Points |
| :--- | :--- | :--- | :--- |
| **Organization Owner / IT Admin** | `owner` / `admin` | Provision organization workspace, onboard employees, assign roles, audit/govern access to sensitive documents. | Data sprawl across drives, fear of leaking confidential HR/finance docs via AI tools, lack of access controls. |
| **Knowledge Contributor (Employee / Lead)** | `member` | Upload team handbooks, SOPs, architecture specs, and PDFs; restrict sensitive files to specific teammates; search and ask questions. | Time wasted hunting across folders and outdated wikis; teammates repeatedly asking the same questions. |
| **Knowledge Consumer (Employee / Auditor)** | `viewer` | Quickly find accurate answers with source references from authorized documents without accidentally modifying content. | Slow onboarding, uncertainty about whether an answer reflects official policy. |

---

## 3. Core Problems Solved

1. **Fragmented Institutional Knowledge:** Critical policies, runbooks, and specifications sit inside static PDFs, Word documents, and Markdown files where keyword-only search fails on semantic queries.
2. **Unverified AI Hallucinations:** Generic AI assistants fabricate answers or lack internal company context, making them unusable for compliance, engineering, or HR decisions.
3. **Access Control Blind Spots in AI Search:** Naive RAG prototypes index all company files into a shared vector store without permission filtering, risking leakage of restricted documents (e.g., executive memos, compensation docs) to unauthorized employees.
4. **Slow Ingestion Feedback Loops:** Uploading large documents synchronously blocks web requests and times out; users need reliable asynchronous processing with clear status visibility.

---

## 4. Functional Requirements

### 4.1 Authentication & Account Management
- **FR-AUTH-01:** Users can register with email, password, and full name.
- **FR-AUTH-02:** Users can log in with email and password to obtain a short-lived JWT access token and a rotatable refresh token.
- **FR-AUTH-03:** Users can refresh access tokens and explicitly log out (revoking the active refresh token).
- **FR-AUTH-04:** Authenticated users can retrieve their own profile and list organizations they belong to.

### 4.2 Multi-Tenant Organization & Membership Management
- **FR-ORG-01:** Any authenticated user can create a new organization (automatically becoming its `owner`).
- **FR-ORG-02:** A user may belong to multiple organizations with distinct roles per organization.
- **FR-ORG-03:** `owner` and `admin` users can add existing registered users to the organization with a designated role (`admin`, `member`, or `viewer`), update member roles, and remove members.
- **FR-ORG-04:** Only an `owner` can promote a member to `owner`, demote another `owner`, or delete the organization. The system must prevent removing or demoting the last remaining `owner`.

### 4.3 Role-Based Access Control (RBAC) & Document-Level Permissions
- **FR-RBAC-01:** Organization roles enforce coarse-grained permissions:
  - `owner`: Full organization administration, membership & role management, full access to all organization documents and settings.
  - `admin`: Manage members (`admin`, `member`, `viewer`), manage all organization documents and document ACLs, upload/delete documents, query Q&A.
  - `member`: Upload documents, manage/delete documents they uploaded or hold `manage` ACL on, view `org_wide` documents and explicitly shared `restricted` documents, query Q&A.
  - `viewer`: View and search `org_wide` documents and explicitly shared `restricted` documents, query Q&A and manage their own conversations; cannot upload, modify, or delete documents.
- **FR-RBAC-02:** Every document has a visibility mode:
  - `org_wide`: Readable by all active members of the owning organization.
  - `restricted`: Readable only by the uploader, organization `owner`/`admin`, and users explicitly granted `read` or `manage` access in document permissions.
- **FR-RBAC-03:** Document owners (uploaders with `member` role or higher), `admin`, and `owner` can grant or revoke per-user document permissions (`read` or `manage`) for members within the same organization.

### 4.4 Document Upload, Ingestion & Lifecycle
- **FR-DOC-01:** Authorized users (`owner`, `admin`, `member`) can upload documents (`PDF`, `DOCX`, `TXT`, `MD`) with a title and initial visibility (`org_wide` or `restricted`).
- **FR-DOC-02:** Maximum file size (e.g., 25 MB in MVP) and MIME/extension validation are enforced on upload; duplicate or corrupted files return clear validation errors.
- **FR-DOC-03:** Uploaded files are persisted safely and queued for asynchronous background processing (`pending` -> `processing` -> `ready` | `failed`).
- **FR-DOC-04:** Ingestion extracts text (preserving page numbers where available), normalizes whitespace, splits content into overlapping token-bounded chunks, generates vector embeddings via OpenAI, and stores both embeddings and full-text search vectors atomically.
- **FR-DOC-05:** Users can view document metadata, processing status, and failure reasons (for `failed` documents), retry failed ingestion, update metadata/visibility, download original files (if authorized), or delete documents (cascading to chunks and embeddings).

### 4.5 Hybrid Search & Grounded Question Answering (RAG)
- **FR-RAG-01:** Users can run direct hybrid search over authorized `ready` documents in an organization, combining semantic vector similarity and lexical keyword matching.
- **FR-RAG-02:** Users can ask natural-language questions within a new or existing conversation inside an organization.
- **FR-RAG-03:** Retrieval filters by `organization_id`, `status = 'ready'`, and the requesting user's effective document permissions **inside the database query** prior to ranking and LLM prompt construction.
- **FR-RAG-04:** The system generates an answer via the OpenAI LLM using only the retrieved authorized chunks and recent conversation turns, instructing the model to refuse or state uncertainty when evidence is insufficient.
- **FR-RAG-05:** Every assistant answer persists and returns structured citations referencing specific documents, chunk excerpts, page numbers (if present), and relevance metadata.

### 4.6 Conversation History
- **FR-CONV-01:** Users can list their own conversations within a specific organization, view full message threads with persisted citations, rename conversations, and delete conversations.
- **FR-CONV-02:** Conversations are strictly scoped to `(organization_id, user_id)`; other members—including admins—cannot read a user's private Q&A history in the MVP.

---

## 5. Non-Functional Requirements

| Category | Requirement | Target / Mechanism |
| :--- | :--- | :--- |
| **Security & Tenant Isolation** | Zero cross-tenant leakage; zero reliance on frontend hiding. | Server-side enforcement of `organization_id` and document ACLs in backend services and SQL retrieval queries; Argon2id password hashing; hashed refresh tokens. |
| **Performance & Latency** | Responsive API and search experience. | Metadata/auth endpoints `< 200 ms` p95; hybrid search `< 500 ms` p95; end-to-end Q&A `< 5 s` p95 (dominated by OpenAI LLM latency); ingestion completely offloaded to Celery workers. |
| **Reliability & Idempotency** | Resilient background ingestion under transient failures. | Celery retries with exponential backoff + jitter for OpenAI rate limits; idempotent chunk replacement per `ingestion_version` wrapped in a DB transaction; dead-letter (`failed`) status recording. |
| **Scalability (MVP Horizon)** | Support dozens of organizations, ~100k–1M chunks. | PostgreSQL `pgvector` HNSW index + GIN full-text index; connection pooling; stateless FastAPI and Celery workers scalable horizontally within Docker Compose. |
| **Observability & Auditability** | Traceable failures and request correlation. | Structured JSON logging with `request_id`, `organization_id`, `user_id`, and `document_id` (excluding raw document/prompt secrets in production info logs). |
| **Maintainability & Testability** | Clean separation between transport, business logic, and persistence. | Modular monolith with pure domain/service modules testable via pytest without HTTP overhead; Alembic-managed schema migrations; GitHub Actions CI checks. |

---

## 6. MVP Scope

Included in **v1.0 MVP**:
- Email/password authentication with JWT access tokens + refresh token rotation.
- Multi-organization workspaces with RBAC (`owner`, `admin`, `member`, `viewer`).
- Direct user addition to organizations (by existing registered email) and role management.
- Document upload (`PDF`, `DOCX`, `TXT`, `MD`) using configurable local/volume file storage behind a storage abstraction.
- Asynchronous Celery + Redis ingestion pipeline with status tracking and retry.
- Hybrid retrieval (`pgvector` cosine similarity + PostgreSQL `tsvector` full-text search merged via Reciprocal Rank Fusion).
- Synchronous Q&A endpoint (`POST .../messages`) returning grounded answers with verified citations, plus conversation history management.
- React + Vite single-page web application covering login, org switcher, member management, document library & permissions, and RAG chat UI with citation drawer.
- Docker Compose local/staging deployment and GitHub Actions CI (lint, type-check, tests).

---

## 7. Features Outside MVP Scope (Post-MVP Roadmap)

The following capabilities are **explicitly deferred** to avoid premature complexity:
- **Email Invitations & SSO/SAML/OAuth2:** Sending transactional invite emails, Google/Okta OIDC/SAML enterprise SSO.
- **External Cloud Connectors:** Automated sync from Google Drive, Notion, Confluence, Slack, or SharePoint.
- **Streaming SSE/WebSocket Responses:** Token-by-token streaming for Q&A answers (MVP uses standard request/response JSON).
- **OCR for Scanned PDFs & Multimodal Parsing:** Tesseract/Vision OCR for image-only PDFs, table/chart extraction pipelines.
- **S3 / Object Storage Driver & Multi-Region Replication:** Swapping the local volume storage adapter for S3/GCS (prepared via interface, deferred in deployment).
- **Row-Level Security (RLS) Policy Enforcement & Audit Log UI:** Dedicated compliance audit trail dashboard and billing/usage quotas per tenant.
- **Chunk Re-ranking Cross-Encoders & Evaluation Harness:** Dedicated reranker models and automated RAGAS/eval dashboards.
