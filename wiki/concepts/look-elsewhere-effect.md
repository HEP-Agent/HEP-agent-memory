---
title: Look-elsewhere effect
type: concept
tags: [statistics, searches, multiple-testing]
created: 2026-08-30
updated: 2026-11-29
sources: [atlas-exotic-higgs-4b-6b-2025, atlas-same-sign-ww-jj-2024, cms-charged-higgs-vbf-vv-2021, atlas-charged-higgs-vbf-combination-2024, atlas-resonant-wz-lvll-2023]
confidence: high
---

# Look-elsewhere effect

**Definition:** The inflation of apparent significance that arises when a search scans many hypotheses (typically many masses) and reports the most significant one — HEP's name for the multiple-comparisons problem.

## Why it matters

A search that tests eight mass points and quotes the best one has, in effect, taken eight draws. The **local** significance answers "how unlikely is this excess at *this* mass?"; the **global** significance answers "how unlikely is an excess this large *anywhere* in the scanned range?" — and only the second is the honest number. The correction is routinely worth 0.5–1σ, which is exactly the range that separates "worth a paper" from "worth nothing".

[[atlas-exotic-higgs-4b-6b-2025]] is a clean illustration:

| Model | Point | Local | Global | Cost |
|---|---|---|---|---|
| H → 2a → 4b (2ℓ) | m_a = 25 GeV | 2.83σ | 2.04σ | 0.79σ |
| H → a₁a₂ → 4b (2ℓ) | (50, 70) GeV | 3.28σ | 2.57σ | 0.71σ |

A 3.3σ local excess — the kind of number that generates conference talks — is a 2.6σ global one, which is noise.

## How it works

The standard treatment (Gross & Vitells) relates the global p-value to the local one via the expected number of upcrossings of the test statistic across the scanned parameter range: roughly, the trials factor scales with how many *independent* signal hypotheses the resolution actually supports. In [[atlas-exotic-higgs-4b-6b-2025]] the mass resolution is 10–50 GeV, which is why only a handful of mass points are simulated across 12–60 GeV — the scan is far less than eight independent trials, and the correction is correspondingly modest.

Note that the correction is applied **independently per signal model** in that source. Whether the three models should also have been treated as a joint trials factor is not discussed.

## The generalisation worth remembering

Multiplicity is not only in mass. Analysis categories, selection variants, and binning choices are all implicit trials, and none of them enter the standard trials factor. This is the statistical shadow of the "researcher degrees of freedom" problem, and HEP's defence against it is procedural rather than statistical: **blinding** — fixing the selection and the fit on simulation and control regions before looking at the signal region.

That defence is directly relevant to any agent proposed for analysis design *(inference)*. An agent that searches the analysis-configuration space against a metric computed on data is running an uncontrolled multiple-comparisons procedure with no trials factor available. Whatever else agentic analysis needs, it needs a blinding protocol. See [[ml-in-hep-analysis]] and [[benchmarking-agent-memory-in-hep]].

## Where it shows up

- [[atlas-exotic-higgs-4b-6b-2025]] — global significances quoted for both excesses
- [[cls-limit-setting]] — the exclusion-side companion; a limit scan has the same multiplicity but does not need a trials factor
- [[profile-likelihood-ratio]] — supplies the local significance being corrected

## A second case: one fluctuation, three interpretations (2024)

[[atlas-same-sign-ww-jj-2024]] reports an H±± excess at 450 GeV of **3.3σ local → 2.5σ global** (p = 5.5×10⁻⁴ → 5.4×10⁻³), a 0.8σ correction across 23 mass points from 200 to 3000 GeV. CMS reports no significant excess ([[cms-charged-higgs-vbf-vv-2021]]), but its observed limit does not exclude the ATLAS best fit and it also fluctuates up at 500 GeV.

This case adds something the first one did not. What is plausibly the same upward fluctuation, seen at m_T ≈ 300–400 GeV and m_ℓℓ ≈ 400 GeV, also appears as:
1. the worst-modelled differential distribution (m_T, p = 0.043 EW / 0.012 inclusive), and
2. four EFT coefficients whose zero value is "excluded" at clipping scales ≤ 0.7 TeV, because the clipped template happens to peak there.

The trials factor covers the mass scan only. It does not cover the analysis choosing **three different interpretations** (SM shape, EFT, resonance) of one dataset, each of which can "find" the same bump. That is the multiplicity-beyond-mass point above, now with a published example *(inference: the paper ties the H±± excess to the m_T distribution, and the EFT islands to the m_ℓℓ ≈ 400 GeV fluctuation, but never links all three to each other or to a single set of events, and applies no cross-interpretation correction)*.

Also: the observed limit peaks at 425 GeV (124.5 fb), while the local-p minimum is at 450 GeV (per HEPData Table 29). "Where the excess is" depends on which curve is read.

## The cross-experiment trials factor (2021)

A second experiment is the field's real look-elsewhere correction: an excess found by scanning in one dataset is tested at a fixed mass in another. [[cms-charged-higgs-vbf-vv-2021]] is that test for the ATLAS 450 GeV H±±, with two limits on how well it works here:
- **Grid mismatch.** CMS has mass points at 400 and 500 GeV, not 450, so the "fixed-mass" test is an interpolation.
- **Silence is not a number.** CMS quotes no local significance at any mass. A null search that shows only limit curves lets a reader see an upward fluctuation (obs above expected +1σ at 500 GeV) but not size it.

*(inference)* For an agent, "the other experiment doesn't see it" should mean checking whether the other experiment's observed limit excludes the claimed signal size, not reading the prose. Here it does not.

## Combining channels does not add significance by itself (2024)

[[atlas-charged-higgs-vbf-combination-2024]] adds ATLAS's H± → WZ channel to the H±± → W±W± fit above. In the [[georgi-machacek-model]] the two signals must share a mass.

| Fit | Best mass | Local | Global |
|---|---|---|---|
| WZ alone | 375 GeV | 2.8σ | 1.6σ |
| W±W± alone (in the combination setup) | 450 GeV | 3.2σ | 2.5σ |
| Combined | 375 GeV | 3.3σ | **2.5σ** |

*(inference)*
- Adding a second, independent channel with its own local 2.8σ moved the best mass and **did not raise the global significance**. The channels peak 75 GeV apart, so neither mass point gets both excesses at full strength.
- This is the consistency test the model allows: a real degenerate H5 must appear in both channels at one mass. A combination is what makes that test quantitative, and here it came out neutral at best.
- The W±W± local significance in this combination setup (3.2σ) differs from the standalone paper's 3.3σ. A 0.1σ shift from a control-region swap and luminosity update is a reminder that the third digit of a local significance is not robust.

## One excess, two benchmark spins (2023)

[[atlas-resonant-wz-lvll-2023]], the WZ-alone row above, quotes its 375 GeV excess twice: **2.8σ local / 1.6σ global for a scalar H5±** and **2.5σ / 1.7σ for a vector W′**, from the same VBF events. The trials factor is evaluated up to 1.2 TeV. The global significance is higher for the W′ even though its local significance is lower. The trials factor depends on the signal template (width and mass range), not only on the data *(inference)*.

The same paper also shows that the **selection is part of the trials factor**. Its cut-based VBF selection, published alongside the ANN one, sees no excess in the corresponding bin (38 observed vs 37.5 expected at 350–400 GeV, against 12 vs 4.6 at 350–390 GeV for the ANN; HEPData 129151). A search that can choose between two selections after unblinding has an extra look it is not counting. Here both were fixed in advance and both are published, which is the right procedure *(inference)*.

## Related
[[cls-limit-setting]] · [[profile-likelihood-ratio]] · [[significance-improvement-characteristic]] · [[ml-in-hep-analysis]] · [[atlas-same-sign-ww-jj-2024]] · [[georgi-machacek-model]] · [[effective-field-theory]] · [[cms-charged-higgs-vbf-vv-2021]] · [[atlas-resonant-wz-lvll-2023]]
