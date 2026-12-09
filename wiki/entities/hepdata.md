---
title: HEPData
type: entity
kind: infrastructure
tags: [hep, data, reproducibility, automation]
created: 2026-08-19
updated: 2026-11-29
sources: [atlas-higgs-run2-combination-2022, evenet-foundation-model-2026, atlas-exotic-higgs-4b-6b-2025, evenet-tt2l-qc-study-code-2026, atlas-same-sign-ww-jj-2024, cms-charged-higgs-vbf-vv-2021, atlas-charged-higgs-vbf-combination-2024, atlas-resonant-wz-lvll-2023]
confidence: medium
---

# HEPData

**What it is:** The open repository where HEP collaborations deposit the numerical results behind published figures and tables, each with its own DOI.

## Why it matters here
It is the **machine-readable end of the physics literature** — the layer an agent can actually consume without parsing a PDF. [[atlas-higgs-run2-combination-2022]] deposits its results at doi:10.17182/hepdata.130266.

## The gap
The same paper's *code availability* statement splits three ways:
- data-reduction software → Zenodo record 4772550 (open)
- statistical machinery → [[root-roofit]], Zenodo record 3895852 (open)
- **configuration and post-processing code → "available upon request"** (closed)

So the published results are re-usable, but the path from data to results is not fully re-executable. Any agentic reproduction workflow hits this wall *(inference)*.


## Not the only openness axis

[[evenet-foundation-model-2026]] shows a different and more complete disclosure pattern than the one this page was built from: pretrained **model weights** and **training datasets** on HuggingFace, **source code** on GitHub, and **121 per-sample DOIs** for its [[cms-open-data]] inputs — with only the pretraining configurations held back "upon request."

Worth separating three distinct artefacts, because an automated reproduction needs different ones:

| Artefact | Where it lives | What it enables |
|---|---|---|
| Published numbers behind figures | HEPData | checking a result |
| Events (real and simulated) | [[cms-open-data]] | redoing an analysis |
| Model weights + training code | HuggingFace / GitHub | reusing a method |

The wall this page identified — configuration and post-processing "available upon request" — is a norm, not a technical limit; the 2026 methods community clears it routinely while the collaboration papers do not *(inference)*.

## A third data point, and it is a blank

[[atlas-exotic-higgs-4b-6b-2025]] mentions **no HEPData record, no Zenodo deposit, and no code repository** anywhere in its 49 pages of text and bibliography. This is absence of evidence rather than evidence of absence — ATLAS often posts HEPData records separately from the paper, and the wiki's extraction dropped figures — but it should be verified before this analysis is described as reproducible. *(gap)*

The disclosure ladder across the wiki's four sources:

| Source | Numbers | Events | Code / weights |
|---|---|---|---|
| [[evenet-foundation-model-2026]] | in paper | HuggingFace + 121 DOIs | GitHub + HuggingFace |
| [[atlas-higgs-run2-combination-2022]] | HEPData | no | "upon request" |
| [[atlas-exotic-higgs-4b-6b-2025]] | not stated *(gap)* | no | not stated |
| [[severi-quantum-tops-entanglement-2022]] | no | no | no |


## A fifth rung, and it breaks the ordering

[[evenet-tt2l-qc-study-code-2026]] releases analysis code, a task-specific dataset (HuggingFace, split train/val/test) and a **pinned container** (`avencast1994/evenet:1.5`) — strictly more re-executable than anything else in the table above. And it still fails an end-to-end reproduction, because the unfolding step needs RooUnfold from CERN GitLab over SSH plus a from-source ROOT build (see [[root-roofit]]).

| Source | Numbers | Events | Code / weights | Environment | Runs end-to-end for an outsider? |
|---|---|---|---|---|---|
| [[evenet-tt2l-qc-study-code-2026]] | in paper | HuggingFace | GitHub | **Docker, pinned** | **no** — CERN-gated statistics dep |
| [[evenet-foundation-model-2026]] | in paper | HuggingFace + 121 DOIs | GitHub + HuggingFace | not pinned | untested |
| [[atlas-higgs-run2-combination-2022]] | HEPData | no | "upon request" | no | no |
| [[atlas-exotic-higgs-4b-6b-2025]] | not stated *(gap)* | no | not stated | no | no |
| [[severi-quantum-tops-entanglement-2022]] | no | no | no | no | no |

The lesson for anyone treating "openness" as one number: **it is at least two independent axes** — the model/data axis, which the methods community has largely solved, and the statistics/environment axis, which it has not. A reproduction agent needs both, and the second one fails silently at install time rather than at result time. *(inference)*

## A sixth rung: numbers *and* a reinterpretation routine (2024)

[[atlas-same-sign-ww-jj-2024]] deposits HEPData record **141650** (INSPIRE 2729396), which is the richest record in the wiki so far:
- 30 tables: unfolded EW and inclusive differential cross sections for 5 observables, each with 5–6 generator predictions attached
- full bin-to-bin correlation matrices
- EFT limit scans vs clipping scale, including the *inner* excluded-zero limits and the unitarity bounds
- H±± limits vs mass
- a **Rivet routine**, i.e. executable particle-level selection, not only numbers

What it does not have: analysis code, a serialised likelihood, 2D EFT contours, or post-fit yields.

**Paper-vs-record check.** Table 8 in the arXiv LaTeX carries an "At 1 TeV" column that is suppressed in the typeset PDF. Its values match HEPData Tables 21–28 at M_cut = 1.0 TeV exactly, so the record holds more than the PDF shows, and a PDF-only reader would miss it. This is a concrete case for the ingest rule to check the e-print and HEPData before digitising a plot.

| Source | Numbers | Events | Code / weights | Environment | Reinterpretation |
|---|---|---|---|---|---|
| [[atlas-same-sign-ww-jj-2024]] | HEPData 141650 (30 tables) | no | no | no | **Rivet routine** |

## A seventh rung, and the first record with traps in it (2021)

[[cms-charged-higgs-vbf-vv-2021]] deposits HEPData **102461** (INSPIRE 1857811): the yield and systematics tables, all 58 fit bins with per-process yields and signal templates, the **58 × 58 covariance matrix** of those bins, acceptance × efficiency, and three limit tables with ±1σ/±2σ bands. The covariance plus templates is enough for a simplified-likelihood reinterpretation without experiment software; no other record in the wiki has that (inference).

Checked against the paper on 2026-09-28, the record has three defects a consumer must catch:
1. **A column name that lies.** "Number of background events" in the per-bin table is the total **minus SM W±W±** in the W±W± SR (verified per bin to < 10⁻³). Read at face value it gives Data/background ≈ 1.7 where the fit gives 1.00.
2. **Figure numbers shifted by two.** Record "Figure 4/5/6-a,b,c" are paper Figs. 6/7/8.
3. **Per-bin sums vs the paper's table.** Nonprompt yields sum to 252.0 / 273.2 in two regions where Table 3 says 262 / 263.

Lesson: a HEPData record is an author-written artefact with its own errors, not a mechanical dump of the paper. **Cross-check one table-level total against the paper before trusting per-bin data** — the same habit as checking the arXiv e-print ([[atlas-same-sign-ww-jj-2024]]).

| Source | Numbers | Events | Code / weights | Environment | Reinterpretation |
|---|---|---|---|---|---|
| [[cms-charged-higgs-vbf-vv-2021]] | HEPData 102461 (8 tables) | no | no | no | **covariance + templates** (simplified likelihood); no Rivet |

## An eighth: a combination's record (2024)

[[atlas-charged-higgs-vbf-combination-2024]] deposits HEPData **153847 v2** (INSPIRE 2807795), 5 tables:
- post-fit m_WZ and inclusive m_T per process, with data, total background uncertainty and signal template
- σ×B limits for both states with ±1σ/±2σ bands
- sin θ_H limits, **combined and per channel from the same fit setup**

No likelihood, no covariance, and not the m_jj-sliced m_T distributions actually fitted. Two practical notes from 2026-09-30:
- **Distributions are in events/GeV.** Yields need × bin width; the WZ SR integrates to 66 observed / 60.6 background.
- **Per-table CSV download returned HTTP 403** for scripted requests. The whole-submission archive (`/download/submission/ins2807795/2/yaml`) worked, and it is a **tar.gz despite the `.zip`-style download**.

Per-channel curves published next to the combination are a ready-made check for any method that approximates a combination from public limits *(inference)*.

## A ninth: the WZ input, with a unit trap and extra tables (2023)

[[atlas-resonant-wz-lvll-2023]] deposits HEPData **129151 v2** (INSPIRE 2107940), 18 tables: post-fit m_WZ per process for three SRs, limits for five interpretations, sin θ_H for two selections, A×ε per lepton channel, and **three cutflows that are not in the paper** (their captions cite "Tables 6–8", which the arXiv text does not have). Notes from 2026-11-29:
- **Units differ from its own combination's record.** Yields are in **events / 50 GeV** for variable-width bins, while 153847 uses events/GeV. A bin 200–230 GeV holding 7 events is stored as 11.67. Multiply by width/50, not width. Checked by integrating: 66 observed, 61.1 background, matching the paper's Table 3. Two records from the same collaboration for the same channel use different conventions, so the y-axis header has to be read every time.
- **Access:** the whole-submission archive (`/download/submission/ins2107940/2/yaml`) worked with curl's default client, and again returned a tar.gz. **Setting a custom User-Agent triggered a Cloudflare "Just a moment…" challenge page** (HTML, HTTP 200). A downloader that does not check the content type will save the HTML as the archive.
- Two selections' limits (ANN and cut-based) on the same data are both deposited, which is what makes the ML-cost comparison on [[ml-in-hep-analysis]] possible.

| Source | Numbers | Events | Code / weights | Environment | Reinterpretation |
|---|---|---|---|---|---|
| [[atlas-resonant-wz-lvll-2023]] | HEPData 129151 (18 tables) | no | **no (ANN not released)** | no | cut-based SR + its limits published *for* reinterpretation; no likelihood |
| [[atlas-charged-higgs-vbf-combination-2024]] | HEPData 153847 (5 tables) | no | no | no | per-channel + combined limits; no likelihood |

## Related
[[root-roofit]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[ml-in-hep-analysis]] · [[atlas-experiment]] · [[cern]] · [[cms-open-data]] · [[evenet-foundation-model-2026]] · [[evenet-tt2l-qc-study-code-2026]] · [[atlas-same-sign-ww-jj-2024]] · [[atlas-resonant-wz-lvll-2023]]
