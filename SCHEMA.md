# Knowledge Wiki — Schema

This wiki implements Andrej Karpathy's **LLM Wiki** pattern (gist `llm-wiki.md`, April 2026, https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) on top of the assistant's existing memory system. The pattern's core idea: knowledge is **compiled once and kept current**, not re-derived from raw sources on every question. Karpathy's gist is an "idea file" with no stated license; this schema is an original instantiation written for this setup, not a copy of the gist text.

## The three layers, mapped to this setup

1. **Raw sources (immutable — read, never edit from wiki work)**
   - Daily memory notes: `~/memory/*.md`
   - Connector data, run logs, goal hidden_files, workspace research notes
   - The cloned study repos in `~/workspace/github-learning/`

2. **The compiled layer (already exists — do not duplicate or restructure)**
   - `~/MEMORY.md` — curated long-term memory
   - `~/memory/topics/*.md` — per-domain detail files
   - `~/memory/people/*.md`, `~/memory/groups/*.md` — entity pages with INDEX.md files
   - `~/dreams/alignment/derived/ALIGNMENT_SYNTHESIS.md` — nightly synthesis

3. **This wiki (`~/workspace/knowledge-wiki/`) — the navigation and health layer the pattern adds**
   - `index.md` — one catalog across ALL of it: memory topics, people, goals, skills, and wiki pages, each with a one-line summary. Read this first when a question spans domains.
   - `log.md` — append-only chronological record of ingests, queries, and lint passes. Every entry starts with `## [YYYY-MM-DD] type | Title` so `grep "^## \[" log.md | tail -5` shows recent activity.
   - `pages/` — synthesis pages that don't belong in any single memory topic: cross-domain overviews, comparisons, and the open-loops page. A wiki page never copies a memory topic; it links to it and adds the cross-domain view.

## Operations

### Ingest (a new source, decision, or result arrives)
1. File the fact in its home layer first (daily memory note / topic file / goal entry — the existing rules own this).
2. Update any `pages/` synthesis it changes (status, numbers, contradictions).
3. Update `index.md` if a new page, topic, or entity appeared.
4. Append one line to `log.md`: `## [YYYY-MM-DD] ingest | <what changed and where>`.

### Query (a question spans domains or needs synthesis)
1. Read `index.md` first; drill into only the pages/topics it points to.
2. Answer with the source page named for each load-bearing fact.
3. If the answer itself is a reusable synthesis (a comparison, a decision rationale, a cross-domain status), file it back as a page in `pages/` and add it to `index.md` — good answers compound here instead of dying in chat history.

### Lint (periodic health check — run when asked, or when a contradiction surfaces)
Check for, and fix or flag:
- **Contradictions** between MEMORY.md, topic files, and wiki pages (newer dated evidence wins; note the correction in `log.md`).
- **Stale claims** — statuses, prices, deadlines, or counts a newer source superseded.
- **Orphan pages** — wiki pages nothing links to; link them from `index.md` or retire them.
- **Missing pages** — an entity or concept referenced in 3+ places with no page of its own.
- **Open loops** — decisions awaiting the user, deadlines inside 14 days, promises without receipts. Keep them current on `pages/open-loops.md`.
Record the pass in `log.md` with counts: checked / fixed / flagged.

## Rules
- Never edit raw sources from a wiki operation. Corrections go through the memory system's own update path.
- One fact, one home. Wiki pages synthesize and link; they never fork a second copy of a fact that lives in a topic file.
- Dates on everything. An undated status claim is a lint finding.
- Keep `index.md` under ~150 lines; split a category into its own page when it outgrows that.
