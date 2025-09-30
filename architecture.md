# Architecture Overview

## Product Pillars
- **RabbitHole sessions** drive the experience. Users grow question → answer trees, surface hotspots, and branch at any node.
- **Fast follow-ups** keep the flow. Every orchestrator call returns hero imagery, narrative, sources, hotspots, and suggested queries.
- **Knowledge awareness** persists across sessions. Classified concepts feed the knowledge graph and future recommendations.

## System Diagram (Conceptual)
```
Next.js (Cloudflare Pages) ──▶ FastAPI Gateway (Railway)
   │                               │
   │ GraphQL/REST Fetch            │ Async task queue
   ▼                               ▼
BetterAuth edge auth         Orchestrator Workers (Claude/OpenAI)
   │                               │
Hotspot Worker (future) ───────────┘
   │
   ▼
Neon Postgres (sessions, nodes, hotspots, graph)
```

## Major Components
1. **Frontend Web App (Next.js 15)**
   - Session canvas UI, tree visualizer, dual search bars, hotspot interactions.
   - BetterAuth client for login/signup and JWT handling.
   - React Query for data, Zustand/Context for transient session state.
2. **Backend API (FastAPI)**
   - REST endpoints for sessions, nodes, hotspots, history, knowledge graph.
   - Async SQLAlchemy models targeting Neon.
   - Token validation middleware for BetterAuth JWTs.
   - Task queue interface for orchestrator + hotspot jobs.
3. **Orchestrator Service**
   - Reuses `backend/orchestrator/gpt5_orchestrator.py` logic, abstracted into provider-agnostic core.
   - Supports OpenAI fast mode and new Claude provider with shared tool definitions.
   - Emits hero image, overview, sources, suggestions, concept classifications.
4. **Hotspot Pipeline**
   - Post-processing service that parses orchestrator output for spans.
   - Generates cached follow-up suggestions.
   - Designed to migrate into Cloudflare Workers (edge latency) later.
5. **Data Platform (Neon)**
   - Normalized schema for sessions, nodes, edges, hotspots, suggestions, annotations, users.
   - Knowledge graph queries built directly over these tables.
6. **Infrastructure Glue**
   - Railway hosts API + orchestrator workers with horizontal scaling.
   - Redis/Upstash (or Railway Redis) handles task queue.
   - Cloudflare Workers/KV for future hotspot microservice & caching.
   - Observability via Sentry + OpenTelemetry exports.

## Key Design Tenets
- **API owns persistence**: No direct database access from the client; all reads/writes flow through FastAPI.
- **Provider agnostic orchestration**: Switch between OpenAI and Claude without changing callers.
- **Tree-first data**: Parent/child/sibling pointers stored with each node for efficient traversal.
- **Edge-ready**: Hotspot/suggestion APIs expose stateless interfaces so Workers can call them later.
- **Scalable-by-default**: Connection pooling, task queue fan-out, and cache layers planned for 100k+ users.
