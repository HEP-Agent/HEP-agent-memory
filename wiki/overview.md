---
title: Overview
type: meta
tags: []
created: 2026-08-19
updated: 2026-11-30
confidence: low
---

# Overview

The map of the domain: **agentic AI for high-energy physics**. Two halves, one bridge.

## Shape of the field

**Physics half** — what HEP measures and how. Five sources in, spanning the genres a collider literature produces — a measurement, a theory proposal, a projection, and a search:

- **The mature measurement.** Anchored on the [[higgs-boson]]: discovered 2012, mapped in detail by [[atlas-experiment]] at the [[lhc]] through Run 2, and so far exactly as the [[standard-model]] predicts ([[atlas-higgs-run2-combination-2022]]). The machinery — [[signal-strength]], the [[kappa-framework]], [[simplified-template-cross-sections]], [[profile-likelihood-ratio]] — is the vocabulary any agent working here has to speak. Limited by [[systematic-uncertainty-dominance]].
- **The theory proposal.** [[afik-munoz-de-nova-tops-entanglement-2021]] — the origin of the whole collider-quantum-information line: [[top-quark]] spins as a two-qubit state, entanglement readable from **one** angular distribution as D = tr[C]/3 < −1/3, plus a [[quantum-tomography]] protocol that nothing since has implemented. Analytic LO, no pipeline, no artefacts. Its lesson is that the limiting step was a *selection choice* — a CMS measurement precise enough to show entanglement had already been published, and showed nothing, because it applied no mass cut.
- **The frontier projection.** [[top-quark]] pairs as a TeV-scale two-qubit system ([[severi-quantum-tops-entanglement-2022]]): [[quantum-entanglement-in-collider-events]] is a >5σ measurement sitting in already-recorded data, while a [[chsh-bell-inequality]] test stalls at ~2σ even after HL-LHC. Statistical uncertainties only; the bottleneck is [[unfolding]], not systematics.
- **The null-result search.** [[exotic-higgs-decays]] into light hidden-sector scalars ([[atlas-exotic-higgs-4b-6b-2025]]): 140 fb⁻¹, no excess, [[cls-limit-setting|95% CL limits]] of 4–25%, and two ~2σ deviations that the [[look-elsewhere-effect]] deflates. Most of the intellectual work is in [[heavy-flavour-tagging]] and region design, not in the statistics. This is where the wiki learns what a *calibrated* learned component looks like — see [[dexter]] and [[trexfitter]].

- **The electroweak measurement, three times interpreted.** [[vector-boson-scattering]] in same-sign W±W±jj ([[atlas-same-sign-ww-jj-2024]]): fiducial and differential cross sections unfolded by likelihood, then dimension-8 [[effective-field-theory]] limits and a [[georgi-machacek-model]] H±± search from the same fit machinery. Statistics-limited; the richest [[hepdata]] record in the wiki (with Rivet); one fluctuation that answers to all three interpretations ([[look-elsewhere-effect]]).
- **The competing search.** [[cms-charged-higgs-vbf-vv-2021]] — CMS's VBF H±± → W±W± and H± → WZ search, the wiki's first CMS-authored source. Read against the ATLAS record at matched masses, it neither confirms nor excludes the 450 GeV excess. Its [[hepdata]] record has a covariance matrix and three documented traps.
- **The combination.** [[atlas-charged-higgs-vbf-combination-2024]] is ATLAS's joint fit of H±± → W±W± and H± → WZ, with the strongest GM limits to date. The excess moves to 375 GeV and stays at 2.5σ global: the two channels peak 75 GeV apart, so adding the second channel did not raise the significance.
- **The WZ input, with an ML/cut-based pair.** [[atlas-resonant-wz-lvll-2023]] is the standalone H± → WZ search, also interpreted for a [[heavy-vector-triplet]] W′. It publishes its VBF search twice, once with an ANN and once cut-based for reinterpretability. That puts a number on what an unreleased ML selection costs outsiders (1.5–1.9× in expected σ×B). The 375 GeV excess appears only in the ANN selection.

**Methods half** — ML and agentic systems applied to that workflow. **Open, but only halfway.** [[evenet-foundation-model-2026]] is the wiki's first dedicated methods source: [[evenet]], an event-level [[foundation-models-in-hep|foundation model]] pretrained on 500M simulated events with [[hybrid-pretraining-with-simulation-labels]], which replaces the per-analysis model-building layer with one fine-tunable backbone and validates on **real** collision data ([[cms-open-data]]). It lands directly on the physics half — same t̄t observable D as [[severi-quantum-tops-entanglement-2022]] — which makes it the first source that genuinely bridges rather than sits in one half. It now has a second point of contact: its exotic-Higgs benchmark is the same final state as [[atlas-exotic-higgs-4b-6b-2025]], so the wiki holds one matched pair of *foundation-model benchmark* and *real collaboration search*.

The methods half now also holds its first **code** source: [[evenet-tt2l-qc-study-code-2026]], the released analysis repository for EveNet's t̄t benchmark. It adds no physics; it makes the fine-tuning recipe, the event selection and the [[unfolding]] configuration literal, and it is the first artefact in the wiki an agent could actually be run against. See [[synthesis]].

The **agent** half is still empty. Nothing here describes an LLM agent, a memory system, or an autonomous workflow. The closest any source comes is EveNet's own closing line, that models of its class "may serve as building blocks for autonomous analysis systems."

**Bridge** — [[ml-in-hep-analysis]].

## Main threads
| Thread | Status | Key pages |
|---|---|---|
| Higgs couplings, measured | well covered, one source | [[higgs-boson]] · [[kappa-framework]] · [[atlas-higgs-run2-combination-2022]] |
| Collider quantum information | **three sources + released code, spanning 2021→2026; the wiki's best-covered thread** | [[quantum-entanglement-in-collider-events]] · [[quantum-tomography]] · [[chsh-bell-inequality]] · [[spin-correlation-matrix]] · [[helicity-basis]] · [[top-quark]] |
| Statistical machinery | three approaches: profiled likelihood, resampling, CLs exclusion | [[profile-likelihood-ratio]] · [[signal-strength]] · [[cls-limit-setting]] · [[look-elsewhere-effect]] |
| Simulation and correction chain | well covered — the most automatable surface found so far; fast sim now doubles as pretraining substrate | [[monte-carlo-generator-stack]] · [[fast-detector-simulation]] · [[unfolding]] |
| **ML for collider analysis** | **newly opened — one strong source, open weights and code** | [[foundation-models-in-hep]] · [[evenet]] · [[hybrid-pretraining-with-simulation-labels]] · [[particle-cloud-event-representation]] · [[spanet]] |
| Model-independent searches | one source, real collision data | [[weakly-supervised-anomaly-detection]] · [[cms-open-data]] |
| ML evaluation metrics | one source | [[significance-improvement-characteristic]] |
| Electroweak / VBS measurements + EFT | four sources: one ATLAS measurement with three result types, one CMS resonance search on the same final states, the ATLAS WZ resonance search, one ATLAS two-channel combination | [[vector-boson-scattering]] · [[effective-field-theory]] · [[georgi-machacek-model]] · [[heavy-vector-triplet]] · [[atlas-resonant-wz-lvll-2023]] · [[atlas-same-sign-ww-jj-2024]] · [[cms-charged-higgs-vbf-vv-2021]] · [[atlas-charged-higgs-vbf-combination-2024]] |
| Kinematic / BSM searches | one full source; null result, hidden-sector scalars | [[exotic-higgs-decays]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[cls-limit-setting]] · [[look-elsewhere-effect]] |
| Reconstruction and calibrated ML components | **new — the rule ML must satisfy to enter a published result** | [[heavy-flavour-tagging]] · [[dexter]] · [[particle-cloud-event-representation]] |
| The precision bottleneck | now known to be regime-dependent, not universal | [[systematic-uncertainty-dominance]] |
| Tooling and data infrastructure | stubs, plus three real ones | [[root-roofit]] · [[trexfitter]] · [[hepdata]] · [[cms-open-data]] · [[nersc-perlmutter]] |
| Reproducibility / released pipelines | one code source; runs halfway | [[evenet-tt2l-qc-study-code-2026]] · [[hepdata]] · [[root-roofit]] · [[unfolding]] |
| Agents in scientific workflow | **one source, a rule file rather than a paper**: [[evenet-agent]]'s unfolding skill, which disagrees with the playbook on two points | [[evenet-agent-unfolding-skill-2026]] · [[evenet-agent]] · [[ml-in-hep-analysis]] · [[benchmarking-agent-memory-in-hep]] |
| Open physics frontier | named, not measured | [[higgs-self-coupling]] |

## Hubs
[[ml-in-hep-analysis]] (the bridge, now fed from both directions) · [[atlas-higgs-run2-combination-2022]] · [[severi-quantum-tops-entanglement-2022]] · [[evenet-foundation-model-2026]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[afik-munoz-de-nova-tops-entanglement-2021]] · [[systematic-uncertainty-dominance]] · [[higgs-boson]] · [[top-quark]] · [[unfolding]]

## Frontier
The imbalance has shifted but not closed: **four physics sources, two methods sources (one a paper, one its code), zero agent sources.** The third source removed the wiki's worst gap — it now knows what modern ML in collider analysis actually looks like, from a paper that publishes weights, code and 121 dataset DOIs — and in doing so made the remaining gap specific rather than vague. The open question is no longer "does ML matter here" but **what is left for an agent once the ML layer is a fine-tune**: analysis design, recipe search, and the checks that catch a plausible-looking wrong number ([[weakly-supervised-anomaly-detection]]'s calibration diagnostic is the one worked example the wiki has).

The fourth source narrows it further from the other side. Frontier HEP is **not** ML-shy — a single 2025 search runs seven trained models before its own classifier — but every one of them is a *component calibrated in data* whose uncertainty enters the likelihood. That, not conservatism, is the barrier an end-to-end model faces; and in the regime where that source is systematics-limited, a better discriminant would not have improved the result at all. See [[heavy-flavour-tagging]] and [[synthesis]].

The sixth source runs the thread backwards in time rather than forwards: [[afik-munoz-de-nova-tops-entanglement-2021]] is the 2020/2021 proposal every later t̄t quantum result descends from. Three things it changes. It supplies the observable in the form the collaborations use (**D = tr[C]/3 < −1/3**, one histogram) and exposes a **notation collision** — the 2026 papers call a different quantity D — that would silently corrupt any cross-source precision comparison. It opens the wiki's first genuine **methodological contradiction between sources**: the fixed beam basis versus the [[helicity-basis]] everything else uses, harmless for entanglement markers and fatal for [[quantum-tomography]]. And it leaves one concrete step unclaimed by anybody since — the positivity-constrained MLE that turns fifteen numbers into a state.

The fifth source is the first that is **code rather than prose**, and the ingest found things no reader of the corresponding paper could have: the event selection, the unfolding regularisation, four observables computed and never reported, and three implementation defects. Released code is a source class of its own here, not an appendix. See [[evenet-tt2l-qc-study-code-2026]] and [[synthesis]].
