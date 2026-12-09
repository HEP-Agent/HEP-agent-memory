---
title: "Severi et al.: Quantum tops at the LHC — from entanglement to Bell inequalities (2022)"
type: source
tags: [hep, top-quark, entanglement, bell-inequalities, quantum-information, phenomenology, unfolding, simulation]
created: 2026-08-23
updated: 2026-09-15
author: Claudio Severi, Cristian Degli Esposti Boschi, Fabio Maltoni, Maximiliano Sioli
published: 2022-04 (arXiv v1 2021-10-19, v2 2022-03-25)
url: https://arxiv.org/abs/2110.10112
raw: raw/2021-10-severi-quantum-tops-entanglement-bell.md
assets: severi-2022
confidence: high
---

# Severi et al., Quantum tops at the LHC (2022)

**One-line:** A phenomenology paper turning [[top-quark]] pairs at the [[lhc]] into a TeV-scale two-qubit system, showing that [[quantum-entanglement-in-collider-events]] is a >5σ measurement with existing Run 2 data while a [[chsh-bell-inequality]] test stays at ~2σ even after the HL-LHC.

Not a collaboration paper — a four-author theory/phenomenology study with a full simulated analysis chain ([[monte-carlo-generator-stack]]), explicitly written so that "the analysis strategy presented here is robust and can be directly implemented by the experimental collaborations."

## The physical setup

Three facts make [[top-quark]] pairs the only viable high-energy Bell system (per this source):

| Fact | Consequence |
|---|---|
| Top decays semi-weakly before chromomagnetic radiation randomises its spin | the spin state survives to the decay |
| Leading production is t̄t with **unpolarised** tops but strongly correlated spins | a genuinely bipartite, non-trivially correlated state |
| Weak interaction is left-handed → charged lepton carries **spin analysing power α = ±1** | the lepton is a perfect proxy for the parent top's spin |

The t̄t spin state is written as ρ = ¼(1⊗1 + Σᵢⱼ Cᵢⱼ σᵢ⊗σⱼ), and — this is the measurement hook — the [[spin-correlation-matrix]] entries follow directly from a differential cross section: **Cᵢⱼ = −9⟨cos θᵢ cos θ̄ⱼ⟩**, with the angles taken in each parent's rest frame against the helicity basis {k̂, r̂, n̂}. So *C* is not fitted, it is an average over observed lepton directions.

## Key claims

- **Entanglement marker.** Via the Peres partial-transpose separability criterion, |C₁₁ + C₂₂| − C₃₃ > 1 is a *sufficient* condition for entanglement — a generalisation of the Werner-state condition η > 1/3 to unequal Cᵢᵢ. It reads −C_kk − C_rr − C_nn > 1 at threshold (where C_kk + C_rr < 0) and C_kk + C_rr − C_nn > 1 at high p_T.
- **Entanglement is already in hand.** At Run 2's 139 fb⁻¹ the expected *statistical* significance is **>5σ at threshold for all three selections** and **5σ / 5σ / 4σ at high p_T** (weak / intermediate / strong). This confirms the earlier Afik & de Nova estimate.
- **Two entanglement regimes, different physics.** At threshold gg→t̄t gives an entangled spin-0 state (q̄q→t̄t gives spin-1 and is an irreducible background); at high p_T (m_t̄t ≫ m_t, θ ≈ π/2) angular-momentum conservation forces an entangled spin-1 state **regardless of production channel**.
- **CHSH reduces to two matrix entries.** With the optimal fixed axes in the m_t̄t ≫ m_t, θ = π/2 limit, the [[chsh-bell-inequality]] collapses to **√2|−C_rr + C_nn| ≤ 2**. The k̂ axis drops out — consistent with a massless particle's helicity being measured in the plane transverse to its motion. The paper notes the experiment is quantum optics with entangled photons "except for being characterised by a 10¹² times larger energy."
- **Bell violation is hard.** Fixed axes give √2|−C_rr + C_nn| = 2.12 ± 0.17 (weak selection) at 350 fb⁻¹, and only **1.7σ / 1.8σ / 1.0σ at 3 ab⁻¹**. Run 2 + Run 3 statistics are "not sufficient for a conclusive measure"; HL-LHC lands at **~2σ regardless of strategy or observable**.
- **The λ + λ′ observable is upward-biased.** The alternative CHSH form λ + λ′ ≤ 1 (λ, λ′ the two largest eigenvalues of CᵗC) uses each event both to pick the maximising axes and to evaluate the inequality, so fluctuations preferentially push the selected eigenvalues up — "a notoriously difficult quantity to evaluate". Their workaround is a hypothesis test: smear the measured *C* many times and compare the λ+λ′ distribution against a worst-case "classical" matrix diag(1/√2, 1/√2, −1/√2) which has λ+λ′ = 1 exactly. This yields 1.9σ / 2.1σ / 1.3σ at 3 ab⁻¹ — see [[profile-likelihood-ratio]] for how this differs from the collaborations' usual machinery.
- **Per-event axis optimisation makes things worse, not better.** Choosing optimal â, â′, b̂, b̂′ per phase-space point should maximise the signal, but it amplifies reconstruction systematics in m_t̄t and θ; the paper finds the fixed-axis method outperforms it.
- **Stronger cuts are self-defeating.** Across every table the "strong" selection has the largest central value and the worst significance — tighter cuts move deeper into the non-classical region but shrink statistics faster. That trade-off, not the observable, is what caps the Bell measurement.
- **Robust to NLO QCD.** Re-running at NLO with MadSpin for spin correlations and finite-width effects moves the test statistics at the **percent level**, so missing higher orders are sub-leading to statistical uncertainty.

## Notable data

| Quantity | Value |
|---|---|
| Collision energy / final state | √s = 13 TeV, pp → ℓ⁻ℓ⁺ν ν̄ b b̄ (dilepton, e and μ, same + different flavour) |
| Diagrams summed at LO | ~5,000 (non-, single-, and double-resonant, plus non-top diagrams with the same final state) |
| Entanglement cross sections | threshold 14 / 12 / 10 pb; high-p_T 1.9 / 1.6 / 0.9 pb (weak/intermediate/strong) |
| CHSH cross sections | 0.19 / 0.10 / 0.06 pb |
| Reconstruction efficiency | **12%** of parton-level t̄t events successfully reconstructed |
| Expected event yields (end of Run 3) | ~10⁴ / 5×10³ / 3×10³; ~10× more after HL-LHC |
| Selection cuts | ≥2 jets p_T > 25 GeV, \|η\| < 2.5, ≥1 b-tagged; exactly 2 opposite-charge isolated leptons p_T > 25 GeV, \|η\| < 2.5 |
| Z+jets veto (ee, μμ) | p_T^miss > 40 GeV and 20 < m_ℓℓ < 76 GeV or m_ℓℓ > 106 GeV |
| Parton-level CHSH values | 2.10 / 2.18 / 2.25 (weak/intermediate/strong) |
| Space-like separation | most pairs decay inside each other's light cone at threshold; **>90% space-like separated for m_t̄t > 800 GeV** |
| Simulated luminosities used | 35.9 fb⁻¹ (CMS cross-check), 139 fb⁻¹ (×5 experiments), 250 fb⁻¹ (NLO check), 350 fb⁻¹ (×14 experiments), 3 ab⁻¹ |

## Figures

All 9 figures cropped from arXiv:2110.10112v2 with
`tools/wiki-ingest-pdf --assets-only --prefix severi-2022`, one file per figure at
`raw/assets/severi-2022-figN.png`, and **all 9 read**. Plot-read values are marked `— read`.

| Fig | File | Shows | Recovered |
|---|---|---|---|
| 1 | `severi-2022-fig1.png` | The {C₁₁, C₂₂, C₃₃} tetrahedron: entangled region vs CHSH-violating region, split triplet/singlet | Axes each −1 to +1. The **entanglement region is a large inscribed body; the two CHSH regions are small caps near opposite vertices of the tetrahedron** — the paper's central asymmetry drawn in one picture, and the reason entanglement is a >5σ measurement while Bell stays ~2σ. Tetrahedron vertices are the pure singlet/triplet Bell states; proximity to a vertex = more spin correlation — read |
| 2 | `severi-2022-fig2.png` | Top spin vs emitted-lepton direction, angle φ, in the top rest frame | Schematic. The geometry behind spin-analysing power α = ±1 — the lepton direction *is* the spin proxy |
| 3 | `severi-2022-fig3.png` | pp → tt̄ in the CM frame with the helicity basis {k̂, r̂, n̂} and scattering angle θ; n̂ into the page | Schematic, with the defining equations above it: k̂ = top direction, r̂ = (p̂ − k̂cosθ)/sinθ, n̂ = k̂ × r̂. Frames reached by a ẑ boost to the tt̄ CM then a k̂ boost to each top's rest frame. Grounds [[helicity-basis]] |
| 4 | `severi-2022-fig4.png` | Eq. (18) `√2\|C_rr − C_nn\| > 2` vs Eq. (22) `C_rr² + C_nn² > 1` in the C_rr–C_nn plane | The two conditions coincide over the signal region 0.70 ≲ C_rr ≲ 0.90, −0.80 ≲ C_nn ≲ −0.60 — the linear Bell condition is as sensitive as the frame-independent bound — read |
| 5 | `severi-2022-fig5.png` | Selections in m_tt̄–θ space for detecting entanglement | **Two disjoint acceptance regions**, matching the paper's two entanglement regimes: a threshold region at low m_tt̄ (a band below ~400 GeV across all θ, widening to ~900 GeV at small θ) and a high-p_T region at m_tt̄ ≳ 700 GeV with θ ≳ 0.7 rad. Weak ⊃ Intermediate ⊃ Strong, differing only by narrow fringes — read |
| 6 | `severi-2022-fig6.png` | Selections in m_tt̄–θ plane for observing a CHSH violation | **Only the high-p_T corner survives**: θ ≳ 0.95 rad and m_tt̄ ≳ 800 GeV, a small fraction of Fig. 5's area, with the threshold region gone entirely. This is the statistics problem made visual — "sufficiently strong correlations are found only for top quarks at very high p_T, thereby drastically reducing the available statistics" — read |
| 7 | `severi-2022-fig7.png` | C_rr–C_nn plane: CHSH-violating region + 1σ ellipses for Weak / Intermediate / Strong cuts after HL-LHC | Central value ≈ (C_rr 0.85, C_nn −0.70); stronger cuts push deeper into the non-classical region but widen the ellipse — the sensitivity trade-off, drawn. Caption: C-matrix entries differ in unfolded statistical uncertainty **by up to a relative factor ~2** — read |
| 8 | `severi-2022-fig8.png` | Distribution of λ + λ′, Classical vs Reconstructed, weak selection | Classical peaks ≈ 1.10, Reconstructed ≈ 1.20, both spanning ≈ 0.8–1.6 with heavy overlap — the hypothesis test for λ+λ′ > 1 is separating two broad, overlapping distributions — read |
| 9 | `severi-2022-fig9.png` | Fraction of t and t̄ decays that are space-like separated vs m_tt̄ | ≈15% at 350 GeV, ≈80% by 700 GeV, ≈98% at 2 TeV — read |

The Fig. 4 page text restates the unfolding validation (iterations 3→6, bins 6→12, degradation
above ~10 iterations, SVD cross-check in RooUnfold) — **already on [[unfolding]]** from the
original text ingest, so nothing new there.

## Not extracted

- Nothing. All 9 figures read; no panel's content is locked in the image.
- `raw/2021-10-severi-quantum-tops-entanglement-bell.md` carries control characters; plain
  `grep` returns zero matches on it. Use `tools/wiki-search` (passes `-a`) or `grep -a`.

## Not extracted

- Figs 1–3, 5–6 cropped but unread. **(gap)**
- `raw/2021-10-severi-quantum-tops-entanglement-bell.md` carries control characters; plain
  `grep` returns zero matches on it. Use `tools/wiki-search` (passes `-a`) or `grep -a`.

## The analysis chain

1. **Generation** — MadGraph5_aMC@NLO at LO in the SM; no kinematic cuts except m_ℓℓ > 5 GeV for same-flavour pairs (keeps γ*→ℓℓ infrared safe) and lepton p_T > 10 GeV. Rate normalised to a measured pp → ℓℓννbb cross section.
2. **Shower/hadronisation** — Pythia 8.
3. **Detector** — Delphes with an ATLAS setup ([[fast-detector-simulation]]); trigger, detector and reconstruction all fast-simulated.
4. **Backgrounds** — only irreducible ones modelled. t̄tV, diboson, lepton misidentification (a few percent, per the collaborations) and Z+jets (percent level after cuts) are **neglected**.
5. **Neutrino reconstruction** — b momenta and missing energy smeared to reconstructed-vs-true distributions, then the t̄t → ℓℓννbb kinematics solved; each solution weighted by the SM likelihood of producing a neutrino at that energy; smallest-m_t̄t solution taken when degenerate. **100 smearings × 2 b-jet-to-jet assignments per event**, best-weight assignment kept, final p_ν as a weighted average.
6. **[[unfolding]]** — cos θᵢ cos θ̄ⱼ distributions unfolded with iterative Bayesian unfolding in RooUnfold; bin-to-bin correlations induced by unfolding propagated into the uncertainty on *C*.
7. **Validation** — iterations varied 3→6, bins 6→12, results stable; degrades above ~10 iterations as expected (iterative Bayesian → unregularised matrix inversion in the limit). Cross-checked with SVD unfolding, bins 6→12, k = 3→5. At 35.9 fb⁻¹ with [[cms-experiment]]'s cuts, their unfolded statistical uncertainties match CMS's published ones.

## Automation surface

- **Already automated (per the source):** the entire chain above is off-the-shelf and scriptable — MadGraph5_aMC@NLO → Pythia 8 → Delphes → RooUnfold, with MadSpin for the NLO spin-correlation check. Neutrino reconstruction is an explicit weighted algorithm (100 smearings × 2 assignments), not a human judgement. The Bell hypothesis test is itself a resampling loop over smeared *C* matrices.
- **Described as laborious or bottlenecked:** the paper's own framing is that *unfolding* is the sensitivity killer — "the need to compare with theoretical expectations at unfolded level introduces a significant degradation of the naively estimated sensitivity just based on the sheer statistics." Validating it took a manual sweep over two methods × bin counts × regularisation parameters. **Systematic uncertainties are declared out of scope** ("whose evaluation goes beyond the scope of this study") — the single largest piece of unfinished work in the paper.
- **A dense, cheap knob space *(inference)*:** three cut selections × two unfolding methods × iterations 3–6 × bins 6–12 × SVD k 3–5 × per-event vs fixed axes × two test statistics, each evaluated by re-running a simulation pipeline. This is a far better testbed for an automated analysis agent than a 2,600-systematic collaboration combination: the ground truth is known (parton level), the loop is fast, and the paper already publishes the answers for several points in that grid. See [[ml-in-hep-analysis]].
- **No ML mentioned anywhere.** The paper contains no classifier, no neural network, no BDT — b-tagging inside Delphes aside. In a phase-space corner where the limiting problem is extracting a 3×3 matrix from a 12%-efficiency reconstruction, ML is conspicuously absent *(inference)*.
- **Machine-accessible artefacts:** none. No HEPData record, no Zenodo deposit, no code link — everything is described in prose, and reproduction means rebuilding the pipeline from the paper's text. Weaker than [[atlas-higgs-run2-combination-2022]], which at least has [[hepdata]].

## Loopholes the paper concedes

- **Free choice / measurement-setting:** no outside intervention is possible on a t̄t system; the authors argue the final-state lepton directions play the role of a random axis choice.
- **Locality:** decays are microscopically close; causal independence holds only statistically, and only at high m_t̄t (>90% above 800 GeV) — which is *also* the only region where CHSH is violable. The two requirements happen to point the same way.
- **Detection / fair sampling:** one observes only ℓ⁻ℓ⁺bb̄ + E_miss — tops may not even be present; and with 12% efficiency one must assume the recorded events represent the bulk without bias.

## Contradictions / tensions

- **Opposite uncertainty regime from the wiki's other physics source.** Every number here is **statistical only**, with systematics explicitly deferred; [[atlas-higgs-run2-combination-2022]] is systematics-dominated for its best-measured parameters. Both are correct in context — a phenomenology projection versus a mature combination — but the wiki cannot treat "systematics dominate HEP precision" as universal. See [[systematic-uncertainty-dominance]].
- **Directly contradicts earlier Bell projections.** "At variance with previous estimates, testing Bell inequalities will be challenging even in the high luminosity LHC run" — the disagreement with Fabbrichesi, Floreanini & Panizzo (PRL 127, 161801) is traced to the λ+λ′ bias and to unfolding degradation, not to a physics disagreement. The authors nonetheless reproduce that paper's test statistic and get consistent results with their own method.
- **A 5σ claim resting on neglected backgrounds.** t̄tV, diboson, fakes and Z+jets are dropped as "a few percent" on the authority of the collaborations' own papers. For the entanglement measurement (margins of 0.31–0.42 over the threshold of 1) this is likely safe; for a 1.7σ Bell result it is load-bearing *(inference)*.

## Open questions

- What do real systematic uncertainties do to the >5σ entanglement claim? The paper says "barring unexpected effects from systematic uncertainties" and stops.
- Would semi-leptonic final states (one hadronic top) recover the statistics the high-p_T Bell region lacks? Raised in the conclusions, not studied.
- Was the entanglement measurement actually made? The paper is a 2022 projection over an already-recorded Run 2 dataset — ATLAS and CMS results would settle it *(gap: no experimental follow-up source in the wiki)*.
- Can unfolding-free inference (e.g. comparing at reconstructed level, or simulation-based inference) recover the sensitivity that unfolding destroys? *(inference — the paper does not raise this)*

## Related
[[top-quark]] · [[lhc]] · [[cms-experiment]] · [[atlas-experiment]] · [[standard-model]] · [[quantum-entanglement-in-collider-events]] · [[chsh-bell-inequality]] · [[spin-correlation-matrix]] · [[unfolding]] · [[fast-detector-simulation]] · [[monte-carlo-generator-stack]] · [[profile-likelihood-ratio]] · [[systematic-uncertainty-dominance]] · [[ml-in-hep-analysis]] · [[atlas-higgs-run2-combination-2022]]
