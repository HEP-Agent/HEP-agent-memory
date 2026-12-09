---
title: Exotic Higgs decays
type: concept
tags: [higgs, bsm, hidden-sector, searches]
created: 2026-08-30
updated: 2026-08-30
sources: [atlas-exotic-higgs-4b-6b-2025, atlas-higgs-run2-combination-2022, evenet-foundation-model-2026]
confidence: high
---

# Exotic Higgs decays

**Definition:** Decays of the 125 GeV [[higgs-boson]] into non-Standard-Model particles — most commonly a pair of new light scalars *a* that themselves decay to SM fermions.

## Why it matters

The Higgs is the best-motivated portal to a hidden sector, for one quantitative reason: its **total width is ~4 MeV**, tiny compared with its mass. A new particle needs only a feeble coupling to the Higgs to grab a large branching fraction (per [[atlas-exotic-higgs-4b-6b-2025]]). So a coupling far too small to show up anywhere else can still produce percent-level Higgs decays.

And the room is genuinely there. Global coupling fits — [[atlas-higgs-run2-combination-2022]], via the [[kappa-framework]] — constrain the undetected branching fraction only to **B_undetected ≲ 12%**. Everything in that window is unexplored parameter space that no measurement of SM channels can close. That is why searching directly beats inferring from couplings.

## The canonical model

A real scalar singlet *a* mixes with the Higgs and inherits its Yukawa couplings, so it decays preferentially to the heaviest kinematically available fermions. For 2m_b < m_a < m_H/2, that means **a → bb̄**, giving H → 2a → 4b. Such states appear in extended Higgs sectors, dark matter models, first-order electroweak phase transition models, and neutral naturalness (per [[atlas-exotic-higgs-4b-6b-2025]]).

Because *a* is spin-0 and the b-quarks hadronise, the signature is **parity-blind** — scalar and pseudoscalar interpretations give identical limits.

Richer hidden sectors give cascades: with two singlets a₁, a₂, either H → a₁a₂ → 4b or, when m_a1 < m_a2/2, H → a₁a₂ → 3a₁ → 6b.

## Why it is hard

The signal is soft, high-multiplicity, and hadronic — the worst combination at a hadron collider:

- **Trigger.** The b-quarks share 125 GeV between four or six of them, so p_T ≲ 50 GeV. They cannot be triggered on. Searches therefore ride associated production and trigger on the *other* object — the Z in ZH, via leptons or E_T^miss.
- **Reconstruction.** At low m_a the two b's from one *a* merge into a single jet, needing [[heavy-flavour-tagging|merged-b tagging]]; at higher m_a they resolve. One search must span both.
- **Combinatorics.** Which four of the reconstructed b-objects came from the Higgs? An assignment problem — see [[particle-cloud-event-representation]].
- **Efficiency floor.** In the 6b channel only ~1% of signal decays have all six objects reconstructed (per [[atlas-exotic-higgs-4b-6b-2025]]), so full cascade reconstruction is abandoned in favour of counting.
- **Background.** Z+jets and tt̄ with additional heavy flavour — the two processes whose heavy-flavour production is most notoriously mismodelled in simulation.

## Current status

| Search | Result |
|---|---|
| ATLAS ZH, 140 fb⁻¹, 4b/6b ([[atlas-exotic-higgs-4b-6b-2025]]) | No excess. 95% CL limits on σ(ZH)/σ_SM × B: 4–25% (H→2a→4b), 24–38% (a₁a₂→4b), 10–20% (a₁a₂→3a₁→6b). Largest deviations 2.04σ and 2.57σ global |
| CMS, 138 fb⁻¹, 4b | limits 1.1 (m_a = 20 GeV) to 0.36 (m_a = 60 GeV) — superseded in sensitivity by the above |

Complementary channels exist in 4μ, 2μ2τ, 4τ, bb̄μμ, bb̄ττ, 4γ, and γγgg — the bb̄ channels have the largest branching fraction and the worst backgrounds; the leptonic ones the reverse.

## Where it shows up

- [[atlas-exotic-higgs-4b-6b-2025]] — the wiki's source for this concept
- [[evenet-foundation-model-2026]] — uses H_SM → aa → 4b as Benchmark 2, in simulation, as an **out-of-distribution** test (no exotic decays in its pretraining corpus). The two sources together are the wiki's only matched simulation-vs-experiment pair
- [[higgs-boson]] — the ≲12% headroom that motivates all of this
- [[higgs-self-coupling]] — the other unmeasured Higgs frontier, but a *property* rather than a *portal*

## Related
[[higgs-boson]] · [[heavy-flavour-tagging]] · [[cls-limit-setting]] · [[kappa-framework]] · [[standard-model]]
