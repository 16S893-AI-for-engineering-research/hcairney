---
id: TASK-004
title: Implement reference-profile preparation and interpolation
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-25 04:43'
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

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse reviewed TASK-001/TASK-003 config, mesh reader and mesh-scoped IDs; add a bin-independent reference contract and strict optional TOML section.
2. Test-first profile parsing, reflected linear interpolation and frozen normalization floor; prepare deterministic versioned JSON with source samples/provenance and complete scored-cell alignment.
3. Add explicit reference-prepare and read-only reference-validate commands, associated-mesh checks, runnable Re550 examples and schema/successor documentation.
4. Run deterministic CPU regression, corruption/coverage/settings fixtures and bounded real Re550 preparation/validation smoke; record exact results and limitations.
Budget: <=120 seconds per CPU command, <=10 minutes total test execution, <=4 supplied-mesh reads. No GPU, CharLES startup, CFD or expensive/long validation.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Agreed implementation handoff (clarification only; implementation not started):

Purpose: prepare fixed per-cell reference streamwise velocities and normalization denominators for TASK-005, independently of solver-time statistics.

Source and example:
- Read reference/Re*/profiles/*.prof: whitespace-separated numerical rows with percent-comment headers. Column 1 is y/h; column 3 is U+. Ignore column 2 (y+) and unrelated statistical columns. Inspected Re180, Re550, Re950 and Re2000; all span [0,1].
- User selected reference/Re550/profiles/Re550.prof for the runnable example. Its centreline column-3 value is 20.990166. Select the source file explicitly in configuration; no implicit Reynolds-number selection or hard-coded universal Re550 default.

Coordinates, scaling and interpolation:
- Mesh walls y = -1,+1; h = 1; centre y = 0. For each scored cell use eta = 1 - abs(y), then linear point interpolation of column 3 against column 1. Reflect velocity without changing its sign; preserve separate upper/lower scoring statistics.
- Reject out-of-domain cells, insufficient coverage, malformed/nonfinite required data and invalid interpolation coordinates (including duplicate or non-increasing source coordinates). Do not silently extrapolate, sort, merge, clamp or rewrite source samples. Retaining supplied finite near-zero wall values is the conservative implementation choice; no endpoint correction was requested.
- Use column-3 numerical U+ values directly as solver/scoring velocity units under the user-approved driving convention. Record both the original source label and this explicit interpretation. Do not use solver tau_wall, y+, or runtime friction-velocity conversion. The user intends to drive the flow to the selected reference centreline velocity; implementing or validating that flow driving is outside TASK-004.
- U_floor defaults to 1.0 in these scoring units; require finite positive values and freeze the selected floor across episodes. Denominator = max(abs(U_ref), U_floor).

Deliverables and boundary:
- CPU preparation/validation tool, reusable interpolation routine, closed TOML configuration extension, runnable Re550 example, documentation and deterministic tests. Actual CharLES startup connection is deferred; no GPU/solver work or scientific validation is required here.
- Produce a versioned prepared artifact containing per-scored-cell U_ref and denominator values aligned to the existing mesh-scoped cell IDs, plus source hash/provenance, original and scoring unit interpretation, mapping, interpolation/floor settings, and compatible mesh/population identity. Retain enough profile information to support reuse of the same interpolation contract at later startup integration. Exact schema, file format, command names and module layout are implementation choices; document them.
- Reuse existing mesh loading, cell-ID/population and identity conventions from TASK-003; inspect docs/mesh-bins.md and src/channel_sgs/{mesh_io,mesh_bins,mesh_workflow}.py before implementation. Do not introduce a second cell numbering convention or couple references unnecessarily to a particular bin partition. All physical owned cells are scored; exclude solver halos.
- Read docs/configuration.md and existing config/inspection/CLI code; follow strict unknown-field rejection, config-relative paths, resolved settings/identity reporting and truthful validation status. Preparation writes only explicitly requested outputs; validation/inspection does not write.
- Test hand-computed interpolation/endpoints, reflected equality with distinct cell IDs/sides, coverage failures, malformed/nonfinite/duplicate/unordered source coordinates, unit/mapping validation, floor behavior (including zero/negative reference values), deterministic artifacts and incompatible mesh/population rejection. Include a bounded real Re550 preparation/validation smoke test on the available mesh if practical.
- No further user decisions block implementation. Record an explicit bounded CPU test budget before execution; no GPU/CFD or expensive runs authorized. Review TASK-001/TASK-003 handoffs and current code before recording the implementation plan.

Task remains To Do. No implementation or acceptance-criterion verification performed; only bounded read-only source inspection so far.

Reviewed prerequisite handoffs and current mesh/config/CLI code; baseline 221 CPU tests passed (1.95 s). Test-first missing interpolation API and missing reference CLI failures reproduced. Implemented bin-independent per-cell JSON reference, strict settings and explicit prepare/validate. Current suite 300 passed (4.32 s). Bounded Re550 smoke succeeded with two supplied-mesh reads: 133120 cells, 2048 centreline cells at 20.990166, default scoring-unit floor 1.0, source/associated mesh verified, read-only validation preserved artifact bytes/mtime. No solver/GPU/CFD. Remaining documentation, clean-wheel regression and final review.
<!-- SECTION:NOTES:END -->
