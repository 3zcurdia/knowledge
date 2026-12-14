---
name: consolidate
description: |
  Scan the categorized knowledge base for duplicates, overlapping topics, and missing
  cross-references. Interactively proposes merges, consolidations, and link additions.
  Use ONLY when the working directory is the knowledge base root containing AGENTS.md.
  Fire when the user says "consolidate", "consolidate kb", "review kb",
  "find duplicates", "merge notes", or runs "/consolidate".
user_invocable: true
---

# /consolidate

Scan all categorized directories for duplicates, overlapping content, and missing
cross-references. Present each finding interactively with options to merge, link, or skip.

## Trigger phrases

"consolidate" / "consolidate kb" / "review kb" / "find duplicates" / "merge notes" / `/consolidate`

## Invocation

```
/consolidate                    # scan all categorized directories
consolidate kb                  # natural-language trigger
review kb                       # natural-language trigger
find duplicates                 # natural-language trigger
merge notes                     # natural-language trigger
```

---

## Step 0 — Scope guard

Verify the working directory is the knowledge base root. It must contain `AGENTS.md`.
If missing, stop and tell the user this skill only runs inside the knowledge repo.

---

## Quality bar

Surface only findings that would genuinely surprise the user. Obvious overlaps, near-identical
titles, and trivially linkable pairs don't qualify. Push back on weak findings instead of
padding the list. If you find yourself reaching for "these are related" without a concrete
reason, stop — skip the finding.

---

## Step 1 — Collect KB files

Build the scan list. Walk `captures/**`, `decisions/**`, `notes/**`, `projects/**` for `.md`
files. Skip `inbox/`, `.keep`, dotfiles, `captures/*/INDEX.md`, and `*.json` companions. Sort by path.

Token-saving: for `captures/` triage, read the four index files first —
`captures/concepts/INDEX.md`, `captures/numbers/INDEX.md`,
`captures/observations/INDEX.md`, `captures/patterns/INDEX.md` — and use their
one-line summaries to shortlist candidates. Open full `captures/` files only when
titles + one-liners suggest a duplicate, overlap, or missing link; read the
`decisions/`, `notes/`, and `projects/` full files as before.

If fewer than 2 files are found, print "KB has fewer than 2 files — nothing to consolidate." and stop.

---

## Step 2 — Analyze for issues

For each file, extract title, key topics/concepts, and existing `## See also` links. Then
detect three issue types:

### 2a — Duplicates

Near-identical titles or heavily overlapping content with the same core information in
different words.

### 2b — Overlaps

One file is a subset of another; multiple files cover different aspects of the same topic;
files that should logically be sections of a single document.

### 2c — Missing cross-references

Files that reference the same concepts, tools, or projects without linking to each other;
a decision and the pattern it established; mentions in body text with no `## See also` link.

---

## Step 3 — Interactive review

For each finding, display a block and wait for a choice:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Finding [1/N]: <issue type>

  File A: <path A>
    Title: <title A>
    Key topics: <list>

  File B: <path B>
    Title: <title B>
    Key topics: <list>

  Reason: <why these files are flagged>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Choice menu:

```
1. Merge into A      — consolidate content into File A, delete File B
2. Merge into B      — consolidate content into File B, delete File A
3. Add cross-references — add ## See also links to both files
4. Keep as-is        — no changes, move to next finding
5. Skip rest         — stop processing findings
```

Default (pressing enter) = `4 Keep as-is`.

### Merge behavior

When merging:
- Combine content from both files into the surviving file
- Preserve the surviving file's title and structure
- Append unique content from the deleted file as new sections
- Merge `## See also` sections (deduplicate links)
- Update the provenance footer to note the merge: `> Merged: <deleted path> · <YYYY-MM-DD>`
- Delete the non-surviving file
- Maintain the token-saving index: if either file lives under `captures/*/`, update that
  directory's `INDEX.md` — remove the deleted file's line, and rewrite the surviving
  file's line to ` - [<title>](<basename>) — <one sentence>` reflecting the merged
  content; keep lines sorted by filename

### Cross-reference behavior

When adding cross-references:
- Add or update the `## See also` section in both files
- Place it before the provenance footer (if present)
- Use relative paths: `[<title>](<relative-path>)`
- Do not create duplicate links if they already exist
- No `INDEX.md` change needed — summaries are unchanged by link-only edits
- Keep the sibling `.json` companions in sync: add the same relative path to
  each file's `see_also` array. (`scripts/lint` flags any md/json drift.)

---

## Step 4 — Summary

After processing all findings (or stopping early), print a summary:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Done. KB consolidation complete.

  Findings reviewed        : N
  Merges performed         : N
  Cross-references added   : N
  Kept as-is               : N
  Skipped                  : N
  Files deleted            : N
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Log

Append one entry to the repo-root `log.md` per action actually performed
(merge or cross-reference added; nothing if every finding was kept as-is).
Append-only — never rewrite past entries:

```markdown
## [YYYY-MM-DD] consolidate | Merged <deleted path> into <surviving path>
## [YYYY-MM-DD] consolidate | Linked <path A> and <path B>
```

Before printing the summary, run `scripts/lint` once. Fix any **errors** it
reports that this run introduced (e.g. JSON `see_also`/title drift after a
merge — rebuild the surviving file's `chunks` from its body sections), and
mention the remaining warning count in the summary.

---

## Edge cases

- **Single file in a directory**: skip that directory (nothing to compare)
- **Very large files**: analyze by title and key sections, not full content
- **Files without `# Title` heading**: flag as malformed, skip
- **Circular references**: detect and skip (don't add A→B if B→A already exists)
- **Empty KB**: report and stop; do not error

---

## What this skill does NOT do

- Does not modify files in `inbox/` — only categorized directories plus their `captures/*/INDEX.md` index lines
- Does not push to git or commit; the user commits when they choose
- Does not auto-merge without confirmation — every action is shown first
- Does not touch `.keep` files or dotfiles, and does not edit `*.json` content beyond keeping `see_also` in sync when adding cross-references (the `.json` stays paired with its `.md`; only `INDEX.md` is maintained alongside merges/deletes)
- Does not re-categorize files (use `/process-inbox` for that)

---

## Example invocations

```
/consolidate
consolidate kb
review kb
find duplicates
merge notes
```
