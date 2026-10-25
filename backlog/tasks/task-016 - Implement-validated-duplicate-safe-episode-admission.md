---
id: TASK-016
title: Implement validated duplicate-safe episode admission
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
updated_date: '2026-10-25 05:43'
labels:
  - stage-4
milestone: m-3
dependencies:
  - TASK-014
  - TASK-005
references:
  - implementation_plan.md
type: task
ordinal: 16000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M4.1. Source: implementation_plan.md §§5–6, and §8 Stage 4.

Replay must never learn from incomplete, conflicting or differently defined episodes. Own validation and exactly-once admission, distinct from later exactly-once update transactions. Exclude replay sampling/optimization.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Only complete successful episodes with matching hashes, chunks, row counts, schemas, provenance and objective identity are admitted.
- [ ] #2 Local-bin/global equal-bin/global-volume labels agree with validated final statistics; every supported observation layout is accepted correctly.
- [ ] #3 Repeated identical delivery admits once; conflicting retries, failed/incomplete episodes, malformed rows and incompatible return definitions are rejected.
- [ ] #4 Bounded synthetic tests cover all failure paths without requiring live CFD; any supported relabeling is explicit/versioned, never silent.
- [ ] #5 Summary v1 labels reconstruct from volume-weighted bin observed/reference means with bin-level normalization/error; fixed reference/floor/unit/population/mapping/boundary identities match independently expected artifacts. Unsupported rescoring/rebinning is rejected even if payload hashes were recomputed.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
TASK-005 handoff: validate summaries against the independently established run scoring_contract(mapping, reference), never the incoming summary contract itself. Reconstruct labels from bin-profile observed/reference weighted sums, volumes/counts under docs/returns.md summary v1. Only explicit same-fixed-contract absolute/squared or local_bin/global_equal_bin/global_volume changes are supported; persist selected settings/new label identity. Reject reference/floor/units/population/bin relabeling and rebinning, including rehashed payloads. Global-volume comparisons require unchanged partition. No admission implementation performed.
<!-- SECTION:NOTES:END -->
