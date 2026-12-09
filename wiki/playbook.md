---
title: Playbook
type: meta
tags: [playbook, procedural-memory]
created: 2026-09-08
updated: 2026-09-09
confidence: medium
---

# Playbook

Procedural memory: transferable rules distilled from `wiki/episodes/`. **Read in full**
by `physics-planner` at plan time — it is deliberately small enough that retrieval would
only lose things (per the ExpeL insight-list design, where the whole list is concatenated
into the task specification rather than ranked).

## Rules of this file

- **No numeric physics results. Ever.** A rule may name a knob, a check, or a habit; it may
  not carry a measured value. `"sweep the unfolding regulariser and report the spread"` is a
  playbook entry; `"k = 5 at 20x4 bins"` is a result and belongs in a recipe. This one
  constraint is what lets the pipeline read the playbook without violating run isolation.
- **Entries carry a reputation and die.** New entry starts at `count: 2`; UPVOTE/EDIT
  increments, DOWNVOTE decrements, removed at 0. Arithmetic is `tools/playbook-apply`, not
  an LLM's eyeball.
- **`scope:` gates retrieval.** An entry is loaded only when its scope matches the current
  task family / heads / input format. Mechanical lessons generalise; observable-specific
  ones must not leak between analyses.
- **Deltas, never rewrites.** Edit one entry at a time. Rewriting the file wholesale is how
  detail erodes (ACE's "context collapse").
- Every entry names the episode that produced it. An entry with no provenance is a lint error.

---

### P-001 predict with the best-val checkpoint, never `last.ckpt`
scope:   any fine-tune using EarlyStopping or save_top_k
trigger: choosing which checkpoint the prediction stage loads
action:  parse the retained `epoch=*_val=<X>.ckpt` filenames, take the minimum val, and
         write it into a runtime predict config; keep `last.ckpt` only as a fallback
why:     with save_top_k=1 and a large patience, `last.ckpt` can be many epochs past the
         best one, and the reference predict config names only "<ckpt_name>.ckpt"
count:   3
from:    internal pipeline runs (episodes not included in this release)

### P-002 drop `--load_all` whenever the dataset ships a disjoint validation directory
scope:   fine-tuning from parquet with data_parquet_val_dir set
trigger: generating the training job script from the template
action:  omit `--load_all`; verify the job actually reads the shipped val directory
why:     the load_all branch ignores base_val_dir and re-splits the training directory by
         val_split, silently discarding the producer's validation set and validating on a
         slice of train
count:   4
from:    internal pipeline runs (episodes not included in this release)

### P-003 inventory which heads the pretrained checkpoint actually contains
scope:   any fine-tune starting from a pretrained checkpoint
trigger: before describing the run as "pretrained"
action:  list the checkpoint's state-dict key prefixes and name, in the plan, which heads
         load and which initialise randomly; flag shape-mismatched tensors that silently
         re-initialise
why:     a plan can read as though the whole model were pretrained when only the body is;
         this changes what the result is evidence for
count:   4
from:    internal pipeline runs (episodes not included in this release)

### P-004 confirm the network config can load the checkpoint on disk
scope:   any fine-tune where network config and checkpoint come from different sources
trigger: selecting the `network:` include
action:  diff the reference architecture against the checkpoint's actual shapes before
         committing, and record the loader's own key report (matched / unmatched /
         shape-mismatch / missing). A config difference only matters if it lands in a
         module the checkpoint actually contains -- differences confined to disabled or
         un-pretrained heads do not block loading, so locate each differing field in its
         section before falling back to a different network file. If a real mismatch
         remains, say so in the plan and label the result accordingly
why:     a reference config may describe a different-sized architecture than the weights
         available, which turns "strict reproduction" into something else -- but the
         opposite error is just as easy: abandoning the reference architecture over a
         difference the checkpoint never sees
count:   4
from:    internal pipeline runs (episodes not included in this release)

### P-005 a response matrix built from the events it unfolds pins the result to truth
scope:   any unfolded observable
trigger: planning an unfolding stage, or interpreting its output
action:  state explicitly whether the response matrix is built from an independent sample;
         if it is not, report the result as a projection, not a validated measurement, and
         expect the reconstruction model to move the uncertainty rather than the central
         value. Do not claim a model improvement from the central value alone
why:     two independent fine-tunes of the same task reproduced the central value to far
         more digits than either model's quality could justify, while their uncertainties
         differed — the central value was carrying truth, not reconstruction
count:   4
from:    internal pipeline runs (episodes not included in this release)

### P-006 test a defect's claimed consequence before reproducing or fixing it
scope:   any run reproducing published code with known defects
trigger: a source or wiki page asserts what a code defect does
action:  reproduce the defect's behaviour in the actual library and measure the effect
         before deciding treatment; if the measurement contradicts the written claim,
         surface the contradiction rather than silently overriding either side
why:     a recorded defect's stated consequence was wrong — the library's own handling of
         the degenerate input already achieved what the unreachable branch would have
count:   4
from:    internal pipeline runs (episodes not included in this release)

### P-007 when shipped metadata disagrees with shipped data, the data wins — and say so
scope:   any dataset carrying its own cutflow/summary metadata
trigger: reading an event count from a summary file
action:  count the rows; use the counted value everywhere downstream, including in any
         luminosity weight; record the discrepancy in the plan
why:     a shipped cutflow overstated the split, which propagates straight into the event
         weight
count:   3
from:    internal pipeline runs (episodes not included in this release)

### P-008 carry the target validity mask when target validity is below 100%
scope:   heads includes TruthGeneration
trigger: building the predict config's extra_save list
action:  measure the fraction of events with a fully valid target; if it is not ~100%,
         add the source's own mask/count fields to extra_save
why:     the prediction file passes the target through unmasked, so a placeholder value is
         indistinguishable from a real one downstream unless the mask travels with it
count:   3
from:    internal pipeline runs (episodes not included in this release)

### P-009 state the correlation caveat whenever an observable's uncertainty is a quadrature
scope:   any observable built from several unfolded parameters
trigger: propagating uncertainty to the headline number
action:  extending the released code's per-parameter one-at-a-time quadrature to the terms
         the observable actually uses is a defensible default; state in the result that it
         assumes the unfolded parameters are uncorrelated, and that this makes the quoted
         uncertainty a lower bound
why:     parameters unfolded from the same events in the same pass are correlated, and the
         released pipelines extract only the diagonal of the covariance
count:   4
from:    internal pipeline runs (episodes not included in this release)

### P-010 check container capability per stage before planning the stage
scope:   any multi-stage analysis
trigger: planning a stage that needs a library outside the main image
action:  verify the library imports in the intended image; if it does not, plan the stage
         in a second container and make the handoff a format both containers can read
why:     the analysis image had no ROOT at all, so the unfolding stage could not run in it;
         the fallback image has numpy only, which constrains the handoff format
count:   4
from:    internal pipeline runs (episodes not included in this release)

### P-011 a module absent from `Training.Components` is never trained
scope:   any fine-tune driven by a config that lists components explicitly
trigger: after the model is constructed, before accepting the run as a fine-tune
action:  read the framework's own optimizer-group log line and check every constructed
         module appears in some group; a module built by the model but missing from the
         config's component list joins no group, gets no optimizer, and stays at its
         initial values for the whole run -- silently, with no warning. Cross-check
         against the checkpoint's missing-keys list: a module that is both absent from
         the checkpoint and absent from the component list is random *and* frozen
why:     optimizer groups are built by iterating config entries, not model modules, so a
         reference config that omits a component silently freezes it at random init on
         the head's own input path
count:   3
from:    internal pipeline runs (episodes not included in this release)

### P-012 shard a prediction whose writer gathers every batch onto one rank
scope:   whole-dataset inference where the writer does a single collective save
trigger: planning the prediction stage over a large split
action:  estimate the gathered payload AND the wall time left in the allocation when the
         prediction starts. The binding condition is headroom, not size: shard when the
         remaining wall time is not comfortably more than the estimated prediction time,
         or when the payload will not fit in one rank's memory. When sharding, split one
         sub-job per input file, each writing its own output, and run the smallest shard
         first as an end-to-end smoke test of the save path; shard configs must differ
         from the approved one in the input path and output filename only
why:     a gather-then-save writer produces nothing at all if it is interrupted, so an
         hour of inference can end with an empty output directory. Size alone is not the
         trigger -- a payload of tens of GB gathers and saves fine inside a job with hours
         to spare, and sharding it costs a rerun and a merge step for nothing
count:   3
from:    internal pipeline runs (episodes not included in this release)

### P-013 choose the prediction normalization file by which units the network emits
scope:   any generative or regression head whose output is de-normalized at read-out
trigger: setting `normalization_file` in the predict config
action:  diff the candidate normalization files on the fields the head actually emits;
         the correct one is whichever the network was trained against, which is not
         necessarily the one that sits beside the split being predicted. If the reference
         config names the other file, record the choice and which way it was made
why:     the head emits values in the units of its training normalizer; de-normalizing
         with a different split's statistics rescales every predicted quantity, and the
         two files can differ by several percent in spread without anything erroring
count:   3
from:    internal pipeline runs (episodes not included in this release)

### P-014 archive the validation output, not just the validation script
scope:   any stage reimplemented, aggregated, or ported to a different language or image
trigger: replacing a reference implementation's loop with a faster equivalent
action:  check the fast path against the literal reference loop for contents *and* errors,
         and write that comparison's output to a file inside the run directory. A script
         that proves equivalence but leaves no artifact makes the claim unciteable later
why:     an aggregated or ported stage is only trustworthy because someone ran the
         equivalence check; if its output is not archived, a future reader has to rerun it
         or take the reimplementation on faith
count:   3
from:    internal pipeline runs (episodes not included in this release)

### P-015 archive the config the job actually read, not the template it was generated from
scope:   any run whose configs are edited between generation and submission
trigger: archiving a completed run
action:  copy the config files out of the run directory at job-exit time, and cross-check
         every path they name (checkpoint, data dir, normalization file) against what the
         run log says was opened. If a stage rewrites a config at submit time, archive the
         rewritten copy under a distinct name rather than the template it came from
why:     an archived config that names a different checkpoint than the log shows was loaded
         makes the run unreproducible from the archive alone, and silently misleads anyone
         who trusts the config over the log
count:   2
from:    internal pipeline runs (episodes not included in this release)

### P-016 report the observable recomputed from the response matrix's own truth leg
scope:   any unfolded observable whose response matrix is not built from an independent sample
trigger: writing the result table
action:  project the response matrix onto its truth axis, recompute the observable there in
         the same binning as the unfolded histogram, and put the two side by side with the
         reco-level value. If the unfolded value tracks the truth leg to far more digits
         than it tracks reco, say in the result that the central value is carrying truth
why:     without it, the pinning is only visible by comparing several runs after the fact;
         with it, a single run shows on its own face whether the unfolding recovered
         anything from the reconstruction
count:   2
from:    internal pipeline runs (episodes not included in this release)

### P-017 quote the reco-leg acceptance next to any unfolded uncertainty
scope:   any unfolded result compared against a published uncertainty
trigger: comparing sigma, or a normalised precision, against a number from a paper
action:  report the reco histogram integral over the truth histogram integral, and the raw
         event counts entering each, before making the comparison; check whether the split
         being analysed carries the same preselection the training split does
why:     the unfolded uncertainty is set by the events that reach the reco histogram, not by
         the truth integral, so two pipelines can unfold to the same truth normalisation
         from wildly different reco statistics -- and a shipped test split may carry no
         preselection at all
count:   2
from:    internal pipeline runs (episodes not included in this release)
