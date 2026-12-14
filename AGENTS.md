# AGENTS.md

This is a markdown-only knowledge base. All wiki content files use `.md` extension
(the one exception is the preserved-source archive under `raw/processed/`, which
holds original PDFs, media, and code dumps exactly as received).

## Directory structure

- `captures/` — external content, clippings, references
  - `numbers/` — quantitative facts: metrics, quotas, limits, benchmarks
  - `observations/` — qualitative findings: behaviors, states, "we noticed that…"
  - `patterns/` — reusable approaches: techniques, conventions, "how we handle…"
  - `concepts/` — foundational principles, laws, mental models, definitions
- `decisions/` — decision records (ADRs, trade-offs, rationale)
- `inbox/` — unprocessed items
  - `agents/` — agent-generated content pending review
  - `articles/` — article clippings and external reads to process
  - `chats/` — conversation extracts to process
  - `code/` — codebase dumps per project (`inbox/code/<project>/`) for code-highlight distillation
  - `papers/` — academic papers and research articles to process
  - `video/` — video and audio files pending transcription (whisper-cpp)
- `notes/` — general notes and references
  - `papers/` — processed academic papers (abstract, findings, conclusion, numbers)
  - `recipies/` — processed recipes (metadata, metric ingredients with original units, clear steps, notes & tips)
- `projects/` — project-specific knowledge
  - `prompts/` — reusable prompt templates and examples
- `raw/processed/<YYYY-MM-DD>/` — archived inbox sources, moved here by
  `/process-inbox` after processing (path relative to `inbox/` preserved).
  Local-only: gitignored, never committed, never deleted.

## Conventions

- Use kebab-case for filenames: `topic-name.md`
- One topic per file
- Start each file with a `# Title` heading
- Each `captures/*/` directory has an auto-maintained `INDEX.md` with one line per file:
  `- [Title](file.md) — one sentence.` Read the index first for triage; open full
  files only as needed. Keep the index sorted by filename and update it on every
  `captures/` write, merge, or delete (see skill instructions).
- Every wiki `.md` has a sibling `.json` companion of the same basename. Keep its
  `id`/`path`/`title`/`category`/`see_also`/`chunks` in sync with the markdown —
  the JSON is derived data, the markdown is canonical.
- **Never delete an inbox source.** `/process-inbox` archives processed sources
  under `raw/processed/<YYYY-MM-DD>/` (see the skill's source-archive rule);
  sources whose topics were all skipped, or whose write failed, stay in `inbox/`.
- `log.md` (repo root) is the append-only timeline: one entry per processed
  source or change, headed `## [YYYY-MM-DD] <type> | <title>` where type is
  `ingest | consolidate | query | lint | connection`. Skills append their own
  entries (see skill instructions); never rewrite past entries.
- Run `scripts/lint` after bulk writes or merges. It deterministically checks
  broken links, orphan pages, `INDEX.md` drift, and md↔json desync. Fix errors;
  triage warnings (orphans, legacy sources missing from the archive) via
  `/consolidate` judgment, not by deleting files.

## Cross-references

Add a `## See also` section near the bottom of a file (before the source footer) with relative markdown links to related entries:

```markdown
## See also

- [Related topic](../captures/patterns/foo.md)
- [Another entry](../decisions/bar.md)
```
