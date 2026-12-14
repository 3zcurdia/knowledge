# Log

Append-only record of ingests, consolidations, queries filed back, and lint
passes. Newest entries at the bottom. Never edit or delete past entries —
corrections go in a new entry.

Entry format (kept parseable by `scripts/lint` and plain `grep`):

```
## [YYYY-MM-DD] <type> | <title or source path>
- <detail lines>
```

Types: `ingest`, `consolidate`, `query`, `lint`, `connection`.
Example: `grep "^## \[" log.md | tail -5` shows the last five entries.

## [2026-12-14] lint | Added scripts/lint, log.md, and source archiving
- Added `scripts/lint`: deterministic checks for broken links, orphan pages, INDEX.md drift, and md/json desync (see_also, chunks, titles, footers).
- Replaced inbox source deletion with archiving under `raw/processed/<YYYY-MM-DD>/<path relative to inbox/>` in `/process-inbox` and the PDF/video preprocessors. Sources are never deleted.
- Synced JSON companions to their markdown (see_also, rebuilt drifted chunks, fixed titles and the nonstandard p-versus-np.json) and removed four See-also links to pages that do not exist.
