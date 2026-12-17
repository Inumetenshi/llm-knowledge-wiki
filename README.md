# LLM Knowledge Wiki

A working implementation of Andrej Karpathy's **LLM Wiki** pattern: knowledge is *compiled once and kept current*, not re-derived from raw sources on every question. An AI assistant maintains the wiki as part of its normal work — filing new facts, updating synthesis pages, and running periodic lint passes for contradictions and stale claims.

## The three layers

1. **Raw sources** (immutable) — daily notes, run logs, research files. Read, never edited by wiki work.
2. **The compiled layer** — a curated long-term memory file plus one topic file per domain. This is where facts live; one fact, one home.
3. **This wiki** — the navigation and health layer: an index across everything, an append-only log, and synthesis pages that span domains.

## Files

- `SCHEMA.md` — the full schema: layer definitions, and the **Ingest / Query / Lint** operations the assistant follows.
- `index.md` — template catalog; read first when a question spans domains.
- `log.md` — template activity log (grep-friendly entry format).
- `pages/open-loops.md` — template for the cross-domain open-loops page: decisions, deadlines, and unreconciled items in one place.

## Getting started

Copy the templates, point the paths in `SCHEMA.md` and `index.md` at your own memory/topic files, and have your assistant run the Ingest operation whenever a new fact lands and a Lint pass whenever a contradiction surfaces.
