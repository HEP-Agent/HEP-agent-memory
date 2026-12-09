# agentic_AI — an LLM-maintained wiki

A personal knowledge base built on the [LLM Wiki](./llm-wiki.md) pattern: you curate sources
and ask questions; the agent reads, files, cross-references, and keeps everything consistent.

> **Clone it as a normal repository and open the agent at its root.** `CLAUDE.md` sits at the
> root and is picked up from there — nothing here needs to live in a `.claude/` directory:
> `git clone <url> agentic-wiki && cd agentic-wiki`
>
> This repo was re-rooted on 2026-09-15. It previously *was* a `.claude/` directory, which put
> the corpus inside the agent's own config namespace and left `archive/` — a declared layer —
> stranded one level above the repo root, so `CLAUDE.md` referred to it by a relative path that
> did not resolve. Only `CLAUDE.md` was ever a Claude Code convention; `wiki/`, `raw/` and
> `tools/` are plain data and shell scripts, and the pattern this repo implements is
> deliberately agent-agnostic (see [llm-wiki.md](./llm-wiki.md), which names `AGENTS.md` for
> Codex as an equivalent entry point).

## Layout

```
raw/          your sources — immutable, the agent never writes here
archive/      run artifacts from the analysis pipeline — immutable, the agent never writes here
wiki/         the agent's output: sources, entities, concepts, questions
  index.md      catalog of every page (read first)
  log.md        append-only history of every operation
  overview.md   map of the domain
  synthesis.md  current thesis + confidence
  episodes/     one page per completed pipeline run — what happened, what it cost, what failed
  recipes/      scored, reusable configurations with lineage; superseded, never deleted
  playbook.md   procedural memory: transferable rules, read in full at plan time
CLAUDE.md     the schema — how the agent must behave. The important file.
tools/        wiki-search, wiki-lint, wiki-new
```

## Using it

| Say | The agent does |
|---|---|
| `ingest raw/foo.md` | reads it, discusses takeaways, writes a source page, propagates to 5–15 pages, updates index + log |
| any domain question | reads index → pages → answers with citations; offers to file the answer under `wiki/questions/` |
| `lint the wiki` | runs `tools/wiki-lint`, then reports contradictions, stale claims, orphans, and gaps worth reading next |
| `reflect on run <path>` | reads a finished run's plan, results and logs; writes an episode page, a recipe, and playbook deltas |

## Tools

```bash
tools/wiki-search "agent" "eval"        # pages containing ANY term (OR), best match first
tools/wiki-lint                         # broken links, orphans, stale pages, un-ingested sources
tools/wiki-new concept tool-use "Tool Use"   # new page from template, dates prefilled
tools/wiki-episode episode ep-0003-foo "Title"   # new episode page
tools/wiki-episode recipe  <task> r-0003 "Title" # new recipe page
tools/playbook-apply upvote P-014 ep-0003        # vote arithmetic + decay rule
tools/playbook-apply audit                       # firewall + dead-entry check

tools/wiki-context --mode independent --task tt2l-quantum-correlation --budget 100000
                                                 # the retrieval protocol for *consuming*
                                                 # agents; see RETRIEVAL.md. Exit 3 = the
                                                 # wiki is unusable and the consumer must stop
```

## Getting started

1. Drop a source into `raw/` (Obsidian Web Clipper is a good way to get web articles in as markdown).
2. Tell the agent to ingest it.
3. Open this folder as an Obsidian vault to browse — `[[links]]` and graph view work out of the box.

Edit `CLAUDE.md` as conventions evolve; it is the contract the agent follows.
