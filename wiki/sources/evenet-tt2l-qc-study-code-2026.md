---
title: "EveNet-HEP/TT2L-QC-Study — released analysis code for the tt̄ quantum-correlation benchmark"
type: source
tags: [ml, hep, top-quark, entanglement, unfolding, code, reproducibility, methods, evenet]
created: 2026-09-02
updated: 2026-11-30
author: EveNet-HEP (GitHub org; authors of [[evenet-foundation-model-2026]])
published: 2026-08-16 (HEAD commit ba0f905)
url: https://github.com/EveNet-HEP/TT2L-QC-Study
raw: raw/2026-08-evenet-tt2l-qc-study/
confidence: high
---

# TT2L-QC-Study (code repository, 2026)

**One-line:** The executable version of Benchmark 3 of [[evenet-foundation-model-2026]] — the dileptonic tt̄ quantum-correlation measurement — released as ~2.1k lines of Python and YAML, which turns several of that paper's prose descriptions into literal numbers.

This is the wiki's **first source that is code rather than a document**. It carries no new physics claim; its value is that it pins down the event selection, the unfolding configuration, the estimator, and the fine-tuning recipe that the paper describes only qualitatively. Where the paper says "an unfolding procedure is applied", this repository says `RooUnfoldSvd(response, h_measure, 5)`.

| | |
|---|---|
| Contents | `analysis.py` (458 lines), `analysis_core/{core,unfold,basis}.py`, `configs_TT2L/*.yaml` (5), `examples/{Train,Predict}_example.yaml` |
| Depends on | `EveNet-HEP/EveNet-Full` (training/prediction driver), RooUnfold, ROOT, `vector`, `awkward`, PyTorch |
| Data | HuggingFace `Avencast/EveNet-TT2L-QuantumCorrelation` — `train/`, `val/`, `test/` |
| Environment | Docker `avencast1994/evenet:1.5` |

## Key claims

- **The pipeline is three separable stages**: fine-tune (`EveNet-Full/scripts/train.py <yaml>`) → predict (`predict.py <yaml>`, emits a `.pt` of batched tensors) → analyse (`python analysis.py <predict file>`, emits `results_<tag>/`). Only the third stage lives in this repo; the first two are YAML over an external driver.
- **Only two heads are enabled** for this task. In both `examples/Train_example.yaml` and `Predict_example.yaml`: `Assignment: include: true` and `TruthGeneration: include: true` (neutrinos, 200 diffusion steps); `Classification`, `Regression`, `Segmentation`, `GlobalGeneration`, `ReconGeneration` all `include: false`. This confirms from the config side the paper's account that the tt̄ benchmark attacks pairing and neutrino inference and nothing else.
- **Pretraining buys a 10× lower body learning rate**, per the README's own table:

  | Variant | Head LR | Body LR |
  |---|---|---|
  | EveNet–Scratch | 5e-5 | 5e-5 |
  | EveNet–SSL | 5e-5 | **5e-6** |
  | EveNet–Full | 5e-5 | **5e-6** |

  i.e. the "fine-tune" is a near-frozen backbone with a fast head, and the *only* difference in recipe between the three ablation rungs is that ratio plus `pretrain_model_load_path`. See [[hybrid-pretraining-with-simulation-labels]].
- **Per-run cost is small; total cost is not.** A single training run is ~2 h on 16 × A100 40GB, ~30–40 h on one A100. The README then states plainly that "the full study reported in the paper involves multiple trainings with different configurations and systematic checks, and therefore requires substantially more total compute." First per-fine-tune figure in the wiki, against [[nersc-perlmutter]]'s 512-GPU pretraining bill.

## The measurement, in full detail

### Event selection (`analysis.py:153-157`, `246-252`)
Two cuts, applied at different points:

| Stage | Requirement |
|---|---|
| `common_selection` (fed to the object classifier) | exactly 2 b-jets, exactly 2 leptons, total charge 0 |
| `base_recon_cut` (the analysis cut) | ≥1 b-jet, exactly 2 leptons, total charge 0; both leptons p_T > 25 GeV, \|η\| < 2.47; both b-jets p_T > 25 GeV, \|η\| < 2.5; leptons opposite-sign |

Events failing `base_recon_cut` have their reconstructed leptons and tops set to NaN rather than being dropped (`mask_invalid`). The η thresholds are ATLAS values (2.47 for electrons, 2.5 for jets), consistent with the paper scaling to ATLAS Run-2 luminosity *(inference)*.

Truth-level analysis is restricted to **m_tt < 400 GeV** (`analysis.py:310`) and the unfolded result is read out of the same `m_tt < 400.0` bin (`analysis.py:393`) — the threshold region, the same regime [[severi-quantum-tops-entanglement-2022]] finds entanglement in.

Event weight: `19.29e3 * 140 / N_events` (`analysis.py:362`) — 140 fb⁻¹ against an assumed cross-section of 19.29 pb for the selected dileptonic tt̄ sample *(unit reading is inference; the code carries no comment)*.

### The estimator (`analysis_core/core.py`, `basis.py`)
1. Boost lab → tt̄ CM frame, then separately into each top's rest frame.
2. Build the helicity basis {k̂, r̂, n̂} from the **top** in the CM frame (`basis.py`, citing arXiv:2305.07075): k̂ = top direction, r̂ = (p̂_beam − (p̂·k̂)k̂)/√(1−(p̂·k̂)²), n̂ = r̂ × k̂.
3. Project **both** decay leptons onto that *same* basis — the `helicity_m2` lines are present and commented out (`core.py:338`, `350-352`). The antitop's sign flip is instead absorbed downstream by `kappas=(1.0, -1.0)`.
4. Histogram cos θ and the nine products cos θ_A^i · cos θ_B^j in 100 bins over (−1, 1); B_i = 3⟨cos θ⟩/κ, C_ij = 9⟨cos θ_A^i cos θ_B^j⟩/(κ_A κ_B).

Since κ_A κ_B = −1, the code computes **C_ij = −9⟨x_ij⟩** — exactly the convention [[spin-correlation-matrix]] records from [[severi-quantum-tops-entanglement-2022]]. Two independent groups, same estimator, different sign bookkeeping.

### Unfolding (`analysis_core/unfold.py`)
The concrete answer to the "still unfolds" tension recorded on [[unfolding]]:

| Choice | Value |
|---|---|
| Method | `RooUnfoldSvd` — SVD, not iterative Bayesian |
| Regularisation *k* | **5** (`unfold.py:163`) — the top of the *k* = 3→5 range [[severi-quantum-tops-entanglement-2022]] sweeps |
| Error treatment | `Hunfold(2)` — full covariance |
| Binning | 20 bins in each observable over (−1, 1), **flattened against 4 m_tt bins** [0, 400, 500, 800, ∞] into one 80-bin 1D problem: `b = i_var + i_mtt × n_var` |
| Unfolded objects | all 15 — six B_i and nine C_ij — each separately |
| Weights | the luminosity weight above, carried into `RooUnfoldResponse.Fill` |

The 2D→1D bin flattening is the standard trick for unfolding a differential distribution in two variables at once with a 1D unfolder. Note that only the m_tt < 400 slice is used for the quantum result; the other three m_tt bins are unfolded and discarded.

### Quantum observables (`core.py:22-70`, `164-230`)
Fuller than the paper's D alone:

- **Full density matrix** ρ = ¼(1⊗1 + Σ B_i σ_i⊗1 + Σ A_j 1⊗σ_j + Σ C_ij σ_i⊗σ_j) assembled from all 15 measured parameters — the polarisation terms the paper drops as negligible are kept here.
- **Concurrence** by the Wootters construction: ρ̃ = (σ_y⊗σ_y) ρ* (σ_y⊗σ_y), R = √ρ · ρ̃ · √ρ, eigenvalues sorted descending, C = max(0, λ₁ − λ₂ − λ₃ − λ₄). This is a *quantitative* entanglement measure, strictly more than the Peres marker D > 1 that [[quantum-entanglement-in-collider-events]] records.
- **CHSH** as |C_ii ± C_jj| − √2 for all three axis pairs (kk,nn), (kk,rr), (nn,rr) — the fixed-axis linear form of [[chsh-bell-inequality]], evaluated for every pair rather than only the optimal one. Positive value = violation.
- **Uncertainties** by one-at-a-time perturbation: each of the 15 parameters is moved to its ±1σ value, the eigenvalues recomputed, and the shifts summed in quadrature. A numerical-derivative propagation, not a fit — and it treats the 15 parameters as uncorrelated, which unfolding-induced bin-to-bin correlations say they are not *(inference; the paper does not discuss this either)*.

## Five observations from reading the code

These are not claims the source makes; they are properties of the released implementation, verified by reading it. Recorded because a wiki whose methods half is about automating analysis should record what actually shipped.

1. **Two off-diagonal C terms are swapped in the density matrix.** `core.py` maps k→σ_x, r→σ_y, n→σ_z consistently for `C_kk, C_rr, C_nn, C_kr, C_kn, C_rn, C_rk`. But line 49 pairs `C['nr']` with `σ_z ⊗ σ_x` (which is n⊗k) and line 50 pairs `C['nk']` with `σ_z ⊗ σ_y` (which is n⊗r). The two are interchanged. Off-diagonal C entries are small for tt̄ at LO, so the effect on concurrence is likely minor, but ρ as assembled is not the matrix the code's own labels describe.
2. **A/B are attached to opposite Kronecker slots in the B and C terms.** `B['Bk']` multiplies `σ_x ⊗ 1` (first subsystem) while `B['Ak']` multiplies `1 ⊗ σ_x` (second), whereas `C['kr'] = ⟨A_k B_r⟩` multiplies `σ_x ⊗ σ_y` — putting A first. So the single-particle polarisation vectors are assigned to the opposite particle from the correlation terms. Consistent with the paper's statement that the polarisation terms are negligible for tt̄ and dropped from the physics — which is presumably why it does not show up.
3. **The response matrix has no acceptance correction.** `unfold.py:61-63` guards with `if truth_val != np.nan`, which is always true (NaN compares unequal to everything, including itself). The `response.Miss(truth_val, weight)` branch is therefore unreachable, and events reconstructed as NaN by `mask_invalid` are filled as ordinary entries rather than registered as misses. The same pattern at lines 81 and 83 makes the histogram guards no-ops. An SVD unfold without `Miss` entries corrects for migration but not for inefficiency *(inference on the consequence; the dead branch itself is plain)*.

   **The inferred consequence does not follow.** `Fill(NaN, truth, w)` sends the entry to the x-overflow of `Hresponse` while still filling `Htruth` — which is what `Miss()` would have done. The dead branch is real; the missing acceptance correction is not.

   The [[evenet-agent]] pipeline's unfolding resource now forbids the pattern ("use `isnan()` … never `!= np.nan`"). It still states the stronger consequence, that losing `Miss` loses acceptance (per [[evenet-agent-unfolding-skill-2026]]).

4. **The released `configs_TT2L/options.yaml` silently freezes `InvisibleInputProjector` at random initialisation.** The file lists no `InvisibleInputProjector` block under `Training.Components`, where the framework's own `share/options/options.yaml:27-33` does. `scripts/engine.py:1287-1307` builds optimizer groups by iterating *config entries*, not model modules, and `engine.py:1189-1210` builds optimizers only from those groups — so the module is constructed, sits on the neutrino-generation input path (`evenet/network/evenet_model.py:322-325`), and is never updated. It is also absent from the released 20M checkpoint, so it is random *and* frozen. Nothing warns. Anyone running the released recipe verbatim inherits this.

5. **The concurrence is missing its square roots.** `core.py:57-66` builds
   R = √ρ · ρ̃ · √ρ correctly and then returns `max(0, λ₁ − λ₂ − λ₃ − λ₄)` on R's eigenvalues.
   Wootters' concurrence is `max(0, √λ₁ − √λ₂ − √λ₃ − √λ₄)`. What the code reports is therefore
   not the concurrence, and unlike defects 1 and 2 this one changes the reported number itself.
   Found by reading the code against
   [[spin-correlation-matrix]], which had restated the code's formula rather than Wootters'.
   Not previously catalogued here.

## Automation surface

- **Already automated (per the source):** the entire downstream analysis is one command over one prediction file. Frame boosts, basis construction, histogramming, response building, SVD unfolding, density-matrix reconstruction, concurrence, CHSH and CSV output are a single non-interactive script with no human step in the middle. Fine-tuning and prediction are `sed`-templated YAML over a shared driver — the README literally ships the `sed` invocations.
- **The knob space is now enumerable and public.** [[ml-in-hep-analysis]] listed "fine-tuning-recipe search" as candidate agentic surface #3 on the strength of the paper's hand-run ablation ladder. This repository is that ladder's control surface: `learning_rate` / `learning_rate_body`, `pretrain_model_load_path`, `dataset_limit`, which `Components` to `include`, `freeze.type` ∈ {partial, full, none, random} with `random_freeze_fraction`, plus the analysis-side knobs (`bin_nums = 21`, the m_tt edges, SVD *k*). Every one is a YAML scalar or a module-level constant. The ground truth (parton level) ships in the same file the prediction does.
- **Described as laborious or bottlenecked:** the README's compute section — "multiple trainings with different configurations and systematic checks" — is the manual grid search, stated as a cost.
- **Machine-accessible artefacts:** code (GitHub, MIT-unspecified), datasets (HuggingFace, split train/val/test), environment (Docker image, pinned tag `1.5`). This is the most re-executable source in the wiki.
- **The one broken rung — a documentation problem, not an access problem.** The README instructs the user to clone RooUnfold from `ssh://git@gitlab.cern.ch:7999/yulei/RooUnfold.git` — CERN GitLab over SSH, which needs a CERN account — recommends a from-source ROOT build, and `unfold.py:10` hard-codes a macOS `libRooUnfold.dylib` path relative to the working directory. All three are real as written.

  **But the rung is passable without any of them**: the **official** `https://gitlab.cern.ch/RooUnfold/RooUnfold.git` (public HTTPS, no account) at master `f9fd812` provides every symbol `unfold.py` calls — `RooUnfoldSvd`, `RooUnfoldResponse`, `Hunfold(2)` — and the public `rootproject/root:latest` image supplies ROOT with no source build. Two non-obvious requirements make the difference between "loads" and "works": `LD_LIBRARY_PATH` must gain the install tree's `lib/` (the `.so` carries no RUNPATH), and **`ROOT_INCLUDE_PATH` must gain its `include/`** — without the second, `gSystem.Load` succeeds and instantiating `RooUnfoldResponse` then fails with a cling dictionary error. Replace the `.dylib` line with `gSystem.Load("libRooUnfold")` and it resolves by soname. What cannot be excluded is a silent private patch in the personal fork the README names. Recorded here because "needs a CERN account" was the wiki's stated reproduction wall and it is not one *(the earlier inference is superseded)*.
- **What is *not* automated *(inference)*:** every number in the "measurement" section above — the cuts, the m_tt binning, the choice of SVD over iterative Bayesian, *k* = 5, 20 bins, which m_tt slice to quote — was chosen by a person and is a hard-coded constant with no comment justifying it. The script has no validation grid: [[severi-quantum-tops-entanglement-2022]] sweeps *k* = 3→5 and bins 6→12 and reports stability; this pipeline picks one point and runs. That is the regularisation-stability check [[unfolding]] calls the field's standard, absent.

## Contradictions / tensions

- **vs [[unfolding]] on validation practice.** That page records knob-sweeping as the field's standard evidence that an unfolded result is not a regularisation artefact. This implementation hard-codes a single (method, *k*, binning) point. Not a contradiction of any claim — the paper never claimed a sweep — but it sharpens the page's note that "stability under knob variation is a necessary check": here it is not performed at all, in a released pipeline, by the methods community. *(inference)*
- **vs [[hepdata]]'s disclosure ladder.** This source outranks every other on re-executability (code + data + pinned container) and still fails an end-to-end reproduction test for anyone without a CERN account. The ladder's rungs are not totally ordered: "open weights" and "open statistics chain" are independent axes.
- **Consistent with [[evenet-foundation-model-2026]]**, everywhere it can be checked: heads enabled, helicity basis, m_tt < 400, unfolding present, ATLAS-scale luminosity. No discrepancy found between paper and code.

## Notable data

| Figure | Value | Context |
|---|---|---|
| Body LR ratio, pretrained vs scratch | 10× lower (5e-6 vs 5e-5) | the whole difference in fine-tuning recipe |
| SVD regularisation *k* | 5 | single point, no sweep |
| Unfolded bins | 20 × 4 (m_tt) = 80 | per observable, 15 observables |
| Signal region | m_tt < 400 GeV | threshold regime |
| Lepton / b-jet cuts | p_T > 25 GeV; \|η\| < 2.47 / 2.5 | ATLAS-like |
| Single training run | ~2 h on 16 × A100 40GB | ~30–40 h on 1 GPU |
| Assumed σ × L | 19.29 pb × 140 fb⁻¹ | event weight *(unit inference)* |

## Open questions

- Is `TT2L-QC-Study` the code for *all three* ablation rungs, or only the Full variant? The configs differ only by two scalars, so presumably all three — but no script sweeps them. *(gap)*
- The paper quotes ΔD; this code computes concurrence and three CHSH statistics that the paper does not report. Were they evaluated and dropped, or never used? *(gap)*
- No systematic-variation code is present. The paper's JES / soft-MET pseudo-experiments must live in `EveNet-Full` or elsewhere. *(gap)*
- Nothing here is agentic. It is, more sharply than the paper was, **the substrate an agent would drive**: a fully scripted analysis with a public knob space and a ground truth in the same file.

## Entities
[[evenet]] · [[nersc-perlmutter]] · [[top-quark]] · [[atlas-experiment]] · [[lhc]] · [[root-roofit]] · [[hepdata]] · [[spanet]]

## Figures

**None — this source is a code repository, not a paper.** `raw:` points at a directory
(`raw/2026-08-evenet-tt2l-qc-study/`), so there is nothing to render and no `assets:` prefix.
`tools/wiki-lint`'s figure checks skip it for that reason. The figures for the *paper* this
code implements are on [[evenet-foundation-model-2026]].

## Concepts
[[spin-correlation-matrix]] · [[helicity-basis]] · [[quantum-entanglement-in-collider-events]] · [[chsh-bell-inequality]] · [[unfolding]] · [[foundation-models-in-hep]] · [[hybrid-pretraining-with-simulation-labels]] · [[particle-cloud-event-representation]] · [[ml-in-hep-analysis]]
