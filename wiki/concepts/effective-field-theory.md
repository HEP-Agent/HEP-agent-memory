---
title: Effective field theory (SMEFT, dimension-8 aQGC)
type: concept
tags: [eft, smeft, aqgc, bsm, interpretation, unitarity, statistics]
created: 2026-09-28
updated: 2026-09-28
sources: [atlas-same-sign-ww-jj-2024]
confidence: medium
---

# Effective field theory

**Definition:** A model-agnostic parametrisation of heavy new physics. The SM Lagrangian is extended by higher-dimension operators, L = L_SM + Σ c_i^(6)/Λ² O_i^(6) + Σ c_j^(8)/Λ⁴ O_j^(8), and experiments constrain the Wilson coefficients f_i/Λ^n instead of testing one named model.

## Why it matters
It is how a measurement becomes a search without choosing a model. [[vector-boson-scattering]] uses **dimension-8** operators because they are the lowest-dimension ones that change quartic gauge couplings (aQGC) without touching triple gauge couplings. That makes D-8 the operator family specific to VBS (per [[atlas-same-sign-ww-jj-2024]], §8).

## How it works
- **Operator families (Eboli basis):** scalar O_S (four Higgs covariant derivatives), mixed O_M (two derivatives + two field strengths), tensor O_T (four field strengths). W±W±jj constrains S0/S2 (tied, as "S02"), S1, M0, M1, M7, T0, T1, T2.
- **Amplitude decomposition.** σ(c) = SM + c·interference + c²·quadratic (+ c_i c_j cross terms). Each term is generated once, and any coefficient value is a reweighted sum. This avoids a sample per coefficient value or per-event matrix-element reweighting.
- **Fit.** A binned [[profile-likelihood-ratio]] on one high-energy-sensitive observable (m_ℓℓ for W±W±jj). Intervals come from Wilks' theorem, with a pseudo-experiment cross-check.
- **Unitarisation by clipping.** EFT amplitudes grow as E⁴/Λ⁴ and eventually violate unitarity. Clipping removes the EFT contribution above M_cut in parton-level m_VV and keeps the SM there. The honest result is a *curve*, limit vs M_cut, together with a unitarity bound curve; where the two cross is the only physically consistent point.

## What the numbers look like
From [[atlas-same-sign-ww-jj-2024]] (Table 8, HEPData 21–28):
- Unclipped observed f_T0/Λ⁴ ∈ [−0.36, 0.36] TeV⁻⁴; at M_cut = 1 TeV it is [−7.5, 8.0]. **Clipping costs ~20×.**
- For f_S02, f_S1 and f_T2, the experimental limit **never crosses** the unitarity bound above 0.6 TeV. No unitarity-consistent limit exists at current sensitivity.
- **Double-minimum artefact.** At M_cut ≤ 0.7 TeV, clipped templates peak near m_ℓℓ ≈ 400 GeV, where the data fluctuate up, and zero is "excluded" for M0, S02, S1 and T0. This is a shape coincidence with a fluctuation, not a signal, and it vanishes by 1 TeV.

## Debates / open problems
- **Unclipped limits are the headline numbers, but they are unphysical.** They sit in a regime where the EFT is not valid. Which column to quote is a convention, not a derivation (unsourced — inference, based on the table layout).
- **Truncation.** Quadratic D-8 terms are formally the same order as omitted D-10 interference. Not discussed in the ingested source. TODO.
- **Scale choice is a systematic.** The EFT SM sample yields ~20% less (40% in the top bin) than the measurement sample purely from μ_R/μ_F choice (per [[atlas-same-sign-ww-jj-2024]]).
- **Reinterpretation:** the unfolded differential cross sections + Rivet on [[hepdata]] allow re-fitting in other bases without the collaboration (inference).

## Related
[[vector-boson-scattering]] · [[profile-likelihood-ratio]] · [[cls-limit-setting]] · [[signal-strength]] · [[standard-model]]
