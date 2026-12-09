---
title: Index
type: meta
updated: 2026-11-30
---

# Index

Catalog of every page in the wiki. Updated on every ingest. Read this first when answering a query.

**Domain:** agentic AI for high-energy physics · **Counts:** sources 12 · entities 16 · concepts 28 · questions 1 · episodes 0 · recipes 0 · playbook entries 17

## Meta
- [[overview]] — the map of the domain; start here
- [[synthesis]] — current thesis and confidence
- [[log]] — chronological record of every operation
- [[playbook]] — procedural memory: transferable rules distilled from episodes; read in full at plan time

## Episodes

Experience pool — one page per completed pipeline run. `archive/` and the run dirs are to
these what `raw/` is to `sources/`: immutable, cited, never edited.

| Page | Task | Date | Outcome | Cost | Headline |
|---|---|---|---|---|---|


## Recipes

Scored, reusable configurations. Retrieved only within a matching `task` family, and only
in `warm-start` mode. Never deleted — superseded entries are kept as stepping stones.

| Page | Task | Parent | Status | Score |
|---|---|---|---|---|



## Sources

| Page | Source | Date | Touches |
|---|---|---|---|
| [[atlas-higgs-run2-combination-2022]] | ATLAS, *A detailed map of Higgs boson interactions*, Nature | 2022-07 | 15 pages |
| [[severi-quantum-tops-entanglement-2022]] | Severi, Degli Esposti Boschi, Maltoni, Sioli, *Quantum tops at the LHC: from entanglement to Bell inequalities*, EPJC (arXiv:2110.10112) | 2022-04 | 15 pages |
| [[evenet-foundation-model-2026]] | Hsu et al., *EveNet: A Foundation Model for Particle Collision Data Analysis* (arXiv:2601.17126) — **first methods-side source**; all 8 figures rendered and read 2026-09-15 | 2026-01 | 18 pages |
| [[atlas-exotic-higgs-4b-6b-2025]] | ATLAS, *Search for decays of the Higgs boson into scalar particles decaying into four or six b-quarks*, PRD 112 072005 (arXiv:2507.01165) — **first null-result search**; same final state as EveNet's Benchmark 2 | 2025-07 | 24 pages |
| [[afik-munoz-de-nova-tops-entanglement-2021]] | Afik & Muñoz de Nova, *Entanglement and quantum tomography with top quarks at the LHC*, EPJ Plus 136:907 (arXiv:2003.02280) — **the origin paper of the collider-quantum-information line**; defines D = tr[C]/3 < −1/3 | 2021-09 | 12 pages |
| [[evenet-tt2l-qc-study-code-2026]] | `EveNet-HEP/TT2L-QC-Study` — released analysis code for EveNet's t̄t quantum-correlation benchmark. **First code source**; makes the selection, unfolding config and fine-tuning recipe literal | 2026-08 | 13 pages |
| [[atlas-same-sign-ww-jj-2024]] | ATLAS, *Measurement and interpretation of same-sign W boson pair production in association with two jets*, JHEP 04 (2024) 026 (arXiv:2312.00420) — **first electroweak / VBS measurement**; one likelihood → fiducial + differential σ, D-8 aQGC limits, H±± search (2.5σ global at 450 GeV); HEPData 141650 + Rivet | 2024-04 | 16 pages |
| [[cms-charged-higgs-vbf-vv-2021]] | CMS, *Search for charged Higgs bosons produced in vector boson fusion processes and decaying into vector boson pairs*, EPJC 81 (2021) 723 (arXiv:2104.04762) — **first CMS-authored source**; VBF H±± → W±W± + H± → WZ, no significant excess, s_H > 0.20–0.35 excluded; the "less sensitive" search ATLAS cites. Matched-mass comparison: it does not exclude the ATLAS 450 GeV best fit. HEPData 102461 (covariance; 3 traps) | 2021-08 | 12 pages |
| [[atlas-charged-higgs-vbf-combination-2024]] | ATLAS, *Combination of searches for singly and doubly charged Higgs bosons produced via vector-boson fusion*, PLB 860 (2025) 139137 (arXiv:2407.10798) — H±± → W±W± + H± → WZ joint fit, 140 fb⁻¹; sin θ_H > 0.10–0.36 excluded (strongest to date); excess moves to **375 GeV, 3.3σ local / 2.5σ global**, the two channels peak 75 GeV apart. HEPData 153847 (per-channel + combined limits, no likelihood) | 2024-12 | 12 pages |
| [[atlas-resonant-wz-lvll-2023]] | ATLAS, *Search for resonant WZ production in the fully leptonic final state*, EPJC 83 (2023) 633 (arXiv:2207.03925) — the **WZ input to the combination**; DY HVT W′ excluded < 2.4/2.5 TeV; VBF H5± and W′ via an ANN, 2.8σ local / 1.6σ global at 375 GeV; **cut-based VBF selection published for reinterpretation costs 1.45–1.93× in expected σ×B**, and shows no 375 GeV excess. HEPData 129151 (18 tables, events/50 GeV, 3 cutflows not in the paper) | 2023-08 | 15 pages |
| [[evenet-agent-unfolding-skill-2026]] | Yue Xu, `evenet-agent/agent-resources/result-synthesizer/unfolding.md`. **First agent-facing source**: the RooUnfold rules the pipeline's `result-synthesizer` reads (Fill/Miss/Fake, `isnan`, joint binning, real-truth `extra_save`, three closure plots, `Hunfold(2)` + quadrature). Silent on the regulariser and on response-sample independence; **contradicts [[P-005]]/[[P-016]] (closure to truth as success) and [[P-009]] (quadrature)** | 2026-09 | 7 pages |
| [[logan-zaro-gm-h5-vbf-benchmark-2015]] | Logan & Zaro, *Recommendations for the interpretation of LHC searches for H5⁰, H5±, H5±± in VBF with decays to vector boson pairs*, LHCHXSWG-2015-001 — **first theory source**; the origin of every GM search's H5plane conventions (BR = 1, Γ/m < 10%, σ = s_H²σ₁). NNLO VBF σ₁ for five charge states (8/13 TeV) + tree widths, as PDF tables only. Width table cross-checks the ATLAS WZ Fig. 9 Γ/m read-offs to ≤ 0.02 in s_H. **First source with derived table TSVs** (`raw/2015-04-logan-zaro-gm-h5-vbf-benchmark.tables.tsv`, `.widths.tsv`: every row, citable as Table N row k) | 2015-04 | 7 pages |

## Entities

| Page | Kind | One-line | Sources |
|---|---|---|---|
| [[higgs-boson]] | particle | Spinless excitation of the Higgs field; couplings fixed by mass; the ≤12% headroom is now partly searched | 4 |
| [[top-quark]] | particle | The collider's qubit, the bulk of EveNet's corpus — and the sample every b-tagger is calibrated in | 3 |
| [[atlas-experiment]] | experiment | General-purpose LHC detector; co-discovered the Higgs; a Delphes card; and, in detail, a tracking-and-trigger machine | 6 |
| [[cms-experiment]] | experiment | The other LHC general-purpose detector; reference measurement, data provider, competing search — and now an author | 7 |
| [[lhc]] | facility | Proton–proton collider; Run 2 = 139/140 fb⁻¹ at 13 TeV; HL-LHC = 3 ab⁻¹ | 7 |
| [[cern]] | org | Host laboratory — thin stub | 1 |
| [[hepdata]] | infrastructure | Machine-readable published results — a disclosure ladder that is not totally ordered, and records with their own errors | 8 |
| [[root-roofit]] | software | The C++ statistics stack HEP combinations are built in; RooUnfold is the reproduction wall; `Hunfold` error-treatment enum | 5 |
| [[evenet-agent]] | framework | The multi-agent EveNet pipeline this wiki serves and whose runs are the episodes; holds its own rule files, which disagree with the playbook on unfolding | 1 |
| [[monte-carlo-generator-stack]] | framework | MadGraph → Pythia → Delphes → RooUnfold; and the collaboration version, where every generator choice becomes a systematic | 8 |
| [[evenet]] | model | Event-level foundation model; open weights; 500M pretraining events; a downstream fine-tune is one LR ratio and ~2 h × 16 A100 | 2 |
| [[cms-open-data]] | infrastructure | Real CMS collision data + full-sim MC, per-sample DOIs — the outsider's route to genuine LHC events | 1 |
| [[spanet]] | model | Symmetry-preserving assignment network; ATLAS built the same thing independently and did not cite it | 2 |
| [[nersc-perlmutter]] | infrastructure | 512 A100s; where the pretraining bill is paid, once | 1 |
| [[dexter]] | model | ATLAS deep-sets tagger for merged double-b jets; its calibration uncertainty caps a published limit | 1 |
| [[trexfitter]] | framework | Config-driven fitting layer over RooFit/RooStats; the fitting stage is already declarative | 1 |

## Concepts

| Page | One-line | Sources |
|---|---|---|
| [[standard-model]] | The null hypothesis every measurement is quoted against | 3 |
| [[signal-strength]] | μ = observed rate / SM prediction; the ladder of assumptions; the same parameter in a search | 4 |
| [[kappa-framework]] | Coupling modifiers κ; why the total width couples all channels | 1 |
| [[simplified-template-cross-sections]] | Kinematic-region measurement; the complement to κ fits | 1 |
| [[profile-likelihood-ratio]] | The test statistic, how systematics enter, the resampling alternative — and what pruning quietly approximates away | 6 |
| [[systematic-uncertainty-dominance]] | Four regimes, and the axis is the channel, not the field's maturity — one source now holds two of them | 7 |
| [[higgs-self-coupling]] | The unmeasured property; the real frontier | 1 |
| [[spin-correlation-matrix]] | C_ij = −9⟨cos θ_i cos θ̄_j⟩; the one object both quantum tests reduce to — and its basis-invariant trace is all entanglement needs | 4 |
| [[quantum-entanglement-in-collider-events]] | Peres criterion on C; D = tr[C]/3 < −1/3 from one angular distribution; >5σ available in Run 2 data; the mass cut *is* the measurement | 4 |
| [[quantum-tomography]] | Reconstruct ρ, not one inequality — 2/4/15 parameters, fixed basis, positivity constraint; proposed 2021, still not performed | 2 |
| [[chsh-bell-inequality]] | √2\|−C_rr + C_nn\| ≤ 2; ~2σ even at HL-LHC — and now an implemented estimator, in the region where it cannot fire | 2 |
| [[helicity-basis]] | {k̂, r̂, n̂} — the triad C is quoted in; **contested**: the origin paper says the fixed beam basis is required for tomography | 4 |
| [[unfolding]] | Detector correction as an inverse problem — where sensitivity goes to die; still unchallenged in 2026, and the 2026 pipeline skips the stability sweep |; the agent pipeline's own rules skip the regulariser and read closure-to-truth as success | 5 |
| [[fast-detector-simulation]] | Delphes; enables outside phenomenology, pretrains foundation models — and ATLAS rations full sim too | 3 |
| [[foundation-models-in-hep]] | One pretrained backbone, many analyses; the compute economics (~2 h × 16 A100 per fine-tune) — and the calibration barrier | 3 |
| [[hybrid-pretraining-with-simulation-labels]] | Why SSL alone is the wrong recipe when your simulator ships perfect truth labels; the ladder is one LR ratio | 2 |
| [[particle-cloud-event-representation]] | The event as an unordered set; and the same inductive bias arrived at independently inside ATLAS | 2 |
| [[weakly-supervised-anomaly-detection]] | Sideband → generate → classify; plus the calibration diagnostic that catches a fake result | 1 |
| [[significance-improvement-characteristic]] | SIC = ε_S/√ε_B — the metric HEP actually wants, and why not AUC | 1 |
| [[heavy-flavour-tagging]] | b-tagging as the most ML-saturated step — and the calibratability rule that governs all HEP ML | 3 |
| [[exotic-higgs-decays]] | The hidden-sector portal in the ≲12% branching-fraction window; soft, hadronic, hard | 3 |
| [[cls-limit-setting]] | How "we found nothing" becomes a number; deliberately conservative by construction | 5 |
| [[look-elsewhere-effect]] | Local vs global significance — and the multiple-comparisons hazard for any searching agent | 5 |
| [[vector-boson-scattering]] | VV → VV with two forward tagging jets; the gauge sector's unitarity test; W±W±jj has the best EW/QCD ratio | 5 |
| [[effective-field-theory]] | Dimension-8 aQGC operators; amplitude decomposition; clipping costs ~20× and can fake excluded-zero islands | 1 |
| [[georgi-machacek-model]] | Custodial-triplet Higgs extension; H5±± → W±W± and H5± → WZ in VBF; sin θ_H excluded > 0.10–0.36 (ATLAS combination) / 0.20–0.35 (CMS); ATLAS excess (375 GeV combined, 2.5σ global) vs CMS, at matched masses; the WZ leg's excess is absent from a cut-based selection; H5plane conventions + NNLO σ₁ from LHCHXSWG-2015-001 | 5 |
| [[heavy-vector-triplet]] | Simplified W′/Z′ Lagrangian (g_V, c_H, c_F); Models A/B for Drell–Yan, c_F = 0 for VBF; the vector benchmark for diboson searches | 1 |
| [[ml-in-hep-analysis]] | **Bridge page** — where ML/agents touch the HEP workflow; surface #3 now has a runnable target | 9 |

## Questions

| Page | Status | Asked |
|---|---|---|
| [[benchmarking-agent-memory-in-hep]] | answered — **unsourced, methods-side gap** | 2026-08-23 |
