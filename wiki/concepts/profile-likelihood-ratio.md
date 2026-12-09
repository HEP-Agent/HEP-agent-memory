---
title: Profile likelihood ratio
type: concept
tags: [hep, statistics, methods]
created: 2026-08-19
updated: 2026-11-29
sources: [atlas-higgs-run2-combination-2022, severi-quantum-tops-entanglement-2022, atlas-exotic-higgs-4b-6b-2025, atlas-same-sign-ww-jj-2024, cms-charged-higgs-vbf-vv-2021, atlas-resonant-wz-lvll-2023]
confidence: high
---

# Profile likelihood ratio

**Definition:** The test statistic Λ(α) = L(α, θ̂̂(α)) / L(α̂, θ̂) — likelihood at fixed parameters of interest α with nuisance parameters θ re-maximized, over the unconditional maximum.

## The likelihood being profiled
L(α, θ, data) = ∏_categories ∏_bins P(n | n_signal(α,θ) + n_bkg(θ)) × ∏ G(θ)

Poisson per bin, Gaussian constraint terms on nuisance parameters. Some nuisance parameters carry **no** constraint term — background normalizations determined by control regions from data alone.

## How systematics enter
Two forms of nuisance-parameter response:
- multiplicative n(θ) = n⁰(1+σ)^θ — guarantees n > 0 for negative θ
- linear n(θ) = n⁰(1+σθ) — used for the majority, including all shape uncertainties

Uncertainties are decomposed into independent sources so that a source affecting many analyses gets **one shared nuisance parameter**, correlating them coherently. See [[systematic-uncertainty-dominance]] for what this costs at scale.

## Asymptotics
λ(α) = −2ln Λ(α) follows χ² with dof = number of parameters of interest. Confidence intervals come from scanning λ; the SM p-value is p_SM = 1 − F_n(λ(α_SM)); parameter correlations from inverting the matrix of second derivatives. Expected significances use **Asimov datasets** — observed yields set to expectation at the best-fit nuisance values.

The Gaussian approximation was validated against pseudo-experiments in earlier analyses and holds down to **≳5 background events**, which is why the asymptotic formulae are used everywhere here despite some sparse categories.

## What this machinery is not: the resampling alternative
Not every HEP significance comes from a profiled likelihood. [[severi-quantum-tops-entanglement-2022]] needs a p-value for an observable — λ + λ′, the two largest eigenvalues of CᵗC — whose **bias, not just variance, is intractable**, because the same events choose the maximising axes and evaluate the inequality. There is no clean likelihood to profile, so they do this instead:

1. Reconstruct the [[spin-correlation-matrix]] *C* from (simulated) data.
2. Smear its entries many times according to their uncertainties; build the distribution of λ + λ′.
3. Do the same for a fixed worst-case "classical" matrix diag(1/√2, 1/√2, −1/√2), which sits exactly on the bound with λ + λ′ = 1.
4. The probability that the smeared classical hypothesis exceeds the observed median is the significance for rejecting it.

Two things are worth noting. The null is a **hand-picked adversarial point** rather than a fitted model — "the worst-case scenario to reject, as it imitates the spin correlations we want to observe." And the significance is **statistical only**: no nuisance parameters exist in this construction, because no systematics were evaluated. That is the price of using resampling where the collaborations would build a workspace — see [[systematic-uncertainty-dominance]].

## In a search: the same machinery, three practical additions

[[atlas-exotic-higgs-4b-6b-2025]] runs the standard construction — binned Poisson likelihood over BDT bins in all signal and control regions, Gaussian-constrained nuisance parameters, q̃_μ = −2ln(L(μ,θ̂̂_μ)/L(μ̂,θ̂)) with 0 ≤ μ̂ ≤ μ, in RooStats via [[trexfitter]] — and adds three things this page did not previously record:

1. **Pruning and smoothing.** Systematics with <1% normalisation impact and negligible shape impact are *dropped*, per region and per sample; the survivors' templates are smoothed against statistical noise. Stated purpose: fit time, minimisation stability, and "unphysical effects due to statistical fluctuations". The likelihood that is actually maximised is therefore an approximation whose thresholds a human chose. No source here describes a check on what pruning costs *(gap)*.
2. **Free-floating background normalisations constrained by control regions**, not by theory — the mechanism by which "the highly populated background-dominated channels" absorb systematic freedom and shrink its effect on the signal region.
3. **The asymptotic approximation is verified against pseudo-experiments** at representative points (agreement better than 10%). The Gaussian/χ² result is a limit theorem, and a null search is exactly where it is least safe.

For turning q̃_μ into a published exclusion, see [[cls-limit-setting]]; for the multiplicity correction on the discovery side, [[look-elsewhere-effect]].

## One likelihood, three observables (2024)

[[atlas-same-sign-ww-jj-2024]] builds a single nuisance model (SR split by lepton flavour ee/eμ/μe/μμ, low-m_jj CR, one-bin WZ CR, and free μ_sig and μ_WZ^QCD) and reuses it with three different fit observables: **m_jj** for the cross section, **m_ℓℓ** for the EFT, and **m_T** for the H±± search. Two practical points:
- **Interference scaling.** The EW–QCD interference template is scaled by √μ_EW, not μ, because it is linear in the EW amplitude.
- **Wilks can fail.** The EFT test statistic develops a double minimum at low clipping scale, so a χ² assumption is least trustworthy exactly where zero looks excluded. The source cross-checks with pseudo-experiments and reports agreement ([[effective-field-theory]]).

## Two-dimensional templates across two signal regions (2021)

[[cms-charged-higgs-vbf-vv-2021]] fits one likelihood over 58 bins: m_T^VV × m_jj in 2D for each of two signal regions (W±W±: 8 × 4; WZ: 7 × 2) plus three 4-bin m_jj control regions. m_T separates resonance from continuum; m_jj separates VBF from everything else, so the 2D binning does both jobs in one fit instead of a cut. Normalisation uncertainties are log-normal and shape uncertainties Gaussian-constrained. The tZq and ZZ normalisations float freely, and the SM VBS processes are held to prediction within uncertainty. JES, JER and b-tagging nuisances are **decorrelated across the three data-taking years**, while lepton momentum scale is correlated.

## SR and CRs fitted together, with the CR/SR ratio as a nuisance (2023)

[[atlas-resonant-wz-lvll-2023]] runs separate Drell–Yan and VBF fits. Each has one SR and two dedicated CRs (WZ-QCD, ZZ) built to match that SR's jet topology. The WZ-QCD and ZZ normalisations float freely, and **the ratio of the fitted contribution in CR and SR may vary within theory uncertainties**. Those theory uncertainties are **uncorrelated across regions**, while experimental ones are correlated. All lepton flavours are fitted together ("no significant gain in splitting"). The same data are then fitted again with a cut-based VBF SR and its own WZ-QCD CR (inverted |Δy_jj|). This gives two likelihoods for one physics question, published side by side.

## Related
[[signal-strength]] · [[kappa-framework]] · [[systematic-uncertainty-dominance]] · [[cls-limit-setting]] · [[look-elsewhere-effect]] · [[trexfitter]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[root-roofit]] · [[chsh-bell-inequality]] · [[spin-correlation-matrix]] · [[severi-quantum-tops-entanglement-2022]] · [[atlas-same-sign-ww-jj-2024]] · [[effective-field-theory]] · [[cms-charged-higgs-vbf-vv-2021]] · [[atlas-resonant-wz-lvll-2023]]
