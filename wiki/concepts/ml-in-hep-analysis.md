---
title: ML and agents in HEP analysis
type: concept
tags: [bridge, ml, agents, hep, automation]
created: 2026-08-19
updated: 2026-11-29
sources: [afik-munoz-de-nova-tops-entanglement-2021, atlas-higgs-run2-combination-2022, severi-quantum-tops-entanglement-2022, evenet-foundation-model-2026, atlas-exotic-higgs-4b-6b-2025, evenet-tt2l-qc-study-code-2026, atlas-same-sign-ww-jj-2024, atlas-charged-higgs-vbf-combination-2024, atlas-resonant-wz-lvll-2023]
confidence: low
---

# ML and agents in HEP analysis

**Definition:** The bridge page for this wiki's two halves — where machine learning and agentic systems touch the high-energy-physics workflow, what they already do, and where they plausibly could.

> **Status: half-fed.** Three sources in — two physics, and now one genuine methods source ([[evenet-foundation-model-2026]]). The ML side of the bridge is real; the **agent** side is still entirely inference. Nothing in this wiki yet describes an LLM agent, a memory system, or an autonomous workflow in science. Claims marked *(inference)* remain the wiki's extrapolation.

## What the physics literature already delegates to ML

| Stage | Evidence | Source |
|---|---|---|
| Production-process classification within each decay mode | "mostly via dedicated machine-learning approaches" — the only explicit ML statement in the source | [[atlas-higgs-run2-combination-2022]] |
| Real-time event selection | two-level trigger, 40 MHz → ~1 kHz; irreversible discard | [[atlas-experiment]] |
| Reconstruction under pile-up, boosted H→bb̄ tagging | credited with up to **50%** of Run 2's sensitivity gain, beyond luminosity scaling | [[atlas-higgs-run2-combination-2022]] |

That last row is the striking one: **method improvements bought as much as data volume did.** If that ratio holds, the methods half of this wiki is not a side interest — it is where the next factor comes from *(inference)*.

### The saturation question, answered — and the constraint it reveals

The table above was assembled when the wiki's physics sources said almost nothing about ML, which made "is frontier HEP less ML-saturated than the methods literature implies?" a live question. [[atlas-exotic-higgs-4b-6b-2025]] settles the descriptive half: a single 2025 search runs **at least five trained models** before it reaches its own classifier —

| Model | Job |
|---|---|
| [[dexter|DeXTer]] deep-sets NN | tag merged double-b jets |
| DeXTer-style NN regression (Huber loss) | calibrate B-jet mass |
| DL1r deep NN | resolved b-tagging, 4 working points |
| global NN jet calibration | jet energy resolution down to p_T > 15 GeV |
| multivariate JVT | pileup jet rejection |
| quadruplet selection NN (deep sets, mass-parameterised) | assign b-objects to the H→2a cascade |
| XGBoost BDT, per mass point per region | signal/background |

So the field is not ML-shy. **The constraint is not appetite — it is calibratability.** Every one of those models is a *component* whose efficiency is measured in data on a known process (tt̄, Z+g→bb̄, Z→μμ, W→qq), corrected by scale factors, and represented in the final likelihood by nuisance parameters — 45 variations for DL1r b-jets, 12 eigenvectors for DeXTer. See [[heavy-flavour-tagging]].

That is the rule an end-to-end model has to satisfy to enter a published result, and it is the sharpest open challenge to [[foundation-models-in-hep]] the wiki holds *(inference — no source frames it this way)*. A b-tagger can be calibrated in tt̄. What is the known-answer process against which one calibrates a backbone that ingests a whole event and emits a significance? [[evenet-foundation-model-2026]] does not say; its own systematics work measures *stability*, not calibrated efficiency, and it disclaims being uncertainty-aware.

## What the methods literature is actually building (2026)

[[evenet-foundation-model-2026]] is the first source here written *from* the ML side, and it reframes the question. The proposal is not "add a classifier to an analysis" but **replace the per-analysis model-building layer entirely** with one pretrained backbone ([[foundation-models-in-hep]]), fine-tuned per task.

| What it collapses | Previously | With [[evenet]] |
|---|---|---|
| signal/background discrimination | bespoke BDT or NN per analysis | one head, fine-tuned |
| object→resonance assignment | [[spanet]], trained per topology | one head, and pretraining makes it near-free |
| neutrino / invisible reconstruction | analytic weighted solvers | supervised diffusion head |
| background modelling for searches | conditional normalising flow per search | generative head, ensembled |
| mass-scan model training | one model per hypothesis (×121) | one backbone + adapters, 8M trainable params |

The efficiency numbers are the argument: **~3× fewer optimiser steps**, **5% of the training data beating baselines at 100%**, and fine-tuning that runs on 1–16 GPUs after a one-time 512-GPU pretraining at [[nersc-perlmutter]]. If a HEP analysis's ML layer becomes a fine-tune rather than a research project, the human bottleneck moves upstream — to analysis *design*, which is exactly the layer an agent would have to operate at *(inference)*.

Two findings from that source are worth carrying into any agentic design:

1. **Constraint-violation as a diagnostic.** Forcing generated events onto exact two-body kinematics and measuring the required correction cleanly separated a model that learned physics (11–16%) from one that memorised data (75%) — and the latter's headline significance collapsed from apparently-fine to 1.45σ once the constraint was enforced. A cheap, *known-answer* check that catches a plausible-looking wrong result is precisely what [[monte-carlo-generator-stack]] notes is missing from these pipelines. See [[weakly-supervised-anomaly-detection]].
2. **Negative results are reported.** Parameterised training — the field's standard trick for mass scans — lost to per-point fine-tuning, and the paper says so. An agent optimising this pipeline would have had to discover the same thing empirically.

## Where the workload is, per the first source

- >2,600 systematic uncertainty sources in one likelihood, each needing a correlation decision across ~20 analyses — see [[systematic-uncertainty-dominance]]
- theory-uncertainty decomposition at [[simplified-template-cross-sections]] granularity (18 sources for ggF QCD scale alone)
- reconciling analyses across differing reconstruction algorithms and software releases
- driving [[root-roofit]] workspaces, scans, and Asimov datasets — see [[profile-likelihood-ratio]]

## The negative datapoint: where ML is absent (and its 2026 counterpoint)
[[severi-quantum-tops-entanglement-2022]] contains **no classifier, no network, no BDT** — b-tagging inside Delphes aside. That is notable rather than incidental. The analysis is a hard inference problem (extract a 3×3 matrix through a 12%-efficiency reconstruction with two unobserved neutrinos) solved entirely with hand-built machinery: an explicit likelihood-weighted neutrino solver, fixed analytic axis choices, and iterative Bayesian [[unfolding]]. The paper's own diagnosis is that its sensitivity is destroyed by unfolding, and the obvious ML response — simulation-based inference, or comparing at reconstructed level to skip the inversion — is never raised. Whether that is conservatism, a publication-date artefact (2021), or a real argument that these methods do not apply, the wiki cannot say *(gap)*.

**Partial resolution.** [[evenet-foundation-model-2026]] takes the same physics — dileptonic t̄t, the same observable D, the same neutrino and pairing problems — and applies a foundation model to it, reporting a 70% improvement in precision on D over its stated benchmark. So the answer is largely "publication-date artefact": the methods community was already moving on this. **But it still unfolds.** The unfolding-free alternative that [[severi-quantum-tops-entanglement-2022]]'s own diagnosis points to is not taken by either paper, four years apart. The gap that remains is narrower and sharper than before — see [[unfolding]].

## Three very different automation targets
Holding the physics sources at once sharpens what "automating HEP" could mean, because they sit at different ends:

| | [[atlas-higgs-run2-combination-2022]] | [[severi-quantum-tops-entanglement-2022]] | [[atlas-exotic-higgs-4b-6b-2025]] |
|---|---|---|---|
| The hard part | correlating >2,600 systematics across ~20 analyses | choosing observables and regularisation that survive [[unfolding]] | designing regions, object abstractions and discriminants for a soft, high-multiplicity final state |
| Ground truth | none — it *is* the measurement | parton level, available in simulation | limits published per mass point |
| Iteration cost | collaboration-scale | laptop-scale ([[fast-detector-simulation]]) | collaboration-scale (needs full sim + calibrated taggers) |
| Access | internal software, config "available upon request" | fully public [[monte-carlo-generator-stack]] | no HEPData, no code found in the text *(gap)* |
| Failure mode | biased headline number, hard to detect | plausible-looking number, checkable against published tables | a limit that is quietly weaker than it should be |
| Verdict *(inference)* | highest value, least tractable | **lowest barrier to a real experiment** | richest inventory of *design* decisions; least reproducible |

The second column is where an agent could actually be evaluated today. The knob space is enumerable (three cut selections × two unfolding methods × iterations 3–6 × bins 6–12 × SVD *k* 3–5 × fixed vs per-event axes × two test statistics), the inner loop is cheap, the ground truth is known, and the paper publishes answers at several grid points to score against. Also worth noting: the source's own validation move — reproduce [[cms-experiment]]'s published unfolded uncertainties at matched cuts before trusting your own chain — is exactly the kind of self-check an agent would need to perform unprompted.

The catch is that nothing in that pipeline is *locally* checkable. An over-iterated unfold or a wrong generator tune emits a number, not an error. See [[monte-carlo-generator-stack]].

## What the judgement layer actually consists of

[[synthesis]] argues that if model-building collapses into a fine-tune, the remaining human work is analysis *design*. [[atlas-exotic-higgs-4b-6b-2025]] is the wiki's best inventory of what that layer contains, because a search has more of it than a measurement does. A partial list of decisions that paper made, none of which any model in it could have made:

- Use ZH, not WH, on a background argument; trigger on the Z because the b's are untriggerable.
- Invent the **b-object** abstraction that unifies three taggers' outputs into one countable quantity, so that regions can be defined by n_b + 2n_B + n_v.
- Abandon cascade reconstruction in the 6b channel at ~1% full-reconstruction efficiency, and count instead.
- Parameterise the *assignment* network on m_a but train the *classifier* per mass point.
- Use reduced masses m_a^red, m_H^red because correlated jet energy response makes the residual better-resolved than the mass itself.
- Choose which systematics to de-correlate between the 0ℓ and 2ℓ channels, and justify each.
- Accept that Z+HF cannot be split into separate normalisations because the control regions cannot constrain them.

Each is small, physics-reasoned, locally checkable in simulation, and consequential. That combination is what makes the layer a plausible agentic target rather than a wall *(inference)* — and the sheer count of them (dozens, in one paper) is what makes it worth automating at all.

**A hazard that comes with it.** An agent that searches this decision space against a metric evaluated on data is running an uncontrolled multiple-comparisons procedure. HEP's defence is procedural — blinding, plus a trials factor — and [[atlas-exotic-higgs-4b-6b-2025]] shows the stakes: a 3.28σ local excess is 2.57σ global. Any agentic analysis proposal needs a blinding protocol before it needs anything else. See [[look-elsewhere-effect]].

## Candidate agentic surfaces *(all inference)*

1. **Combination bookkeeping** — proposing and checking nuisance-parameter correlation schemes; flagging inconsistent treatments across input analyses.
2. **Reproduction** — re-deriving a published result from [[hepdata]] plus open code. Blocked in both directions so far: the ATLAS configuration layer is "available upon request", and [[severi-quantum-tops-entanglement-2022]] publishes no code, no HEPData record and no tool versions at all, despite running an entirely public stack. Reproducing the latter from its prose is a well-posed, self-contained benchmark task *(inference)*.
3. **Fine-tuning-recipe search** — with a pretrained backbone available ([[evenet]]), the per-analysis ML decision shrinks to an enumerable grid: which heads, freeze vs adapter vs full fine-tune, backbone LR ratio, dataset fraction, parameterised vs per-point. [[evenet-foundation-model-2026]] runs exactly that grid by hand as its ablation study. Cheap inner loop, published answers to score against — the same properties that make the t̄t pipeline a good benchmark *(inference)*.
4. **Literature synthesis** — precisely what this wiki is; two collaborations publishing companion measurements of the same quantities ([[cms-experiment]]) is a natural cross-check task.
5. **Analysis-preservation QA** — checking that a decade-old analysis still runs and still gives the same numbers.

## The counterargument, stated fairly
Correlation schemes and uncertainty models are physics judgements with a direct path to a wrong headline number, made by people who can be held accountable for them. "Tedious" is not the same as "safe to delegate". Any claim on this page about agents helping should be treated as a hypothesis the wiki is trying to test, not a position it holds.

## What to read next
- Anything on **LLM agents, agent memory, or autonomous experimentation** in scientific workflows *(gap — still zero sources; this is now the only completely unfed half of the domain)*
- **Simulation-based inference / unfolding-free measurement** — pointed at by [[severi-quantum-tops-entanglement-2022]]'s diagnosis and still not taken by [[evenet-foundation-model-2026]] *(gap, twice sharpened)*
- **OmniLearned** — the object-level framework [[evenet-foundation-model-2026]] names as its integration target and never describes *(gap)*
- **Differentiable simulation / end-to-end differentiable analysis pipelines** — named by that source as the route to "gradient-based optimisation from experimental observables directly to fundamental theory parameters" *(gap)*
- The [[spanet]] paper directly, rather than through a successor's benchmark table *(gap)*
- The ATLAS or CMS experimental t̄t entanglement measurement, if it exists — would show what real systematics do to a projection *(gap)*
- The CMS companion Higgs paper — see [[cms-experiment]]
- A source on ML triggers / real-time inference *(gap)*
- A source on ATLAS analysis preservation and RECAST-style workflows *(gap)*
- **How a learned component is calibrated for use in a published result** — the DeXTer or DL1r calibration papers themselves. This is now the load-bearing unread topic: it is the rule that decides whether a foundation model can enter a real search at all *(gap)*

## Evaluation
If a memory-centric agent is the contribution, the eval design lives at
[[benchmarking-agent-memory-in-hep]] — ablation ladder, HEP task substrate, memory-specific metrics.


## Surface #3 stops being hypothetical

Candidate agentic surface #3 above — *fine-tuning-recipe search* — was inferred from [[evenet-foundation-model-2026]]'s hand-run ablation ladder. [[evenet-tt2l-qc-study-code-2026]] releases the control surface for it, and the whole knob space turns out to be YAML scalars and module-level constants in twelve files:

| Stage | Knobs, all public | Cost per point |
|---|---|---|
| Fine-tune | `learning_rate`, `learning_rate_body`, `pretrain_model_load_path`, which `Components` to `include`, `freeze.type` ∈ {none, partial, full, random} + `random_freeze_fraction`, `dataset_limit`, `diffusion_steps` | ~2 h × 16 A100 |
| Predict | checkpoint choice, `extra_save` list | minutes |
| Analyse | SVD *k* (=5), bins (=20), m_tt edges, m_tt slice quoted, which κ | seconds |

Three properties make this the wiki's cleanest agentic benchmark to date, and they are the same three this page demanded of the [[severi-quantum-tops-entanglement-2022]] pipeline:

1. **Ground truth ships with the data** — parton-level t, t̄, ℓ±, ν are saved alongside the prediction (`EXTRA/lhe/*` in the predict config), so a proposed configuration can be scored against ΔD without a human.
2. **Published answers to score against** — the paper's ΔD at 1.5 / 15 / 150% dataset fractions across three pretraining variants is a nine-cell table the agent's search must reproduce or beat.
3. **The analysis-side inner loop is seconds, not GPU-hours.** The unfolding knobs — the ones nobody swept — are the cheap half.

And it exposes a *specific* thing an agent should catch that the humans did not: the released pipeline hard-codes one (method, *k*, binning) point where the field's standard is a stability sweep. See [[unfolding]]. An agent whose first move on any unfolded result is "vary the regularisation and check the answer doesn't move" would flag this in minutes. That is a small, checkable, genuinely useful behaviour — a better near-term target than "design an analysis." *(inference)*

**The blocker is not the ML.** Reproducing this end-to-end requires RooUnfold from CERN GitLab over SSH plus a source ROOT build; the ML half runs in a pinned public container. The reproduction wall this page identified for collaboration analyses ("configuration available upon request") has a methods-side analogue: the *statistics* dependency, not the model, is what an outsider cannot install. See [[hepdata]] and [[root-roofit]].


## An unclaimed step, and a note on what the target function is

[[afik-munoz-de-nova-tops-entanglement-2021]] is the oldest source in the wiki and contains no ML whatsoever — analytic LO QCD plus a MadGraph cross-check. It still moves this page in two ways.

**1. It is where the objective came from.** The 2026 foundation-model work spends a 500M-event pretraining run to reduce ΔD on the t̄t entanglement observable. This paper is where D acquired its meaning: one scalar, one angular distribution, one inequality (D < −1/3) that is a literal threshold rather than a fit result, with a closed-form expected value over a restricted phase space. That combination — a cheap objective with an analytic ground truth — is rarer in HEP than the wiki's other benchmarks suggest, and it is what makes this observable a good agentic target rather than merely a popular one *(inference)*.

**2. It names a step nobody has automated.** The paper's [[quantum-tomography]] protocol requires a **positivity-constrained maximum-likelihood estimation** over the 15 density-matrix parameters — force the reconstructed ρ to be a physical (non-negative) operator, rather than reporting 15 independent expectation values. [[evenet-tt2l-qc-study-code-2026]] unfolds all 15 and assembles ρ with no such constraint. This is a small constrained optimisation with a known feasible set and a known-answer test available in simulation, sitting unimplemented in a public pipeline. It belongs beside the [[unfolding]] regularisation sweep on the short list of *specific, checkable things an agent could do that the humans did not* — with the difference that the sweep is cheap-and-skipped while this is simply absent.

**3. A caution for any agent reading across this literature.** The symbol **D** means two different things four years apart — tr[C]/3 with threshold −1/3 here, |C_kk + C_rr| − C_nn with threshold 1 in the 2026 papers — and "ΔD" figures are quoted against both. An agent synthesising precision claims across these sources without checking the definition would produce a confident, wrong comparison. Notation drift within a single observable's literature is a concrete failure mode for automated literature synthesis, and this is the wiki's first worked example of it *(inference)*.

## A measurement with a reinterpretation layer attached (2024)

[[atlas-same-sign-ww-jj-2024]] adds two things to this page *(all inference unless cited)*:

- **ML where it is least visible.** The only ML in the analysis is a BDT electron charge selector (plus standard DL1r b-tagging). It is small, but its *calibration* uncertainty then sets the charge-misID background uncertainty (40%). This is a second instance of the calibratability rule from [[heavy-flavour-tagging]].
- **Surface #2 becomes checkable in the other direction.** HEPData 141650 ships unfolded spectra, correlations and a Rivet routine, so a *reinterpretation* agent (new EFT basis, new resonance model) has everything it needs without the collaboration. Reproducing the measurement itself is still blocked (no code, no likelihood).
- **A new candidate surface: data-driven background modules.** Four side-analyses (fake factors, charge-misID weighting, WZ m_jj reweighting, conversion normalisation) share one shape: define a region, derive a factor, propagate variations. The fake-factor estimate is the largest experimental uncertainty (3.4%). This is repetitive, rule-shaped and physics-critical, the same trade-off as surface #1.
- **The multi-interpretation hazard.** One dataset yields an SM fit, an EFT fit and a resonance search, and all three respond to the same fluctuation ([[look-elsewhere-effect]]). An agent that tries interpretations until one is significant reproduces this at scale. The procedural lesson is to fix the set of interpretations before unblinding.

## A combination is mostly bookkeeping (2024)

[[atlas-charged-higgs-vbf-combination-2024]] shows two things *(inference unless cited)*:
- **A small ANN as a region definer.** A binary classifier (H± signal vs QCD+EW WZjj) with a score cut at 0.82 defines the H± SR, and the events below the cut become the QCD WZjj CR (per the source). Here the classifier sets the region boundaries rather than supplying the fit observable. The fit observable is still the physics variable m_WZ.
- **Combination as an agent task.** The new work beyond the two input papers is region orthogonality (one CR dropped for overlapping an SR), deciding which uncertainties are correlated, and one joint fit. The inputs are fixed, the checks are mechanical, and the published per-channel curves give a known answer to compare against. This is a narrower and safer target than analysis design.

## The price of an ML selection, measured (2023)

[[atlas-resonant-wz-lvll-2023]] is the WZ-side input to the combination above. It publishes the same VBF search twice: once with the ANN SR and once with a cut-based SR (m_jj > 500 GeV, |Δy_jj| > 3.5). The cut-based version is described as existing "to facilitate reinterpretations of our results outside the ATLAS Collaboration" (per the source). Both sets of limits are on HEPData 129151, so the trade-off can be read off directly *(numbers from HEPData; reading is inference)*:

| | ANN SR | cut-based SR |
|---|---|---|
| GM A×ε at 375 GeV | 4.64% | 7.0% |
| Background (post-fit) | 61 | 382 |
| Expected σ×B, cut-based / ANN | 1 | **1.45–1.93** (GM), 1.20–1.51 (VBF W′) |
| Expected sin θ_H, cut-based / ANN | 1 | 1.20–1.39 |
| Reinterpretable without the collaboration | no | yes |

- **What the network buys:** about 1.5–1.9× in cross-section reach, equivalent to roughly 2–3× the luminosity in a statistics-limited search *(inference, from L ∝ (limit ratio)²)*. It does this by keeping about two-thirds of the signal at about one-sixth of the background.
- **What it costs:** the ANN is not released, so nobody outside ATLAS can apply this selection to a new model. The collaboration paid for a whole second analysis (CR, fit, limits, four figures) to restore that. A released network (ONNX, or a [[hepdata]]-attached model) would make the second analysis unnecessary. This is a concrete argument for shipping models with results.
- **The two selections do not tell the same story about the excess.** The ANN SR has 12 events vs 4.6 background at m_WZ 350–390 GeV. The cut-based bin 350–400 GeV has 38 vs 37.5. A more powerful selection is also a different selection, so a feature that appears in only one of them needs the overlap between the two to interpret. That overlap is not published. See [[georgi-machacek-model]].
- **Training choices worth copying.** One network trained on all signal masses pooled, one cut tuned at the hardest (lowest) mass point, and a check that per-mass trainings do not help. The network is reused for a second signal model (HVT W′) on the grounds of similar kinematics. This minimises the number of decisions to audit.

## Related
[[benchmarking-agent-memory-in-hep]] · [[systematic-uncertainty-dominance]] · [[hepdata]] · [[root-roofit]] · [[trexfitter]] · [[atlas-experiment]] · [[atlas-higgs-run2-combination-2022]] · [[severi-quantum-tops-entanglement-2022]] · [[atlas-exotic-higgs-4b-6b-2025]] · [[heavy-flavour-tagging]] · [[dexter]] · [[exotic-higgs-decays]] · [[look-elsewhere-effect]] · [[cls-limit-setting]] · [[unfolding]] · [[fast-detector-simulation]] · [[monte-carlo-generator-stack]] · [[evenet-foundation-model-2026]] · [[foundation-models-in-hep]] · [[evenet]] · [[hybrid-pretraining-with-simulation-labels]] · [[weakly-supervised-anomaly-detection]] · [[significance-improvement-characteristic]] · [[cms-open-data]] · [[evenet-tt2l-qc-study-code-2026]] · [[helicity-basis]] · [[afik-munoz-de-nova-tops-entanglement-2021]] · [[quantum-tomography]] · [[atlas-same-sign-ww-jj-2024]] · [[vector-boson-scattering]] · [[effective-field-theory]] · [[atlas-resonant-wz-lvll-2023]] · [[heavy-vector-triplet]]
