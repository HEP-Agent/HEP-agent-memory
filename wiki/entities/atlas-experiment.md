---
title: ATLAS experiment
type: entity
kind: experiment
tags: [hep, detector, atlas]
created: 2026-08-19
updated: 2026-11-29
sources: [atlas-higgs-run2-combination-2022, severi-quantum-tops-entanglement-2022, atlas-exotic-higgs-4b-6b-2025, atlas-same-sign-ww-jj-2024, atlas-charged-higgs-vbf-combination-2024, atlas-resonant-wz-lvll-2023]
confidence: high
---

# ATLAS

**What it is:** A general-purpose particle detector at the [[lhc]] at [[cern]] — one of the two experiments that discovered the [[higgs-boson]].

## Summary
Forward–backward symmetric, cylindrical, near-4π solid-angle coverage. Built to identify electrons, muons, τ leptons, photons, and jets, and to infer invisible particles from missing transverse momentum. Collaboration of ~2,900 authors (by the author list of [[atlas-higgs-run2-combination-2022]]).

## Detector layers
| Layer | What it does | Coverage |
|---|---|---|
| Inner detector (ID) | charged-particle tracking in a 2-T solenoid field | \|η\| < 2.5 |
| — pixel + IBL | ~4 hits/track; IBL added before Run 2 | vertex region |
| — SCT (silicon strips) | ~8 hits/track | |
| — TRT | extended tracking + electron ID via transition radiation | \|η\| < 2.0 |
| EM calorimeter | lead/liquid-argon, high granularity | \|η\| < 3.2 |
| Hadron calorimeter | steel/scintillator tile; Cu/LAr endcaps; Cu- and W/LAr forward | \|η\| < 4.9 |
| Muon spectrometer | air-core toroids, 2.0–6.0 Tm; MDTs + CSCs | \|η\| < 2.7 (trigger < 2.4) |

## Trigger
Hardware L1 accepts <100 kHz out of 40 MHz bunch crossings; software high-level trigger writes ~1 kHz to disk. **Everything not selected in real time is gone forever** — the sharpest irreversible decision in the pipeline, and a natural place to care about ML behaviour (see [[ml-in-hep-analysis]]).

## Key facts
- *b*- and *c*-jets identified by displaced decay vertices from long-lived hadrons
- Neutrinos and other non-interacting particles inferred from transverse momentum balance
- Run 2 delivered 139 fb⁻¹ at 13 TeV; Run 2 analyses achieved up to 50% better sensitivity than data volume alone would give

## ATLAS as a Delphes card
Outside phenomenology treats ATLAS as a **parameterised response function**: [[severi-quantum-tops-entanglement-2022]] simulates "the setup of ATLAS detector at the LHC" in Delphes and gets close enough to publish a projection the collaboration could act on. Their typical selection — ≥2 jets with p_T > 25 GeV and |η| < 2.5, ≥1 b-tagged, two isolated opposite-charge leptons above the same thresholds — is written against these detector limits, and their reconstruction efficiency for parton-level t̄t comes out at **12%**. The gap between this and the real thing is systematics and calibration, which is exactly what fast simulation cannot supply. See [[fast-detector-simulation]].

## The real detector, as described by its own search

[[atlas-exotic-higgs-4b-6b-2025]] supplies the detail the Delphes card abstracts away, and the specifics are what make or break a soft-b analysis:

- **Tracking** — pixel + IBL (4 hits), SCT (~8 hits), TRT to |η| = 2.0; |η| < 2.5. This is what makes millimetre-scale b-hadron displacement measurable, and hence all of [[heavy-flavour-tagging]].
- **Trigger** — 40 MHz bunch crossings → <100 kHz at level 1 (custom hardware) → ~1 kHz to disk (software high-level trigger). The reason the analysis triggers on the Z rather than the b-quarks: the discard is irreversible, and soft jets cannot survive it.
- **Calorimetry** |η| < 4.9; muon spectrometer with its own trigger chambers to |η| < 2.4; luminosity from LUCID-2, known to **0.83%** for full Run 2.
- Simulation is Geant4, or a faster parameterised calorimeter response — i.e. even inside the collaboration, full simulation is rationed. See [[fast-detector-simulation]].

Run 2 as used here is **140 fb⁻¹** (2015–2018), the number quoted by the newer source; older pages here say 139 fb⁻¹ — the difference is the luminosity re-calibration, not a different dataset.

## As an electroweak measurement machine (2024)

[[atlas-same-sign-ww-jj-2024]] is the first ATLAS source in the wiki that *measures* an SM process differentially, not a Higgs coupling fit and not a search. Detector points it leans on:
- **Electron charge identification** is a limiting factor for same-sign dilepton final states. A BDT charge selector on shower-shape and track–cluster variables keeps 99.4% (95%) of correct-charge electrons and rejects 83% (92%) of wrong-charge ones in the barrel (endcap). The ee channel is also restricted to |η| < 1.37, where there is less material and fewer conversions.
- **Forward jets to |η| = 4.5.** The two VBS tagging jets are the signature, so forward calorimetry is essential ([[vector-boson-scattering]]).
- Luminosity uncertainty 1.7% (LUCID-2) for the 139 fb⁻¹ Run-2 dataset; mean pile-up 33.7.

[[atlas-charged-higgs-vbf-combination-2024]] (2024) re-fits that search together with the H± → WZ search at the recalibrated **140.1 ± 1.2 fb⁻¹**. Its H±± numbers shift slightly from the standalone paper (see its Contradictions).

[[atlas-resonant-wz-lvll-2023]] is the standalone H± → WZ input to that combination, at 139 fb⁻¹. It is three leptons (e/μ) + E_T^miss, with Tight W / Tight Z lepton categories, DL1r b-veto at 85% efficiency, and PFlow anti-k_t 0.4 jets to |η| = 4.5. Its WZ-only limits come out 3–5% stronger than the same channel inside the combination (see its Contradictions).

## Related
[[lhc]] · [[cern]] · [[cms-experiment]] · [[higgs-boson]] · [[hepdata]] · [[root-roofit]] · [[dexter]] · [[heavy-flavour-tagging]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[fast-detector-simulation]] · [[severi-quantum-tops-entanglement-2022]] · [[atlas-same-sign-ww-jj-2024]] · [[atlas-charged-higgs-vbf-combination-2024]] · [[vector-boson-scattering]] · [[atlas-resonant-wz-lvll-2023]]
