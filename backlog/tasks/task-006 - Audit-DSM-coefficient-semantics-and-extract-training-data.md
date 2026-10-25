---
id: TASK-006
title: Audit DSM coefficient semantics and extract training data
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
updated_date: '2026-10-25 06:29'
labels:
  - stage-2
milestone: m-1
dependencies:
  - TASK-002
references:
  - implementation_plan.md
type: task
ordinal: 6000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M2.1. Source: implementation_plan.md §§4, 7, 9, and §8 Stage 2.

DSM evaluated outputs may differ from executed SGS coefficients. Inspect actual DSM outputs/kernels before settling label meaning. Own raw/effective label decision, C_S² conversion, bounds handling, sampling and train/validation separation. Exclude actor fitting. Inspect solver anchors listed in §7; do not import reference implementations.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Documented source-to-label audit distinguishes raw coefficient, mapped action and capped effective viscosity; chosen label conversion is explicit and justified.
- [ ] #2 Local extractor produces a small traceable fixture with mesh/case, features, kernel conventions, label definition, bounds and provenance.
- [ ] #3 Out-of-bounds treatment and sampling/split policy are explicit; train/validation separation is checked and incompatible/nonfinite data rejected.
- [ ] #4 Bounded extraction tests validate conversions and metadata; large DSM acquisition/extraction is handed off with commands and required inputs.
- [ ] #5 Source audit establishes whether WRITE_SNAPSHOT .sles can provide synchronized DSM labels and compatible features; document exact required selectable fields, mesh/cell mapping, output timing/freshness and any missing instrumentation before user acquisition.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User clarification (scope/decisions; implementation not started):
- Audit must confirm whether CharLES WRITE_SNAPSHOT .sles output can supply sufficient synchronized DSM training data, including exact selectable field names, host/device freshness, output timing, mesh/owned-cell identity and local read support. Provide a verified field list/input example before user launches acquisition; do not assume restart/output availability implies suitable labels.
- User will run a new Re550 DSM simulation on the same mesh as previous tasks and owns CFD acquisition; no solver run is authorized here.
- Preserve source quantities/provenance and derive explicitly named direct C_S^2 targets. Exclude cells affected or potentially affected by viscosity caps rather than learning capped targets; audit must define reliable detection and handling of ambiguous/degenerate inversion.
- Prefer excluding action-out-of-bounds rows rather than clipping them; exact policy/tolerances to be confirmed after data inspection. Keep raw data and report exclusion counts.
- All owned cells eligible; uniform cell sampling. User expects approximately five snapshots: four training, one validation, separated by whole snapshot with explicit membership. Snapshot spacing/correlation remains a documented limitation, not independent-case validation.
- Extraction format/interface, metadata and bounded CPU test/fixture budget remain local task responsibilities; CFD collection budget/launch is user-owned. No acceptance criteria verified by this clarification.
<!-- SECTION:NOTES:END -->
