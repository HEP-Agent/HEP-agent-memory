---
title: Foundation models in HEP
type: concept
tags: [ml, foundation-models, hep, pretraining, transfer-learning]
created: 2026-08-24
updated: 2026-09-02
sources: [evenet-foundation-model-2026, atlas-exotic-higgs-4b-6b-2025, evenet-tt2l-qc-study-code-2026]
confidence: medium
---

# Foundation models in HEP

**Definition:** A single large model pretrained once on broad simulated (or real) collider data, then fine-tuned into many downstream analyses — replacing the standard practice of training a bespoke model per task per analysis.

## Why it matters
HEP's default is **one model per question**: a classifier for this signal, an assignment network for that topology, a regressor for those neutrinos, each trained from scratch on its own simulated sample. That scales badly in exactly the places the field is growing — parameter scans with hundreds of mass hypotheses, low-statistics signal regions, and analyses whose simulation budget cannot cover their own phase space (per [[evenet-foundation-model-2026]]). A shared backbone amortises the representation learning across all of it and lets the field ride empirical scaling laws instead of re-paying for them per analysis.

The claim is also a **compute-economics** claim: pretraining is a 512-GPU job at [[nersc-perlmutter]] done once; fine-tuning is a 1–16 GPU job anyone can run.

## How it works
Three levels of granularity have been attempted, and the ladder matters:

| Level | Unit represented | Status |
|---|---|---|
| Object-level | a single jet | mature — jet tagging, anomaly detection, unfolding (per [[evenet-foundation-model-2026]]'s citations) |
| **Event-level** | the whole collision | "largely unexplored" before [[evenet]] |
| Analysis-level | the full inference chain | does not exist *(inference)* |

[[evenet]]'s recipe: encode the event as a [[particle-cloud-event-representation|point cloud]], pretrain with [[hybrid-pretraining-with-simulation-labels]], attach task heads, fine-tune with a reduced backbone learning rate (typically 10% of the head LR) or with frozen-backbone adapters.

## What pretraining actually buys (per [[evenet-foundation-model-2026]])

| Benefit | Evidence |
|---|---|
| **Data efficiency** | EveNet–Full at 5% of the training data beats [[spanet]] and Scratch at 100% |
| **Convergence speed** | ~3× fewer optimiser steps on the mass grid; ~10× fewer on tt̄ quantum correlations |
| **Out-of-distribution transfer** | H→aa→4b is absent from pretraining; pairing efficiency still 58% → 77% |
| **Domain transfer** | pretrained on Delphes, fine-tuned on full CMS simulation, and validated on **real collision data** |
| **Robustness to systematics** | ~5× smaller response spread under 1% JES / soft-MET shifts, no retraining |
| **Structural priors** | auxiliary assignment heads stop helping — the backbone already encodes decay cascades |

That last row is the most interesting and least expected: the *absence* of a gain from an auxiliary task is the evidence that the representation already contains it.

## Where it shows up
- [[evenet]] — event-level, the wiki's worked example
- [[spanet]] — the task-specific predecessor it benchmarks against and partly absorbs
- TabPFN — a *tabular* foundation model used as a baseline; loses by ~10% on the mass grid, showing that generic tabular pretraining is not a substitute for physics-structured pretraining (per [[evenet-foundation-model-2026]])
- [[ml-in-hep-analysis]] — what this means for the automation thesis

## Debates / open problems
- **Parameterised vs per-point fine-tuning.** The field's standard trick for mass scans — feed the hypothesis mass as an input feature — **loses** to individually fine-tuning the foundation model at each point, for EveNet and XGBoost alike (per [[evenet-foundation-model-2026]]). Stated for the bb̄WW* final state; generality unknown.
  - **Independent corroboration, and a refinement.** [[atlas-exotic-higgs-4b-6b-2025]] splits the difference in a way that suggests the right question is *which stage* to parameterise, not whether. Its **assignment** network *is* parameterised on m_a — "since the reconstruction modes depend on the boost of the a-bosons", i.e. the geometry varies smoothly with mass — while its **classifier** is a per-mass-point XGBoost BDT, the same family and the same verdict as EveNet's negative result. Two independent groups, opposite communities, converging design. *(inference — ATLAS never discusses parameter sharing as a design axis, and does not cite this literature.)*
- **The calibration barrier — arguably the real deployment blocker.** Every learned component in a published collaboration result has its efficiency measured in data on a known-answer process and enters the fit as nuisance parameters: 45 variations for DL1r b-jets, 12 eigenvectors for [[dexter|DeXTer]] (per [[atlas-exotic-higgs-4b-6b-2025]]). No source here describes what the analogous procedure would be for an event-level backbone. See [[heavy-flavour-tagging]] and [[ml-in-hep-analysis]].
- **Would it even help where it hurts?** In [[atlas-exotic-higgs-4b-6b-2025]]'s low-mass 0ℓ channel the limit is a factor 2 worse than its statistical limit, driven by tagger-efficiency and background-modelling uncertainty. A better discriminant does not move that number. Foundation-model gains are reported as max-SIC on simulation; the binding constraint in a real search may be elsewhere entirely. *(inference)*
- **Not uncertainty-aware.** No current HEP foundation model propagates detector or theory systematics into a statistical interpretation; robustness is demonstrated empirically via pseudo-experiments, which is a different guarantee. See [[systematic-uncertainty-dominance]] and [[profile-likelihood-ratio]].
- **No conservation-law constraints.** Multi-head outputs are not forced to satisfy exact physical symmetries; [[evenet]]'s anomaly-detection calibration step is a post-hoc patch for exactly this.
- **Deployment gap.** No source here shows a foundation model inside a published ATLAS or CMS collision-data measurement. [[atlas-exotic-higgs-4b-6b-2025]] is the closest thing the wiki has to the counterfactual: the same final state as EveNet's Benchmark 2, done by a collaboration in 2025 with seven bespoke trained models and no shared backbone. *(gap)*


## What "fine-tuning" costs, concretely

[[evenet-tt2l-qc-study-code-2026]] puts numbers on the economics this page argues about, from the downstream side:

- **One fine-tune ≈ 2 h on 16 × A100 40GB** (~30–40 h on one A100) for the tt̄ quantum-correlation task — against a one-off ~512-GPU pretraining. The per-analysis cost really is small relative to the shared cost, which is the thesis.
- **But the README immediately qualifies it:** "the full study reported in the paper involves multiple trainings with different configurations and systematic checks, and therefore requires substantially more total compute." The honest accounting is *n* fine-tunes, not one, and *n* is set by how much of the recipe you have to search. See [[ml-in-hep-analysis]].
- **The recipe itself is two scalars.** Head LR 5e-5 always; body LR 5e-5 (Scratch) or 5e-6 (SSL, Full). "Fine-tuning" here means a near-frozen backbone with a fast task head — not adapters, not partial freezing, though the config exposes `freeze.type` ∈ {none, partial, full, random} and the released task uses `none`.
- **Task specialisation is head selection in YAML.** The tt̄ task enables `Assignment` and `TruthGeneration` and disables everything else. A downstream analysis is a menu order plus a learning-rate ratio.

None of this addresses the calibration barrier this page identifies — nothing in the released code calibrates the backbone in data or emits a nuisance parameter. The economics argument gets stronger and the deployability argument does not move.

## Related
[[hybrid-pretraining-with-simulation-labels]] · [[particle-cloud-event-representation]] · [[ml-in-hep-analysis]] · [[heavy-flavour-tagging]] · [[exotic-higgs-decays]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[significance-improvement-characteristic]] · [[fast-detector-simulation]] · [[evenet-tt2l-qc-study-code-2026]]
