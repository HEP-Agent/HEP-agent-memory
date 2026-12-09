---
title: CMS experiment
type: entity
kind: experiment
tags: [hep, detector]
created: 2026-08-19
updated: 2026-09-28
sources: [afik-munoz-de-nova-tops-entanglement-2021, atlas-higgs-run2-combination-2022, severi-quantum-tops-entanglement-2022, evenet-foundation-model-2026, atlas-exotic-higgs-4b-6b-2025, atlas-same-sign-ww-jj-2024, cms-charged-higgs-vbf-vv-2021]
confidence: low
---

# CMS

**What it is:** The other general-purpose detector at the [[lhc]]; co-discoverer of the [[higgs-boson]] with [[atlas-experiment]] in 2012.

## Status in this wiki
**Stub for the general entry, but no longer for searches:** [[cms-charged-higgs-vbf-vv-2021]] is the first CMS-authored source. Before it, CMS appears in [[atlas-higgs-run2-combination-2022]] only as the co-discoverer and as the source of the combined Higgs mass value.

**Obvious next source:** the CMS companion paper, *A portrait of the Higgs boson by the CMS experiment ten years after the discovery* (Nature, same July 2022 issue). Ingesting it would give the wiki two independent measurements of the same quantities — the first real chance to cross-check claims rather than accept one collaboration's numbers.

## Second appearance: as the calibration standard for spin measurements
[[severi-quantum-tops-entanglement-2022]] uses CMS twice, and in a role worth recording:

- Its published t̄t spin-correlation analysis (35.9 fb⁻¹) is the **benchmark the source validates against** — running their own chain at that luminosity with CMS's cuts reproduces CMS's unfolded statistical uncertainties. This is how an outside phenomenology paper earns credibility without collaboration data.
- CMS is also the authority cited for two limiting facts the source cannot derive itself: that Z+jets contamination after cuts is at the percent level, and that different entries of the [[spin-correlation-matrix]] carry unfolded uncertainties differing by **up to a factor ~2**.

So CMS functions here less as a subject than as a **published reference measurement** — the artefact that makes an external reproduction checkable. See [[unfolding]] and [[fast-detector-simulation]].


## As a data provider (2026)

A third role appears with [[evenet-foundation-model-2026]]: CMS as the supplier of **[[cms-open-data]]** — 121 individually DOI'd full-simulation NMSSM signal samples for a resonance-grid study, and the 2016 DoubleMu **real collision dataset** used to rediscover the Υ meson. That paper is, by its own claim, "the first comprehensive evaluation of a foundation model on CMS Open Data."

This is the collaboration functioning as infrastructure rather than as author, and it is the only channel in this wiki through which an outsider touches genuine LHC collision events rather than simulation. Contrast [[atlas-experiment]], for which no equivalent appears in any source here *(gap)*.

## As the competing search

On [[exotic-higgs-decays]], CMS holds the prior best 4b limit — 138 fb⁻¹ of Run 2, limits running from 1.1 at m_a = 20 GeV to 0.36 at 60 GeV — now superseded in sensitivity by [[atlas-exotic-higgs-4b-6b-2025]] (per that source). Both collaborations also cover the complementary 4μ, 2μ2τ, 4τ, bb̄μμ, bb̄ττ, 4γ and γγgg channels. Whether CMS sees anything at the two mass points where ATLAS finds ~2σ global deviations is unknown here *(gap)*.


## Fourth role: the measurement that was precise enough and asked the wrong question

[[afik-munoz-de-nova-tops-entanglement-2021]] builds its case around a single published CMS number: **D = −0.237 ± 0.011** for the t̄t spin-correlation trace observable, measured with **no restriction on the t̄t invariant mass**. At 4.6% relative uncertainty that measurement was already precise enough to establish entanglement at >5σ — the paper's own bar is 6% — but D > −1/3, so it showed nothing. Entanglement was destroyed by the angular and mass averaging, not by the precision.

This is the cleanest example in the wiki of a result whose limitation was a **selection choice, not a capability**: the data existed, the method existed, the analysis existed, and the missing ingredient was an upper cut at ~450 GeV. Worth holding onto whenever an agentic-analysis claim is framed as needing better measurement rather than better framing *(inference)*.

## Fifth role: the non-confirming competitor (2024)

[[atlas-same-sign-ww-jj-2024]] cites CMS twice as the comparison: its full-Run-2 (137 fb⁻¹) same-sign WW measurement gives aQGC limits that ATLAS calls "competitive" with its own, and a "similar, though less sensitive" H±± search found **no significant excess** in the mass region of ATLAS's 2.5σ-global excess at 450 GeV. The H±± search is now ingested as [[cms-charged-higgs-vbf-vv-2021]] (HIG-20-017, 137 fb⁻¹). "No significant excess" holds, but the CMS observed limit at 400–500 GeV does not exclude the ATLAS best-fit signal, and CMS fluctuates in the same direction at 500 GeV. This is the wiki's first pair of competing searches whose limits can be compared number for number from two HEPData records. The same-sign WW measurement is still not ingested. TODO.

## Related
[[atlas-experiment]] · [[higgs-boson]] · [[lhc]] · [[top-quark]] · [[unfolding]] · [[exotic-higgs-decays]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[severi-quantum-tops-entanglement-2022]] · [[cms-open-data]] · [[evenet-foundation-model-2026]] · [[afik-munoz-de-nova-tops-entanglement-2021]] · [[quantum-entanglement-in-collider-events]] · [[atlas-same-sign-ww-jj-2024]] · [[cms-charged-higgs-vbf-vv-2021]] · [[georgi-machacek-model]]
