# Knowbase — REST API Design

**Base URL:** `/api/v1`  
**Transport:** HTTPS + JSON (`multipart/form-data` for document upload)  
**Authentication:** `Authorization: Bearer <access_token>` (JWT)  
**Multi-Tenancy Scoping:** Explicit `{org_id}` path parameter on all organization-scoped routes

---

## 1. Conventions & Cross-Cutting Rules

### 1.1 Pagination & Filtering
List endpoints use offset/limit pagination (`limit` default `20`, max `100`; `offset` default `0`) and return a uniform envelope:

```json
{
  "items": [],
  "total": 42,
  "limit": 20,
  "offset": 0
}
```

### 1.2 Error Response Convention
All 4xx and 5xx errors return a consistent JSON structure with a machine-readable `code`, human-readable `message`, optional field-level `details`, and correlation `request_id`:

```json
{
  "error": {
    "code": "DOCUMENT_ACCESS_DENIED",
    "message": "You do not have permission to access this document.",
    "details": {},
    "request_id": "req_9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d"
  }
}
```

#### Standard Error Codes
| HTTP Status | `error.code` | Description |
| :--- | :--- | :--- |
| `400` | `VALIDATION_ERROR` | Malformed request, invalid file type, or field constraint failure |
| `401` | `UNAUTHORIZED` | Missing, expired, or invalid Bearer access token or refresh token |
| `403` | `FORBIDDEN` / `DOCUMENT_ACCESS_DENIED` | Authenticated user lacks org membership, role, or document ACL |
| `404` | `RESOURCE_NOT_FOUND` | Entity does not exist within the scoped organization |
| `409` | `CONFLICT` | Duplicate email/slug, existing membership, or invalid state transition (e.g., last owner removal) |
| `413` | `FILE_TOO_LARGE` | Uploaded file exceeds 25 MB limit |
| `422` | `UNPROCESSABLE_ENTITY` | FastAPI/Pydantic schema validation error (normalized via custom exception handler) |
| `429` | `RATE_LIMITED` | Upstream or API rate limit reached |
| `502` | `AI_PROVIDER_ERROR` | OpenAI upstream failure during synchronous search or Q&A |

> **Anti-Enumeration Rule:** Requests to `/api/v1/orgs/{org_id}/...` where the user is not a member of `{org_id}` return `403 FORBIDDEN` (or `404` if concealing tenant existence; `403` is standard for authenticated workspace SaaS, and all nested resource lookups filter by `organization_id` so cross-tenant IDs return `404 RESOURCE_NOT_FOUND`).

---

## 2. Authorization Matrix

| Capability | `owner` | `admin` | `member` | `viewer` |
| :--- | :---: | :---: | :---: | :---: |
| View org & members | Yes | Yes | Yes | Yes |
| Update org metadata | Yes | Yes | No | No |
| Delete organization | Yes | No | No | No |
| Add/remove `member` / `viewer` / `admin` | Yes | Yes | No | No |
| Promote/demote/remove `owner` | Yes | No | No | No |
| Upload documents | Yes | Yes | Yes | No |
| Read `org_wide` documents | Yes | Yes | Yes | Yes |
| Read `restricted` documents | Yes (all) | Yes (all) | Uploader or ACL | ACL only |
| Update/delete/manage ACLs on a document | Yes (all) | Yes (all) | Uploader or `manage` ACL | No |
| Hybrid search & Q&A (own conversations) | Yes | Yes | Yes | Yes |

---

## 3. Endpoints

### 3.1 System Health

#### `GET /api/v1/health`
- **Auth:** Public
- **Response (`200 OK`):**
```json
{
  "status": "ok",
  "checks": {
    "database": "ok",
    "redis": "ok"
  }
}
```

---

### 3.2 Authentication (`/api/v1/auth`)

#### `POST /api/v1/auth/register`
- **Auth:** Public
- **Request:**
```json
{
  "email": "ada@acme.com",
  "password": "StrongPassword123!",
  "full_name": "Ada Lovelace"
}
```
- **Response (`201 Created`):**
```json
{
  "user": {
    "id": "11111111-1111-4111-8111-111111111111",
    "email": "ada@acme.com",
    "full_name": "Ada Lovelace",
    "is_active": true,
    "created_at": "2026-12-18T10:00:00Z"
  },
  "access_token": "eyJhbGciOi...",
  "refresh_token": "rt_8f92a...",
  "token_type": "bearer",
  "expires_in": 900
}
```

#### `POST /api/v1/auth/login`
- **Auth:** Public
- **Request:**
```json
{
  "email": "ada@acme.com",
  "password": "StrongPassword123!"
}
```
- **Response (`200 OK`):** Same token + user payload as `/register`.

#### `POST /api/v1/auth/refresh`
- **Auth:** Public (valid refresh token required; rotates old refresh token)
- **Request:**
```json
{
  "refresh_token": "rt_8f92a..."
}
```
- **Response (`200 OK`):**
```json
{
  "access_token": "eyJhbGciOi...",
  "refresh_token": "rt_3c44b...",
  "token_type": "bearer",
  "expires_in": 900
}
```

#### `POST /api/v1/auth/logout`
- **Auth:** Bearer JWT
- **Request:**
```json
{
  "refresh_token": "rt_3c44b..."
}
```
- **Response (`204 No Content`)**

#### `GET /api/v1/auth/me`
- **Auth:** Bearer JWT
- **Response (`200 OK`):** Returns current user profile.

---

### 3.3 Organizations & Memberships (`/api/v1/orgs`)

#### `POST /api/v1/orgs`
- **Auth:** Bearer JWT (any active user)
- **Request:**
```json
{
  "name": "Acme Corp",
  "slug": "acme-corp"
}
```
- **Response (`201 Created`):**
```json
{
  "id": "22222222-2222-4222-8222-222222222222",
  "name": "Acme Corp",
  "slug": "acme-corp",
  "role": "owner",
  "created_at": "2026-12-18T10:05:00Z"
}
```

#### `GET /api/v1/orgs`
- **Auth:** Bearer JWT
- **Response (`200 OK`):** Lists organizations where the authenticated user holds an active membership, including their `role` in each.

#### `GET /api/v1/orgs/{org_id}`
- **Auth & AuthZ:** Active membership in `{org_id}`

#### `PATCH /api/v1/orgs/{org_id}`
- **Auth & AuthZ:** `owner` or `admin` in `{org_id}`
- **Request:** `{"name": "Acme Enterprise", "slug": "acme-enterprise"}`

#### `DELETE /api/v1/orgs/{org_id}`
- **Auth & AuthZ:** `owner` in `{org_id}`
- **Response (`204 No Content`)**

#### `GET /api/v1/orgs/{org_id}/members`
- **Auth & AuthZ:** Any active member in `{org_id}`
- **Response (`200 OK`):** Paginated list of members (`user_id`, `email`, `full_name`, `role`, `created_at`).

#### `POST /api/v1/orgs/{org_id}/members`
- **Auth & AuthZ:** `owner` or `admin` (`owner` required if `role == "owner"`)
- **Request:**
```json
{
  "email": "grace@acme.com",
  "role": "member"
}
```
- **Response (`201 Created`):** Membership record. Returns `404` if user email is not registered, `409` if already a member.

#### `PATCH /api/v1/orgs/{org_id}/members/{user_id}`
- **Auth & AuthZ:** `owner` or `admin` (`owner` required to modify an `owner` or set `role = "owner"`; rejects demoting last `owner` with `409`)
- **Request:** `{"role": "admin"}`

#### `DELETE /api/v1/orgs/{org_id}/members/{user_id}`
- **Auth & AuthZ:** `owner` or `admin` (or self-removal), subject to last-`owner` protection and `admin` not removing `owner`.
- **Response (`204 No Content`)**

---

### 3.4 Documents & Document Permissions (`/api/v1/orgs/{org_id}/documents`)

#### `POST /api/v1/orgs/{org_id}/documents`
- **Auth & AuthZ:** `owner`, `admin`, or `member` in `{org_id}`
- **Content-Type:** `multipart/form-data`
  - `file`: Binary file (`.pdf`, `.docx`, `.txt`, `.md`, max 25 MB)
  - `title` (optional string, defaults to filename)
  - `visibility` (`org_wide` | `restricted`, defaults to `org_wide`)
- **Response (`202 Accepted`):**
```json
{
  "id": "33333333-3333-4333-8333-333333333333",
  "organization_id": "22222222-2222-4222-8222-222222222222",
  "title": "Security Incident Runbook",
  "filename": "incident-runbook.pdf",
  "content_type": "application/pdf",
  "file_size_bytes": 482910,
  "visibility": "restricted",
  "status": "pending",
  "chunk_count": 0,
  "uploaded_by": "11111111-1111-4111-8111-111111111111",
  "created_at": "2026-12-18T10:10:00Z",
  "processed_at": null
}
```

#### `GET /api/v1/orgs/{org_id}/documents`
- **Auth & AuthZ:** Any active member. Server **filters** results to documents the caller is authorized to read.
- **Query Params:** `status`, `visibility`, `q` (title/filename substring), `limit`, `offset`
- **Response (`200 OK`):** Paginated list of authorized document summaries.

#### `GET /api/v1/orgs/{org_id}/documents/{document_id}`
- **Auth & AuthZ:** Read access to `{document_id}` (`owner`/`admin`, `org_wide`, `uploaded_by`, or `document_permissions` entry).

#### `GET /api/v1/orgs/{org_id}/documents/{document_id}/download`
- **Auth & AuthZ:** Read access to `{document_id}`.
- **Response (`200 OK`):** Binary file stream with `Content-Type` and `Content-Disposition: attachment`.

#### `PATCH /api/v1/orgs/{org_id}/documents/{document_id}`
- **Auth & AuthZ:** Manage access (`owner`/`admin`, `uploaded_by` if still `member`+, or `document_permissions.access_level == 'manage'`).
- **Request:**
```json
{
  "title": "Security Incident Runbook v2",
  "visibility": "org_wide"
}
```

#### `POST /api/v1/orgs/{org_id}/documents/{document_id}/reingest`
- **Auth & AuthZ:** Manage access. Increments `ingestion_version`, resets status to `pending`, and enqueues Celery job.
- **Response (`202 Accepted`):** Updated document payload.

#### `DELETE /api/v1/orgs/{org_id}/documents/{document_id}`
- **Auth & AuthZ:** Manage access. Deletes DB record (cascading chunks & ACLs) and deletes raw file from storage.
- **Response (`204 No Content`)**

#### `GET /api/v1/orgs/{org_id}/documents/{document_id}/permissions`
- **Auth & AuthZ:** Manage access to `{document_id}`.
- **Response (`200 OK`):** List of explicit `document_permissions` entries (`user_id`, `email`, `full_name`, `access_level`, `granted_by`, `created_at`).

#### `PUT /api/v1/orgs/{org_id}/documents/{document_id}/permissions/{user_id}`
- **Auth & AuthZ:** Manage access to `{document_id}`. Target `{user_id}` must be an active member of `{org_id}` (returns `404`/`400` otherwise).
- **Request:**
```json
{
  "access_level": "read"
}
```
- **Response (`200 OK`):** Upserted permission record.

#### `DELETE /api/v1/orgs/{org_id}/documents/{document_id}/permissions/{user_id}`
- **Auth & AuthZ:** Manage access to `{document_id}`.
- **Response (`204 No Content`)**

---

### 3.5 Hybrid Search (`/api/v1/orgs/{org_id}/search`)

#### `POST /api/v1/orgs/{org_id}/search`
- **Auth & AuthZ:** Any active member in `{org_id}`. Retrieval query strictly enforces document-level permissions in SQL.
- **Request:**
```json
{
  "query": "What is our SLA for Sev-1 incidents?",
  "top_k": 5
}
```
- **Response (`200 OK`):**
```json
{
  "query": "What is our SLA for Sev-1 incidents?",
  "results": [
    {
      "chunk_id": "44444444-4444-4444-8444-444444444444",
      "document_id": "33333333-3333-4333-8333-333333333333",
      "document_title": "Security Incident Runbook",
      "page_number": 4,
      "section_heading": "Severity Levels & SLAs",
      "excerpt": "Sev-1 security incidents require executive notification within 15 minutes...",
      "relevance_score": 0.0325
    }
  ]
}
```

---

### 3.6 Conversations & Grounded Q&A (`/api/v1/orgs/{org_id}/conversations`)

#### `POST /api/v1/orgs/{org_id}/conversations`
- **Auth & AuthZ:** Any active member in `{org_id}`. Creates a conversation owned by `(org_id, current_user.id)`.
- **Request:** `{"title": "Incident Response Questions"}` (optional)
- **Response (`201 Created`):** Conversation summary object.

#### `GET /api/v1/orgs/{org_id}/conversations`
- **Auth & AuthZ:** Any active member. Returns **only** conversations owned by `(org_id, current_user.id)`.

#### `GET /api/v1/orgs/{org_id}/conversations/{conversation_id}`
- **Auth & AuthZ:** Must belong to `(org_id, current_user.id)` (returns `404` otherwise).
- **Response (`200 OK`):** Conversation metadata plus ordered `messages` with nested `citations`.

#### `PATCH /api/v1/orgs/{org_id}/conversations/{conversation_id}`
- **Auth & AuthZ:** Conversation owner in `{org_id}`.
- **Request:** `{"title": "Updated Title"}`

#### `DELETE /api/v1/orgs/{org_id}/conversations/{conversation_id}`
- **Auth & AuthZ:** Conversation owner in `{org_id}`.
- **Response (`204 No Content`)**

#### `POST /api/v1/orgs/{org_id}/conversations/{conversation_id}/messages`
- **Auth & AuthZ:** Conversation owner in `{org_id}`. Retrieval runs with `(org_id, current_user.id, current_membership.role)` ACL filter.
- **Request:**
```json
{
  "content": "How quickly must we escalate a Sev-1 incident?"
}
```
- **Response (`201 Created`):**
```json
{
  "user_message": {
    "id": "55555555-5555-4555-8555-555555555555",
    "role": "user",
    "content": "How quickly must we escalate a Sev-1 incident?",
    "created_at": "2026-12-18T10:15:00Z"
  },
  "assistant_message": {
    "id": "66666666-6666-4666-8666-666666666666",
    "role": "assistant",
    "content": "Sev-1 security incidents must be escalated with executive notification within 15 minutes [1].",
    "model_name": "gpt-4o-mini",
    "citations": [
      {
        "citation_index": 1,
        "document_id": "33333333-3333-4333-8333-333333333333",
        "chunk_id": "44444444-4444-4444-8444-444444444444",
        "document_title": "Security Incident Runbook",
        "page_number": 4,
        "excerpt": "Sev-1 security incidents require executive notification within 15 minutes...",
        "relevance_score": 0.0325
      }
    ],
    "created_at": "2026-12-18T10:15:02Z"
  }
}
```
