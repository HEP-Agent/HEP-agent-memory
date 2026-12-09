---
title: Helicity basis {k, r, n}
type: concept
tags: [hep, top-quark, quantum-information, observables, reference-frames]
created: 2026-09-02
updated: 2026-09-08
sources: [afik-munoz-de-nova-tops-entanglement-2021, severi-quantum-tops-entanglement-2022, evenet-foundation-model-2026, evenet-tt2l-qc-study-code-2026]
confidence: high
---

# Helicity basis {k̂, r̂, n̂}

**Definition:** The orthonormal triad, defined per event from the top direction and the beam axis in the tt̄ centre-of-mass frame, in which the [[spin-correlation-matrix]] C is quoted.

## Why it matters
C is a matrix, so its entries mean nothing until a basis is named — and every entanglement and Bell statement in this wiki is an inequality on specific entries (C_kk, C_rr, C_nn). The helicity basis is the field's default because it makes C approximately diagonal for tt̄, reducing the state to the Werner form that [[quantum-entanglement-in-collider-events]] and [[chsh-bell-inequality]] both reason about. Change the basis and the *same data* gives different-looking numbers against the same bounds.

It is also the reason reconstruction is hard: the basis is defined in a frame you must infer. Two boosts (lab → tt̄ CM → each top's rest frame) stand between the detector and the observable, and in the dileptonic channel both boosts depend on two neutrinos nobody measured. See [[unfolding]] and [[evenet]].

## How it works

| Axis | Definition | Name |
|---|---|---|
| k̂ | top direction in the tt̄ CM frame | helicity axis |
| r̂ | (p̂ − (p̂·k̂) k̂) / √(1 − (p̂·k̂)²), with p̂ the beam axis | transverse axis |
| n̂ | r̂ × k̂ | normal axis |

Equivalently r̂ = (p̂ − k̂ cos θ)/sin θ with θ the CM scattering angle (per [[severi-quantum-tops-entanglement-2022]]). The triad is **event-dependent** — it rotates with the top direction — which is what makes it a good basis and also what makes it sensitive to the reconstruction of that direction.

**One basis, two particles.** The natural convention builds one triad from the top and projects *both* decay leptons onto it, absorbing the antitop's sign into the spin-analysing power κ. [[evenet-tt2l-qc-study-code-2026]] does exactly this: `basis.py` builds the triad from `m1` in the CM frame, the code that would build a second triad from `m2` is present and commented out, and the antitop enters through `kappas = (1.0, -1.0)`. That κ_A κ_B = −1 is precisely the minus sign in the estimator C_ij = −9⟨cos θ_i cos θ̄_j⟩ that [[spin-correlation-matrix]] records from a different group four years earlier. The convention is stable across the literature; only the bookkeeping moves.

## Where it shows up
- [[spin-correlation-matrix]] — the basis its entries are quoted in
- [[quantum-entanglement-in-collider-events]] — the threshold marker −C_kk − C_rr − C_nn > 1 and the high-p_T marker C_kk + C_rr − C_nn > 1 are basis-specific readings
- [[chsh-bell-inequality]] — the fixed-axis form √2|−C_rr + C_nn| ≤ 2 drops k̂ entirely, consistent with a near-massless decay product's helicity being measured transverse to its motion
- [[evenet-tt2l-qc-study-code-2026]] — the released 30-line implementation (`analysis_core/basis.py`, citing arXiv:2305.07075)

## Debates / open problems
- The **frame-independent** Horodecki form (λ + λ′ > 1, eigenvalues of CᵗC) exists precisely to avoid committing to a basis — but buys an upward bias from choosing the axes on the same events, per [[chsh-bell-inequality]]. Fixed-axis vs frame-independent is therefore a real methodological choice, not a presentational one.
- Per-event optimisation of the axes *backfires*: it amplifies reconstruction systematics in exactly the variables (m_tt, θ) the triad depends on (per [[severi-quantum-tops-entanglement-2022]]). The fixed helicity basis wins.
- The r̂ definition is singular for tops produced along the beam (p̂·k̂ → ±1). No source in the wiki says how that region is handled; the released code computes `1/r_p` with no guard *(gap)*.


## Contradictions

**The origin paper of this line says this basis is the wrong one — for one of the two jobs.**

[[afik-munoz-de-nova-tops-entanglement-2021]] rejects the helicity basis for reconstructing the t̄t quantum state, on the grounds stated in "How it works" above and treated there as a virtue: the triad is **co-moving**, rotating with the top direction event by event. Its argument is that the state actually being characterised, ρ(M_t̄t), is an *average over all top directions*, and an average cannot be expressed in a basis that changed orientation during the averaging. It therefore builds its results in the **fixed beam basis** {x̂, ŷ, ẑ = p̂}, where rotational symmetry about the beam leaves C diagonal with C_x = C_y ≡ C_⊥, and the entanglement criterion reads δ ≡ −C_z + 2|C_⊥| − 1 > 0.

| | Helicity basis {k̂, r̂, n̂} | Beam basis {x̂, ŷ, ẑ} |
|---|---|---|
| Defined | per event, from the top direction | once, from the beam |
| Good for | per-event states ρ(M_t̄t, k̂); making C near-diagonal for a *fixed* production configuration | the angular-averaged state ρ(M_t̄t); [[quantum-tomography]] |
| Used by | [[severi-quantum-tops-entanglement-2022]], [[evenet-foundation-model-2026]], [[evenet-tt2l-qc-study-code-2026]] | [[afik-munoz-de-nova-tops-entanglement-2021]] |
| Entanglement criterion | Δ ≡ −C_nn + \|C_kk + C_rr\| − 1 > 0 | δ ≡ −C_z + 2\|C_⊥\| − 1 > 0 |

**How much of this is a real conflict.** For the *entanglement* claim, none: at threshold both criteria collapse to −tr[C] > 1, and tr[C] = C_kk + C_rr + C_nn = 2C_⊥ + C_z is basis-invariant. That invariance is stated explicitly in the 2021 paper, and it is why two papers using incompatible bases agree on >5σ. For **[[quantum-tomography]]**, it is a real conflict: a ρ assembled from helicity-basis entries is not the angular-averaged state, and only the beam-basis version can be. No later source in this wiki raises the objection or answers it *(gap)*.

The 2021 paper also supplies the LO structure that makes the helicity basis attractive in the first place: only five coefficients survive (Ã, C̃_kk, C̃_nn, C̃_rr, C̃_kr), and after angular averaging C̃_kr vanishes too, so C is diagonal in *both* bases — differently.

## Related
[[spin-correlation-matrix]] · [[quantum-entanglement-in-collider-events]] · [[chsh-bell-inequality]] · [[top-quark]] · [[unfolding]] · [[evenet-tt2l-qc-study-code-2026]] · [[afik-munoz-de-nova-tops-entanglement-2021]] · [[quantum-tomography]]
