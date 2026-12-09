---
title: Heavy-flavour tagging
type: concept
tags: [reconstruction, ml, b-tagging, calibration, systematics]
created: 2026-08-30
updated: 2026-08-30
sources: [atlas-exotic-higgs-4b-6b-2025, evenet-foundation-model-2026, atlas-higgs-run2-combination-2022]
confidence: high
---

# Heavy-flavour tagging

**Definition:** Identifying which reconstructed objects came from the decay of a b- or c-hadron, using the millimetre-scale displacement of the hadron's decay vertex from the primary interaction point.

## Why it matters

b-quarks are the Higgs boson's dominant decay product and a signature of top quarks, so a large fraction of LHC physics is gated on being able to say "this jet contained a b-hadron". It is also **the single most ML-saturated part of the experimental pipeline** — every modern tagger is a trained neural network — and, precisely because of that, the place where the field's rules for using ML in a published result are most visible: a tagger is never trusted on its simulated performance. Its efficiency is measured in data, corrected by scale factors, and its uncertainty decomposed into dozens of nuisance parameters that enter the final [[profile-likelihood-ratio]] fit.

In [[atlas-exotic-higgs-4b-6b-2025]] this is not a supporting detail — it is the analysis. And its uncertainty is one of the two things that make the low-mass limits systematics-limited.

## How it works

The physical handle: a b-hadron lives ~1.5 ps, flies a few mm, and decays into several charged tracks with large impact parameters, often via a c-hadron. A tagger combines track impact parameters, reconstructed secondary vertices, and decay-chain topology into a per-jet flavour probability.

Three distinct regimes appear in [[atlas-exotic-higgs-4b-6b-2025]], and the analysis unifies them into an abstraction it calls the **b-object**:

| Regime | Signature | Algorithm | Notes |
|---|---|---|---|
| Resolved | one b-hadron per R=0.4 jet | **DL1r** — deep NN over low-level taggers | 4 working points (85/77/70/60%) define a *pseudo-continuous* score |
| Merged | two b-hadrons in one jet | **[[dexter|DeXTer]]** — deep-sets NN over an extended track collection | needed when the parent is light and boosted |
| Sub-jet | b-hadron too soft to form a jet | **TC-LVT** track-clustered soft secondary vertex | recovers acceptance in high-multiplicity final states |

**Working points, not scores.** Taggers are calibrated at discrete efficiency thresholds because that is what can be measured in data. The pseudo-continuous score is the compromise: five ordered bins rather than a continuous discriminant, each calibrated.

## Where the uncertainty comes from

Calibration is a small industry in itself, each measurement giving its own uncertainty decomposition (all per [[atlas-exotic-higgs-4b-6b-2025]]):

| Efficiency measured | In what events | Variations |
|---|---|---|
| DL1r b-jets | dileptonic tt̄ | 45 |
| DL1r c-jets | hadronic W in single-lepton tt̄ | 20 |
| DL1r light jets | negative-tag method in Z+jets | 20 |
| DeXTer B-jets and b-jet mis-tag | tt̄ and Z+g(→bb̄), gluon splitting | 12 eigenvector variations |
| TC-LVT soft vertices | tt̄, binned in pileup | 3 |

DeXTer scale factors run **1.0–1.9 with uncertainties 0.1–0.5** — i.e. simulation can be wrong about merged-b efficiency by nearly a factor two, and the correction itself is known only to tens of percent. That is why the m_a = 12 GeV limit is systematics-limited (see [[systematic-uncertainty-dominance]]).

## The constraint this places on ML in HEP

A learned component is only usable if its performance can be measured in data on a process with a known answer. This is the concrete mechanism behind an observation running through [[ml-in-hep-analysis]]: HEP adopts ML enthusiastically at the level of *calibratable components* and hesitantly at the level of *end-to-end analyses*. A b-tagger can be calibrated in tt̄; a foundation model that ingests the whole event and emits a significance cannot obviously be calibrated in anything.

This is the sharpest open challenge to [[foundation-models-in-hep]] that the wiki currently holds *(inference — no source states it this way)*.

## Where it shows up

- [[atlas-exotic-higgs-4b-6b-2025]] — three taggers plus a b-object abstraction; tagging uncertainty limits the result
- [[evenet-foundation-model-2026]] — flavour tagging enters as an *input feature* to the event point cloud, not as a calibrated object; the model never re-derives it
- [[atlas-higgs-run2-combination-2022]] — H→bb̄ observation depends entirely on it
- [[top-quark]] — every top analysis tags the b from t→Wb
- [[dexter]] — the merged-b tagger
- [[monte-carlo-generator-stack]] — [[fast-detector-simulation|Delphes]] models tagging as a flat efficiency, which is exactly what the calibration industry exists to correct

## Related
[[dexter]] · [[systematic-uncertainty-dominance]] · [[ml-in-hep-analysis]] · [[particle-cloud-event-representation]] · [[exotic-higgs-decays]]
