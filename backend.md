# Backend Specification (FastAPI)

## Goals
- Replace Supabase-centric logic with first-class FastAPI service using Neon Postgres.
- Preserve working orchestration routines (`backend/orchestrator/gpt5_orchestrator.py`) and knowledge graph computation from `backend/main.py`.
- Provide clean REST APIs for sessions, nodes, hotspots, history, and analytics.
- Keep async task handling (from `_process_explore_task`) for long-running orchestrator jobs.

## Project Layout
```
backend/
  app.py (FastAPI instance)
  api/
    __init__.py
    deps.py (auth, db sessions)
    routers/
      sessions.py
      nodes.py
      hotspots.py
      history.py
      knowledge_graph.py
      auth.py (BetterAuth introspection)
  orchestrator/
    core.py (provider-agnostic orchestrator)
    providers/
      openai.py
      claude.py
  services/
    session_service.py
    node_service.py
    hotspot_service.py
    knowledge_graph_service.py
    task_queue.py (reuse existing)
    session_store.py (reuse, update for Neon)
  db/
    base.py (SQLAlchemy engine/session)
    models.py (SQLAlchemy models mirroring data-model spec)
    migrations/ (Alembic)
  schemas/
    sessions.py
    nodes.py
    hotspots.py
    knowledge_graph.py (reuse `models/graph.py`)
    responses.py (reuse `models/response.py`)
  workers/
    orchestrator_worker.py (async worker process)
    hotspot_worker.py (future/optional)
```

## Key Reuse Points
- `backend/orchestrator/gpt5_orchestrator.py` → split into `orchestrator/core.py` (logic) and provider wrappers. Keep functions `explore`, `classify_exploration`, and existing prompt templates.
- `backend/models/response.py` → move into `schemas/responses.py` with minimal changes.
- `backend/models/graph.py` → use directly for response models in `knowledge_graph.py` router.
- `_process_explore_task` logic from `backend/main.py:188` → refactor into `services/node_service.create_node_with_orchestration` using new DB writes.
- Knowledge graph endpoints (`backend/main.py:703`) → port into `api/routers/knowledge_graph.py`, swapping Supabase client for SQLAlchemy queries/views.
- Task queue infrastructure `services/task_queue.py`, `services/session_store.py` → adapt to new DB but keep interface for orchestrator events.

## Request Lifecycle
1. Client POST `/api/v2/sessions/{id}/nodes` with `question_text`, optional `parent_node_id`, `origin_hotspot_id`.
2. Route validates JWT via dependency in `api/deps.py` (BetterAuth signature check).
3. `NodeService.create_node_with_orchestration` inserts placeholder node row (status `pending`), enqueues job in Redis via `task_queue.enqueue` (reuse existing pattern).
4. Worker pulls job, calls `orchestrator.core.run(query, context, provider)` (OpenAI or Claude), stores hero image, answer, sources, classification, suggestions.
5. Worker triggers `hotspot_service.extract(node_id)` to populate hotspots and queue suggestion generation.
6. API publishes task status through `session_store` (existing SSE/WebSocket logic can be reused/updated).
7. Client polls/receives update, fetches tree via `GET /api/v2/sessions/{id}`.

## API Contracts
### Sessions Router
- `POST /api/v2/sessions`
  - Body: `{ title?, initial_question?, provider? }`
  - Behavior: create session, optionally enqueue first node if initial question present.
- `GET /api/v2/sessions/{session_id}`
  - Returns: `{ session, nodes: [...], edges: [...], hotspots: [...], suggestions: [...] }`
  - Implementation: recursive CTE to fetch nodes ordered by `created_at`, join hotspots/suggestions.
- `PATCH /api/v2/sessions/{session_id}`
  - Update title/visibility.

### Nodes Router
- `POST /api/v2/sessions/{session_id}/nodes`
  - Body: `CreateNodeRequest` (question_text, parent_node_id?, origin_hotspot_id?, provider_override?)
  - Returns 202 with `task_id`, `node_id` (placeholder).
  - Reuses logic from `_process_explore_task` for job processing.
- `GET /api/v2/sessions/{session_id}/nodes/{node_id}`
  - Returns single node record + hotspots, suggestions.
- `POST /api/v2/sessions/{session_id}/nodes/{node_id}/retry`
  - Re-run orchestrator using same context.

### Hotspots Router
- `GET /api/v2/sessions/{session_id}/nodes/{node_id}/hotspots`
  - Returns existing hotspots + suggestions.
- `POST /api/v2/sessions/{session_id}/nodes/{node_id}/hotspots/{hotspot_id}/suggest`
  - Forces regeneration (calls hotspot service). Designed so Cloudflare Worker can call too.

### History Router
- `GET /api/v2/history`
  - Query params: pagination.
  - Returns list of sessions with counts (replaces Supabase query in `useHistory`).

### Knowledge Graph Router
- `GET /api/v2/knowledge-graph`
  - Query params: `limit`, `min_frequency`, `user_only`.
  - Implementation: reuse `GraphResponse` creation logic from `backend/main.py:724` but query Neon.

## Auth & Security
- Replace `decode_jwt_token` in `backend/middleware/auth.py` with new implementation verifying BetterAuth-signed JWT using shared secret or JWKS.
- Provide dependency `get_current_user_optional/required` similar to existing ones.
- Remove Supabase `create_client` usage entirely.

## Task Queue
- Retain `TaskQueue` interface; back by Redis list/stream. Each job payload includes `session_id`, `node_id`, `question_text`, `context`. Ensure idempotency by checking node status before processing.

## Testing
- Port `backend/test_backend_integrations.py` to new schema; mock Neon via test DB.
- Add new tests for session creation, node orchestration, hotspot extraction, knowledge graph query.
- Provide fixtures for OpenAI/Claude responses (use recorded payloads from current orchestrator tests).

## Migration Notes
- Remove Supabase-specific scripts (`AUTH_LINKING_README`, `link_auth_accounts.py`) in new service.
- Keep `supabase_schema.sql` only as historical reference; not part of new backend.
