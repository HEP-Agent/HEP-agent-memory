---
title: "Hsu et al.: EveNet — A Foundation Model for Particle Collision Data Analysis (2026)"
type: source
tags: [ml, foundation-models, hep, pretraining, self-supervised, diffusion, anomaly-detection, entanglement, cms-open-data, methods]
created: 2026-08-24
updated: 2026-09-15
author: Ting-Hsiang Hsu, Bai-Hong Zhou, Qibin Liu, Yue Xu, Shu Li, George Wei-Shu Hou, Benjamin Nachman, Shih-Chieh Hsu, Vinicius Mikuni, Yuan-Tang Chou, Yulei Zhang
published: 2026-01-23 (arXiv v1; dated 2026-01-27)
url: https://arxiv.org/abs/2601.17126
raw: raw/2026-01-hsu-evenet-foundation-model.md
assets: evenet-2026
confidence: high
---

# Hsu et al., EveNet (2026)

**One-line:** The wiki's first methods-side source — an **event-level** [[foundation-models-in-hep|foundation model]] ([[evenet]]) pretrained on 500M simulated collision events with a *hybrid* self-supervised + physics-supervised objective, benchmarked on four downstream analyses including a [[quantum-entanglement-in-collider-events|tt̄ entanglement]] measurement and an anomaly search on real [[cms-open-data]].

Not a collaboration paper: an 11-author cross-institution methods paper (NTU, TDLI/SJTU, SLAC, U. Washington, Stanford, Nagoya) that ships **public weights and code**. Its explicit ambition is a paradigm shift from "one bespoke model per analysis" to "one shared backbone, fine-tuned".

## The core argument

Standard practice trains a separate ML model per task per analysis — [[significance-improvement-characteristic|discriminate]] signal, assign objects to resonances, reconstruct neutrinos — each from scratch, each needing its own simulated training set. EveNet's claim is that a single [[particle-cloud-event-representation|point-cloud]] backbone pretrained across diverse Standard Model processes captures enough of the *shared* physical structure (conservation laws, decay cascades, detector response) that all of these become cheap fine-tunes.

The distinguishing design choice is stated bluntly: **SSL alone is not the right recipe for HEP.**
> "While SSL dominates in language and vision domains, the unambiguous truth labels from physics simulations provide powerful inductive signals that guide the representation more effectively than SSL alone in our setting."

That is the paper's central methods claim, and its ablation ladder (Scratch / SSL / Full) exists to test it. See [[hybrid-pretraining-with-simulation-labels]].

## Architecture and pretraining

| Element | Detail |
|---|---|
| Backbone | Point-Edge Transformer (PET) — global attention + k-NN edges over an unordered event point cloud |
| Input | reconstructed jets, electrons, muons + kinematics, flavour tagging, lepton ID, charge; 10% feature dropout in pretraining |
| Unifying trick | **shared parameterisation over diffusion time t** — t=0 is the discriminative input, t>0 is generation; one latent geometry for both |
| Heads | classification (Cls), assignment (Asn, via Symmetry Tensor Attention from [[spanet]]), segmentation (Seg, DETR-style with Hungarian matching), self-supervised generation (SS-Gen), supervised generation (Sup-Gen, = neutrinos) |
| Stage I | SSL only — masked-token diffusion inpainting; base LR 1.8×10⁻⁵ |
| Stage II | Cls + SS-Gen + Sup-Gen jointly, initialised from Stage I; base LR 1.2×10⁻⁵ |
| Optimiser | LION with EMA, cosine warm-up/decay; LR_eff = base × √N_GPU |
| Size | encoder 18.8M params + decoders 1.3–8.7M depending on heads |
| Compute | **512 NVIDIA A100 + 16,384 CPU cores on [[nersc-perlmutter]]**; PyTorch 2.6 + Lightning + Ray |

Losses from all heads are summed directly — "without gradient surgery or adaptive weighting, as empirical checks indicated that their gradient directions were not conflicting."

The key structural insight linking the two generative heads: **recovering an invisible neutrino is, from the backbone's point of view, the same operation as recovering a masked token.** Both are diffusion-conditioned denoising. That is what lets one pretraining objective serve a precision measurement.

## Pretraining corpus

Generated with the fully public [[monte-carlo-generator-stack]] — MadGraph5_aMC@NLO → Pythia → Delphes (generic detector), all pp at √s = 13 TeV.

| Process | Generated /M | Sel. eff. | Used /M |
|---|---|---|---|
| QCD (2,3,4j) | 30.4 | 61.9% | 18.9 |
| tt̄ | 422.0 | 16.6% | 70.0 |
| tt̄W | 692.0 | 9.0% | 62.1 |
| tt̄Z | 630.0 | 8.9% | 55.8 |
| W+jets | 121.0 | 39.9% | 48.4 |
| Z+jets | 129.0 | 41.2% | 53.0 |
| WW / ZZ / WZ | 262 / 196 / 256 | 24.8 / 18.0 / 25.8% | 64.9 / 35.3 / 66.1 |
| H_SM(WW*) | 192.0 | 36.0% | 69.4 |
| **Total** | **2930.4** | **18.5%** | **543.0** |

Note what is *absent*: no exotic Higgs decays, no BSM resonances. Tasks 1 and 2 are therefore genuinely out-of-distribution tests.

## The four benchmarks

### 1. Heavy resonance X → Y H_SM → bb̄ + ℓνqq (121 mass points, CMS Open Data simulation)
The motivating pain point: a mass scan needs hundreds of signal hypotheses, each with only ~1–10k signal events, so per-point training is both statistically starved and computationally wasteful.

- EveNet–Full with individual fine-tuning wins across essentially the whole (m_X, m_Y) grid: **+50% max-SIC over Scratch, +20% over XGBoost, +10% over TabPFN**.
- **~3× faster convergence** (~1k optimiser steps vs ~3k for Scratch).
- Fine-tuning is cheap: backbone mostly frozen, adapters between transformer blocks, 20M → **8M trainable parameters**.
- **Negative result the paper reports honestly:** *parameterised* training (mass as an input feature) — the standard trick for grid scans — **underperforms** per-point fine-tuning, for EveNet and XGBoost alike. Kinematic diversity across the grid defeats parameter sharing.
- Pretrained on fast [[fast-detector-simulation|Delphes]] simulation, fine-tuned on **full CMS detector simulation**, and it transfers — a non-trivial domain shift.

### 2. Exotic Higgs decay H_SM → aa → 4b (out of distribution)
Baseline is [[spanet]] at matched ~20M capacity.

| Model | Max SIC (full data) | Max SIC (5% data) | Pairing eff. |
|---|---|---|---|
| EveNet–Full (Cls) | **4.1** | **1.7** | 58% → 77% |
| EveNet–Scratch | 1.6 | 1.2 | — |
| SPANet | 1.4 | 1.3 | 26% → (never reaches Full) |

EveNet–Full at **5% of the data beats both baselines trained on 100%**. The subtler finding: for Scratch and SPANet, adding the auxiliary assignment/segmentation head improves classification (as expected); **for EveNet–Full that benefit vanishes** — the pretrained representation already encodes the cascade decay structure, even though Asn/Seg heads were never used in pretraining.

### 3. Quantum correlations in dileptonic tt̄ — *the page that touches the rest of this wiki*
Same observable as [[severi-quantum-tops-entanglement-2022]]: **D = |C_kk + C_rr| − C_nn**, entanglement if D > 1, with C the [[spin-correlation-matrix]]. Same two hard sub-problems: lepton↔b-quark pairing and two unobserved neutrinos. EveNet attacks both at once with an assignment head + a supervised generative (neutrino) head.

| Training size | EveNet–Full ΔD | SSL | Scratch |
|---|---|---|---|
| 1.5% | **1.85%** | 2.96% | 2.68% |
| 15% | 1.61% | — | — |
| 150% | **1.59%** (plateau) | 1.69% | 1.64% |

- **70% improvement on the precision of D relative to the 5.3% benchmark** of the prior work it compares against.
- Lepton–quark pairing accuracy at 1.5% of typical statistics: **48% (Full) vs 24% (Scratch)** — pretraining roughly doubles it in the starved regime.
- Scaled to ATLAS Run-2 luminosity (140 fb⁻¹).
- **Still unfolds.** "For each component C_ij, an unfolding procedure is applied in the invariant-mass ranges of (0, 400) GeV to mitigate detector effects." See [[unfolding]] and the tension noted below.
- Systematics explicitly out of scope for the physics interpretation: "such considerations lie beyond the scope of this work" — the same disclaimer [[severi-quantum-tops-entanglement-2022]] makes.

### 4. Anomaly detection on **real** 2016 CMS Open Data — Υ rediscovery
The only task using actual collision data. Baseline is CATHODE-style [[weakly-supervised-anomaly-detection]]: a conditional normalising flow trained on m_μμ sidebands generates the signal-region background; EveNet replaces the flow with a diffusion point-cloud generator (5-model ensemble, 5 folds).

- Regions: sidebands 5–9 and 10.6–16 GeV, signal region 9–10.6 GeV; 10,640 OS sideband training events, 1692 SR events.
- **Median significance 7.6⁺⁰·⁴₋₀.₄σ (EveNet–Full) vs 6.4σ published benchmark**; SSL 7.4σ; **Scratch collapses to 1.45σ**.
- The paper's cleverest instrument: a **calibration diagnostic**. Generated dimuons are forced onto exact two-body kinematics (boost to the dimuon rest frame, make the muons back-to-back and on-shell at the conditioned mass). Pretrained models need only **11–16%** per-event momentum adjustment; Scratch needs **75%**. "Calibration not only ensures physical validity but also serves as a diagnostic for genuine physics understanding" — and the scratch model "was merely memorising noise and data rather than learning the underlying physics."
- Control tests (SS→SS, OS→SS) consistent with zero; no mass sculpting.

## Stability under systematics — the claim that matters for [[systematic-uncertainty-dominance]]

Models trained once on nominal samples, then evaluated on systematically varied data **without retraining**.

| Benchmark | Variation | EveNet–Full | Scratch |
|---|---|---|---|
| Exotic Higgs | JES, 1% Gaussian prior, 100 pseudo-experiments | ΔSIC width 0.21 (68%) / 0.34 (95%) | 0.71 / 1.42 |
| Exotic Higgs | JES → jet-pairing eff. | 0.48 (95%) | 0.62 |
| Quantum corr. | JES + soft-MET log-normal noise, 50 each | shift < 5×10⁻⁴ (68%), < 1×10⁻³ (90%) | **~5× larger** |

So pretraining buys robustness, not just accuracy. But the authors are careful: EveNet "does not yet constitute a fully uncertainty-aware framework" — no explicit propagation of detector or theory systematics.

## Limitations the paper concedes

- Not uncertainty-aware; systematics are probed for *stability*, not *propagated*.
- Multi-head outputs are **not constrained to satisfy conservation laws or exact symmetries**; the anomaly-detection calibration step exists precisely because the generator does not guarantee two-body kinematics.
- No systematic evaluation under **severe simulation mis-modelling** relative to real data.
- Latent-space interpretability left to future work.
- Pretraining configurations "can be provided upon request" — the one non-open piece.

## Automation surface

- **Already automated (per the source):** classification, object→resonance assignment, per-particle segmentation, neutrino inference, and background generation are all learned heads on one backbone. The paper's whole thesis is the collapse of "traditional multi-stage pipelines into a single, efficient backbone."
- **Described as laborious or bottlenecked:** training hundreds of per-mass-point models across a scan grid ("impractical and necessitates compromises"); the "hundreds of targeted analyses" framing in the introduction; per-analysis simulation budgets that starve low-mass signal points.
- **Machine-accessible artefacts — the best of any source in this wiki so far:** pretrained weights + pretraining and fine-tuning datasets on HuggingFace (`Avencast/EveNet`), source and baseline-training scripts at `github.com/EveNet-HEP`, 121 individually DOI'd CMS Open Data signal datasets in Appendix A, and the 2016 CMS Open Data DoubleMu release. Contrast [[severi-quantum-tops-entanglement-2022]] (no code, no HEPData) and [[atlas-higgs-run2-combination-2022]] (config "available upon request").
- **Explicit agentic endpoint *(the authors' own words, not inference)*:** "models of this class may serve as building blocks for **autonomous analysis systems** that optimise data-taking or actively assist the search for new phenomena." Also: integration with differentiable simulation to realise "fully differentiable analysis pipelines… enabling gradient-based optimisation from experimental observables directly to fundamental theory parameters."
- **What is *not* automated *(inference)*:** every downstream task still required a human to pick the final state, design the preselection, choose the heads, set per-layer learning-rate ratios, and decide the calibration procedure. EveNet removes the *model-training* burden, not the *analysis-design* burden. The knob space it exposes (which heads, freeze ratio, adapter vs full fine-tune, dataset fraction) is exactly the kind of enumerable, cheaply-evaluated grid an agent could search — and the paper's own ablation ladder is a hand-run instance of that search. See [[ml-in-hep-analysis]].

## Contradictions / tensions

- **vs [[severi-quantum-tops-entanglement-2022]] on where tt̄ entanglement sensitivity is lost.** Severi's diagnosis is that [[unfolding]] destroys the naive statistical sensitivity, and its remedy is choices of binning and regularisation. EveNet attacks *reconstruction* instead (pairing + neutrinos), still unfolds, and reports ΔD = 1.59% — a 70% improvement on the 5.3% benchmark. Not a direct contradiction (different baselines, different scope: Severi quotes significance on D > 1, EveNet quotes normalised precision on D − 1), but the two locate the bottleneck in different places. **Neither paper tests the obvious third option** — skipping the inversion entirely via simulation-based inference. Recorded on [[unfolding]].
- **vs [[systematic-uncertainty-dominance]].** That page scopes systematics-dominance to mature measurements. EveNet is a third regime again: systematics enter as a *robustness* property of a learned function, tested by pseudo-experiments, not as nuisance parameters in a [[profile-likelihood-ratio]]. A 5× reduction in JES-response spread is not the same as a 5× reduction in a quoted systematic uncertainty *(inference)*.
- **vs [[atlas-exotic-higgs-4b-6b-2025]] on the exotic-Higgs benchmark.** That ATLAS search is Benchmark 2's final state (H → aa → bb̄bb̄) done on real data with a full systematic budget. Three points of contact: (i) its **assignment** network is mass-parameterised while its **classifier** is trained per mass point — a refinement of this paper's negative result on parameterised training, arrived at independently; (ii) its low-mass limit is a factor 2 worse than the statistical limit because of *tagger-calibration* and *background-modelling* uncertainty, neither of which a better discriminant improves — so the max-SIC gains reported here do not obviously translate into a better limit *(inference)*; (iii) every learned component in that analysis is calibrated in data and enters the fit as nuisance parameters, and this paper describes no analogous procedure for a backbone. Recorded on [[foundation-models-in-hep]] and [[heavy-flavour-tagging]].
- **vs [[ml-in-hep-analysis]]'s "negative datapoint".** That page recorded Severi's total absence of ML as notable. EveNet is the counter-example arriving four years later, on the same physics, from the methods community rather than the phenomenology one.

## Notable data

Figure-level values. `— read` means taken off a plot and approximate; everything else is
stated in the body text.

| Figure | Value | Context |
|---|---|---|
| 2(a)(i) | Max SIC ≈ 2–80 across the grid — read | Absolute scale behind the "+50%" ratio; ~2–6 at m_X 240–400 GeV, ~50–80 at 900–1000 |
| 2(a)(iii) | Full ~1K steps, Scratch ~2–4K, SSL ~2–3.5K — read | Convergence; confirms the "factor of three" prose directly |
| 2(a)(iv) | ~0.5K–10K signal events per mass point — read | The statistical starvation that motivates the benchmark |
| 2(a)(v) | Scratch ≈0.4–0.5, XGBoost/TabPFN ≈0.6–0.9, SSL ≈0.5–0.8 — read | Ratio to Full, per mass point |
| 3(a) | Max SIC 4.1 (Full) / 1.6 (Scratch) / 1.4 (SPANet) | Exotic Higgs, full data |
| 3 | 5 / 15 / 50 / 150% of a **200K-event** reference | Dataset-size axis, four points not two |
| 4(a) | ΔD 1.85 / 1.61 / 1.59% (Full), 2.96→1.69% (SSL), 2.68→1.64% (Scratch) | vs 5.3% reference, drawn as a line on the plot |
| 4(b) | Pairing 48% (Full) / 45% (SSL) / 24% (Scratch) at 1.5% | The starved regime, where pretraining roughly doubles scratch |
| 4(b) inset | All three within ~0.5 pp at 150% — read | **Tension with the prose's "several-point advantage"** — see `## Figures` |
| 5(a) | 7.6⁺⁰·⁴₋₀.₄σ (Full), 7.4⁺⁰·⁴₋₀.₅σ (SSL), **1.45⁺⁰·²⁴₋₀.₂₂σ (Scratch)** | Υ rediscovery, OS→OS; vs 6.4σ published |
| 5(b) | Calibration magnitude ~11.5% / ~16% / ~75% — read | Full / SSL / Scratch; the "diagnostic for genuine physics understanding" |
| 5 | 8 independently trained models × 200 resamplings | What the uncertainty bands represent |
| 6(a) | Δ_SIC width 0.21 (68%) / 0.34 (95%) vs 0.71 / 1.42 | Full vs Scratch under 1% JES prior |
| 7 | Full 68% ≈ ±5–7×10⁻⁴, Scratch ~4–5× wider — read | ΔD under JES and soft MET |
| 8 | Val-loss floors: 0.87 / 0.408 / 2.31 (Full) — read | Quantum correlation / exotic Higgs Cls / Cls+Asn |

## Figures

All 8 figures cropped from arXiv:2601.17126v1 on 2026-09-15 with
`tools/wiki-ingest-pdf --assets-only --prefix evenet-2026`, and **read**. One file per
figure at `raw/assets/evenet-2026-figN.png` — the artwork itself, not a page screenshot.
The original raw text layer is unchanged. Values below taken off a plot are marked `— read`
and are approximate by construction; values the body text states are exact and unmarked.

| Fig | File | Shows | Recovered |
|---|---|---|---|
| 1 | `evenet-2026-fig1.png` | Architecture schematic — PET backbone, diffusion-time conditioning, five heads | Structural only, no numbers |
| 2 | `evenet-2026-fig2.png` | **The grid-study result.** (a) individual training, 5 panels; (b) parameterized training, 3 panels | See below — the gap is closed |
| 3 | `evenet-2026-fig3.png` | Exotic Higgs OOD: (a) max SIC, (b) pairing efficiency, both vs train size | Four model types **incl. SSL**; head types Cls / Cls+Asn / Cls+Seg; sizes 5/15/50/150% of a 200K-event reference |
| 4 | `evenet-2026-fig4.png` | Quantum correlations: (a) precision on D, (b) pairing accuracy vs train size | Confirms the prose numbers; 5.3% reference drawn as a line; insets zoom the 150% point |
| 5 | `evenet-2026-fig5.png` | Υ anomaly detection, 4 train→test configs + calibration magnitude | Full 7.6⁺⁰·⁴₋₀.₄σ, SSL 7.4⁺⁰·⁴₋₀.₅σ, **Scratch 1.45⁺⁰·²⁴₋₀.₂₂σ**; cal. magnitude OS: ~11.5% / ~16% / ~75% — read |
| 6 | `evenet-2026-fig6.png` | JES impact on exotic-Higgs SIC and jet pairing | Bands corroborate the prose widths; see below |
| 7 | `evenet-2026-fig7.png` | JES + soft-MET impact on ΔD | Full's 68% band ≈ ±5–7×10⁻⁴; scratch ≈ 4–5× wider — read |
| 8 | `evenet-2026-fig8.png` | Training dynamics: val loss vs effective steps, 3 tasks | See below |

### Figure 2 — what the grid scan actually shows *(read)*

The per-point values are not tabulated anywhere, but the scan's shape and scale are now recorded.

- **Five model types in (a), not three: Full, SSL, Scratch, XGBoost, TabPFN.** The prose ratios
  name only Scratch/XGBoost/TabPFN, so **SSL was missing from this wiki's account of Benchmark 1
  entirely**. In panel (i) SSL tracks between Full and Scratch.
- **Max SIC spans roughly 2 to 80 across the grid** (log axis, ~10⁰·³–10¹·⁹), rising steeply with
  m_X: ~2–6 at m_X 240–400 GeV, ~10–20 at 500–650, up to ~50–80 at 900–1000. Within each m_X
  block SIC falls as m_Y rises, giving the sawtooth. So the "+50%" ratio sits on top of a
  baseline that varies by a factor ~40 across the plane — a fact no ratio conveys.
- **Winner map (ii): Full wins nearly every bin.** A handful of olive/brown bins (XGBoost/TabPFN)
  scattered mid-grid and two pink (SSL) bins at the far right edge.
- **Steps panel (iii) confirms the convergence claim directly:** Full sits flat at **~1K effective
  steps** across the whole grid; Scratch ~2–4K, SSL ~2–3.5K. The "~1k" figure this wiki carried
  was an inference from the "factor of three" prose — it is now read off the plot.
- **Signal statistics (iv): ~0.5K to ~10K events per point**, sawtooth, rising with m_X.
- **First grid point, (m_X, m_Y) = (240, 60) GeV — pixel-digitised from Fig. 2(a)(i)**, 2026-09-15:
  Full **≈ 5.0**, TabPFN ≈ 4.3, XGBoost ≈ 3.4, SSL ≈ 2.9, Scratch ≈ 2.4. Calibration: log axis,
  10² at y=181.5 px, 10¹ at y=356.5 px; first x-tick (x=222.5 px) is the first of 121 grid ticks.
  Still figure-provenance — `— read`, ±~5% — but digitised rather than eyeballed. The Full/Scratch
  ratio here (~2.1) is far above the grid-average "+50%", consistent with the ratio panel's
  Scratch ≈ 0.4–0.5.
- **Ratio panel (v):** Scratch ~0.4–0.5 throughout; XGBoost and TabPFN ~0.6–0.9, occasionally
  crossing 1.0; SSL ~0.5–0.8.
- **(b) parameterized:** model types Full, Full (param), Scratch (param), XGBoost (param). Ratio
  to Full spans ~0.4–1.5 and the winner map stays overwhelmingly Full — the parameterized
  variants beat per-point fine-tuning only in a few isolated bins. Corroborates the negative result.

### Figures 6–8 — bands and dynamics *(read)*

- **Fig 6(a)** Δ_SIC: Scratch 68% ≈ [−0.40, +0.30], 95% ≈ [−0.85, +0.45], median ≈ +0.15.
  Full 68% ≈ [−0.06, +0.10], 95% ≈ [−0.13, +0.17], median ≈ +0.02. Widths agree with the
  prose (0.21 / 0.34 vs 0.71 / 1.42).
- **Fig 6(b)** Δ_ε^pair: the two are **comparable**, not cleanly separated — Full's 68% band is
  about as wide as Scratch's (Full ≈ [−0.17, +0.15], Scratch ≈ [−0.10, +0.14]); Full's advantage
  is in the 95% band and the absence of Scratch's long positive tail out to +0.6. So
  pretraining's stabilising effect is strong for classification and weak for jet pairing. The
  prose says only "a similar trend is observed" — the figure is more equivocal than that. *(read)*
- **Fig 7(a)** Δ_D under JES: Full 68% ≈ [−0.0005, +0.0007] vs Scratch ≈ [−0.0030, +0.0023].
  **(b)** soft MET: Full ≈ [−0.0006, +0.0006] vs Scratch ≈ [−0.0023, +0.0022]. Factor ~4–5.
- **Fig 8** val loss vs effective steps, three tasks: (a) quantum correlation — Full 1.11→0.87,
  Scratch 1.86→0.90, SSL 1.45→0.91; (b) exotic Higgs Cls-only — Full 0.533→0.408, Scratch
  0.62→0.533, SSL 0.625→0.434; (c) exotic Higgs Cls+Asn — Full 3.14→2.31, Scratch 4.00→2.28,
  SSL 3.38→2.32. Full starts lower *and* ends lower in (a) and (b); in (c) all three converge. *(read)*

### Tension: Figure 4(b)'s inset vs the prose *(read — flagged for checking)*

The body text says pairing accuracy at the largest training size is "82% for EveNet–Full vs.
80% scratch and 79% SSL", a "several-point advantage". **Figure 4(b)'s inset, which zooms
exactly that 150% point on an 81–83% axis, shows all three within about half a percentage
point** — Full ≈ 82.3, SSL ≈ 82.0, Scratch ≈ 81.9. Either the prose numbers refer to the 15%
point rather than 150%, or they disagree with the figure. This matters because "several-point
advantage at 150%" is the claim that pretraining still helps once data is abundant, and the
figure does not support it. Read off a zoomed bar chart, so approximate — worth confirming
against `EveNet_Result_Plot` before it propagates further. Recorded on
[[spin-correlation-matrix]] and [[quantum-entanglement-in-collider-events]].

## Not extracted

- **Per-mass-point values behind Fig. 2 remain untabulated.** The scan is now described
  quantitatively (ranges, panel-by-panel) but the 121 individual max-SIC numbers are not
  recoverable from a page render. For those, go to the companion plot repo
  `EveNet-HEP/EveNet_Result_Plot`, or the arXiv e-print tarball (`arxiv.org/e-print/2601.17126`)
  whose vector figure files may retain extractable tick/series data. **(gap)**
- `raw/2026-01-hsu-evenet-foundation-model.md` contains control characters, so plain `grep`
  reports **zero** matches on it. `tools/wiki-search` passes `-a` and is unaffected; an ad-hoc
  `grep` is not. `raw/` is immutable, so this stands as a property of the file, not a defect to fix.

## Open questions

- Does the ΔD improvement survive a real experimental systematic budget? The paper does not claim it does.
- Parameterised training losing to per-point fine-tuning is stated as a property of the bb̄WW* final state — is it general?
- The 500M-event corpus is Delphes; Task 1 fine-tunes on full CMS simulation and works. Where does that transfer break?
- No agent, no LLM, no memory anywhere in this paper. It is the substrate an agent would drive, not an agent. *(gap — still no source on LLM agents in scientific workflows.)*

## Code release (2026-08)

The downstream analysis for Benchmark 3 was subsequently released as [[evenet-tt2l-qc-study-code-2026]] (`github.com/EveNet-HEP/TT2L-QC-Study`, HEAD 2026-08-16), with its dataset on HuggingFace and a pinned Docker image. Nothing in it contradicts this paper; it makes several things checkable that were prose here:

| This paper says | The code says |
|---|---|
| "an unfolding procedure is applied … in (0, 400) GeV" | `RooUnfoldSvd`, regularisation *k* = 5, 20 bins × 4 m_tt bins flattened to 80, single fixed configuration with no stability sweep |
| assignment + neutrino generation | exactly those two heads `include: true`; all others off |
| Scratch / SSL / Full ablation | one scalar ratio: body LR 5e-5 vs 5e-6, plus `pretrain_model_load_path` |
| "scaled to ATLAS Run-2" | 140 fb⁻¹ × ~19.29 pb; leptons and b-jets p_T > 25 GeV, \|η\| < 2.47 / 2.5 |
| D as the reported observable | full ρ, Wootters **concurrence**, and three fixed-axis **CHSH** statistics are all computed and none are reported |
| 512 A100 pretraining | ~2 h on 16 A100 per downstream fine-tune |

Three implementation defects visible in the released code (swapped off-diagonal C terms in the density matrix, A/B attached to opposite Kronecker slots in the polarisation terms, and an unreachable `RooUnfoldResponse.Miss` branch that removes the acceptance correction) are recorded on that page. None touch the diagonal C_kk, C_rr, C_nn that D is built from.

## Entities
[[evenet]] · [[cms-open-data]] · [[spanet]] · [[nersc-perlmutter]] · [[cms-experiment]] · [[atlas-experiment]] · [[lhc]] · [[top-quark]] · [[higgs-boson]] · [[monte-carlo-generator-stack]]

## Concepts
[[foundation-models-in-hep]] · [[exotic-higgs-decays]] · [[heavy-flavour-tagging]] · [[hybrid-pretraining-with-simulation-labels]] · [[particle-cloud-event-representation]] · [[weakly-supervised-anomaly-detection]] · [[significance-improvement-characteristic]] · [[spin-correlation-matrix]] · [[quantum-entanglement-in-collider-events]] · [[unfolding]] · [[fast-detector-simulation]] · [[systematic-uncertainty-dominance]] · [[ml-in-hep-analysis]]

## Related sources
[[evenet-tt2l-qc-study-code-2026]] — the released downstream code for Benchmark 3
