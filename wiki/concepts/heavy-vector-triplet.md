---
title: Heavy Vector Triplet (HVT)
type: concept
tags: [bsm, vector-resonance, w-prime, diboson, simplified-model, benchmark]
created: 2026-11-29
updated: 2026-11-29
sources: [atlas-resonant-wz-lvll-2023]
confidence: medium
---

# Heavy Vector Triplet (HVT)

**Definition:** A simplified phenomenological Lagrangian for a new SU(2) triplet of heavy spin-1 bosons (W′±, Z′). Its couplings are a few parameters (g_V, c_H, c_F), so a single diboson search can be reinterpreted across many UV models (per [[atlas-resonant-wz-lvll-2023]]).

## Why it matters
It is the standard benchmark that LHC diboson resonance searches (WZ, WW, WH, ZH) quote limits against. A limit in the (g_V c_H, g² c_F / g_V) plane covers weakly coupled extended-gauge models and strongly coupled composite-Higgs models at once. For an analysis agent it is the vector counterpart of [[georgi-machacek-model]]: the other benchmark that a WZ final state is interpreted in.

## How it works
- **g_V c_H:** coupling to the Higgs field and, through the equivalence theorem, to longitudinally polarised W/Z. This controls W′ → WZ and VBF production.
- **(g²/g_V) c_F:** coupling to fermions, and so to Drell–Yan production qq̄′ → W′. c_H and c_F are expected to be O(1); g_V sets the typical interaction strength.
- **Model A** (g_V = 1): weakly coupled, from an extra SU(2) gauge group. Fermionic and bosonic branching ratios are comparable.
- **Model B** (g_V = 3): strongly coupled, composite-Higgs-like, with suppressed fermion couplings.
- **VBF benchmark** (c_F = 0, g_V c_H = 1–4): W′ produced only by vector-boson fusion. It closes the gap that Drell–Yan searches leave as c_F → 0.
- **Narrow width.** Γ is below the detector resolution over most of the parameter space, so one simulated sample can be rescaled across models. ATLAS builds Model B from the Model A sample this way.
- **Validity edge.** Large W′–W/Z mass mixing at high g_V c_H means the theory curves start at different masses, near the HVT validity limit.

## Where it shows up
- [[atlas-resonant-wz-lvll-2023]] — WZ → ℓνℓℓ, 139 fb⁻¹. Drell–Yan W′ excluded below 2.4 TeV (A) and 2.5 TeV (B). VBF W′ (c_F = 0) excluded below 340 / 700 / 945 / 1145 GeV for g_V c_H = 1 / 2 / 3 / 4. The VBF W′ shows a 2.5σ local / 1.7σ global excess at 375 GeV, the same events as the GM H5± excess.

## Debates / open problems
- **One excess, two benchmarks.** The 375 GeV VBF excess is quoted for both H5± (scalar) and W′ (vector). With only m_WZ fitted, the spin is not tested. Angular observables could separate them *(inference)*.
- The leptonic channel is most sensitive below about 1 TeV; hadronic and semileptonic channels take over above. The cross-channel HVT combinations (the paper's refs [28–33]) are not ingested.

## Related
[[georgi-machacek-model]] · [[vector-boson-scattering]] · [[cls-limit-setting]] · [[atlas-experiment]]
