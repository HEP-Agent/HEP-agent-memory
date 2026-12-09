---
title: Spin correlation matrix (C)
type: concept
tags: [hep, top-quark, quantum-information, observables]
created: 2026-08-23
updated: 2026-09-15
sources: [afik-munoz-de-nova-tops-entanglement-2021, severi-quantum-tops-entanglement-2022, evenet-foundation-model-2026, evenet-tt2l-qc-study-code-2026]
confidence: high
---

# Spin correlation matrix (C)

**Definition:** The 3×3 real matrix C_ij parameterising the spin state of an unpolarised two-fermion system, ρ = ¼(1⊗1 + Σ_ij C_ij σ_i⊗σ_j) — and the single object every t̄t quantum measurement reduces to.

## Why it matters
Entanglement tests and Bell tests at a collider are not separate measurements: both are inequalities on the entries of one matrix. Measure *C* well and both questions are answered at once. This is what lets [[severi-quantum-tops-entanglement-2022]] claim "a unique set of observables suitable for both measurements."

## How it works
For a t̄t pair, *C* is **directly measurable, not fitted**. The differential cross section in x_ij ≡ cos θ_i cos θ̄_j (θ_i = angle between the antilepton and axis *i* in its parent top's rest frame; θ̄_j the same for the lepton and the antitop) is

> (1/σ) dσ/dx_ij = −C_ij x_ij · ½ log|x_ij|  →  **C_ij = −9⟨x_ij⟩**

So each entry is nine times minus the mean of a product of two cosines over the observed events. Since C_ij ≈ C_ji in practice, a suitable basis makes *C* nearly diagonal, reducing t̄t to the Werner-state form.

**Basis.** The helicity basis {k̂, r̂, n̂} is the advantageous choice: k̂ = top direction, r̂ = (p̂ − k̂ cos θ)/sin θ, n̂ = k̂ × r̂, with p̂ the beam axis and θ the CM scattering angle. Reaching the measurement frames takes two boosts — lab → t̄t CM along ẑ, then along k̂ into each top's rest frame. That chain is why [[unfolding]] and neutrino reconstruction matter so much: the observable is defined in a frame you have to reconstruct.

## The inequalities it feeds

| Question | Condition on *C* | Source |
|---|---|---|
| Entangled? (sufficient) | \|C₁₁ + C₂₂\| − C₃₃ > 1 | Peres criterion, per [[severi-quantum-tops-entanglement-2022]] |
| — at threshold | −C_kk − C_rr − C_nn > 1 | same |
| — at high p_T | C_kk + C_rr − C_nn > 1 | same |
| CHSH violated? (fixed axes) | √2\|−C_rr + C_nn\| > 2 | [[chsh-bell-inequality]] |
| CHSH violated? (frame-independent) | λ + λ′ > 1, the two largest eigenvalues of CᵗC | Horodecki, per same |

Werner-state limit: C_xx = C_yy = C_zz = −η is entangled for η > 1/3 and violates CHSH for η > √2/2. The conditions above generalise these to unequal entries.

## Where it shows up
- [[top-quark]] — the system whose spins *C* describes
- [[quantum-entanglement-in-collider-events]] · [[chsh-bell-inequality]] — the two readings of the same matrix
- [[unfolding]] — the cos θ_i cos θ̄_j histograms must be unfolded before ⟨x_ij⟩ means anything at parton level

## Debates / open problems
- Different entries carry **different statistical uncertainties at unfolded level, up to a relative factor ~2** (per [[severi-quantum-tops-entanglement-2022]], citing CMS) — so inequalities weighting C_rr against C_nn are not equally easy.
- Using the same events to diagonalise CᵗC and to test λ+λ′ > 1 biases the result upward — see [[chsh-bell-inequality]].


## Extracting C with a learned reconstruction

[[evenet-foundation-model-2026]] writes the same Fano–Bloch decomposition (its Eq. 5, including the polarisation terms B^± that are negligible for t̄t at the [[lhc]] and are dropped), and the same double-differential angular distribution in which each C_ij governs one angular correlation pattern. It reconstructs C by the **decay-angle method** in the helicity basis, then unfolds each component over m_t̄t ∈ (0, 400) GeV.

What is new is the reconstruction feeding it: an assignment head for the lepton↔b pairing and a diffusion-based supervised generative head for the two neutrino momenta, both fine-tuned from one pretrained backbone ([[evenet]]). The paper's framing is worth recording — the C matrix is downstream of a **combinatorics problem and an inverse problem**, and pretraining improves both at once (pairing accuracy 24% → 48% in the low-statistics regime).

So C remains the object every t̄t quantum measurement reduces to; what changed between 2022 and 2026 is who computes the angles.


## The estimator as implemented

[[evenet-tt2l-qc-study-code-2026]] releases the code, which fixes the recipe exactly:

- Histogram cos θ_A^i and cos θ_B^j (both projected on the **same** triad built from the top — see [[helicity-basis]]) in 100 bins over (−1, 1); form the nine products.
- **B_i = 3⟨cos θ⟩ / κ**, **C_ij = 9⟨cos θ_A^i cos θ_B^j⟩ / (κ_A κ_B)**, with κ = (+1, −1) for the two leptons.
- Since κ_A κ_B = −1 this *is* C_ij = −9⟨x_ij⟩ — the same estimator, and the same sign, as the 2022 phenomenology paper derives. The convention is stable across four years and two communities; only the bookkeeping differs.
- All **15** parameters are measured and unfolded — six polarisation B_i plus nine C_ij — even though the paper reports only D and drops B as negligible for tt̄.

What the code then computes goes beyond D: the full density matrix ρ = ¼(1⊗1 + ΣB_i σ_i⊗1 + ΣA_j 1⊗σ_j + ΣC_ij σ_i⊗σ_j), **concurrence** via the Wootters R-matrix (a quantitative entanglement measure, not just the Peres yes/no) — though **the released implementation's concurrence is not the Wootters concurrence**: `core.py:57-66` returns `max(0, λ₁ − λ₂ − λ₃ − λ₄)` on the eigenvalues of R = √ρ·ρ̃·√ρ where Wootters requires `max(0, √λ₁ − √λ₂ − √λ₃ − √λ₄)`. A fourth, uncatalogued defect — and the three fixed-axis CHSH statistics |C_ii ± C_jj| − √2. None of these appear in the paper. *(gap: computed but unreported, or computed and discarded?)*

Uncertainties are propagated by perturbing each of the 15 parameters one at a time and summing eigenvalue shifts in quadrature — a numerical derivative that assumes the 15 are uncorrelated, which [[unfolding]] says they are not *(inference)*.


## Before it was a matrix measurement: the trace

The earliest source in this line, [[afik-munoz-de-nova-tops-entanglement-2021]], gets an entanglement answer out of *C* without measuring *C* at all. Only the trace is needed:

> **D = tr[C]/3**, extracted from (1/σ) dσ/dcos φ = ½(1 − D cos φ) — one 1-D histogram in the opening angle between the two leptons, each taken in its parent's rest frame.

Because tr[C] = 2C_⊥ + C_z = C_kk + C_rr + C_nn is **basis-invariant**, this single number is immune to the basis question that governs everything else on this page, and to the per-entry uncertainty imbalance (the factor ~2 noted above) that makes some inequalities harder than others. It is the cheapest possible reading of *C*, and it is the one the collaborations adopted.

Full nine-entry measurement is needed for the Bell forms, and all fifteen parameters for [[quantum-tomography]] — see that page for what the 2026 pipeline does and does not do with them.

**One structural note the 2021 paper supplies** that the later sources assume: at LO the production density matrix has only **five** non-zero coefficients in the helicity basis (Ã, C̃_kk, C̃_nn, C̃_rr, C̃_kr) — polarisations vanish, and the n̂ axis is uncorrelated with the other two (C̃_nr = C̃_nk = 0). Symmetry, not measurement, is why B^± can be dropped for t̄t. After averaging over top directions in the beam basis, even C̃_kr vanishes and two numbers remain: C_⊥ and C_z.

## A prose/figure tension worth knowing about

[[evenet-foundation-model-2026]]'s body text reports lepton–quark pairing accuracy at its
largest training size (150% of a typical dileptonic tt̄ dataset) as "82% for EveNet–Full vs.
80% scratch and 79% SSL" — a "several-point advantage". **Its own Fig. 4(b) inset, which zooms
exactly that point on an 81–83% axis, shows all three within roughly half a percentage point**
(Full ≈ 82.3, SSL ≈ 82.0, Scratch ≈ 81.9). Either the prose numbers describe the 15% point
instead, or they disagree with the figure.

This is load-bearing: the claim at stake is whether pretraining still helps *once data is
abundant*, which is the regime a real precision measurement lives in. In the starved regime
(1.5%) the figure and text agree completely and the gap is large — 48% vs 24%. Read off a
zoomed bar chart, so approximate; worth confirming against `EveNet-HEP/EveNet_Result_Plot`
before it propagates. *(read, 2026-09-15)*

## Related
[[quantum-entanglement-in-collider-events]] · [[chsh-bell-inequality]] · [[top-quark]] · [[unfolding]] · [[severi-quantum-tops-entanglement-2022]] · [[evenet-foundation-model-2026]] · [[evenet]] · [[evenet-tt2l-qc-study-code-2026]] · [[helicity-basis]] · [[afik-munoz-de-nova-tops-entanglement-2021]] · [[quantum-tomography]]
