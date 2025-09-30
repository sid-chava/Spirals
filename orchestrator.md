# Orchestrator Specification

## Objectives
- Preserve proven fast-mode orchestration from `backend/orchestrator/gpt5_orchestrator.py` while adding Claude support.
- Standardize outputs for session nodes: overview, hero image, sources, suggestions, concept spans, evidence labels.
- Provide interfaces for hotspot extraction and classification post-processing.

## Module Layout
```
orchestrator/
  core.py            # shared orchestration pipeline
  schema.py          # dataclasses/TypedDicts for inputs/outputs
  prompts.py         # system/user prompt templates (fast mode, hotspot, classification)
  providers/
    base.py          # abstract provider with tool definitions
    openai.py        # wraps AsyncOpenAI client
    claude.py        # wraps Claude Messages API
  tools/
    exa_search.py    # reuse existing tool wrappers
    perplexity_search.py
    user_saves.py    # optional until re-enabled
    hero_image.py    # image generation (existing logic)
  pipelines/
    fast_mode.py     # orchestrator.explore() implementation
    classify.py      # concept classification helper
```

## Core Pipeline (reused + refactored)
1. **Plan** — Keep `plan_fast_mode` logic to decide searches. Lives in `pipelines/fast_mode.plan(query, context)`.
2. **Tool Calls** — Reuse tool definitions array from `gpt5_orchestrator.py:41`; provider must translate to its API format.
3. **LLM Execution**
   - `Provider.generate(messages, tools, tool_results, max_tokens, temperature)` returns `ProviderResponse` with usage and final content.
   - OpenAI provider uses Chat Completions; Claude provider uses Messages w/ tool calling.
4. **Post-processing**
   - Parse numbered citations, hero image metadata, suggestions (already in current code). Extract into `OrchestratorResult` dataclass.
   - Pass answer through `hotspot_service.extract_spans(result.answer_rich_text)`.
   - Call `classification.classify_exploration` (existing logic at `backend/main.py:877`) to populate concept types.
5. **Persist** — Caller stores result JSON, concept types, hotspots.

## Output Schema (`schema.py`)
```python
@dataclass
class OrchestratorResult:
    overview: str
    answer_rich_text: list[Paragraph]
    hero_image: HeroImage
    sources: list[Source]
    suggestions: list[Suggestion]
    concept_spans: list[ConceptSpan]  # for hotspots
    evidence_summary: list[EvidenceItem]
    provider: Literal['openai', 'claude']
    usage: TokenUsage
```
`Source` reuses class from `models/response.Source`.

## Claude Provider Notes
- Use Anthropic Claude Messages API with tool definitions. Each tool call returns JSON; reuse existing Exa/Perplexity wrappers.
- Mirror prompt instructions from OpenAI version. Ensure context (previous query, session context) matches format currently constructed in `gpt5_orchestrator.py:115`.
- Implement streaming when available, but initial MVP can be non-streaming.

## Hero Image Handling
- Keep existing hero image helper logic located around `backend/main.py:560`. Move into `tools/hero_image.py` so orchestrator returns structured hero data (`url`, `prompt`, `provider`).
- Support fallback logic if image generation fails (existing warnings).

## Concept Classification
- Move logic from `backfill_concept_types` to dedicated module.
- Classification steps:
  1. Compose prompt with `query`, `overview`, top sources.
  2. Call provider (OpenAI or Claude, whichever processed node) for types.
  3. Normalize output (type, confidence, evidence, rationale) and store in `session_nodes.classification` JSONB.
- Provide `classify_async(node_id, orchestrator_result)` to allow execution in parallel with hotspot extraction.

## Hotspot Extraction Hook
- `hotspot_service.extract_spans` receives `concept_spans` from orchestrator result when available.
- If provider does not emit spans, fallback to local regex/NLP highlight pass (basic noun phrase detection as interim).
- Service stores spans in `session_hotspots` and enqueues suggestion generation job if necessary.

## Testing
- Port existing orchestrator tests to `pytest` module under `tests/orchestrator/`.
- Add golden-file tests to ensure OpenAI and Claude outputs map to same schema.
- Include regression test for citation numbering and hero image fallback.

## Configuration
- `settings.orchestrator_provider` default `openai`; allow per-request override.
- Env vars for API keys: `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `EXA_API_KEY`, `PERPLEXITY_API_KEY`, etc.

## Future Enhancements
- Streaming SSE to client for partial responses.
- Multi-node orchestration (batch branches).
- Integrate Turbopuffer suggestions as additional tool call once reintroduced.
