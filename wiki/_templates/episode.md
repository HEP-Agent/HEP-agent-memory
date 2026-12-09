---
title:
type: episode
task:                      # analysis family — scopes all retrieval, e.g. tt2l-quantum-correlation
run:                       # <project>/<run_name> as it appears in the pipeline
date: YYYY-MM-DD
mode: independent          # independent | warm-start
artifacts:                 # path to the immutable run dir; this page's raw/ analogue
commits:
  pipeline:                # evenet-agent .claude SHA, or unavailable
  wiki:                    # wiki SHA the planner actually read
  playbook:                # playbook SHA the planner actually read, or none
heads: []                  # EveNet heads trained
outcome: success           # success | partial | failed
cost:
  gpu_hours:
  wall:
scores:
  process: {amendments: , stage_retries: }
  ml:      {}
  physics: {}
verified_by: none          # closure | published-benchmark | cross-run | none
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
confidence: medium
---

# <Run title>

**One-line:** <what this run set out to do and whether it got there>

## Outcome
<the headline numbers, with units and conventions stated>

## Decisions and their drivers
| Decision | Chosen | Driver |
|---|---|---|
|  |  | (per [[page]]) / measured / user ruling |

## Failures
<Numbered. Each one cites `artifacts:<file>:<line>` or a log. This is the section a
future planner may read in warm-start mode — write it for someone who has to avoid
this, not for someone reconstructing what you did.>

1. **<short name>** — <what happened, what it cost, how it was found>
   (`<artifacts path>`)

## Deltas emitted
| Op | Target | Content |
|---|---|---|
| ADD/EDIT/UPVOTE/DOWNVOTE | playbook P-NNN | <one line> |
| ADD/SUPERSEDE | recipe r-NNNN | <one line> |

## Confirms / contradicts
- <other episode> on <point>

## Related
[[page]] · [[recipe]]
