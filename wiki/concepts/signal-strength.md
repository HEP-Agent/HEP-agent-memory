---
title: Signal strength (μ)
type: concept
tags: [hep, statistics, measurement]
created: 2026-08-19
updated: 2026-09-28
sources: [atlas-higgs-run2-combination-2022, atlas-exotic-higgs-4b-6b-2025, atlas-same-sign-ww-jj-2024, cms-charged-higgs-vbf-vv-2021]
confidence: high
---

# Signal strength (μ)

**Definition:** The observed rate of a process divided by its [[standard-model]] prediction: μ_if = (σ_i/σ_i^SM)(B_f/B_f^SM) for production process *i* and decay mode *f*. μ = 1 means the SM is right.

## Why it exists
Cross-section σ and branching fraction B **cannot be separated** without further assumptions — an experiment counts events, which depend on their product. μ is the honest single parameter you can actually measure per channel.

## How the assumptions get relaxed
The source measures in a ladder of decreasing assumption:
1. **One global μ** for everything → μ = 1.05 ± 0.06
2. **Per-production cross-sections**, branching fractions fixed to SM
3. **Per-decay branching fractions**, cross-sections fixed to SM
4. **σ × B per combination** of production and decay — no relative-rate assumptions
5. **[[kappa-framework]] couplings**, which requires the simultaneous fit of many σ × B measurements

Each rung buys generality and costs precision. Read a quoted number together with the rung it came from.

## Grouping caveat
*bbH* is experimentally indistinguishable from ggF (low *b*-jet identification efficiency), so the two are measured as one `ggF + bbH` process, with bbH assumed at its SM ~1% share. A claim about "the ggF cross-section" carries that assumption inside it.

## The same parameter in a search

A null search uses μ identically, but never quotes it — it quotes the value it can exclude. [[atlas-exotic-higgs-4b-6b-2025]] defines μ as the multiplier on σ(ZH) × B(H → 4b/6b) and reports 95% CL upper limits on σ(ZH)/σ_SM(ZH) × B, e.g. **4–25%** for H→2a→4b. So the same "fraction of the SM rate" normalisation carries across measurement and exclusion; what changes is which end of the μ range is reported. See [[cls-limit-setting]].

Two habits from that source are worth noting because they are invisible in a quoted limit:
- **Free-floating normalisations** for the dominant backgrounds (Z+jets 1.04–1.18; tt̄ 0.96–1.03; tt̄+≥1b 0.87–1.17; tt̄+≥1B 1.08–1.39) are μ-like parameters too, constrained by control regions rather than by theory. A limit is quoted against a background whose rate was measured, not predicted.
- Those tt̄ heavy-flavour normalisations carry **65–80% uncertainties** — the single largest admission in that paper about how poorly the theory rate is known.

## μ is not robust to what else floats (2024)

In [[atlas-same-sign-ww-jj-2024]], μ_EW(W±W±jj) = **1.15 ± 0.11** (quadrature of the quoted components) in the SM fit. The same data fitted with an H±± at 450 GeV added give **0.79 ± 0.15**. The fitted background normaliser μ_WZ^QCD = 0.67 is also far from 1. A signal strength is conditional on the full fit model; quoting it without the model is quoting half a result.

The CMS counterpart ([[cms-charged-higgs-vbf-vv-2021]]) makes the opposite choice: the SM W±W± and WZ processes are **held to their predictions** and vary only within their uncertainties, with μ reserved for the H5 signal. That removes the ATLAS degeneracy by assumption rather than by data. A signal can no longer be absorbed by a floating μ_EW, but a mismodelled SM shape can no longer be absorbed either, and it goes straight into the signal (inference).

## Related
[[kappa-framework]] · [[profile-likelihood-ratio]] · [[cls-limit-setting]] · [[simplified-template-cross-sections]] · [[atlas-higgs-run2-combination-2022]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[atlas-same-sign-ww-jj-2024]]
