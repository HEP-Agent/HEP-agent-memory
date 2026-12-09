---
title: EveNet
type: entity
kind: model
tags: [ml, foundation-models, hep, transformer, diffusion, open-weights]
created: 2026-08-24
updated: 2026-09-15
sources: [evenet-foundation-model-2026, atlas-exotic-higgs-4b-6b-2025, evenet-tt2l-qc-study-code-2026]
confidence: high
---

# EveNet

**What it is:** An open-weights **event-level foundation model** for collider physics — one point-edge transformer backbone, pretrained on 500M simulated LHC events, fine-tuned into classifiers, object-assignment models, neutrino reconstructors and background generators (per [[evenet-foundation-model-2026]]).

## Summary
EveNet is the first model in this wiki to treat a *whole collision event* — not a single jet, not a single object — as the unit a foundation model should represent. It encodes an event as a [[particle-cloud-event-representation|point cloud]] of reconstructed objects and runs a hybrid pretraining objective that mixes self-supervised masked denoising with physics-supervised heads ([[hybrid-pretraining-with-simulation-labels]]). Discriminative and generative modes are unified by conditioning on diffusion time t: t = 0 is the clean discriminative input, t > 0 is generation, and both live in one latent geometry. Its four published benchmarks span new-physics searches, a precision [[quantum-entanglement-in-collider-events|entanglement]] measurement, and anomaly detection on real [[cms-open-data]].

## Key facts
- Backbone: point-edge transformer (PET) — global attention + k-nearest-neighbour edges; **18.8M encoder params**, decoders 1.3–8.7M (per [[evenet-foundation-model-2026]]).
- Pretraining corpus: 2.93B generated → **543M selected** events, √s = 13 TeV, via [[monte-carlo-generator-stack]] with Delphes ([[fast-detector-simulation]]).
- Trained on **512 A100 GPUs + 16,384 CPU cores at [[nersc-perlmutter]]**; PyTorch 2.6 + Lightning + Ray; LION optimiser with EMA.
- Five heads: classification, assignment (uses [[spanet]]'s Symmetry Tensor Attention), segmentation (DETR-style, Hungarian matching), self-supervised generation, supervised generation (neutrinos).
- Three published variants form its own ablation ladder: **Scratch / SSL (Stage I) / Full (Stage I+II)**.
- Headline results: +50% SIC over Scratch on a 121-point mass grid; SIC 4.1 vs 1.4 for [[spanet]] on H→aa→4b; ΔD = 1.59% on tt̄ entanglement (70% better than its 5.3% benchmark); **7.6σ vs 6.4σ published** on Υ rediscovery in [[cms-open-data]].
- Read off the source's figures 2026-09-15 (see [[evenet-foundation-model-2026]] `## Figures`): the grid scan's **absolute** max SIC runs ~2–80 across the plane, so the +50% ratio sits on a baseline varying by a factor ~40 *(read)*; **SSL is a fifth model type in that scan** and was absent from this wiki's account of Benchmark 1 until now; and the Υ scratch baseline is **1.45⁺⁰·²⁴₋₀.₂₂σ**, i.e. the pretrained model's 7.6σ is a 5× gap, not a modest one.
- ~5× more stable than Scratch under 1% jet-energy-scale and soft-MET variations, evaluated **without retraining**.
- **Open:** weights + datasets at `huggingface.co/datasets/Avencast/EveNet`, code at `github.com/EveNet-HEP`. Pretraining configs are "upon request". Per-task repos follow: `TT2L-QC-Study` for the tt̄ benchmark, with its own HuggingFace dataset and a pinned Docker image (per [[evenet-tt2l-qc-study-code-2026]]).

## Relationships
- **Built by** an 11-author collaboration across National Taiwan University, Tsung-Dao Lee Institute (SJTU), [[nersc-perlmutter|SLAC]], University of Washington, Stanford, and Nagoya — including Benjamin Nachman and Vinicius Mikuni.
- **Outperforms** [[spanet]] (assignment/classification), XGBoost, and TabPFN on the tasks reported.
- **Replaces** the conditional normalising flow in a CATHODE-style [[weakly-supervised-anomaly-detection]] pipeline.
- **Uses** [[foundation-models-in-hep]], [[hybrid-pretraining-with-simulation-labels]], [[particle-cloud-event-representation]].
- **Measured against** [[significance-improvement-characteristic]] and, for tt̄, the [[spin-correlation-matrix]] observable D.
- **Named as a future building block for** "autonomous analysis systems" by its own authors — the closest any wiki source comes to [[ml-in-hep-analysis]]'s agentic thesis.

## Timeline
| Date | Event | Source |
|---|---|---|
| 2026-01-23 | arXiv:2601.17126v1 posted; weights and code released | [[evenet-foundation-model-2026]] |
| 2026-08-16 | Benchmark-3 downstream analysis code released (`TT2L-QC-Study`) | [[evenet-tt2l-qc-study-code-2026]] |

## The nearest thing to a counterfactual

EveNet's Benchmark 2 is H_SM → aa → 4b. [[atlas-exotic-higgs-4b-6b-2025]] is that same final state as an actual ATLAS search on 140 fb⁻¹ of collision data, published in the same window — with seven separately trained models (three taggers, a mass regression, a jet calibration, a deep-sets assignment network, per-mass BDTs) and no shared backbone. The wiki therefore holds both a foundation-model benchmark and the bespoke-pipeline result for one final state, which is the closest available approach to the deployment test below. What it does **not** hold is a comparison: the two report incomparable quantities (max-SIC on simulation vs a 95% CL limit on data). *(inference)*

## Open questions
- Has it been deployed inside an ATLAS or CMS analysis on collision data? The paper calls that "the definitive test" and does not claim it. *(gap)*
- How would an event-level backbone be **calibrated in data** the way a b-tagger is, so that it could enter a collaboration likelihood as nuisance parameters? Unanswered by any source here. See [[heavy-flavour-tagging]]. *(gap)*
- What does the latent space actually encode? Explicitly deferred by the authors.
- Named integration target **OmniLearned** (object-level framework) is mentioned once and never described. *(gap)*

## What the released downstream code adds

[[evenet-tt2l-qc-study-code-2026]] is the analysis repository for Benchmark 3, and it fills in the operational details the paper left qualitative:

- **A downstream task is a two-head configuration.** For tt̄ quantum correlations only `Assignment` and `TruthGeneration` (neutrinos, 200 diffusion steps) are `include: true`; classification, regression, segmentation and both other generative heads are switched off in YAML. The heads are a menu, and each analysis orders from it.
- **Fine-tuning = a 10× learning-rate split.** Head LR 5e-5 in all three variants; body LR 5e-5 for Scratch and **5e-6** for SSL and Full. That ratio plus `pretrain_model_load_path` is the *entire* difference between the three ablation rungs.
- **Per-fine-tune compute:** ~2 h on 16 × A100 40GB, ~30–40 h on a single A100 — set against the 512-GPU one-off pretraining at [[nersc-perlmutter]]. The README is explicit that the paper's full study is many such runs.
- **Model tag `41M`** appears throughout the example configs (checkpoint dirs `checkpoints_41M/`, predictions `predictions_41M/`) — presumably encoder + enabled decoders for this task, against the paper's 18.8M encoder *(inference; not stated)*.
- **Delivery surface:** external driver `EveNet-HEP/EveNet-Full` invoked as `train.py <yaml>` / `predict.py <yaml>`, Docker image `avencast1994/evenet:1.5`, task dataset at `huggingface.co/datasets/Avencast/EveNet-TT2L-QuantumCorrelation`.
- The `normalization_file` default still points at a live NERSC path (`/pscratch/sd/a/avencast/...`), which is a dangling reference for anyone outside the project — and independent confirmation of [[nersc-perlmutter]] as the development machine.

The open question above — "has it been deployed inside an ATLAS or CMS analysis?" — is unchanged. But the wiki can now say precisely what deploying it *looks like*: a YAML file, a checkpoint path, and a downstream script.

## Related
[[evenet-foundation-model-2026]] · [[evenet-tt2l-qc-study-code-2026]] · [[foundation-models-in-hep]] · [[spanet]] · [[nersc-perlmutter]] · [[spin-correlation-matrix]] · [[helicity-basis]] · [[ml-in-hep-analysis]]
