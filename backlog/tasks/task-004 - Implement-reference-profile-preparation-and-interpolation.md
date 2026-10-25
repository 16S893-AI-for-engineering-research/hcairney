---
id: TASK-004
title: Implement reference-profile preparation and interpolation
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
updated_date: '2026-10-25 04:29'
labels:
  - stage-1
milestone: m-0
dependencies:
  - TASK-001
references:
  - implementation_plan.md
type: task
ordinal: 4000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M1.4. Source: implementation_plan.md §§5, 9, and §8 Stage 1.

Stable cell references and denominators are necessary for comparable episode returns. Own source format, coordinate conversion, units, coverage and optional half-profile mapping. Exclude solver-time statistics.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Linear point interpolation supplies fixed U_ref per scored cell without silent extrapolation; explicit symmetry mapping preserves separate upper/lower statistics.
- [ ] #2 Denominators equal max(abs(U_ref), U_floor); floor is finite, positive, fixed across episodes and defaults to 1.0 in scoring units, not friction velocity.
- [ ] #3 Artifact records source hash, units, mapping, interpolation method and compatible mesh/population identity.
- [ ] #4 Fixtures verify interpolation, coverage failures, nonfinite inputs, unit/mapping validation and normalization-floor behavior.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved reference contract (clarification only; implementation not started):
- Source files are reference/Re*/profiles/*.prof. Inspected Re180, Re550, Re950 and Re2000: percent-comment headers; column 1 is y/h, column 3 is U+; all four span y/h = 0 to 1. Select the source file explicitly per configuration; no implicit Reynolds-number selection. Initial example/default case remains to be chosen.
- Mesh walls are y = -1 and +1, h = 1, centre y = 0. Map a solver coordinate to the half-profile coordinate with eta = 1 - abs(y), then linearly interpolate column 3 against column 1. Reflect the same streamwise velocity onto both halves (no sign reversal); retain separate upper/lower statistics. Reject out-of-domain coordinates and insufficient source coverage; no silent extrapolation.
- Do not use column 2 (y+) or derive coordinate/velocity scaling from solver wall stress: wall-model tau_wall is not reliable for this purpose. Although the source labels column 3 U+, use those numerical values directly as solver/scoring velocity units by the agreed driving convention. Record this explicit unit interpretation; do not apply a runtime friction-velocity conversion. The user intends to drive the flow to the selected reference centreline velocity; implementing that driving is outside task 4.
- U_floor = 1.0 in these scoring units, finite, positive and fixed across episodes; denominator = max(abs(U_ref), U_floor).
- Implement CPU preparation/validation and a reusable interpolation routine now. Actual interpolation at CharLES startup is the intended later integration; do not claim solver integration in this task. Serialize source identity, mapping, units interpretation, interpolation/floor settings and compatible mesh/population identity.
- Source inspection found tiny nonzero wall values in some profiles (including a small negative value for Re180). Recommendation: preserve supplied finite values rather than silently clamp or rewrite endpoints; normalization already uses abs(U_ref).
No implementation, GPU/CFD run, or acceptance-criterion verification performed. Only bounded read-only source inspection was run.
<!-- SECTION:NOTES:END -->
