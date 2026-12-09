---
title: NERSC / Perlmutter
type: entity
kind: infrastructure
tags: [hpc, compute, training, doe]
created: 2026-08-24
updated: 2026-08-24
sources: [evenet-foundation-model-2026]
confidence: high
---

# NERSC / Perlmutter

**What it is:** The National Energy Research Scientific Computing Centre's flagship GPU supercomputer (LBNL, US DOE Office of Science) — the machine [[evenet]] was pretrained on.

## Summary
Perlmutter is where the compute cost of a HEP foundation model becomes concrete. [[evenet-foundation-model-2026]] used **512 NVIDIA A100 GPUs and 16,384 CPU cores** to pretrain on 500M events. That figure is the real argument for the foundation-model paradigm: the pretraining is a leadership-class-facility job done once, after which downstream analyses fine-tune on **1–16 GPUs** (per [[evenet-foundation-model-2026]], Table II). The paradigm shift is as much about *who pays the compute bill* as about accuracy.

## Key facts
- EveNet pretraining: 512 A100 + 16,384 CPU cores, PyTorch 2.6 + Lightning + **Ray** for multi-node orchestration (per [[evenet-foundation-model-2026]]).
- Learning rate scaled as √N_GPU = √512; weight decay scaled inversely as 10⁻³/√512.
- Downstream fine-tuning GPU counts: Task 1 individual = 1, parameterised = 2, Task 2 = 4, Task 3 = 16, Task 4 = 4.
- Supported under DOE contract DE-AC02-05CH11231; the work used NERSC award DDR-ERCAP0034643.

## Relationships
- **Hosted by** Lawrence Berkeley National Laboratory / US DOE (not [[cern]] — the compute for this model is American, the physics is European).
- **Trained** [[evenet]].
- **Contrast with** [[fast-detector-simulation]]: Delphes exists so phenomenology runs on a laptop; a foundation model moves that cost back onto an HPC centre, once. *(inference)*

## Open questions
- What was the wall-clock time and total node-hours? Not reported. *(gap — this matters for judging whether the paradigm is reproducible outside DOE facilities.)*
