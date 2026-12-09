---
title:
type: recipe
task:                      # analysis family; recipes are only retrieved within a family
id:                        # r-NNNN, stable
heads: []
train_events:
config: {}                 # the reusable configuration, flat and literal
scores: {}                 # what it achieved; the axis a search ranks on
cost_gpu_hours:
parent:                    # r-NNNN this was derived from, or null for a root
status: verified           # verified | superseded | stepping-stone
episode:                   # [[ep-NNNN]] that produced it
created: YYYY-MM-DD
updated: YYYY-MM-DD
confidence: medium
---

# <Recipe name>

**What it is:** <one line — the configuration, not the run>

## Configuration
<the literal knobs, copyable into a plan>

## Measured
| Metric | Value | Conditions |
|---|---|---|

## Lineage
<parent, what changed relative to it, and whether the change helped>

## Caveats
- <anything that makes this non-transferable>
