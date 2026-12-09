---
title: "ATLAS: A detailed map of Higgs boson interactions (Run 2 combination, 2022)"
type: source
tags: [hep, higgs, atlas, run2, combination, statistics]
created: 2026-08-19
updated: 2026-09-15
author: The ATLAS Collaboration (~2,900 authors)
published: 2022-07-04
url: https://doi.org/10.1038/s41586-022-04893-w
raw: raw/2022-07-atlas-higgs-boson-interactions-map.md
assets: atlas-higgs-2022
license: CC BY 4.0
confidence: high
---

# ATLAS Run 2 Higgs combination (2022)

**One-line:** The ten-years-after paper — every ATLAS Run 2 Higgs measurement fitted in a single global likelihood, mapping the [[higgs-boson]]'s couplings to every accessible particle, and finding the [[standard-model]] intact everywhere.

Published alongside a companion paper from [[cms-experiment]] in the same issue of Nature.

## The measurement

| | |
|---|---|
| Dataset | Run 2, 2015–2018, pp at 13 TeV, 139 fb⁻¹ |
| Statistics | ~9 million Higgs bosons produced; **~0.3% experimentally accessible**; 30× the discovery dataset |
| Assumed mass | 125.09 GeV (ATLAS+CMS combined) |
| Method | product likelihood over all input analyses; [[profile-likelihood-ratio]] test statistic; asymptotic formulae |
| Systematics | **>2,600 sources** in the combined likelihood |

## Key claims

- **Global [[signal-strength]] μ = 1.05 ± 0.06** = 1.05 ± 0.03 (stat) ± 0.03 (exp) ± 0.04 (sig. th.) ± 0.02 (bkg. th.). Consistent with the SM. Both experimental and theoretical uncertainties are ~2× smaller than Run 1; total uncertainty ~30% below the partial-Run-2 combination.
- **Three production processes newly observed**: *WH* at 5.8σ (expected 5.1), *ZH* at 5.0σ (5.5), and combined *ttH*+*tH* at 6.4σ (6.6). ggF and VBF cross-sections now measured to **7%** and **12%**.
- **H→bb̄ observed at 7.0σ** (expected 7.7). γγ, ZZ, WW, ττ branching fractions measured to 10–12%.
- **Second-generation couplings are emerging, not established**: *H→μμ* 2.0σ (expected 1.7), *H→Zγ* 2.3σ (expected 1.1). Neither is an observation.
- **[[kappa-framework]] fits**: κ_V = 1.035 ± 0.031 and κ_F = 0.95 ± 0.05, with +39% correlation between them. Couplings to *t*, *b*, *τ* known to 7–12%; to *W*, *Z* to ~5%.
- **Charm**: with κ_c free, κ_c < 5.7 (expected 7.6) at 95% CL — better than the 8.5 (12.4) limit from the standalone *H→cc̄* analysis, *despite* looser assumptions, because the total-width parameterization propagates constraints from every other channel.
- **Limits on non-SM decays**: B_undetected < 0.12 (expected 0.21), B_invisible < 0.13 (expected 0.08). The invisible limit beats the best direct ATLAS search (0.145).
- **[[simplified-template-cross-sections]]**: 36 kinematic regions measured simultaneously, all SM-consistent, with much-extended reach at high Higgs transverse momentum where BSM effects would be enhanced.
- Run 2 analyses gained **up to 50% more sensitivity than luminosity scaling alone** — from better reconstruction under high pile-up, boosted *H→bb̄* techniques, more simulated events, finer kinematic binning, and improved theory predictions.

## Notable data

| Quantity | Value |
|---|---|
| Production shares | ggF 87% · VBF 7% · VH 4% · ttH ~1% · bbH ~1% · tH 0.05% |
| Branching fractions | bb̄ 58% · WW 22% · ττ 6% · ZZ 3% · cc̄ 3% · γγ 0.2% · Zγ 0.2% · μμ 0.02% |
| SM invisible BR | 0.1% |
| Higgs lifetime | 1.6 × 10⁻²² s |
| Trigger | 40 MHz bunch crossings → <100 kHz (L1) → ~1 kHz to disk |
| tH upper limit | 15 × SM observed (7 expected), −56% correlated with ttH |

Figure 5 (`raw/assets/atlas-higgs-2022-fig5.png`) is the paper's central image: coupling strength versus particle mass, on the SM line across three decades from μ (0.1 GeV) to *t* (173 GeV), with *c* present only as an upper limit.

## Figures

This source is an **Obsidian web clip, not a PDF** — its 7 figures were captured at ingest as
`raw/assets/atlas-higgs-2022-figN.png` and are linked inline in the raw file. It is the only
source here that never lost its figures. **All 7 now read** (2026-09-15); before that the page
recorded captions only. Note these are the clip's own web-resolution images, not re-renders,
so Figs 2 and 3 in particular are small and their error bars are read coarsely.

| Fig | File | Shows | Recovered |
|---|---|---|---|
| 1 | `atlas-higgs-2022-fig1.png` | Feynman diagrams for Higgs production and decay | Schematic |
| 2 | `atlas-higgs-2022-fig2.png` | (a) production cross-sections, (b) branching fractions, each with a ratio-to-SM panel | Cross-sections span **~50 pb (ggF+bbH) down to ~0.08 pb (tH)**, five orders of magnitude on one log axis; branching fractions ~0.6 (bb̄) down to ~2×10⁻⁴ (μμ). Every ratio-to-SM is consistent with 1; tH has by far the loosest constraint (ratio ~3 with an error bar spanning −10 to +10 on its own axis). Systematic band drawn separately from the total — read |
| 3 | `atlas-higgs-2022-fig3.png` | Ratio of observed to predicted SM rate for production × decay combinations | A 6×6 grid (tH, ttH, ggF+bbH, VBF, WH, ZH) × (bb, WW, ττ, ZZ, γγ, μμ). Nearly all consistent with 1; the visibly loose cells are **WH/ZH → WW (central values ~2–3)** and the γγ column for tH/ttH, which runs on a −5 to +10 axis. No cell shows a significant deviation — read |
| 4 | `atlas-higgs-2022-fig4.png` | 68% / 95% CL contours in the (κ_V, κ_F) plane | Best fit at **(κ_V ≈ 1.035, κ_F ≈ 0.952)**, SM (1,1) comfortably inside 68%. The ellipse is visibly tilted along the diagonal — the **+39% correlation** the text quotes, drawn — read |
| 5 | `atlas-higgs-2022-fig5.png` | Reduced coupling-strength modifiers vs particle mass, log–log, against the SM line | Six measured points on a straight SM line over three decades of mass: μ (~0.1 GeV, ~5×10⁻⁴), τ (~1.8, ~6.5×10⁻³), b (~2.7, ~10⁻²), W (~80, ~0.35), Z (~91, ~0.4), t (~172, ~0.9). Lower panel: κ ratios all consistent with 1 — μ 1.07 (largest error), τ ~0.94, b ~0.90, Z ~1.01, W ~0.99, t ~0.94. **κ_c appears only as a grey upper-limit arrow** when left free, at ~0.6 GeV — the one coupling with no measurement — read |
| 6 | `atlas-higgs-2022-fig6.png` | Coupling modifiers with BSM loop contributions, two fit scenarios | Nine modifiers κ_Z, κ_W, κ_t, κ_b, κ_τ, κ_μ, κ_g, κ_γ, κ_Zγ, each shown for `B_inv = B_u = 0` (solid) and `B_inv` free (dashed). All consistent with 1 except **κ_Zγ, which sits high at ≈1.38** with a wide interval reaching ~1.7. κ_Z and κ_W carry a hatched "parameter value not allowed" band above 1 in the second scenario (the κ_V ≤ 1 constraint). Bottom panel: 95% limits **B_inv ≲ 0.13 and B_u ≲ 0.12** — read |
| 7 | `atlas-higgs-2022-fig7.png` | Cross-sections in kinematic regions — the [[simplified-template-cross-sections]] grid | A full STXS tree: gg→H split by p_T^H and jet multiplicity, qq→qqH split by m_jj and p_T^H, then V(ℓℓ,ℓν)H, ttH and tH. Roughly **two dozen separate measured bins**, each with data, systematic band and SM prediction, spanning pb at low p_T down to fb in the high-p_T tails. Uncertainties grow sharply with p_T and every bin remains consistent with the SM — read |

## Not extracted

- Nothing locked in the images. The caveat is resolution, not coverage: these are the web
  clip's own PNGs, so Figs 2–3 are small and their error bars are read coarsely. If a precise
  value from either is ever load-bearing, go to the paper rather than the clip. **(caveat)**

## Not extracted

- Figs 2–7 present in `raw/assets/` but never read into this page; the numeric claims here all
  come from the clip's body text. **(gap)** — a finite task, the images are already local.

## Automation surface

- **Already automated (per the paper):** production-process assignment within each decay mode is done "mostly via dedicated machine-learning approaches" — see [[ml-in-hep-analysis]]. Two-level trigger discards >99.99% of collisions in real time. Full detector simulation, reconstruction, and calibration run as an "extensive software suite". Statistical modelling runs on [[root-roofit]].
- **Described as hard:** propagating >2,600 systematic uncertainty sources coherently across ~20 input analyses, deciding which nuisance parameters correlate across which analyses (only "a few components" correlate between full-Run-2 and 2015–16 analyses, because of differing assessments, reconstruction algorithms, and software releases). Merging [[simplified-template-cross-sections]] regions when input sensitivity is too thin. This is bookkeeping at a scale where an agent is plausibly useful *(inference)*.
- **Machine-accessible artefacts:** results on [[hepdata]] (doi:10.17182/hepdata.130266); ATLAS data-reduction software on Zenodo (record 4772550); ROOT/RooFit/RooStats on Zenodo (record 3895852). Config and post-processing code is **"available upon request"** — a hole in the reproducibility chain.

## Downstream

The **B_undetected ≲ 12%** bound from this combination is the motivation cited by [[atlas-exotic-higgs-4b-6b-2025]], which searches directly in that window for H → 2a → 4b/6b and finds nothing at the 4–25% level on σ(ZH)/σ_SM × B. Coupling fits bound what the Higgs decays into indirectly; that search looks. See [[exotic-higgs-decays]].

## Contradictions / tensions

- **Systematics now exceed statistics** for the most precisely measured parameters — global μ (5% systematic vs 3% statistical), ggF, VBF, and the WW and ττ branching fractions. More luminosity alone will not improve these. See [[systematic-uncertainty-dominance]]. Statistical uncertainty still dominates κ_μ, κ_Zγ, κ_c, and B_u.
- Mild fluctuations worth watching, neither significant: *ZH* observed **below** expectation (5.0σ vs 5.5σ), *Zγ* observed **above** (2.3σ vs 1.1σ).
- **Not the general HEP condition.** [[severi-quantum-tops-entanglement-2022]] quotes statistical uncertainties only, with systematics explicitly out of scope. Both papers are internally consistent — a mature combination versus a frontier projection — but the wiki should not read "systematics dominate" as a universal fact. See [[systematic-uncertainty-dominance]].

## Provenance caveat

A **Correction** to this paper was published 2022-12-06 (doi:10.1038/s41586-022-05581-5). Not yet retrieved — flagged in [[synthesis]] as a live tension. Any number quoted here should be re-checked against it before being treated as final.

## Open questions

- The **[[higgs-self-coupling]]** is untouched by this analysis and is the single largest unmeasured property. HL-LHC promises ~20× the dataset.
- Does the charm coupling become accessible before HL-LHC, or does κ_c stay a limit?
- What would it take to make the combination itself reproducible end-to-end, given that the configuration code is request-only?

## Related
[[atlas-experiment]] · [[lhc]] · [[cern]] · [[higgs-boson]] · [[standard-model]] · [[kappa-framework]] · [[signal-strength]] · [[profile-likelihood-ratio]] · [[simplified-template-cross-sections]] · [[systematic-uncertainty-dominance]] · [[ml-in-hep-analysis]]
