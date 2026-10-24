---
id: TASK-008
title: Implement deterministic DPG snapshot contract and codecs
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
labels:
  - stage-2
milestone: m-1
dependencies:
  - TASK-002
references:
  - implementation_plan.md
type: task
ordinal: 8000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M2.3. Source: implementation_plan.md §§3, 6–7, 9, and §8 Stage 2.

Deployment requires immutable, independently identifiable DPG snapshots rather than legacy stochastic metadata. Own schema version, local codec, safe publication and validation. Exclude live framing/session management. Reference actor_device/protocol anchors in §7 are inspection-only.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Snapshot records supported MLP layout/activations, weights, precision, feature/action metadata, bounds, versions and integrity hashes; base version, behavior identity and deployment hash are distinct.
- [ ] #2 Local export and decode round-trip a deterministic fixture, with documented quantization tolerance and Python evaluation of exported weights.
- [ ] #3 Malformed, truncated, nonfinite, unsupported or hash-inconsistent snapshots fail before activation; immutable publication cannot expose partial artifacts.
- [ ] #4 Contract identifies DPG explicitly, contains no meaningless action likelihood/sigma fields and leaves legacy schemas untouched.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
