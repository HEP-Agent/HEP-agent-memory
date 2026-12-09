---
title: Vector boson scattering
type: concept
tags: [electroweak, vbs, ewsb, standard-model, measurement]
created: 2026-09-28
updated: 2026-11-30
sources: [atlas-same-sign-ww-jj-2024, cms-charged-higgs-vbf-vv-2021, atlas-charged-higgs-vbf-combination-2024, atlas-resonant-wz-lvll-2023, logan-zaro-gm-h5-vbf-benchmark-2015]
confidence: high
---

# Vector boson scattering

**Definition:** VV → VV (V = W, Z) scattering at a hadron collider. Two incoming quarks each radiate a weak boson, the bosons interact, and the quarks exit as two forward jets. It directly probes the gauge self-couplings and the Higgs's role in electroweak symmetry breaking.

## Why it matters
Without the Higgs, the longitudinal VV → VV amplitude grows with energy and violates unitarity at the TeV scale. In the SM, Higgs exchange cancels that growth (per [[atlas-same-sign-ww-jj-2024]], §1). VBS is therefore a test of *how* the [[higgs-boson]] unitarises the theory, not just whether it exists. It complements coupling fits like [[kappa-framework]]: VBS probes the energy dependence of the gauge sector, and κ fits probe on-shell rates. It is also the natural home of the quartic gauge coupling, which dimension-8 [[effective-field-theory]] operators modify.

## How it works
- **Signature:** two tagging jets with large m_jj and large |Δy_jj| in opposite hemispheres, with the boson decay products between them in rapidity. Colour-singlet exchange leaves a rapidity gap, so N_gap-jets and the Zeppenfeld centrality ξ_j3 are signal discriminants.
- **Coupling-order decomposition:** EW O(α⁶), interference O(α⁵α_s), QCD O(α⁴α_s²) are generated separately. EW VBS and EW non-VBS cannot be split gauge-invariantly, so "EW" is the signal. Triboson with V → jj *is* separable and is cut away with m_jj.
- **Channel choice:** same-sign W±W±jj has the best EW/QCD ratio ("order five" in the fiducial region), because gg/qg initial states are absent at LO. Its s-channel diagrams are SM-forbidden, which is also where a doubly charged scalar ([[georgi-machacek-model]]) would appear (per [[atlas-same-sign-ww-jj-2024]]).

## Where it shows up
- [[atlas-same-sign-ww-jj-2024]] — full-Run-2 ATLAS W±W±jj: σ_EW = 2.92 ± 0.22 (stat) ± 0.19 (syst) fb; statistics-dominated (7.4% vs 6.4% syst)
- [[cms-charged-higgs-vbf-vv-2021]] — CMS turns the same-sign WW **and WZ** VBS selections into a resonance search. The SM EW W±W± and WZ become backgrounds fixed to NLO-corrected predictions (NLO QCD+EW lowers LO EW W±W± by 10–15% and EW WZ by 10%). Selection: m_jj > 500 GeV, |Δη_jj| > 2.5, Zeppenfeld max z*_ℓ < 0.75 (W±W±) / 1.0 (WZ)
- [[atlas-charged-higgs-vbf-combination-2024]] — ATLAS combines its W±W±jj and WZjj VBS-based resonance searches in one fit. The WZ side uses an **ANN** (signal vs QCD+EW WZjj) in place of the plain m_jj/Δy_jj cut, and reconstructs m_WZ by solving for the neutrino p_z with a W-mass constraint. Post-fit EW W±W±jj normalisation 1.16 ± 0.11, QCD WZjj 0.73 ± 0.06.
- [[logan-zaro-gm-h5-vbf-benchmark-2015]] — theory input for the resonance interpretation of the VBS selections below: NNLO VBF cross sections for all five H5 charge states (H5⁰ → WW/ZZ, H5± → WZ, H5±± → W±W±), 200–2000 GeV at 13 TeV. VBF is the only production mode, since H5 is fermiophobic.
- [[atlas-resonant-wz-lvll-2023]] — the standalone ATLAS WZjj resonance search behind the combination. Two VBF selections on the same data: ANN (66 events in the SR) and cut-based m_jj > 500 GeV, |Δy_jj| > 3.5 (381 events). In both, EW WZjj is a background comparable to QCD WZjj (26 vs 29 events in the ANN SR, from HEPData). Also interprets VBF WZ in a fermiophobic [[heavy-vector-triplet]] W′
- [[monte-carlo-generator-stack]] — VBS needs a non-default parton-shower recoil: Pythia's global ISR recoil puts too much radiation in the central region, so dipole recoil is used (per [[atlas-same-sign-ww-jj-2024]])

## Debates / open problems
- **Theory precision lags.** The LO EW prediction has *zero* renormalisation-scale variation, so scale bands understate uncertainty. NLO EW corrections are −15%, and the data sit above every prediction (per [[atlas-same-sign-ww-jj-2024]]).
- **Polarisation.** The longitudinal–longitudinal fraction is the real EWSB probe and is not measured in the ingested source. TODO: ingest a polarised-W±W± measurement.
- HL-LHC reach: the channel is statistics-limited today, so it scales with luminosity (inference; see [[systematic-uncertainty-dominance]]).

## Related
[[effective-field-theory]] · [[georgi-machacek-model]] · [[logan-zaro-gm-h5-vbf-benchmark-2015]] · [[cms-charged-higgs-vbf-vv-2021]] · [[atlas-charged-higgs-vbf-combination-2024]] · [[atlas-resonant-wz-lvll-2023]] · [[heavy-vector-triplet]] · [[standard-model]] · [[higgs-boson]] · [[unfolding]]
