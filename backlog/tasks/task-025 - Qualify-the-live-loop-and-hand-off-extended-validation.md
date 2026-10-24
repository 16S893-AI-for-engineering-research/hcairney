---
id: TASK-025
title: Qualify the live loop and hand off extended validation
status: To Do
assignee: []
created_date: '2026-10-24 22:16'
labels:
  - stage-5
milestone: m-4
dependencies:
  - TASK-024
references:
  - implementation_plan.md
type: task
ordinal: 25000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M5.5. Source: implementation_plan.md §8 Stage 5; §§3, 5–6, and §8 Stage 5.

Join live components in a small reproducible synchronous run. Own integration harness and narrow integration fixes; exclude extended training campaigns and scientific conclusions.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A bounded multi-episode single-environment smoke case retains continuous flow and verifies exact base/behavior/deployment provenance.
- [ ] #2 Weights are immutable through warmup/collection; new-policy prepared fields are refreshed and one update transaction follows each admitted training episode.
- [ ] #3 Local/global labels match independently checked final statistics; duplicate delivery cannot duplicate updates.
- [ ] #4 Longer live-validation handoff includes validated configuration, resource/time budget, launch/resume/analysis commands, artifacts and failure criteria; pending evidence is explicit.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
