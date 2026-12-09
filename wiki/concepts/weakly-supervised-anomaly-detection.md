---
title: Weakly supervised anomaly detection
type: concept
tags: [ml, anomaly-detection, model-independent-search, generative-models, hep]
created: 2026-08-24
updated: 2026-08-24
sources: [evenet-foundation-model-2026]
confidence: medium
---

# Weakly supervised anomaly detection

**Definition:** Searching for a localised excess without specifying the signal model: learn the background distribution in *sidebands* of a resonant variable, interpolate it into the signal region, and train a classifier to separate observed data from that learned background. The classifier score is the (asymptotically) most powerful mass-independent test statistic.

## Why it matters
Every conventional search fixes a signal hypothesis first — a mass, a topology, a coupling — and optimises for it. That is efficient and, if nature chose something else, blind. Model-independent searches trade some sensitivity for coverage. The construction here is the one that makes them statistically respectable: it turns "find something weird" into a well-posed likelihood-ratio problem.

## How it works
The CATHODE-style pipeline used as the baseline in [[evenet-foundation-model-2026]]:

1. Pick a resonant variable (there, the dimuon invariant mass m_μμ) and define sidebands + a signal region.
2. Fit p_Bkg(m) in the sidebands — a quintic polynomial, bin width 1.5%, chosen slightly wider than the ~1% mass resolution.
3. Train a **conditional generative model** on sideband events to learn p_Bkg(x | m), then sample it at signal-region masses. This is the interpolation step, and it is where [[evenet]] substitutes a diffusion point-cloud generator for the original normalising flow.
4. Train a classifier (BDT ensemble, 5-fold CV) to separate observed signal-region data from generated background. Input features must **exclude** anything correlated with m, or the classifier sculpts a fake bump.
5. Write p_Data(x) = μ·p_sig(x) + (1−μ)·p_Bkg(x); the classifier score z(x) maps monotonically to the likelihood ratio ℓ(x) = p_sig/p_Bkg. Weight each event by ℓ (negative weights zeroed) and fit the weighted mass spectrum — more sensitive than a single cut.

**Control channels are the validation.** In [[evenet-foundation-model-2026]] the same-sign dimuon sample has no resonance, so OS→SS and SS→SS configurations must come out consistent with zero; SS→OS gives a small non-zero value because the resonance is present only in evaluation.

## The result worth remembering
Rediscovering the Υ in 2016 [[cms-open-data]] from 10,640 sideband training events:

| Generator | Median significance |
|---|---|
| Published CATHODE benchmark (normalising flow) | 6.4σ |
| EveNet–Full (pretrained diffusion) | **7.6⁺⁰·⁴₋₀.₄σ** |
| EveNet–SSL | 7.4σ |
| EveNet–Scratch | **1.45σ** |

The scratch collapse is the diagnostic, not a footnote — see below.

## The calibration diagnostic
Generative models do not automatically respect exact kinematics. [[evenet-foundation-model-2026]] forces generated dimuons onto the correct two-body configuration (boost to the dimuon rest frame, make the muons on-shell and back-to-back at the conditioned mass, boost back). The **size of the required correction** becomes a probe of whether the model learned physics:

- Pretrained models: **11–16%** per-event momentum adjustment.
- From-scratch model: **75%** — and its significance collapses once physical consistency is enforced.

The authors' reading: the scratch model "was merely memorising noise and data rather than learning the underlying physics." This generalises well beyond anomaly detection — *enforce a known exact constraint and measure how hard you had to push* is a cheap, general test for whether a generative physics model is real *(inference)*.

## Where it shows up
- [[evenet]] — Task 4, the only benchmark on real collision data
- [[cms-open-data]] — the substrate that makes it possible outside a collaboration

## Debates / open problems
- Sideband interpolation assumes the background is smooth across the signal region; a background that isn't invalidates the whole construction.
- Feature selection to avoid mass sculpting is a human judgement made per analysis. *(inference: an obvious automation target, and an obvious way for an automated pipeline to fool itself.)*
- Sensitivity relative to a dedicated search for the signal that is actually there is never free; no source here quantifies the loss. *(gap)*

## Related
[[significance-improvement-characteristic]] · [[profile-likelihood-ratio]] · [[foundation-models-in-hep]] · [[ml-in-hep-analysis]]
