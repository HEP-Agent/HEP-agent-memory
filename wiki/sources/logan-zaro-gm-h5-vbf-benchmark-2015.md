---
title: "Logan & Zaro: GM H5 VBF benchmark — cross sections and widths (LHCHXSWG-2015-001)"
type: source
tags: [hep, theory, benchmark, georgi-machacek, charged-higgs, doubly-charged-higgs, vector-boson-scattering, cross-sections, nnlo, lhchxswg]
created: 2026-11-30
updated: 2026-11-30
author: Heather E. Logan, Marco Zaro
published: 2015-04-30 (LHC Higgs Cross Section Working Group public note LHCHXSWG-2015-001; no journal, no arXiv)
url: https://cds.cern.ch/record/2002500
raw: raw/2015-04-logan-zaro-gm-h5-vbf-benchmark.md
assets: gm-h5-vbf-2015
data: raw/2015-04-logan-zaro-gm-h5-vbf-benchmark.tables.tsv (Tables I–X, 1170 rows: every sigma_1 row × LO/NLO/NNLO) and raw/2015-04-logan-zaro-gm-h5-vbf-benchmark.widths.tsv (Tables XI–XIII, 147 rows) — derived by tools/wiki-extract-tables, layout lhchxswg-2015-001; cite as Table N row k. No HEPData record. INSPIRE 1400940
confidence: high
---

# Logan & Zaro, recommendations for interpreting LHC searches for H5⁰, H5±, H5±± in VBF → VV (2015)

**One-line:** The LHC Higgs XS WG theory note that defines how VBF searches for the custodial fiveplet of the [[georgi-machacek-model]] are interpreted. It sets BR(H5 → VV) = 1, says points with Γ/m > 10% are theoretically disfavoured, and supplies the NNLO QCD VBF cross sections and tree-level widths that every experimental s_H limit in this wiki uses to normalise its signal.

## Why this source matters to this wiki

1. **It is where the experiments' H5plane assumptions come from.** [[atlas-charged-higgs-vbf-combination-2024]] (ref. [16]), [[atlas-same-sign-ww-jj-2024]] (ref. [101]) and [[cms-charged-higgs-vbf-vv-2021]] (ref. [21]) cite it for BR = 100%, the NNLO normalisation, the missing-NLO-EW uncertainty, and the Γ/m > 10% "disfavoured" hatching. [[atlas-resonant-wz-lvll-2023]] does not cite it; it cites the YR4 handbook and Logan–Reimer for the H5plane instead.
2. **Its width tables check numbers the wiki had only read off plots.** Γ/m = s_H² Γ₁/m₅ turns Table XII into the Γ/m boundaries of ATLAS WZ Fig. 9 exactly (see Notable data). The wiki's `— read` values agree to ≤ 0.02 in s_H.
3. **σ(VBF → H5) = s_H² σ₁.** One table per state at s_H = 1 covers all s_H. That is what lets the experiments turn a σ×B limit into an s_H limit.

## Key claims
- **Model** (§II.A). SM doublet + real triplet (Y = 0) + complex triplet (Y = 2), with a global SU(2)_L × SU(2)_R potential, so ρ = 1 at tree level. v_φ² + 8v_χ² = v² ≈ (246 GeV)². s_H ≡ sin θ_H = 2√2 v_χ / v; s_H² is the fraction of M_W², M_Z² from the triplets.
- **Spectrum.** Fiveplet (H5±±, H5±, H5⁰) at common mass m₅, triplet (H3±, H3⁰) at m₃, two singlets h, H mixing by angle α. The fiveplet has no doublet content, so it **does not couple to fermions**: no gluon fusion, no tt̄H-type production.
- **H5VV couplings** (Eqs. 8–15), all ∝ s_H. Relative to 2√(√2 G_F) M_V²: H5⁰W⁺W⁻ −s_H/√3, H5⁰ZZ +2s_H/√3, H5⁺W⁻Z s_H, H5⁺⁺W⁻W⁻ −√2 s_H. **For H5⁰ the WW:ZZ coupling ratio differs from the SM's, so SM-Higgs VBF cannot simply be rescaled.**
- **Γ(H5⁰ → WW)/Γ(H5⁰ → ZZ) → ½ at high mass**, against 2 for the SM Higgs (§I). Table XIII gives BR(H5⁰ → WW) = 0.413 at 200 GeV falling to 0.334 at 2 TeV.
- **H5± has a tree-level W±Z coupling.** In 2HDMs the H±W∓Z coupling only arises at one loop (§I). A doubly charged scalar decaying to W±W± indicates electroweak-breaking isospin > ½.
- **BR(H5 → VV) = 1 recommended** (Eq. 16). The alternatives are H5 → VH3 and H3H3, closed if m₃ ≥ m₅. Loop decays (γγ) only matter for m₅ ≪ 2M_V or s_H ≪ 1. In a GMCALC 1.0.1 scan with m₅ = 200–2000 GeV (perturbative unitarity, vacuum stability, b → sγ, S parameter), all three VV BRs exceed 99% in **> 98% of scan points**.
- **Below 200 GeV the recommendations don't apply.** Off-shell VV and other final states change the analysis.
- **Searches depend only on (m₅, s_H)** under BR = 1. Results should be shown in that plane (Fig. 1).
- **Benchmark lines** (Eq. 17): **s_H = 0.50 for m₅ ≤ 1000 GeV; s_H = 0.25 for m₅ ≤ 2000 GeV.**
- **Width.** Γ/m₅ is nearly identical for the three states and **stays below 10% for all points allowed** by the theory constraints (§III.B, Fig. 1). The upper bound on s_H above ≈ 500 GeV comes from tree-level perturbative unitarity of 2 → 2 VV/H scattering (§III.A).
- **Prior limit.** A recast of an ATLAS W±W±jj measurement (Chiang, Kanemura, Yagyu 2014) excludes H5±± for m₅ ≈ 140–400 GeV at s_H = 0.5.
- **Cross sections.** VBF@NNLO, structure-function approach (VBF as double DIS). Exact to NLO apart from LO interference terms below 0.1%; NNLO non-factorisable pieces are negligible. MSTW2008 at matching order, 68% CL. α_s(M_Z) = 0.13939 / 0.12018 / 0.11707 at LO / NLO / NNLO. μ_R, μ_F = virtuality of each quark line's V, varied independently over ×[½, 2]. Electroweak inputs: G_F = 1.16637×10⁻⁵ GeV⁻², M_W = 80.398, M_Z = 91.1876, Γ_W = 2.141, Γ_Z = 2.4952 GeV.
- **Size of corrections.** At 8 TeV, NLO raises LO by 6–7% (the paper's text; its tables give 3.4–8.7%, see Contradictions) and NNLO adds at most 1%. NNLO scale uncertainty ≲ 1%; PDF uncertainty ≈ 2%. Over the full 13 TeV tables the PDF uncertainty reaches 5.5% (H5⁻⁻ at 2 TeV).
- **Missing NLO EW:** ±7% on σ, ±12% on each partial width. Both are taken from the size of the SM Higgs NLO EW corrections below 700 GeV. For H5⁰, the total-width uncertainty is fully correlated (±12%) and the BR(WW) uncertainty fully anticorrelated (the maximally conservative choice).
- **Outlook.** Recommends a fully differential NLO+PS study (MG5_aMC) and says the full one-loop EW renormalisation of the GM model is the largest remaining theory gap.

## Entities
[[lhc]] · [[atlas-experiment]] · [[cms-experiment]] · [[monte-carlo-generator-stack]] · [[higgs-boson]]

## Concepts
[[georgi-machacek-model]] · [[vector-boson-scattering]] · [[standard-model]] · [[cls-limit-setting]]

## Notable data

All values are text-provenance (PDF text-layer tables). Every row of every table is in the derived TSVs named under `data:`; the selected rows below match them exactly (92 values checked 2026-11-30).

**NNLO σ₁ (s_H = 1) at √s = 13 TeV, pb** (Tables III, IV, VII, VIII, X; 49 mass points, 200–2000 GeV):

| m₅ (GeV) | H5⁺⁺ | H5⁻⁻ | H5⁺ | H5⁻ | H5⁰ |
|---|---|---|---|---|---|
| 200 | 2.476 | 1.063 | 1.735 | 1.130 | 1.340 |
| 300 | 1.430 | 0.5542 | 0.9794 | 0.6066 | 0.7385 |
| 400 | 0.9012 | 0.3195 | 0.6041 | 0.3584 | 0.4463 |
| 500 | 0.6013 | 0.1973 | 0.3957 | 0.2259 | 0.2866 |
| 600 | 0.4183 | 0.1277 | 0.2702 | 0.1490 | 0.1927 |
| 800 | 0.2198 | 0.05917 | 0.1378 | 0.07147 | 0.09531 |
| 1000 | 0.1245 | 0.03000 | 0.07572 | 0.03719 | 0.05123 |
| 1500 | 0.03609 | 0.006865 | 0.02085 | 0.009116 | 0.01332 |
| 2000 | 0.01210 | 0.001867 | 0.006692 | 0.002644 | 0.004074 |

**NNLO σ₁ at √s = 8 TeV, pb** (Tables I, II, V, VI, IX; 29 mass points, 200–1000 GeV):

| m₅ (GeV) | H5⁺⁺ | H5⁻⁻ | H5⁺ | H5⁻ | H5⁰ |
|---|---|---|---|---|---|
| 200 | 1.041 | 0.3838 | 0.6929 | 0.4187 | 0.5149 |
| 500 | 0.1945 | 0.05138 | 0.1203 | 0.06178 | 0.08271 |
| 1000 | 0.02610 | 0.004674 | 0.01487 | 0.006316 | 0.009325 |

**Tree-level widths Γ₁ (s_H = 1), GeV** (Tables XI–XIII; 200–2000 GeV):

| m₅ (GeV) | Γ₁(H5±± → W±W±) | Γ₁(H5± → W±Z) | Γ₁(H5⁰ → WW+ZZ) | BR(H5⁰ → W⁺W⁻) |
|---|---|---|---|---|
| 200 | 1.041 | 0.8974 | 0.8406 | 0.4129 +0.0594 −0.0570 |
| 300 | 5.794 | 5.459 | 5.369 | 0.3598 |
| 500 | 35.14 | 34.36 | 34.12 | 0.3432 |
| 800 | 158.1 | 156.8 | 156.3 | 0.3372 |
| 1000 | 315.7 | 313.9 | 313.4 | 0.3358 |
| 1500 | 1089 | 1086 | 1085 | 0.3344 |
| 2000 | 2600 | 2596 | 2595 | 0.3340 +0.0556 −0.0513 |

**Derived from Table XII *(inference — arithmetic on the tables)*:** Γ/m₅ = s_H² Γ₁/m₅.

| m₅ (GeV) | s_H at Γ/m = 5% | s_H at Γ/m = 10% | Γ/m at s_H = 0.5 | Γ/m at s_H = 0.25 |
|---|---|---|---|---|
| 600 | 0.692 | 0.978 | 2.6% | 0.7% |
| 800 | 0.505 | 0.714 | **4.9%** | 1.2% |
| 1000 | 0.399 | 0.564 | **7.8%** | 2.0% |
| 1500 | 0.263 | 0.372 | 18% | 4.5% |
| 2000 | 0.196 | 0.278 | 32% | 8.1% |

- Matches the Γ/m boundaries read off ATLAS WZ Fig. 9 ([[atlas-resonant-wz-lvll-2023]]): 5%: 0.70 / 0.51 / 0.41 at 600 / 800 / 1000 GeV; 10%: 0.73 / 0.57 at 800 / 1000. Agreement ≤ 0.02 in s_H.
- The 10% contour reaches s_H = 0.278 at 2 TeV, the same value as the top contour at the right edge of Fig. 1.
- **Charge asymmetry** *(inference)*: σ₁(H5⁺⁺)/σ₁(H5⁻⁻) at 13 TeV is 2.3 at 200 GeV, 4.2 at 1 TeV, 6.5 at 2 TeV. H5⁺/H5⁻ is 1.5 → 2.5. This is the valence u/d imbalance growing with x. A search that sums charges is dominated by the positive state at high mass.
- 13 TeV NNLO/LO = 1.04–1.10 across all states and masses; NNLO/NLO = 0.997–1.014. LO scale uncertainty reaches +23.4% (H5⁻⁻, Table IV).

## Automation surface
**Already automated:**
- Cross sections: VBF@NNLO (structure-function approach). Widths and parameter scan: GMCALC 1.0.1, a public code.
- The theory-constraint scan behind Fig. 1 (unitarity, vacuum stability, b → sγ, S).

**Laborious / manual:**
- **Shipping theory numbers as PDF tables.** 10 cross-section tables × 29–49 rows × 3 orders × (central, scale ±, PDF) plus 3 width tables, with no machine-readable release and no HEPData record. Every experiment re-transcribes them. This ingest parsed them from the PDF text layer with a ~30-line script; superscript-exponent formatting (`9.888 · 10−1`) is the main hazard *(inference)*.
- The EW uncertainties are stand-ins (±7%, ±12% borrowed from SM Higgs); a real NLO EW calculation was called out as missing.
- Fig. 1's scan points and contours are not released.

**Machine-accessible:**
- PDF text layer (CDS record 2002500; INSPIRE 1400940 hosts the identical file). CDS served a bot-challenge page to `curl` on 2026-11-30; INSPIRE did not.
- GMCALC (arXiv:1412.7387) can regenerate the widths and the scan.

**(inference)** The tables are a ready-made unit test for an agent that builds signal normalisations. Given m₅, s_H and a charge state, it should return s_H²σ₁ with scale ⊕ PDF ⊕ 7% EW, and Γ/m with a narrow-width flag. The experiments' own generation choices (s_H = 0.5 ≤ 800 GeV) are then checkable against Γ/m < 5%.

## Figures

| Fig | File | Shows | Recovered | Not recovered |
|---|---|---|---|---|
| 1 | `gm-h5-vbf-2015-fig1.png` | (m₅, s_H) plane, 200–2000 GeV × 0–0.8: red GMCALC 1.0.1 scan points allowed by theory + indirect constraints; Γ/m contours 0.10, 0.03, 0.01, 0.003 (top to bottom; H5⁰ solid, H5± long-dash, H5±± short-dash, nearly coincident); blue curve = W±W±jj recast exclusion (above is excluded) | Contour values from the caption. Allowed region's upper edge ≈ 0.70–0.72 at 200–400 GeV, ≈ 0.6 at 600, ≈ 0.45 at 1000, ≈ 0.27 at 2000 GeV — read. It lies below the 10% contour everywhere, as the text states. Blue curve rises from s_H ≈ 0.39 at 200 GeV through 0.5 at ≈ 400 GeV to 0.8 at ≈ 620 GeV — read (consistent with "140–400 GeV at s_H = 0.5"). Contours are reproducible exactly from Tables XI–XIII (above) | (gap) per-point scan content; scan density is not a probability and is not interpreted |

## Not extracted
- Nothing from the tables: the selected masses above are a summary, and **every row** (29 at 8 TeV, 49 at 13 TeV, LO/NLO/NNLO with asymmetric scale and PDF uncertainties; all three width tables with BR(H5⁰ → WW) ± EW) is in `raw/2015-04-logan-zaro-gm-h5-vbf-benchmark.tables.tsv` and `.widths.tsv`. Columns `table` and `row` give the printed Table N, row k. The raw `.md` is the authority; `tools/wiki-lint` re-parses both files from it on every run.
- Full Γ₁ tables at 20–50 GeV spacing and per-point BR(H5⁰ → WW) uncertainties beyond 200 and 2000 GeV.
- The H3 / singlet sector, beyond what is needed to justify BR = 1.

## Contradictions / tensions
- **The paper's "6–7%" NLO correction vs its own tables.** §III.A says NLO QCD corrections raise the LO cross section by 6–7% (8 TeV). Tables I, II, V, VI and IX give NLO/LO = 1.034–1.087, depending on the state: H5⁺⁺ 1.034–1.053, H5⁺ 1.038–1.058, H5⁰ 1.048–1.063, H5⁻ 1.062–1.074, H5⁻⁻ 1.082–1.087 (computed from the derived TSV). The text is a rounded mid-range, not a bound. Use the tables.
- **The note's benchmark line vs its own Fig. 1** *(inference)*. Eq. 17 recommends s_H = 0.5 up to m₅ = 1000 GeV. At 1000 GeV that gives Γ/m = 7.8%, above the 5% narrow-width assumption the experiments use ([[atlas-same-sign-ww-jj-2024]], [[cms-charged-higgs-vbf-vv-2021]]). The allowed region tops out at ≈ 0.45 there (Fig. 1 — read). At 800 GeV s_H = 0.5 gives Γ/m = 4.9%. The ATLAS searches switch to 0.25 above **800** GeV, not 1000, "to be compatible with present constraints" ([[atlas-same-sign-ww-jj-2024]]; [[atlas-resonant-wz-lvll-2023]] cites Logan–Reimer 2017 for this). This note's own Fig. 1 and Table XII already show both problems at 1000 GeV: s_H = 0.5 is above the allowed region and above Γ/m = 5%.
- **"Below 10%" vs the experiments' "below 5%".** The note says allowed points have Γ/m < 10%. The experiments assume < 5% for their narrow-width templates and shade 5–10% separately (ATLAS WZ Fig. 9). Those are two different statements: a theory limit and a resolution assumption.

## Open questions
- Is there a machine-readable release of these tables (Higgs XS WG twiki, YR4 handbook arXiv:1610.07922 tables)? YR4 likely reproduces or updates them; not checked.
- Do the 13 TeV numbers used by the Run 2 searches come from this note unchanged, or from a later YR4 update? ATLAS combination cites both [15] (YR4) and [16] (this note) for NNLO.
- An NLO EW calculation for the GM model would replace the ±7% / ±12% placeholders. Has one appeared since 2015? (gap)
