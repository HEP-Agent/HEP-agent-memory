---
title: Systematic uncertainty dominance
type: concept
tags: [hep, statistics, methods, frontier]
created: 2026-08-19
updated: 2026-11-29
sources: [atlas-higgs-run2-combination-2022, severi-quantum-tops-entanglement-2022, evenet-foundation-model-2026, atlas-exotic-higgs-4b-6b-2025, atlas-same-sign-ww-jj-2024, cms-charged-higgs-vbf-vv-2021, atlas-resonant-wz-lvll-2023]
confidence: medium
---

# Systematic uncertainty dominance

**Definition:** The regime in which a measurement's error is set by systematic effects rather than event count — so collecting more data stops helping.

## The claim
[[atlas-higgs-run2-combination-2022]] has crossed this line for its best-measured parameters. Global [[signal-strength]]: ~5% expected systematic against 3% statistical. Same for the ggF and VBF cross-sections, and for the WW and ττ branching fractions. Statistical uncertainty still dominates only κ_μ, κ_Zγ, κ_c and B_u — the rare and the barely-seen.

## Breakdown for the global μ
| Component | Size |
|---|---|
| signal theory | 4% |
| experimental | 3% |
| statistical | 3% |
| background theory | 1.7% |
| — of which luminosity | 1.7% |
| — electron / jet / b-jet reco, data-driven backgrounds, MC statistics | ~1% each |

## The scale of the bookkeeping
**>2,600 systematic uncertainty sources** in one likelihood. Correlation decisions are not mechanical: luminosity, reconstruction efficiency, and energy calibration uncertainties are shared coherently across analyses via common nuisance parameters, while background-modelling and MC-statistics uncertainties are treated as uncorrelated. Only *a few* components are correlated between full-Run-2 and 2015–16 analyses — different assessments, reconstruction algorithms, and software releases make the rest incomparable.

## The scope limit: this is not universal
The wiki's second physics source is the counterexample, and it matters. [[severi-quantum-tops-entanglement-2022]] quotes **statistical uncertainties only** and says so explicitly — systematics "whose evaluation goes beyond the scope of this study." Its 5σ entanglement claim is hedged as "barring unexpected effects from systematic uncertainties," and its ~2σ HL-LHC Bell projection would likely not survive them.

Two regimes, then, and the distinction is about maturity rather than about physics:

| | Mature collaboration combination | Outside phenomenology projection |
|---|---|---|
| Example | [[atlas-higgs-run2-combination-2022]] | [[severi-quantum-tops-entanglement-2022]] |
| Limited by | >2,600 systematic sources | event count, reconstruction efficiency (12%), [[unfolding]] |
| Systematics | fully propagated | **out of scope** |
| More luminosity helps? | no | partly — but 3 ab⁻¹ still only reaches ~2σ for CHSH |

So "systematics dominate HEP precision" holds for well-trodden measurements with a decade of calibration behind them, not for the frontier where the measurement has not been attempted. The frontier's bottleneck is often a *methods* bottleneck of a different kind — see [[unfolding]] and [[fast-detector-simulation]].

## Correction to the maturity framing: both regimes fit inside one analysis

The maturity axis above is real but insufficient. [[atlas-exotic-higgs-4b-6b-2025]] contains **both regimes at once**, in a single table, from one collaboration on one dataset with one signal model — so the difference cannot be maturity.

Upper limit on σ(ZH)/σ_SM × B(H→2a→4b), stat-only vs observed (Table 10):

| | m_a = 12 GeV, 0ℓ | m_a = 12 GeV, 2ℓ | m_a = 25 GeV, 0ℓ | m_a = 25 GeV, 2ℓ |
|---|---|---|---|---|
| Stat-only | 0.060 | 0.029 | 0.35 | 0.19 |
| Observed | 0.12 | 0.039 | 0.89 | 0.21 |
| **Ratio** | **×2.0** | ×1.34 | **×2.5** | ×1.11 |

The 0ℓ channel is systematics-limited by a factor 2–2.5; the 2ℓ channel is within 11–34% of its statistical limit. The dominant groups are **background modelling** (Z+jets and tt̄ with additional heavy flavour) and **[[dexter|DeXTer]] B-jet identification efficiency** — see [[heavy-flavour-tagging]].

The better axis is therefore *what the sensitivity rests on*, not how old the measurement is:

| Sensitivity rests on | Systematics status | Example |
|---|---|---|
| Rate of a well-calibrated, abundant final state | dominant — calibration and theory | [[atlas-higgs-run2-combination-2022]] |
| A tagger operating outside its calibrated comfort zone (soft, merged, low-mass) | dominant — the tagger's own efficiency uncertainty | [[atlas-exotic-higgs-4b-6b-2025]], 0ℓ |
| A rare final state with few events | statistical | [[atlas-exotic-higgs-4b-6b-2025]], 2ℓ; [[severi-quantum-tops-entanglement-2022]] |
| A learned function's stability under nuisance shifts | a *robustness* property, not a quoted error | [[evenet-foundation-model-2026]] |
| That stability, read off the plots | Full 68% band ±5–7×10⁻⁴ on ΔD vs scratch ~4–5× wider | Figs. 6–7 of [[evenet-foundation-model-2026]], read 2026-09-15 |

The consequence for this wiki's automation thesis is sharp. In the 0ℓ regime, **a better classifier buys nothing** — the limit is set by how well DeXTer's efficiency can be *measured in data*, not by how well anything discriminates. Any claim that a [[foundation-models-in-hep|foundation model]] would improve a real search has to survive that observation. *(inference — the source does not draw this conclusion.)*

Two caveats against over-reading the table *(inference)*: the 0ℓ and 2ℓ channels differ in trigger, background composition, and in that 0ℓ uses no BDT at all, so this is not a controlled comparison; and limits are not measurements, so these ratios are not directly comparable to the uncertainty decomposition above.

## Why this page exists in a wiki about agents
This is the strongest argument in the source for automation mattering to physics results *(inference)*: the precision frontier is now a **bookkeeping-and-modelling** frontier, not a data-collection one. Correlation schemes, theory-uncertainty decompositions, and consistency across a decade of software releases are exactly the kind of large, tedious, error-prone consistency work that [[ml-in-hep-analysis]] considers. The counterargument is equally real — these judgements are physics judgements, and getting one wrong biases a headline number.

## Open questions
- What fraction of HL-LHC's projected gain survives if systematics don't shrink? The source says systematics are "expected to be reduced considerably" but the wiki has no source on *how*. *(gap)*


## A third regime: systematics as model robustness

[[evenet-foundation-model-2026]] adds a regime this page did not previously distinguish. Where [[atlas-higgs-run2-combination-2022]] treats systematics as **nuisance parameters in a likelihood** ([[profile-likelihood-ratio]]) and [[severi-quantum-tops-entanglement-2022]] declares them **out of scope**, EveNet treats them as a **stability property of a learned function**: train once on nominal simulation, then evaluate on systematically varied data *without retraining*, and measure how much the output moves.

| Benchmark | Variation | Pretrained | From scratch |
|---|---|---|---|
| Exotic Higgs → 4b | jet energy scale, 1% Gaussian prior, 100 pseudo-experiments | ΔSIC width 0.21 (68%) / 0.34 (95%) | 0.71 / 1.42 |
| Exotic Higgs → 4b | JES → jet-pairing efficiency | 0.48 (95%) | 0.62 |
| t̄t quantum correlations | JES + soft-MET log-normal noise | shift < 5×10⁻⁴ (68%), < 1×10⁻³ (90%) | **~5× larger** |

**The robustness is not uniform across tasks, and the figures show this more clearly than the
text does.** Reading Fig. 6 of [[evenet-foundation-model-2026]] directly (2026-09-15): for the
*classification* metric the separation is stark — Full's 68% band ≈ [−0.06, +0.10] against
Scratch's ≈ [−0.40, +0.30]. For *jet-pairing efficiency* in the same figure the two 68% bands are
comparable in width (Full ≈ [−0.17, +0.15], Scratch ≈ [−0.10, +0.14]); Full's advantage there is
confined to the 95% band and to the absence of Scratch's long positive tail out to +0.6. The
paper's prose says only that "a similar trend is observed" for pairing — the figure is more
equivocal than that phrasing suggests. So *which quantity* you stabilise matters: pretraining
buys a lot for a classifier's response to JES and much less for a combinatorial assignment.
*(read — off a plot, so approximate)*

**This is not the same thing as a smaller systematic uncertainty** *(inference)*. A 5× reduction in the spread of a classifier's response to JES shifts says the learned function is flatter along that nuisance direction; it does not by itself enter a likelihood or shrink a quoted error bar. The source is explicit that EveNet "does not yet constitute a fully uncertainty-aware framework" and that explicit modelling and propagation of detector and theory uncertainties "remain essential for achieving the rigorous statistical interpretations required."

Still, the direction matters for this page's central claim. If precision is limited by systematics rather than data, then *methods that reduce a measurement's sensitivity to nuisance directions* are a route past the wall that more luminosity cannot buy — and pretraining is now a demonstrated instance of one. See [[foundation-models-in-hep]].

## A fourth regime: a mature measurement that is still statistics-limited (2024)

[[atlas-same-sign-ww-jj-2024]] is a full-Run-2 ATLAS measurement with a complete systematic model, and it is **statistics-dominated**: data stat 7.4% vs experimental ⊕ modelling 6.4% on σ_EW (Table 4, 9.8% total). The largest systematic terms are data-driven backgrounds, not calibration:

| Term | Impact |
|---|---|
| Non-prompt leptons (fake factors) | 3.4% |
| QCD W±W±jj shower/scale/PDF | 2.6% |
| JES/JER, luminosity, EW QCD-corrections | 1.9% each |
| MC statistics ("model statistical") | 1.8% |
| WZ m_jj reweighting | 1.5% |

This fits the "what the sensitivity rests on" row for rare final states, but it is also a *mature* analysis (second full iteration). So it confirms the correction above: maturity is not the axis. Its next bottleneck is a **data-driven background method** (fake factors), a fourth kind after calibration, taggers and robustness *(inference)*.

## The regime depends on the hypothesis, not only the analysis (2021)

[[cms-charged-higgs-vbf-vv-2021]] (Table 2) gives the uncertainty on μ from one fit under two Asimov hypotheses:

| Hypothesis | Stat | Syst | Largest syst term |
|---|---|---|---|
| Background only (μ = 0) | 0.021 | 0.016 | W±W±/WZ rate 0.014 |
| GM signal, s_H = 1, m = 500 GeV (μ = 1) | 0.044 | **0.078** | **signal-rate theory 0.064**, lepton measurement 0.033 |

The same analysis is **statistics-limited for exclusion and systematics-limited for measuring a discovered signal**, and the systematic that takes over is the signal's own cross-section prediction. Background-side systematics partly cancel between signal and control regions; signal-side ones do not. So "is this analysis systematics-dominated?" is ill-posed without naming the hypothesis (inference).

## A search at its expected limit is statistics-limited, and the jets lead the systematics (2023)

[[atlas-resonant-wz-lvll-2023]] (Table 4) gives Δμ/μ with the injected signal set to the expected limit:

| | Drell–Yan, W′ 1100 GeV | VBF, H5± 375 GeV |
|---|---|---|
| Data statistics | 54% | 55% |
| Total systematic | 16% | 22% |
| Largest terms | MC stat 10%, WZ shower 6%, e-ID 6% | **jets 16%**, WZ-QCD+ZZ norm 11%, WZ scale/PDF 8%, lumi 8%, pile-up 8% |

This is the "background-only" row of the CMS table above made explicit for a search: at exclusion-level signal sizes, statistics dominate by about 2.5–3.5×. The leading systematic depends on the signal region's topology (jets in VBF, MC statistics in Drell–Yan) *(inference)*.

## Related
[[profile-likelihood-ratio]] · [[ml-in-hep-analysis]] · [[lhc]] · [[simplified-template-cross-sections]] · [[unfolding]] · [[fast-detector-simulation]] · [[severi-quantum-tops-entanglement-2022]] · [[evenet-foundation-model-2026]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[foundation-models-in-hep]] · [[heavy-flavour-tagging]] · [[cls-limit-setting]] · [[significance-improvement-characteristic]] · [[atlas-same-sign-ww-jj-2024]] · [[cms-charged-higgs-vbf-vv-2021]] · [[atlas-resonant-wz-lvll-2023]]
