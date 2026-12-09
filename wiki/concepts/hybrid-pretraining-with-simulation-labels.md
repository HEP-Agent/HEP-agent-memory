---
title: Hybrid pretraining with simulation labels
type: concept
tags: [ml, pretraining, self-supervised, simulation, inductive-bias]
created: 2026-08-24
updated: 2026-09-02
sources: [evenet-foundation-model-2026, evenet-tt2l-qc-study-code-2026]
confidence: medium
---

# Hybrid pretraining with simulation labels

**Definition:** Pretraining a physics foundation model on a *mixture* of self-supervised objectives (masked denoising) and physics-supervised objectives (process labels, truth-level particle identities) — exploiting the fact that HEP simulation ships perfect ground truth, which language and vision do not.

## Why it matters
This is the single design claim [[evenet-foundation-model-2026]] stakes its ablation ladder on:

> "While SSL dominates in language and vision domains, the unambiguous truth labels from physics simulations provide powerful inductive signals that guide the representation more effectively than SSL alone in our setting."

It inverts the usual foundation-model assumption. In NLP, supervision is scarce and self-supervision is the only thing that scales; in HEP, a generator can emit **billions of events with complete truth records** — which particle came from which resonance, what the neutrino's momentum actually was. Refusing to use those labels during pretraining is leaving the field's structural advantage on the table.

## How it works
Two-stage curriculum (per [[evenet-foundation-model-2026]]):

1. **Stage I — SSL only.** Mask a growing fraction of the event point cloud; train a diffusion head to inpaint the masked objects conditioned on the visible ones. Produces `EveNet–SSL`.
2. **Stage II — Full.** Reuse all Stage I weights, then train jointly with classification (which SM process is this?) + supervised generation (reconstruct the *invisible* particles, i.e. neutrinos) + the SSL head still active. Produces `EveNet–Full`.

The unifying observation is that step 2's supervised objective is **structurally identical** to step 1's self-supervised one: recovering a neutrino and recovering a masked token are both diffusion-conditioned denoising from the backbone's perspective. Only the decoder's target differs. That is why the two objectives reinforce rather than compete — the authors report summing all head losses directly, "without gradient surgery or adaptive weighting, as empirical checks indicated that their gradient directions were not conflicting."

Classification is additionally weighted by diffusion time, L_class = α²(t)·CE, so noisy views contribute less — tying the discriminative loss into the same noise continuum.

## The ablation result

| Task | Scratch | SSL | Full |
|---|---|---|---|
| tt̄ quantum correlations, ΔD at 1.5% data | 2.68% | 2.96% | **1.85%** |
| tt̄ lepton–quark pairing at 1.5% data | 24% | 45% | **48%** |
| Υ anomaly significance (calibrated) | 1.45σ | 7.4σ | **7.6σ** |
| Validation loss floor, quantum-correlation task | 1.87 | 1.46 | **1.11** |

Read carefully: **SSL alone is sometimes worse than scratch** (ΔD at low statistics), but SSL alone is nearly sufficient for the generative anomaly task. The supervised half is what converts a good generator into a good *measurement* model *(inference)*.

## Where it shows up
- [[evenet]] — the only implementation in this wiki
- [[foundation-models-in-hep]] — the paradigm this is a recipe for

## Debates / open problems
- **Simulation bias is inherited by construction.** If the labels come from [[monte-carlo-generator-stack]] truth records, the representation encodes the generator's physics, including its mismodelling. [[evenet-foundation-model-2026]] concedes no systematic evaluation under severe simulation mis-modelling has been done. This is the obvious failure mode. *(inference, though the paper flags the gap)*
- Only one paper, one architecture, one corpus supports the claim so far. *(gap: needs a second, independent test.)*


## The ablation ladder, as configuration

[[evenet-tt2l-qc-study-code-2026]] releases the configs for the Scratch / SSL / Full comparison this page rests on, and the operational difference between the three rungs is smaller than the argument around them:

| Variant | `pretrain_model_load_path` | Head LR | Body LR |
|---|---|---|---|
| Scratch | null | 5e-5 | 5e-5 |
| SSL (Stage I only) | Stage-I checkpoint | 5e-5 | **5e-6** |
| Full (Stage I + II) | Stage-II checkpoint | 5e-5 | **5e-6** |

So the ladder is one checkpoint path and one learning-rate ratio. That matters for reading the ablation: SSL and Full are fine-tuned *identically*, differing only in what the backbone saw during pretraining — which is exactly the comparison this page needs, and is cleanly isolated. Scratch, by contrast, differs in the LR schedule too, so "Scratch is worse" mixes the absence of pretraining with a different optimisation regime *(inference — the paper does not discuss this, and a scratch model does need a faster body LR)*.

## Related
[[foundation-models-in-hep]] · [[particle-cloud-event-representation]] · [[fast-detector-simulation]] · [[monte-carlo-generator-stack]] · [[evenet-tt2l-qc-study-code-2026]]
