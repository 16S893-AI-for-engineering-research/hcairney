---
id: TASK-023
title: Connect solver boundary wait install and resume
status: To Do
assignee: []
created_date: '2026-10-24 22:16'
updated_date: '2026-10-30 16:37'
labels:
  - stage-5
milestone: m-4
dependencies:
  - TASK-015
  - TASK-021
  - TASK-022
references:
  - implementation_plan.md
  - docs/live-boundary.md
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
- [ ] #7 A bounded actual single-rank solver live-path smoke test runs four continuous episodes with one warmup and three collection steps each (16 flow steps total), using the Python boundary service and in-memory snapshot/episode delivery rather than a fixed snapshot sequence. Explicit smoke-only learner settings exercise both replay warmup and at least one successful actor-containing training cycle whose resulting behavior is installed and used by a subsequent episode. Evidence checks flow continuity, waiting/activation order, immutable episode weights, deployment provenance and current-policy preparation before collection. Record the exact validated inputs, settings, build/launch/check commands, resource/time/output limits and results; this is an integration check, not learning-quality or physical-validity qualification.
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

User-approved conversation clarification (requirements only; implementation is not authorized by this update).

- Reuse the audited episode lifecycle, collection routines and evaluator; add a separate native boundary owner for connections, episode/snapshot ownership, installation confirmation and permission to resume. No networking in per-cell inference or collection.
- Extend the existing human-edited TOML configuration approach into a live-run configuration. Keep the separately managed CharLES input responsible for CFD setup; keep RL settings primarily in TOML, with only the minimal solver enablement/configuration reference. Validate overlapping assumptions, including timestep, without silently rewriting the CharLES input. Generate internal machine-readable settings rather than requiring duplicate manual configuration. Use grouped settings, useful defaults, friendly memory units where practical, actionable errors and a preparation summary.
- Preparation automatically generates a finite episode-ID schedule and existing deterministic tracking records; users do not manually list episodes. Fixed tracking stores one shared selection; per-episode tracking prepares bounded selections using existing rules. Future policy snapshots are received during execution, not predetermined. Check ownership, metadata and memory limits before advancement.
- One live-training launch command validates/prepares inputs, starts the Python service, waits for listening readiness and launches CharLES as a separate child process with explicit command/working directory. Preserve separate logs, report failures and clean up child processes on shutdown. No automatic solver restart. The launcher may host the sequential Python service itself; solver and learner remain separate processes communicating over loopback TCP.
- Preserve explicit environment identity and separate solver launch/working-directory/connection ownership so multiple concurrent solver processes can be supported later. Enforce exactly one environment/rank now; multi-environment connections, scheduling and learning semantics remain out of scope.
- Implement native wire kind9 and follow the TASK-022 publication/snapshot/activate, deliver/handoff/release/advance and next-snapshot/activate conversation. Final boundary receives/validates the final publication and calls finish without installing it or authorizing an extra episode.
- Fully validate and allocate a candidate before replacing the local actor. Install only while waiting, without inference or forced field refresh; confirm activation to Python before allowing flow advancement. Lost confirmation retries use the same snapshot/episode without reinstalling or advancing twice. Release superseded evaluators only after their GPU work is safe; encoded snapshot ownership remains explicit. Installation failure stops advancement with no old-policy fallback.
- Solver sends advance to request one Python training cycle; Python replies when training/publication completes. In normal operation receive/validate/install the next snapshot, obtain activation acknowledgement and resume immediately, with no periodic-poll delay or flow reset. Preserve the normal excluded warmup step.
- Active-transfer deadlines and finite boundary deadlines are distinct. Advance may wait for synchronous training within the boundary deadline, never indefinitely. Preserve the original deadline across reconnects. Status requests only inspect progress and may be serviced only between synchronous Python operations. A timeout neither rolls back updates nor guarantees cancellation; hard hung-process termination is separate. Actual run values must be explicit; tiny test fixture values are not production tuning.
- Preserve offline file output; live collection uses the existing memory writer and moves completed contents into the sender without unnecessary whole-episode copies. Retain episode bytes until recorded replay handoff authorizes release. Preflight host RAM and GPU allocation budgets separately, including candidate/current evaluator overlap and retained current/pending snapshot bytes; payload accounting is not a total-process memory guarantee. No disk fallback.
- Verify in layers: bounded CPU/native scripted and real C++/Python loopback checks, then separately budgeted solver/device checks for waiting-state preservation, continuous step/time, immutable weights and current-policy preparation before collection. Record unavailable checks as unverified. Larger fault campaigns and qualification remain TASK-024/025; expensive GPU/CFD or long runs require explicit approval.

No major design decisions remain for implementation. Implementer should resolve/document exact TOML layout, CLI names, generated-file layout, subprocess shutdown mechanics, conservative memory formulas and bounded test budgets. Real-run inputs and numerical settings are required before execution, not before implementing configurable interfaces. Keep To Do/unassigned and acceptance/DoD unchecked; no source changes, tests or milestone completion claimed.

User-requested verification clarification: include a short actual solver integration test in TASK-023, using the Stage-3 four-episode, one-warmup-plus-three-collection-step pattern as the baseline (16 flow steps). Replace the predetermined snapshot source with the real Python admission/replay/training/publication path; retain independent checks of solver lifecycle, records and flow continuity. Four episodes with the default minimum_episodes=8 would exercise only not_ready, not optimizer updates. Recommended smoke-only settings are minimum_episodes=2, batch_size=4 and one critic then one actor step per ready cycle, so episodes 3 and 4 can execute behaviors published after actual updates; validate these settings and input compatibility before running. Preserve production defaults and label tiny settings as integration-only. Do not require equality with the old fixed-policy trajectory once policies differ, or infer CFD safety/useful learning from this test. The final configured episode publishes a final behavior but finish does not install it or advance an extra episode. This records requested test scope, not approval for an unbounded build/run; inspect current build/input identities and declare concrete CPU/GPU/build/CFD/time/memory/output budget before execution, obtaining explicit approval for expensive work. The test is not yet executed or passed.
<!-- SECTION:NOTES:END -->
