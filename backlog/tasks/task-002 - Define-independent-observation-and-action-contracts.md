---
id: TASK-002
title: Define independent observation and action contracts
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
ordinal: 2000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M1.2. Source: implementation_plan.md §§2, 4, 7, 9, and §8 Stage 1.

Independent schemas prevent actor/critic feature conflation and coefficient misinterpretation. Own schema identifiers/order/dimensions/scaling/precision, signed eta, supported initial MLP activations/layout and clipping endpoint derivative decisions. Exclude GPU arithmetic and model fitting.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Versioned actor and critic contracts permit pi5/pi10 actors and independently selected pi5/pi10 critics with optional signed eta or coordinate-only Q(eta,a); action is always a separate critic argument.
- [ ] #2 Direct clipped C_S² bounds are finite, nonnegative and strictly ordered; bounds are distinguished from solver viscosity limits and future signed actions are not accepted.
- [ ] #3 Supported architecture/activation set, learner/deployment precision, clipping endpoint derivative and feature numerical definitions are explicit and serialized.
- [ ] #4 Bounded schema/compatibility tests cover every allowed observation pairing, invalid configurations, eta convention and endpoint semantics; GPU feature implementation is not required here.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
