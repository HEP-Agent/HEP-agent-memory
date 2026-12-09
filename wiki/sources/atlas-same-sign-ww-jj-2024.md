---
title: "ATLAS: Same-sign W±W±jj — measurement, aQGC limits and an H±± search (2024)"
type: source
tags: [hep, atlas, vector-boson-scattering, electroweak, measurement, differential, unfolding, eft, aqgc, bsm-search, georgi-machacek, hepdata, rivet]
created: 2026-09-28
updated: 2026-11-30
author: The ATLAS Collaboration
published: 2023-12-01 (arXiv v1); v2 2024-04-11; JHEP 04 (2024) 026
url: https://arxiv.org/abs/2312.00420
raw: raw/2024-04-atlas-same-sign-ww-jj.md
assets: atlas-ssww-2024
data: https://doi.org/10.17182/hepdata.141650 (INSPIRE 2729396; 30 tables + Rivet routine)
confidence: high
---

# ATLAS, same-sign W±W±jj at 13 TeV (2024)

**One-line:** The full-Run-2 ATLAS measurement of same-sign W-pair production with two forward jets. It is the wiki's first [[vector-boson-scattering]] source, and one likelihood machinery produces three kinds of result: a fiducial and differential SM measurement, dimension-8 [[effective-field-theory]] limits, and a resonance search for a doubly charged Higgs in the [[georgi-machacek-model]].

139 fb⁻¹, √s = 13 TeV, final state ℓ±ℓ±νν jj (ℓ = e, μ). Every result is built from the same signal region (SR), two control regions (CRs) and a [[profile-likelihood-ratio]] fit. Only the fitted observable changes: m_jj for the cross section, m_ℓℓ for the EFT, and m_T for the H±±.

## Why this source matters to this wiki

1. **One selection, three result types.** The measurement, the EFT interpretation and the BSM search share one event selection, one background model and one nuisance set. It is the clearest case in the wiki of the analysis workflow's reusable core, with the "science" swapped out as a choice of fit observable and signal template. That modularity is what an automated analysis pipeline would have to reproduce *(inference)*.
2. **One fluctuation, seen three times.** An upward fluctuation near m_ℓℓ ≈ 400 GeV / m_T ≈ 300–400 GeV shows up three ways: as the worst-described differential distribution (m_T, p = 0.043), as excluded-zero islands in four EFT coefficients at low clipping scale, and as a 3.3σ local / 2.5σ global H±± excess at 450 GeV. The paper states these links in prose. It is the wiki's best worked example of why [[look-elsewhere-effect|global significance]] and cross-interpretation consistency matter.
3. **The wiki's second [[unfolding]] method.** Likelihood unfolding with **no regularisation** is the counterpart to the RooUnfold/iterative unfolding in the tt̄ quantum-correlation line ([[evenet-tt2l-qc-study-code-2026]]).
4. **Statistics-dominated.** The data-statistical uncertainty is 7.4% against 6.4% for everything else (Table 4). That makes it a fourth regime for [[systematic-uncertainty-dominance]]. At the HL-LHC this channel gains from luminosity alone (inference).

## The physics

W±W±jj has the **largest EW-to-QCD production ratio of any VBS diboson final state**: gg- and qg-initiated diagrams are absent at LO, and qq̄ annihilation is suppressed. The ratio is "of order five" in the fiducial region. The s-channel triple-gauge diagrams are forbidden in the SM (Fig. 1a, 1d), so the channel is unusually sensitive to the quartic WWWW vertex (Fig. 1c). The same forbidden s-channel slot (Fig. 1d) is where a doubly charged scalar would appear.

EW non-VBS diagrams (Fig. 2) cannot be separated from VBS gauge-invariantly and count as signal. Triboson WWW is separable and is suppressed by the m_jj cut.

Signal is split into three coupling orders, each generated separately: **EW O(α⁶), interference O(α⁵α_s), QCD O(α⁴α_s²)**. Expected SR purity: EW 52%, QCD 5.4%, Int 1.7% (p.11).

## Selection (Table 2)

| Requirement | SR | Low-m_jj CR | WZ CR |
|---|---|---|---|
| Leptons | 2 same-sign, p_T > 27 GeV; e \|η\| < 2.47 (1.37 in ee); μ \|η\| < 2.5 | same | + exactly 1 more, p_T > 15 GeV; m_ℓℓℓ > 106 GeV |
| Jets | leading/subleading p_T > 65/35 GeV, \|η\| < 4.5 | same | same |
| m_ℓℓ, E_T^miss | > 20 GeV, > 30 GeV | same | same |
| Z→ee veto (charge misID) | \|m_ee − m_Z\| > 15 GeV | same | — |
| b-jet veto | none with p_T > 20 GeV, \|η\| < 2.5 (DL1r 85% WP) | same | same |
| m_jj | > 500 GeV | 200–500 GeV | > 200 GeV |
| \|Δy_jj\| | > 2 | > 2 | > 2 |

A third-lepton veto also rejects events in which a baseline lepton removed by overlap removal would form a Z with a signal lepton. The fiducial region (§7.1) mirrors the SR at particle level: dressed leptons (ΔR < 0.1), τ from W vetoed, jets clustered with electrons, and ghost-matched b-veto.

**Changes vs the 36 fb⁻¹ ATLAS observation:** improved baseline signal modelling, tighter extra-lepton veto, a **BDT electron charge selector**, a **data-driven m_jj reweighting of the WZ background**, and an updated non-prompt estimate.

## Backgrounds

| Background | SR share | Method | Uncertainty |
|---|---|---|---|
| WZ/γ* (mostly QCD) | 22% | MC with an m_jj shape **reweighted to data** in the WZ CR with a centrality cut ξ_WZ > 0.4 (EW WZ fraction 13%→5%); normalisation floats (μ_WZ^QCD) | reweighting 10% at 200 GeV → 70% at 3 TeV |
| Non-prompt leptons | 12% | data-driven fake factors from a dijet-like sample, binned in p_T (and η for e) | 10–40% on the factors |
| e charge misID | 2.3% (ee), 1.4% (eμ) | OS data × MC misID probability | up to 40% |
| Conversions (ℓγjj) | 2.4% | Vγ MC | 40% norm |
| Other prompt (ZZ, VVV, tt̄V, tZq) | 1.6% | MC | 20–30% norm |

The m_jj reweighting factor runs from 1.2 at 200 GeV to ~0.3 at 3 TeV, and the fitted **μ_WZ^QCD = 0.67 ± 0.07** (quadrature of the quoted components). QCD WZjj at high m_jj is heavily overpredicted by Sherpa 2.2.2. The paper notes that this agrees with ATLAS's EW WZjj observation.

Double-parton scattering was checked and found negligible. Pile-up jets in the tagging pair affect ~0.5% of signal events.

## Results

### Yields (Table 3 pre-fit / Table 5 post-fit, SR combined)

| | EW | QCD | Int | WZ QCD | WZ EW | Non-prompt | Vγ | Charge misID | Other | Total | **Data** |
|---|---|---|---|---|---|---|---|---|---|---|---|
| pre-fit | 235 ± 5 | 24 ± 7 | 7.6 ± 1.6 | 83 ± 9 | 14.9 ± 1.2 | 56 ± 12 | 11 ± 5 | 10 ± 4 | 7.1 ± 2.8 | 448 ± 20 | **475** |
| post-fit | 277 ± 26 | 27 ± 8 | 8.2 ± 1.7 | 56 ± 6 | 14.9 ± 1.2 | 55 ± 9 | 13 ± 5 | 11 ± 4 | 6.8 ± 2.1 | 468 ± 21 | **475** |

### Fiducial cross sections (Table 6, §7.3)

| | Measured [fb] | MG5_aMC+Herwig7 (nominal) | Sherpa ⊗ NLO EW |
|---|---|---|---|
| EW | **2.92 ± 0.22 (stat) ± 0.13 (mod) ± 0.12 (exp) ± 0.06 (lumi)** | 2.53 ± 0.04 (PDF) +0.22/−0.19 (scale) | 2.10 +0.34/−0.23 |
| EW+Int+QCD | **3.38 ± 0.22 ± 0.11 ± 0.14 ± 0.06** | 2.92 ± 0.05 +0.34/−0.27 | 2.54 +0.50/−0.33 |

μ_sig^EW = 1.15 ± 0.09 (stat) ± 0.05 (mod) ± 0.05 (exp) ± 0.02 (lumi). **Every prediction undershoots.** The one with the most complete theory (NLO EW) undershoots most, because NLO EW corrections lower the prediction by ~15%. Powheg (NLO QCD, VBS approximation) gives 2.64 fb, 5% above LO, which the authors attribute to its fixed scale μ = m_W. The LO scale variation is exactly zero for the EW signal (no α_s at matrix-element level), so the quoted MG5 scale band understates theory uncertainty. The analysis compensates by taking the Sherpa–MG5 difference as an uncertainty.

The paper calls these "the most precise fiducial cross section measurements of W±W±jj production to date".

### Uncertainty budget on σ_EW (Table 4)

| Group | Impact |
|---|---|
| **Data statistical** | **7.4%** |
| Experimental (total) | 4.6% — non-prompt 3.4%, JES/JER 1.9%, luminosity 1.9%, charge misID 1.0% |
| Modelling (total) | 4.5% — QCD W±W±jj shower/scale/PDF 2.6%, EW QCD-corrections 1.9%, **model statistical 1.8%**, WZ reweighting 1.5% |
| Total | 9.8% |

### Differential cross sections (Figs 5, 6; Table 7; HEPData Tables 1–10)

Five observables: m_ℓℓ, m_T, m_jj, N_gap-jets, ξ_j3 (Zeppenfeld centrality of the third jet). Each is unfolded in its own fit (§7.2). Bins are chosen for roughly equal expected significance, and the unfolding has **no regularisation**. Bin-to-bin correlation matrices are on HEPData (Tables 11–20).

| Variable | EW χ²/N_dof | p | Inclusive χ²/N_dof | p |
|---|---|---|---|---|
| m_ℓℓ | 4.5/6 | 0.605 | 7.34/6 | 0.291 |
| **m_T** | **13.0/6** | **0.043** | **16.33/6** | **0.012** |
| m_jj | 7.6/6 | 0.266 | 8.67/6 | 0.193 |
| N_gap | 2.5/2 | 0.282 | 2.53/2 | 0.282 |
| ξ_j3 | 4.2/5 | 0.517 | 4.93/5 | 0.424 |

χ² are vs MG5_aMC+Herwig7, **ignoring MC uncertainty**. The m_T failure has a specific shape (per HEPData Table 2, EW, fb/10 GeV):

| m_T bin [GeV] | Data | MG5+H7 | Pred/Data |
|---|---|---|---|
| 170–210 | 0.056 (stat +0.035/−0.032) | 0.116 | 2.05 |
| 210–250 | 0.130 (+0.036/−0.034) | 0.092 | 0.71 |
| 310–410 | 0.065 (+0.011/−0.011) | 0.034 | 0.52 |

m_jj also shows a deficit–surplus pattern: 500–1000 GeV data 0.316 vs 0.199 fb/100 GeV (Pred/Data 0.63), then 1000–1300 GeV 0.106 vs 0.147 (per HEPData Table 3).

## EFT interpretation (§8)

Eboli-basis **dimension-8** operators that affect WWWW: O_S0,1,2 (with f_S0 = f_S2 ≡ f_S02, Hermitian conjugates), O_M0,1,7, O_T0,1,2. Fit observable: reconstructed m_ℓℓ in SR + low-m_jj CR + WZ CR. Templates come from **separate SM / interference / quadratic / cross-term samples**, which avoids per-event matrix-element reweighting. EFT effects on EW WZjj are included (without the SM–EFT interference for M7). Confidence intervals come from Wilks' theorem, cross-checked with pseudo-experiments. Unitarisation is by **clipping** at M_cut on parton-level m_VV, and unitarity bounds follow the cited unitarity-bound reference ("Ref. [99]" in the paper).

**95% CL, no clipping (Table 8), TeV⁻⁴:**

| Coeff. | Expected | Observed | Obs. at unitarity-bound crossing |
|---|---|---|---|
| f_M0/Λ⁴ | [−3.9, 3.8] | [−4.1, 4.1] | −140 at 0.7 TeV, 117 at 0.8 TeV |
| f_M1/Λ⁴ | [−6.3, 6.6] | [−6.8, 7.0] | −45 at 1.4 TeV, 54 at 1.3 TeV |
| f_M7/Λ⁴ | [−9.3, 8.8] | [−9.8, 9.5] | −39 at 1.7 TeV, 42 at 1.7 TeV |
| f_S02/Λ⁴ | [−5.5, 5.7] | [−5.9, 5.9] | — (no crossing above 0.6 TeV) |
| f_S1/Λ⁴ | [−22.0, 22.5] | [−23.5, 23.6] | — |
| f_T0/Λ⁴ | [−0.34, 0.34] | [−0.36, 0.36] | −7.4 at 1.0 TeV, 12.4 at 0.9 TeV |
| f_T1/Λ⁴ | [−0.158, 0.174] | [−0.174, 0.186] | −0.38 at 2.5 TeV, 0.49 at 2.4 TeV |
| f_T2/Λ⁴ | [−0.56, 0.70] | [−0.63, 0.74] | — |

- **Clipping costs one to two orders of magnitude.** Observed f_T0 goes from ±0.36 unclipped to [−7.5, 8.0] at M_cut = 1 TeV (per HEPData Table 26). Systematics weaken limits by up to 10%.
- **Zero is excluded at low M_cut** for f_M0, f_S02, f_S1 and f_T0. The observed interval splits into two, with an inner hole around zero: at M_cut = 0.7 TeV f_M0 is excluded in [−39.1, 24.3] and allowed out to [−150.9, 135.4] (per HEPData Table 21, "observed inner" columns). The paper's explanation is that the clipped EFT shape peaks near m_ℓℓ ≈ 400 GeV, where the data fluctuate upward. **This is not presented as evidence for new physics**, and it disappears by M_cut ≈ 1 TeV.
- 2D limits (Figs 9, 10). S02–S1 predicted yields are ~100% correlated, so only a band is constrained. M0–M1 and M1–M7 are anti-correlated. The 2D limits improve on the 36 fb⁻¹ ATLAS WW+WZ combination, except M1–M7, which the authors attribute to the missing WZ cross-term.
- The EFT SM sample (scale = ½Σm_T) yields **~20% less** SR signal than the cross-section sample (custom scale √(p_T^j1 p_T^j2)), and 40% less in the top m_ℓℓ bin. The difference is **assigned as an uncertainty**.
- Limits are "competitive" with CMS's 137 fb⁻¹ result (cited, not in the wiki).

## H±± search in the Georgi–Machacek model (§9)

VBF H5±± → W±W±, H5plane benchmark, narrow width (Γ/m < 5%), 23 mass points 200–3000 GeV, sin θ_H = 0.5 (≤ 800 GeV) / 0.25 (above). Fit observable: **m_T** in SR (m_jj binning as in the SM fit), with the EW W±W±jj and QCD WZ normalisations both free. The signal is ∝ sin²θ_H. The search adds an NLO EW uncertainty on the signal. BR = 100%, the NNLO normalisation and the Γ/m > 10% "disfavoured" region all cite ref. [101] = [[logan-zaro-gm-h5-vbf-benchmark-2015]]. That note's benchmark line is s_H = 0.5 up to **1000** GeV; this search switches at 800 "to be compatible with present constraints". At 800 GeV s_H = 0.5 gives Γ/m = 4.9%, just inside the 5% narrow-width assumption; at 1000 GeV it would be 7.9% *(inference, from the note's Table XI width)*.

- **Observed 95% CL exclusion: sin θ_H > 0.11–0.42** for m_H5 = 200–1500 GeV. σ×B limits run up to 3 TeV, observed 4.1 fb at 3 TeV (per HEPData Table 29).
- **Excess:** local p = 5.5 × 10⁻⁴ (3.3σ) at m = 450 GeV, global p = 5.4 × 10⁻³ (**2.5σ**). The best fit is σ_VBF × B = 72 ± 25 fb. At that point the fit drops μ_EW(W±W±jj) to **0.79 ± 0.15**, down from 1.15: the H±± template absorbs the m_T mismodelling that the SM fit had assigned to the EW signal.
- The **observed limit curve peaks at 425 GeV**, 124.5 fb against 50.6 fb expected; at 450 GeV it is 116.1 vs 46.5 fb (per HEPData Table 29). The quoted "450 GeV" is the local-p minimum, not the limit maximum.
- CMS's "similar, though less sensitive" search (ref. [103]) is [[cms-charged-higgs-vbf-vv-2021]]; it saw no significant excess in this region. At matched masses its observed limits are 87.2 fb (400 GeV) and 78.7 fb (500 GeV), both above this paper's 72 ± 25 fb best fit, so CMS does not exclude it. CMS is also above its own expected +1σ at 500 GeV (inference, from both HEPData records).

## Automation surface

**Already automated:**
- BDT **electron charge-misID selector** on shower-shape and track–cluster variables: 99.4% (95%) efficiency and 83% (92%) rejection of wrong-charge electrons in the barrel (endcap). Its calibration uncertainty then dominates the charge-misID background (40%).
- DL1r b-tagging for the veto; jet-vertex-tagger for pile-up.
- Likelihood unfolding, where signal strengths per particle-level bin *are* the unfolded result. It is the same fitting stack as the measurement ([[root-roofit]]-class; the specific framework is not named).
- EFT templates via amplitude decomposition, a one-off generation instead of a scan.

**Laborious / bottlenecked:**
- **Non-prompt fake factors.** A dedicated low-p_T-trigger sample, prompt subtraction by MC, a second trigger-matched factor set, and five variation families. It is the largest experimental term (3.4%).
- **WZ m_jj reweighting:** a custom region, a centrality cut and an exponential fit, with an uncertainty that grows to 70% at high m_jj.
- **Theory-scale bookkeeping.** Two samples with different scale choices disagree by 20–40%, and the fix is to "assign the difference". The LO EW scale variation is identically zero, so an extra generator comparison stands in for it.
- The EFT and H±± interpretations each redo the full fit machinery with a different observable and binning. The m_ℓℓ upper bins were hand-optimised separately for the clipped and unclipped cases.

**Machine-accessible:**
- **HEPData 141650**: unfolded differential cross sections (EW and inclusive) with predictions from 5–6 generators, full bin correlation matrices, 1D EFT limit scans vs M_cut including the inner (excluded-zero) limits and unitarity bounds, and H±± σ×B and sin θ_H limits. It also carries a **Rivet routine**. Reinterpretation needs no author contact (see [[hepdata]]).
- **arXiv e-print**: LaTeX and per-panel vector PDFs. Table 8 in the LaTeX carries an extra "At 1 TeV" column that a zero-width column type suppresses from the typeset PDF. Its values match HEPData Tables 21–28 at M_cut = 1.0 TeV, so the data are public; only the PDF omits them. The column is named `Z` in the LaTeX.
- **Not released:** analysis code, the likelihood (no pyhf JSON on the record), the 2D EFT contours (Figs 9–10), and post-fit distributions (Figs 4, 7, 11).

**(inference)** The four data-driven background estimates are four separate hand-built side analyses. They are the clearest target in this paper for a reusable, agent-driven background-estimation module, because each has the same shape: define a region, derive a factor, propagate variations.

## Notable data
| Figure | Value | Context |
|---|---|---|
| σ_fid^EW | 2.92 ± 0.22 (stat) ± 0.19 (syst) fb | vs 2.53 fb MG5_aMC+Herwig7 LO; Table 6 |
| σ_fid^EW+Int+QCD | 3.38 ± 0.22 ± 0.19 fb | vs 2.92 fb; Table 6 |
| μ_sig^EW / μ_WZ^QCD | 1.15 / 0.67 | SM fit, §7.3 |
| Stat vs syst on σ_EW | 7.4% vs 6.4% (total 9.8%) | Table 4 |
| Worst differential p-value | m_T: 0.043 (EW), 0.012 (inclusive) | Table 7, vs MG5+H7, MC unc. ignored |
| f_T0/Λ⁴ observed | [−0.36, 0.36] TeV⁻⁴ unclipped; [−7.5, 8.0] at M_cut = 1 TeV | Table 8, HEPData 26 |
| H±± excess | 3.3σ local / 2.5σ global at 450 GeV; σ×B = 72 ± 25 fb | §9 |
| sin θ_H exclusion | > 0.11–0.42 for 200–1500 GeV | Fig. 12b, HEPData 30 |
| BDT charge selector | 99.4% (95%) eff., 83% (92%) wrong-charge rejection, barrel (endcap) | §4 |

## Figures

| Fig | File | Shows | Recovered | Not recovered |
|---|---|---|---|---|
| 1 | `atlas-ssww-2024-fig1.png` | LO EW VBS topologies: s/t-channel TGC, QGC, s/t-channel Higgs | Structure: (a), (d) s-channel forbidden in SM for W±W±; (d) is the H±± slot | — (qualitative) |
| 2 | `atlas-ssww-2024-fig2.png` | EW non-VBS diagrams | Structure only | — |
| 3 | `atlas-ssww-2024-fig3.png` | QCD VVjj diagrams | Two right-hand gluon-initiated diagrams forbidden for W±W± | — |
| 4 | `atlas-ssww-2024-fig4.png` | Post-fit (a) m_ℓℓ SR, (b) m_jj SR, (c) m_ℓℓ low-m_jj CR, (d) WZ CR yield, from the m_ℓℓ-unfolding fit; signal split into 6 particle-level m_ℓℓ bins | Data/SM ≈ 1 across m_ℓℓ SR (by construction, per text); first m_jj bin (500–850 GeV) Data/SM ≈ 1.15 — read; WZ CR ≈ 830 events — read | (gap) per-bin yields; not on HEPData |
| 5 | `atlas-ssww-2024-fig5.png` | Unfolded EW dσ/dX for m_ℓℓ, m_T, m_jj, N_gap, ξ_j3 vs 5 predictions | Full values from HEPData Tables 1–5 (text-provenance); m_T 170–210 GeV Pred/Data = 2.05; statistics dominate every bin | — |
| 6 | `atlas-ssww-2024-fig6.png` | Same for inclusive W±W±jj | HEPData Tables 6–10; same m_T pattern, inclusive p = 0.012 | — |
| 7 | `atlas-ssww-2024-fig7.png` | m_ℓℓ (250 GeV bins, log) (a) SM pre-fit with M0 at obs. limit, unclipped (f_M0 = 4) and clipped at 0.7 TeV (f_M0 = 140); (b) SM+M0 best-fit | Second bin (250–500 GeV) Data/SM ≈ 1.5 pre-fit, ≈ 1.2 post-fit — read; unclipped M0 dominates only the last bin (>1 TeV); clipped M0 peaks in 250–500 GeV bin | (gap) yields; not on HEPData |
| 8 | `atlas-ssww-2024-fig8.png` | 1D limits vs M_cut (0.6–6 TeV, ∞), 8 operators, with unitarity bounds | Full scans from HEPData Tables 21–28, incl. inner limits (M0, S02, S1, T0 exclude zero at ≤0.7 TeV) | — |
| 9 | `atlas-ssww-2024-fig9.png` | 2D 95% CL contours, 7 pairs, no clipping | Shapes: M0–M1 positive tilt, M0–M7 and T-pairs negative tilt, S02–S1 an open band; M1–M7 an S-shaped band with a hole — read | (gap) contour coordinates; not on HEPData |
| 10 | `atlas-ssww-2024-fig10.png` | Same with M_cut = 1.5 TeV + 2D unitarity polygons | Contours widen ~4–6× vs Fig. 9 (observed f_M0 extent ≈ ±7 → ≈ ±30; f_T0 ≈ ±0.8 → ≈ ±4.5 TeV⁻⁴) — read; unitarity polygon cuts through most contours | (gap) contour coordinates |
| 11 | `atlas-ssww-2024-fig11.png` | Post-fit B-only (a) m_jj, (b) m_T with H±± at 300/450/1000 GeV overlaid | m_T 300–350 GeV bin Data/SM ≈ 1.33 — read; 450 GeV template (sin θ_H = 0.25) peaks at m_T ≈ 300–350 GeV — read. Panel legends read "SR: inclusive m_T" on the m_jj panel and vice versa (the label names the integrated-over variable) | (gap) yields |
| 12 | `atlas-ssww-2024-fig12.png` | (a) σ_VBF×B(H5±±→W±W±) 200–3000 GeV; (b) sin θ_H 200–1500 GeV with Γ/m > 0.1 hatched | Full values from HEPData Tables 29–30 | — |

Fig. 1 was re-cropped on 2026-09-28. The first crop included the paragraph above it, because diagram vertex labels are text blocks sitting within the crop tool's 26pt gap of body prose. `tools/wiki-ingest-pdf` now stops at prose.

## Not extracted
- Table 1 (full MC sample list) in detail. Summary: nominal signal MG5_aMC 2.6.7 LO + Herwig 7.2 dipole shower; Pythia alternative uses dipole recoil, because the default Pythia ISR recoil gives too much central radiation in VBS.
- Per-channel (ee/eμ/μe/μμ) yields are in Tables 3/5 of raw; only combined columns are copied here.
- HEPData correlation matrices (Tables 11–20), not transcribed.
- The CMS 137 fb⁻¹ same-sign WW measurement is cited as the comparison and not ingested; aQGC comparison claimed "competitive" without numbers.

## Contradictions / tensions
- **ATLAS 2.5σ global H±± excess at 450 GeV vs CMS no significant excess** (per this source, citing CMS). Now quantified from [[cms-charged-higgs-vbf-vv-2021]]: ATLAS is ≈ 25–35% more sensitive in expected limit at 400–500 GeV, CMS does not exclude the ATLAS best-fit σ×B, and CMS also fluctuates up at 500 GeV (obs/exp 1.6 vs 2.4 here). Below 400 GeV the two go opposite ways: ATLAS is well under its expected limit, CMS at or above it. Weak tension at most (inference).
- **Fiducial σ_EW above every prediction**, and furthest above the most complete one (Sherpa ⊗ NLO EW, 2.10 fb vs 2.92 measured). Individually within uncertainty, but the direction is uniform across generators.
- EW μ = 1.15 (SM fit) vs 0.79 ± 0.15 (SM + H±± at 450 GeV). The EW normalisation is not robust to what else is allowed in the fit.

- **This paper vs its own combination.** [[atlas-charged-higgs-vbf-combination-2024]] re-fits this H±± search together with ATLAS's H± → WZ search. There the W±W± channel alone gives 3.2σ local (not 3.3σ) and 2.5σ global at 450 GeV. The observed σ×B limit is 125.1 fb at 425 GeV (vs 124.5 here), and the QCD WZ normalisation is 0.73 ± 0.06 (vs 0.67 ± 0.07 here, from a different CR). The combined best point moves to 375 GeV, still 2.5σ global.

## Open questions
- Is the m_T 170–410 GeV shape mismatch a generator-modelling issue (all six predictions share it, per HEPData Table 2) or a physics fluctuation? It is common to the measurement, the EFT islands and the H±± excess.
- The χ² in Table 7 ignores MC uncertainty. How much does p(m_T) = 0.043 move when theory bands are included?
- Would an HL-LHC version remain statistics-dominated, or cross into the fake-factor-limited regime? (see [[systematic-uncertainty-dominance]])
