---
title: Fast detector simulation
type: concept
tags: [hep, simulation, methods, automation, phenomenology]
created: 2026-08-23
updated: 2026-08-30
sources: [severi-quantum-tops-entanglement-2022, evenet-foundation-model-2026, atlas-exotic-higgs-4b-6b-2025]
confidence: medium
---

# Fast detector simulation

**Definition:** Parameterised, non-Geant4 simulation of a detector's trigger, response and reconstruction — fast enough that a small group can run a full analysis chain, approximate enough that the result is a projection rather than a measurement.

## Why it matters
It is what makes outside phenomenology possible. [[severi-quantum-tops-entanglement-2022]] is a four-author paper that nonetheless carries a complete analysis "up to the unfolded level" and concludes with "the analysis strategy presented here is robust and can be directly implemented by the experimental collaborations." Without fast simulation that paper is a page of formulae; with it, it is a proposal the collaborations can act on. This is the main channel by which theory ideas become experimental programmes, and it runs on a laptop-scale budget rather than a grid-scale one.

## How it works
The source uses **Delphes** configured with an ATLAS setup ([[atlas-experiment]]), applied downstream of [[monte-carlo-generator-stack]] output. Delphes parameterises tracking, calorimetry, b-tagging efficiency, lepton isolation and missing-energy resolution, then emits reconstructed objects. What it does *not* do is model the collaboration's real reconstruction software, calibrations, or systematic uncertainty sources — which is exactly why the source's uncertainties are statistical only.

The gap is patched by hand where it matters most: before neutrino reconstruction, the source **smears measured b momenta and missing energy according to the simulated distribution of reconstructed values around true values** — a bespoke correction acknowledging that the fast-sim response is where the reconstruction lives or dies.

## What it is not
| Fast simulation (Delphes) | Full simulation (Geant4 + collaboration software) |
|---|---|
| Parameterised response, seconds per event | Particle-by-particle transport, minutes per event |
| Public detector cards | Internal, versioned, calibration-coupled |
| Statistical uncertainties only, realistically | Full systematic breakdown — >2,600 sources in [[atlas-higgs-run2-combination-2022]] |
| Anyone can run it | Requires collaboration membership |

That table is the honest reason a Delphes projection and a collaboration measurement of the same quantity are not the same claim — and the reason this wiki should not read the two physics sources it now holds as commensurable. See [[systematic-uncertainty-dominance]].

## Automation surface *(inference)*
A fully public, deterministic, fast pipeline with a text-configured detector card is close to an ideal environment for an automated analysis agent: cheap iterations, known parton-level ground truth, no data access controls, and a published paper to score against. The reason this is worth noting is that the *interesting* HEP automation targets are mostly locked behind collaboration infrastructure; fast simulation is the part that is not. See [[ml-in-hep-analysis]].

## Where it shows up
- [[severi-quantum-tops-entanglement-2022]] — Delphes with an ATLAS card, feeding the dilepton selection and [[unfolding]]
- [[monte-carlo-generator-stack]] — the upstream half of the same chain

## Debates / open problems
- How much of the source's ~2σ HL-LHC Bell projection survives real detector systematics? Unanswerable from within the fast-sim framework.
- The source neglects t̄tV, diboson, fake-lepton and Z+jets backgrounds on the authority of the collaborations' published numbers ("a few percent"). Fast simulation cannot validate that choice — it inherits it *(inference)*.


## Fast sim as pretraining substrate — and the transfer it survives

[[evenet-foundation-model-2026]] uses Delphes with a **generic detector configuration** to generate its entire 500M-event pretraining corpus (2.93B generated, 18.5% selected). That is a new role for fast simulation in this wiki: not a cheap stand-in for one analysis, but the source of a *representation* that is subsequently transported elsewhere.

The transfer chain it demonstrates, in increasing order of difficulty:

1. Delphes generic detector → **full CMS detector simulation** (Task 1, X → YH on [[cms-open-data]] samples, with real pile-up and detector-induced shifts) — works; EveNet–Full wins across the mass grid.
2. Delphes → **real 2016 CMS collision data** (Task 4, Υ rediscovery) — works, and beats the published 6.4σ benchmark with 7.6σ.

This is evidence that what fast simulation gets right — gross event topology, object multiplicity, approximate kinematics — is enough to learn a transferable representation, even though it is not enough to make a measurement *(inference; the source demonstrates the transfer but does not diagnose why it works)*.

The limit is stated by the authors: no systematic evaluation has been done "under severe simulation mis-modelling relative to collision data". Since a pretrained model inherits its corpus's physics, generator mismodelling becomes a representation-level bias that no downstream fine-tune obviously removes. See [[hybrid-pretraining-with-simulation-labels]].

## Inside the collaboration, full simulation is also rationed

A detail from [[atlas-exotic-higgs-4b-6b-2025]] worth recording against this page's framing: ATLAS itself does not always run full Geant4. Samples are produced "using either the full ATLAS detector simulation based on Geant4 or a **faster simulation where the full Geant4 simulation of the calorimeter response is replaced by a parameterization**."

So the fast/full distinction is a continuum, not an inside/outside boundary — the collaboration trades simulation fidelity for sample size exactly as outsiders do, just at a different operating point and with the calibration infrastructure to correct what it loses. See [[heavy-flavour-tagging]] for what that infrastructure costs.

## Related
[[monte-carlo-generator-stack]] · [[unfolding]] · [[atlas-experiment]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[systematic-uncertainty-dominance]] · [[ml-in-hep-analysis]] · [[severi-quantum-tops-entanglement-2022]] · [[evenet-foundation-model-2026]] · [[hybrid-pretraining-with-simulation-labels]] · [[cms-open-data]]
