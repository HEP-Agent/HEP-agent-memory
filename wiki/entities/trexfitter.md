---
title: TRExFitter
type: entity
kind: framework
tags: [statistics, software, fitting, atlas]
created: 2026-08-30
updated: 2026-08-30
sources: [atlas-exotic-higgs-4b-6b-2025]
confidence: medium
---

# TRExFitter

**What it is:** The configuration-driven fitting and limit-setting framework that sits on top of [[root-roofit|RooFit and RooStats]] and does the statistical half of a large fraction of ATLAS analyses.

## Summary

A HEP statistical analysis is a template fit: histograms per region per sample, systematic variations as up/down template pairs, nuisance parameters with constraints, free-floating normalisations, and a [[profile-likelihood-ratio]] on top. TRExFitter turns that from bespoke C++ into a **text configuration file** — regions, samples, systematics, correlations — and emits the fit, the pulls and constraints, the ranking and impact tables, and the [[cls-limit-setting|CLs]] limits.

It is the piece of infrastructure that makes the *bookkeeping* half of a modern analysis tractable, and it is what an analysis with several hundred nuisance parameters is actually driven by.

## Key facts

*(per [[atlas-exotic-higgs-4b-6b-2025]], which names it as "the primary statistical analysis package")*

- Sits above RooFit (model building) and RooStats (test statistics and CLs) — see [[root-roofit]].
- Handles the operations that turn a nominally exact likelihood into a runnable one:
  - **Pruning** — dropping systematics with <1% normalisation impact and negligible shape impact, done separately per region and per sample, "to reduce the time for fitting, make the minimization more stable, and deal with unphysical effects due to statistical fluctuations".
  - **Smoothing** — suppressing statistical noise in systematic variation templates.
  - Per-bin MC statistical uncertainties as dedicated Poisson-constrained parameters (Barlow–Beeston style).
- Supports channel combination with per-systematic correlation choices — [[atlas-exotic-higgs-4b-6b-2025]] combines 0ℓ and 2ℓ with a short list of deliberately de-correlated uncertainties.
- Documentation at `trexfitter-docs.web.cern.ch`; the code itself is ATLAS-internal.

## Why it matters here

Two things, both about the automation thesis in [[synthesis]]:

1. **The fitting stage is already fully declarative.** A large, laborious-sounding part of a HEP analysis is a config file. Any proposal to automate "the analysis" should account for the fact that this end is done — the marginal value of an agent here is low. See [[ml-in-hep-analysis]].
2. **Pruning and smoothing are automated heuristics with physics consequences.** They are compute-driven approximations to the likelihood, tuned by thresholds a human picked. They are exactly the kind of step where a cheap known-answer check would be worth having, and no source in this wiki describes one. *(inference — gap)*

## Relationships

- **Built on** [[root-roofit]] (RooFit + RooStats)
- **Used by** [[atlas-experiment]] analyses including [[atlas-exotic-higgs-4b-6b-2025]]
- **Implements** [[profile-likelihood-ratio]] fits and [[cls-limit-setting]]
- **Contrast with** the analysis-level ML of [[evenet]] — TRExFitter is downstream of every classifier and knows nothing about them beyond their binned output

## Open questions

- Is TRExFitter publicly available outside ATLAS? The cited reference is documentation, not a code release. *(gap)*
- [[atlas-higgs-run2-combination-2022]] describes its combination machinery without naming TRExFitter. Same tooling, or the older bespoke combination framework? *(gap)*

## Related
[[root-roofit]] · [[profile-likelihood-ratio]] · [[cls-limit-setting]] · [[systematic-uncertainty-dominance]]
