---
id: TASK-007
title: Implement actor pretraining and parameter-noise behavior policies
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
labels:
  - stage-2
milestone: m-1
dependencies:
  - TASK-006
references:
  - implementation_plan.md
type: task
ordinal: 7000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M2.2. Source: implementation_plan.md §§3–4, 7, 9, and §8 Stage 2.

Provide compatible pretrained actors and frozen reproducible behavior copies. Own supervised fitting objective/settings within the settled data contract and explicit Gaussian parameter perturbation. Exclude critic training and GPU execution. RANS models/exploration in §7 are inspection-only references.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Supported Python actor fits a small supervised fixture; artifact loading validates feature/action/architecture/precision compatibility and training provenance.
- [ ] #2 Behavior policies perturb every trainable weight and bias with independent Gaussian noise using explicit seed/scale, without modifying the base actor.
- [ ] #3 Tests establish zero-noise identity, reproducibility and independent exploration RNG; critic initialization is not coupled to actor fitting.
- [ ] #4 Fitting configuration and train/validation metrics are persisted; production pretraining has a bounded run handoff rather than a required long campaign.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
