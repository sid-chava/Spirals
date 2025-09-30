# Hotspots & Cloudflare Workers Plan

## Hotspot Extraction (MVP)
- Triggered immediately after an orchestrator result is stored.
- Service lives in backend `services/hotspot_service.py` and performs:
  1. Use spans returned by orchestrator (if provided) to seed hotspots.
  2. Fallback: run lightweight NLP (e.g., spaCy noun phrase extraction) constrained to max N hotspots per node.
  3. Persist entries to `session_hotspots` table with offsets, labels, confidence.
  4. Queue suggestion generation job (synchronous in MVP, asynchronous via Worker later).

## Suggestion Generation (MVP)
- `HotspotSuggestionService.generate(hotspot_id, context)` composes prompt with:
  - Parent node question + answer rich text
  - Hotspot snippet, offsets, concept label
  - Ancestor path summary (to give previous context)
- Calls orchestrator provider in "suggestion" mode (fast Claude Haiku / GPT-4o mini).
- Stores result JSON in `hotspot_suggestions` table.
- Returns suggestions to caller; API caches response for future hovers.

## Worker-Friendly Interfaces
- `POST /internal/hotspots/{hotspot_id}/generate` accepts signed requests (HMAC).
- `GET /api/v2/sessions/{sid}/nodes/{nid}/hotspots` returns hotspots + cached suggestions without extra compute.
- All suggestion generation logic resides in a class with no FastAPI dependencies so it can be ported.

## Cloudflare Worker Migration (Future)
- Implement Worker script:
  - Listens to `hotspot.generate` queue (Durable Object or queue binding) or HTTP invocation.
  - Calls Anthropic Claude Haiku (edge runtime) with same prompt template.
  - Writes suggestions to Workers KV keyed by `(hotspot_id)`.
  - Optional: pushes update to backend via signed webhook to persist in Neon.
- Hotspot API flow once Worker exists:
  1. User clicks hotspot → frontend hits Worker endpoint.
  2. Worker returns cached suggestions immediately if available.
  3. Worker asynchronously refreshes suggestions if stale and notifies backend to update DB.

## Edge Caching
- Session tree responses (`GET /sessions/{id}`) can be cached in Workers KV/R2 after initial compute. Hotspot overlay fetches can piggyback off same cache to avoid repeated DB hits.
- Add cache busting triggers in backend after node/hotspot writes (publish message → Worker invalidates cache key).

## Auth Integration
- Workers validate BetterAuth tokens via backend `/auth/introspect` endpoint or embedded public key.
- For internal jobs, use `Cf-Access-Client-Id/Secret` or HMAC-signed payloads to prevent unauthorized generation.

## Observability
- Log suggestion latency and provider usage to Cloudflare Logging.
- Instrument backend to track Worker vs direct generation share.

## Rollout Strategy
1. Build MVP suggestion service in backend, ensuring API contracts and caching semantics are final.
2. Abstract generation into `HotspotSuggestionService` with dependency injection for provider.
3. When ready, deploy Worker that implements same interface and progressively route requests (feature flag) to edge.
