---
title: "Afik & Muñoz de Nova: Entanglement and quantum tomography with top quarks at the LHC (2021)"
type: source
tags: [hep, top-quark, entanglement, quantum-information, quantum-tomography, phenomenology, theory]
created: 2026-09-08
updated: 2026-09-15
author: Yoav Afik (CERN), Juan Ramón Muñoz de Nova (Universidad Complutense de Madrid)
published: 2021-09-03, EPJ Plus 136:907 (arXiv v1 2020-03-04, v2 2021-01-27, v3 2021-09-06)
url: https://link.springer.com/article/10.1140/epjp/s13360-021-01902-1
raw: raw/2021-09-afik-munoz-de-nova-tops-entanglement-quantum-tomography.md
assets: afik-2021
confidence: high
---

# Afik & Muñoz de Nova, Entanglement and quantum tomography with top quarks (2021)

**One-line:** The origin paper of the collider-quantum-information programme — it defines the observable **D = tr[C]/3 < −1/3** that every later t̄t entanglement result in this wiki reduces to, shows it is measurable from a *single* angular distribution, and adds a [[quantum-tomography]] protocol that nothing downstream has implemented.

Two authors, analytic LO QCD, no analysis chain: this is a theory proposal, not a simulated analysis. It is upstream of [[severi-quantum-tops-entanglement-2022]] (which calls it "the earlier Afik & de Nova estimate" and confirms it) and, through that lineage, of the t̄t benchmark in [[evenet-foundation-model-2026]] and [[evenet-tt2l-qc-study-code-2026]].

## Key claims

- **One observable, one distribution.** With **D ≡ tr[C]/3**, the dilepton opening angle obeys (1/σ) dσ/dcos φ = ½(1 − D cos φ), where φ is the angle between the two lepton directions taken **each in its own parent's rest frame**. So D is read off one 1-D histogram, and **D < −1/3 implies entanglement**. Concurrence follows immediately: C[ρ] = max(−1 − 3D, 0)/2.
- **The criterion is general, not LO-specific.** D < −1/3 is equivalent to tr[C] < −1, derived from Peres-Horodecki as a *sufficient* condition for entanglement with **no assumption on the form of ρ** — so it survives to arbitrary order in perturbation theory even though the paper's numbers are LO. The authors read it as a violated Cauchy–Schwarz inequality: classically |⟨σ·σ̄⟩| ≤ 1.
- **Gluon fusion at threshold is the entanglement source.** gg → t̄t at β = 0 produces the **spin singlet** (Ψ₀ = (|↑↓⟩ − |↓↑⟩)/√2), maximally entangled and *rotationally invariant* — which is exactly why it survives the average over top directions. q̄q → t̄t at threshold gives the separable mixture ½(|↑↑⟩⟨↑↑| + |↓↓⟩⟨↓↓|) along the beam. LHC gg dominance is therefore a precondition for the measurement.
- **A second entangled corner exists at very high energy**: both gg and q̄q converge to the maximally entangled triplet (|↑↓⟩ + |↓↑⟩)/√2 as orbital angular momentum dominates over spin. This is the region [[severi-quantum-tops-entanglement-2022]] later develops as "high p_T" and the only one where [[chsh-bell-inequality]] can fire.
- **The angular average is what makes detection non-trivial.** Entanglement is present over most of the (M_t̄t, Θ) plane, but averaging over Θ destroys it above a critical mass. Hence the mass cut — and hence the paper's most quoted negative datum: CMS measured **D = −0.237 ± 0.011** with no mass restriction, i.e. above −1/3, showing nothing. *Selection is the measurement.*
- **Quantum tomography needs only 2–4 numbers** — see [[quantum-tomography]] — provided they are measured in the **fixed beam basis**, not the co-moving [[helicity-basis]].
- **5σ is available in Run 2 data.** With M_t̄t ∈ [2m_t, 450 GeV] and 139 fb⁻¹, ~5×10⁴ events survive; entanglement reaches 5σ if the relative uncertainty on D is ≤ 6%. CMS's existing 4.6% (full phase space) already clears that bar.

## Notable data

| Quantity | Value |
|---|---|
| Collision energy / final state | √s = 13 TeV, pp → t̄t → ℓ⁺ℓ⁻ + b b̄ + ν ν̄ (dilepton) |
| t̄t threshold | M_t̄t = 2m_t ≈ **346 GeV** |
| Critical mass, angle-averaged gg state | β_c ≈ 0.632 → **M_c ≈ 2.58 m_t ≈ 446 GeV** (above it, ρ_Ω is separable) |
| Proposed selection | **M_t̄t ∈ [2m_t, 450 GeV]** |
| Expected yield at 139 fb⁻¹ | **~5 × 10⁴** events, incl. efficiency and acceptance (taken from an ATLAS measurement) |
| Uncertainty budget for 5σ | ΔD/D ≤ **6%** at that cut |
| CMS reference measurement | **D = −0.237 ± 0.011** (4.6%), no mass cut → *no* entanglement |
| Tomography parameters | **2** (symmetry + LO) / **4** (symmetry) / **15** (no assumption) |
| gg sign crossover | C_⊥^gg changes sign only at β_δ ≈ 0.970 |
| PDF set | NNPDF30LO, cross-checked against CT10 and MSTW 2008 |
| Top lifetime hierarchy | decay ~10⁻²⁵ s ≪ hadronisation ~10⁻²³ s ≪ spin decorrelation ~10⁻²¹ s |

## Figures

All 5 figures cropped from arXiv:2003.02280v3 with
`tools/wiki-ingest-pdf --assets-only --prefix afik-2021`, one file per figure at
`raw/assets/afik-2021-figN.png`, and **all 5 read**. Plot-read values are marked `— read`.

| Fig | File | Shows | Recovered |
|---|---|---|---|
| 1 | `afik-2021-fig1.png` | Representative LO diagrams for tt̄ production: gg t-channel, gg s-channel, qq̄ annihilation | Schematic — the three production channels whose spin states Figs 3–4 then separate |
| 2 | `afik-2021-fig2.png` | The two orthonormal bases in the CM frame — left: helicity {k̂, r̂, n̂}; right: beam {x̂, ŷ, ẑ} | Schematic, both drawn against the beam axis p̂ and scattering angle Θ. The basis pair [[helicity-basis]] contrasts |
| 3 | `afik-2021-fig3.png` | Concurrence vs M_tt̄ (350–1000 GeV) and 2Θ/π (0–1), four panels, with separability/entanglement boundaries as black contours | **The two entangled regions, and why only one is usable.** (a) gg→tt̄: concurrence ≈1.0 in a narrow threshold band at M_tt̄ ≈ 350–400 across all angles, plus a weaker high-mass/large-Θ corner (~0.4–0.5), separated by a wide separable zone. (b) qq̄→tt̄: **no threshold entanglement at all** — only a gradual rise to ~0.7–0.8 at high M and large Θ. (c) LHC pp at 13 TeV, the mixture: threshold band ~0.6–0.7, corner ~0.4. (d) dσ/dM_tt̄dΘ peaks (~0.8 pb/GeV·rad) at low M_tt̄ and large Θ — i.e. **the cross-section maximum sits inside the threshold entangled region**, which is what makes threshold the statistically accessible regime — read |
| 4 | `afik-2021-fig4.png` | Spin correlations and concurrence vs M_tt̄, four panels | (a) C_⊥ (blue) −0.85 → −0.04 and C_z (green) −0.60 → +0.24 over 350→1000 GeV, with insets for the qq̄ and gg states. (b) concurrence vanishing at M_tt̄ ≈ 422 (blue) and ≈ 447 GeV (red dashed), marked by vertical lines. (c) C_i curves against the D = −1/3 line, crossing at M_tt̄ ≈ 555 GeV. (d) concurrence falling from 0.67 at threshold to **exactly zero above ≈ 555 GeV**, with an inset showing σ rising 0 → ~430 pb and ~300 pb of it below that boundary — read |
| 5 | `afik-2021-fig5.png` | Left: significance n_Δ vs assumed \|ΔD/D\| and M_tt̄. Right: D vs the window [2m_t, M_tt̄], LO analytic vs MadGraph+MadSpin, with the D = −1/3 line | **The origin of the D = −1/3 threshold this wiki cites.** Right panel: D rises from ≈ −0.77 (LO) / −0.73 (MG+MS) at 350 GeV to ≈ −0.26 / −0.25 at 1 TeV, crossing −1/3 at **M_tt̄ ≈ 555 GeV (LO)**, slightly lower for MG+MS — so entanglement requires the mass window to stay below ~550 GeV. Left panel: reaching 5σ needs a relative uncertainty on D better than ≈13% at 350 GeV, tightening as the window widens, with no significance available beyond ≈555 GeV — read |

## Not extracted

- Nothing. All 5 figures read.

## Not extracted

- All 5 figures cropped but unread; captions not yet transcribed into this table. **(gap)**

## Concepts
[[quantum-entanglement-in-collider-events]] · [[quantum-tomography]] · [[spin-correlation-matrix]] · [[helicity-basis]] · [[chsh-bell-inequality]] · [[unfolding]]

## Entities
[[top-quark]] · [[lhc]] · [[cms-experiment]] · [[atlas-experiment]] · [[cern]] · [[monte-carlo-generator-stack]] · [[standard-model]]

## The calculation, in one column

Analytic throughout, with two appendices doing the work:

1. **LO production spin density matrix** R^I(M_t̄t, k̂) for I = q̄q, gg, in the [[helicity-basis]]. At LO only **5** coefficients are non-zero: Ã, C̃_kk, C̃_nn, C̃_rr, C̃_kr — polarisations vanish and C̃_nr = C̃_nk = 0.
2. **Combine channels** by PDF luminosity functions L^I(M_t̄t), computed with NNPDF30LO.
3. **Average over the top direction** (Appendix C) into the fixed beam basis, where rotational symmetry about the beam leaves only C_⊥ = C_x = C_y and C_z.
4. **Integrate over the mass window** [2m_t, M_t̄t] to get the total state ρ(M_t̄t) whose entanglement is tested by δ ≡ −C_z + 2|C_⊥| − 1 > 0, equivalently D < −1/3.
5. **Validate numerically** with MadGraph + MadSpin (see [[monte-carlo-generator-stack]]), which reproduces the analytic D(M_t̄t) curve.

No detector simulation, no [[unfolding]], no background estimate — all explicitly out of scope.

## The notation collision worth knowing about

Two different quantities in this wiki are called **D**:

| Symbol | Definition | Entangled when | Used by |
|---|---|---|---|
| **D** (this source; the collaborations' convention) | tr[C]/3 | **D < −1/3** | this source |
| **D** (EveNet's benchmark) | \|C_kk + C_rr\| − C_nn | **D > 1** | [[evenet-foundation-model-2026]], [[evenet-tt2l-qc-study-code-2026]] |

The second is this paper's **Δ ≡ −C_nn + \|C_kk + C_rr\| − 1**, shifted by one. In the threshold region where C_kk + C_rr < 0, tr[C] = −(1 + Δ), so the two are related by **D_this = −D_EveNet/3**, and the two thresholds (−1/3 and 1) are the same statement *(inference — arithmetic from the two published definitions; neither source states the relation)*. Outside that sign regime they are genuinely different observables. Do not compare a "ΔD = 1.6%" from the 2026 papers with a "ΔD/D ≤ 6%" here without converting.

## Contradictions / tensions

- **Basis: this source says the field's default basis is the wrong one for tomography.** The [[helicity-basis]] is *co-moving* — its triad rotates with the top direction event by event — so it cannot represent a state that has already been averaged over top directions. The paper's tomography and its entanglement criterion δ are therefore built in the **fixed beam basis** {x̂, ŷ, ẑ = p̂}. Every other source in this wiki — [[severi-quantum-tops-entanglement-2022]], [[evenet-foundation-model-2026]], [[evenet-tt2l-qc-study-code-2026]] — measures C in the helicity basis and never raises the objection. The two are reconciled for the *entanglement* claim, because tr[C] is basis-invariant and the criterion here uses only the trace; they are **not** reconciled for the tomography claim, which needs the individual entries. Recorded on [[helicity-basis]] and [[quantum-tomography]].
- **Bell-test optimism.** This paper cites no CHSH projection of its own, but its lineage (Fabbrichesi et al.) is the optimistic side of the dispute that [[severi-quantum-tops-entanglement-2022]] later argues against. This source is not itself a party to that contradiction — it makes no Bell claim.
- **A positivity constraint the downstream pipeline drops.** The tomography protocol here requires a maximum-likelihood estimation enforcing ρ ⪰ 0. [[evenet-tt2l-qc-study-code-2026]] reconstructs all 15 parameters and builds ρ with no such constraint. See [[quantum-tomography]].

## Automation surface

- **Already automated (per the source):** essentially nothing beyond the numerics. PDF luminosity functions are evaluated numerically from NNPDF30LO; **MadGraph + MadSpin** validate the analytic D curve. That is the whole computational content — the rest is pen-and-paper QCD.
- **Described as laborious or bottlenecked:** nothing, because everything expensive is declared out of scope — background estimation, detector effects, higher orders, systematic uncertainties. The paper's own yield estimate (~5×10⁴ events) is *borrowed from an existing ATLAS measurement* rather than simulated.
- **Machine-accessible artefacts:** **none.** Data availability reads "available upon reasonable request". No HEPData record, no code, no Zenodo. Weaker even than [[severi-quantum-tops-entanglement-2022]], which at least publishes its pipeline in prose. See [[hepdata]].
- **What it contributes to the methods half anyway *(inference)*:** it defines the **target function** of every pipeline downstream of it. One scalar, one cut, one angular distribution — an objective an agent can optimise against and a criterion (D < −1/3) that is a literal inequality rather than a fit result. The 2026 ML work spends a foundation model to reduce ΔD; this paper is where ΔD acquired its meaning.
- **And it names an ML-shaped step that nobody downstream performs *(inference)*:** the positivity-constrained maximum-likelihood estimation over the 15 tomography parameters. That is a small constrained-optimisation problem with a known feasible set (the set of physical density matrices) — automatable, checkable, and absent from every released implementation in this wiki.
- **A cheap knob space, but a shallow one:** the only free choice here is the upper mass cut, and the paper effectively publishes the full response curve (n_Δ as a function of cut and ΔD/D). Contrast the dense grid in [[severi-quantum-tops-entanglement-2022]]. As an agentic benchmark this source offers a *ground-truth analytic answer* rather than a search space — which makes it useful for validating a pipeline, not for exercising one.

## Open questions

- **Has anyone actually done the tomography?** The protocol is the paper's second main result and no source in this wiki implements it — [[evenet-tt2l-qc-study-code-2026]] computes all 15 parameters but in the wrong basis for the angular-averaged state and without the positivity constraint *(gap)*.
- **Does the beam-basis objection matter in practice?** If the downstream measurements are only ever quoting trace-level entanglement markers, the basis is irrelevant; if anyone quotes a reconstructed ρ, it is not. No source addresses this *(gap)*.
- Was the measurement made? Same standing gap as [[severi-quantum-tops-entanglement-2022]]: this is a 2020–2021 proposal over an already-recorded dataset, and the wiki holds no experimental follow-up *(gap)*.
- What do NLO corrections do to M_c ≈ 446 GeV? The authors assert "quantitative corrections only" and do not compute them.
- The paper proposes extending the programme to **W± and Z⁰** (qutrits) and to an e⁺e⁻ **FCC** with controllable initial-state spin. Neither is developed *(gap — no source in the wiki on either)*.

## Related
[[quantum-entanglement-in-collider-events]] · [[quantum-tomography]] · [[spin-correlation-matrix]] · [[helicity-basis]] · [[chsh-bell-inequality]] · [[top-quark]] · [[lhc]] · [[cms-experiment]] · [[monte-carlo-generator-stack]] · [[severi-quantum-tops-entanglement-2022]] · [[evenet-foundation-model-2026]] · [[evenet-tt2l-qc-study-code-2026]] · [[ml-in-hep-analysis]] · [[hepdata]]
