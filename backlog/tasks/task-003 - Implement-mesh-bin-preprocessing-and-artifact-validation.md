---
id: TASK-003
title: Implement mesh-bin preprocessing and artifact validation
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
labels:
  - stage-1
milestone: m-0
dependencies:
  - TASK-001
references:
  - implementation_plan.md
type: task
ordinal: 3000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M1.3. Source: implementation_plan.md §§5, 9, and §8 Stage 1.

Scoring and stratified tracking need one frozen mesh-informed population mapping. Own bin count settings, layer tolerance, balancing, centreline ties and boundary rules. Exclude live solver reductions.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Preprocessing reads persistent global IDs, signed wall-normal coordinates and positive finite volumes; constructs contiguous nonempty bins separately per half without splitting a layer.
- [ ] #2 Artifact records mesh identity, settings, boundaries, global-ID membership, counts, volume sums and scored/eligible population excluding halos.
- [ ] #3 Invalid volumes, duplicate ownership, missing/overlapping membership and impossible bin requests are rejected.
- [ ] #4 Small fixtures verify complete coverage, half separation, unequal volumes, grouping tolerance, centreline ties and deterministic boundary membership.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
