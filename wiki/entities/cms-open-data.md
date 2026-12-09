---
title: CMS Open Data
type: entity
kind: infrastructure
tags: [open-data, reproducibility, cms, benchmarks]
created: 2026-08-24
updated: 2026-08-24
sources: [evenet-foundation-model-2026]
confidence: high
---

# CMS Open Data

**What it is:** [[cms-experiment]]'s public release of real collision data and full-simulation Monte Carlo samples, each dataset individually DOI'd — the only route by which someone outside a collaboration can run an analysis on genuine LHC collision events.

## Summary
CMS Open Data is the artefact that makes outsider HEP analysis *verifiable* rather than merely plausible. Where [[fast-detector-simulation]] lets an outsider approximate a detector, Open Data lets them touch the real thing. [[evenet-foundation-model-2026]] uses it in both modes: full-simulation NMSSM signal samples for the resonance-grid benchmark, and the **2016 DoubleMu real collision dataset** for the Υ rediscovery — the only result in that paper computed on actual data rather than simulation.

## Key facts
- Datasets carry per-sample DOIs under `10.7483/OPENDATA.CMS.*`; [[evenet-foundation-model-2026]] lists **121 signal mass points** individually in its Appendix A (per that source).
- Used for the X → Y H_SM → bb̄WW* grid study at √s = 13 TeV, 2015–2016 data-taking, resolved regime M_X < 1 TeV.
- Used for anomaly detection: 2016 DoubleMu, dimuon mass 5–16 GeV, **19,500 events total** across OS/SS and sideband/signal regions.
- Full CMS detector simulation, so it carries real pile-up and detector-induced shifts — a genuine domain shift away from Delphes-pretrained models (per [[evenet-foundation-model-2026]]).
- Sample names encode the generator chain (`powheg-pythia8`, `madgraphMLM-pythia8`, `amcatnlo-pythia8`) — see [[monte-carlo-generator-stack]].

## Relationships
- **Released by** [[cms-experiment]] / [[cern]].
- **Complements** [[hepdata]]: HEPData publishes *results*, Open Data publishes *events*. An agent that can only read HEPData can check a number; one with Open Data can redo the analysis. *(inference)*
- **Enables** [[weakly-supervised-anomaly-detection]] studies on real data by non-members.

## Timeline
| Date | Event | Source |
|---|---|---|
| 2015–2016 | data-taking period of the releases used | [[evenet-foundation-model-2026]] |
| 2026-01 | first comprehensive evaluation of a HEP foundation model on it | [[evenet-foundation-model-2026]] |

## Open questions
- What is the release latency and coverage policy? Not stated in any source here. *(gap)*
- Does [[atlas-experiment]] have an equivalent, and at what completeness? *(gap)*
