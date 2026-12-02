# Memory and retrieval

The assistant explores SQLite-backed persistence and embedding retrieval, separating temporary conversation context from longer-lived information.

| Tier | Purpose |
|---|---|
| Working context | Current turn and immediate follow-ups |
| Short-term | Recent tasks and conversation continuity |
| Long-term | Useful, correctable preferences and facts |
| Retrieval index | Rebuildable semantic search |
| Failure history | Scoped operational diagnostics |

## Lifecycle

Write only useful authorized records; avoid secrets; attach source, scope and retention metadata; deduplicate conflicting facts. Retrieve within authorized scope, rank for relevance and freshness, and supply only necessary context. Distinguish remembered information from verified current facts.

## Validation

Test correction, deletion, index rebuild, stale facts, scope isolation, backup recovery and retrieval failures. Embeddings and backups can contain sensitive information and require protection. This is an architectural reference, not a published private database schema.
