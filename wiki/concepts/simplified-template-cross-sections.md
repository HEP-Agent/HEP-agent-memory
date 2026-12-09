---
title: Simplified template cross-sections (STXS)
type: concept
tags: [hep, measurement, methods]
created: 2026-08-19
updated: 2026-08-19
sources: [atlas-higgs-run2-combination-2022]
confidence: high
---

# Simplified template cross-sections (STXS)

**Definition:** A partitioning of Higgs production phase space into kinematic regions — defined by the Higgs's own kinematics and those of associated jets, W, or Z bosons — in which cross-sections are measured directly.

## Why it exists
The [[kappa-framework]] can only rescale rates. BSM physics that distorts *distributions* — showing up at high transverse momentum, say — would be invisible to a κ fit but visible here. STXS is the kinematic complement to the coupling fit.

## Design constraints
Regions are chosen to (1) be sensitive to SM deviations, (2) avoid large theory uncertainties, and (3) minimize model-dependence when extrapolating to the experimentally accessible signal regions.

## Concrete definitions (Stage-1.2 scheme)
- Higgs rapidity |y_H| < 2.5
- jets: anti-k_t, R = 0.4, p_T > 30 GeV, built from stable particles (lifetime > 10 ps), excluding Higgs decay products and leptons from W/Z
- production first classed as: ttH/tH · qq′→Hqq′ (VBF + hadronic VH) · V(ℓℓ,ℓν)H · gg→H (with gg→ZH→qq̄H folded in)
- bbH enters as a flat +1% on the gg→H yield in each region

## Result in the source
**36 kinematic regions** measured simultaneously, all consistent with the SM, with much-extended high-p_T^H reach versus the earlier partial-Run-2 result.

## Where it strains
Some Stage-1.2 regions had too few events, or only constrained combinations of regions with strong correlations — so **regions were merged** for the combination, with the relative fractions inside a merged region assumed SM. Theory uncertainties were re-derived at Stage-1.2 granularity: ggF QCD scale alone splits into **18 sources** (fixed-order/resummation, jet-multiplicity migration, p_T^H modelling in different regimes, m_jj shape, p_T^Hjj, p_T^Hj/p_T^H, top-mass scheme).

## Related
[[signal-strength]] · [[kappa-framework]] · [[systematic-uncertainty-dominance]] · [[atlas-higgs-run2-combination-2022]]
