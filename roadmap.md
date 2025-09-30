# Roadmap & Milestones

## Phase 0 — Foundation (Week 0-1)
- [ ] Set up new backend repo structure, install dependencies, configure settings.
- [ ] Configure Neon project + base schema via Alembic (empty tables).
- [ ] Integrate BetterAuth skeleton in Next.js (login/logout working, token fetch).
- [ ] Establish CI pipelines (backend + frontend) and deployment templates (Railway, Cloudflare).

## Phase 1 — Core Sessions (Week 2-4)
- [ ] Implement session + node SQLAlchemy models and CRUD services.
- [ ] Port orchestrator core (OpenAI provider only) and enqueue + worker processing.
- [ ] Build new REST endpoints for sessions/nodes/history (without hotspots yet).
- [ ] Frontend session page with basic tree list and node rendering.
- [ ] History view powered by new `/history` endpoint.

## Phase 2 — Hotspots & Tree UX (Week 5-7)
- [ ] Implement hotspot extraction service and persistence.
- [ ] Build suggestion generator inside backend.
- [ ] Frontend hotspot overlay component, tooltip UX, suggestion popover.
- [ ] Add highlight-to-question flow and update session tree UI (ReactFlow or custom).
- [ ] Rebuild knowledge graph endpoint atop Neon data + frontend visualization.

## Phase 3 — Claude + Edge Prep (Week 8-9)
- [ ] Add Claude provider to orchestrator; feature flag to toggle per request.
- [ ] Refine classification pipeline + concept metadata for knowledge graph.
- [ ] Extract hotspot suggestion interface for future Worker use; expose signed internal endpoints.
- [ ] Add caching interface for session tree responses (no-op implementation initially).

## Phase 4 — Performance & Scale (Week 10+)
- [ ] Enable autoscaling on Railway services, add telemetry dashboards.
- [ ] Optimize DB queries, add read replicas/read caching if needed.
- [ ] Cloudflare Worker prototype for hotspot suggestions (optional pilot).
- [ ] Prepare Turbopuffer integration plan (recommendations API + tables).

## Backlog / Open Questions
- How to handle collaborative session editing? (Durable Objects? Later.)
- Rules for session visibility/sharing (public/unlisted?).
- Migration of legacy Supabase data—needed or do we start clean?
- Long-term storage costs: do we archive old nodes or collapse sessions?

Update this roadmap after each milestone to reflect scope changes and dependencies.
