---
title: Significance Improvement Characteristic (SIC)
type: concept
tags: [statistics, metrics, ml, hep, evaluation]
created: 2026-08-24
updated: 2026-09-15
sources: [evenet-foundation-model-2026]
confidence: high
---

# Significance Improvement Characteristic (SIC)

**Definition:** SIC = ε_S / √ε_B — signal efficiency divided by the square root of background efficiency, evaluated along a classifier's working-point curve. The maximum over working points is the headline number.

## Why it matters
It is the metric that answers the question HEP actually asks of a classifier, which AUC does not. Discovery significance scales as S/√B, so a cut that keeps fraction ε_S of signal and ε_B of background multiplies your significance by exactly ε_S/√ε_B. **Max SIC is therefore the factor by which the classifier improves your search**, in the same units the physics is quoted in.

AUC integrates over the whole ROC curve, including working points nobody would ever use. Two classifiers with identical AUC can have very different max SIC, because HEP lives in the extreme-background-rejection tail.

## How it works
- Sweep the classifier threshold; at each point compute ε_S and ε_B on a held-out sample; report max(ε_S/√ε_B).
- **The tail must be regulated.** As ε_B → 0 the ratio diverges on statistical noise alone. [[evenet-foundation-model-2026]] enforces a **minimum background yield of 10 events** to suppress that (per that source) — without such a floor, max SIC is a noise measurement.

## Reference values from [[evenet-foundation-model-2026]]

| Setting | Model | Max SIC |
|---|---|---|
| H_SM → aa → 4b, full data | EveNet–Full (Cls) | **4.1** |
| same | EveNet–Scratch | 1.6 |
| same | [[spanet]] | 1.4 |
| same, 5% of data | EveNet–Full | 1.7 |
| same, 5% of data | SPANet / Scratch | 1.3 / 1.2 |
| X → YH mass grid | EveNet–Full vs Scratch / XGBoost / TabPFN | +50% / +20% / +10% |
| X → YH mass grid, absolute | max SIC across the (m_X, m_Y) plane | **~2 to ~80** — read off Fig. 2(a)(i) of [[evenet-foundation-model-2026]], 2026-09-15 |
| X → YH grid, (m_X, m_Y) = (240, 60) GeV | EveNet–Full | **~5.0** — Fig. 2(a)(i), pixel-digitised, 2026-09-15 (TabPFN ~4.3, XGBoost ~3.4, SSL ~2.9, Scratch ~2.4) |

**A SIC ratio without its absolute scale is nearly uninterpretable.** On that grid the max SIC
is ~2–6 at m_X 240–400 GeV and ~50–80 at 900–1000, falling with m_Y inside each m_X block. A
"+50% over Scratch" at SIC 3 and at SIC 60 are different physics claims — the first is the
difference between no sensitivity and none, the second between a discovery and a better one.
When recording a SIC comparison, record the baseline too. *(inference)*

SIC is also the axis on which that paper's **systematics-stability** study is run: ΔSIC = (SIC − μ)/σ under 1% jet-energy-scale variation, where EveNet–Full spans 0.34 at 95% vs 1.42 for scratch.

## Where it shows up
- [[evenet]] — primary metric for Tasks 1 and 2
- [[weakly-supervised-anomaly-detection]] — the related but distinct ℓ-reweighted median significance, which uses the full discriminant rather than a single threshold

## Debates / open problems
- SIC assumes the Gaussian S/√B regime; near-zero-background searches need Poisson treatment instead. *(inference)*
- It measures a *cut*, not a *fit*. A real analysis usually feeds the classifier score into a binned likelihood ([[profile-likelihood-ratio]]), which extracts more than any single working point — so max SIC understates a good classifier and is not directly the sensitivity of the published analysis. *(inference)*
- It carries no systematic uncertainty. See [[systematic-uncertainty-dominance]].

## Related
[[profile-likelihood-ratio]] · [[weakly-supervised-anomaly-detection]] · [[foundation-models-in-hep]] · [[signal-strength]]
