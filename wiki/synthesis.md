---
title: Synthesis
type: meta
tags: []
created: 2026-08-19
updated: 2026-11-30
confidence: low
---

# Synthesis

The evolving thesis. Opinionated by design; revised as sources arrive.

## Current position

**After eleven sources: the eleventh is the first written *for* an agent. It shows the pipeline's procedural memory and this wiki's disagree.**

[[evenet-agent-unfolding-skill-2026]] is the RooUnfold rule file that [[evenet-agent]]'s `result-synthesizer` reads. Most of it agrees with what the episodes learned: fill every truth-valid event, test with `isnan()`, use real truth particles, show truth / reco / unfolded side by side. Two of its rules contradict the [[playbook]]:
- it treats an unfold landing near truth as success, which is exactly the pinning artefact behind [[P-005]] and [[P-016]];
- it calls quadrature over separately unfolded C_ij valid, where [[P-009]] calls it a lower bound.

It is also silent on the regulariser and on whether the response sample is independent: the two things this wiki has flagged most about the same pipeline.

**What moves.** The memory-design question in [[benchmarking-agent-memory-in-hep]] is no longer hypothetical. A pipeline with two rule stores (one hand-written, one distilled from runs) can hold opposite rules for one step, read by different agents. The episodes were written from the second store and never saw the first *(inference)*. Agents in scientific workflow now have one source, and it is a rule file, not a paper.

---

**After ten sources — the tenth is the WZ half of that combination, and it brings the first published measurement of what an ML selection costs the people who cannot run it.**

[[atlas-resonant-wz-lvll-2023]] runs its VBF search twice on the same data: once with an ANN and once with a cut-based selection, published "to facilitate reinterpretations". HEPData has both sets of limits. Two things move.

**1. The ML-vs-reinterpretability trade now has a price.** The cut-based selection's expected σ×B limits are 1.45–1.93× weaker for H5± and 1.20–1.51× for a VBF W′ *(inference, HEPData 129151)*. In a statistics-limited search that is roughly 2–3× the luminosity. The cost to outsiders is that the ANN is not released, so nobody else can apply it. ATLAS paid for a second analysis to bridge that gap. A released model would make it unnecessary. This sharpens the calibratability rule: an ML component can enter a published result, but it does not enter the *reusable* result unless it ships with it ([[ml-in-hep-analysis]], [[hepdata]]).

**2. The 375 GeV WZ excess is selection-dependent.** ANN SR: 12 observed vs 4.6 at 350–390 GeV. Cut-based SR: 38 vs 37.5 at 350–400 GeV. The overlap between the two is not published, so this is not a refutation. It does lower the weight of the WZ leg of the H5 excess. The claim row is updated.

**What has not moved.** Ten sources: eight physics, two methods, zero agents. The new agentic target is concrete: given the cut-based definition and public MC, reproduce Fig. 13 of [[atlas-resonant-wz-lvll-2023]] within tolerance. The known answer is on HEPData.

---

**After nine sources (retained) — the ninth is ATLAS's own combination of the H±± search with its H± → WZ search. Its lesson: a combination is the model's internal consistency test, and this one came out neutral.**

[[atlas-charged-higgs-vbf-combination-2024]] fits both ATLAS VBF charged-Higgs channels together. The best point moves from 450 to **375 GeV**, the local significance stays at 3.3σ, and the **global stays at 2.5σ**, the same as W±W± alone. The WZ channel peaks at 350–375 GeV (one m_WZ bin: 12 vs 4.7), W±W± at 425–450 GeV. The [[georgi-machacek-model]] needs one mass, so a second channel with its own 2.8σ local excess added nothing to the global significance. Two things move.

**1. The 450 GeV H±± excess is now a 375 GeV H5 excess, and not stronger for it.** The claim row below is updated. Both experiments' WZ channels fluctuate up somewhere in 300–400 GeV. That is worth recording, not worth weight *(inference)*.

**2. Headline numbers splice curves.** "0.10–0.36 for 200–1500 GeV" takes its upper end from the single-channel W±W± curve, because the combined curve stops at 1000 GeV. The CMS s_H range had the same kind of slippage. Checking which curve each endpoint comes from belongs in every ingest of a limit ([[cls-limit-setting]]).

**What has not moved.** Still no agent source. Nine sources: seven physics, two methods, zero agents. The methods half gained one concrete target: combining published analyses, which is bookkeeping with a known answer ([[ml-in-hep-analysis]]).

---

**After eight sources (retained) — the eighth is the wiki's first CMS-authored paper, and the first time two collaborations' results can be compared number for number. Its lesson: "the other experiment doesn't see it" is a prose claim, and the numbers say something weaker.**

[[cms-charged-higgs-vbf-vv-2021]] is the CMS search ATLAS cites as not confirming its 450 GeV H±± excess. Reading both [[hepdata]] records at matched masses: ATLAS is ≈ 25–35% more sensitive; the CMS observed limit (78.7–87.2 fb at 400–500 GeV) does **not** exclude the ATLAS best fit (72 ± 25 fb); and CMS fluctuates upward in the same place (obs/exp 1.6 at 500 GeV). "No significant excess" and "consistent with the ATLAS signal" are both true. Two things move.

**1. Cross-experiment checks need numbers, not citations.** An agent that takes a paper's summary of a competitor at face value, as this wiki did for one ingest, inherits that framing. The check is mechanical: does the other experiment's observed limit exclude the claimed signal size at a matched mass? *(inference)*

**2. HEPData records have their own errors.** This one has a "background" column that omits the largest SM process in one region, figure numbers shifted by two, and a 10-event per-bin discrepancy against the paper's own table. The ingest rule to go upstream of the PDF stands, and it now needs a companion: cross-check one total from the record against the paper before trusting per-bin data.

Also: [[systematic-uncertainty-dominance]] gains a hypothesis-dependent case (stat-limited for exclusion, signal-theory-limited under a signal), and [[signal-strength]] a design contrast: CMS holds the SM VBS rate to prediction where ATLAS floats it.

**What has not moved.** Still no agent source. Eight sources: six physics, two methods, zero agents.

---

**After seven sources — the seventh is the wiki's first electroweak measurement, and its lesson is about *interpretation multiplicity*: one dataset read three ways, with one fluctuation answering to all three.**

[[atlas-same-sign-ww-jj-2024]] measures same-sign W±W±jj ([[vector-boson-scattering]]) on full Run 2, then reuses the same selection and likelihood for dimension-8 [[effective-field-theory]] limits and a [[georgi-machacek-model]] H±± search. Three things move.

**1. An analysis is a reusable core plus a choice of observable.** Measurement, EFT and search differ only in the fitted variable (m_jj, m_ℓℓ, m_T) and the signal template. The background model, nuisance set and control regions are shared. That is the most concrete statement yet of what an analysis-automation layer would reuse and what it would have to decide *(inference)*.

**2. Multiplicity is not only in mass.** A plausibly single upward fluctuation near m_T ≈ 300–400 / m_ℓℓ ≈ 400 GeV shows up as the worst-modelled differential distribution (p = 0.043), as excluded-zero islands in four EFT coefficients at low clipping, and as a 2.5σ-global H±± excess that CMS does not see. The [[look-elsewhere-effect]] correction covers the mass scan, not the choice among interpretations. An agent free to try interpretations until one fires would industrialise exactly this *(inference)*.

**3. The disclosure ladder gains its best rung, and a lesson for ingest.** [[hepdata]] record 141650 carries unfolded spectra, correlations, EFT scans with the inner limits, H±± limits and a Rivet routine. A table column hidden in the typeset PDF is present in both the LaTeX and HEPData. For numbers, the PDF is the *least* complete of the three artefacts, which confirms the ingest rule to go upstream of the PDF.

Also: the fourth regime on [[systematic-uncertainty-dominance]] is a mature measurement that is still statistics-limited, whose largest systematic is a data-driven background (fake factors). [[unfolding]] gains a regulariser-free, likelihood-based method, which removes the knob that the sweep hypothesis was about.

**What has not moved.** Still no agent source. Seven sources: five physics, two methods, zero agents.

---

## After six sources (retained, still standing)

**After six sources — the sixth read backwards, into the origin of the wiki's best-covered thread. Reading the ancestor of a literature you already hold is a different operation from reading its frontier, and it pays in a different currency: not new results, but the discovery that two of your existing pages disagree about something neither of them mentions.**

[[afik-munoz-de-nova-tops-entanglement-2021]] is the 2020/2021 proposal that every t̄t quantum result in this wiki descends from — [[severi-quantum-tops-entanglement-2022]] confirms it by name, [[evenet-foundation-model-2026]] benchmarks against its observable, [[evenet-tt2l-qc-study-code-2026]] implements it. It contains no ML and no pipeline. It still moves the position four ways.

**1. The wiki was holding two different observables under one symbol.** "D" here is **tr[C]/3**, entangled below **−1/3**; "D" in the 2026 sources is **|C_kk + C_rr| − C_nn**, entangled above **1**. The second is this paper's Δ, shifted by one; in the threshold sign regime they are the same statement, related by D_2021 = −D_2026/3 *(inference — arithmetic; no source states it)*. Precision figures are quoted as "ΔD" against both. Nothing in the wiki was wrong, but a synthesis across these pages — exactly the operation this wiki exists to perform — would have produced a confident wrong comparison. **Notation drift inside a single observable's literature is now a demonstrated failure mode for automated literature synthesis, with a worked example.** That is the most transferable thing this ingest produced, and it argues for a habit: when two sources share a symbol, check the definition before the number.

**2. The wiki has its first real methodological contradiction between sources, and it was silent.** Every quantum-tops page here quotes C in the [[helicity-basis]]. The origin paper argues that basis is **invalid** for reconstructing the state, because it co-moves with the top direction and the state being characterised is an average over top directions; it uses the fixed **beam basis** instead. Three later sources use the helicity basis and none addresses the objection. The conflict is **harmless for entanglement markers** — tr[C] is basis-invariant, which is why everyone agrees on >5σ — and **fatal for [[quantum-tomography]]**, where the individual entries are the answer. A wiki that had only ever read forward from 2022 would never have seen it.

**3. The limiting step was a selection choice, not a capability.** CMS had published D = −0.237 ± 0.011 — 4.6%, comfortably inside the 6% needed for 5σ — and it showed no entanglement, because it applied no upper mass cut and the angular average destroys the signal above M_c ≈ 446 GeV. The data, the method and the analysis all existed. The missing ingredient was one number in a selection. This is the cleanest counterexample in the wiki to the reflex that frontier results are gated by measurement precision, and it is a direct argument for what an agentic layer would actually be worth: not better estimators, better framing of what to estimate *(inference)*.

**4. A second unclaimed step, next to the unfolding sweep.** The tomography protocol requires a **positivity-constrained maximum-likelihood estimation** — force ρ to be a physical operator, rather than reporting fifteen independent expectation values. The 2026 code unfolds all fifteen and skips the constraint. So the wiki now holds two specific, small, checkable things that no released pipeline does: sweep the unfolding regulariser (cheap and skipped) and constrain the density matrix (absent entirely). Both are better-defined agentic targets than "design an analysis", and unlike that phrase they can be scored.

**What has not moved.** Still no agent. Six sources, zero on the AI-agent half of the stated domain — and this one is the wiki's *oldest* source and its least automated: analytic QCD, a MadGraph cross-check, and "data available upon reasonable request". The disclosure trend across the wiki's sources is now visibly non-monotone in both directions.

---

## After five sources (retained, still standing)


**After five sources — the fifth being code, not a paper: the wiki's central automation hypothesis has, for the first time, a concrete and cheap experiment attached to it. And reading the implementation rather than the write-up found something the write-up could not have shown.**

[[evenet-tt2l-qc-study-code-2026]] is the released analysis repository behind Benchmark 3 of [[evenet-foundation-model-2026]]. It adds no physics. What it adds is that the wiki's most-repeated inference — that the per-analysis ML decision is now an enumerable grid an agent could search ([[ml-in-hep-analysis]] surface #3) — is no longer an inference. The grid is twelve files of YAML scalars and module-level constants; parton-level ground truth ships in the same tensor as the prediction; and the paper publishes a nine-cell table of answers to score against. Three properties this wiki has been asking for since source two, in one place.

**1. Reading code is a different act from reading a paper, and it pays differently.** Everything in this list was invisible in the paper: the event selection (2 opposite-sign leptons and b-jets at p_T > 25 GeV, |η| < 2.47 / 2.5, m_tt < 400 GeV); the unfolding configuration (`RooUnfoldSvd`, *k* = 5, 20×4 bins flattened to 80); that the fine-tuning recipe reduces to one learning-rate ratio; that concurrence and three CHSH statistics are computed and none reported. It also surfaced four implementation defects — two swapped off-diagonal C terms in the density matrix, polarisation vectors attached to the opposite subsystem from the correlation terms, an unreachable `Miss` branch, and a concurrence missing its eigenvalue square roots (the fourth found only because a wiki page had faithfully restated the code's formula instead of the textbook one). None touch the diagonal entries D is built from, and none would be visible to any reader of the paper. A defect list is a hypothesis set until each item is tested ([[P-006]]). **The wiki should treat released code as a source class in its own right, not as an appendix to the paper it implements.**

**2. The unfolding-validation gap is the sharpest agentic target the wiki has found.** [[unfolding]] records that the field's standard evidence against a regularisation artefact is a knob sweep — [[severi-quantum-tops-entanglement-2022]] varies method, iterations, bins and *k*, and cross-checks against a published CMS result. The 2026 pipeline picks one point, hard-codes it uncommented, and runs. This is not a wrong result and not a claim either paper made; it is a missing check, in public, in a released pipeline, from the methods community, on a knob that costs seconds to vary. An agent whose reflex on any unfolded number is "sweep the regulariser and see if the answer moves" would catch it immediately. That is a small, verifiable, genuinely useful behaviour — and a far better near-term target than "design an analysis." *(inference)*

**3. Openness is two axes, and the second one is losing — but the loss is documentation, not access.** This is the most re-executable source in the wiki (code, dataset, pinned container) and its README still sends the reader to CERN GitLab over SSH for RooUnfold and to a from-source ROOT build. **Amended 2026-09-09:** the whole unfolding runs from the *official public* RooUnfold remote inside the public `rootproject/root:latest` image, no account and no source build; what is genuinely undocumented is two environment variables (`LD_LIBRARY_PATH`, and `ROOT_INCLUDE_PATH` without which the library loads and then cannot be instantiated) and one soname. So the statistics half is reproducible and *reads* as unreproducible — which is a milder failure than the one claimed here, and a more common one. [[hepdata]]'s disclosure ladder is still not totally ordered. *(inference, amended)*

**What has not moved.** No agent, still. Five sources, zero on the AI-agent half of the stated domain. And nothing here touches the calibration barrier that the four-source position identified as the real obstacle to [[foundation-models-in-hep]]: the released code calibrates nothing in data and emits no nuisance parameter.

---

## After four sources (retained, still standing)

**After four sources: the automation thesis survives, but its target moves again — from "build the model" to "calibrate the model", and the wiki now knows why the field has not simply adopted foundation models.**

[[atlas-exotic-higgs-4b-6b-2025]] is the first source that lets the ML claim and the physics claim be checked against each other, because it is the *same final state* as [[evenet-foundation-model-2026]]'s exotic-Higgs benchmark, done on real data with a full systematic budget. Three things fall out.

**1. The ML-saturation question is settled, and the answer reframes the bottleneck.** The wiki's oldest open question — is frontier HEP less ML-saturated than the methods literature implies? — is answered no. One 2025 search runs seven trained models before it reaches its own classifier: two b-taggers, a soft-vertex finder, a mass regression, a jet-energy calibration, a pileup tagger, and a deep-sets assignment network. The field is not ML-shy.

But every one of them is a **component whose efficiency is measured in data on a known-answer process** — tt̄, Z+g(→bb̄), Z→μμ — corrected by scale factors, and represented in the final likelihood by nuisance parameters (45 variations for DL1r b-jets; 12 eigenvectors for [[dexter|DeXTer]]). *That* is the rule, and it is the sharpest obstacle to [[foundation-models-in-hep]] the wiki holds. A b-tagger can be calibrated in tt̄. What known-answer process calibrates a backbone that eats a whole event and emits a significance? No source here answers, and [[evenet-foundation-model-2026]] explicitly disclaims being uncertainty-aware. See [[heavy-flavour-tagging]].

**2. In the regime that matters, a better classifier buys nothing.** In that search's low-mass 0ℓ channel the observed limit is a **factor 2 worse than the statistical limit**, and the dominant groups are tagger-efficiency and background-modelling uncertainty. No improvement in discrimination moves that number. Foundation-model gains are quoted as max-SIC on simulation; the binding constraint in a real search may sit somewhere those gains do not reach. This is the wiki's first concrete reason to doubt that methods-side improvements translate into published sensitivity *(inference)*.

**3. The judgement layer is now inventoried, not just named.** The previous position argued that if model-building collapses into a fine-tune, the residual human work is analysis *design*. A search exhibits far more of that layer than a measurement does, and this one supplies a list: choose ZH over WH on a background argument; invent the *b-object* abstraction unifying three taggers into one countable quantity; abandon cascade reconstruction in the 6b channel at 1% efficiency and count instead; parameterise the assignment network on mass but train the classifier per mass point; use reduced masses because jet-energy responses correlate; decide which systematics to de-correlate across channels. Each is small, physics-reasoned, and locally checkable in simulation. That combination is what makes the layer a plausible agentic target rather than a wall — and their sheer number, dozens in one paper, is what makes it worth automating.

**One convergence worth recording.** [[evenet-foundation-model-2026]] reports as a negative result that mass-parameterised training loses to per-point training. ATLAS, independently and without citing that literature, parameterises its **assignment** network on m_a while training its **classifier** per mass point. Two communities, opposite directions, the same split. The right question is probably not *whether* to share parameters across a scan but *which stage* should.

**And one hazard the wiki had not seen.** A 3.28σ local excess in that paper is 2.57σ global. An agent that searches analysis configurations against a metric evaluated on data is running an uncontrolled multiple-comparisons procedure with no trials factor available. Any agentic-analysis proposal needs a blinding protocol before it needs anything else. See [[look-elsewhere-effect]].

---

## After three sources (retained, still standing)

**The wiki finally knows what the ML half looks like, and the answer moves the thesis rather than confirming it.**

The headline is that the methods half is no longer empty. [[evenet-foundation-model-2026]] is a real methods paper — open weights, open code, 500M pretraining events, four benchmarks including one on **real collision data** — and it argues for collapsing the per-analysis ML layer into a single pretrained backbone ([[foundation-models-in-hep]]). Crucially it lands on this wiki's *existing* physics: the same dileptonic t̄t entanglement observable D as [[severi-quantum-tops-entanglement-2022]], where it reports a 70% improvement in precision by attacking reconstruction (pairing + neutrinos) rather than the inversion.

**What this does to the automation thesis.** The wiki's working position had been that HEP's bottlenecks are methodological, and that ML/agents are the lever. The ML half of that is now sourced, not inferred — and it is further along than the physics sources suggested. But the consequence is not "the thesis is confirmed"; it is that **the thesis has to move upstream**. If building the analysis's ML model becomes a fine-tune on a public checkpoint, the remaining human work is analysis *design*: choosing the final state, the preselection, which heads to attach, whether to unfold, and what check would catch a plausible-looking wrong number. That is a judgement layer, and it is where an agent would have to operate. See [[ml-in-hep-analysis]].

**One transferable finding.** EveNet's calibration diagnostic — force generated events onto an exact known constraint, and measure how hard you had to push — separated a model that learned physics (11–16% correction) from one that memorised data (75%), and the latter's apparently-fine 7σ-class result collapsed to 1.45σ once the constraint was enforced. This wiki has repeatedly noted that HEP pipelines emit *numbers, not errors* when they go wrong ([[monte-carlo-generator-stack]]). This is the first concrete example of a cheap, known-answer check that catches that failure mode, and it generalises well beyond anomaly detection *(inference)*.

---

**After two sources (retained, still standing): the earlier thesis was right about the direction and wrong about its generality — and the second source hands the wiki its first tractable experiment.**

The position after one source was that HEP's precision frontier had become a methods-and-bookkeeping problem, on the evidence that [[atlas-higgs-run2-combination-2022]] is systematics-limited for everything it measures well. That still holds *for mature measurements*. But [[severi-quantum-tops-entanglement-2022]] is a frontier measurement, and its limits are entirely different: statistical uncertainty, a 12% reconstruction efficiency, and above all [[unfolding]], which the authors name as the thing that turns a comfortable signal into a 2σ non-result. Same field, opposite bottleneck.

The revised claim is narrower and more useful: **HEP's bottlenecks are methodological in both regimes, but the methods differ — bookkeeping at the mature end, inference and correction at the frontier.** Automation aimed only at the first misses half the field.

More concretely, the second source changes what this wiki can *do*. The ATLAS combination is the highest-value automation target and almost untestable from outside: internal software, request-only configs, no ground truth. The t̄t analysis is the opposite — public [[monte-carlo-generator-stack]], laptop-scale [[fast-detector-simulation]], parton-level ground truth available in simulation, an enumerable knob space, and published tables to score against. **That is a benchmark, not a hypothesis.** See [[ml-in-hep-analysis]].

One negative observation deserves standing: the t̄t paper solves a hard inference problem — a 3×3 matrix behind two unseen neutrinos and a regularised inversion — with **no machine learning at all**, and never raises the unfolding-free alternatives its own diagnosis points to. Either the field's frontier is less ML-saturated than the methods literature suggests, or this paper is unrepresentative. The wiki cannot yet tell which, and that is a real gap.

## Claims, ranked by confidence

| Claim | Confidence | Support | Contested by |
|---|---|---|---|
| Higgs couplings match the SM within current precision | **high** | [[atlas-higgs-run2-combination-2022]] (single collaboration) | nothing yet — needs [[cms-experiment]] as an independent check |
| Systematics dominate the best-measured Higgs parameters | **high** | explicit in the source's Methods | — (scope narrowed: not a universal HEP condition) |
| t̄t entanglement is observable at >5σ in existing Run 2 data | **medium–high** | [[severi-quantum-tops-entanglement-2022]], margins 0.31–0.42 over a threshold of 1 | statistical-only; systematics unevaluated; small backgrounds neglected |
| A collider Bell test is out of reach through HL-LHC | **medium** | ~2σ at 3 ab⁻¹ across two observables, two unfolding methods, three selections | directly contradicts Fabbrichesi et al. (PRL 127, 161801), which the source argues was upward-biased |
| Unfolding, not luminosity, caps frontier spin measurements | **medium** | stated outright by the source and consistent with its own tables | one paper; no methods-side source on alternatives |
| Method improvements contributed comparably to data volume in Run 2 | **medium** | "up to 50%" better sensitivity than luminosity scaling | one paper's characterization; unquantified per-technique |
| The precision bottleneck is amenable to agentic automation | **low — hypothesis, not finding** | inference in [[ml-in-hep-analysis]] | no methods source; the judgement-vs-tedium counterargument is unaddressed |
| Frontier HEP analysis is less ML-saturated than assumed | **low — largely superseded** | zero ML in [[severi-quantum-tops-entanglement-2022]] | [[evenet-foundation-model-2026]] does the same physics with a foundation model four years later; the 2021 silence reads as a publication-date artefact |
| Pretraining on simulation transfers to real collision data | **medium** | [[evenet-foundation-model-2026]]: Delphes-pretrained model beats a published 6.4σ benchmark with 7.6σ on 2016 [[cms-open-data]] | single paper, single narrow task (Υ → μμ); no test under severe simulation mis-modelling |
| Hybrid (supervised + self-supervised) pretraining beats SSL alone in HEP | **medium** | the paper's own three-arm ablation; SSL alone is sometimes worse than scratch | one architecture, one corpus, and the authors chose the ablation |
| Pretraining reduces sensitivity to detector systematics | **medium–low** | ~5× smaller response spread under JES / soft-MET variation | robustness of a learned function ≠ a smaller quoted systematic; the authors disclaim an uncertainty-aware framework |
| Frontier HEP applies ML widely, but only as calibrated components | **medium–high** | 7 trained models in [[atlas-exotic-higgs-4b-6b-2025]], each with a data-driven calibration and its own nuisance parameters | one search; other subfields may differ |
| Whether systematics or statistics dominate depends on the channel, not the field's maturity | **medium–high** | [[atlas-exotic-higgs-4b-6b-2025]] Table 10: ×2.0–2.5 (0ℓ) vs ×1.11–1.34 (2ℓ), one dataset, one signal model | channels differ in more than systematics; limits are not measurements |
| The calibratability requirement, not conservatism, is what blocks end-to-end models in published results | **low — hypothesis** | inference from [[heavy-flavour-tagging]]; no source states it | no source has been asked the question |
| Unfolding remains unchallenged even by ML practitioners | **medium** | [[evenet-foundation-model-2026]] still unfolds each C_ij despite having every tool to avoid it | absence of evidence; the paper never discusses the choice |
| The released 2026 tt̄ pipeline performs no unfolding-regularisation stability check | **high** | [[evenet-tt2l-qc-study-code-2026]]: `RooUnfoldSvd(..., 5)` and `bin_nums = 21` are uncommented constants; no sweep anywhere in the repo | absence of a sweep in the analysis repo is not proof none was run elsewhere |
| Reading a released implementation yields claims the paper cannot | **medium–high** | event selection, unfolding config, unreported observables and three code defects, none in [[evenet-foundation-model-2026]] | one source; code is not always released |
| The entanglement observable D = tr[C]/3 < −1/3 is basis-independent and valid to all orders | **high** | [[afik-munoz-de-nova-tops-entanglement-2021]] derives it from Peres-Horodecki with no assumption on ρ; tr[C] is basis-invariant | — |
| The t̄t entanglement measurement was gated by a selection choice, not by precision | **high** | CMS's published D = −0.237 ± 0.011 (4.6%) beat the 6% needed for 5σ and showed nothing, for want of an upper mass cut | — |
| The helicity basis is the wrong basis for t̄t quantum tomography | **medium** | [[afik-munoz-de-nova-tops-entanglement-2021]]: the triad co-moves, the state is angle-averaged | three later sources use it without comment and none answers the objection; the conflict does not touch trace-level markers |
| No published t̄t analysis has performed the tomography as specified | **medium** | [[evenet-tt2l-qc-study-code-2026]] measures 15 parameters but in the helicity basis and with no positivity constraint | absence of evidence; the wiki holds four sources in this line, not the field |
| Same-sign W±W±jj EW production agrees with the SM within uncertainty, but sits above every prediction | **medium–high** | [[atlas-same-sign-ww-jj-2024]]: 2.92 ± 0.29 fb vs 2.10–2.64 fb across generators | CMS 137 fb⁻¹ measurement not ingested |
| The ATLAS H5 excess (450 GeV in H±± alone, 375 GeV combined) is a fluctuation, not a signal | **medium** | 2.5σ global; the same region is where the SM m_T distribution is mismodelled ([[atlas-same-sign-ww-jj-2024]]); CMS reports no significant excess ([[cms-charged-higgs-vbf-vv-2021]]); **adding the WZ channel leaves the global at 2.5σ, and the two channels peak 75 GeV apart** ([[atlas-charged-higgs-vbf-combination-2024]]); **the WZ leg's 350–390 GeV excess (12 vs 4.6) is absent from the cut-based selection of the same paper (38 vs 37.5 at 350–400)** ([[atlas-resonant-wz-lvll-2023]]) | the mismodelling and the excess cannot be separated in the published fit; **the CMS limit does not exclude the ATLAS best-fit σ×B, and CMS also fluctuates up at 500 GeV** — the CMS non-observation is weaker evidence than its prose suggests |
| An unreleased ML selection costs reinterpreters ~1.5–1.9× in reach; shipping the model would remove the trade | **medium–low** | [[atlas-resonant-wz-lvll-2023]]: cut-based vs ANN expected σ×B 1.45–1.93 (GM), 1.20–1.51 (W′), same data, both on HEPData 129151 | one analysis; the cut-based selection was not optimised as hard as the ANN, so the ratio may overstate the ML gain; no source has released a selection model to test the second half |
| A measurement's reusable core is selection + background model + nuisances; the "science" is the observable choice | **medium** | one analysis, three result types from one likelihood ([[atlas-same-sign-ww-jj-2024]]) | one source; other analyses may not factor this cleanly |
| The evenet-agent pipeline's hand-written unfolding rules conflict with the rules distilled from its own runs | **medium–high** | [[evenet-agent-unfolding-skill-2026]] vs [[P-005]], [[P-009]], [[P-016]] (all from four episodes) | the skill file may have been superseded or deleted upstream; version read by each run unknown |
| Reproducibility fails on the statistics dependency, not the model | ~~medium~~ → **low** | ML half in a pinned public container; the README points at CERN GitLab SSH + a source ROOT build — but the public route works (see [[root-roofit]]) | the caveat recorded here was the correct one: RooUnfold does have a public remote the repo does not point at, and it is sufficient. The barrier is a bad install doc |

## Live tensions
- **One symbol, two observables.** "D" means tr[C]/3 (threshold −1/3) in [[afik-munoz-de-nova-tops-entanglement-2021]] and |C_kk + C_rr| − C_nn (threshold 1) in the 2026 sources. Do not compare "ΔD" figures across them without converting. This is the wiki's first documented near-miss in cross-source synthesis.
- **An open basis disagreement, four years old and never acknowledged.** Beam basis versus [[helicity-basis]] — see [[quantum-tomography]]. Harmless for the entanglement claims everyone quotes; unresolved for anything that needs the individual entries of C.
- **The gap moved, it did not close.** The domain is *agentic* AI for HEP. Four sources in: three physics, one ML, **zero agents**. The wiki now has a detailed picture of the substrate an agent would drive and no picture at all of the agent.
- **Benchmark ≠ measurement, again.** EveNet's t̄t numbers are simulation-only with systematics explicitly out of scope — the same disclaimer that made the 2022 entanglement projection the wiki's most hedged claim. Two of the three strongest-sounding quantitative claims here share that caveat.
- **Two regimes, one wiki.** "Systematics dominate HEP precision" and "statistics dominate HEP precision" are both sourced here. Recorded on [[systematic-uncertainty-dominance]]; do not let it collapse back into a single slogan.
- **A projection is not a measurement.** The >5σ entanglement claim rests on Delphes, neglected backgrounds, and no systematics. It is the wiki's strongest-sounding physics claim and its most hedged.
- **An open contradiction in the literature.** Bell-test feasibility is actively disputed; the wiki holds only one side's account of why the other is wrong.
- **Single-collaboration risk, still.** Every Higgs claim rests on ATLAS alone; the CMS companion paper is unread.
- **Unretrieved correction.** The 2022-12-06 Correction to the ATLAS paper has not been read; every number there carries that asterisk.
- **The wiki is still lopsided.** Its stated domain is agentic AI *for* HEP, and it has zero sources on the AI half. Three physics sources have made the physics half genuinely useful and left the thesis untested on its own subject.
- **A matched pair that cannot actually be compared.** [[evenet-foundation-model-2026]] and [[atlas-exotic-higgs-4b-6b-2025]] do the same final state, and report incomparable quantities — max-SIC on simulation versus a 95% CL limit on data. The wiki's most tempting cross-source claim is the one it cannot make.
- **A source whose defects are checkable is a new situation.** The wiki now records three implementation errors in a released, peer-reviewed-adjacent pipeline. They appear minor (off-diagonal C terms, dropped polarisation subsystem, missing acceptance correction) and none is claimed to change the published ΔD — but the wiki has no way to verify that without running the code, and asserting "minor" is itself an inference. Do not let it harden into a finding.
- **Disclosure got worse, not better.** No HEPData record, code, or dataset reference appears anywhere in the newest source's text. Verify before repeating; but if it holds, the reproducibility trend across the wiki's sources is not monotone.

- **ATLAS vs CMS on H±± at 450 GeV.** ATLAS reports 2.5σ global; CMS (cited, not ingested) sees no significant excess. The wiki holds only ATLAS's account.
- **One fluctuation, three readings.** The m_T mismodelling, the EFT excluded-zero islands and the H±± excess plausibly share events. No source quantifies the overlap.

## What would move this
0. **A source on how a learned component is calibrated for a published result** (a DL1r or DeXTer calibration paper). Newly the load-bearing methods gap: it is the rule that decides whether a foundation model can enter a real search at all, and every claim in the current position above rests on inference about it.
1. **Ingest something real on agent memory / agent evaluation / LLM agents in science.** Now the single blocking gap — it is the only thing that turns [[benchmarking-agent-memory-in-hep]] from inference into work, and the only half of the stated domain with no sources at all.
2. A source on **simulation-based inference or unfolding-free measurement** — sharper than before: two papers four years apart, one explicitly diagnosing [[unfolding]] as the bottleneck and one with every tool to avoid it, and **neither drops the inversion**. Either there is a good argument the wiki hasn't heard, or this is inertia.
3. A **second, independent** HEP foundation model — everything on [[foundation-models-in-hep]] currently rests on one paper whose authors designed its own ablations.
4. The **experimental** t̄t entanglement result from ATLAS or CMS, if published — the cleanest available test of what real systematics do to a fast-sim projection.
5. Ingest the CMS companion Higgs paper — turns single-source claims into cross-checked ones.
6. Retrieve the 2022-12 Correction.
7. **Do the tomography, or find out why nobody has.** The protocol is five years old, the 15 parameters are already unfolded in a public pipeline, and the two missing pieces are a basis change and a positivity constraint. Either there is a reason — reconstruction resolution, correlated uncertainties — or this is the same inertia the unfolding item below describes.
8. **Run the sweep.** SVD *k*, bin count and m_tt edges in [[evenet-tt2l-qc-study-code-2026]] are three constants and the ground truth is in the file. The RooUnfold install is no longer the obstacle (see [[root-roofit]]), so this is now simply unrun. Note what a sweep can and cannot show here: with the response matrix built from the events it unfolds ([[P-005]]), the central value is pinned regardless of *k*, so the sweep is a statement about σ, not about D.
