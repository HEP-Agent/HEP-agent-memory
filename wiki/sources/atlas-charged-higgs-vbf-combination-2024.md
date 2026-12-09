---
title: "ATLAS: VBF H5± → WZ + H5±± → W±W± combination, full Run 2 (2024)"
type: source
tags: [hep, atlas, bsm-search, georgi-machacek, charged-higgs, vector-boson-scattering, combination, cls, hepdata, look-elsewhere]
created: 2026-09-30
updated: 2026-11-30
author: The ATLAS Collaboration
published: 2024-07-15 (arXiv v1); v2 2024-12-10; Phys. Lett. B 860 (2025) 139137
url: https://arxiv.org/abs/2407.10798
raw: raw/2024-07-atlas-charged-higgs-vbf-combination.md
assets: atlas-hpm-vbf-2024
data: https://doi.org/10.17182/hepdata.153847.v2 (INSPIRE 2807795; 5 tables)
confidence: high
---

# ATLAS, combination of VBF H5± → WZ and H5±± → W±W± searches at 13 TeV (2024)

**One-line:** ATLAS fits its two full-Run-2 (140 fb⁻¹) VBF charged-Higgs searches in one simultaneous likelihood: H5± → WZ ([[atlas-resonant-wz-lvll-2023]]) and H5±± → W±W± ([[atlas-same-sign-ww-jj-2024]]). It sets the strongest [[georgi-machacek-model]] limits to date, excluding sin θ_H > 0.10–0.36 for m_H5 = 200–1500 GeV. The largest excess is at **375 GeV: 3.3σ local, 2.5σ global**.

## Why this source matters to this wiki

1. **It is the ATLAS counterpart of [[cms-charged-higgs-vbf-vv-2021]].** Both collaborations now have an H± + H±± joint fit, and both HEPData records hold per-channel limits. The ATLAS–CMS comparison on [[georgi-machacek-model]] can be made like-for-like in s_H instead of H±±-only against a combination.
2. **Combining did not strengthen the excess.** The W±W± channel alone already had a 2.5σ global excess (at 450 GeV). Adding WZ moves the most significant point to 375 GeV, keeps the local significance at 3.3σ, and leaves the global at 2.5σ. The two channels peak 75 GeV apart, but the model predicts one mass for both. This is a worked example for [[look-elsewhere-effect]]: adding more data did not raise the significance.
3. **A combination built from two published analyses, not a new one.** Both selections and every background method are reused. The new work is the choice of control regions (non-orthogonal CRs were dropped), which systematic uncertainties to correlate, and one fit. That kind of bookkeeping is a good fit for an agent *(inference)*.

## The physics

- **Model:** GM H5plane benchmark. The custodial fiveplet (H5±±, H5±, H5⁰) is degenerate at m_H5 and fermiophobic. B(H5± → WZ) = B(H5±± → W±W±) = 100%. σ and Γ ∝ sin²θ_H. The intrinsic width is < 5% in the probed space, below the resolution. Higher-order mass splittings of a few GeV inside the fiveplet are ignored.
- **Signal MC:** H± at NLO (MG5_aMC 2.7.2 + Pythia 8.186), H±± at LO (MG5_aMC 2.9.5 + Pythia 8.245), dipole-recoil shower. Normalised to NNLO GM cross sections, with scale/PDF/α_s uncertainties and a missing-NLO-EW uncertainty (per the Higgs XS WG recommendation, ref. [16] = [[logan-zaro-gm-h5-vbf-benchmark-2015]]: ±7% on σ). The NNLO cross sections cite both [15] (YR4) and [16]. LO vs NLO shapes show no significant difference.
- **Model-independent limits** are set on each state separately. The sin θ_H limit includes both at once.

## Selection and regions

| | H± SR (3ℓ) | H±± SR (2ℓ same-sign) |
|---|---|---|
| Leptons | 3; Z candidate = SFOS pair closest to m_Z, third lepton → W | same-sign pair |
| E_T^miss | > 25 GeV | > 30 GeV |
| VBF | m_jj > 100 GeV, then **ANN score > 0.82** (starts the SR at m_jj > 500 GeV in effect) | m_jj > 500 GeV, \|Δy_jj\| > 2.0 |
| Fit observable | **m_WZ**, with neutrino p_z from the W-mass constraint (smaller-\|p_z\| root; real part if complex; choice tuned on truth) | **m_T** (ℓℓ + E_T^miss) in 5 m_jj slices: 500 / 850 / 1450 / 2100 / 2550 / ∞ GeV |
| Main background | QCD + EW WZjj | EW W±W±jj; WZjj is 22% of expected yield; non-prompt/charge-flip/conversions 17% |

- The **ANN** is a binary classifier trained on H± signal against QCD + EW WZjj. The ANN < 0.82, m_jj > 500 GeV region is the QCD WZjj CR.
- **CRs in the simultaneous fit:** ZZ (4ℓ, no E_T^miss cut), low-m_jj (200–500 GeV, W±W± selection), QCD WZjj **from the WZ paper only**. The W±W± paper's own WZ CR (3ℓ, m_jj > 200, m_3ℓ > 106 GeV) overlaps it and is not orthogonal to the H± SR, so it was dropped. Swapping them changes the H±± extraction negligibly.
- **Floating:** signal, EW W±W±jj, QCD WZjj and ZZ. EW WZjj and QCD W±W±jj are fixed to SM within uncertainties.
- **Correlated across channels:** common experimental sources (luminosity etc.) and signal modelling.

## Results

- **Statistics dominate.** Removing all systematic uncertainties improves the expected sin θ_H limit by at most 5%. The largest systematics are GM signal theory, then JES. No nuisance parameter is significantly pulled or constrained.
- **Post-fit normalisations:** QCD WZjj **0.73 ± 0.06**, EW W±W±jj **1.16 ± 0.11**, ZZ **1.01 ± 0.15**. The paper calls these consistent with the input analyses.
- **Limits:** [[cls-limit-setting]], asymptotic approximation (checked against pseudo-experiments). σ×B for 200–1000 GeV (H±) and 200–3000 GeV (H±±); sin θ_H for 200–1500 GeV.
- **Observed exclusion sin θ_H > 0.10–0.36 for 200–1500 GeV.** The paper says the expected limit is 10–26% stronger than the separately published [17]/[18] limits and 10–50% stronger than CMS.
- **Excess:** the largest is at m_H5 = 375 GeV, local p = 5.7 × 10⁻⁴ (**3.3σ**), global p = 5.6 × 10⁻³ (**2.5σ**, Gross–Vitells trials factor). Separately: WZ 2.8σ local / 1.6σ global at 375 GeV; W±W± 3.2σ local / 2.5σ global at 450 GeV.

### Limits (HEPData 153847, text-provenance)

sin θ_H 95% CL upper limits (combined, and per channel from the same fit setup):

| m_H5 (GeV) | comb obs | comb exp (±1σ) | WZ obs / exp | W±W± obs / exp |
|---|---|---|---|---|
| 200 | 0.097 | 0.142 (−0.023/+0.028) | 0.201 / 0.218 | 0.103 / 0.151 |
| 300 | 0.126 | 0.170 | 0.207 / 0.223 | 0.141 / 0.193 |
| 350 | 0.239 | 0.168 | 0.308 / 0.204 | 0.226 / 0.203 |
| **375** | **0.262** | 0.167 (−0.027/+0.034) | **0.308** / 0.201 | 0.267 / 0.203 |
| 400 | 0.265 | 0.167 | 0.267 / 0.195 | 0.304 / 0.210 |
| **450** | 0.275 | 0.174 | 0.218 / 0.205 | **0.344** / 0.216 |
| 500 | 0.260 | 0.173 | 0.219 / 0.208 | 0.327 / 0.211 |
| 600 | 0.231 | 0.170 | 0.203 / 0.196 | 0.321 / 0.221 |
| 800 | 0.199 | 0.186 | 0.219 / 0.222 | 0.265 / 0.236 |
| 1000 | 0.226 | 0.227 | 0.279 / 0.283 | 0.278 / 0.276 |
| 1500 | — | — | — | 0.356 / 0.382 |

σ_VBF × B 95% CL limits in fb:

| m_H5 (GeV) | H± → WZ obs / exp | H±± → W±W± obs / exp |
|---|---|---|
| 200 | 117.7 / 138.6 | 38.3 / 82.2 |
| 300 | 69.3 / 80.4 | 39.7 / 74.7 |
| 350 | **118.3** / 52.1 | 79.9 / 64.2 |
| 375 | 104.4 / 44.7 | 98.5 / 57.3 |
| 400 | 70.1 / 37.2 | 113.9 / 54.4 |
| 425 | 41.6 / 32.7 | **125.1** / 50.7 |
| 450 | 37.1 / 33.0 | 117.0 / 46.4 |
| 500 | 30.5 / 27.4 | 86.3 / 35.9 |
| 1000 | 9.06 / 9.30 | 12.1 / 11.9 |
| 1500 | — | 5.51 / 6.33 |
| 3000 | — | 4.44 / 5.16 |

What the tables say *(inference, from HEPData 153847)*:
- **The combined curve stops at 1000 GeV**, where the WZ channel stops. The "0.36" in the headline 0.10–0.36 over 200–1500 GeV is the **W±W±-only** point at 1500 GeV. The combined observed range over 200–1000 GeV is 0.097–0.275.
- **Gain from combining over the better single channel:** 6–18% in expected sin θ_H (6% at 200–225 GeV, 12–18% from 275 GeV up). The paper's "10–26%" is measured against the *published* single-channel limits, a different baseline.
- **The observed limit is 1.4–1.6× the expected from 350 to 525 GeV** and 0.64–0.74 at or below 300 GeV. The low-mass deficit is mostly W±W± (obs/exp 0.68–0.73 at 200–300 GeV); WZ is only slightly low there (0.92–0.99 in sin θ_H).
- **The channels peak at different masses:** WZ obs/exp is largest at 350–375 GeV (2.3×), W±W± at 425–450 GeV (2.5×). At 450 GeV the WZ channel is at its expected limit (37.1 vs 33.0 fb).

### Post-fit yields (HEPData 153847, integrated from events/GeV × bin width)

| | H± SR (m_WZ) | H±± SR (m_T) |
|---|---|---|
| Data | 66 | 475 |
| Total background | 60.6 | 467.2 |
| Signal, m = 375, sin θ_H = 0.17 | 6.8 | 36.2 |
| Largest background | QCD WZjj 28.3, EW WZjj 26.5 | W±W±jj 306.5, WZjj 74.2, non-prompt 55.6 |

- **The WZ excess comes from one bin:** m_WZ 350–390 GeV has **12 observed vs 4.7 background** (signal template 3.5). The neighbouring bins are 9 vs 5.9 (310–350) and 5 vs 6.3 (390–480).
- **In W±W±, m_T 280–350 GeV** has 78 observed vs 58.4 background (signal template 11.4), the same bin the SM measurement mismodels ([[atlas-same-sign-ww-jj-2024]]).

## Automation surface

**Already automated:**
- ANN binary classifier (H± signal vs WZjj) defines the H± SR and QCD WZjj CR. The 0.82 cut is chosen by significance.
- The likelihood fit, CLs limits and asymptotic formulae; Gross–Vitells global p-value. The fit framework is not named (gap).
- Neutrino p_z reconstruction, with the root-choice rule tuned on generator truth.

**Laborious / manual:**
- **Harmonising two analyses into one likelihood.** Which CRs are orthogonal, which nuisance parameters to correlate (luminosity and signal theory are; others are not stated), and checking that swapping CRs has no effect. These are decisions a human made by inspection.
- The per-mass-point signal sample grid, at two different QCD orders for the two channels.
- The data-driven non-prompt, charge-flip and conversion estimates are inherited from the W±W± paper unchanged.

**Machine-accessible:**
- **HEPData 153847 v2**: post-fit m_WZ and m_T per process (data, total background with uncertainty, signal template), σ×B limits with ±1σ/±2σ bands for both states, and sin θ_H limits combined and per channel.
- ATLAS public page HDBS-2023-19 (figures, auxiliary material).
- **Not released:** the likelihood (no pyhf JSON), bin covariance, the m_jj-sliced m_T distributions actually fitted, the ANN, code.

**(inference)** The per-channel sin θ_H curves plus the combined curve give a ready-made check for an agent that approximates a combination from published limits alone: it can be scored against the real joint fit at 20 mass points. Without a likelihood or covariance, an ATLAS+CMS combination is still not possible here.

## Notable data
| Item | Value | Context |
|---|---|---|
| Luminosity | 140.1 ± 1.2 fb⁻¹ | 2015–2018 |
| Largest local excess | 3.3σ (p = 5.7 × 10⁻⁴) at 375 GeV | combined |
| Global significance | 2.5σ (p = 5.6 × 10⁻³) | combined |
| Per channel, local / global | WZ 2.8 / 1.6 σ (375 GeV); W±W± 3.2 / 2.5 σ (450 GeV) | §4 |
| sin θ_H exclusion (obs) | > 0.10–0.36, 200–1500 GeV | 0.36 is W±W±-only at 1500 (inference) |
| Norm factors | QCD WZjj 0.73 ± 0.06; EW W±W±jj 1.16 ± 0.11; ZZ 1.01 ± 0.15 | post-fit, B-only |
| Syst effect | ≤ 5% on expected sin θ_H | §3 |
| H± SR ANN cut | > 0.82 | |
| Illustrative signal | m = 375 GeV, sin θ_H = 0.17 (= expected limit there) | Fig. 4 |

## Figures

| Fig | File | Shows | Recovered | Not recovered |
|---|---|---|---|---|
| 1 | `atlas-hpm-vbf-2024-fig1.png` | VBF production and leptonic decay: (a) ZW⁻ → H5⁻ → ZW⁻ → ℓℓℓν, (b) W⁺W⁺ → H5⁺⁺ | Structure: both panels complete, incl. (b) W⁺W⁺ → ℓ⁺νℓ⁺ν | — (qualitative). Re-cropped 2026-09-30: the first crop cut (b) at the H5⁺⁺ decay vertex |
| 2 | `atlas-hpm-vbf-2024-fig2.png` | EW VBS diagrams: (a) triple-gauge vertex, (b) quartic vertex, (c) t-channel Higgs | Structure | — |
| 3 | `atlas-hpm-vbf-2024-fig3.png` | QCD VVjj diagrams; the two gg/qg-initiated ones are absent for W±W±jj | Structure | — |
| 4 | `atlas-hpm-vbf-2024-fig4.png` | Post-fit B-only (a) m_WZ in H± SR, (b) inclusive m_T in H±± SR, with the 375 GeV, sin θ_H = 0.17 signal overlaid | **Full per-bin, per-process yields from HEPData** (see Post-fit yields). Ratio panel: m_WZ 350–390 Data/Pred ≈ 2.6 (HEPData: 12 / 4.7); m_T 280–350 ≈ 1.33 (HEPData: 78 / 58.4) | (gap) the m_jj-sliced m_T distributions that were fitted; only the inclusive m_T is shown or published |
| 5 | `atlas-hpm-vbf-2024-fig5.png` | Limits: (a) σ×B H± → WZ 200–1000 GeV; (b) σ×B H±± → W±W± 200–3000 GeV; (c) sin θ_H 200–1500 GeV, combined with ±1σ/±2σ, per-channel obs/exp, Γ/m > 0.1 hatched | **Full values from HEPData** (tables above). Γ/m > 0.1 boundary: sin θ_H ≈ 1 at 600 GeV → ≈ 0.57 at 1000 → ≈ 0.38 at 1500 GeV — read | (gap) the Γ/m contour is not on HEPData |

## Not extracted
- The two input papers' full selection tables and systematic lists are on [[atlas-same-sign-ww-jj-2024]] and [[atlas-resonant-wz-lvll-2023]] (ingested 2026-11-29).
- The ATL-PHYS-PUB-2022-008 GM summary plot (ref. [27]), which adds neutral-H5 searches. Not ingested.
- ATLAS auxiliary figures on the HDBS-2023-19 page. Not examined.
- Local p-value vs m_H5 curve: not in the paper or HEPData (gap). Only the minima are quoted.

## Contradictions / tensions
- **W±W± local significance: 3.2σ here vs 3.3σ in [[atlas-same-sign-ww-jj-2024]]** (local p 5.5 × 10⁻⁴ there), both at 450 GeV and both 2.5σ global. The H±± σ×B limits also differ slightly: 125.1 vs 124.5 fb observed at 425 GeV, 116.95 vs 116.1 fb at 450 GeV. Likely causes: the QCD WZjj CR is swapped for the WZ paper's, and the luminosity is 140.1 vs 139 fb⁻¹ *(inference; the paper does not explain the difference)*.
- **QCD WZjj normalisation 0.73 ± 0.06 here vs μ_WZ^QCD = 0.67 ± 0.07** in [[atlas-same-sign-ww-jj-2024]]. They come from different CRs, so they are not strictly the same parameter. The paper says they are "consistent with" the inputs.
- **Headline range 0.10–0.36 vs the combined curve.** The combined curve ends at 1000 GeV (0.226). The upper end of the headline range is W±W± alone at 1500 GeV. This is the same kind of prose-vs-HEPData slippage as the CMS s_H range on [[cms-charged-higgs-vbf-vv-2021]].
- **WZ-only limits here vs the standalone paper.** At 375 GeV the WZ-only curve here gives σ×B 104.4 / 44.7 fb and sin θ_H 0.308 / 0.201 (obs/exp). [[atlas-resonant-wz-lvll-2023]] gives 99.8 / 43.3 fb and 0.302 / 0.199 (HEPData 129151). The curve here is 3–5% weaker. The post-fit SR background is 60.6 here vs 61.1 there. Likely causes are luminosity (140.1 vs 139 fb⁻¹) and the harmonised CR/systematic set *(inference)*.
- **ATLAS vs CMS.** CMS saw no significant excess in either channel. Its H± → WZ observed limit is above expected at 300–400 GeV, which is near ATLAS's 375 GeV WZ excess. The CMS W±W± fluctuation is at 500–600 GeV. See [[georgi-machacek-model]].

## Open questions
- Is the WZ excess (one 40 GeV bin, 12 vs 4.7) and the W±W± excess (m_T 280–350 GeV, where the SM measurement's m_T shape is also off) one state or two unrelated effects? The model requires one mass, but the channels peak at 375 and 425–450 GeV. The m_WZ resolution at 375 GeV is not quoted (gap), so whether 75 GeV apart is compatible cannot be judged from this paper. Partial answer from [[atlas-resonant-wz-lvll-2023]]: its 375 GeV signal template puts about half its events in the one 40 GeV bin 350–390 (Fig. 6c, read), so 75 GeV is about two bins.
- Would adding ATLAS's VBF H5⁰ → WW/ZZ searches (ref. [27]) push the global significance up or down? The paper puts that out of scope.
- An ATLAS+CMS GM combination at 350–450 GeV. Neither record publishes a likelihood.

## Entities
[[atlas-experiment]], [[lhc]], [[hepdata]], [[atlas-resonant-wz-lvll-2023]], [[monte-carlo-generator-stack]], [[higgs-boson]]

## Concepts
[[georgi-machacek-model]], [[vector-boson-scattering]], [[cls-limit-setting]], [[profile-likelihood-ratio]], [[look-elsewhere-effect]], [[ml-in-hep-analysis]], [[signal-strength]]
