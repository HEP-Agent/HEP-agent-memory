---
title: κ framework
type: concept
tags: [hep, theory, measurement]
created: 2026-08-19
updated: 2026-08-19
sources: [atlas-higgs-run2-combination-2022]
confidence: high
---

# κ framework

**Definition:** A parameterization in which each Higgs coupling gets a multiplicative modifier κ_p, defined by κ_p² = σ_p/σ_p^SM (production) or Γ_p/Γ_p^SM (partial width), **scaling rates without altering kinematic distributions**. κ = 1 everywhere is the [[standard-model]].

## Why it matters
It converts a pile of per-channel [[signal-strength]] measurements into statements about the [[higgs-boson]]'s couplings to individual particles — the quantities theory actually predicts.

## The total-width coupling
Every measured rate is σ(i→H→f) = σ_i(κ)Γ_f(κ)/Γ_H(κ, B_inv, B_u), and the total width Γ_H sums over *all* decays including unobserved ones:

κ_H² = Σ_p B_p^SM κ_p² / (1 − B_inv − B_u)

Consequence: **every channel constrains every other channel** through the denominator. This is why the combined fit yields κ_c < 5.7 while the standalone H→cc̄ analysis only reaches 8.5, despite the combination making *weaker* assumptions.

## The three model classes used
| Class | Assumption | Result |
|---|---|---|
| 1 | one κ_V for bosons, one κ_F for fermions; loops from SM particles; B_inv = B_u = 0 | κ_V = 1.035 ± 0.031, κ_F = 0.95 ± 0.05 (+39% correlated) |
| 2 | independent κ for W, Z, t, b, c, τ, μ; loops still SM | all SM-compatible; κ_c < 5.7 when free |
| 3 | effective κ_g, κ_γ, κ_Zγ, allowing BSM particles in loops; optionally B_inv, B_u free | B_u < 0.12, B_inv < 0.13 at 95% CL |

Class 3 with free B needs the extra constraint κ_V ≤ 1 to avoid degenerate solutions — a theory-motivated assumption doing real work in an experimental result.

## Limitations
κ scales rates only. It cannot express BSM physics that changes *kinematics* — that is what [[simplified-template-cross-sections]] is for. First-generation fermion couplings are fixed to SM values throughout.

## Related
[[signal-strength]] · [[higgs-boson]] · [[higgs-self-coupling]] · [[atlas-higgs-run2-combination-2022]]
