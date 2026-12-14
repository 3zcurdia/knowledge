---
name: process-inbox
description: |
  Triage and normalize exported conversations and papers sitting in inbox/ into the
  categorized knowledge base. Reads inbox/chats/, inbox/agents/, inbox/articles/,
  inbox/papers/, inbox/video/, and inbox/code/, extracts substantive topics, and rewrites each as
  a one-topic markdown file under the right category, paired with a sibling .json
  structured-data file that a RAG indexer consumes. Archives each processed
  source under raw/processed/<YYYY-MM-DD>/ — sources are never deleted. For papers,
  also extracts the abstract, conclusion, and all quantitative data/metrics. For
  recipes (from any source — video transcripts, articles, chats), rebuilds the dish
  into a clean recipe template — metadata, metric-first ingredients with the original
  units kept for reference, step-by-step explanations with
  doneness cues, tips — filed under notes/recipies/ with structured ingredients/steps
  in the JSON. For codebases in inbox/code/<project>/, distills only remarkable
  code highlights — verbatim snippets, design patterns, architectural decisions —
  not product functionality. For video
  and audio, transcribes with whisper-cpp (ffmpeg + whisper-cli) into plain-text
  markdown before the segmentation step.
  Interactive: proposes title/category/filename per topic and asks before writing.
  Use ONLY when the working directory is the knowledge base root containing AGENTS.md and
  inbox/. Fire when the user says "process inbox", "triage inbox", "process chats",
  "process papers", "process video", "transcribe video", "process videos", "process
  recipes", "extract recipes", "normalize inbox", or runs "/process-inbox".
user_invocable: true
---

# /process-inbox

Work through every file in `inbox/chats/`, `inbox/agents/`, `inbox/articles/`,
`inbox/papers/`, and `inbox/video/`, plus every project in `inbox/code/`,
distilling each into one or more normalized,
one-topic markdown files routed to the correct category directory. Papers get special
handling: the abstract, conclusion, and all quantitative data are extracted and
structured separately. Recipes are detected by content in any source and rebuilt into
a clean recipe template — metadata line, metric-first ingredients (original units kept
in parentheses for reference), and clear step-by-step
explanations with doneness cues — filed under `notes/recipies/` with structured
ingredient and step data in the JSON. Codebases get special
handling (Step 2.7): only remarkable code highlights are kept — verbatim snippets,
design patterns, architectural decisions — never product/feature summaries.
Video and audio are preprocessed with `whisper-cpp` (via
`ffmpeg` + `whisper-cli`) into plain-text transcripts before segmentation. Each
markdown file is paired with a sibling `.json` structured-data file that a RAG indexer
consumes for retrieval (summary, keywords, section-level chunks). Interactive: every
proposed output pair is shown for confirmation before it is written.

## Trigger phrases

"process inbox" / "triage inbox" / "process chats" / "process papers" / "process video" /
"process videos" / "transcribe video" / "process recipes" / "extract recipes" /
"process code" / "triage code" /
"normalize inbox" / `/process-inbox`

## Invocation

```
/process-inbox                 # process everything in inbox/
/process-inbox chats           # scope to inbox/chats/ only
/process-inbox agents           # scope to inbox/agents/ only
/process-inbox articles         # scope to inbox/articles/ only
/process-inbox papers           # scope to inbox/papers/ only
/process-inbox video           # scope to inbox/video/ only
/process-inbox code            # scope to inbox/code/ only (all projects)
/process-inbox code/<project>  # scope to one codebase, e.g. code/my-api
/process-inbox foo.md          # scope to one filename
process inbox / triage inbox / process papers / process video / transcribe video / process code      # natural-language triggers
```

---

## Step 0 — Scope guard

Verify the working directory is the knowledge base root. It must contain both `AGENTS.md`
and `inbox/`. If either is missing, stop and tell the user this skill only runs inside the
knowledge repo.

---

## Quality bar

Distill, don't transcribe. Drop greetings, disclaimers, "as an AI" lines, and unresolved
chitchat. A topic that is entirely unresolved questions with no takeaway is skipped, not
filed. If you find yourself rewriting the source instead of restructuring it, stop — you
are summarizing, not normalizing. Preserve code, commands, URLs, and exact values verbatim.

---

## Tag convention

Every written output carries **exactly three tags** — no more, no fewer. Tags are lowercase
frontmatter-style identifiers that filter retrieval (e.g. `["glm-5.2", "benchmark", "pricing"]`).
Favor specific tokens over generic words; `"ai"` is too broad, `"claude-code"` is too narrow.
Tags are surfaced in the interactive prompt and may be edited before Write.

---

## Step 0.5 — PDF preprocessing

If there are `.pdf` files anywhere in `inbox/` **except** `inbox/code/` (never touch
codebases here), automatically run:

```bash
scripts/preprocess-pdfs
```

This extracts text from every PDF into a sibling `.md` file and archives the source PDF under
`raw/processed/<YYYY-MM-DD>/` on success. After it finishes, continue to Step 1; the newly created `.md` files will be picked
up automatically.

---

## Step 0.6 — Video & audio preprocessing

If there are video or audio files anywhere in `inbox/` **except** `inbox/code/` (never touch
codebases here), automatically run:

```bash
scripts/preprocess-videos
```

The script:

1. **Pre-flight** — verifies `whisper-cli` and `ffmpeg` are installed; if not, attempts
   to install them via the detected package manager (Homebrew on macOS, apt / dnf /
   pacman / zypper on Linux). Then verifies the Whisper model (`$WHISPER_MODEL`,
   default `ggml-base.bin`) is present in `$WHISPER_CACHE` (default
   `~/.cache/whisper-cpp/`); if missing, downloads it from Hugging Face
   (`ggerganov/whisper.cpp`). The pre-flight aborts with a clear message if any of
   these fail.
2. **Per file** — demuxes the source to 16 kHz mono PCM WAV via `ffmpeg`, transcribes
   to plain text via `whisper-cli -l auto -nt -np`, wraps the result in markdown with
   a `# Title` heading and provenance footer, and archives the source media under
   `raw/processed/<YYYY-MM-DD>/` on success.
3. **Leaves failures in place** — files that fail to transcribe (corrupt, no audio
   track, etc.) are kept and warned, so the user can re-run after fixing them.

After it finishes, continue to Step 1; the newly created `.md` transcripts will be
picked up automatically. To override the model for a single run
(e.g. `ggml-small.bin`, `ggml-base.en.bin`):

```bash
WHISPER_MODEL=ggml-small.bin scripts/preprocess-videos
```

---

## Step 1 — Collect inbox files

Build the work list. Scan the requested scope (`inbox/chats/**`, `inbox/agents/**`,
`inbox/articles/**`, `inbox/papers/**`, `inbox/video/**`, or the whole `inbox/**`) for
`.md`, `.txt`, `.csv`, and extensionless text. Skip `.keep`, dotfiles, `.pdf` (handled in
Step 0.5), video/audio files (handled in Step 0.6), and everything under `inbox/code/`
(handled separately in Step 2.7 — codebases are directories, not text clippings).
Sort by path.

If the list is empty and the scope does not include `code`, print "Inbox is empty — nothing to process." and stop.
(When scope is `code` or whole-inbox with code projects present, continue to Step 2.7 even if no text files exist.)

---

## Step 2 — Per-file loop

Process each source file in order. Within a file, there may be several distinct topics;
treat each as a separate output (the KB convention is one topic per file).

### 2a — Read & segment

Read the source. Delegate analysis to the `text-analyst` subagent. For each topic the
subagent must return all of:

- **Topic segmentation**: identify distinct topics / conversational threads
- **Key idea extraction**: extract substantive content while stripping noise
- **Category suggestion**: a suggested KB route (one of the routes in Categorization
  heuristics) for each topic
- **Summary**: a one-paragraph retrieval-tuned abstract of the topic. This is *not* a
  copy of the markdown intro — it should be written to maximize semantic match for the
  kinds of questions a RAG reader would ask about this topic. Keep under ~120 words.
- **Keywords**: a list of 3–10 lowercase terms useful as retrieval filters (e.g.
  `["glm-5.2", "benchmark", "pricing"]`). Favor specific tokens over generic words.
- **Entities**: a list of proper nouns / product names / identifiers as they appear
  verbatim in the body (e.g. `["GLM-5.2", "Claude Opus 4.8"]`).
- **Chunks**: the normalized body split into `## ` sections. Each chunk is an object
  `{ "section": "<H2 heading text>", "content": "<section body verbatim>" }` where
  `content` includes the `## ` line and everything up to the next `## ` (or end of the
  body, excluding the `## See also` section and the provenance footer). Code blocks,
  tables, and exact values inside `content` are preserved verbatim. If the body has no
  `## ` headings, emit a single chunk with `"section": ""` and the whole body (minus
  footer / See also) as `content`.

A single source may yield 0, 1, or many topics.

If the file is empty or contains nothing but noise (greetings, disclaimers, unresolved
chatter with no takeaway), mark it as **skip-no-content** and move on.

### 2b — Propose outputs

For each topic, compute:

- **Title**: concise, descriptive, in English.
- **Category**: one of the routes below, with a one-line rationale.
- **Type**: the route label (`decisions`, `numbers`, `observations`, `patterns`,
  `concepts`, `projects`, `recipes`, or `notes`).
- **Filename**: kebab-case, `.md`, derived from the title (e.g. `api-rate-limit-quota.md`).
- **Destination**: `<category-dir>/<filename>` (the markdown path).
- **JSON path**: the destination with the extension swapped to `.json`
  (e.g. `captures/numbers/api-rate-limit-quota.json`). The JSON uses the same basename as
  the `.md` so the pair travels together; the collision suffix is applied to the `.md`
  first and mirrored onto the `.json`.
- **Body**: the normalized markdown (see Normalization rules).
- **Structured data**: the JSON object built from the subagent output per the schema in
  Normalization rules → Structured companion.

Collision handling: if the destination `.md` path already exists, do not overwrite. Suffix
the filename with `-2`, `-3`, … until free. The `.json` companion takes the same suffixed
basename. If a near-identical file already exists, offer to skip instead of duplicating —
skipping skips both the `.md` and the `.json` atomically. For `captures/*/` routes,
check the destination's `INDEX.md` one-liners first (cheap duplicate screen) before
opening full files to confirm.

Directory creation: `mkdir -p` the destination directory before writing if it does not
exist (this matters for `projects/<name>/`).

### 2c — Confirm with the user

For each topic, display a block and wait for a choice:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Source : <source path>  (topic <i> of <n>)
Title  : <proposed title>
Route  : <category>  — <one-line rationale>
File   : <destination path>
JSON   : <json companion path>
┄┄┄ Preview (first ~20 lines) ┄┄┄
<normalized body head>
┄┄┄ Summary ┄┄┄
<one-paragraph summary>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Confirming writes both the `.md` and the `.json` atomically — they share one prompt.

Choice menu:

```
1. Write as proposed
2. Edit            — change title, filename, tags, or body
3. Recategorize    — pick a different route
4. Skip topic
5. Skip rest of file
```

Default (pressing enter) = `1 Write`.

### 2d — Write

On `Write` / `Edit` / `Recategorize` (after corrections), write the destination `.md`
file with the normalized body, then write the sibling `.json` file with the structured
data (2-space indented, trailing newline).

Confirm with a single line: `wrote <md path> (+ json)`.

Write ordering: write the `.md` first. If the `.json` write fails after the `.md`
succeeded, leave the `.md` in place (it is still valid prose), warn the user that the
companion is missing, and **do not archive the source yet** — leave it in `inbox/` so the run can be retried.

Index maintenance (only when the destination is under `captures/*/`): after the
`.md` + `.json` pair succeeds, update that directory's `INDEX.md` with one line
` - [<title>](<basename>) — <one sentence, ≤ ~25 words>` inserted in filename sort
order (rewrite the line in place when a collision suffix produced `-2`, `-3`, …).
If the directory has no `INDEX.md`, create one with the same header shape. Mention
the index update in the `wrote` confirmation (e.g. `wrote <md path> (+ json, index)`).

After every topic from a source file has been handled (written or skipped), archive or
retain the source per the source-archive rule and append a `log.md` entry (see below).

---

## Step 2.5 — Paper-specific processing

When a source file comes from `inbox/papers/`, the text-analyst subagent must
additionally extract three paper-specific artifacts:

**Abstract**: the paper's abstract verbatim. If the paper has no discernible
abstract section, return `null` and note it in the rationale.

**Conclusion**: the paper's conclusion or discussion section verbatim. If absent,
return `null`.

**Numbers / data**: all quantitative facts found in the paper — metrics,
benchmarks, sample sizes, p-values, effect sizes, percentages, measurements,
dates of experiments. Each item is an object:

```json
{
  "metric": "<what was measured>",
  "value": "<exact value>",
  "context": "<short description of significance>"
}
```

If no quantitative data is found, return an empty array `[]`.

### Paper body format

The normalized body for a paper follows this structure:

```markdown
# <paper title>

## Abstract
<extracted abstract text>

## Findings
<key findings and contributions, distilled into declarative prose>

## Numbers

| Metric | Value | Context |
|--------|-------|---------|
| ...    | ...   | ...     |

## Conclusion
<extracted conclusion text>

## See also
...

> Source: <source path> · processed <YYYY-MM-DD>
```

- If the abstract is absent, omit the `## Abstract` section entirely.
- If the conclusion is absent, omit the `## Conclusion` section entirely.
- If no numbers are found, omit the `## Numbers` section entirely.

### Number splitting

Each row in the numbers table may qualify as a standalone quantitative fact that
deserves its own entry in `captures/numbers/`. Propose each row that satisfies
all three fields (metric, value, context) as a separate topic output using the
same confirmation flow described in Step 2b–2d. The user can write, skip, or
merge these split-off numbers.

When a row is split into its own `captures/numbers/` entry:

- The title is derived from the metric (e.g. "GPT-4 accuracy on MMLU").
- The body is a concise one-paragraph note with the metric, value, and context.
- The JSON companion follows the standard schema (no paper-specific fields).
- A cross-reference back to the paper is added under `## See also`.

Rows that are too trivial (label-less numbers, vague statements without a
concrete metric) should NOT be proposed for splitting — only concrete,
context-rich quantitative facts.

### Categorization default

Papers from `inbox/papers/` default to `notes/papers/` for the body output.
Split numbers default to `captures/numbers/`. The standard precedence chain
applies (`decisions/ > projects/ > captures/* > notes/`), but a paper is
always filed under `notes/papers/` unless the user explicitly recategorizes.

---

## Step 2.6 — Recipe-specific processing

When a topic is a **recipe** — a dish, bake, drink, or other preparation defined by an
ingredient list plus a sequence of preparation steps — it is rebuilt into the recipe
template below and filed under `notes/recipies/`. Recipes are detected by content in
**any** inbox source: a cooking-video transcript, an article, a chat extract. A full
recipe buried in a longer source is split out as its own topic; a passing mention of a
dish is not a recipe — do not manufacture one.

The text-analyst subagent must additionally extract three recipe-specific artifacts:

**Metadata**: yield/servings, prep time, cook time, total time — each verbatim from the
source (e.g. `"4 servings"`, `"12 cookies"`, `"15 min"`). Any field not stated in the
source is `null`. Never estimate or invent times or yields.

**Ingredients**: every ingredient as an object:

```json
{
  "group": "<component name, e.g. \"For the sauce\"; null for single-component recipes>",
  "quantity": "<metric quantity, e.g. \"30\">",
  "unit": "<metric unit: g, kg, ml, l, ...>",
  "original": "<source quantity + unit verbatim, e.g. \"2 tbsp\", or null when already metric or unconvertible>",
  "item": "<e.g. \"olive oil\">",
  "preparation": "<e.g. \"finely diced\", \"extra-virgin\"; null when none>"
}
```

Units are **metric-first**: every convertible quantity is expressed in metric
(`g`, `kg`, `ml`, `l`, `°C`), and the source's original quantity + unit is kept
verbatim in `original` (and parenthesized in the body) purely for reference.
Conversion is deterministic arithmetic on the stated value (see Conversion table) —
it is never an invented value. Rules:

- Only **numeric** quantities with a known unit are converted. Vague phrasing
  ("a knob of butter", "a handful of basil", "to taste", "as needed") cannot be
  converted — keep it verbatim in `quantity` (`unit` and `original` are `null`) and
  write the body line naturally without a conversion parenthetical.
- **Counts** ("1 onion", "2 eggs") are not units — no conversion, `original` is `null`.
- If the source is **already metric**, `original` is `null` and nothing is
  parenthesized in the body.
- Round metric values to practical cooking precision (340 g not 340.2 g, 250 ml not
  236.6 ml, oven temperatures to the nearest 5 °C).

Conversion table:

| Source unit        | Metric equivalent                     |
| ------------------ | ------------------------------------- |
| tsp                | 5 ml                                  |
| tbsp               | 15 ml                                 |
| cup (US)           | 240 ml                                |
| fl oz              | 30 ml                                 |
| pint / quart / gal | 475 ml / 950 ml / 3.8 l               |
| oz                 | 28 g                                  |
| lb                 | 450 g                                 |
| inch               | 2.5 cm                                |
| °F                 | (°F − 32) × 5/9, rounded to nearest 5 °C |

**Steps**: every step as an object:

```json
{
  "number": "<integer, ascending from 1>",
  "instruction": "<the step text exactly as written in the body>"
}
```

### Recipe body format

The normalized body for a recipe follows this structure:

```markdown
# <recipe title>

<one or two sentences: what the dish is and what it tastes like, distilled from the
source's own description. Drop channel intros, sponsor segues, and "hey guys".>

**Servings**: <yield> · **Prep**: <time> · **Cook**: <time>

## Ingredients

- <metric qty> <metric unit> (<original>) <item>, <preparation>

## Steps

1. **<Short action label>** — <clear explanation: what to do, at what heat and for how
   long, and what to look for.>

## Notes & tips

- <substitutions, make-ahead, storage, scaling, common mistakes>

## See also
...

> Source: <source path> · processed <YYYY-MM-DD>
```

Formatting rules:

- **Metadata line** — include only the fields the source states, separated by ` · `
  (add `**Total**` when the source gives it); omit the whole line when none are known.
- **Ingredients** — one `- ` line per ingredient, metric-first with the original kept
  in parentheses for reference — `- 30 ml (2 tbsp) olive oil, extra-virgin`,
  `- 450 g (1 lb) ground beef`. Counts and vague phrasing get no parenthetical and are
  written naturally — `- 1 onion, finely diced`, `- a knob of butter`, `- salt to
  taste`. When the source is already metric, no parenthetical — `- 250 g flour`.
  Multi-component recipes get `### <component>` subheadings
  (e.g. `### For the dough`) inside the same section.
- **Steps** — numbered from 1. Each step starts with a **bold three-to-five word action
  label**, then an em-dash, then a full explanation. Each step must be reproducible on
  its own: restate quantities, temperatures, and timings at the point of use even
  though they also appear in Ingredients, and end with a doneness cue where one exists
  ("...until the onions are translucent and sweet, 6–8 minutes"). Quantities and
  temperatures in step text use the same metric-first convention — "pour in 240 ml
  (1 cup) stock", "bake at 180 °C (350 °F)"; times stay as stated. Add a brief "why"
  only where it prevents a real mistake ("don't let the garlic brown — it turns bitter").
- **Steps order** — video narration jumps around; rebuild steps in actual cooking order
  and fold asides, anecdotes, and taste-testing chatter out of the steps. The result is
  clear written instruction, not a transcript.
- **Notes & tips** — optional. Omit the section entirely when the source has no
  substitutions, storage advice, make-ahead guidance, or common mistakes beyond the
  steps themselves.

### Categorization default

Recipes are always filed under `notes/recipies/` (the KB's existing spelling)
regardless of precedence — like papers, they are neither decisions, projects, nor
generic captures — unless the user explicitly recategorizes. If a source mixes a recipe
with unrelated takeaways (a metric, a decision), the recipe is its own topic and the
remainder is filed separately at its normal route.

---

## Step 2.7 — Code-specific processing

When the scope includes `code`, process each top-level entry in `inbox/code/` as one
project unit: `inbox/code/<project>/` is a full codebase dump (directory); a loose file
directly under `inbox/code/` (e.g. `inbox/code/snippet.py`) is a single-file project
named by its basename. Skip `.keep` and dotfiles.

### 2.7a — Map then select (per project)

1. **Map fast, don't read everything.** Use the `explore` subagent (`medium` for small
   repos, `very thorough` for large/monorepo) to list stack (languages, frameworks),
   layout, and candidate highlights. Ignore `.git/`, `node_modules/`, `vendor/`,
   `dist/`, `build/`, `target/`, `__pycache__/`, `.venv/`, `coverage/`, `*.lock`,
   minified/bundled assets, images, and binaries.
2. **Select only what is remarkable and worth keeping.** Cap at ~10 topics per project;
   a small or boilerplate-heavy project may yield 0–3. Prefer quality over coverage.
3. **Explicit non-goal:** do NOT describe product functionality, feature lists, or what
   the app does for users. Every topic must be justified by its code value: a pattern,
   snippet, or decision another engineer could reuse.

Qualifies (keep):

- Non-trivial abstraction, reusable module, custom hook/decorator/macro/DSL
- Concurrency, streaming, caching, retry/backoff, idempotency handling
- Error handling, validation, or testing strategy worth copying
- API/schema design, migration technique, data-modeling choice with trade-offs
- Security, performance, or observability trick with measurable rationale
- Infra-as-code, CI, or build pattern that generalizes beyond this repo
- In-code ADR: a choice between alternatives visible in code/comments with rationale

Does NOT qualify (skip):

- Product/feature summary, README marketing, roadmap, user-facing behavior
- CRUD boilerplate, generated code, trivial config, style-only differences
- Full-file dumps — trim snippets to the essential ~80 lines max per topic

### 2.7b — Code body format

One topic per file. Structure:

````markdown
# <highlight title>

<1–2 sentences: what the code does technically and why it is worth keeping. No product pitch.>

**Project**: <project> · **Stack**: <e.g. python/fastapi, go> · **Where**: `<relative path inside inbox/code/<project>/, e.g. internal/cache/lru.go:42>`

## Code
```<lang>
<verbatim snippet, trimmed to essentials>
```

## Why it matters
- <reusable lesson / trade-off / when to copy vs avoid>

## See also
...

> Source: inbox/code/<project>/... · processed <YYYY-MM-DD>
````

Rules:

- `## Code` is verbatim — never paraphrase, never invent. Include the language tag.
  If the snippet needs context (imports, types), include the minimum to compile mentally.
  The only permitted deviation is generalization per 2.7d, mirrored exactly in the JSON chunks.
- `**Where**` cites the exact relative path (with `:line` when known).
- Omit `## Why it matters` only when the code is self-evidently reusable; prefer keeping it.
- Provenance `Source:` points at the project dir or exact file (e.g.
  `inbox/code/my-api/internal/cache/lru.go`), matching the JSON `source` field.

### 2.7c — Categorization default for code

- Project-tied highlight that only makes sense in context → `projects/<project>/`
  (creates the dir with `mkdir -p` if missing).
- Reusable technique / convention / "how to do X" → `captures/patterns/`
  (with a `See also` link back to the project file when one exists).
- Choice between alternatives with trade-offs → `decisions/`.
- Precedence: `decisions/ > projects/ > captures/* > notes/`. Default to
  `projects/<project>/` when unsure so the highlight stays with its codebase.
- Keywords must include stack tokens (e.g. `["go", "lru-cache", "eviction"]`);
  entities include file paths / symbol names verbatim (e.g.
  `["internal/cache/lru.go", "LRUCache"]`).

Topics from code go through the same propose → confirm (Step 2b–2d) flow, with
`Source: inbox/code/<project>/...` in the prompt block. After all topics for a project
are handled, the project directory is archived per the source-archive rule
(`mv` to `raw/processed/<YYYY-MM-DD>/code/<project>/`).

### 2.7d — Generalize code highlights (business-agnostic patterns)

Code highlights should read as reusable patterns for any business type, not as artifacts
of one company or domain. Brand names, company initialisms, and domain-role wording tie
a pattern to a single business — generalize them. Ask once per project, on the first
confirm prompt: "Generalize into business-agnostic patterns?" If yes, apply the
generalization below to every topic from that project before writing, and show a
`Generalize: yes (internal-app)` line in each confirm block so the generalized preview
is what the user approves.

1. **Titles/filenames**: drop company- and domain-identifying words, keep generic pattern
   wording (e.g. "Group payment email dispatch" → "Group email dispatch",
   "Per-merchant embed snippet" → "Per-client embed snippet"). Renames must update
   `INDEX.md` lines, `## See also` links, and JSON `id` / `path` / `see_also` to match.
2. **Project label + provenance**: `**Project**: <project>` → `**Project**: internal-app`;
   `Source: inbox/code/<project>` → `Source: inbox/code/internal-app` (identical string
   in JSON `source` and the footer).
3. **Brand literals in code**: default slugs, company domains, company emails → neutral
   placeholders (`"petco"` → `"example"`, `@petco.com` → `@example.com`). Class
   names, file paths, third-party vendor names, and exact values stay untouched.
4. **Proprietary namespaces, prefixes, and suffixes**: eliminate them. Rename to generic
   functional names where the affix is pure branding (e.g. `window._pc` →
   `window._app`, `pc_tracker` → `tracker`), or to neutral initials where a namespace
   is structurally required (e.g. `PCO` → `EX`). Apply the rename identically in the
   `.md` and the `.json`, so chunks remain verbatim substrings of the body. The result
   is a clean capture with no company brand and nothing product-specific left in
   identifiers.
5. **Prose**: swap company- and domain-specific wording for generic equivalents
   ("payment params" → "checkout params", "payout rail" → "destination rail",
   "merchants paste" → "clients paste", "per-merchant" → "per-client"); never change
   the meaning of the pattern. Code identifiers and class names stay as they are.

Verification after generalization (all must pass): JSON parses; `id` / `path` / `title`
match the `.md`; every chunk is a verbatim substring of the body; a case-sensitive
sweep for each replaced token across the `.md`, the `.json`, and the `INDEX.md` line
returns zero hits. Re-run the sweep after any follow-up edit — a stale chunk is a
silent desync between prose and index data.

Generalization is the single sanctioned exception to "code is verbatim" (2.7b); it is
always previewed before Write, never applied silently afterwards.

---

## Step 3 — Progress & summary

After each source file, print `[<done>/<total> files done]`.

When the loop is complete, print a summary:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Done. Inbox processed.

  Files created:
    decisions/             : N
    captures/numbers/      : N
    captures/observations/ : N
    captures/patterns/     : N
    projects/              : N
    notes/                 : N
    notes/papers/          : N
    notes/recipies/        : N
  JSON companions          : N   (paired with the files above)
  Topics skipped           : N
  Sources archived         : N
  Sources kept in inbox (all-skipped / write failed): N
  log.md entries appended  : N
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

If no files were written at all, say so, note that no `.json` companions were written
either, and remind the user the inbox is untouched.

---

## Categorization heuristics

Route each topic to exactly one destination based on what the content *is*, not where it
came from:

| Content signal                                                          | Route to                  |
| ----------------------------------------------------------------------- | ------------------------- |
| A choice between alternatives, with rationale / trade-offs (ADR-style)  | `decisions/`              |
| Metrics, quotas, figures, benchmarks, capacity limits, exact numbers    | `captures/numbers/`       |
| A factual finding about how something behaves or works (observed)       | `captures/observations/`  |
| A recurring approach, technique, best-practice, "how we do X"           | `captures/patterns/`      |
| A foundational principle, law, mental model, or definition             | `captures/concepts/`      |
| Academic paper, preprint, or technical report (from `inbox/papers/`)    | `notes/papers/`           |
| A recipe: ingredient list + preparation steps for a dish, bake, drink  | `notes/recipies/`         |
| A remarkable code snippet, design pattern, or in-code architectural decision (from `inbox/code/`) | `projects/<project>/` by default; promote reusable techniques to `captures/patterns/`, trade-offs to `decisions/` |
| Tied to a named project or initiative (and not a decision)              | `projects/<project>/`     |
| General reference, explanation, how-to (the default catch-all)          | `notes/`                  |

`captures/` subfolder definitions:

- **numbers/** — quantitative facts: metrics, quotas, limits, benchmarks, sizes.
- **observations/** — qualitative findings: behaviors, states, "we noticed that …".
- **patterns/** — reusable approaches: techniques, conventions, "how we handle …".
- **concepts/** — foundational principles, laws, mental models, definitions.

Precedence when a topic fits more than one row:

```
decisions/  >  projects/  >  captures/*  >  notes/
```

That is: a decision wins even if it mentions a project; a project-scoped non-decision
beats a generic capture; `notes/` is always the fallback. Papers from `inbox/papers/`
default to `notes/papers/` regardless of precedence (they are not decisions, projects,
or generic captures). Recipes likewise always file under `notes/recipies/` regardless
of precedence (Step 2.6). Code highlights default to `projects/<project>/` unless the
technique is genuinely reusable (→ `captures/patterns/`) or a trade-off decision
(→ `decisions/`); see Step 2.7c.

If you cannot confidently route a topic, default to `notes/` and say so in the rationale
so the user can recategorize.

---

## Normalization rules

The body of every output file must follow the KB conventions (`AGENTS.md`):

- First line is a `# Title` heading matching the proposed title.
- One topic per file.
- Filenames are kebab-case.
- Language: keep English content as-is; translate non-English content to English.
- Cross-references: if the source references other KB topics, add a `## See also` section before the provenance footer.

Content shaping:

- Distill Q&A exchanges into declarative statements — keep the answer, drop the question
  chatter.
- Preserve **verbatim**: code blocks, shell commands, URLs, config snippets, exact values,
  identifiers.
- **Drop**: greetings, pleasantries, "as an AI", disclaimers, meta-commentary, redundant
  back-and-forth, and unresolved chitchat.
- A topic that is entirely unresolved questions with no takeaway is **skipped**, not filed.

**Papers**: papers from `inbox/papers/` follow the format defined in Step 2.5
(`# Title`, `## Abstract`, `## Findings`, `## Numbers`, `## Conclusion`,
`## See also`). If the abstract or conclusion is not found by the subagent,
omit that section entirely — do not write placeholder text in the body.
The `## Numbers` section uses a markdown table with columns `| Metric | Value |
Context |`. If no numbers are found, omit the section.

**Recipes**: recipes follow the format defined in Step 2.6 (`# Title`, short
description, metadata line, `## Ingredients`, `## Steps`, optional
`## Notes & tips`, `## See also`). Omit the metadata line and the `## Notes & tips`
section when the source does not support them — never invent times, yields,
temperatures, or quantities.

**Code**: code highlights from `inbox/code/` follow the format defined in Step 2.7b
(`# Title`, 1–2 sentence technical why-keep, `**Project** · **Stack** · **Where**` line,
`## Code` verbatim snippet with language tag, `## Why it matters`, `## See also`).
Never write product/feature summaries. Code is always verbatim — never paraphrase or
invent. `**Where**` cites the exact relative path with `:line` when known.

Provenance footer: append a single line at the end of every written file:

```
> Source: <source path> · processed <YYYY-MM-DD>
```

This survives the source being archived under `raw/processed/` and keeps the note
traceable to the preserved original.

### Structured companion (JSON)

Every written `.md` is paired with a sibling `.json` of the same basename. The JSON is the
data a RAG indexer reads; it is model-agnostic (no embeddings here — the indexer chooses
the embedder). Schema (field order is fixed so re-runs produce stable diffs):

```json
{
  "id": "<destination path without extension, e.g. captures/numbers/foo>",
  "path": "<destination .md path, e.g. captures/numbers/foo.md>",
  "title": "<the # Title, verbatim>",
  "category": "<full destination dir, e.g. captures/numbers>",
  "type": "<decisions|numbers|observations|patterns|concepts|projects|recipes|notes>",
  "summary": "<one-paragraph retrieval-tuned abstract from the subagent>",
  "keywords": ["<3–10 lowercase terms>"],
  "entities": ["<proper nouns / identifiers, verbatim>"],
  "see_also": ["<relative .md paths from See also, no link text>"],
  "source": "<original inbox path, matches the provenance footer>",
  "processed_at": "<YYYY-MM-DD, matches the provenance footer>",
  "chunks": [
    {
      "section": "<H2 heading text, or empty string for a single-chunk body>",
      "content": "<section body verbatim, including the ## line>"
    }
  ],
  "abstract": "<extracted abstract verbatim, or null>",
  "conclusion": "<extracted conclusion verbatim, or null>",
  "numbers": [
    {
      "metric": "<what was measured>",
      "value": "<exact value>",
      "context": "<short description of significance>"
    }
  ],
  "servings": "<yield verbatim, e.g. \"4 servings\", or null>",
  "prep_time": "<verbatim, e.g. \"15 min\", or null>",
  "cook_time": "<verbatim, e.g. \"30 min\", or null>",
  "ingredients": [
    {
      "group": "<component name, e.g. \"For the sauce\", or null>",
      "quantity": "<metric quantity, e.g. \"30\">",
      "unit": "<metric unit: g, kg, ml, l, ...>",
      "original": "<source quantity + unit verbatim, e.g. \"2 tbsp\", or null when already metric or unconvertible>",
      "item": "<e.g. \"olive oil\">",
      "preparation": "<e.g. \"finely diced\", or null>"
    }
  ],
  "steps": [
    {
      "number": 1,
      "instruction": "<step text exactly as written in the body>"
    }
  ]
}
```

Notes:

- `see_also` is an array of relative paths (relative to the `.md` location) with no link
  text. If the markdown has no `## See also` section, emit an empty array.
- `id` is the `path` with its extension removed. It is stable only as long as the path is
  unchanged; treat renames as a new id (the indexer can re-key on `path`).
- The `## See also` section and the provenance footer are **excluded** from `chunks` —
  they are metadata, not retrievable content.
- Chunk bodies preserve code blocks, tables, and exact values verbatim.
- **Paper-only fields**: `abstract`, `conclusion`, and `numbers` are present only when the
  source is from `inbox/papers/`. For all other sources, emit `null`, `null`, and `[]`
  respectively (or omit the keys — indexers treat missing and null the same). Split-off
  number entries in `captures/numbers/` do *not* carry these fields.
- **Recipe-only fields**: `servings`, `prep_time`, `cook_time`, `ingredients`, and `steps`
  are present only when the source is a recipe (Step 2.6). For all other sources, emit
  `null`, `null`, `null`, `[]`, and `[]` respectively (or omit the keys). Fields the
  source does not state are `null` — never guessed. Inside `ingredients`, `quantity` and
  `unit` are always metric; `original` preserves the source's own quantity + unit
  verbatim (`null` when the source is already metric or the phrasing is unconvertible).

---

## Source-archive rule (never delete)

The inbox is a transient queue, but its files are the immutable raw evidence behind
the wiki. **Never delete an inbox source.** After a source has been fully processed
(every topic either written or explicitly skipped), archive it by moving it under
`raw/processed/<YYYY-MM-DD>/<path relative to inbox/>` — e.g.
`inbox/articles/foo.md` → `raw/processed/2026-12-14/articles/foo.md`, and
`inbox/code/<project>/` → `raw/processed/2026-12-14/code/<project>/`. Create parent
directories with `mkdir -p`. On collision, suffix `-2`, `-3`, … (before the extension
for files) — never overwrite an archived copy.

- **Archive** if at least one topic from it was written.
- **Archive** skip-no-content files (empty / pure-noise) and skip-no-content code
  projects (boilerplate-only repos with nothing remarkable) too — they were handled,
  and archiving keeps the queue moving without destroying the original.
- **Retain in `inbox/`** if the user skipped every topic (they likely want to
  revisit), or if a `.json` write failed after the `.md` succeeded (retry). Print a
  note that it was retained and why.

`raw/processed/` is a local archive: it is gitignored (it holds large PDFs, media,
and code dumps that must not be committed). The preserved original still lives on
disk at the archived path, which `scripts/lint` resolves when checking each note's
`source` field.

List every archived and retained source in the final summary.

---

## Log

After the archive/retain step for a source, append one entry to the repo-root
`log.md` (append-only; never rewrite past entries — format defined in `AGENTS.md`):

```markdown
## [YYYY-MM-DD] ingest | <inbox source path>
- Wrote: <destination .md path> (+ json)
- Archived: raw/processed/<YYYY-MM-DD>/<path relative to inbox/>
```

One `Wrote:` bullet per written topic. If no topic was written, say so
(`- Wrote: nothing (skip-no-content)`) and record `Retained: inbox/<path> (reason)`
instead of the `Archived:` line when the source stays in the inbox. Code projects
log one entry per project, with the project directory as the source path.

---

## Edge cases

- **Non-markdown source** (`.txt`, extensionless): read it, still write the output as `.md`.
- **Very large file**: segment topic-by-topic; do not truncate a topic's preserved code/values.
- **Binary or unreadable file**: skip with a warning, leave it in `inbox/` (do not archive).
- **Filename collision**: suffix `-2`, `-3`, … never overwrite an existing file.
- **Destination directory missing** (e.g. `projects/new-thing/`): `mkdir -p` it first.
- **Empty inbox**: report and stop; do not error.
- **JSON write fails after `.md` write**: leave the `.md` in place, warn that the
  companion is missing, keep the source file (so the run can be retried), and continue.
- **`.md` exists but `.json` missing (or vice versa)** on a re-run: still apply the
  collision rule to the `.md`; if the user chooses Write, sync the missing half of the
  pair. If the user skips, leave the orphan half untouched and warn.
- **Re-processed source**: if the resulting `.md` path collides and is skipped, no `.json`
  is written either — the pair is atomic.
- **INDEX.md write fails after `.md` + `.json` succeed**: leave prose and JSON in place,
  warn that the index line is missing, and continue — the next `/consolidate` run can
  repair the index line.
- **Paper with no abstract or conclusion**: omit the missing sections from the body and
  JSON. The subagent returns `null` for that field. The body and JSON are still valid.
- **Recipe missing times, yield, or quantities**: omit the metadata line from the body
  and emit `null` for the unknown JSON fields. Vague source phrasing ("a knob of butter")
  is preserved verbatim — never invented, never converted.
- **Imperial-only source**: convert every numeric quantity to metric and keep the
  original in parentheses (body) and in `original` (JSON). Ambiguous volume units are
  converted as US customary (1 cup = 240 ml); the preserved original means nothing is
  lost if the user prefers another convention.
- **Video recipe narration jumps around**: rebuild the steps in actual cooking order;
  fold asides, sponsor segues, and taste-testing chatter out of the steps.
- **Video file fails to transcribe** (no audio track, corrupt container, whisper
  confidence too low): the preprocessor keeps the source, prints a warning, and moves
  on. The next process-inbox run will retry it.
- **Code project is huge (monorepo, vendored deps):** rely on the explore subagent's map;
  sample entry points, `README` for layout only (never for product copy), and top-ranked
  files by centrality. Do not dump full files — trim to the highlight.
- **Code project is boilerplate-only:** mark skip-no-content, archive per source-archive rule.
- **Binary or generated code in inbox/code/:** skip with a warning, do not fail the whole
  project for one bad file — only fail the topic, not the project.
- **whisper-cli or ffmpeg install fails** (no sudo, unsupported distro, no network):
  the preprocessor aborts with install instructions. No source files are touched.

---

## What this skill does NOT do

- Does not modify or move files already sitting in the categorized directories — only
  writes new files, updates the destination's `captures/*/INDEX.md` one-liner, appends
  to `log.md`, and archives processed inbox sources under `raw/processed/<date>/`
  (never deletes them; retains them in `inbox/` when every topic was skipped or a
  write failed).
- Does not push to git or commit; the user commits when they choose.
- Does not translate English content; translates non-English content to English.
- Does not invent recipe times, temperatures, yields, or quantities that the source does
  not state. Deterministic metric conversion of stated values is expected, not
  invention — but unconvertible phrasing stays verbatim.
- Does not describe product functionality or features for code projects — only code
  highlights (snippets, patterns, architectural decisions) per Step 2.7. Never invents
  or paraphrases code, except the previewed business-agnostic generalization in 2.7d.
- Does not auto-write without confirmation — every topic is shown first.
- Does not touch `.keep` files or dotfiles.
- Does not generate embeddings — the JSON stays model-agnostic. A separate indexer reads
  `**/*.json` and chooses the embedder.

---

## Example invocations

```
/process-inbox
/process-inbox chats
/process-inbox agents
/process-inbox articles
/process-inbox papers
/process-inbox video
/process-inbox code
/process-inbox code/my-api
/process-inbox 2026-07-02-standup.md
process inbox
triage inbox
process papers
process video
process code
transcribe inbox videos
```
