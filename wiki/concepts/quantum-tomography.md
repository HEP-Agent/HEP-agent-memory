---
title: Quantum tomography of a collider final state
type: concept
tags: [hep, quantum-information, entanglement, top-quark, observables]
created: 2026-09-08
updated: 2026-09-08
sources: [afik-munoz-de-nova-tops-entanglement-2021, evenet-tt2l-qc-study-code-2026]
confidence: medium-high
---

# Quantum tomography of a collider final state

**Definition:** Reconstructing the full density matrix ρ of a produced particle pair from measured angular distributions — as opposed to testing a single inequality on it. For a two-qubit system such as t̄t, that means measuring all 15 parameters of ρ = ¼(1⊗1 + Σ_i B⁺_i σ_i⊗1 + Σ_i B⁻_i 1⊗σ_i + Σ_ij C_ij σ_i⊗σ_j) and then *constraining the result to be a physical state*.

## Why it matters
Entanglement tests answer one bit: entangled or not. Tomography returns the object itself, and everything else — concurrence, any Bell statistic, quantum discord — is then a function of it rather than a separate measurement. Its practical appeal for HEP is that **new physics that modifies the t̄t quantum state without moving a cross section is visible here and nowhere else** (per [[afik-munoz-de-nova-tops-entanglement-2021]]).

## How it works

The dileptonic angular distribution carries every parameter at once:

> (1/σ) dσ/dΩ₊dΩ₋ = [1 + **B**⁺·q̂₊ − **B**⁻·q̂₋ − q̂₊·**C**·q̂₋] / (4π)²

with q̂± the (anti)lepton directions in their parent's rest frame. Project it and each coefficient falls out — the same measurement HEP already performs for [[spin-correlation-matrix]] work. Three steps distinguish tomography from that:

1. **Use a fixed basis.** The state being reconstructed has already been averaged over top directions, so it must be expressed in a basis that does not rotate per event. [[afik-munoz-de-nova-tops-entanglement-2021]] uses the **beam basis** {x̂, ŷ, ẑ = p̂} and argues the co-moving [[helicity-basis]] is *invalid* for this purpose. This is the one live methodological disagreement on this page — see below.
2. **Apply the mass cut.** The measured B, C are the coefficients of ρ(M_t̄t) for whatever window was selected; the window is part of the state's definition, not a cut applied to it.
3. **Constrain to a physical state.** A maximum-likelihood estimation (Hradil) forces the reconstructed ρ to be a non-negative operator. The paper is emphatic that this is what makes it tomography: *"quantum tomography is not just an ensemble of independent expectation values but rather a method to reconstruct the total quantum state, a physical object, which as a result imposes further restrictions on the values of the measurements."*

## How many parameters

| Assumption | Coefficients to measure | Count |
|---|---|---|
| Rotational symmetry about the beam **and** LO | C_⊥, C_z | **2** |
| Rotational symmetry about the beam | B_z^±, C_⊥, C_z | **4** |
| None | B_i^±, C_ij | **15** |

Beam-axis symmetry is a realistic assumption for pp collisions; it forces C to be diagonal with C_x = C_y ≡ C_⊥ and the polarisations to lie along ẑ. At LO the polarisations vanish outright, leaving two numbers (per [[afik-munoz-de-nova-tops-entanglement-2021]]).

## Status: proposed 2021, still not performed

[[evenet-tt2l-qc-study-code-2026]] is the closest anything in this wiki comes, and it misses on two of the three steps:

| Step | Protocol (2021) | Released code (2026) |
|---|---|---|
| Parameters | 15 (or 4, or 2) | **15** — 6 B_i + 9 C_ij, all unfolded ✓ |
| Basis | fixed beam basis | **helicity basis** ✗ |
| Positivity | constrained MLE, ρ ⪰ 0 | ρ assembled directly from the unfolded numbers; **no constraint** ✗ |
| Downstream | concurrence, discord, any Bell form | concurrence via Wootters R-matrix ✓, three fixed-axis CHSH statistics ✓ — **none reported in the paper** |

So the machinery exists and runs; what is missing is the two ingredients that make the output a *state* rather than fifteen correlated numbers. Nothing in the wiki says whether the unconstrained ρ the 2026 code builds is even non-negative *(gap)*.

## The basis disagreement

[[afik-munoz-de-nova-tops-entanglement-2021]]: the helicity triad is defined per event from the top direction, so it cannot be the basis of a state that is an average over top directions. Every other quantum-tops source in this wiki quotes C in the helicity basis and never addresses the objection.

The disagreement is **harmless for entanglement markers and fatal for tomography** *(inference)*: tr[C] is basis-invariant, so D = tr[C]/3 and the Peres trace criterion are unaffected, which is why the 2021 and 2022 papers agree on >5σ despite different bases. But a reconstructed ρ built from helicity-basis entries is a different matrix from one built in the beam basis, and only one of them is the angular-averaged state. See [[helicity-basis]].

## Automation angle *(inference)*
The positivity-constrained MLE is the most obviously automatable unclaimed step in this wiki's physics half: a small constrained optimisation, a known feasible set (the physical density matrices), a known-answer test available in simulation, and no released implementation. Contrast the [[unfolding]] regularisation sweep, which is missing for the opposite reason — cheap and skipped rather than hard and skipped. See [[ml-in-hep-analysis]].

## Related
[[afik-munoz-de-nova-tops-entanglement-2021]] · [[spin-correlation-matrix]] · [[quantum-entanglement-in-collider-events]] · [[helicity-basis]] · [[chsh-bell-inequality]] · [[top-quark]] · [[unfolding]] · [[evenet-tt2l-qc-study-code-2026]] · [[ml-in-hep-analysis]]
