---
title: Higgs boson
type: entity
kind: particle
tags: [hep, higgs, standard-model]
created: 2026-08-19
updated: 2026-09-28
sources: [atlas-higgs-run2-combination-2022, evenet-foundation-model-2026, atlas-same-sign-ww-jj-2024, cms-charged-higgs-vbf-vv-2021]
confidence: high
---

# Higgs boson

**What it is:** The quantum excitation of the Higgs field — the only fundamental particle with no spin, and the particle that gives mass to the other massive elementary particles.

## Summary
Discovered in 2012 by [[atlas-experiment]] and [[cms-experiment]] at the [[lhc]]. Its defining feature within the [[standard-model]] is that every one of its couplings is *fully determined* by the mass and type of the particle it couples to — so each measured coupling is an independent test of the theory. Ten years of measurement have found no deviation (per [[atlas-higgs-run2-combination-2022]]).

## Key facts
- Mass **125.09 GeV** (ATLAS+CMS combined, ~0.1% uncertainty)
- Lifetime **1.6 × 10⁻²² s** — decays essentially instantly
- Spin 0; CP-even, with small non-SM admixtures still allowed (Run 1 result)
- Three coupling types: **gauge** (to W, Z), **Yukawa** (to fermions), and **self-coupling** — see [[higgs-self-coupling]]
- No direct coupling to photons or gluons; those proceed through loops, which is why they are sensitive to new particles

## Production and decay
| Production | Share | | Decay | BR |
|---|---|---|---|---|
| ggF (gluon–gluon fusion) | 87% | | bb̄ | 58% |
| VBF (vector boson fusion) | 7% | | WW | 22% |
| VH (W or Z associated) | 4% | | ττ | 6% |
| ttH | ~1% | | ZZ | 3% |
| bbH | ~1% | | cc̄ | 3% |
| tH | 0.05% | | γγ, Zγ | 0.2% each |
| | | | μμ | 0.02% |

The pattern is inverted between the two columns — the easiest decays to *see* (γγ, ZZ→4ℓ) are among the rarest, while the dominant bb̄ decay is buried under multi-jet background.

## Measured coupling status (as of 2022)
| Particle | Status |
|---|---|
| W, Z | ~5% precision |
| t, b, τ | 7–12% precision |
| μ | 2.0σ indication only |
| c | upper limit, κ_c < 5.7 |
| self | unmeasured |

## Timeline
| Date | Event | Source |
|---|---|---|
| 2012 | Discovery announced by ATLAS and CMS | [[atlas-higgs-run2-combination-2022]] |
| 2011–2012 | Run 1: spin-0 established, spin-1/2 excluded | ibid. |
| 2015–2018 | Run 2: 30× statistics, all couplings mapped | ibid. |
| 2022-07 | Ten-years-after combinations published | ibid. |
| 2025-07 | ATLAS ZH exotic-decay search into 4b/6b — no excess | [[atlas-exotic-higgs-4b-6b-2025]] |


## Exotic and invisible decays — the remaining opening

[[evenet-foundation-model-2026]] frames the Higgs sector's open question sharply: after more than a decade of measurement, the invisible branching fraction is only constrained **below 12%**, so direct searches for exotic Higgs decays "remain the most sensitive probe of new physics in the Higgs sector" (per that source, citing others). Its own benchmark is the cascade H_SM → aa → 4b with m_a = 30 GeV — a final state where limited light-jet rejection against large QCD backgrounds makes reconstruction, not statistics, the limiting factor.

A useful contrast with [[kappa-framework]] and [[simplified-template-cross-sections]]: those measure the couplings the Higgs is *known* to have. The 12% invisible headroom is where couplings it should not have could hide. See [[higgs-self-coupling]] for the other unmeasured direction.

**The experimental status of that search**, as of the wiki's fourth source: [[atlas-exotic-higgs-4b-6b-2025]] closes part of the window with full Run 2 in ZH production, setting 95% CL limits of **4–25%** on σ(ZH)/σ_SM × B(H→2a→4b) over 12 ≤ m_a ≤ 60 GeV, plus 24–38% for H→a₁a₂→4b and 10–20% for the 6b cascade. No excess: the largest deviations are 2.04σ and 2.57σ global. Note the units — these are limits on a *product* of production ratio and branching fraction, so they do not translate directly into a bound on B_undetected. See [[exotic-higgs-decays]].

The physical reason the Higgs is such a good hidden-sector portal is its **width**: Γ_H ≈ 4 MeV, so a coupling far too small to appear anywhere else still buys a percent-level branching fraction (per [[atlas-exotic-higgs-4b-6b-2025]]). This is the same small width that makes the [[kappa-framework]]'s total-width degeneracy unavoidable — one fact, two consequences.

## The Higgs as unitariser, and its extended siblings

Beyond its own couplings, the Higgs enters [[vector-boson-scattering]] through s/t-channel exchange that cancels the high-energy growth of longitudinal VV amplitudes. In same-sign WW the s-channel Higgs diagram is SM-forbidden, so that slot is free for a doubly charged partner from an extended sector ([[georgi-machacek-model]]). [[atlas-same-sign-ww-jj-2024]] searched for one and found a 2.5σ-global excess at 450 GeV. The CMS search ([[cms-charged-higgs-vbf-vv-2021]]) sees no significant excess, but its limit does not exclude the ATLAS signal size. CMS also searches the singly charged partner H± → WZ.

## Related
[[standard-model]] · [[kappa-framework]] · [[exotic-higgs-decays]] · [[higgs-self-coupling]] · [[signal-strength]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[top-quark]] — the fermion it couples to most strongly (*ttH*), and independently the collider's quantum-information substrate · [[evenet-foundation-model-2026]] · [[significance-improvement-characteristic]] · [[atlas-same-sign-ww-jj-2024]] · [[vector-boson-scattering]] · [[georgi-machacek-model]]
