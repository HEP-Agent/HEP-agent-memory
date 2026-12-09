---
title: Monte Carlo generator stack (MadGraph / Pythia / Delphes / RooUnfold)
type: entity
kind: framework
tags: [hep, simulation, software, tooling, automation]
created: 2026-08-23
updated: 2026-11-30
sources: [afik-munoz-de-nova-tops-entanglement-2021, severi-quantum-tops-entanglement-2022, evenet-foundation-model-2026, atlas-exotic-higgs-4b-6b-2025, atlas-same-sign-ww-jj-2024, cms-charged-higgs-vbf-vv-2021, atlas-resonant-wz-lvll-2023, logan-zaro-gm-h5-vbf-benchmark-2015]
confidence: high
---

# Monte Carlo generator stack

**What it is:** The standard public toolchain for turning a Lagrangian into pseudo-data — matrix-element generation → parton shower → detector response → statistical correction — and the substrate on which essentially all HEP phenomenology runs.

## Summary
The stack is modular and each stage has a dominant public implementation. [[severi-quantum-tops-entanglement-2022]] runs the canonical configuration end to end, and its description doubles as a worked example of the pipeline's shape. Each stage is separately configurable, separately versioned, and separately capable of silently changing an answer — which is why the source spends as much text on validation as on physics.

## The stages, as used in the source

| Stage | Tool | Configuration in the source |
|---|---|---|
| Matrix elements | **MadGraph5_aMC@NLO** | LO in the SM, pp → ℓ⁻ℓ⁺ν ν̄ b b̄ at 13 TeV; **~5,000 diagrams** summed (non-, single-, double-resonant, plus non-top diagrams reaching the same final state); cuts only m_ℓℓ > 5 GeV (same flavour, for IR safety of γ*→ℓℓ) and lepton p_T > 10 GeV; rate normalised to a measured cross section |
| Spin correlations / finite width in decays | **MadSpin** | used for the NLO QCD robustness check at 250 fb⁻¹ |
| Shower and hadronisation | **Pythia 8** | default |
| Detector, trigger, reconstruction | **Delphes** | ATLAS setup — see [[fast-detector-simulation]] |
| Unfolding | **RooUnfold** | iterative Bayesian (3–6 iterations, 6–12 bins), cross-checked with SVD (k = 3–5) — see [[unfolding]] |

## Key facts
- **The stack is where the physics assumptions hide.** NLO QCD corrections to the [[spin-correlation-matrix]] are known to be small, so the source works at LO and verifies with MadSpin that the test statistics move only at the **percent level** — sub-leading to statistical uncertainty at realistic LHC luminosities (per [[severi-quantum-tops-entanglement-2022]]).
- **Summing ~5,000 diagrams including non-resonant contributions** is what lets the source claim its irreducible backgrounds are modelled rather than estimated — the final state, not the t̄t intermediate state, defines the generated process.
- RooUnfold sits in the [[root-roofit]] ecosystem; the rest of the stack is independent of it.
- Every tool here is **public and citable**, unlike the collaboration reconstruction software behind [[atlas-higgs-run2-combination-2022]].

## Relationships
- **Feeds** [[fast-detector-simulation]] → [[unfolding]] → [[spin-correlation-matrix]]
- **Used by** [[severi-quantum-tops-entanglement-2022]]
- **Adjacent to** [[root-roofit]] (statistics/fitting side of the same ecosystem)
- **Standing in for** the collaborations' full-simulation chains at [[atlas-experiment]] and [[cms-experiment]]

## Automation surface *(inference)*
Each stage is driven by text config — MadGraph process cards, Pythia settings, Delphes detector cards, RooUnfold parameters — which is to say the entire pipeline is an LLM-legible artefact. Its weakness as an automation target is also clear: correctness is not locally checkable. A wrong Pythia tune or an over-iterated unfold produces a plausible number, not an error. Validation is comparison against known results, and the source demonstrates the pattern (reproduce CMS's unfolded uncertainties at matched cuts before trusting your own). See [[ml-in-hep-analysis]].

## Open questions
- No version numbers or config files are published with [[severi-quantum-tops-entanglement-2022]] — no Zenodo, no HEPData, no repository. Reproducing it means rebuilding the stack from prose. What would it take to actually re-derive the paper's tables? *(open — a concrete test case for an analysis agent)*
- How much do generator-level choices (tune, PDF set, scale choice) move the entanglement markers? Not studied; only the LO→NLO step is checked.


## Same stack, industrial scale

[[evenet-foundation-model-2026]] runs the identical MadGraph5_aMC@NLO → Pythia → Delphes chain that [[severi-quantum-tops-entanglement-2022]] does, at √s = 13 TeV — but generates **2.93 billion events** and keeps 543M after preselection, across QCD, t̄t, t̄tW, t̄tZ, V+jets, dibosons and H(WW*). Generator-level filters (p_T > 10 GeV on jets/leptons/photons, |η| < 2.5 on leptons, process-specific multiplicity requirements) do the trimming.

Two observations worth carrying:

- **The public stack is the pretraining corpus.** Whatever this toolchain gets wrong about physics is now baked into a distributed model checkpoint, not just into one paper's tables. See [[hybrid-pretraining-with-simulation-labels]].
- **The reproducibility contrast is stark.** Same tools, opposite disclosure: [[severi-quantum-tops-entanglement-2022]] publishes no versions, no configs, no repository; [[evenet-foundation-model-2026]] publishes weights and datasets on HuggingFace and code on GitHub (pretraining configs alone are "upon request"). The obstacle to reproduction was never the stack — it is a norms question *(inference)*.

For the downstream [[cms-open-data]] samples, the generator chain is visible in the dataset names themselves (`powheg-pythia8`, `madgraphMLM-pythia8`, `amcatnlo-pythia8`) — i.e. full-simulation CMS production rather than Delphes.

## The collaboration version of the same stack

[[atlas-exotic-higgs-4b-6b-2025]] runs the same generators to a different standard, and the contrast is instructive. Powheg Box v2 + Pythia 8 for signal and tt̄; Sherpa 2.2.11 for V+jets at NLO for ≤2 partons and LO to 5; MadGraph5_aMC@NLO as the alternative; EvtGen for b/c-hadron decays; NNPDF3.0/3.1 PDFs; A14/AZNLO/A3 tunes; Geant4 (or parameterised calorimetry) instead of [[fast-detector-simulation|Delphes]].

Two things follow:

- **Every generator choice becomes a systematic.** Alternative samples exist *specifically* to be varied: Powheg+Herwig against Powheg+Pythia for parton-shower/hadronisation uncertainty; MadGraph5 against Powheg for ME-matching; seven-point scale variations for Z+jets; CKKW and QSF resummation-scale variations; PDF and α_s variations. The nominal sample is a choice, and the alternatives are the price of having made it.
- **Simulation is not trusted on rate.** The main backgrounds are reweighted to data in two steps (summed pseudo-continuous b-tagging score, then jet multiplicity and a reduced H_T), and their normalisations float freely in the fit. Additional-heavy-flavour production in tt̄ and Z+jets is explicitly "known to be mismodeled".

This is the gap between "a generator chain good enough for a projection" and "a generator chain good enough for a published limit" — and it is mostly made of calibration and variation samples rather than of better physics.


## The stack as a validator, not a pipeline

[[afik-munoz-de-nova-tops-entanglement-2021]] uses the least of this stack of any source here: **MadGraph + MadSpin only**, with no shower, no [[fast-detector-simulation|Delphes]], and no [[unfolding]]. Its physics is analytic LO QCD with PDF luminosity functions evaluated numerically from **NNPDF30LO** (cross-checked against CT10 and MSTW 2008 for stability); the generators appear solely to confirm that the numerically simulated D(M_t̄t) curve matches the closed-form one.

That inverts the usual dependency and is worth recording as a pattern: here the simulation is checked *against* a known answer rather than being the source of the answer. Every other source in this wiki runs the chain in the other direction, where — as this page notes — a wrong configuration yields a plausible number rather than an error. A closed-form result over a restricted phase space is the one cheap oracle the stack admits *(inference)*.

## Parton-shower recoil as a physics choice (VBS, 2024)

[[atlas-same-sign-ww-jj-2024]] shows a generator setting that is not a default and changes the physics:
- Pythia's default p_T-ordered ISR hands the recoil to the whole final state. That puts **too much radiation in the central rapidity region** for VBS, exactly where the rapidity-gap observables (N_gap-jets, ξ_j3) live. The fix is the **dipole-recoil** scheme. Herwig 7 is run in dipole-shower mode as the nominal choice.
- The signal is generated as **separate coupling orders** (EW O(α⁶), Int O(α⁵α_s), QCD O(α⁴α_s²)) with MG5_aMC 2.6.7 at LO. EFT samples are separate SM/interference/quadratic/cross-term samples.
- **Scale choice is a ~20% systematic.** Two MG5 samples of the same EW process, differing only in μ_R/μ_F (√(p_T^j1 p_T^j2) vs ½Σm_T), differ by ~20% in SR yield and by 40% in the top m_ℓℓ bin. The difference is assigned as an uncertainty.
- LO EW has **zero μ_R variation**, because there is no α_s at matrix-element level. A generator comparison (Sherpa vs MG5) stands in for the missing scale uncertainty.

Automation note *(inference)*: each of these is a config line with a physics consequence that someone had to know about. That is the case for encoding generator lore as checkable rules rather than folklore.

## Three years, three configurations (CMS, 2021)

[[cms-charged-higgs-vbf-vv-2021]] needs **three sets of every sample**, one per data-taking year, and the stack differs by year:

| | 2016 | 2017–2018 |
|---|---|---|
| Pythia | 8.226 | 8.230 |
| UE tune | CUETP8M1 | CP5 |
| PDF (signal) | NNPDF 2.3 LO | NNPDF 3.1 NNLO |
| PDF (background) | NNPDF 3.0 NLO | NNPDF 3.1 NNLO |
| MG5_aMC for ttV/VVV | 2.2.2 | 2.4.2 |

Signal: MG5_aMC 2.4.2 at LO, normalised to NNLO GM cross sections. EW W±W±/WZ: LO O(α⁶), then normalised with NLO QCD+EW corrections (−10 to −15%). QCD WZ: MLM-merged up to 3 partons, normalised to NNLO. tZq in the four-flavour scheme; b-initiated EW WZ is removed to avoid double counting it. Detector simulation is Geant4, not Delphes.

*(inference)* The per-year configuration table is exactly the kind of state an automated pipeline must track explicitly. A sample generated with the wrong year's tune is not an error; it is a plausible, slightly wrong number.

## One sample, several models: rescaling under the narrow-width assumption (2023)

[[atlas-resonant-wz-lvll-2023]] simulates [[heavy-vector-triplet]] **Model A only** (MG5 2.6.5 LO + Pythia 8.186) and gets Model B by scaling the cross-section. This is justified because the width stays below resolution and the angular distributions are the same. The GM signal (MG5 2.7.2, NLO, dipole recoil again) is generated at sin θ_H = 0.5 up to 800 GeV and 0.25 above, to stay inside existing constraints, then scaled. Background modelling uses a nominal and an alternative generator for each major process: WZ-QCD Sherpa 2.2.2 vs MG5 FxFx; WZ-EWK Pythia vs Herwig 7.2.1 shower. The difference is the modelling uncertainty.

*(inference)* "Generate once, rescale per model" is a validity claim (narrow width, same kinematics) that an automated pipeline should check rather than assume. The paper checks it in prose; a pipeline would need a Γ/resolution test per mass point.

## Where the normalisation comes from: theory tables (2015)

The GM signal samples above are generated at LO or NLO, then **normalised to NNLO QCD** from tables in [[logan-zaro-gm-h5-vbf-benchmark-2015]]. Those tables were computed with VBF@NNLO (structure-function approach) and MSTW2008. The widths come from GMCALC 1.0.1. Each is tabulated at s_H = 1 and scaled by s_H². NNLO moves NLO by ≈ 1%; the uncertainty that matters is a flat ±7% placeholder for missing NLO EW.

*(inference)* This supplies the per-mass-point test asked for above: Γ/m = s_H²Γ₁/m₅ from the note's width table. For the ATLAS choice (s_H = 0.5 up to 800 GeV) it gives 4.9% at 800 GeV, inside the 5% narrow-width assumption. The tables exist only as PDF text, so every analysis re-transcribes them.

## Related
[[fast-detector-simulation]] · [[unfolding]] · [[heavy-flavour-tagging]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[root-roofit]] · [[severi-quantum-tops-entanglement-2022]] · [[ml-in-hep-analysis]] · [[evenet-foundation-model-2026]] · [[cms-open-data]] · [[hybrid-pretraining-with-simulation-labels]] · [[afik-munoz-de-nova-tops-entanglement-2021]] · [[atlas-same-sign-ww-jj-2024]] · [[vector-boson-scattering]] · [[cms-charged-higgs-vbf-vv-2021]] · [[atlas-resonant-wz-lvll-2023]] · [[heavy-vector-triplet]] · [[logan-zaro-gm-h5-vbf-benchmark-2015]]
