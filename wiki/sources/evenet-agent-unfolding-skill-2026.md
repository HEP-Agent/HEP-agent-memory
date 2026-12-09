---
title: "evenet-agent result-synthesizer skill: Unfolding (RooUnfold)"
type: source
tags: [agents, unfolding, roounfold, procedural-memory, skill, methods, evenet, automation]
created: 2026-11-30
updated: 2026-11-30
author: Yue Xu
published: 2026-09-02 (file last changed in commit 7e3682f; retrieved at origin/main 35e501c on 2026-11-30)
url: https://github.com/xuyue1231/evenet-agent/blob/main/agent-resources/result-synthesizer/unfolding.md
raw: raw/2026-09-xu-evenet-agent-unfolding-skill.md
confidence: high
---

# evenet-agent result-synthesizer skill: Unfolding (RooUnfold)

**One-line:** A short resource file that the [[evenet-agent]] pipeline's `result-synthesizer` agent reads whenever a plan unfolds a reco-level distribution to truth level. It is that pipeline's own procedural memory for [[unfolding]], written as rules rather than measured results. It is the first source in this wiki that is written *for an agent*, not about physics or ML.

## Key claims
The file has four sections. All claims below are per [[evenet-agent-unfolding-skill-2026]].

**§1 Response matrix**
- **Fill/Miss/Fake by validity.** Every event with a valid truth value enters the response matrix: `Fill(reco, truth, w)` if reco is also valid, otherwise `Miss(truth, w)`. A valid reco value with no truth counterpart is a `Fake`. The file says to check whether that case can occur rather than assume it cannot.
- **Test validity with `isnan()`, never `!= nan`.** `x != float('nan')` is always `True`, which "silently makes any `Miss()`/`Fake()` branch gated on them unreachable". This is the same defect as `unfold.py:61-63` in [[evenet-tt2l-qc-study-code-2026]].
- **Never build the response only from events that pass both the fiducial cut and the truth-region cut.** The file's reason is that `Miss` carries the acceptance correction, and without it the response is "statistically starved".
- **Bin across the full range, then slice.** Bin truth and reco together across the whole range, as the observable × a few wide windows of the truth-region variable. Unfold once, then read out only the target window (example: m_tt < 400 GeV). Do not pre-cut to the window. This is the same 2D→1D flattening the released code uses (see [[unfolding]]).
- **Checks before trusting a result.** Every unfolded value is within its physical bound, no bin is negative, and a closure check passes. Closure is plotted per bin for every variable.

**§2 Truth side**
- **Use genuine truth particles.** Truth 4-vectors must come from real truth particles: never the model's predictions, never reco objects matched via `assignments-mask` / `assignments-indices`. A match is a reco-level quantity with its own inefficiency.
- **How truth particles get through the pipeline.** They travel as pass-through fields: named in the plan's `extra_save` list, written by `data-converter` as parquet columns, and carried unchanged by `fine-tuner` / `predictor` into the prediction `.pt`.
- **One array-valued field per particle** (`[pt, eta, phi, mass]` plus `pdgId` if needed), not one field per component. The file says array columns survive Ray's `iter_torch_batches` collate step, while a string-typed column can crash it.
- **Reuse truth particles the input already carries** rather than re-deriving them from the generator record. If you must derive them, cross-check against an independent reference sample, because "an independently-derived truth extraction can silently diverge from a reference one even when both run without error".
- **List the truth particles up front.** `physics-planner`'s `extra_save` list (its "Step 16") must name every truth particle the `Fill`/`Miss` truth side and the closure plots will need.

**§3 Verification plots**
1. Unfolded vs truth, per bin, for every variable.
2. Mean ± uncertainty for truth vs unfolded, all variables in one plot. This catches a small mean shift that a shape overlay hides.
3. For a derived scalar such as `D = |C_11+C_22| − C_33`, report three values side by side: the **truth-direct** value, the **raw reco** value and the **unfolded** value, each with its event count and uncertainty. "A correct unfold should land close to the truth-direct value."

**§4 Statistical uncertainty**
- **Analytic, not toys.** Use `Hunfold(2)` (`kCovariance`) for stat-only analytic propagation. The file lists the full `ErrorTreatment` enum: `kNoError=0`, `kErrors=1`, `kCovariance=2`, `kErrorsToys=3`, `kCovToys=4`.
- **Per-bin errors to a bin-weighted mean** (for example C_ij = −9⟨cos θ_i cos θ_j⟩): variance = Σ ((x_i − mean)/N)² σ_i².
- **Derived observable from several parameters:** quadrature sum of partial derivatives. For D, `D_err = sqrt(C11_err² + C22_err² + C33_err²)`. The file says this is valid when each parameter "was unfolded as its own independent 1D histogram". A genuine multi-dimensional unfold needs the full covariance, and the result must say which case applies.

## Entities
[[evenet-agent]] · [[root-roofit]] · [[evenet]]

## Concepts
[[unfolding]] · [[spin-correlation-matrix]] · [[ml-in-hep-analysis]]

## Automation surface
This source *is* automation, so the section records what the rules cover and what they leave to the agent.
- **Already encoded as rules:**
  - Fill/Miss/Fake logic and the NaN test.
  - Full-range joint binning.
  - The truth-particle plumbing through four named pipeline stages.
  - Three named verification plots.
  - Analytic error propagation formulas.
- **Not encoded at all:**
  - **Choice of regulariser, iteration count or SVD *k*, and any stability sweep over them.** The file names `RooUnfoldSVD` / `RooUnfoldBayes` but gives no guidance on their knobs.
  - **Whether the response matrix comes from a sample independent of the one being unfolded.**

  The first gap matches the released code, where *k* = 5 is an uncommented constant ([[evenet-tt2l-qc-study-code-2026]]). So the missing stability sweep is absent at the instruction level as well as in code *(inference)*.
- **Machine-accessible:** the file is a public markdown file in a GitHub repo. The pipeline's other resource files sit beside it under `agent-resources/` (not ingested).

## Notable data
| Item | Value | Context |
|---|---|---|
| `ErrorTreatment` enum | 0 none · 1 diagonal · 2 full covariance · 3/4 toys | §4; the file prescribes 2 |
| Stat propagation to a bin-weighted mean | var = Σ ((x_i − mean)/N)² σ_i² | §4; uses per-bin σ_i only |
| D uncertainty | quadrature of C11, C22, C33 errors, all partials ±1 | §4; assumes uncorrelated inputs |
| Pipeline stages named | physics-planner, data-converter, fine-tuner, predictor, result-synthesizer | §2 |

No measured physics values. m_tt < 400 GeV appears only as an example window.

## Figures
**None.** The source is a markdown resource file copied verbatim from GitHub, not a PDF. There is nothing to render and no `assets:` prefix.

## Not extracted
- The rest of `evenet-agent/agent-resources/`, including the other `result-synthesizer` resources and the `physics-planner` prompt that "Step 16" refers to. Only this one file is in `raw/`.
- The commit history of this file. Which version the runs in `wiki/episodes/` actually read is unknown *(gap)*. The episodes record the pipeline SHA in frontmatter where it was available.

## Contradictions / tensions
1. **Closure against truth as a correctness check vs the pinning effect.**
   - *This file:* "A correct unfold should land close to the truth-direct value", and a closure check is a gate before trusting the result.
   - *The wiki:* when the response matrix is built from the same events it unfolds, closeness to truth is guaranteed by construction and validates nothing. [[P-005]] and [[P-016]] say to report such a result as a projection.
   - The file's three-way table is the same display [[P-016]] asks for. The two disagree on how to read it: the file reads agreement with truth as success; the playbook reads agreement far closer than to reco as a red flag. The file never asks whether the response sample is independent.
2. **Quadrature for D.**
   - *This file:* separately unfolded 1D parameters have "negligible correlation", so quadrature is valid.
   - *[[P-009]]:* parameters unfolded from the same events in the same pass are correlated, so quadrature is a **lower bound**.
   - Separate unfolds of different variables still share their events, so separate histograms do not make them statistically independent *(inference)*. The released code unfolds each of the 15 parameters separately ([[evenet-tt2l-qc-study-code-2026]]), so this is the regime where the two sources disagree.
3. **What the `!= nan` bug costs.**
   - *This file:* the bug makes the `Miss()` branch unreachable, and `Miss` is what carries the acceptance correction.
   - *The wiki:* for the released code's pattern, the fall-through call `Fill(NaN, truth, w)` sends the entry to the x-overflow while still filling `Htruth`, which is what `Miss()` does. See [[unfolding]].
   - The file's rule is still right: `isnan()` is correct, and dropping truth-valid events altogether *would* lose acceptance. Only its stated consequence of the comparison bug is too strong for the case measured.
4. **Covariance requested, then partly discarded** *(inference)*. §4 asks for `Hunfold(2)` (full covariance) but propagates to the mean with per-bin σ_i only. That drops the bin-to-bin correlations that unfolding introduces (see [[unfolding]]). This is a second place, inside one histogram, where the prescribed uncertainty would be a lower bound.

## Open questions
- Should the playbook's unfolding rules (P-005, P-009, P-016, P-017) flow back into this file, or should this file defer to the playbook? Today the pipeline holds procedural memory in two places that disagree (see [[evenet-agent]]).
- Does `Fake` ever occur in the tt2l pipeline? The file says to check, and no episode records doing so.
