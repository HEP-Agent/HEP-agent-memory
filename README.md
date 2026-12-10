# HEP-agent-memory — the knowledge base of EveAgent

An LLM-maintained wiki for agentic high-energy-physics analysis, built on the
[LLM Wiki](./llm-wiki.md) pattern: physics sources are curated in `raw/`, and an agent reads
them, writes and cross-references the wiki pages, and keeps them consistent.

It is the read-only knowledge base of [EveAgent](https://github.com/HEP-Agent/EveAgent), the
agentic framework that plans and runs physics analyses with the
[EveNet](https://arxiv.org/abs/2601.17126) foundation model. EveAgent's planner reads it
through `tools/wiki-context` before writing an analysis plan; see [RETRIEVAL.md](./RETRIEVAL.md)
for the retrieval contract.

## Install

```bash
git clone https://github.com/HEP-Agent/HEP-agent-memory.git
```

- **With EveAgent:** clone it *next to* the folder you open Claude Code in (the one that holds
  EveAgent as `.claude/`), never inside it, and give its absolute path when EveAgent asks for
  the HEP wiki. See the [EveAgent README](https://github.com/HEP-Agent/EveAgent).
- **On its own:** open an agent at the root of the clone. `CLAUDE.md` at the root is the
  schema it follows; the pattern is agent-agnostic (see [llm-wiki.md](./llm-wiki.md)).

## Layout

```
raw/          sources: full-text copies of papers, released code, derived tables — immutable
wiki/         the agent's output
  index.md      catalog of every page (read first)
  log.md        append-only history of every operation
  overview.md   map of the domain
  synthesis.md  current thesis + confidence
  sources/ entities/ concepts/ questions/
  playbook.md   procedural memory: transferable rules, read in full at plan time
  episodes/     one page per completed pipeline run (empty in this release)
  recipes/      scored, reusable configurations (empty in this release)
CLAUDE.md     the schema — how the agent must behave
RETRIEVAL.md  how consuming agents read the wiki
tools/        shell tools (below)
```

This public release ships no episodes, recipes or run log. Run artifacts (`archive/`) are kept
locally and are never part of the repository. With an empty experience pool, EveAgent's
`warm-start` memory mode retrieves the same pages as `independent` until you reflect your own
runs into `wiki/episodes/` and `wiki/recipes/`.

## Using it

| Say | The agent does |
|---|---|
| `ingest raw/foo.md` | reads it, discusses takeaways, writes a source page, propagates to related pages, updates index + log |
| any domain question | reads index → pages → answers with citations; offers to file the answer under `wiki/questions/` |
| `lint the wiki` | runs `tools/wiki-lint`, then reports contradictions, stale claims, orphans and gaps |
| `reflect on run <path>` | reads a finished run's plan, results and logs; writes an episode page, a recipe and playbook deltas |

## Tools

```bash
tools/wiki-search "agent" "eval"                 # pages containing ANY term, best match first
tools/wiki-lint                                  # broken links, orphans, stale pages, un-ingested sources
tools/wiki-new concept tool-use "Tool Use"       # new page from template, dates prefilled
tools/wiki-ingest-pdf <file.pdf> <slug>          # extract a paper (text + figures) into raw/
tools/wiki-extract-tables raw/<file>.md --layout <name>  # derived TSV tables from a source
tools/wiki-episode episode ep-0001-foo "Title"   # new episode page
tools/wiki-episode recipe <task> r-0001 "Title"  # new recipe page
tools/playbook-apply audit                       # playbook firewall + dead-entry check

tools/wiki-context --mode independent --task <task-family> --budget 100000
                                                 # retrieval protocol for consuming agents;
                                                 # exit 3 = the wiki is unusable, stop
```

## License

The wiki pages, schema and tools are released under the [MIT License](./LICENSE.txt). Files
under `raw/` are copies of third-party publications and code; they remain under their
original licences and copyright, and are included for research reference.

## Contributors

- Owen Huang ([@ohuang1999](https://github.com/ohuang1999))

## Citation

If you use this knowledge base, please cite the EveAgent paper:

```bibtex
@article{Huang:2026xxx,
    author = "Huang, Owen and others",
    title = "{Agentic AI for Automated Foundation Model Analysis in HEP}",
    eprint = "XXXX.XXXXX",
    archivePrefix = "arXiv",
    primaryClass = "hep-ex",
    month = "12",
    year = "2026"
}
```
