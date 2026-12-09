---
title: Large Hadron Collider (LHC)
type: entity
kind: facility
tags: [hep, accelerator]
created: 2026-08-19
updated: 2026-09-28
sources: [afik-munoz-de-nova-tops-entanglement-2021, atlas-higgs-run2-combination-2022, severi-quantum-tops-entanglement-2022, evenet-foundation-model-2026, atlas-exotic-higgs-4b-6b-2025, atlas-same-sign-ww-jj-2024, cms-charged-higgs-vbf-vv-2021]
confidence: medium
---

# LHC

**What it is:** The proton–proton collider at [[cern]] that produces the collisions [[atlas-experiment]] and [[cms-experiment]] record.

## Run structure
| Run | Years | Energy | Integrated luminosity |
|---|---|---|---|
| Run 1 | 2011–2012 | 7–8 TeV | discovery-era dataset |
| Run 2 | 2015–2018 | **13 TeV** | **139 fb⁻¹** (ATLAS) |
| Run 2 + Run 3 | through ~2026 | 13–13.6 TeV | **~350 fb⁻¹** assumed in projections (per [[severi-quantum-tops-entanglement-2022]]) |
| HL-LHC | future | — | **3 ab⁻¹** — projected ~20× current dataset |

The Run 1 → Run 2 jump from 8 to 13 TeV raised the Higgs production rate as well as the collision count; together these gave 30× more Higgs bosons than at discovery (per [[atlas-higgs-run2-combination-2022]]).

## Key facts
- Bunch crossings at 40 MHz
- ~9 million Higgs bosons produced in ATLAS during Run 2, of which only ~0.3% are experimentally accessible
- Increasing pile-up (proton interactions per bunch crossing) is a standing reconstruction challenge that Run 2 algorithms were re-optimized for

## Not only a discovery machine
The LHC also functions as a **quantum-information instrument**. Because [[top-quark]] pairs decay before their spins decohere, t̄t events realise a two-qubit system at TeV energies — per [[severi-quantum-tops-entanglement-2022]], a spin-correlation experiment in the high-p_T regime is the entangled-photon experiment of quantum optics "characterised by a 10¹² times larger energy." See [[quantum-entanglement-in-collider-events]] and [[chsh-bell-inequality]].

## Open questions
- What do HL-LHC's 20× statistics actually buy, given [[systematic-uncertainty-dominance]] in the best-measured channels? *(gap — needs a source on HL-LHC projections)*
- One partial answer now exists and it is negative: 3 ab⁻¹ takes a t̄t Bell test only from inconclusive to **~2σ**, because the limiting factor is [[unfolding]] and the high-p_T cross section, not luminosity (per [[severi-quantum-tops-entanglement-2022]]).


## As a data source for ML pretraining

All of [[evenet]]'s 543M pretraining events are pp collisions at **√s = 13 TeV**, and its precision benchmark is scaled to **140 fb⁻¹**, the ATLAS Run-2 integrated luminosity (per [[evenet-foundation-model-2026]]). Its real-data validation uses 2016 [[cms-open-data]]. So the LHC appears here in a third role beyond machine and dataset: the *distribution* a foundation model is pretrained on — which means "13 TeV pp" is now a property baked into a distributed model checkpoint rather than only into a paper *(inference)*.

## A note on the Run-2 luminosity number

Sources here quote both **139 fb⁻¹** ([[atlas-higgs-run2-combination-2022]], [[severi-quantum-tops-entanglement-2022]]) and **140 fb⁻¹** ([[atlas-exotic-higgs-4b-6b-2025]]) for the same 2015–2018 ATLAS dataset. Not a contradiction: ATLAS re-derived its Run-2 luminosity calibration, with a final uncertainty of 0.83%. Newer papers use 140.


## The gg-dominance precondition

That the LHC is a *proton–proton* machine is not incidental to the quantum-information programme: gluon fusion dominates t̄t production there, and gg → t̄t at threshold is the only channel producing the rotationally invariant spin singlet that survives averaging over top directions (per [[afik-munoz-de-nova-tops-entanglement-2021]]). At a p̄p machine such as the Tevatron the q̄q fraction is far larger, and q̄q at threshold gives a *separable* state. The measurement is a property of the collider's initial state as much as of the top quark.

The same source quotes **~5 × 10⁴** dilepton events surviving M_t̄t ∈ [2m_t, 450 GeV] at **139 fb⁻¹** including efficiency and acceptance — the yield estimate the >5σ claim rests on, borrowed from an existing ATLAS measurement rather than simulated.

## Two Run-2 luminosity numbers in one wiki

[[atlas-same-sign-ww-jj-2024]] uses **139 fb⁻¹ with a 1.7% uncertainty** (LUCID-2), from 2015–2018, mean pile-up 33.7 and single-lepton trigger thresholds of 20–26 GeV. [[atlas-exotic-higgs-4b-6b-2025]] uses 140 fb⁻¹, after the later luminosity recalibration. Same data, different vintage; do not combine them naively.

CMS quotes its Run 2 as **137 fb⁻¹** (137 ± 2 in the text; 1.8% on the total after a later recalibration), per [[cms-charged-higgs-vbf-vv-2021]]. It differs from ATLAS's 139/140 fb⁻¹ (unsourced — inference: each detector recorded a different amount of good-quality data).

## Related
[[cern]] · [[atlas-experiment]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[higgs-boson]] · [[higgs-self-coupling]] · [[top-quark]] · [[quantum-entanglement-in-collider-events]] · [[severi-quantum-tops-entanglement-2022]] · [[evenet-foundation-model-2026]] · [[cms-open-data]] · [[afik-munoz-de-nova-tops-entanglement-2021]] · [[quantum-tomography]] · [[atlas-same-sign-ww-jj-2024]]
