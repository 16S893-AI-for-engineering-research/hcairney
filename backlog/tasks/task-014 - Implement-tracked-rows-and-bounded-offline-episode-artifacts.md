---
id: TASK-014
title: Implement tracked rows and bounded offline episode artifacts
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
updated_date: '2026-10-25 05:43'
labels:
  - stage-3
milestone: m-2
dependencies:
  - TASK-011
  - TASK-012
  - TASK-013
  - TASK-008
references:
  - implementation_plan.md
type: task
ordinal: 14000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M3.4. Source: implementation_plan.md §§3, 6–7, 9, and §8 Stage 3.

Offline artifacts establish the transport/replay contract without live service complexity. Own aligned gathering, row/chunk/manifest schemas, integrity and bounded buffering. Exclude learner admission and socket transport. Inspect rollout/protocol reference patterns in §7 only.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Rows record episode/environment, global cell/bin ID, step/time, independent actor/critic observations and mapped action actually executed by the deployed snapshot; coordinate-only critics work.
- [ ] #2 Metadata includes schema/artifact identities, base/behavior/deployment provenance, noise settings, timing/cadence/selection, bin summaries, clipping/caps and chunk counts/hashes.
- [ ] #3 Chunked output stays pending until final completion; bounded allocations, complete chunk validation and conflicting retry rejection are exercised.
- [ ] #4 Small fixtures verify observation/action/sample alignment, all-cell statistics versus tracked rows and corruption/missing-chunk detection.
- [ ] #5 Episode artifacts retain the TASK-005 summary v1 source quantities and fixed scoring identities, plus selected mode/error; tracked rows never substitute for the full scored population. Derived labels must reconstruct from the validated source summary.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
TASK-005 scoring handoff: episode bin summaries must retain summary v1 observed/reference volume-weighted velocity sums, volumes/counts, calculation version and fixed mesh/population/reference/floor/unit/mapping/boundary identities (docs/returns.md). Do not retain obsolete individual-cell error sums as sufficient statistics. Bin-profile means precede normalization/error; default global_volume/absolute. Serialize selected mode/error and objective identity; preserve separate lower/centreline/upper bins and count centreline once. This updates requirements only; no artifact implementation performed.
<!-- SECTION:NOTES:END -->
