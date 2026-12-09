---
title: Quantum entanglement in collider events
type: concept
tags: [hep, quantum-information, entanglement, top-quark]
created: 2026-08-23
updated: 2026-09-15
sources: [afik-munoz-de-nova-tops-entanglement-2021, severi-quantum-tops-entanglement-2022, evenet-foundation-model-2026, evenet-tt2l-qc-study-code-2026]
confidence: high
---

# Quantum entanglement in collider events

**Definition:** The claim that a pair of particles produced in a high-energy collision occupies a non-separable joint spin state — ρ ≠ Σ_k p_k ρ^k_A ⊗ ρ^k_B — established by measuring the [[spin-correlation-matrix]] and testing a separability criterion on it.

## Why it matters
It reframes a collider as a quantum-information instrument. The measurement uses the same spin-correlation data HEP has collected for years, but asks a question about the *state* rather than about a cross section — and it is the necessary precondition for the much harder [[chsh-bell-inequality]] test. Per [[severi-quantum-tops-entanglement-2022]] it is also *already within reach*: the Run 2 dataset suffices for >5σ.

## How it works
1. **Criterion.** A bipartite state is separable iff its partial transpose (1⊗T)ρ is positive definite (Peres). Applied to the t̄t density matrix this gives a *sufficient* condition for entanglement:
   **|C₁₁ + C₂₂| − C₃₃ > 1**, basis-independent, and a generalisation of the Werner condition η > 1/3.
2. **Two regimes, opposite signs.** At t̄t threshold C_kk + C_rr < 0 so the marker reads −C_kk − C_rr − C_nn > 1; at high p_T (m_t̄t ≫ m_t, θ ≈ π/2) it reads C_kk + C_rr − C_nn > 1. Threshold entanglement comes from gg→t̄t producing a spin-0 state; high-p_T entanglement is forced by angular-momentum conservation in any production channel.
3. **Measure it** as C_ij = −9⟨cos θ_i cos θ̄_j⟩ over dilepton events, after [[unfolding]].

## Results on the table (per [[severi-quantum-tops-entanglement-2022]], 139 fb⁻¹, statistical only)

| Region | Selection | Reconstructed marker | Significance for > 1 |
|---|---|---|---|
| Threshold | weak / int. / strong | 1.31 ± 0.02 / 1.34 ± 0.02 / 1.38 ± 0.02 | >5σ / >5σ / >5σ |
| High p_T | weak / int. / strong | 1.32 ± 0.06 / 1.36 ± 0.07 / 1.42 ± 0.10 | 5σ / 5σ / 4σ |

Note the pattern that recurs throughout the paper: tighter cuts raise the central value and *lower* the significance.

## Where it shows up
- [[top-quark]] pairs at the [[lhc]] — the only system studied in this source
- The source's references point to parallel proposals for **B⁰–B̄⁰ flavour entanglement** and for entanglement in **[[higgs-boson]]** decays as other collider substrates (cited, not read here — *gap*)

## Debates / open problems
- **Entanglement ⇏ Bell violation.** Entanglement is necessary but not sufficient for violating a Bell inequality — Werner states are the standard counterexample, and t̄t at threshold is exactly such a case: entangled, but nowhere near CHSH-violating. Conflating the two claims is the most likely way to misread this literature.
- The >5σ claim is quoted "barring unexpected effects from systematic uncertainties", which the source does not evaluate. See [[systematic-uncertainty-dominance]].


## The reconstruction bottleneck, and what ML does to it

[[evenet-foundation-model-2026]] treats the same entanglement marker **D = |C_kk + C_rr| − C_nn > 1** as a machine-learning benchmark rather than a physics result, and in doing so isolates where the difficulty actually lives: not in the observable, but in reconstructing the dileptonic final state. Two coupled sub-problems — pairing each charged lepton to its parent b quark, and inferring two neutrino momenta that were never detected — set the resolution on the angles θ_A,i and θ_B,j, and hence on every entry of the [[spin-correlation-matrix]].

Quantitative effect of a pretrained representation (per [[evenet-foundation-model-2026]], simulation scaled to ATLAS Run-2's 140 fb⁻¹):

| Training statistics | ΔD (precision on D − 1) | lepton–quark pairing accuracy |
|---|---|---|
| 1.5% of a typical analysis | 1.85% (Full) vs 2.68% (scratch) | **48% vs 24%** |
| 15% | 1.61% | 82% |
| 150% | 1.59% (plateau) | 82% vs 80% |

Two things follow. First, **the precision on D is dominated by neutrino inference**, which the source confirms indirectly: the same pretrained model that halves ΔD is also ~5× more stable under soft-MET variations. Second, classical reconstruction "relies on kinematic approximations or select[s] one solution among multiple under-constrained possibilities" — exactly the weighted-solver approach [[severi-quantum-tops-entanglement-2022]] uses — and that choice is now a measurable sensitivity cost rather than an implementation detail.

Caveat: this is a benchmark, not a measurement. Detector and modelling systematics "lie beyond the scope of this work", the same disclaimer the 2022 phenomenology paper makes.


## The selection, finally on the record

The 2026 benchmark's event selection was not in its paper; it is in the released code (per [[evenet-tt2l-qc-study-code-2026]]):

| Cut | Value |
|---|---|
| Leptons | exactly 2, opposite sign, p_T > 25 GeV, \|η\| < 2.47 |
| b-jets | p_T > 25 GeV, \|η\| < 2.5 (≥1 in the analysis cut; exactly 2 upstream) |
| Total charge | 0 |
| Signal region | **m_tt < 400 GeV** |
| Normalisation | 140 fb⁻¹ × ~19.29 pb |

The η values are ATLAS thresholds, matching the paper's scaling to ATLAS Run-2 *(inference)*. The important point for this page: **both** wiki sources on tt̄ entanglement measure in the **threshold region**, where [[severi-quantum-tops-entanglement-2022]] finds the marker at 1.31–1.38 and >5σ available. They are measuring the same regime with the same estimator, four years and one methodological revolution apart. The high-p_T region — the only one where [[chsh-bell-inequality]] could ever be violated — is unfolded by the 2026 code (m_tt bins up to ∞) and then discarded.

That last point is worth flagging: the pipeline computes the ingredients for a Bell statistic in all four m_tt bins and reports none of them. *(gap)*


## The 2021 origin, and the observable everyone actually quotes

[[afik-munoz-de-nova-tops-entanglement-2021]] is the first proposal in this line — the "earlier Afik & de Nova estimate" that [[severi-quantum-tops-entanglement-2022]] confirms — and it states the criterion in the form the experimental collaborations use:

> **D ≡ tr[C]/3, and D < −1/3 implies entanglement.**

Equivalently tr[C] < −1, which the source derives from Peres-Horodecki **with no assumption on the form of ρ**, so it holds to any order in perturbation theory. It is measured from a single angular distribution — (1/σ) dσ/dcos φ = ½(1 − D cos φ), φ the angle between the two leptons in their respective parent rest frames — and the concurrence follows as max(−1 − 3D, 0)/2 without any further measurement. Basis-invariance of the trace is what lets this coexist with the [[helicity-basis]] results above.

**Why the mass cut is the measurement.** Entanglement is present over most of the (M_t̄t, Θ) plane, but the state that is actually measured is averaged over top directions, and that average destroys it above a critical mass — β_c ≈ 0.632, i.e. **M_c ≈ 2.58 m_t ≈ 446 GeV** for the angle-averaged gg state. Threshold entanglement survives only because gg → t̄t at β = 0 makes the **spin singlet**, which is rotationally invariant and therefore indifferent to the average; q̄q → t̄t at threshold gives a separable mixture along the beam. The proposal is M_t̄t ∈ [2m_t, 450 GeV] → ~5×10⁴ events at 139 fb⁻¹, 5σ if ΔD/D ≤ 6%.

**The negative datum that makes the point.** CMS had already measured **D = −0.237 ± 0.011** over the full phase space — a 4.6% measurement, precise enough for 5σ, showing no entanglement because it applied no mass cut (per [[afik-munoz-de-nova-tops-entanglement-2021]], citing [[cms-experiment]]). The information was in hand and the selection was the missing step. Both later sources in this wiki select at threshold; the 2026 pipeline's m_tt < 400 GeV sits just inside the 446 GeV boundary this source derives.

**Notation warning.** The "D" here (tr[C]/3, entangled below −1/3) is *not* the "D" of the 2026 benchmark (|C_kk + C_rr| − C_nn, entangled above 1). The second is this source's Δ + 1. In the threshold sign regime the two are the same statement, related by D_2021 = −D_2026/3 *(inference — arithmetic from the two definitions; no source states it)*. Precision figures quoted as "ΔD" are not interchangeable between them.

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
[[chsh-bell-inequality]] · [[spin-correlation-matrix]] · [[top-quark]] · [[unfolding]] · [[severi-quantum-tops-entanglement-2022]] · [[evenet-foundation-model-2026]] · [[evenet]] · [[evenet-tt2l-qc-study-code-2026]] · [[helicity-basis]] · [[afik-munoz-de-nova-tops-entanglement-2021]] · [[quantum-tomography]]
