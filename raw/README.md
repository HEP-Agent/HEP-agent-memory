# raw/

Immutable sources. The LLM reads from here and **never writes here** — except the derived `.tsv` tables described below.

- One file per source. Markdown preferred (Obsidian Web Clipper works well).
- Name files descriptively: `2026-04-anthropic-agent-skills.md`, not `article1.md`.
- Images and attachments → `raw/assets/`.
- PDFs, transcripts, notes, data files are all fine.
- `<slug>.<block>.tsv` files are the one generated thing here: numeric tables derived from
  `<slug>.md` by `tools/wiki-extract-tables`. Regenerate them with the command in their header;
  never hand-edit. The `.md` stays the authority (CLAUDE.md, Ingest step 0b).

To ingest: drop the file here and tell the agent `ingest raw/<file>`.
