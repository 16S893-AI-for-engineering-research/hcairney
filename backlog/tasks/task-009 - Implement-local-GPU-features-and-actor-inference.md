---
id: TASK-009
title: Implement local GPU features and actor inference
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
labels:
  - stage-2
milestone: m-1
dependencies:
  - TASK-008
references:
  - implementation_plan.md
type: task
ordinal: 9000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M2.4. Source: implementation_plan.md §§4, 7, and §8 Stage 2.

All owned-cell inference must remain GPU resident with numerical definitions matching the references. Own local pi5/pi10/filter construction and the supported initial MLP on the solver stream. Exclude SGS application, collection and arbitrary architecture support. Inspect actor_cuda/rollout_cuda anchors in §7. Scope-review point: if filtering/inference cannot fit a focused session, stop and propose a split rather than expand silently.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Local device implementation preserves reference feature definitions and computes filtered features whenever either configured model needs pi10 without conflating actor/critic schemas.
- [ ] #2 Supported snapshot inference runs for owned cells on the solver stream without per-cell Python callbacks or reference-project build/runtime dependencies.
- [ ] #3 Bounded Python/device parity fixtures cover supported features, architectures, clipping cases and precision tolerances.
- [ ] #4 GPU prerequisites and exact parity commands are documented; unavailable GPU checks remain explicitly blocked, not replaced by a claim from mocks.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
