---
id: TASK-023
title: Connect solver boundary wait install and resume
status: To Do
assignee: []
created_date: '2026-10-24 22:16'
updated_date: '2026-10-30 16:04'
labels:
  - stage-5
milestone: m-4
dependencies:
  - TASK-021
  - TASK-015
references:
  - implementation_plan.md
type: task
ordinal: 23000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M5.3. Source: implementation_plan.md §§3, 7, and §8 Stage 5.

Connect the proven offline lifecycle to the live client without resetting flow or refreshing weights mid-episode. Own solver-side integration only; exclude Python learner internals.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Solver delivers episode completion and waits at a boundary while retaining flow; only validated compatible snapshots can resume advancement.
- [ ] #2 Snapshot activation precedes new-policy inference and preserves the already prepared RHS and retained fields without a forced refresh. At least one complete warmup step is excluded from collection; normal warmup-end preparation must replace all policy-dependent retained calculations before collection begins, according to the audited lifecycle.
- [ ] #3 Scripted-client bounded tests prove immutable episode weights, correct provenance and no stale-policy prepared fields.
- [ ] #4 Single-rank/single-environment constraints and failure behavior are explicit; no per-cell Python callback is introduced.
- [ ] #5 Live collection produces existing episode-format content in bounded host memory and delivers only at the boundary without mandatory payload files; offline output remains unchanged, total live memory is preflighted and allocation failure stops advancement without disk fallback.
- [ ] #6 Solver retains episode bytes until successful replay-handoff confirmation, releases them safely after retries, and installs snapshots directly from validated memory with explicit current/pending buffer lifetimes; receipt/validation alone cannot release episode data or report activation.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved TASK-021 in-memory live-path handoff (requirements only; no implementation): add a live collection sink retaining the full existing encoded episode in bounded host memory, then send at the episode boundary; no mid-collection network streaming initially. Preserve existing offline file writer and scientific/timing/provenance contracts. No mandatory episode-payload/deployment-snapshot files or silent disk fallback in live mode. Default encoded episode ceiling remains configurable 256 MiB; this is additional to existing collection buffers, so preflight/document conservative total live host budget before advancement and fail explicitly on allocation errors. Retain encoded episode through reconnect/resend until TASK-022 confirms successful replay insertion and recorded handoff, then release; receipt/validation alone is insufficient. Decode/install snapshots directly from validated bytes; retain current/pending snapshots while needed for activation/retry and release superseded buffers only once safe. Snapshot receipt is not activation. One environment/rank/connection/pending episode initially. Python listens on loopback TCP; solver connects. Transport deadlines/reconnect settings are in TASK-021; specify separate boundary wait behavior so training is not mistaken for stalled transfer. No silent old-policy continuation or process-restart recovery. Optional solver/install timing is separate from transport timing. Multiple solver environments feeding one learner is deferred. See TASK-021 approved design notes for full contracts.
<!-- SECTION:NOTES:END -->
