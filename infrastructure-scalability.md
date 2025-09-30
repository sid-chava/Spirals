# Infrastructure & Scalability Plan

## Environments
- **Dev**: Docker Compose or local services (FastAPI, Neon shadow DB, Redis). Feature flags default on for logs.
- **Staging**: Railway services + Neon branch, mirrors production settings. Protected for QA.
- **Prod**: Railway for API/workers, Cloudflare Pages for frontend, Cloudflare Workers (optional future) for hotspots/caching.

## Railway Services
1. `api` — FastAPI app. Start with 1 vCPU/1GB, autoscale up to 4 replicas.
2. `orchestrator-worker` — runs background jobs. Vertical scale for CPU; horizontal by replica count.
3. `task-queue` — Redis (Railway or Upstash). Configure persistence + TLS.
4. (Future) `hotspot-worker` — optional service until Cloudflare Worker migration.

### Scaling Strategy
- Enable horizontal autoscaling based on CPU ≥ 65% or request latency > threshold.
- Keep orchestrator workers stateless; rely on Redis for queue.
- Monitor cost of LLM calls (OpenAI/Claude) separately.

## Database (Neon)
- Primary branch for prod, shadow branch for testing.
- Connection pooling via PgBouncer (Neon built-in). Configure SQLAlchemy `pool_size=5`, `max_overflow=10` per replica.
- Create read replica once history/analytics load increases.
- Backups: Neon point-in-time restore + periodic dumps to S3/R2.

## Caching & Edge
- Hotspot suggestions and session trees cached in Cloudflare Workers KV/R2 (future).
- CDN caching for hero images and static assets via Cloudflare.

## Observability
- **Logging**: Structured JSON logs, shipped to Logtail/Loki. Include request ids and task ids.
- **Metrics**: OpenTelemetry exporter + Prometheus endpoint (or Railway metrics). Track:
  - Request latency (p95/p99)
  - Queue depth, job duration
  - DB query timings, connection usage
  - LLM call counts and errors
- **Tracing**: Instrument orchestrator pipeline to correlate API request → job → provider calls.
- **Alerts**: set thresholds for queue backlog, error rate, Neon connection saturation.

## Security
- Store secrets in Railway/Cloudflare environment vars. No .env committed.
- JWT signing keys rotated via BetterAuth.
- HMAC signing between Workers and API for internal endpoints.
- Regular dependency scanning via GitHub Dependabot.

## Deployment Workflow
1. Push to main triggers CI:
   - Backend: lint (ruff), format (black --check), tests (pytest).
   - Frontend: lint (eslint), tests (npm test), build (next build, `next-on-pages build`).
2. On success, deploy to staging (Railway deploy + Cloudflare preview).
3. Promote to prod via manual approval.
4. Run Alembic migrations automatically during deployment (via entrypoint script).

## Cost & Capacity Planning
- Estimate orchestrator cost per node. Keep usage dashboards to cap daily spend.
- For 200k users, assume 1-2M orchestrator calls/month → ensure provider limits raised.
- Track Neon storage growth; archive old sessions if necessary.

## Disaster Recovery
- Neon PITR + weekly offsite backups.
- Railway service redeploy script + infrastructure as code (Railway templates, Wrangler config).
- Run chaos drills: simulate Neon outage by failing over to read replica / degrade gracefully.

## Future Enhancements
- Introduce feature flag service (e.g., Flagsmith) to gate Claude rollout.
- Add rate limiting at API gateway (FastAPI middleware + Redis tokens).
- Explore Cloudflare Queues for orchestrator job ingestion as scale grows.
