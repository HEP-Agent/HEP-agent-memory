---
title: DeXTer
type: entity
kind: model
tags: [ml, b-tagging, deep-sets, atlas, reconstruction]
created: 2026-08-30
updated: 2026-08-30
sources: [atlas-exotic-higgs-4b-6b-2025]
confidence: medium
---

# DeXTer

**What it is:** An [[atlas-experiment|ATLAS]] deep-sets neural network that identifies a single jet containing the **merged** hadronisation products of *two* b-quarks — a "double-b" or B-jet tagger for the low-mass, low-p_T regime.

## Summary

Standard [[heavy-flavour-tagging|b-tagging]] assumes one b-hadron per jet. When a light boson decays to bb̄ with large boost, both b's land in one R = 0.4 jet and the assumption breaks: the standard track collection associated with the jet does not even capture all the relevant tracks. DeXTer is the answer for that regime, and it is what makes [[atlas-exotic-higgs-4b-6b-2025]] possible at m_a ≲ 20 GeV. Existing merged-jet techniques were efficient only for high-mass, high-p_T jets; a Higgs decaying to two light scalars produces neither.

Its architecture is notable for this wiki: a **deep-set network over a variable-size collection of tracks and reconstructed vertices** — permutation-invariant by construction, the same inductive bias as [[particle-cloud-event-representation]], applied at the level of one jet rather than one event.

## Key facts

*(all per [[atlas-exotic-higgs-4b-6b-2025]], which cites the dedicated DeXTer paper for details)*

- **Inputs:** tracks from an extended, large-R (R = 0.8) track-jet built around each isolated jet; reconstructed secondary vertices; and the properties of two Exk_t⁽²⁾ subjets obtained by exclusive-k_t clustering to exactly two axes — an explicit estimate of the two b flight directions.
- **Discriminating signal:** more than one secondary vertex inside the jet, or a single vertex of anomalously high mass, plus displaced tracks aligned along two distinct axes.
- **Working points:** 60% (loose, B_l) and 40% (tight, B_t). Mis-tag rate for a *single*-b jet is 7% and 2.5% respectively.
- **Companion regression:** a similarly structured NN, with an extra deep-set encoder for muons inside the track-jet, regresses the B-jet mass. Trained with a **Huber loss (δ = 1)** on merged a→bb̄ signal MC; the target is the ratio of generator-level R=0.8 particle-jet mass to track-jet mass.
- **Calibration:** efficiency measured in data using tt̄ and Z+g(→bb̄) events, exploiting gluon splitting g→bb̄ as the main SM source of low-p_T b-pairs. Scale factors **1.0–1.9, uncertainties 0.1–0.5**, extended to 200–500 GeV for the 0ℓ channel. A simultaneous fit across p_T, working point and generator flavour is diagonalised into **12 uncorrelated eigenvector variations**.
- Not applied above p_T = 200 GeV in the 2ℓ channel, where the signal has no such jets.
- The Exk_t⁽²⁾ subjet axes recover the correct generator-level flavour in ~90% of jets, per a boosted H→bb̄ study.

## Why it matters here

DeXTer is the clearest single example in the wiki of **how a learned component actually enters a published physics result**: trained on simulation, calibrated against data on a known process, and then represented in the final fit not by its accuracy but by twelve nuisance parameters. Its calibration uncertainty is a dominant contribution to the m_a = 12 GeV limit — so the analysis is limited less by how well the network classifies than by how well its classification can be *measured*.

That is the discipline any [[foundation-models-in-hep|foundation model]] entering a real search would have to satisfy, and neither [[evenet-foundation-model-2026]] nor this wiki has an account of how it would. *(inference)*

## Relationships

- **Built by** [[atlas-experiment]]
- **Complements** DL1r (resolved single-b tagging) and TC-LVT (soft vertices) — see [[heavy-flavour-tagging]]
- **Used by** [[atlas-exotic-higgs-4b-6b-2025]] to define B-jets and hence b-objects
- **Architecturally akin to** [[spanet]] and [[evenet]] in its use of permutation-invariant set encoders, at a smaller scale

## Open questions

- Is DeXTer public — weights, code, or ONNX? Not stated in the extracted text. *(gap)*
- Scale factors ranging up to 1.9 mean simulation is badly wrong about merged-b efficiency. What drives that, and is it a simulation problem or a tagger problem?

## Related
[[heavy-flavour-tagging]] · [[atlas-experiment]] · [[particle-cloud-event-representation]] · [[systematic-uncertainty-dominance]]
