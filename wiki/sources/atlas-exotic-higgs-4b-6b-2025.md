---
title: "ATLAS: Search for H → 2a / a₁a₂ → 4b / 6b in ZH production (2025)"
type: source
tags: [hep, atlas, higgs, exotic-decays, hidden-sector, search, null-result, heavy-flavour-tagging, bdt, deep-sets, limits, systematics]
created: 2026-08-30
updated: 2026-09-15
author: The ATLAS Collaboration
published: 2025-07-01 (arXiv v1); v2 2026-07-15; Phys. Rev. D 112 (2025) 072005
url: https://arxiv.org/abs/2507.01165
raw: raw/2025-07-atlas-exotic-higgs-decays-4b-6b.md
assets: atlas-exotic-higgs-2025
confidence: high
---

# ATLAS, H → 2a / a₁a₂ → 4b / 6b (2025)

**One-line:** A full-Run-2 ATLAS search for [[exotic-higgs-decays|exotic Higgs decays]] into light hidden-sector scalars decaying to b-quarks — the wiki's first **null-result search**, and the real experimental counterpart to the H→aa→4b benchmark that [[evenet-foundation-model-2026]] runs in simulation.

ZH production, 140 fb⁻¹ at √s = 13 TeV, three signal models (H→2a→4b, H→a₁a₂→4b, H→a₁a₂→3a₁→6b), scalar masses 12–60 GeV. No significant excess; 95% CL upper limits set. Reported in [[root-roofit|TRExFitter/RooFit/RooStats]] via a [[profile-likelihood-ratio]] and the [[cls-limit-setting|CLs]] method.

## Why this source matters to this wiki

Three reasons, in descending order of load-bearing-ness:

1. **It is the experiment's version of EveNet's Benchmark 2.** [[evenet-foundation-model-2026]] evaluates a foundation model on H_SM → aa → 4b against [[spanet]], in simulation, with systematics out of scope. This is the same final state, done on real data, with a full 140 fb⁻¹ systematic budget and a published limit. The wiki now holds both ends of that comparison.
2. **Its ML architecture is independently convergent with [[spanet]] / [[evenet]].** The "quadruplet selection NN" is a permutation-invariant deep-sets assignment network over an unordered set of reconstructed objects — arrived at by a collaboration, for a search, with no reference to the foundation-model literature. See [[particle-cloud-event-representation]].
3. **One analysis, both uncertainty regimes, one table.** Table 10 quotes stat-only and observed limits side by side across channels and mass points; the ratio ranges from ~1.1 to ~2.0. [[systematic-uncertainty-dominance]] previously had to source its two regimes from two different papers.

## The physics

The Higgs total width is tiny (Γ_H ≈ 4 MeV), so even feeble couplings to new light states give sizeable branching fractions. Global fits — this wiki's [[atlas-higgs-run2-combination-2022]] among them — bound the undetected branching fraction only at **B_undetected ≲ 12%**. That headroom is the target: a light scalar *a* mixing with the [[higgs-boson]] inherits Yukawa couplings, so for 2m_b < m_a < m_H/2 it decays dominantly to bb̄.

Three topologies (Fig. 1):

| Model | Final state | Mass points simulated |
|---|---|---|
| H → 2a → 4b | 4b | m_a = 12, 16, 20, 25, 30 GeV (0ℓ and 2ℓ); + 40, 50, 60 GeV (2ℓ) |
| H → a₁a₂ → 4b | 4b, two different masses | (m_a1, m_a2) = (20,30), (40,60), (50,70) GeV |
| H → a₁a₂ → 3a₁ → 6b | 6b | (m_a1, m_a2) = (15,50), (15,90), (20,70), (30,80) GeV |

Results are parity-blind — scalar and pseudoscalar give the same signature, because *a* is spin-0 and the b-quarks hadronise.

**Why ZH and not WH or gluon fusion:** the b-quarks are soft (p_T ≲ 50 GeV) and impossible to trigger on directly, so the analysis triggers on the Z. The 2ℓ category uses single-lepton triggers; the **0ℓ category (Z→νν) uses E_T^miss triggers and is used here for the first time**, adding ~15% on the limit at m_a = 12 and 16 GeV. WH was dropped — earlier results show larger backgrounds.

## Reconstruction: the actual difficulty

The analysis is, in substance, a [[heavy-flavour-tagging]] paper wearing a search's clothes. Four regimes of b-hadron signature are stitched into one abstraction called a **b-object**:

| Object | Algorithm | When | b-objects contributed |
|---|---|---|---|
| **B-jet** (merged double-b) | [[dexter|DeXTer]] — deep-sets NN over displaced tracks, secondary vertices, and two Exk_t⁽²⁾ subjet axes | m_a ≲ 20 GeV, decay products collimated | 2 |
| **b-jet** | DL1r deep NN, 85% WP, pseudo-continuous score over 4 WPs | m_a ≳ 25 GeV, decays resolved | 1 |
| **soft-v** | TC-LVT track-clustered secondary vertex, 0.6 < m < 6 GeV, p_T > 3 GeV | b-hadron too soft to form a jet | 1 |
| light jet | fails both | — | 0 |

Events require n_b + 2n_B + n_v ≥ 3. Supporting machinery: exclusive-k_t reclustering of large-R (R = 0.8) track-jets to recover the two b flight axes (~90% correct-flavour subjet identification, per the cited boosted-H→bb̄ study); a **NN mass regression with a Huber loss** to calibrate the B-jet mass against generator-level; a muon-in-jet correction for semileptonic b decays; a global-NN jet energy calibration down to p_T > 15 GeV.

DeXTer mis-tag rate for single-b jets: 2.5% (40% WP) / 7% (60% WP).

## The quadruplet selection NN — the part that rhymes with [[spanet]]

For the 2ℓ 4b channels, choosing which four b-objects came from H → 2a is a combinatorial assignment problem. ATLAS solves it with a network whose structure is worth stating in full, because the wiki has met it before under another name:

- **Per-type encoders.** Separate MLPs for B-jets, b-jets, soft vertices — heterogeneous object types embedded into a common space (inputs: four-momenta plus a flavour-reconstruction likelihood; Table 3).
- **Two nested deep sets.** An *a*-boson deep set makes the score invariant under b ↔ b̄; a Higgs deep set makes it invariant under (bb̄) ↔ (bb̄).
- **Parameterised on the mass hypothesis.** The *a*-boson MLPs take m_a as a parameter, "since the reconstruction modes depend on the boost of the a-bosons." For H→a₁a₂ the a₁↔a₂ symmetry is deliberately broken by feeding different masses to the two encoders.
- Built from up to five b-objects (highest-p_T if more); trained on all H→2a→4b signal samples *plus* Z+jets and tt̄ to broaden the kinematic support.
- Output ŷ_pred is used twice: to pick the best quadruplet, and as a **region-defining cut** (e.g. ŷ_pred > 0.5 for 2B quadruplets). Inverting it defines the control regions.

That is a permutation-invariant, symmetry-aware, set-based assignment network over an event point cloud — the same problem statement, and largely the same solution shape, as [[spanet]]'s Symmetry Tensor Attention and [[evenet]]'s assignment head. No cross-citation in either direction.

**The 6b channel does not attempt this.** Only ~1% of 6b signal decays have all six b-objects reconstructed, so the analysis abandons cascade reconstruction entirely and categorises on b-object multiplicity alone. A useful reminder that assignment networks have a reconstruction-efficiency floor below which the right move is to stop assigning.

## Classification and the fit

- **2ℓ:** an **XGBoost BDT** per region, trained **separately for each mass hypothesis**. Inputs (Tables 7, 8) include p_T(a₁,a₂), *reduced* masses m_a^red = m_a − m_a^gen and m_H^red (which subtracts the a-mass residuals and so has better resolution than m_H thanks to correlated jet energy response), cos θ* (probes the spin-0 Higgs), cos θ_CS in the Collins–Soper frame (probes the spin-1 Z), Δφ(H,Z), Δη(H,Z), E_T^miss (kills tt̄). Output binned into loose/medium/tight, optimised per mass point per region; loose/medium double as validation regions.
- **0ℓ:** explicitly "a relatively simpler signal region selection and background discrimination strategy" — **no BDT**. Eight categories on jet / B-jet / b-jet multiplicity, a window |m_aa − 125| < 50 GeV, E_T^miss > 150 GeV, and min Δφ(E_T^miss, a_cand) > 60°. Parton–jet matching is "nearly fully accurate" because the E_T^miss trigger forces a large Higgs boost.
- **Backgrounds:** Z+jets and tt̄ from MC, corrected to data in two steps — first reweighting tt̄/tW on the summed pseudo-continuous b-tagging score to fix the known mismodelling of additional heavy flavour (<5% in the bulk, 20–30% in the tail), then correcting jet multiplicity and a reduced H_T^red = H_T − (n_j − 2)ΔH_T. QCD multijet in 0ℓ is data-driven with ~100% uncertainty, and negligible in the SRs.
- **Fit:** binned likelihood over BDT bins in all SRs and CRs; nuisance parameters with Gaussian constraints; free-floating normalisations for Z+jets (fitted 1.04–1.18, ~25% uncertainty), tt̄ overall (0.96–1.03, ~20%), tt̄+≥1b (0.87–1.17, ~65%), tt̄+≥1B (1.08–1.39, ~80%), and 0ℓ lost-lepton (1.25–1.28, ~16%). Systematics are **pruned** (dropped below 1% normalisation and negligible shape impact) and **smoothed** — an explicit compute-and-stability tradeoff baked into the fit. 0ℓ and 2ℓ combined for 12 < m_a < 30 GeV, with a short table of deliberately de-correlated uncertainties (Table 9).

## Results

**No significant excess.** The largest deviations:

| Model | Point | Local | Global |
|---|---|---|---|
| H → 2a → 4b (2ℓ) | m_a = 25 GeV | 2.83σ | 2.04σ |
| H → a₁a₂ → 4b (2ℓ) | (50, 70) GeV | 3.28σ | 2.57σ |

Global significance computed per model — the [[look-elsewhere-effect]] costs ~0.7σ here, and is what keeps a 3.3σ-looking bump from being reported as evidence.

95% CL upper limits on σ(ZH)/σ_SM(ZH) × B:

| Model | Limit range | Mass range |
|---|---|---|
| H → 2a → 4b | **4% – 25%** | 12 ≤ m_a ≤ 60 GeV |
| H → a₁a₂ → 4b | **24% – 38%** | — |
| H → a₁a₂ → 3a₁ → 6b | **10% – 20%** | 15 ≤ m_a1 ≤ 50, 30 ≤ m_a2 ≤ 80 GeV |

σ_SM(ZH) = 0.88 pb. Asymptotic CLs cross-checked against pseudo-experiments, agreeing to better than 10%. Interpolation between mass points is validated with Asimov datasets; mass resolution is 10–50 GeV depending on m_a and b-object type, which is why so few points are needed — and why only three are used for two-mass models.

## Notable data — Table 10, both uncertainty regimes in one place

Upper limit on σ(ZH)/σ_SM × B(H→2a→4b), stat-only vs observed:

| | m_a = 12 GeV | | | m_a = 25 GeV | | |
|---|---|---|---|---|---|---|
| | 0ℓ | 2ℓ | 0ℓ&2ℓ | 0ℓ | 2ℓ | 0ℓ&2ℓ |
| **Stat-only** | 0.060 | 0.029 | 0.025 | 0.35 | 0.19 | 0.19 |
| **Observed** | 0.12 | 0.039 | 0.034 | 0.89 | 0.21 | 0.21 |
| ratio | **×2.0** | ×1.34 | ×1.36 | **×2.5** | ×1.11 | ×1.11 |
| Modeling group | 0.088 | 0.034 | 0.030 | 0.60 | 0.20 | 0.20 |
| DeXTer tagging | 0.067 | 0.030 | 0.026 | 0.39 | – | – |
| W/Z+jets modeling | 0.071 | 0.033 | 0.029 | 0.45 | 0.19 | 0.20 |

Read across a single row: the **0ℓ channel is systematics-limited by a factor 2–2.5, the 2ℓ channel is within ~11–34% of its statistical limit**. Same collaboration, same dataset, same signal model. The dominant groups are modelling (Z+jets and tt̄ heavy-flavour production) and DeXTer B-jet identification efficiency — i.e. *the two things that are hardest to calibrate for soft, merged b-jets*, exactly where the analysis's sensitivity lives.

Two caveats before this table is quoted as a general claim *(inference)*: the 0ℓ and 2ℓ channels differ in more than their systematics — 0ℓ has no BDT, a different trigger, and a QCD background — so the contrast is not a controlled experiment on ML-vs-cuts. And these are limits, not measurements, so the ratio is not directly comparable to the uncertainty ratios in [[atlas-higgs-run2-combination-2022]].

Systematic uncertainty *count*, as a proxy for bookkeeping load: 22 lepton variations, 32 jet variations, 45/20/20 DL1r variations for b/c/light, 12 DeXTer eigenvector variations, 12 tracking variations, 3 soft-v, 3 E_T^miss soft term, plus the modelling set. Several hundred nuisance parameters before pruning.

## Figures

All 15 figures cropped from arXiv:2507.01165v2 with
`tools/wiki-ingest-pdf --assets-only --prefix atlas-exotic-higgs-2025`, one file per figure
at `raw/assets/atlas-exotic-higgs-2025-figN.png`, and **all 15 read**.

| Fig | File | Shows | Recovered |
|---|---|---|---|
| 1 | `atlas-exotic-higgs-2025-fig1.png` | ZH production with (a) H→2a→4b, (b) H→a₁a₂→4b, (c) H→a₁a₂→3a₁→6b | Schematic — the three signal topologies, the third being the cascade a₂→2a₁ that gives 6b |
| 2 | `atlas-exotic-higgs-2025-fig2.png` | The heavy-flavour algorithms and the criteria defining *b*-objects | **The b-object taxonomy in one strip:** soft-v = 1 b-object, **B jet = 2 b-objects**, b jet = 1, light jet = not a b-object. The "2 b-objects from one B jet" convention is what lets a 4b final state be reconstructed from fewer than four jets. Grounds [[heavy-flavour-tagging]] |
| 3 | `atlas-exotic-higgs-2025-fig3.png` | Architecture of the quadruplet-selection NN | **Confirms this page's claim that the assignment network is mass-parameterised.** Each of 4 b-objects passes through three weight-shared hypothesis MLPs (B-jet NN, b-jet NN, v NN); pairs are summed into an *a*-boson NN that **takes m_a as an explicit input**; the two a-candidates plus the Z boson feed a Higgs NN emitting ŷ_pred^(m_a). So one network covers all masses — the opposite of the per-mass-point classifier, in the same analysis. The contrast with [[spanet]] and [[evenet-foundation-model-2026]]'s per-point fine-tuning is now visible rather than inferred |
| 4 | `atlas-exotic-higgs-2025-fig4.png` | How the NN selects a quadruplet, worked through in three steps | Schematic: b-objects → pair into two a-candidates → combine into the Higgs candidate, with one surplus b-jet explicitly discarded (red X). The combinatorial problem SPANet-style assignment exists to solve |
| 5 | `atlas-exotic-higgs-2025-fig5.png` | Quadruplet selection score, (a) 2B and (b) 1B2b categories, m_a = 25 GeV, post-fit | Score 0→1, background falling from ~250 to ~30 events/bin while **signal (×10) rises sharply above 0.8** — the discriminant works. Z+≥1b dominates throughout; data/prediction sits within a ±25% uncertainty band — read |
| 6 | `atlas-exotic-higgs-2025-fig6.png` | Reduced masses in SR 1B2b at m_a = 25 GeV: (a) m_red^H, (b) m_red^(a₁), (c) m_red^(a₂) | All three peak where expected (m_red^H just below 0, the a-masses within ±10 GeV), Z+≥1b dominant, data/prediction 0.75–1.25 — read |
| 7 | `atlas-exotic-higgs-2025-fig7.png` | Summed pseudo-continuous b-tagging score per event, 2ℓ DF 2b, after the flavour correction | **The tagger-calibration closure this page's argument leans on.** After correcting the tt̄ heavy-flavour fractions, data/prediction is flat at 1.00 within **≈±2%** across scores 4–17, drifting only in the sparse tails (1.07 at 17, 0.91 at 19) where errors are large — read |
| 8 | `atlas-exotic-higgs-2025-fig8.png` | (a) H_T after the H_T^red correction, 2ℓ DF 2b; (b) p_T^Z after the p_T^Z correction, SF 3b, E_T^miss < 60 GeV | **The background-modelling closure.** (a) ratio flat to ≈900 GeV then wandering 0.8–1.05 out to 1800 GeV. (b) flat to ≈250 GeV then scattering 0.79–1.27, with Z+jets taking over the high-p_T^Z tail. Both corrections close in the bulk and degrade where statistics thin — read |
| 9 | `atlas-exotic-higgs-2025-fig9.png` | The four ABCD regions for the 0ℓ QCD multijet estimate, plus A*/B* validation regions | Axes are **min Δφ(E_T^miss, a) (>60° / <30°, with 30–60° hatched out) against m_aa (75–175 / 175–275 / 275–375 GeV)**. A, A*, C on the high-Δφ row; B, B*, D on the low. The excluded middle band is what keeps the two variables decorrelated — read |
| 10 | `atlas-exotic-higgs-2025-fig10.png` | Observed yields, 0ℓ channel signal and control regions, post-fit, m_a = 12 and 25 GeV overlaid | ~19 regions spanning ~10 to ~1.5×10³ events. QCD (pink) matters only in the lowest-yield SRs; single-top and tt̄+light dominate the CRs. Data/prediction within ≈±10%, one outlier at 0.72 with a large error — read |
| 11 | `atlas-exotic-higgs-2025-fig11.png` | Observed yields, 2ℓ channel, (a) m_a = 12 GeV and (b) m_a = 25 GeV, post-fit | ~18 regions, 10²–10⁴ events. **Data/prediction within ≈±5%** — visibly tighter than the 0ℓ channel, consistent with 2ℓ carrying the sensitivity above 30 GeV — read |
| 12 | `atlas-exotic-higgs-2025-fig12.png` | 2ℓ signal-region yields by BDT score bin, m_a = 25 GeV, in five categories: (a) 2B, (b) 1B2b, (c) 1B1b1v, (d) 4b, (e) 3b1v | The final fit's inputs. Background falls ~2 orders of magnitude from *loose* to *tight* while the signal overlay stays flat or rises, so **the tight bin carries the sensitivity in every category** — read |
| 13 | `atlas-exotic-higgs-2025-fig13.png` | Observed yields, 2ℓ channel, two-new-particle signals: (a) (m_a1, m_a2) = (20, 30) GeV, (b) (30, 80) GeV | Data/prediction within ≈±5% in (a) and ±25% in the sparser (b). The (30,80) case has visibly fewer events per region, which tracks its weaker limit in Fig. 15 — read |
| 14 | `atlas-exotic-higgs-2025-fig14.png` | 95% CL upper limits on σ(ZH)/σ_SM × B(H→aa→4b) vs m_a, 12–60 GeV, 0ℓ and 2ℓ separately + combined | Combined **observed** ≈0.035 (12 GeV) → ≈0.19 (20–30) → ≈0.18 (40) → ≈0.25 (60); **expected** ≈0.03 → ≈0.085 → ≈0.12 → ≈0.12. 0ℓ used below the 30 GeV transition, 2ℓ above. Prior partial-Run-2 results for scale: resolved (36.1 fb⁻¹) ≈0.55–0.6, merged ≈0.75–1.3 — roughly a 3× improvement — read |
| 15 | `atlas-exotic-higgs-2025-fig15.png` | 95% CL limits for asymmetric (m_a1, m_a2) hypotheses: (a) → 4b, (b) → 6b | (a) observed 0.245 / 0.325 / 0.375 at (20,30) / (40,60) / (50,70) GeV; expected ≈0.115 / 0.18 / 0.145. (b) observed 0.205 / 0.177 / 0.170 / 0.108 at (15,50) / (15,90) / (20,70) / (30,80); expected ≈0.19 / 0.155 / 0.15 / 0.08 — read |

**Read Fig. 14 with care.** Across most of the m_a range the *observed* limit sits about 2×
above the *expected* one. That is an observed-vs-expected gap — a data excess or fluctuation —
and is **not** the same quantity as this page's claim that the low-mass limit is a factor ~2
worse than the *statistical* limit because of tagger-calibration and background-modelling
uncertainty. That second comparison (expected-with-systematics vs expected-stat-only) is not
what Fig. 14 plots. Do not merge the two numbers because both happen to be "a factor 2".
*(inference)*

## Not extracted

- Nothing. All 15 figures read. Figs 7 and 8 — the tagger-calibration and background-modelling
  closures this page's systematics argument rests on — show good agreement in the bulk, so the
  degradation claim rests on the paper's uncertainty breakdown (Table 10, already on this page),
  not on visible mis-modelling.
- `raw/2025-07-atlas-exotic-higgs-decays-4b-6b.md` carries control characters; use
  `tools/wiki-search` or `grep -a`.

## Not extracted

- Figs 1–13 cropped and captioned but their plots unread. Priority order for a future pass:
  **Fig. 7** (tagger calibration) and **Fig. 8** (tt̄ background modelling), the two systematics
  this page claims degrade the low-mass limit; then **Figs 3–5**, the quadruplet-selection
  network compared with [[spanet]] and [[evenet-foundation-model-2026]]. **(gap)**
- `raw/2025-07-atlas-exotic-higgs-decays-4b-6b.md` carries control characters; use
  `tools/wiki-search` or `grep -a`.

## Automation surface

**Already automated (per the source):**
- Heavy-flavour identification end to end: DeXTer (deep-sets NN), DL1r (deep NN), TC-LVT vertexing, JVT pileup tagging, a global-NN jet energy calibration, and a Huber-loss NN mass regression. Every one is a trained model with a data-driven calibration attached.
- Object→resonance assignment via the quadruplet selection NN.
- Signal/background discrimination via per-mass-point XGBoost BDTs.
- Fitting, pruning, smoothing, limit setting: [[root-roofit|TRExFitter over RooFit/RooStats]], with pruning and smoothing algorithms that are themselves automated heuristics.

**Described as laborious, bottlenecked, or compromise-driven:**
- **Per-mass-point, per-region BDT training.** Eight mass points × several regions × three models. Exactly the grid [[evenet-foundation-model-2026]] argues should collapse into fine-tunes of one backbone.
- **Calibration of every tagger in data**, each with its own dedicated measurement (tt̄, Z+g(→bb̄), Z+jets, W+jets, multijet), each producing its own uncertainty decomposition — 45 variations for DL1r b-jets alone.
- Systematics pruning exists explicitly "to reduce the time for fitting" and "make the minimization more stable" — a human-tuned compromise against fit cost.
- Two-step data-driven background corrections whose functional forms (H_T^red, jet multiplicity, PC-score reweighting) were chosen by hand and then propagated as uncertainties.
- Z+HF cannot be split into separate normalisations because "the fit does not have the ability to constrain them separately" — a diagnosed, unresolved limitation of the region design *(the paper says extensive studies were carried out)*.

**Machine-accessible artefacts:** **none found in the extracted text.** No HEPData record, no Zenodo deposit, no code repository, no analysis-preservation reference appears anywhere in pages 1–49. This is absence of evidence, not evidence of absence — ATLAS commonly posts HEPData records separately, and the extraction dropped figures — but on the text alone, disclosure sits between [[severi-quantum-tops-entanglement-2022]] (nothing) and [[evenet-foundation-model-2026]] (weights, code, per-sample DOIs). **(gap — verify against the ATLAS publication record before citing this either way.)** See [[hepdata]].

**What is not automated *(inference)*:** the entire design layer. Choosing ZH over WH on a sensitivity argument; inventing the b-object abstraction that unifies three tagger outputs; deciding the 6b channel should abandon assignment at 1% reconstruction efficiency; picking m_H^red over m_H because jet energy responses correlate; setting the Δφ(b₁,b₂) < 100° cut to kill multijet; deciding which uncertainties to de-correlate between channels. Each is a small, well-posed, physics-reasoned decision with an evaluable consequence — and there are dozens of them. This paper is a better inventory of the *judgement layer* named in [[synthesis]] than anything else in the wiki. See [[ml-in-hep-analysis]].

## Contradictions / tensions

- **vs [[evenet-foundation-model-2026]] on parameter sharing across a mass scan.** EveNet reports as a negative result that *parameterised* training (mass as an input feature) underperforms per-mass-point fine-tuning, for both EveNet and XGBoost. ATLAS, independently, splits the difference in exactly the place that reconciles it: the **assignment** network is parameterised on m_a (its job — resolving the boost-dependent decay topology — varies smoothly with mass), while the **classifier** is trained per mass point (and is an XGBoost BDT, the same family EveNet tested). Not a contradiction: a convergent design that suggests the right question is not *whether* to parameterise but *which stage* to parameterise. **(inference — ATLAS gives no such rationale, and never discusses parameter sharing as a design axis.)** Recorded on [[foundation-models-in-hep]].
- **vs [[systematic-uncertainty-dominance]].** That page carried two regimes sourced from two papers (systematics-dominated mature measurement; statistics-dominated frontier projection). This source contains both, in one table, in one analysis — and locates the difference in *channel and reconstruction regime*, not in field maturity. The page's framing needs the extra axis.
- **vs [[ml-in-hep-analysis]]'s "ML-saturation" question.** The wiki's oldest open question was whether frontier HEP is less ML-saturated than the methods literature implies. This source settles the descriptive half: ML is *everywhere* — five or more trained models in the reconstruction chain alone — but always as a **calibrated component with a data-derived scale factor and an uncertainty decomposition**, never end-to-end, never a foundation model. The barrier is not appetite for ML; it is that every learned component must be calibrated in data and carry nuisance parameters into the fit.
- **No tension with [[atlas-higgs-run2-combination-2022]]** — this search consumes that paper's B_undetected ≲ 12% as motivation, and is downstream of it.

## Open questions

- Does a HEPData record exist? Without it, this analysis is unreproducible from outside and unusable as an agent benchmark — unlike the fully public stack of [[severi-quantum-tops-entanglement-2022]].
- Would a pretrained backbone in EveNet's style have improved this limit, and by how much once the *tagger calibration uncertainties* (which dominate at low mass) are held fixed? The gains EveNet reports are in max-SIC on simulation; this analysis is limited by DeXTer efficiency uncertainty at m_a = 12 GeV, which no amount of classifier improvement touches. **This is the sharpest available test of whether foundation-model gains survive contact with a real systematic budget** *(inference)*.
- Why is the 0ℓ channel two-and-a-half times worse than its statistical limit while 2ℓ is within 11%? The paper reports the numbers and never comments on the contrast.
- The two ~2σ global excesses (m_a = 25 GeV; (50,70) GeV) are individually unremarkable. Does the CMS companion search see anything at those points?

## Entities
[[atlas-experiment]] · [[higgs-boson]] · [[lhc]] · [[cern]] · [[dexter]] · [[trexfitter]] · [[root-roofit]] · [[monte-carlo-generator-stack]] · [[top-quark]] · [[cms-experiment]] · [[hepdata]] · [[spanet]] · [[evenet]]

## Concepts
[[exotic-higgs-decays]] · [[heavy-flavour-tagging]] · [[cls-limit-setting]] · [[look-elsewhere-effect]] · [[profile-likelihood-ratio]] · [[signal-strength]] · [[systematic-uncertainty-dominance]] · [[standard-model]] · [[particle-cloud-event-representation]] · [[foundation-models-in-hep]] · [[ml-in-hep-analysis]] · [[fast-detector-simulation]]
