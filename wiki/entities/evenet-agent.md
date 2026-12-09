---
title: evenet-agent
type: entity
kind: framework
tags: [agents, pipeline, evenet, procedural-memory, consumer]
created: 2026-11-30
updated: 2026-11-30
sources: [evenet-agent-unfolding-skill-2026]
confidence: medium
---

# evenet-agent

**What it is:** A multi-agent pipeline that plans and runs [[evenet]] fine-tune-and-analyse jobs. It is the consumer this wiki serves, and its runs are the ones recorded as `wiki/episodes/`.

## Summary
The pipeline splits an analysis across named sub-agents. Their behaviour is shaped by resource files under `agent-resources/` in its GitHub repository (per [[evenet-agent-unfolding-skill-2026]]). Its `physics-planner` reads this wiki through `tools/wiki-context` before writing a plan (per `CLAUDE.md`, `## Consumers`). Its completed runs can be reflected into episode pages under `wiki/episodes/`; none are included in this release.

## Key facts
- **Stages named in its resources:**
  - `physics-planner` writes the plan, including an `extra_save` field list in its "Step 16".
  - `data-converter` writes parquet.
  - `fine-tuner` and `predictor` produce the prediction `.pt`.
  - `result-synthesizer` does the analysis, including unfolding.

  (per [[evenet-agent-unfolding-skill-2026]])
- **Two homes for procedural memory.** The pipeline carries its own rules: `agent-resources/result-synthesizer/unfolding.md`, last changed 2026-09-02. This wiki's [[playbook]] is a second rule set, read in full at plan time. On unfolding they overlap and in places disagree:
  - whether closure against truth validates an unfold (cf. [[P-005]], [[P-016]])
  - whether separately unfolded parameters can be added in quadrature (cf. [[P-009]])

  See [[evenet-agent-unfolding-skill-2026]] § Contradictions.
- The skill's rules are read by `result-synthesizer`, while the playbook is read by `physics-planner`. A planner that follows [[P-016]] and a synthesizer that follows the skill could therefore produce the same three-way table and read it in opposite ways *(inference)*.

## Relationships
- **Drives** [[evenet]] (fine-tuning, prediction)
- **Uses** [[root-roofit]] (RooUnfold, for [[unfolding]])
- **Reads** this wiki: [[playbook]], semantic pages
- **Produces** episodes and recipes

## Timeline
| Date | Event | Source |
|---|---|---|
| 2026-09-02 | `unfolding.md` resource last changed (commit 7e3682f) | [[evenet-agent-unfolding-skill-2026]] |

## Open questions
- The other `agent-resources/` files have not been ingested.
