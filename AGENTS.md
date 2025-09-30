# Repository Guidelines

## Project Structure & Module Organization
- Root specs (`architecture.md`, `backend.md`, `frontend.md`, `orchestrator.md`, `hotspots-workers.md`, `data-model.md`, `infrastructure-scalability.md`, `roadmap.md`) remain the source of truth; update the matching document when scope moves and keep cross-links consistent.
- Code should mirror the layouts described in those specs: FastAPI modules under `backend/` with routers, services, and db packages; Next.js App Router code in `src/`; shared contracts in `schemas/` and prompt files.

## Build, Test, and Development Commands
- Backend: `uvicorn backend.app:app --reload` for local API work, `ruff check backend` + `black --check backend` before pushing, `pytest` or `pytest tests/orchestrator` for regression suites, and `alembic upgrade head` after schema changes.
- Frontend: `npm install`, `npm run dev`, `npm run lint`, `npm run test`, and `npx @cloudflare/next-on-pages build` for the Cloudflare packaging pass.

## Coding Style & Naming Conventions
- Python follows PEP 8: 4-space indents, `snake_case` functions, `PascalCase` models; Ruff and Black guardrails must pass before review.
- TypeScript/React sticks to 2-space indents, `PascalCase` components, `camelCase` hooks/utilities, and Tailwind utility classes; generate shared API types from OpenAPI or zod schemas.
- Prompt or schema assets should expose typed exports (`TypedDict`, `zod`) so orchestrator, backend, and frontend keep contracts aligned.

## Testing Guidelines
- Backend tests live in `backend/tests/` and `tests/orchestrator/`; lean on fixtures for Neon, Redis, and mocked provider responses and target high coverage for session/node flows.
- Frontend unit specs sit beside components or in `src/__tests__/`, while Playwright suites document full RabbitHole flows (`session-tree.spec.ts`). Use feature-oriented filenames.
- Refresh recorded LLM payloads and hotspot fixtures whenever prompts or schemas shift so CI stays deterministic.

## Commit & Pull Request Guidelines
- Write concise imperative commits with optional scope prefixes (`docs:`, `backend:`, `frontend:`); bundle related spec edits together for clarity.
- PRs must summarize scope, list affected specs/modules, confirm backend/frontend lint + test runs, and attach screenshots or curl traces when API or UI output changes.
- Request review from the owning pod (backend, frontend, orchestrator, infra) to keep decisions distributed.

## Security & Configuration Tips
- Keep secrets in platform env vars (Railway, Neon, Cloudflare); never commit `.env` values.
- Document new environment variables, feature flags, or migrations inside the relevant spec and link that section in your PR.
- Monitor queue depth, LLM quotas, and telemetry after orchestrator changes; call out risks or required dashboards in review.
