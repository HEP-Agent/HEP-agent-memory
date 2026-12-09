---
title: Particle-cloud event representation
type: concept
tags: [ml, representation, transformer, point-cloud, hep]
created: 2026-08-24
updated: 2026-08-30
sources: [evenet-foundation-model-2026, atlas-exotic-higgs-4b-6b-2025]
confidence: medium
---

# Particle-cloud event representation

**Definition:** Representing a collision event as an unordered, variable-length **set** of reconstructed objects with per-object features — rather than as a fixed-length tabular feature vector or an image — so that permutation symmetry and variable multiplicity are built into the architecture instead of engineered around.

## Why it matters
A collision event has no canonical ordering and no fixed size: this event has 4 jets and one muon, the next has 9 jets. The two traditional workarounds both lose information:

- **Tabular flattening** — hand-engineer invariant masses, ΔR's, transverse masses, and feed a BDT. This is what XGBoost and TabPFN consume in [[evenet-foundation-model-2026]]'s baseline (a ~30-variable set built from composite candidates under two competing hadronic-W hypotheses). Every feature encodes a physicist's guess about what matters.
- **Fixed slots** — pad to N objects and accept that ordering by p_T is arbitrary.

A point cloud plus attention handles both natively: permutation-equivariant by construction, arbitrary multiplicity, and no hand-built features. It is also what makes a *shared* backbone possible at all — different final states become different point clouds, not different input schemas (per [[evenet-foundation-model-2026]]).

## How it works
[[evenet]]'s encoder is a **point-edge transformer (PET)**: global self-attention for long-range dependencies, augmented with k-nearest-neighbour edge networks for local geometric structure, since particle interactions are local in (η, φ) space.

- **Points** = jets, electrons, muons, each carrying kinematics, flavour tagging, lepton ID, charge.
- **Conditioning** = global observables and the diffusion time step.
- **10% feature dropout** during pretraining, so downstream tasks may supply a different feature subset without breaking the model.
- Task heads read the same encoded cloud: classification pools it into an event token; assignment produces an n × d_r matrix per resonance; segmentation runs DETR-style learnable queries with Hungarian matching to emit per-object masks.

The three discriminative heads are three different questions about the same set — *what is this event*, *which object goes with which resonance*, *how do objects group* — which is precisely the argument for a shared representation.

## Where it shows up
- [[evenet]] — PET backbone over reconstructed objects
- [[spanet]] — permutation-symmetric attention for the assignment problem specifically
- [[atlas-exotic-higgs-4b-6b-2025]] — **the same inductive bias, arrived at independently inside a collaboration search.** Its "quadruplet selection NN" uses per-object-type encoders (B-jets, b-jets, soft vertices) feeding two nested **deep sets**: one enforcing invariance under b ↔ b̄, one under (bb̄) ↔ (bb̄). Set-based, permutation-invariant, symmetry-aware, over a heterogeneous collection of reconstructed objects — with no reference to the point-cloud or foundation-model literature in either direction
- [[dexter]] — the same trick one level down: a deep set over the *tracks and vertices inside a single jet*
- The lineage runs through jet-level point-cloud taggers (ParticleNet and successors) cited by [[evenet-foundation-model-2026]] *(not read directly — gap)*

## Debates / open problems
- **Scale, not architecture, is what separates the two camps.** The convergence above suggests the set-with-symmetries representation is not a foundation-model idea that HEP might adopt — it is already how experiments build reconstruction and assignment networks. What [[foundation-models-in-hep|foundation models]] add is *sharing one such representation across analyses*, and that is the contested part, not the architecture *(inference)*.
- Points are **reconstructed** objects, so the representation inherits the reconstruction's decisions (jet clustering radius, b-tagging working point). It is not a raw-detector representation.
- Nothing enforces conservation laws across the set; generated clouds can violate two-body kinematics badly enough to need explicit post-hoc calibration (see [[evenet-foundation-model-2026]]'s Υ study, where a from-scratch model needed 75% momentum corrections).
- Tabular baselines are not trivially beaten: TabPFN, a *tabular* foundation model, came within ~10% of EveNet on the mass grid.

## Related
[[foundation-models-in-hep]] · [[hybrid-pretraining-with-simulation-labels]] · [[spanet]] · [[dexter]] · [[heavy-flavour-tagging]] · [[significance-improvement-characteristic]]
