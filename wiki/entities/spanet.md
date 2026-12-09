---
title: SPANet
type: entity
kind: model
tags: [ml, hep, transformer, assignment, baseline]
created: 2026-08-24
updated: 2026-08-30
sources: [evenet-foundation-model-2026, atlas-exotic-higgs-4b-6b-2025]
confidence: medium
---

# SPANet

**What it is:** The symmetry-preserving attention network for reconstructing unstable heavy particles — the standard task-specific baseline for assigning reconstructed objects to their parent resonances, and the model [[evenet]] is benchmarked against.

## Summary
SPANet solves the combinatorial half of event reconstruction: given N jets, which ones came from which decaying resonance. Its contribution is **Symmetry Tensor Attention**, which respects the permutation symmetries among identical decay products rather than learning them from data. [[evenet]] does not discard it — it *absorbs* it, using the same Symmetry Tensor Attention framework inside its assignment head, then beats it by pretraining the backbone underneath (per [[evenet-foundation-model-2026]]).

## Key facts
- Reference: Fenton, Shmakov, Okawa, Li, Hsiao, Hsu, Whiteson, Baldi, *Commun. Phys.* **7**, 139 (2024) (per [[evenet-foundation-model-2026]]).
- Benchmarked at matched ~20M-parameter capacity against EveNet on H_SM → aa → 4b.
- Loses decisively when pretraining is available: **SIC 1.4 vs 4.1**; jet-pairing efficiency starts at **26% vs 58%** for EveNet–Full in the low-data regime.
- Its auxiliary-head behaviour is the interesting part: adding assignment supervision *helps* SPANet and EveNet–Scratch, but gives EveNet–Full nothing — pretraining already supplies what the auxiliary task was teaching.
- Shares an author (Shih-Chieh Hsu) with [[evenet-foundation-model-2026]]; this is a successor, not a rival lab's model. *(inference)*

## The problem it names is older and wider than the model

[[atlas-exotic-higgs-4b-6b-2025]] builds a "quadruplet selection NN" for the same task — pick which reconstructed objects came from which resonance — with the same core idea, **built-in permutation symmetry**, expressed as two nested deep sets (invariance under b ↔ b̄ and under (bb̄) ↔ (bb̄)) rather than as Symmetry Tensor Attention. It does not cite SPANet, and SPANet's successors do not cite it.

Two differences worth recording, both favouring the collaboration version on robustness grounds *(inference)*:
- ATLAS's network is **parameterised on the resonance mass hypothesis**, because the reconstruction regime changes with boost. SPANet and [[evenet]]'s assignment head are not.
- Its output is used not only to assign objects but to **define the signal and control regions** — inverting the score builds the CRs. The network is therefore part of the statistical model's region definition, not merely a preprocessing step.

## Relationships
- **Superseded by / absorbed into** [[evenet]].
- **Convergent with** the quadruplet selection NN of [[atlas-exotic-higgs-4b-6b-2025]] — same problem, independent solution, no cross-citation.
- **Solves** the assignment task; see [[particle-cloud-event-representation]].
- **Represents** the "one bespoke model per task" paradigm that [[foundation-models-in-hep]] argues against.

## Open questions
- Not read directly — everything here is via [[evenet-foundation-model-2026]], which has an interest in the comparison. *(gap: read the SPANet paper.)*
- Does the assignment literature and the collaboration reconstruction literature genuinely not read each other, or is the missing citation an artefact of two sources? *(gap)*

## Related
[[evenet]] · [[particle-cloud-event-representation]] · [[foundation-models-in-hep]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[heavy-flavour-tagging]]
