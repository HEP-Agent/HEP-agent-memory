---
title: Top quark
type: entity
kind: particle
tags: [hep, top-quark, standard-model, quantum-information]
created: 2026-08-23
updated: 2026-09-08
sources: [afik-munoz-de-nova-tops-entanglement-2021, severi-quantum-tops-entanglement-2022, evenet-foundation-model-2026, atlas-exotic-higgs-4b-6b-2025]
confidence: high
---

# Top quark

**What it is:** The heaviest known elementary particle (m_t ≈ 173 GeV) — and, because it decays before its spin decoheres, the only particle that turns a hadron collider into a TeV-scale quantum-information laboratory.

## Summary
The top quark is the third-generation up-type quark. Its defining practical feature is speed: it decays semi-weakly (t → Wb, then W → ℓν) on a timescale shorter than the QCD hadronisation and spin-randomisation timescales, so unlike every other quark it never forms a hadron and its spin state is transmitted intact to its decay products. That makes t̄t pairs the substrate for the entanglement and Bell measurements in [[severi-quantum-tops-entanglement-2022]]. Its large Yukawa coupling also makes it the fermion most strongly coupled to the [[higgs-boson]] — the *ttH* process is one of the channels measured in [[atlas-higgs-run2-combination-2022]].

## Key facts
- Decays before chromomagnetic radiation randomises its spin, because m_t Λ⁻²_QCD ≫ Γ⁻¹_t (per [[severi-quantum-tops-entanglement-2022]]).
- Never hadronises — the only quark observed as a free-ish particle.
- **Spin analysing power α = ±1** for the charged lepton from t → Wb → ℓν, thanks to the left-handed weak interaction: the differential width is (1 + α cos φ)/2 in the top rest frame. The lepton direction is therefore a perfect proxy for the parent's spin (per [[severi-quantum-tops-entanglement-2022]]).
- **Pair production leaves tops unpolarised but spin-correlated.** Strong t̄t production conserves parity so there is no net polarisation; EW and loop effects could induce some but are estimated to be very small and are neglected. The correlations live in the [[spin-correlation-matrix]].
- Production channel determines the quantum state: at threshold gg→t̄t gives an entangled spin-0 state while q̄q→t̄t gives spin-1 and acts as an irreducible background; at high p_T both channels give an entangled spin-1 state (per [[severi-quantum-tops-entanglement-2022]]).
- The dilepton final state (ℓ⁻ℓ⁺ν ν̄ b b̄) is the cleanest channel for spin work but costs branching ratio and requires solving for two unseen neutrinos.

## Relationships
- **Produced at** [[lhc]]; measured by [[atlas-experiment]] and [[cms-experiment]]
- **Described by** the [[standard-model]]
- **Couples most strongly to** [[higgs-boson]]
- **Carries** [[spin-correlation-matrix]] → [[quantum-entanglement-in-collider-events]], [[chsh-bell-inequality]]

## Open questions
- Have ATLAS/CMS since published the >5σ entanglement observation that [[severi-quantum-tops-entanglement-2022]] projected from Run 2 data? *(gap)*
- Do semi-leptonic final states add usable statistics for high-p_T spin measurements? Raised but unstudied in the source.


## As an ML benchmark

t̄t is the largest single component of [[evenet]]'s pretraining corpus — 422M generated / 70M selected events, plus 62M t̄tW and 56M t̄tZ (per [[evenet-foundation-model-2026]]). So the top quark is not only the collider's qubit; it is also the dominant chunk of what a HEP foundation model learns "an event" to mean *(inference)*.

Dileptonic t̄t then reappears as that paper's precision benchmark, chosen because it is *in*-distribution and data-rich — the opposite test from its out-of-distribution exotic-Higgs task. The physics rationale is unchanged from [[severi-quantum-tops-entanglement-2022]]: the top decays before hadronising, so spin survives into the decay angles, and the charged lepton is a near-optimal spin analyser. What is new is the measured cost of the combinatorics: lepton–quark pairing accuracy runs 24% → 82% depending on model and training statistics, and that accuracy propagates straight into the precision on D. See [[quantum-entanglement-in-collider-events]].

## As the universal background, and the universal calibration sample

A third role, visible in [[atlas-exotic-higgs-4b-6b-2025]]: tt̄ is simultaneously **the dominant background** to almost any multi-b search and **the sample every b-tagger is calibrated in**. DL1r b-jet efficiency from dileptonic tt̄, c mis-tag from hadronic W in single-lepton tt̄, [[dexter|DeXTer]] efficiency from tt̄ and Z+g(→bb̄), soft-vertex efficiency from tt̄. See [[heavy-flavour-tagging]].

That dual role is also the source's hardest modelling problem: tt̄ with *additional heavy flavour* is known to be mismodelled at high b-jet multiplicity, needs a data-driven reweighting, and its normalisation parameters carry 65–80% uncertainties — one of the two dominant systematics in the result.


## The timescale hierarchy, in numbers

[[afik-munoz-de-nova-tops-entanglement-2021]] gives the three-scale ordering that the rest of this page asserts qualitatively:

| Process | Timescale |
|---|---|
| Top decay | ~10⁻²⁵ s |
| Hadronisation | ~10⁻²³ s |
| Spin decorrelation | ~10⁻²¹ s |

Two orders of magnitude at each step, from a top width Γ_t ~ 1 GeV. That margin is the entire reason a hadron collider can be a two-qubit laboratory, and it is why the programme is specific to the top rather than extensible to any other quark.

That source also fixes the production picture more sharply than the threshold/high-p_T split above: gg → t̄t at exactly threshold gives the **spin singlet**, maximally entangled *and rotationally invariant*, which is what lets it survive the average over top directions; q̄q → t̄t at threshold gives the separable mixture ½(|↑↑⟩⟨↑↑| + |↓↓⟩⟨↓↓|) along the beam. At very high energy and central angles both channels converge on the maximally entangled triplet. See [[quantum-entanglement-in-collider-events]].

## Related
[[severi-quantum-tops-entanglement-2022]] · [[spin-correlation-matrix]] · [[quantum-entanglement-in-collider-events]] · [[higgs-boson]] · [[lhc]] · [[heavy-flavour-tagging]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[evenet-foundation-model-2026]] · [[evenet]] · [[afik-munoz-de-nova-tops-entanglement-2021]] · [[quantum-tomography]]
