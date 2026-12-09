---
title: How to benchmark an agent-memory contribution in HEP
type: question
status: answered
tags: [agents, memory, evals, benchmarking, methods, hep]
created: 2026-08-23
updated: 2026-08-23
sources: [atlas-higgs-run2-combination-2022]
confidence: low
---

# How do I benchmark an agentic-AI-for-HEP paper whose novelty is agent memory?

> **Provenance warning.** The wiki has **zero methods-side sources** ([[overview]]). Everything here
> about eval design is `(unsourced — inference)`: standard ML-evaluation practice, not a claim any
> ingested source makes. Only the HEP task substrate is sourced, via
> [[atlas-higgs-run2-combination-2022]], [[systematic-uncertainty-dominance]] and [[hepdata]].
> Named external benchmarks/frameworks below are **unverified from within this wiki** — check each
> one exists and is current before citing it. *(gap: no source on agent-memory evaluation)*

## Short answer
The novelty is memory, so the primary result must be a **memory ablation ladder on one fixed
agent scaffold** — not your agent versus other people's agents. Everything (base model, tools,
prompts, seeds, token budget) is held constant; only the memory component moves. The headline plot
is **performance vs. episode index** (does the agent get better as memory accumulates?) plotted
against a **cost-matched long-context baseline**, because the first reviewer question is always
"why isn't a large context window enough?"

## 1. The baseline ladder (this is the experiment)
| Arm | What it tests | Why reviewers demand it |
|---|---|---|
| No memory (stateless per episode) | floor | trivially required |
| **Full-context / append-everything** | is memory *management* needed at all? | **the arm most often missing; kills papers** |
| Rolling summary / recursive summarization | is your structure better than compression? | cheap, strong, common |
| Naive RAG over past transcripts (top-k embedding) | is your structure better than retrieval? | the default in the wild |
| Existing memory framework (e.g. MemGPT/Letta, Mem0, A-MEM, reflection-style) | external comparability | *(verify names/versions)* |
| **Your memory** | the contribution | — |
| Oracle memory (hand-curated notes) | ceiling; shows headroom left | frames the gap honestly |

Rules: identical base model, tools, scaffold, seeds. Report **cost-matched** — a memory system that
merely spends more tokens is not a contribution. The right figure is a **Pareto curve of task score
vs. tokens/$**, not a bar chart.

## 2. Task suite — memory only matters if tasks are sequential
Memory is unmeasurable in single-shot tasks. Every task family must be **multi-episode**, where
something learned in episode *i* is required in episode *j*. HEP-native candidates, grounded in what
the wiki knows:

| Family | Ground truth | Memory carries | Source |
|---|---|---|---|
| Reproduce a published fit from public likelihoods | published numbers: global μ = 1.05 ± 0.06, κ_V = 1.035 ± 0.031 | dataset/unit conventions, prior quirks, workspace layout | [[atlas-higgs-run2-combination-2022]], [[root-roofit]] |
| **Nuisance-parameter correlation bookkeeping** | the paper's own scheme: >2,600 sources across ~20 analyses; lumi/reco/calibration correlated, background-modelling and MC-stats not | which uncertainty is correlated where, and *why* | [[systematic-uncertainty-dominance]] |
| Retrieve + reconcile results across records | HEPData DOI 10.17182/hepdata.130266 | record structure, past extraction failures | [[hepdata]] |
| Cross-collaboration consistency | ATLAS vs the CMS companion paper | what was already checked and concluded | [[cms-experiment]] |
| Long-running framework debugging | test passes / fit converges | fixes for recurring failures | [[root-roofit]] |

The correlation-scheme family is the strongest: it is verifiable, genuinely long-horizon, exists at a
scale no context window absorbs comfortably, and is the wiki's own thesis about where the bottleneck
is ([[synthesis]]). Note the reproduction ceiling: configuration and post-processing code is
"available upon request", so full re-execution is blocked — see [[hepdata]]. Prefer open
likelihood/statistics substrates over collaboration-internal ones.

## 3. Metrics
**Task level:** end-to-end success (numeric match within a stated tolerance), steps-to-success, tool
calls, tokens, $, wall-clock, and a **failure taxonomy** (wrong recall / no recall / stale recall /
correct recall then wrong reasoning).

**Memory level — this is what makes it a memory paper:**
- *Retention curve*: score vs. episode index. The slope is the headline.
- *Retrieval precision/recall* against per-episode annotations of what *should* have been recalled.
- *Causal ablation*: delete the specific memory entries a task needs → score must drop. Proves the
  memory was **used**, not merely present. Without this, a reviewer says you measured the scaffold.
- *Update correctness under contradiction*: inject a corrected value and measure overwrite vs.
  keep-both vs. ignore. A **real** instance exists: the source's Correction (doi:10.1038/s41586-022-05581-5,
  2022-12-06), currently unread by this wiki.
- *Interference / forgetting*: re-run old tasks after new domains are added.
- *Write precision & bloat*: fraction of stored entries that are correct, and that are ever read.
- *Compression efficiency*: score per KB (or per token) of retained memory.
- *Transfer*: memory built on family A, evaluated on held-out family B.
- *Poisoning robustness*: one wrong entry — does it propagate into a published number?

## 4. Statistical rigour (a HEP audience will not forgive its absence)
- **n ≥ 5 seeds per arm**; agents are stochastic and single runs mean nothing.
- Seeds are **paired** across arms → paired bootstrap CIs and paired tests; report effect size, not
  just p.
- Report **pass^k** (all k repeats correct), not only pass@1. For a physics workflow, one wrong
  number is a wrong paper; consistency is the quantity of interest.
- **Contamination**: tasks built on published papers may sit in pretraining. Mitigate with
  post-cutoff analyses, perturbed variants, or held-out numbers; report the base model's
  no-tool zero-shot score as a contamination probe.
- **LLM judges** only where no verifiable metric exists; blind the judge to the arm and validate it
  against human labels (report agreement).

## 5. Positioning
Run **one general agent-memory benchmark** (LoCoMo / LongMemEval / a tool-agent suite — *verify these
before citing*) so ML reviewers can situate the method, then present the HEP suite as the domain
contribution. Release tasks, rubrics, seeds, traces, memory dumps and costs — the reproducibility
argument this wiki makes about physics results ([[hepdata]]) applies to your own paper first.

## Objections to pre-empt
| Objection | Answer it with |
|---|---|
| "A long context window does this already." | the cost-matched full-context arm, at realistic episode counts |
| "You measured the scaffold, not the memory." | causal ablation of specific entries |
| "It only wins because it spends more tokens." | the Pareto curve |
| "Single runs, no error bars." | ≥5 paired seeds, pass^k |
| "The tasks are in pretraining." | contamination probe + post-cutoff tasks |
| "Delegating correlation schemes is unsafe." | it is a fair objection — see the counterargument in [[ml-in-hep-analysis]]; benchmark human-in-the-loop acceptance, not autonomy |

## What would change this answer
- Any real methods-side source on agent-memory evaluation. Currently zero *(gap)*.
- A source on HEP analysis preservation / RECAST-style workflows — would supply a ready-made
  reproducible task substrate.
- Confirmation of which public likelihood/statistics artefacts are actually re-executable end to end.

## Related
[[ml-in-hep-analysis]] · [[systematic-uncertainty-dominance]] · [[hepdata]] · [[root-roofit]] · [[synthesis]] · [[atlas-higgs-run2-combination-2022]]
