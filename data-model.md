# Data Model (Neon Postgres)

## Conventions
- Use **ULIDs** for primary keys to avoid hot spots and preserve ordering.
- Store timestamps as `TIMESTAMPTZ` with default `now()`.
- Use JSONB for structured payloads (sources, classifications) with constraints via check/JSON schema where helpful.
- All foreign keys cascade deletes to maintain tree integrity when a session is removed.

## Schema

### users
| Column              | Type          | Notes                                    |
|---------------------|---------------|------------------------------------------|
| id                  | ULID          | PK                                       |
| email               | CITEXT        | Unique                                   |
| display_name        | TEXT          | Nullable                                 |
| auth_provider_id    | TEXT          | BetterAuth subject                       |
| created_at          | TIMESTAMPTZ   | default now()                            |
| updated_at          | TIMESTAMPTZ   | updated via trigger                      |

Indexes: unique on `email`, index `auth_provider_id`.

### sessions
| Column            | Type        | Notes                                                     |
|-------------------|-------------|-----------------------------------------------------------|
| id                | ULID        | PK                                                        |
| user_id           | ULID        | FK → users.id                                             |
| title             | TEXT        | Defaults to first node question                           |
| description       | TEXT        | Optional summary                                          |
| started_at        | TIMESTAMPTZ | default now()                                             |
| last_active_at    | TIMESTAMPTZ | updated when nodes added / annotations created            |
| visibility        | TEXT        | `private` (default) / `unlisted` / `public`               |

Indexes: (`user_id`, `last_active_at` DESC) for history listing.

### session_nodes
| Column               | Type        | Notes                                                                                   |
|----------------------|-------------|-----------------------------------------------------------------------------------------|
| id                   | ULID        | PK                                                                                      |
| session_id           | ULID        | FK → sessions.id                                                                         |
| parent_node_id       | ULID        | FK → session_nodes.id NULL for root                                                      |
| previous_sibling_id  | ULID        | FK → session_nodes.id                                                                    |
| next_sibling_id      | ULID        | FK → session_nodes.id                                                                    |
| ancestor_path        | ULID[]      | Ordered list for quick ancestry lookups                                                  |
| question_text        | TEXT        | Raw user prompt                                                                          |
| answer_rich_text     | JSONB       | Structured response (paragraphs, bullet metadata)                                       |
| hero_image_url       | TEXT        | CDN link                                                                                 |
| hero_image_metadata  | JSONB       | Alt text, provider, attribution                                                          |
| sources              | JSONB       | Array of source objects (reuse `models/response.Source`)                                 |
| classification       | JSONB       | Concept tags, evidence labels, etc.                                                      |
| suggestions          | JSONB       | Orchestrator-suggested follow-ups returned inline                                        |
| provider             | TEXT        | `openai` or `claude`                                                                      |
| created_at           | TIMESTAMPTZ | default now()                                                                             |
| updated_at           | TIMESTAMPTZ | on edits                                                                                  |

Indexes: `(session_id, parent_node_id)`, GIN on `classification`, `sources`. Store `answer_rich_text` as JSON to track spans.

### session_edges
| Column        | Type | Notes                                           |
|---------------|------|-------------------------------------------------|
| id            | ULID | PK                                              |
| session_id    | ULID | FK → sessions                                   |
| source_node_id| ULID | FK → session_nodes                              |
| target_node_id| ULID | FK → session_nodes                              |
| relation_type | TEXT | e.g., `follow_up`, `highlight_branch`           |

Ensure `(source_node_id, target_node_id)` unique.

### session_hotspots
| Column        | Type        | Notes                                                       |
|---------------|-------------|-------------------------------------------------------------|
| id            | ULID        | PK                                                          |
| node_id       | ULID        | FK → session_nodes                                          |
| start_offset  | INT         | Character start in rendered text                            |
| end_offset    | INT         | Character end                                               |
| snippet       | TEXT        | Text content of hotspot                                     |
| concept_label | TEXT        | Classifier label (`character`, `place`, etc.)               |
| confidence    | NUMERIC(3,2)| 0-1 confidence                                               |
| metadata      | JSONB       | Additional info (part-of-speech, sentence index, etc.)      |
| created_at    | TIMESTAMPTZ | default now()                                               |

Index `(node_id)`, `(concept_label)`. Maintain constraint `end_offset > start_offset`.

### hotspot_suggestions
| Column         | Type        | Notes                                                                      |
|----------------|-------------|----------------------------------------------------------------------------|
| id             | ULID        | PK                                                                         |
| hotspot_id     | ULID        | FK → session_hotspots                                                      |
| suggestions    | JSONB       | Array of { title, prompt, confidence, provider, created_from_cache }       |
| generated_at   | TIMESTAMPTZ | default now()                                                              |
| expires_at     | TIMESTAMPTZ | optional TTL if we auto-refresh                                            |

Unique index on `hotspot_id` so we overwrite suggestions in-place.

### session_annotations
Stores manual highlights/questions.

| Column        | Type        | Notes                                                   |
|---------------|-------------|---------------------------------------------------------|
| id            | ULID        | PK                                                      |
| node_id       | ULID        | FK → session_nodes                                      |
| selection     | JSONB       | `{ start, end, text }`                                  |
| follow_up_node_id | ULID    | FK → session_nodes created from this highlight          |
| created_by    | ULID        | FK → users                                              |
| created_at    | TIMESTAMPTZ | default now()                                           |

### knowledge_graph_materialized (view)
Materialized view joining `session_nodes` and `session_hotspots` into graph-friendly format: node id, label, concept types, link weights. Regenerate after node writes or nightly job.

## Migration Strategy
1. Create Alembic base revision with new tables + indexes.
2. Add triggers to auto-manage sibling pointers (`previous_sibling_id`, `next_sibling_id`) on insert/delete.
3. Add SQL functions to maintain `ancestor_path` on insert (append parent path + parent id).
4. Seed minimal lookup data for evidence labels and concept types.
5. (Optional) import legacy Supabase data by mapping old `explorations`, `leaderboard`, etc. into new schema. Provide ETL script later.

## Data Access Patterns
- Fetch session tree: single query using recursive CTE over `session_nodes` filtered by session id, plus join hotspots/suggestions.
- Knowledge graph: query view or run analytics job storing results in JSON for API.
- History list: query `sessions` by user id with pagination.

## Future-Proofing
- Add `recommendations` table when Turbopuffer returns, keyed by session or node.
- If collaboration is added, introduce `session_participants` table referencing users with roles.
