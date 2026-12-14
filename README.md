# Knowledge Base

Personal markdown knowledge base. Captures, organizes, and cross-references knowledge from conversations, articles, and observations.

## Structure

| Directory | Purpose |
|-----------|---------|
| `captures/` | External knowledge — numbers, observations, patterns |
| `decisions/` | Decision records and trade-offs |
| `notes/` | General reference |
| `projects/` | Project-specific knowledge and prompt templates |
| `inbox/` | Unprocessed items (chats, articles, agent output) |
| `raw/processed/<date>/` | Archived inbox sources after processing (local only, gitignored, never deleted) |
| `log.md` | Append-only timeline of ingests, consolidations, connections, and lint passes |

## Skills

- `/process-inbox` — triage inbox items into the categorized KB (archives sources under `raw/processed/`, logs to `log.md`)
- `/consolidate` — find duplicates, merge overlaps, add cross-references
- `/find-connections` — mine recent captures for non-obvious connections
- `scripts/lint` — deterministic checks: broken links, orphans, INDEX drift, md↔json desync
