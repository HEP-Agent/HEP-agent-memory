---
title: "ATLAS: resonant WZ → ℓνℓℓ search, full Run 2 (2023)"
type: source
tags: [hep, atlas, bsm-search, georgi-machacek, charged-higgs, heavy-vector-triplet, vector-boson-scattering, ann, cls, hepdata, look-elsewhere, reinterpretation]
created: 2026-11-29
updated: 2026-11-30
author: The ATLAS Collaboration
published: 2022-07 (arXiv v1); v3 2023-08-16; Eur. Phys. J. C 83 (2023) 633
url: https://arxiv.org/abs/2207.03925
raw: raw/2023-07-atlas-resonant-wz-lvll.md
assets: atlas-wz-res-2023
data: https://doi.org/10.17182/hepdata.129151.v2 (INSPIRE 2107940; 18 tables)
confidence: high
---

# ATLAS, search for resonant WZ → ℓνℓ′ℓ′ production at 13 TeV (2023)

**One-line:** ATLAS searches for a WZ resonance in the three-lepton + E_T^miss final state with 139 fb⁻¹. A cut-based **Drell–Yan** SR excludes HVT W′ below 2.4 TeV (Model A) and 2.5 TeV (Model B). An **ANN-selected VBF** SR sets limits on the [[georgi-machacek-model]] H5± and on a fermiophobic VBF W′. The largest excess is at **m_WZ ≈ 375 GeV: 2.8σ local / 1.6σ global (H5±)**. This is the WZ input to [[atlas-charged-higgs-vbf-combination-2024]].

## Why this source matters to this wiki

1. **The price of an ML selection is stated in numbers.** The VBF SR uses an ANN. An appendix repeats it with a cut-based selection, published "to facilitate reinterpretations of our results outside the ATLAS Collaboration". Its expected limits are 1.45–1.93× weaker in σ×B for H5± (HEPData 129151). This is one of the cleanest published measures of what an ML selection buys and what it costs reinterpreters. See [[ml-in-hep-analysis]].
2. **The 375 GeV excess does not appear in the cut-based SR.** The ANN SR bin m_WZ 350–390 GeV has 12 observed vs 4.6 background. The cut-based SR bin 350–400 GeV has 38 vs 37.5 (HEPData 129151). The two selections overlap but are not the same events. This is a new axis on the excess question tracked on [[georgi-machacek-model]].
3. **It closes the TODO on [[atlas-charged-higgs-vbf-combination-2024]].** The VBF SR yields, the QCD WZjj normalisation and the per-channel significances all match the combination page.

## The physics

- **Benchmarks:**
  - **GM H5plane**: H5± → WZ = 100% when the triplets are heavier than the fiveplet; σ ∝ sin²θ_H. Signal at NLO (MadGraph 2.7.2 + Pythia 8.186, dipole recoil). Generated with sin θ_H = 0.5 up to 800 GeV and 0.25 above; mass points 200–1000 GeV. This paper cites the YR4 handbook and Logan–Reimer for the H5plane, not [[logan-zaro-gm-h5-vbf-benchmark-2015]], which the other three charged-Higgs sources use.
  - **[[heavy-vector-triplet]] (HVT)**: Drell–Yan W′ in Model A (g_V = 1) and Model B (g_V = 3), c_F = 1, LO, 250 GeV–5 TeV. Model B reuses the Model A sample with its cross-section rescaled.
  - **VBF W′**: HVT with g_V = c_H = 1 and every other coupling, c_F included, set to 0, to maximise VBF. LO, 300–2000 GeV, m_jj > 150 GeV at generation.
- **Width:** intrinsic Γ < 4% of the mass over nearly all of the probed space, below the resolution. VBF leakage into the Drell–Yan SR is < 1%, so it is neglected.
- **Previous result:** the ATLAS 36 fb⁻¹ analysis. The sin θ_H limits here are "about 35% stronger".

## Selection

| | Drell–Yan SR | VBF SR (ANN) | VBF SR (cut-based, appendix) |
|---|---|---|---|
| Common | exactly 3 Loose ℓ, p_T > 25 GeV (27 GeV if trigger-matched); veto a 4th Baseline ℓ; SFOS pair with \|m_ℓℓ − m_Z\| < 20 GeV, closest to m_Z → Z; third ℓ → W (Tight W); E_T^miss > 25 GeV | same | same |
| Extra | p_T(W)/m_WZ and p_T(Z)/m_WZ > 0.35 | ≥ 2 VBF jets, m_jj > 100 GeV, b-veto, **ANN > 0.82** (in effect m_jj > 500 GeV) | ≥ 2 VBF jets, m_jj > 500 GeV, \|Δy_jj\| > 3.5 |
| WZ-QCD CR | either p_T(V)/m_WZ ≤ 0.35, with both > 0.1 | ANN < 0.82, m_jj > 500 GeV, b-veto | \|Δy_jj\| inverted |
| ZZ CR | extra Baseline ℓ, no E_T^miss cut | same + ≥ 2 VBF jets | nominal ZZ VBF CR |

- **Neutrino p_z** from the W-mass constraint: the smaller-|p_z| root, or the real part if the roots are complex. The choice was optimised on truth. The fit observable is **m_WZ**.
- **ANN:** Keras/TensorFlow, binary, 2 hidden layers × 45 ReLU nodes, dropout 0.2, Nesterov momentum 0.7, 100 epochs, 4-fold cross-validation. Inputs are 8 variables: m_jj, Δφ_jj, η_W, η_Z, η_j1, lepton centrality ζ_Lep, E_T^miss, H_T. Correlated variables are not used together. Trained on **all GM masses pooled** against WZ-EWK + WZ-QCD. The single 0.82 cut maximises significance at the **lowest mass (200 GeV)**. Per-mass trainings "do not significantly improve" on it. The same network is **reused for the HVT W′**, justified by similar kinematics.
- **Backgrounds:** WZ-QCD (Sherpa 2.2.2, alternative MG5 FxFx) and ZZ normalised in the fit; WZ-EWK (MG5 2.7.3 + Pythia, Herwig variation, EW–QCD interference modelled); VVV, tt̄V from MC with a 20% cross-section uncertainty. Fakes come from a data-driven global matrix method; the VBF shape is from MC because there are too few data. Higgs backgrounds are < 0.1% and neglected.

## Results

- **Fit:** binned [[profile-likelihood-ratio]], with the SR and its two CRs fitted together; separate Drell–Yan and VBF configurations. WZ-QCD and ZZ float. [[cls-limit-setting]] uses the asymptotic approximation; pseudo-experiments agree below 500 GeV and stay within 6–10% above.
- **Post-fit normalisations:** Drell–Yan ZZ +10%, WZ-QCD −10%; VBF ZZ ≈ pre-fit, **WZ-QCD −30%** (prose). The combination's 0.73 ± 0.06 is consistent.
- **Yields (Table 3):** Drell–Yan SR 2155 observed vs 2155 ± 71 expected; **VBF SR 66 vs 61 ± 6**. HEPData integrates to 61.1: WZ-QCD 28.7, WZ-EWK 26.1, ZZ 5.2.
- **Excess:** VBF SR at m_WZ ≈ 375 GeV, **H5±: 2.8σ local / 1.6σ global; W′: 2.5σ / 1.7σ**. Global significance via the [[look-elsewhere-effect]] up to 1.2 TeV. The largest Drell–Yan deviation is 1.2σ local at 1.1 TeV.
- **Limits:**
  - Drell–Yan HVT: excluded below 2.4 TeV (A) and 2.5 TeV (B).
  - VBF W′ (c_F = 0): excluded below 340 / 700 / 945 / 1145 GeV for g_V c_H = 1 / 2 / 3 / 4 (ANN); cut-based gives 370 / 590 / 895 / 1100 GeV.
  - GM: prose says "sin θ_H > 0.3 excluded for 200 GeV–1 TeV". See tensions.
- **Systematics (Table 4, Δμ/μ at the expected limit):** data statistics 54% (Drell–Yan, 1100 GeV) and 55% (VBF, 375 GeV) dominate. The total systematic is 16% and 22%. The largest VBF systematics are jets (16%), WZ-QCD + ZZ normalisation (11%), WZ scale/PDF (8%), luminosity (8%) and pile-up (8%). The largest Drell–Yan systematic is MC statistics (10%). See [[systematic-uncertainty-dominance]]: this search is not systematics-dominated.

### GM limits (HEPData 129151, text-provenance)

| m_H5 (GeV) | ANN σ×B obs / exp (fb) | ANN sin θ_H obs / exp | cut-based σ×B obs / exp (fb) | cut-based sin θ_H obs / exp |
|---|---|---|---|---|
| 200 | 108.4 / 125.7 | 0.193 / 0.208 | 195.7 / 193.2 | 0.259 / 0.257 |
| 300 | 68.7 / 76.6 | 0.208 / 0.219 | 65.8 / 126.8 | 0.203 / 0.282 |
| 350 | **114.3** / 50.8 | **0.303** / 0.202 | 74.6 / 87.0 | 0.245 / 0.264 |
| 375 | 99.8 / 43.3 | 0.302 / 0.199 | 84.7 / 74.9 | 0.278 / 0.261 |
| 400 | 67.8 / 36.0 | 0.263 / 0.192 | 86.2 / 69.7 | 0.297 / 0.267 |
| 500 | 30.1 / 26.5 | 0.218 / 0.204 | 63.9 / 47.2 | 0.318 / 0.273 |
| 600 | 17.6 / 16.0 | 0.203 / 0.193 | 35.6 / 28.3 | 0.289 / 0.257 |
| 1000 | 8.99 / 9.00 | 0.278 / 0.278 | 14.4 / 16.2 | 0.352 / 0.374 |

What the tables say *(inference, from HEPData 129151)*:
- **ANN observed sin θ_H range 0.182–0.303** over 200–1000 GeV. ANN obs/exp peaks at 1.50–1.52 at 350–375 GeV.
- **The cut-based selection costs 1.45–1.93× in expected σ×B** (1.54 at 200 GeV rising to 1.80 at 1000 GeV) and **1.20–1.39× in expected sin θ_H**. For the VBF W′ the cost is 1.20–1.51× in σ×B. The paper's "30–50% less stringent" fits the W′ σ×B and is roughly the sin θ_H range for GM. In GM σ×B the cost is larger.
- **The cut-based observed limit has no peak at 375 GeV.** Its obs/exp is 0.72–0.78 at 275–325 GeV, 1.06 at 375, and a flat 1.11–1.17 from 400 to 600 GeV. The ANN's sharp 350–400 GeV feature becomes a broad, mild excess in the cut-based SR. The paper's own reading is that "around 375 GeV … both methods yield consistent observed limits" (0.302 vs 0.278).

### Signal-region counts (HEPData 129151; counts = stored events/50 GeV × width/50)

| m_WZ bin (GeV) | ANN SR data / bkg | | cut-based bin (GeV) | cut-based data / bkg |
|---|---|---|---|---|
| 270–310 | 5 / 9.0 | | 250–300 | 62 / 74.3 |
| 310–350 | 9 / 5.9 | | 300–350 | 46 / 53.3 |
| **350–390** | **12 / 4.6 ± 2.1** | | **350–400** | **38 / 37.5 ± 6.1** |
| 390–480 | 5 / 6.3 | | 400–460 | 34 / 30.5 |
| 480–660 | 5 / 5.4 | | 460–520 / 520–650 | 24 / 20.3, 31 / 24.7 |
| total | 66 / 61.1 | | total | 381 / 382.3 |

- The cut-based SR keeps 1.3–1.6× more GM signal than the ANN (A×ε 7.0% vs 4.64% at 375 GeV) with 6.3× more background. That is the sensitivity gap in one line *(inference)*.

### Cutflows (HEPData only; not printed in the paper)
Raw MC counts for GM 450 GeV, VBF W′ 500 GeV and DY W′ 1000 GeV. The VBF SR step keeps 27% of events after the WZ preselection for both VBF signals. The Drell–Yan SR step keeps 84%. For the VBF W′, the "≥ 3 baseline leptons" step keeps only 41%, against 91% for GM. This matches the paper's statement that generator-level cuts explain about half the GM/HVT A×ε gap. The HEPData captions call these "Tables 6–8", which do not exist in the arXiv v3 text (gap: likely auxiliary material).

## Automation surface

**Already automated:**
- The ANN VBF selection and its cut choice (by significance). Hyperparameter and input-variable scans, judged by loss in expected significance.
- The fake/non-prompt global matrix method, the fit, asymptotic CLs, a pseudo-experiment cross-check, and the global significance.
- Neutrino p_z root choice, tuned on truth.

**Laborious / manual:**
- **Building a second, cut-based analysis purely for reinterpretability.** Its own CR, fit, limits and four figures. This is effort spent because the ANN cannot be shipped *(inference: a released ONNX model would remove the need)*.
- Signal grids: GM at 25 GeV steps to 600 GeV; HVT A over 250 GeV–5 TeV with Model B by rescaling; VBF W′ separately.
- Systematic bookkeeping: theory uncertainties uncorrelated across regions and others correlated; chosen by hand.

**Machine-accessible:**
- **HEPData 129151 v2** (18 tables): post-fit m_WZ per process for all three SRs; σ×B limits ±1σ/±2σ for all five interpretations; sin θ_H for both VBF selections; A×ε per lepton channel; three cutflows.
- **Not released:** likelihood, CR distributions (Figs 5a,b, 6a,b, 11a,b), the ANN-score histogram, theory curves, width contours, the ANN itself, code.
- arXiv e-print not inspected. The remaining gaps are histograms and theory curves that a figure text layer would not turn into values *(inference)*.

**(inference)** The pair of ANN and cut-based limits on the same data is a ready-made benchmark for a reinterpretation agent. Given only the cut-based definition and public MC, can it reproduce Fig. 13 to within a stated tolerance? A reproduction of Fig. 9 would need the network.

## Notable data
| Item | Value | Context |
|---|---|---|
| Luminosity | 139 fb⁻¹ (± 1.7%) | 2015–2018 |
| VBF SR yields | 66 obs / 61 ± 6 exp | Table 3 |
| Drell–Yan SR yields | 2155 obs / 2155 ± 71 exp | Table 3 |
| Excess, H5± | 2.8σ local / 1.6σ global at 375 GeV | §8.2 |
| Excess, VBF W′ | 2.5σ local / 1.7σ global at 375 GeV | §8.2 |
| HVT Drell–Yan exclusion | < 2.4 TeV (A), < 2.5 TeV (B) | Fig 7 |
| ANN cut | > 0.82, tuned at 200 GeV | §5.3 |
| Cut-based / ANN expected σ×B | 1.45–1.93 (GM), 1.20–1.51 (W′) | HEPData (inference) |
| Asymptotic vs toys | agree < 500 GeV; ≤ 6–10% above | §8.4 |
| GM A×ε (ANN) | 1.98% (200) → 11.3% (1000) | HEPData Table 8 |

## Figures

| Fig | File | Shows | Recovered | Not recovered |
|---|---|---|---|---|
| 1 | `atlas-wz-res-2023-fig1.png` | Diagrams: (a) DY W′, (b) VBF W′, (c) VBF H5±, all → ℓℓℓν | Structure | — |
| 2 | `atlas-wz-res-2023-fig2.png` | DY A×ε vs m_W′, per channel | **HEPData Table 7**: 4.7% (300) → 21.7% (1000) → 9.1% (3000). At 3 TeV eνee and μνee fall to ~0.5% (ee collinearity) | — |
| 3 | `atlas-wz-res-2023-fig3.png` | ANN score, post-fit, WZ-QCD VBF CR and SR (0.82 line), four signal shapes normalised to data | Shape only: signals rise toward 1; data/post-fit in the three SR bins ≈ 1.3, 0.7, 1.15 — read | (gap) per-bin values; not on HEPData |
| 4 | `atlas-wz-res-2023-fig4.png` | ANN VBF A×ε: GM H5± and HVT W′ | **HEPData Tables 8, 9**: GM 1.98–11.3%, W′ 1.85–4.46% (peak 1000 GeV) | — |
| 5 | `atlas-wz-res-2023-fig5.png` | Post-fit m_WZ: (a) WZ-QCD DY CR, (b) ZZ DY CR, (c) DY SR with W′ 800 GeV and 1.4 TeV ×4 | (c) **HEPData Table 1** (22 bins, per process). (a,b): data within ~±20% of post-fit below 1 TeV — read | (gap) (a,b) per-bin values |
| 6 | `atlas-wz-res-2023-fig6.png` | Post-fit m_WZ: (a) WZ-QCD VBF CR, (b) ZZ VBF CR, (c) VBF SR with H5± 375 ×0.5 and W′ 600 ×4 | (c) **HEPData Table 2** (counts above). H5± 375 template puts roughly half its events in the 350–390 bin, with tails into 310–350 and 390–480 — read | (gap) (a,b) per-bin values; signal templates not on HEPData |
| 7 | `atlas-wz-res-2023-fig7.png` | DY σ×B(W′→WZ) limits 250–5000 GeV + HVT A/B theory | **HEPData Table 12** (obs/exp/bands, 37 points). Obs 1.7 pb (250) → 4.7 fb minimum (1700) | (gap) theory curves |
| 8 | `atlas-wz-res-2023-fig8.png` | VBF W′ σ×B limits 300–2000 GeV (ANN) + g_V c_H = 1–4 theory | **HEPData Table 13**. obs/exp 2.0–2.1 at 350–375 GeV, ~0.85 above 1 TeV | (gap) theory curves |
| 9 | `atlas-wz-res-2023-fig9.png` | GM (a) σ×B, (b) sin θ_H (ANN), Γ/m > 5% and > 10% shaded | **HEPData Tables 14, 15** (table above). Γ/m > 0.05 boundary: sin θ_H ≈ 1 at 450 → 0.70 (600) → 0.51 (800) → 0.41 (1000); > 0.1: 1 at 600 → 0.73 (800) → 0.57 (1000) — read. **Cross-checked:** Γ/m = s_H²Γ₁/m from [[logan-zaro-gm-h5-vbf-benchmark-2015]] Table XII gives 5%: 0.69 / 0.51 / 0.40 and 10%: 0.71 / 0.56 at the same masses (text-provenance; within 0.02 of the reads) | contours themselves not on HEPData, but reproducible from the note's width table |
| 10 | `atlas-wz-res-2023-fig10.png` | Cut-based VBF A×ε, GM and W′ | **HEPData Tables 10, 11**: GM 3.13–15.1%, W′ 3.62–7.75% | — |
| 11 | `atlas-wz-res-2023-fig11.png` | Cut-based post-fit m_WZ: (a) CR, (b) ZZ CR, (c) SR with H5± 375 and W′ 600 ×10 | (c) **HEPData Table 3** (counts above). H5± 375 template (unscaled) peaks ≈ 51 events/50 GeV in 350–400 — read | (gap) (a,b) |
| 12 | `atlas-wz-res-2023-fig12.png` | Cut-based VBF W′ limits | **HEPData Table 16** | (gap) theory curves |
| 13 | `atlas-wz-res-2023-fig13.png` | Cut-based GM σ×B and sin θ_H | **HEPData Tables 17, 18** (table above) | (gap) width contours (same as Fig 9b by eye) |

## Not extracted
- The full systematic list beyond Table 4 (quoted in Results).
- arXiv e-print (v3) source: not inspected.
- ATLAS auxiliary material (EXOT page): not examined. It is probably where the HEPData "Tables 6–8" cutflows come from.
- The local p₀ vs mass curve: not in the paper or HEPData (gap).

## Contradictions / tensions
- **Journal page number.** The raw file's frontmatter says EPJC 83 (2023) **663**. The PDF header and [[atlas-charged-higgs-vbf-combination-2024]] say **633**. 633 is used here; `raw/` is not edited.
- **"sin θ_H > 0.3 excluded for 200–1000 GeV" vs HEPData.** The observed ANN limit is 0.3027 at 350 GeV and 0.3017 at 375, so the claim holds only after rounding. Small, but it is the same kind of prose-vs-HEPData slippage logged on [[cms-charged-higgs-vbf-vv-2021]] and the combination.
- **CMS range as quoted here vs the wiki.** This paper describes CMS's GM limits as "sin θ_H ∼0.2–0.55 for 200–2000 GeV". [[cms-charged-higgs-vbf-vv-2021]] records 0.20–0.35 for 200–1500 GeV from HEPData. The paper cites two CMS refs [35, 36], and the wider span may include the separate WZ-only paper. Not resolved.
- **WZ-channel limits here vs in the combination.** At 375 GeV this paper gives σ×B 99.8 / 43.3 fb and sin θ_H 0.302 / 0.199 (obs/exp). The combination's WZ-only curve gives 104.4 / 44.7 fb and 0.308 / 0.201. The combination's is 3–5% weaker. Likely causes are 140.1 vs 139 fb⁻¹ and the re-harmonised CR set and systematics *(inference; neither paper explains it)*.
- **Excess: ANN vs cut-based selection.** See Results. The paper calls the two observed limits "consistent" near 375 GeV. The SR counts show the 350–390 GeV ANN excess (12 vs 4.6) has no counterpart in the cut-based 350–400 bin (38 vs 37.5).

## Open questions
- What fraction of the 12 ANN-SR events at 350–390 GeV are in the cut-based SR? The overlap between the two selections is not published, so it cannot be judged whether the cut-based non-excess contradicts the ANN excess or just dilutes it.
- The m_WZ resolution at 375 GeV is not quoted (gap). From the Fig. 6c template (read), about half of a 375 GeV signal lands in one 40 GeV bin. The 75 GeV gap to the W±W± peak in the combination is therefore about two bins.
- Would retraining at the excess mass (not at 200 GeV) sharpen or erase the feature? The single-cut-at-lowest-mass choice was made blind.

## Entities
[[atlas-experiment]], [[lhc]], [[hepdata]], [[monte-carlo-generator-stack]], [[higgs-boson]]

## Concepts
[[georgi-machacek-model]], [[heavy-vector-triplet]], [[vector-boson-scattering]], [[ml-in-hep-analysis]], [[cls-limit-setting]], [[profile-likelihood-ratio]], [[look-elsewhere-effect]], [[systematic-uncertainty-dominance]], [[signal-strength]]
