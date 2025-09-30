# Rabbithole Rebuild Specs

This directory captures the detailed implementation plan for rebuilding LoreSpirals around RabbitHole sessions. Each document drills into a specific area so engineering, product, and infra can work in parallel.

## Document Index
- `architecture.md` — end-to-end experience goals and system overview
- `data-model.md` — Neon schema, relationships, and migration guidance
- `backend.md` — FastAPI service design, modules, and APIs
- `orchestrator.md` — GPT/Claude orchestration, prompts, and hotspot pipeline
- `frontend.md` — Next.js experience, session tree UI, and auth flows
- `hotspots-workers.md` — Hotspot extraction, suggestion generator, and Cloudflare Worker hooks
- `infrastructure-scalability.md` — Environment, deployment, observability, and scaling strategy
- `roadmap.md` — Delivery phases, milestones, and open questions

Use these specs as living documents while we bootstrap the new stack.
# Spirals
