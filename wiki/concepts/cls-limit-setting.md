---
title: CLs limit setting
type: concept
tags: [statistics, limits, searches]
created: 2026-08-30
updated: 2026-11-29
sources: [atlas-exotic-higgs-4b-6b-2025, atlas-same-sign-ww-jj-2024, cms-charged-higgs-vbf-vv-2021, atlas-charged-higgs-vbf-combination-2024, atlas-resonant-wz-lvll-2023]
confidence: high
---

# CLs limit setting

**Definition:** The convention HEP uses to quote an upper limit when a search sees no excess: exclude a signal hypothesis at 95% CL when CLs = p_{s+b} / (1 − p_b) < 0.05.

## Why it matters

Most collider searches find nothing. What they publish is therefore not a measurement but an **exclusion** — and how you convert "no excess" into a number is a convention with consequences. CLs exists to fix a specific pathology of the naive frequentist limit: when an experiment is insensitive to a signal (say, because it fluctuated low), a plain p_{s+b} test will exclude signals the experiment had no power to see. Dividing by 1 − p_b penalises exactly that case, so an under-fluctuating experiment sets a weaker limit rather than a spuriously strong one.

The price is that CLs is **not a confidence interval with the coverage its name implies** — it is deliberately conservative, over-covering. The field accepts this as the cost of not claiming exclusions it hasn't earned.

## How it works

1. Build the binned likelihood L(μ, θ) over all signal and control regions — μ the [[signal-strength]], θ the nuisance parameters (see [[profile-likelihood-ratio]]).
2. Form the test statistic q̃_μ = −2 ln( L(μ, θ̂̂_μ) / L(μ̂, θ̂) ), with 0 ≤ μ̂ ≤ μ.
3. Get p-values for the signal+background and background-only hypotheses, usually via the **asymptotic formulae** (Cowan–Cranmer–Gross–Vitells) rather than by generating pseudo-experiments.
4. Scan μ; the smallest μ with CLs < 0.05 is the 95% CL upper limit.

Practical points from [[atlas-exotic-higgs-4b-6b-2025]]:

- Implemented in RooStats, driven by [[trexfitter]] over [[root-roofit|RooFit]].
- **The asymptotic approximation is checked against pseudo-experiments** for representative cases and agrees to better than 10%. This is the standard hygiene step — asymptotics fail at low event counts, which is exactly the regime a null search lives in.
- The **expected** limit (median under background-only) is quoted alongside the observed one; the comparison is what tells a reader whether an apparently strong limit came from sensitivity or from a downward fluctuation.
- Limits are quoted on σ/σ_SM × B, i.e. as a fraction of a Standard Model rate — the same normalisation habit as [[signal-strength]].

## Where it shows up

- [[atlas-exotic-higgs-4b-6b-2025]] — 95% CL limits of 4–25% / 24–38% / 10–20% depending on channel
- [[profile-likelihood-ratio]] — supplies the test statistic
- [[look-elsewhere-effect]] — the companion correction on the *discovery* side of the same fit

## Automation note *(inference)*

Limit setting is the most fully automated step of a HEP analysis — [[trexfitter]] takes a configuration and emits limits, pulls, ranking plots, and impact tables without further human input. It is also, for that reason, the step least worth automating further. The human decisions upstream of it (region definition, which uncertainties to de-correlate, whether the asymptotic check passed) are where the judgement lives. See [[ml-in-hep-analysis]].

## Limits on a model parameter, not only a cross section (2024)

[[atlas-same-sign-ww-jj-2024]] quotes two limit curves from one fit: σ_VBF × B(H5±± → W±W±) in fb, and the **model parameter sin θ_H** of the [[georgi-machacek-model]], because the signal rate ∝ sin²θ_H. The second curve is only drawn to 1500 GeV, and a hatched region marks where Γ/m > 10% makes the model inconsistent, so part of the "allowed" plane is theoretically excluded independently of the data. Its EFT intervals are also profile-likelihood intervals via Wilks' theorem, not CLs, which shows the wiki's sources do not use one convention.

## Two states, two ways to set the other to zero (2021)

[[cms-charged-higgs-vbf-vv-2021]] fits H±± → W±W± and H± → WZ together, then quotes two kinds of limit from the same likelihood:
- **Model-independent σ×B per state:** the other state's signal is set to zero.
- **Model parameter s_H:** both states enter at once with their [[georgi-machacek-model]]-predicted NNLO rates.

The two answers differ in what they assume, not in the data. A consumer comparing limits across experiments has to match not just the observable but *which other signals were allowed*. Case in point: ATLAS's H±±-only s_H limit and CMS's H±+H±± s_H limit have identical expected sensitivity at 500 GeV (0.239), with very different H±± σ×B sensitivity (inference, from both HEPData records). This source reports no pseudo-experiment check of the asymptotic approximation.

## Headline ranges splice curves (2024)

[[atlas-charged-higgs-vbf-combination-2024]] quotes "sin θ_H > 0.10–0.36 for 200–1500 GeV". Its HEPData record shows the **combined** curve ends at 1000 GeV (0.226), because the WZ channel stops there. The 0.36 is the **W±W±-only** limit at 1500 GeV. The combined observed range is 0.097–0.275 *(inference, from HEPData 153847)*. The same record publishes per-channel sin θ_H curves next to the combined one, so the gain from combining (6–18% over the better single channel in expected limit) can be read off directly. The asymptotic approximation was checked against pseudo-experiments.

**Rule for a consumer:** before quoting a limit range from an abstract, check which curve each endpoint comes from.

## Asymptotics checked, and a rounded headline (2023)

[[atlas-resonant-wz-lvll-2023]] states its asymptotic-vs-pseudo-experiment check in numbers: the limits agree below 500 GeV and differ by up to 6–10% above, where yields are small. [[atlas-exotic-higgs-4b-6b-2025]] gives one overall figure ("better than 10%"). This paper adds where the disagreement sits: at high mass, where yields are low, as expected for a large-sample approximation. The same paper's "sin θ_H > 0.3 excluded for 200 GeV–1 TeV" is true only after rounding, since HEPData has 0.3027 at 350 GeV. It also publishes the same limits from two selections (ANN and cut-based). This allows a direct comparison of what a selection does to the expected limit: 1.45–1.93× in σ×B (inference, HEPData 129151; see [[ml-in-hep-analysis]]).

## Related
[[profile-likelihood-ratio]] · [[look-elsewhere-effect]] · [[signal-strength]] · [[systematic-uncertainty-dominance]] · [[atlas-same-sign-ww-jj-2024]] · [[georgi-machacek-model]] · [[cms-charged-higgs-vbf-vv-2021]] · [[atlas-resonant-wz-lvll-2023]] · [[heavy-vector-triplet]]
