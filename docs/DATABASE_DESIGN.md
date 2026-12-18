# Knowbase — Database Design

**Database Engine:** PostgreSQL 16+  
**Extensions:** `vector` (`pgvector`), `citext` (case-insensitive email uniqueness)  
**ORM & Migrations:** SQLAlchemy 2.0 + Alembic (`psycopg` v3 driver)

---

## 1. Multi-Tenant Data Model Strategy

Knowbase uses a **Shared Database, Shared Schema** multi-tenant model with an explicit `organization_id` discriminator on every tenant-owned table (`organization_memberships`, `documents`, `document_permissions`, `document_chunks`, `conversations`, `messages`, `message_citations`).

### Structural Tenant Integrity Guarantees
1. **Composite Foreign Keys for Cross-Tenant Prevention:**  
   - `documents` defines a unique constraint on `(organization_id, id)`.
   - `organization_memberships` defines a unique constraint on `(organization_id, user_id)`.
   - `document_permissions` references **both** `documents(organization_id, id)` and `organization_memberships(organization_id, user_id)` using `organization_id`. This makes it **physically impossible at the database level** to grant a document permission across tenant boundaries or to a non-member of that organization.
   - `document_chunks`, `conversations`, `messages`, and `message_citations` also carry `organization_id` and composite FKs back to their parent tenant-scoped records so every table can be queried or partitioned by `organization_id` without extra joins.
2. **Primary Keys:** All tables use `UUID` primary keys generated via `gen_random_uuid()` to prevent sequential ID enumeration across tenants.
3. **Optional Defense-in-Depth (Post-MVP / Hardening):** Carrying `organization_id` on every tenant table allows enabling PostgreSQL Row-Level Security (RLS) policies later with zero schema redesign.

---

## 2. Entity-Relationship Diagram

```mermaid
erDiagram
    users ||--o{ refresh_tokens : "has"
    users ||--o{ organization_memberships : "belongs to"
    organizations ||--o{ organization_memberships : "has members"
    organizations ||--o{ documents : "owns"
    users ||--o{ documents : "uploads"
    documents ||--o{ document_permissions : "grants"
    organization_memberships ||--o{ document_permissions : "receives"
    documents ||--o{ document_chunks : "splits into"
    organizations ||--o{ conversations : "scopes"
    users ||--o{ conversations : "owns"
    conversations ||--o{ messages : "contains"
    messages ||--o{ message_citations : "cites"
    documents ||--o{ message_citations : "referenced by"
    document_chunks ||--o{ message_citations : "grounded in"

    users {
        uuid id PK
        citext email UK
        text password_hash
        text full_name
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    refresh_tokens {
        uuid id PK
        uuid user_id FK
        text token_hash UK
        timestamptz expires_at
        timestamptz revoked_at
        timestamptz created_at
    }

    organizations {
        uuid id PK
        text name
        citext slug UK
        uuid created_by FK
        timestamptz created_at
        timestamptz updated_at
    }

    organization_memberships {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        text role
        uuid invited_by FK
        timestamptz created_at
        timestamptz updated_at
    }

    documents {
        uuid id PK
        uuid organization_id FK
        uuid uploaded_by FK
        text title
        text filename
        text content_type
        bigint file_size_bytes
        text storage_key
        text checksum_sha256
        text visibility
        text status
        text error_message
        int chunk_count
        int ingestion_version
        timestamptz created_at
        timestamptz updated_at
        timestamptz processed_at
    }

    document_permissions {
        uuid id PK
        uuid organization_id FK
        uuid document_id FK
        uuid user_id FK
        text access_level
        uuid granted_by FK
        timestamptz created_at
    }

    document_chunks {
        uuid id PK
        uuid organization_id FK
        uuid document_id FK
        int chunk_index
        text content
        int token_count
        int page_number
        text section_heading
        jsonb metadata
        tsvector search_vector
        vector embedding
        timestamptz created_at
    }

    conversations {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        text title
        timestamptz created_at
        timestamptz updated_at
    }

    messages {
        uuid id PK
        uuid organization_id FK
        uuid conversation_id FK
        text role
        text content
        text model_name
        jsonb token_usage
        timestamptz created_at
    }

    message_citations {
        uuid id PK
        uuid organization_id FK
        uuid message_id FK
        uuid document_id FK
        uuid chunk_id FK
        int citation_index
        text document_title
        int page_number
        text excerpt
        float relevance_score
        timestamptz created_at
    }
```

---

## 3. Detailed Table Specifications

### 3.1 Identity & Authentication (`auth` module)

#### `users`
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK, DEFAULT gen_random_uuid()` | Immutable user identifier |
| `email` | `CITEXT` | `NOT NULL, UNIQUE` | Case-insensitive login email |
| `password_hash` | `TEXT` | `NOT NULL` | Argon2id hash |
| `full_name` | `TEXT` | `NOT NULL` | Display name |
| `is_active` | `BOOLEAN` | `NOT NULL, DEFAULT true` | Soft deactivation flag |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | |

#### `refresh_tokens`
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK, DEFAULT gen_random_uuid()` | |
| `user_id` | `UUID` | `NOT NULL, FK -> users(id) ON DELETE CASCADE` | |
| `token_hash` | `TEXT` | `NOT NULL, UNIQUE` | SHA-256 hex digest of raw token |
| `expires_at` | `TIMESTAMPTZ` | `NOT NULL` | Expiration timestamp |
| `revoked_at` | `TIMESTAMPTZ` | `NULL` | Populated on logout or rotation |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | |

**Indexes:** `idx_refresh_tokens_user_id (user_id)`.

---

### 3.2 Organizations & Memberships (`organizations` module)

#### `organizations`
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK, DEFAULT gen_random_uuid()` | Tenant identifier |
| `name` | `TEXT` | `NOT NULL` | Human-readable org name |
| `slug` | `CITEXT` | `NOT NULL, UNIQUE` | URL-safe unique slug |
| `created_by` | `UUID` | `NULL, FK -> users(id) ON DELETE SET NULL` | Creator audit reference |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | |

#### `organization_memberships`
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK, DEFAULT gen_random_uuid()` | |
| `organization_id` | `UUID` | `NOT NULL, FK -> organizations(id) ON DELETE CASCADE` | |
| `user_id` | `UUID` | `NOT NULL, FK -> users(id) ON DELETE CASCADE` | |
| `role` | `TEXT` | `NOT NULL, CHECK (role IN ('owner','admin','member','viewer'))` | Organization RBAC role |
| `invited_by` | `UUID` | `NULL, FK -> users(id) ON DELETE SET NULL` | |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | |

**Unique Constraints:**
- `uq_org_membership (organization_id, user_id)` — Also serves as target for composite FKs from `document_permissions` and `conversations`.
**Indexes:** `idx_org_memberships_user_id (user_id)` (supports fast `GET /api/v1/orgs` listing).

---

### 3.3 Documents & Access Permissions (`documents` module)

#### `documents`
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK, DEFAULT gen_random_uuid()` | |
| `organization_id` | `UUID` | `NOT NULL, FK -> organizations(id) ON DELETE CASCADE` | |
| `uploaded_by` | `UUID` | `NULL, FK -> users(id) ON DELETE SET NULL` | Preserves doc if uploader leaves |
| `title` | `TEXT` | `NOT NULL` | Display title |
| `filename` | `TEXT` | `NOT NULL` | Sanitized original filename |
| `content_type` | `TEXT` | `NOT NULL` | Validated MIME type |
| `file_size_bytes` | `BIGINT` | `NOT NULL, CHECK (file_size_bytes > 0)` | |
| `storage_key` | `TEXT` | `NOT NULL, UNIQUE` | `{org_id}/{doc_id}/{filename}` |
| `checksum_sha256` | `TEXT` | `NOT NULL` | File integrity & deduplication reference |
| `visibility` | `TEXT` | `NOT NULL, CHECK (visibility IN ('org_wide','restricted'))` | Default `'org_wide'` or `'restricted'` |
| `status` | `TEXT` | `NOT NULL, CHECK (status IN ('pending','processing','ready','failed'))` | Ingestion lifecycle state |
| `error_message` | `TEXT` | `NULL` | Sanitized failure summary |
| `chunk_count` | `INTEGER` | `NOT NULL, DEFAULT 0` | Populated upon `ready` |
| `ingestion_version` | `INTEGER` | `NOT NULL, DEFAULT 1` | Incremented on retry/re-ingest |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | |
| `processed_at` | `TIMESTAMPTZ` | `NULL` | Timestamp when `ready` |

**Unique Constraints & Indexes:**
- `uq_documents_org_id_id (organization_id, id)` — Target for composite FKs.
- `idx_documents_org_status (organization_id, status, created_at DESC)` — Fast library listing and status filtering.

#### `document_permissions`
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK, DEFAULT gen_random_uuid()` | |
| `organization_id` | `UUID` | `NOT NULL` | Tenant discriminator |
| `document_id` | `UUID` | `NOT NULL` | |
| `user_id` | `UUID` | `NOT NULL` | Target member |
| `access_level` | `TEXT` | `NOT NULL, CHECK (access_level IN ('read','manage'))` | Granular doc capability |
| `granted_by` | `UUID` | `NULL, FK -> users(id) ON DELETE SET NULL` | |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | |

**Foreign Keys & Constraints:**
- `FK (organization_id, document_id) REFERENCES documents(organization_id, id) ON DELETE CASCADE`
- `FK (organization_id, user_id) REFERENCES organization_memberships(organization_id, user_id) ON DELETE CASCADE` (automatically revokes document ACLs if a user is removed from the organization!)
- `uq_document_permissions_doc_user (document_id, user_id)`

---

### 3.4 Document Chunks & Embeddings (`ingestion` & `retrieval` modules)

#### `document_chunks`
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK, DEFAULT gen_random_uuid()` | |
| `organization_id` | `UUID` | `NOT NULL` | |
| `document_id` | `UUID` | `NOT NULL` | |
| `chunk_index` | `INTEGER` | `NOT NULL, CHECK (chunk_index >= 0)` | 0-based order in document |
| `content` | `TEXT` | `NOT NULL` | Normalized chunk text |
| `token_count` | `INTEGER` | `NOT NULL, CHECK (token_count > 0)` | Token length used for budget control |
| `page_number` | `INTEGER` | `NULL` | Source page (1-based) for PDFs |
| `section_heading` | `TEXT` | `NULL` | Nearest Markdown/DOCX heading |
| `metadata` | `JSONB` | `NOT NULL, DEFAULT '{}'` | Extensible chunk attributes |
| `search_vector` | `TSVECTOR` | `GENERATED ALWAYS AS (to_tsvector('english', coalesce(section_heading, '') || ' ' || content)) STORED` | Auto-maintained FTS vector |
| `embedding` | `VECTOR(1536)` | `NOT NULL` | OpenAI `text-embedding-3-small` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | |

**Foreign Keys, Constraints & Indexes:**
- `FK (organization_id, document_id) REFERENCES documents(organization_id, id) ON DELETE CASCADE`
- `uq_chunks_doc_index (document_id, chunk_index)`
- `idx_chunks_org_doc (organization_id, document_id)`
- `idx_chunks_search_vector GIN (search_vector)`
- `idx_chunks_embedding_hnsw HNSW (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64)`

> **Note on HNSW + Pre-Filtering:** In `pgvector` >= 0.8.0 (with `hnsw.iterative_scan` if available) or with `ef_search` tuning, highly selective tenant/ACL filters can cause under-fetching if an HNSW index scan stops early. Retrieval queries should set `SET LOCAL hnsw.ef_search = 100` (and fall back or verify candidate counts when an organization has very few chunks). For organizations with `< 2,000` authorized chunks, PostgreSQL's planner can also use the `(organization_id, document_id)` B-tree filter with exact cosine scan cleanly.

---

### 3.5 Conversations, Messages & Citations (`qa` module)

#### `conversations`
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK, DEFAULT gen_random_uuid()` | |
| `organization_id` | `UUID` | `NOT NULL` | |
| `user_id` | `UUID` | `NOT NULL` | Conversation owner |
| `title` | `TEXT` | `NOT NULL` | Auto-generated from first question or user-edited |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | Updated on each new message |

**Foreign Keys & Constraints:**
- `FK (organization_id, user_id) REFERENCES organization_memberships(organization_id, user_id) ON DELETE CASCADE`
- `uq_conversations_org_id_id (organization_id, id)`
- `idx_conversations_org_user_updated (organization_id, user_id, updated_at DESC)`

#### `messages`
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK, DEFAULT gen_random_uuid()` | |
| `organization_id` | `UUID` | `NOT NULL` | |
| `conversation_id` | `UUID` | `NOT NULL` | |
| `role` | `TEXT` | `NOT NULL, CHECK (role IN ('user','assistant'))` | Turn speaker |
| `content` | `TEXT` | `NOT NULL` | Question or generated answer |
| `model_name` | `TEXT` | `NULL` | e.g. `gpt-4o-mini` (for assistant msgs) |
| `token_usage` | `JSONB` | `NULL` | `{"prompt_tokens": ..., "completion_tokens": ...}` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | |

**Foreign Keys & Indexes:**
- `FK (organization_id, conversation_id) REFERENCES conversations(organization_id, id) ON DELETE CASCADE`
- `uq_messages_org_id_id (organization_id, id)`
- `idx_messages_conv_created (conversation_id, created_at ASC)`

#### `message_citations`
| Column | Type | Constraints | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK, DEFAULT gen_random_uuid()` | |
| `organization_id` | `UUID` | `NOT NULL` | |
| `message_id` | `UUID` | `NOT NULL` | |
| `document_id` | `UUID` | `NULL, FK -> documents(id) ON DELETE SET NULL` | Nullable if source doc deleted later |
| `chunk_id` | `UUID` | `NULL, FK -> document_chunks(id) ON DELETE SET NULL` | Nullable if re-ingested/deleted |
| `citation_index` | `INTEGER` | `NOT NULL, CHECK (citation_index >= 1)` | Matches `[1]`, `[2]` in answer text |
| `document_title` | `TEXT` | `NOT NULL` | Snapshot at answer time |
| `page_number` | `INTEGER` | `NULL` | Snapshot at answer time |
| `excerpt` | `TEXT` | `NOT NULL` | Supporting snippet from chunk |
| `relevance_score` | `DOUBLE PRECISION` | `NOT NULL` | Fused RRF score |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT now()` | |

**Foreign Keys & Indexes:**
- `FK (organization_id, message_id) REFERENCES messages(organization_id, id) ON DELETE CASCADE`
- `idx_citations_message_id (message_id, citation_index ASC)`

> **Design Note on Citation Snapshots:** Storing `document_title`, `page_number`, and `excerpt` directly on `message_citations` with `ON DELETE SET NULL` for `document_id`/`chunk_id` prevents historical Q&A threads from breaking or losing attribution when a document is later updated or deleted.

---

## 4. Authorized Retrieval Query Pattern

Every hybrid search and Q&A retrieval executes the authorization predicate **inside** the SQL CTE before ranking:

```sql
WITH authorized_docs AS (
    SELECT d.id, d.title
    FROM documents d
    WHERE d.organization_id = :org_id
      AND d.status = 'ready'
      AND (
          :user_role IN ('owner', 'admin')
          OR d.visibility = 'org_wide'
          OR d.uploaded_by = :user_id
          OR EXISTS (
              SELECT 1
              FROM document_permissions dp
              WHERE dp.organization_id = d.organization_id
                AND dp.document_id = d.id
                AND dp.user_id = :user_id
          )
      )
),
vector_candidates AS (
    SELECT
        c.id AS chunk_id,
        ROW_NUMBER() OVER (ORDER BY c.embedding <=> :query_embedding ASC) AS v_rank
    FROM document_chunks c
    JOIN authorized_docs ad ON ad.id = c.document_id
    WHERE c.organization_id = :org_id
    ORDER BY c.embedding <=> :query_embedding ASC
    LIMIT 30
),
fts_candidates AS (
    SELECT
        c.id AS chunk_id,
        ROW_NUMBER() OVER (
            ORDER BY ts_rank_cd(c.search_vector, websearch_to_tsquery('english', :query_text)) DESC
        ) AS f_rank
    FROM document_chunks c
    JOIN authorized_docs ad ON ad.id = c.document_id
    WHERE c.organization_id = :org_id
      AND c.search_vector @@ websearch_to_tsquery('english', :query_text)
    ORDER BY ts_rank_cd(c.search_vector, websearch_to_tsquery('english', :query_text)) DESC
    LIMIT 30
),
fused AS (
    SELECT
        COALESCE(v.chunk_id, f.chunk_id) AS chunk_id,
        COALESCE(1.0 / (60 + v.v_rank), 0.0) + COALESCE(1.0 / (60 + f.f_rank), 0.0) AS rrf_score
    FROM vector_candidates v
    FULL OUTER JOIN fts_candidates f ON v.chunk_id = f.chunk_id
    ORDER BY rrf_score DESC
    LIMIT :top_k
)
SELECT
    c.id AS chunk_id,
    c.document_id,
    ad.title AS document_title,
    c.content,
    c.page_number,
    c.section_heading,
    fused.rrf_score
FROM fused
JOIN document_chunks c ON c.id = fused.chunk_id
JOIN authorized_docs ad ON ad.id = c.document_id
ORDER BY fused.rrf_score DESC;
```

This guarantees that unauthorized documents never influence rankings, never enter the prompt window, and never surface in citations.
