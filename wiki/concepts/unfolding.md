---
title: Unfolding
type: concept
tags: [hep, statistics, methods, inverse-problems, automation]
created: 2026-08-23
updated: 2026-11-30
sources: [severi-quantum-tops-entanglement-2022, evenet-foundation-model-2026, evenet-tt2l-qc-study-code-2026, atlas-same-sign-ww-jj-2024, evenet-agent-unfolding-skill-2026]
confidence: high
---

# Unfolding

**Definition:** The inverse problem of correcting a measured distribution for detector resolution, efficiency and acceptance, so that a result can be compared against a theory prediction at particle or parton level rather than at reconstructed level.

## Why it matters
Unfolding is where sensitivity goes to die. [[severi-quantum-tops-entanglement-2022]] states it plainly: "the need to compare with theoretical expectations at unfolded level introduces a significant degradation of the naively estimated sensitivity just based on the sheer statistics." Their Bell measurement fails not because the correlations are absent — they are there at parton level — but because unfolding inflates the uncertainty on the [[spin-correlation-matrix]] past the point where a ~0.15 excess over the CHSH bound is resolvable. It is a methods problem standing directly in front of a physics result, which makes it a prime target for this wiki's methods half.

## How it works
The detector response is a matrix mapping true bins to reconstructed bins. Inverting it naively amplifies statistical noise catastrophically, so every practical method regularises — trading bias for variance. Two families appear in the source, both implemented in **RooUnfold** (part of the [[root-roofit]] ecosystem):

| Method | Regularisation knob | Failure mode |
|---|---|---|
| Iterative Bayesian (D'Agostini) | number of iterations | as iterations → ∞ it converges to unregularised matrix inversion; the source sees performance degrade above ~10 |
| Singular Value Decomposition | truncation parameter *k* | too small *k* biases, too large *k* reintroduces noise |

Unfolding also **introduces bin-to-bin correlations** that must be propagated into the final uncertainty — the source does this explicitly for the entries of *C*.

## Validation as practised
The source's procedure is the field's standard: vary every knob and check the answer does not move. Iterations 3→6, bins 6→12 for iterative Bayesian; bins 6→12 and *k* = 3→5 for SVD; then cross-check that at 35.9 fb⁻¹ with [[cms-experiment]]'s published cuts the unfolded statistical uncertainties match CMS's own. Stability across that grid is the evidence offered that the result is not an artefact of the regularisation.

## Automation surface *(inference)*
That validation grid is a hyperparameter sweep with a known ground truth (parton level is available in simulation) and a cheap inner loop. Two methods × bin counts × regularisation parameters × three cut selections is exactly the search an agent could run exhaustively rather than by spot-check — and the source publishes several points on the grid, so the answers are partially checkable. See [[ml-in-hep-analysis]].

The deeper question the source does not raise: whether unfolding is needed at all. Comparing at reconstructed level, or using simulation-based inference to bypass the inversion, would sidestep the degradation entirely *(inference — no source in the wiki yet, a real gap)*.

## Where it shows up
- [[severi-quantum-tops-entanglement-2022]] — the cos θ_i cos θ̄_j distributions feeding [[spin-correlation-matrix]]
- [[cms-experiment]] — the benchmark whose unfolded uncertainties the source reproduces
- [[root-roofit]] — RooUnfold's home ecosystem

## Debates / open problems
- Different entries of *C* have unequal unfolded uncertainties, **up to a relative factor of ~2** (per [[severi-quantum-tops-entanglement-2022]], citing CMS) — so which inequality you test changes how much unfolding costs you.
- Stability under knob variation is a necessary check, not a proof of unbiasedness; the source offers no closure test against a deliberately-wrong prior *(inference)*.


## A second data point: unfolding survives the ML era (2026)

[[evenet-foundation-model-2026]] measures the same t̄t observable D as [[severi-quantum-tops-entanglement-2022]] with a foundation model, and **still unfolds** — "for each component C_ij, an unfolding procedure is applied in the invariant-mass ranges of (0, 400) GeV to mitigate detector effects." The ML is spent entirely upstream, on reconstruction (lepton–quark pairing and neutrino inference), not on removing the inversion.

The two sources therefore locate the bottleneck in different places:

| | [[severi-quantum-tops-entanglement-2022]] (2022) | [[evenet-foundation-model-2026]] (2026) |
|---|---|---|
| Stated bottleneck | unfolding degrades naive statistical sensitivity | reconstruction: pairing ambiguity + 2 invisible neutrinos |
| Remedy applied | binning / regularisation sweeps, fixed axes | pretrained [[particle-cloud-event-representation]], assignment + generative heads |
| Result on D | >5σ significance for D > 1 at 139 fb⁻¹ (stat. only) | ΔD = 1.59%, a 70% improvement on its 5.3% benchmark |

Not a contradiction — different baselines and different quoted quantities — but worth holding together, because **neither takes the third option**: simulation-based inference, or comparing at reconstructed level and skipping the inversion altogether. The 2026 methods paper had every tool needed to drop unfolding and did not. That is a stronger signal about the field's conservatism here than the 2022 paper's silence was *(inference)*.


## What the 2026 pipeline actually configured

[[evenet-tt2l-qc-study-code-2026]] is the released code behind that measurement, so the "still unfolds" line above can now be read off rather than inferred:

| Choice | [[severi-quantum-tops-entanglement-2022]] (2022) | [[evenet-tt2l-qc-study-code-2026]] (2026) |
|---|---|---|
| Method | iterative Bayesian **and** SVD, compared | SVD only (`RooUnfoldSvd`) |
| Regularisation | swept: iterations 3→6, *k* = 3→5 | **fixed at *k* = 5**, no sweep |
| Binning | swept: 6→12 bins | **fixed at 20 bins** × 4 m_tt bins, flattened to 80 |
| Correlations | bin-to-bin correlations propagated into C | uncertainties propagated one parameter at a time, treated as uncorrelated |
| Closure / cross-check | reproduces [[cms-experiment]]'s published unfolded uncertainties at matched cuts | none in the released code |

So the field's standard validation move — the knob sweep this page calls "the field's standard" — **is absent from the ML paper's pipeline**. That is not a contradiction of anything either paper claims; the 2026 paper never claimed a stability study. But it sharpens the note below: stability under knob variation is a necessary check, and here a released, reproducible, methods-community pipeline does not perform it. The regularisation choice is a module-level constant with no comment. *(inference)*

Two further details worth holding. First, the **2D→1D flattening**: rather than a 2D unfolder, the code merges variable-bin and m_tt-bin indices into a single 80-bin problem, `b = i_var + i_mtt × n_var`, unfolds that, and reshapes. Standard practice, and cheap. Second, the `RooUnfoldResponse.Miss()` branch is unreachable because of a NaN-comparison guard (per [[evenet-tt2l-qc-study-code-2026]], observed in code). **The consequence once recorded here — that the response matrix therefore carries no acceptance correction — does not follow.** `Fill(NaN, truth, w)` sends the reco entry to the overflow bin while still filling `Htruth`, which with `UseOverflow` off is precisely what `Miss()` does. The dead branch is real; the missing acceptance correction is not.

A third detail: **an unfolded uncertainty is only comparable across pipelines at matched acceptance.** The unfolded normalisation recovers the full truth integral by construction, so two analyses can quote the same unfolded central value from reco histograms that differ by an order of magnitude in entries — and it is the reco entries that set σ. When the split being analysed carries a different preselection from the one the response matrix was tuned on, the reco-to-truth integral ratio has to be quoted alongside the uncertainty. See [[P-017]].

The automation reading is unchanged and strengthened: SVD *k*, bin count, m_tt edges and method are four scalars in one file, parton truth ships in the same prediction tensor, and nobody has swept them. That is the cheapest well-posed agentic task the wiki has identified. See [[ml-in-hep-analysis]].

## A third data point: likelihood unfolding, no regulariser (2024)

[[atlas-same-sign-ww-jj-2024]] unfolds five differential distributions by **maximum-likelihood fit**. Each particle-level bin gets its own signal-strength parameter, the detector-level templates are split by true bin, and the fitted μ's scale the MC particle-level cross sections. Backgrounds and systematics are profiled in the same fit. **No regularisation is applied.**

| | Iterative / SVD (RooUnfold) | Likelihood unfolding |
|---|---|---|
| Wiki sources | [[severi-quantum-tops-entanglement-2022]], [[evenet-tt2l-qc-study-code-2026]] | [[atlas-same-sign-ww-jj-2024]] |
| Regularisation knob | iterations / *k* | none |
| Systematics | propagated after | nuisance parameters inside the fit |
| Output | unfolded spectrum + covariance | same, plus full correlation matrices on [[hepdata]] |

Why it can skip regularisation here: bins were chosen for roughly equal expected signal significance, and the analysis is statistics-dominated with 6 bins, so the inversion is well-conditioned *(inference)*. The knob-sweep validation grid this page describes as an automation target therefore does not exist for this method. What remains is a **binning** choice.

Also: signal events that pass reconstruction but fail the fiducial cuts (31% of EW SR signal) are scaled by the same μ as the bin they reconstruct in. That is a modelling assumption, not a correction.

## The agent pipeline's own unfolding rules (2026)

[[evenet-agent]] ships a resource file its `result-synthesizer` reads before any RooUnfold step ([[evenet-agent-unfolding-skill-2026]]). It encodes several of this page's findings as rules:
- **Response matrix.** Fill every truth-valid event (`Fill` if reco is valid, `Miss` if not, check for `Fake`). Test validity with `isnan()`.
- **Binning.** Bin jointly across the full range, then slice: the same flattening the released code uses.
- **Truth side.** Use real truth particles carried as `extra_save` fields, never truth-matched reco.
- **Checks.** Three verification plots, the last a truth-direct / raw-reco / unfolded table for D.
- **Uncertainty.** Analytic `Hunfold(2)` errors (per [[evenet-agent-unfolding-skill-2026]]).

What it leaves out is what this page calls the automation target. There is **no guidance on the regulariser (*k*, iterations) or on a stability sweep**, and **no question of whether the response sample is independent** of the unfolded one *(inference from absence)*.

It also disagrees with the wiki in three places (details on [[evenet-agent-unfolding-skill-2026]] § Contradictions):

| Point | Skill file | Wiki |
|---|---|---|
| Unfolded close to truth | "a correct unfold should land close to the truth-direct value" | guaranteed by construction when the response is built from the same events ([[P-005]], [[P-016]]) |
| Quadrature for D | valid if each C_ij was unfolded as its own 1D histogram | lower bound: same events, correlated parameters ([[P-009]]) |
| `!= nan` bug | makes `Miss` unreachable, and `Miss` carries acceptance | unreachable, but `Fill(NaN, truth)` already does `Miss`'s job (above) |

A fourth tension, *(inference)*: it requests the full covariance via `Hunfold(2)`, but propagates to C_ij = −9⟨…⟩ with per-bin σ only. This drops the bin-to-bin correlations noted under *How it works*.

## Related
[[spin-correlation-matrix]] · [[chsh-bell-inequality]] · [[fast-detector-simulation]] · [[root-roofit]] · [[systematic-uncertainty-dominance]] · [[ml-in-hep-analysis]] · [[evenet-foundation-model-2026]] · [[foundation-models-in-hep]] · [[evenet-tt2l-qc-study-code-2026]] · [[helicity-basis]] · [[atlas-same-sign-ww-jj-2024]] · [[profile-likelihood-ratio]] · [[evenet-agent-unfolding-skill-2026]] · [[evenet-agent]]
