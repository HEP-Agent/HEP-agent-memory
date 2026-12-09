# Wiki Schema — operating manual for this repo

This repo is an **LLM-maintained wiki** (pattern: `llm-wiki.md`, Karpathy).
You (the LLM) own the `wiki/` layer entirely. The human owns `raw/` and the questions.

**Domain:** **agentic AI for high-energy physics (HEP).**
Two interlocking halves — the physics (colliders, detectors, analyses, results) and the
methods (ML, automation, agents) applied to it. A source may sit squarely in one half; the
most valuable pages are the ones that bridge them. See [[ml-in-hep-analysis]] for the bridge.

---

## Layers

| Layer | Path | Who writes it | Rule |
|---|---|---|---|
| Raw sources | `raw/` | human | **Immutable.** Read, never edit, never delete. The one exception is `raw/<slug>.<block>.tsv`, which is generated: regenerate it with the command in its header, never hand-edit it. |
| Wiki | `wiki/` | LLM | You create, update, cross-link, and prune. |
| Run artifacts | `archive/`, pipeline `run/` dirs | pipeline | **Immutable.** Read, never edit. The `raw/` of the episodic layer. |
| Episodic | `wiki/episodes/`, `wiki/recipes/`, `wiki/playbook.md` | LLM (reflector) | You create and curate. Written **only after a run's result is final**. |
| Schema | `CLAUDE.md` | both | Co-evolved. Update when a convention changes. |

## Directory map

`CLAUDE.md` sits at the repository root, and every path below is relative to it — including
`archive/`, which lives *inside* the tree rather than above it. (Before 2026-09-15 this repo
was itself a `.claude/` directory, which left `archive/` one level outside the root and made
the relative path in the Layers table above a lie that episodes worked around with absolute
paths. Nothing here except `CLAUDE.md` was ever a Claude Code convention.)

```
raw/                  sources, one file per source; raw/assets/<prefix>-figN.png for figures;
                      raw/<slug>.<block>.tsv — derived numeric tables (see Ingest step 0b)
archive/              run artifacts, immutable — gitignored (~140 MB), cited by episodes
wiki/
  index.md            catalog of every page (content-oriented)
  log.md              append-only chronological record
  overview.md         the 1-page map of the whole domain — start here
  synthesis.md        the evolving thesis: what I currently believe and why
  sources/            one page per ingested source
  entities/           people, orgs, products, papers, models, frameworks
  concepts/           ideas, techniques, patterns, debates
  questions/          filed answers to queries; open questions
  episodes/           one page per completed pipeline run — the experience pool
  recipes/<task>/     scored, reusable configurations; lineage kept, never deleted
  playbook.md         procedural memory: transferable rules, read IN FULL at plan time
  _templates/         page skeletons — copy these
tools/                wiki-search, wiki-lint, wiki-new, wiki-episode, wiki-ingest-pdf, wiki-extract-tables, playbook-apply (see below)
  wiki-context        the retrieval entry point for *consuming* agents — see `## Consumers`
  retrieval-slots.tsv the query vocabulary wiki-context hands consumers; curated here
RETRIEVAL.md          the contract for agents that read this wiki (CLAUDE.md is for the one that writes it)
```

## Page conventions

- **Filenames**: `kebab-case.md`. Stable — renaming breaks links; if you must rename, fix every inbound link in the same pass.
- **Links**: wiki-style `[[page-name]]` (Obsidian-compatible, resolves by basename across folders). Link liberally; a link to a page that doesn't exist yet is a valid TODO marker.
- **Frontmatter** on every wiki page:

```yaml
---
title: Human Readable Title
type: source | entity | concept | question | episode | recipe | meta
tags: [agents, evals]
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [source-page-slug, ...]   # provenance; omit for type: source
confidence: high | medium | low     # for claims-bearing pages
---
```

- **Citations**: every non-obvious claim carries its provenance inline — `(per [[source-slug]])`. If a claim has no source, mark it `(unsourced — inference)`.
- **Figure-read numbers are a third class.** A number quoted in a source's body text and a
  number read off one of its plots do not carry the same error bar, and the wiki must not
  flatten them together. Mark the second kind `(per [[source-slug]], fig 4a — read)`. A value the
  authors state in prose may be written bare; a value you took off an axis is approximate by
  construction and every downstream page inherits that. If a figure's per-point content is
  not recoverable at all, that is a `(gap)`, not a silent omission — see `## Figures` below.
- **Contradictions**: never silently overwrite. Add a `## Contradictions` section naming both sides and their sources, and flag it in `log.md`.
- **Voice**: terse, factual, high signal-per-token. No filler, no restating the question. Tables and bullets over prose where they fit.
- **Length**: entity/concept pages stay skimmable (< ~200 lines). When one outgrows that, split and link.

## Domain convention: automation surface

Physics sources rarely talk about agents, but they describe workflows that are full of
automatable steps. Every `type: source` page in the physics half carries an
**`## Automation surface`** section recording:

- what the source says is already automated (ML classifiers, triggers, fitting frameworks)
- what is described as laborious, manual, or bottlenecked
- what artefacts are machine-accessible (HEPData records, Zenodo code, open datasets)

Mark your own extrapolations `(inference)` — the paper's authors did not make the claim.
This section is what makes the physics half feed the methods half instead of sitting inert.

## Operations

### Ingest
Trigger: "ingest raw/foo.md" or a new file appears in `raw/`.

0. **If the source came from a PDF, it must arrive with its figures.** The human produces it
   with `tools/wiki-ingest-pdf <file.pdf> <slug> --prefix <short-name>`, which writes the text
   layer *and* locates each figure by its caption, crops it to the artwork, and saves it as
   **one file per figure** — `raw/assets/<prefix>-figN.png` — linked inline above each caption.
   The prefix is the short source name and follows the established convention:
   `atlas-higgs-2022-fig1.png`, `evenet-2026-fig2.png`. Record it as `assets:` in the source
   page's frontmatter; `tools/wiki-lint` uses it to check coverage. Figures are cropped, never
   whole-page screenshots — a page render buries the plot in body text and reads far worse.
   If you are handed a PDF-derived raw file with no figure images, **stop and say so** rather
   than ingesting the text alone — that is how a whole figure's numeric content goes missing
   without anyone noticing. (This happened: the 2026-01 EveNet ingest captured the text layer
   only, so the per-mass-point sensitivities in its Fig. 2 — the benchmark's actual result —
   exist nowhere in this wiki. Only the ratios the body text happened to quote survived.)
0b. **Tables a consumer may copy values from get a derived companion.**
   `tools/wiki-extract-tables raw/<slug>.md --layout <name>` (or `wiki-ingest-pdf … --tables <name>`)
   writes `raw/<slug>.<block>.tsv`, one file per column schema (e.g. `.tables.tsv`, `.widths.tsv`).
   It is derived and script-generated. **The raw text remains the authority: if the two disagree,
   the TSV is wrong.** Each file opens with `#` header lines (raw file and its sha256, layout,
   command, date, tables covered). Every row carries `table` and `row` (1-based, as printed), so a
   value is citable as "Table III row 25". Values are copied exactly as printed: `a · 10−b` → `ae-b`,
   Unicode minus → `-`, no rounding, no interpolation. Name the files in the source page's `data:`.
   Extraction is opt-in and per-layout, because generic PDF table detection is not reliable:
   PyMuPDF's `find_tables` interleaves stacked asymmetric uncertainties (`+7.8%/−6.8%` →
   `+ −7 6. .8 8%`). A new layout is a parser function that asserts its row structure and raises on
   anything unexpected. Before relying on a new extraction, check row counts per table, at least 3
   spot checks per table against the raw text, and every value the source page already quotes.
   `tools/wiki-lint` re-parses every `raw/*.tsv` from its raw file and requires an exact match.
   (First use: [[logan-zaro-gm-h5-vbf-benchmark-2015]], whose cross-section rows span 7 lines each
   with the caption after the data. Checking the page against the TSV found two errors in numbers
   summarised by hand: a mis-rounded percentage and a maximum taken over one table instead of five.)
1. Read the source in full, then **view every figure image it links**. Not "images that
   matter" — you cannot know which matter before looking, and a caption promising numeric
   panels is exactly the case where the text is least sufficient. For each figure, record
   what is actually readable (panel structure, axis ranges, trends, values you can resolve)
   and what is not, marking read-off values per the figure-provenance rule above.
2. **Discuss takeaways with the human before writing** (default: one short paragraph of key points + what you plan to touch). Skip the check-in only if told to batch-ingest.
3. Write `wiki/sources/<slug>.md` from `_templates/source.md`, including its `## Figures`
   section: one row per figure, what it shows, what you got from it, and — where the values
   are locked inside the image — an explicit `(gap)`. An honest recorded gap is findable
   later; an unrecorded one reads as "the source didn't say."
4. Propagate: update every entity/concept page the source touches; create missing ones. A real source typically touches 5–15 pages.
5. Update `wiki/index.md`, and `wiki/synthesis.md` if the thesis moved.
6. Append to `wiki/log.md`.

**Go upstream of the PDF before settling for a figure render.** A rendered page is the last
resort, not the first. Two cheaper routes usually exist and are worth one check each:

- **The arXiv e-print tarball** (`arxiv.org/e-print/<id>`) ships the authors' original figure
  files. Vector PDFs among them keep a text layer, so axis ticks, legend entries and panel
  labels are extractable as text rather than read off pixels.
- **A companion results/plot repository.** Methods papers increasingly publish one, and it
  often contains the arrays behind the figure. For [[evenet-foundation-model-2026]] that is
  `EveNet-HEP/EveNet_Result_Plot` — which is the difference between digitising 121 grid
  points by eye and simply reading them. Note the repo on the source page either way.

If either yields real numbers, they are text-provenance, not `— read`.

### Query
Trigger: any question about the domain.

1. Read `wiki/index.md` (and `overview.md` if broad) → pick candidate pages. Use `tools/wiki-search` when the index is not enough.

   `wiki-search` is **OR**: a page matches on any term, and results are ranked by how many distinct terms hit, then by total hits. So pass every term you can think of in one call — extra terms cost nothing and only improve the ranking. (It ANDed until 2026-09-01, which meant a multi-term call could return `no matches` while the answer sat in a page matching four of the five terms.)

   **Cover every axis of the question, not just the one you find interesting.** A query about a measurement has at least: the observable, the method, *the event selection*, and the source. Searching four synonyms for the method and none for the selection returns pages that look responsive and silently omits the rest. `no matches` on a well-formed OR query is real evidence of absence; `no matches` on a narrow one is not.
2. Read those pages; drill to `raw/` only when the wiki is thin or the claim is load-bearing.
3. Answer with citations to `[[pages]]`.
4. **If the answer is durable, file it** as `wiki/questions/<slug>.md` and index it. Ask first if it's borderline. Good answers should not evaporate into chat history.
5. Log it.

### Reflect (episodic memory)
Trigger: a pipeline run has finished and its result is final. Never before.

This is the write side of the episodic layer. It is a **separate operation from ingest**, with
a different provenance layer (`archive/` and run dirs, not `raw/`) and a different output set.

1. Read the run's `plan.md`, its result artifacts, its logs, and its Slurm accounting. Numbers
   come from files, never from recollection; every numeric claim in the episode page cites the
   artifact path it came from, the same bar as `(per [[source]])`.
2. Write `wiki/episodes/<ep-NNNN-slug>.md` from `_templates/episode.md`
   (`tools/wiki-episode episode <slug> "Title"`).
3. Emit **deltas**, one at a time, never a rewrite:
   - `playbook.md`: `ADD | EDIT | UPVOTE | DOWNVOTE`. New entries start at `count: 2`;
     UPVOTE/EDIT increments, DOWNVOTE decrements, **removed at 0**. Count arithmetic is
     `tools/playbook-apply`, not eyeballed.
   - `wiki/recipes/<task>/r-NNNN.md`: `ADD | SUPERSEDE`. **Never DELETE** — a superseded or
     losing configuration is kept as a `stepping-stone`, because an archive of paths not taken
     is what keeps a search from collapsing onto one lineage.
4. Update `index.md` and append to `log.md` with verb `reflect`.

**The firewall — this is the rule the whole design rests on.** `physics-planner` reads the
playbook on every run, so anything in the playbook is present in every future plan.
Therefore: **no measured physics result may appear in `playbook.md`.** A rule may name a knob,
a check, or a habit; it may not carry a value. *"Sweep the unfolding regulariser and report the
spread"* is a playbook entry; *"k = 5 at 20x4 bins"* is a result and belongs in a recipe.
`tools/wiki-lint` enforces this mechanically; if the check ever fires, the entry is wrong, not
the check.

**What the pipeline may read, and when.** Declared as `mode:` in the plan and recorded in the
episode's frontmatter:

| mode | `physics-planner` may read |
|---|---|
| `independent` (default) | `wiki/` semantic pages + `playbook.md` entries whose `scope:` matches. Nothing else. This preserves run isolation exactly as it stands today. |
| `warm-start` | the above, plus top-k `recipes/<task>/` for the matching family, plus the **`## Failures` section only** of matching episodes. |

The asymmetry is deliberate: **failures transfer, decisions do not.** A failure is about
machinery — a mask formula that assumed a daughter was always locatable, a job flag that
silently re-splits the training set. A decision is about physics — which cut, which slot
mapping, which observable. Machinery generalises; reusing a physics decision is the leak that
run isolation exists to prevent, which is why it stays gated behind an explicitly declared mode.

**Propagation to the semantic layer is off by default.** Unlike an ingest, which touches 5–15
pages, a reflect writes only to `episodes/`, `recipes/`, `playbook.md`, `index.md` and `log.md`.
One narrow exception: a run may discover a fact about *tooling or data* — a defect in a released
implementation, a degenerate shipped file, a metadata/data disagreement — and that may propagate
to the relevant entity/concept page. A **measured physics result never may**, for the same
reason it may not enter the playbook.

### Lint
Trigger: "lint the wiki", or every ~10 ingests.

Run `tools/wiki-lint`, then reason over what it can't see:
- broken `[[links]]` and orphan pages (no inbound links)
- contradictions between pages; claims superseded by newer sources
- concepts mentioned repeatedly but with no page of their own
- stale `updated:` dates on pages whose sources have moved on
- **gaps**: what should we read next? propose 3–5 concrete sources/questions.

Report findings; fix the mechanical ones directly, ask before restructuring.

## Consumers

Other agents read this wiki — today `evenet-agent`'s `physics-planner`, which consults it
before writing an analysis plan. **The retrieval mechanism they use is defined here, not in
their prompts**: `RETRIEVAL.md` is the contract and `tools/wiki-context` is the entry point
that enforces it. A consumer runs `wiki-context`, follows the protocol block it prints, and
composes no search strategy of its own. When retrieval here improves, every consumer
inherits it without being edited.

This is the read side of the same firewall `### Reflect` builds on the write side. The mode
gate (`independent` / `warm-start`, `## Failures`-only transfer) is **enforced by
`wiki-context`**, which emits a scoped manifest — a prose instruction not to read a
directory you have also told an agent to read entirely does not hold. Before this existed,
the planner's own prompt said "read all of `wiki/` — every page", which swept in every
episode and recipe: the write-side firewall was airtight and the read side was open.

Maintaining this layer is part of maintaining the wiki:

- **A new layer or a renamed directory changes `wiki-context`'s scope lists.** A layer the
  tool does not name is a layer consumers cannot see, or one the mode gate does not cover.
- **`tools/retrieval-slots.tsv` is curated here.** Add a slot when a consumer's output
  schema grows a field this wiki can speak to; add terms when a real search missed
  something the wiki held. Consumers report their empty slots; those reports are the
  highest-yield maintenance signal this repo gets.
- **Re-calibrate the chars/token constant in `wiki-context`** if the corpus changes
  character (much more code, much more LaTeX). It was 3.65 on 2026-09-27.
- **Every page must open with a real lead sentence** — `**Definition:** …`, `**What it is:**
  …` — immediately after the `# H1`. `wiki-context --digest` extracts that line into the
  one-line-per-page index consumers use to decide what to open, so a page without one is
  invisible at choosing time even though it is present in the corpus. This is checked by
  `wiki-lint`.
- **A consumer's citation record is gold-label data.** When a plan says a page changed a
  decision, that is evidence retrieval worked; when a decisive fact turns out to have been
  reachable only in `raw/`, the summarising page is too thin and that is a lint finding.

## Logging

`wiki/log.md` is append-only. One entry per operation, newest at the bottom:

```
## [YYYY-MM-DD] ingest | Title of Source
- pages: created `a`, `b`; updated `c`, `d`
- notable: contradicts [[x]] on <point>
```

Verb is one of `ingest | query | lint | refactor | run | reflect`. Keep the `## [date] verb | title` prefix exact — it is grepped:
`grep "^## \[" wiki/log.md | tail -5`

## Hard rules

1. Never modify or delete anything in `raw/`. Sole exception: regenerating a derived `raw/<slug>.<block>.tsv`
   with the command in its own header (see Ingest step 0b).
2. Never invent a fact or a citation. Unknown is a valid wiki entry — write `TODO` or `(gap)`.
3. Never leave `index.md` or `log.md` stale after a write — same pass, not later.
4. Prefer updating an existing page over creating a near-duplicate; check `index.md` first.
5. Every new page gets at least one inbound link from an existing page. No orphans at birth.
6. Dates are absolute (`2026-08-19`), never relative.
7. Never edit `archive/` or any pipeline `run/` directory. Episodes cite them; they are raw.
8. Never write an episode before the run's result is final. A verification gate (`verified_by:`)
   is what separates memory from a diary — the same discipline that makes a skill library or an
   evolutionary archive work rather than accumulate noise.
9. No measured physics result in `playbook.md`. See the firewall under `### Reflect`.
