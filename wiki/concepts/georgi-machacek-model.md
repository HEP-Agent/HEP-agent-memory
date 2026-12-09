---
title: Georgi–Machacek model
type: concept
tags: [bsm, extended-higgs-sector, doubly-charged-higgs, charged-higgs, search]
created: 2026-09-28
updated: 2026-11-30
sources: [logan-zaro-gm-h5-vbf-benchmark-2015, atlas-same-sign-ww-jj-2024, cms-charged-higgs-vbf-vv-2021, atlas-charged-higgs-vbf-combination-2024, atlas-resonant-wz-lvll-2023]
confidence: medium
---

# Georgi–Machacek model

**Definition:** An extended Higgs sector that adds one real and one complex isospin triplet to the SM doublet, arranged to preserve custodial symmetry (ρ = 1 at tree level). It predicts a fermiophobic custodial fiveplet that includes a **doubly charged H5±±** coupling to W±W± and a **singly charged H5±** coupling to WZ.

## Why it matters
It is the standard benchmark for the SM-forbidden s-channel slot in same-sign [[vector-boson-scattering]] (Fig. 1d of [[atlas-same-sign-ww-jj-2024]]). A VBF-produced H5±± → W±W± gives exactly the W±W±jj final state, so the same selection that measures the SM process searches for it. H5± → WZ does the same for WZjj.

## How it works
- **Spectrum:** custodial fiveplet H5 (H5±±, H5±, H5⁰), which couples to W/Z, is fermiophobic, and is mass-degenerate at tree level (m_H5); triplet H3 (including an H3±), with fermion couplings only; two CP-even singlets h (≈125 GeV, SM-like) and H.
- **sin θ_H ≡ s_H** sets the triplet contribution to the W/Z masses: s_H² is the fraction of m_W² from the triplet vev (s_H = 2√2 v_χ/v). The VBF H5 rate ∝ s_H². ATLAS writes sin θ_H; CMS writes s_H ([[cms-charged-higgs-vbf-vv-2021]]).
- **Couplings, all ∝ s_H** (per [[logan-zaro-gm-h5-vbf-benchmark-2015]]): H5⁰WW −s_H/√3, H5⁰ZZ +2s_H/√3, H5⁺W⁻Z s_H, H5⁺⁺W⁻W⁻ −√2 s_H, in units of the SM-like 2√(√2G_F)M_V². Two consequences: H5± couples to WZ **at tree level** (one loop in a 2HDM), and **Γ(H5⁰→WW)/Γ(H5⁰→ZZ) → ½** at high mass against 2 for the SM Higgs, so H5⁰ VBF is not a rescaled SM-Higgs VBF.
- **H5plane benchmark — the conventions all come from one 2015 note.** [[logan-zaro-gm-h5-vbf-benchmark-2015]] (LHCHXSWG-2015-001, cited by the ATLAS combination, ATLAS W±W±jj and CMS):
  - BR(H5 → VV) = 1. H5 → VH3 / H3H3 are closed when the triplets are heavier; in a GMCALC scan the VV BRs exceed 99% at > 98% of points.
  - σ(VBF → H5) = s_H² σ₁ and Γ = s_H² Γ₁, tabulated at s_H = 1: NNLO QCD (VBF@NNLO) for 200–1000 GeV at 8 TeV and 200–2000 GeV at 13 TeV. Theory uncertainty: scale ≲ 1%, PDF 2–5.5%, plus ±7% for missing NLO EW (±12% on widths). The EW term is the one that matters.
  - Allowed points have **Γ/m < 10%**; above that the model is disfavoured by perturbative unitarity / vacuum stability. That is the hatched/shaded region in Fig. 12b of [[atlas-same-sign-ww-jj-2024]] and Fig. 8 of [[cms-charged-higgs-vbf-vv-2021]].
  - Searches depend only on (m₅, s_H), so results go in that plane. Valid only for m₅ ≥ 200 GeV.
  - Benchmark lines: s_H = 0.5 for m₅ ≤ 1000 GeV, 0.25 for ≤ 2000 GeV.
- **Narrow width is a separate, experimental assumption.** The signal templates assume Γ/m ≲ 5% (resolution). Γ/m = s_H²Γ₁/m₅: s_H = 0.5 gives 4.9% at 800 GeV and 7.8% at 1000 GeV. The 5% boundary is s_H = 0.69 / 0.51 / 0.40 at 600 / 800 / 1000 GeV (per [[logan-zaro-gm-h5-vbf-benchmark-2015]], arithmetic on Table XII). The ATLAS searches switch from 0.5 to 0.25 above **800** GeV, not the note's 1000, "to be compatible with present constraints" (Logan–Reimer 2017, per [[atlas-resonant-wz-lvll-2023]]). That also keeps every sample under 5% *(inference)*. The note's own Fig. 1 puts s_H = 0.5 outside the allowed region by ≈ 1000 GeV (read).
- **Search observable:** m_T of the leptons + E_T^miss, which separates a resonance from the non-resonant continuum. CMS fits it in 2D with m_jj.
- **One multiplet, two searches.** Because H5± and H5±± are degenerate, a model-parameter limit can use both. The model-independent σ×B limits set the other state to zero; the s_H limit includes both at once ([[cms-charged-higgs-vbf-vv-2021]]).

## Where it shows up
- [[logan-zaro-gm-h5-vbf-benchmark-2015]] — the theory input (2015): conventions, NNLO σ₁ and Γ₁ tables. Not a search. Records a 2014 recast of ATLAS W±W±jj that excluded H5±± at m₅ ≈ 140–400 GeV for s_H = 0.5.
- [[atlas-same-sign-ww-jj-2024]] — H±± only. Observed exclusion sin θ_H > 0.11–0.42 for m_H5 = 200–1500 GeV. Local 3.3σ / **global 2.5σ** excess at 450 GeV; σ×B = 72 ± 25 fb at best fit.
- [[atlas-charged-higgs-vbf-combination-2024]] — ATLAS H±± + H± combination, 140 fb⁻¹; the strongest limits to date. Observed exclusion sin θ_H > 0.10–0.36 for 200–1500 GeV (the combined curve stops at 1000 GeV; 0.36 is W±W± alone at 1500). Largest excess **375 GeV, 3.3σ local / 2.5σ global**. Per channel: WZ 2.8/1.6σ at 375 GeV, W±W± 3.2/2.5σ at 450 GeV.
- [[atlas-resonant-wz-lvll-2023]] — ATLAS **H± → WZ alone**, 139 fb⁻¹, the WZ input to the combination. ANN VBF selection: observed sin θ_H limit 0.18–0.30 for 200–1000 GeV, **2.8σ local / 1.6σ global at 375 GeV**. A cut-based VBF selection on the same data is published for reinterpretation; its expected limits are 1.20–1.39× weaker in sin θ_H.
- [[cms-charged-higgs-vbf-vv-2021]] — H±± and H± together, 137 fb⁻¹. Observed exclusion s_H > 0.20–0.35 for 200–1500 GeV. No significant excess, and no significance quoted. Observed limit above expected +1σ for H±± at 500–600 GeV and for H± at 300–400 GeV.

## ATLAS vs CMS on the 450 GeV excess (H±± only)

H±± σ_VBF × B limits in fb, from both HEPData records (full table on [[cms-charged-higgs-vbf-vv-2021]]):

| m (GeV) | ATLAS obs / exp | CMS obs / exp |
|---|---|---|
| 400 | 113.0 / 54.3 | 87.2 / 73.0 |
| 450 | 116.1 / 46.5 | — |
| 500 | 86.1 / 36.0 | 78.7 / 48.6 |

*(inference, from the two records)*
- ATLAS is ≈ 25–35% more sensitive in H±± alone at these masses.
- The CMS observed limits (78.7–87.2 fb) sit **above** the ATLAS best fit (72 ± 25 fb). CMS's non-observation does not exclude the ATLAS signal size.
- CMS also fluctuates up at 500 GeV (obs/exp 1.6, against 2.4 for ATLAS).
- In s_H the two expected limits are equal at 500 GeV (0.239 each), because CMS adds the WZ channel.

## ATLAS vs CMS, both combined (s_H / sin θ_H)

Now that both have an H± + H±± fit, they can be compared like-for-like. Values are from HEPData 153847 and 102461:

| m (GeV) | ATLAS comb obs / exp | CMS obs / exp |
|---|---|---|
| 200 | 0.097 / 0.142 | 0.208 / 0.193 |
| 300 | 0.126 / 0.170 | 0.263 / 0.219 |
| 400 | 0.265 / 0.167 | 0.275 / 0.237 |
| 500 | 0.260 / 0.173 | 0.294 / 0.239 |
| 600 | 0.231 / 0.170 | 0.282 / 0.248 |
| 1000 | 0.226 / 0.227 | 0.297 / 0.304 |

*(inference)*
- ATLAS's expected limit is 22–31% stronger at every matched point, inside the paper's quoted "10–50%".
- **At 400–500 GeV the two observed limits are close** (0.26–0.27 vs 0.28–0.29). ATLAS's excess lifts its observed limit up to about where CMS's own upward fluctuation leaves it. Below 300 GeV they go opposite ways: ATLAS is under its expected limit, CMS is over.
- The WZ channels are very different in sensitivity. The ATLAS H± → WZ expected σ×B limit is 2–5× stronger than CMS's at 200–500 GeV (e.g. 37.2 vs 181 fb at 400 GeV). CMS's s_H sensitivity leans on W±W±; ATLAS's gets real weight from WZ.

## Debates / open problems
- **Excess vs mismodelling.** The same m_T region is where the SM differential measurement fails (p = 0.043). Adding H±± pulls μ_EW from 1.15 to 0.79, so the "signal" and a generator shape defect are not separable in this fit ([[atlas-same-sign-ww-jj-2024]]; see [[look-elsewhere-effect]]).
- **No joint likelihood.** Neither record publishes a likelihood, so an ATLAS+CMS statement at 400–500 GeV can only be approximate. The CMS record does have a 58-bin covariance matrix ([[hepdata]]).
- **H± should follow H±±.** A real degenerate H5 would show up in both W±W± and WZ at the same mass. CMS's WZ fluctuation is at 300–400 GeV and its W±W± fluctuation at 500–600 GeV, which does not look like one state *(inference)*. **ATLAS shows the same split:** WZ obs/exp peaks at 350–375 GeV, W±W± at 425–450 GeV ([[atlas-charged-higgs-vbf-combination-2024]]). Combining the two moved the best point to 375 GeV but left the global significance at 2.5σ, the same as W±W± alone. Both experiments' WZ channels fluctuate up near 300–400 GeV, which is a weak coincidence worth tracking *(inference)*.
- **The ATLAS WZ excess is one bin, and one selection.** m_WZ 350–390 GeV: 12 observed vs 4.7 background, in a 66-event SR ([[atlas-charged-higgs-vbf-combination-2024]]). The standalone paper's **cut-based** VBF SR (381 events) sees **38 vs 37.5** in its 350–400 GeV bin. Its observed/expected sin θ_H is 1.06 at 375 GeV, against 1.52 for the ANN. It shows only a broad, mild 1.11–1.17 excess from 400 to 600 GeV ([[atlas-resonant-wz-lvll-2023]], HEPData 129151). The event overlap between the two selections is not published, so whether this dilutes the excess or contradicts it cannot be decided from public data *(inference)*.
- **Spin is untested.** The same 375 GeV WZ excess is quoted as 2.5σ local for a vector [[heavy-vector-triplet]] W′. Only m_WZ is fitted, so a scalar H5± and a vector W′ are not distinguished ([[atlas-resonant-wz-lvll-2023]]).

## Related
[[vector-boson-scattering]] · [[logan-zaro-gm-h5-vbf-benchmark-2015]] · [[atlas-charged-higgs-vbf-combination-2024]] · [[atlas-resonant-wz-lvll-2023]] · [[heavy-vector-triplet]] · [[exotic-higgs-decays]] · [[higgs-boson]] · [[cls-limit-setting]] · [[look-elsewhere-effect]] · [[cms-experiment]]
