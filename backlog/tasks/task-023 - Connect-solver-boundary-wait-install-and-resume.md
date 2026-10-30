---
id: TASK-023
title: Connect solver boundary wait install and resume
status: In Progress
assignee:
  - '@openai'
created_date: '2026-10-24 22:16'
updated_date: '2026-10-30 18:05'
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

Connect the proven offline lifecycle to the live client without resetting flow or refreshing weights mid-episode. Own solver-side integration, user-facing live configuration and a thin launcher around the existing Python boundary service; exclude changes to Python learner algorithms and internals.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Solver delivers episode completion and waits without advancing or resetting flow. Native boundary commands follow the TASK-022 conversation; advancement resumes only after compatible in-memory snapshot validation, successful local installation and acknowledged activation for the intended episode. Lost activation replies are retried without reinstalling or advancing twice.
- [ ] #2 Snapshot activation precedes new-policy inference and preserves the already prepared RHS and retained fields without a forced refresh. At least one complete warmup step is excluded from collection; normal warmup-end preparation must replace all policy-dependent retained calculations before collection begins, according to the audited lifecycle.
- [ ] #3 Bounded scripted-client and real C++/Python loopback tests verify boundary ordering, immutable episode weights, policy provenance, replay-handoff release, retry-safe activation and failure stops. Scripted prepared-policy checks cover bookkeeping only; actual RHS/retained-field behavior requires the solver evidence in criterion #7, and old-policy preparation is permitted only in the excluded warmup.
- [ ] #4 Exactly one solver environment and one MPI rank are supported and enforced; explicit environment identity and separate solver launch, working-directory and connection ownership preserve a future multi-environment extension without implementing it. No per-cell Python callback, asynchronous learning, automatic process restart or silent old-policy continuation is introduced.
- [ ] #5 Live collection produces existing episode-format content in bounded host memory and delivers only at the boundary without mandatory payload files; offline output remains unchanged. Host RAM and GPU allocation budgets are preflighted separately, including retained episode/snapshot bytes and current/candidate evaluator overlap; allocation failure stops advancement without disk fallback. Document exclusions from total-process memory accounting.
- [ ] #6 Solver retains episode bytes until successful replay-handoff confirmation, releases them safely after retries, and installs snapshots directly from validated memory with explicit current/pending buffer lifetimes and safe GPU-work completion before evaluator destruction; receipt/validation alone cannot release episode data or report activation. At the finite episode limit, receive/validate the final publication and confirm finish without installing it or advancing an extra episode.
- [ ] #7 A bounded actual single-rank solver live-path smoke test runs four continuous episodes with one warmup and three collection steps each (16 flow steps total), using the Python boundary service and in-memory snapshot/episode delivery rather than a fixed snapshot sequence. Explicit smoke-only learner settings exercise both replay warmup and at least one successful actor-containing training cycle whose resulting behavior is installed and used by a subsequent episode. Evidence checks flow continuity, waiting/activation order, immutable episode weights, deployment provenance and current-policy preparation before collection. Record the exact validated inputs, settings, build/launch/check commands, resource/time/output limits and results; this is an integration check, not learning-quality or physical-validity qualification.
- [ ] #8 One human-edited TOML live-run configuration covers RL settings and explicit solver launch inputs; the separately managed CharLES input retains CFD setup with only minimal RL enablement/configuration linkage. Preparation validates overlapping assumptions without silently rewriting the CharLES input, automatically generates finite episode IDs and deterministic fixed/per-episode tracking records within bounded metadata, saves resolved settings, and gives a readable run summary and actionable errors. Users need not duplicate RL settings or manually list episodes; useful defaults and human-friendly memory units are supported.
- [ ] #9 One live-training launch command validates/prepares the run, starts the Python service, waits for listening readiness and launches CharLES as a separate child process using the configured command and working directory. Separate learner/solver logs, startup and child-process failure reporting, and shutdown cleanup are exercised in bounded tests; no automatic restart is attempted.
- [ ] #10 Explicit finite boundary deadlines and status intervals are serialized separately from active-transfer deadlines. Advance waits for synchronous training/publication only within the boundary deadline; reconnects preserve the original deadline and status requests never train. Normal completion proceeds directly through snapshot transfer, installation and activation acknowledgement to resume without polling delay. Exhausted waits/retries or training/installation failures stop advancement; timeout does not imply update rollback or cancellation.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review current native lifecycle, collection, transport and Python boundary APIs; preserve offline behavior and project-local ownership.
2. Add test-first native boundary commands and wait/install/activate ownership, then connect in-memory episode collection with separate host/GPU preflight.
3. Add human-edited TOML preparation and bounded tracking/episode schedule generation, then a separate-process service/solver launcher and failure cleanup tests.
4. Run bounded CPU/native scripted and real Python/C++ loopback checks.
5. After explicit resource/input approval, rebuild and run a fresh four-episode/16-step actual solver integration check using real admission/replay/training/publication; independently check continuity, provenance and collection preparation.
6. Document exact settings, commands, evidence, memory exclusions and remaining qualification gates; finalize only verified criteria.
<!-- SECTION:PLAN:END -->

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

Initial inspection: prerequisites TASK-015/021/022 completed; working tree initially clean. Reviewed current boundary conversation and native adapter/episode/row/solver bridge code. No source edits or tests/build/device/CFD execution yet. Actual solver criterion requires renewed approval of concrete build/device/CFD budget; historical Stage-3 permissions explicitly do not carry forward. Asking user to approve fresh run using retained Stage-3 CFD inputs and smoke-only learner settings before proceeding.

User approved proposed fresh-run inputs and bounded CPU/build/idle-GPU/CFD budget in this conversation: CPU one numerical thread <=300s/command <=20min total <=2GiB; builds <=2 jobs <=1800s/build <=16GiB host <=5GiB new build files; idle GPU only; actual solver <=2 fresh attempts each exactly16 flow steps <=300s, <=1GiB combined run outputs. Reuse retained Stage-3 mesh/restart/reference, smoke learner minimum_episodes2 batch4 critic1 actor1, production defaults unchanged.

Implemented initial live native owner, kind9, in-memory rows, TOML preparation and launcher. First full CPU suite1272 passed182 existing opt-in skips125.59s; device regressions182 passed78.86s on idle GPU4. First actual fresh16-step run v2 completed through real replay/critic+actor cycles in81.68s, peak host844812KiB, ~314MiB solver diagnostics; compact transaction/provenance reports retained without payload files. Added stronger optional source-row and byte-preservation smoke audits; second authorized solver attempt v3 failed during setup (inspection underway). No third solver attempt authorized under current two-attempt budget.

Second approved attempt v3 stopped before any flow step: optional preservation audit reports invalid/null array extent during initial boundary. Native header is included before solver-local GPU pointer definitions; likely early name lookup resolves outer-scope pointers for retained fields. Must bind forward declarations to actual selected-solver namespace and verify, not weaken audit. First v2 run remains successfully completed real live loop (4 episodes/16steps, warmup then three successful critic+actor cycles). Two-attempt authorization now exhausted; request one additional fresh16-step <=300s run, still <=1GiB combined run output. No unapproved third run. Current task remains In Progress and acceptance unchecked; further focused tests/documentation/finalization pending.

User explicitly approved one additional fresh16-step solver test <=300s on an idle GPU, still within original1GiB combined run-output ceiling. Resume with pointer binding fix and focused tests before this third and final currently authorized attempt.

Third authorized solver attempt v4 stopped before any flow step (58.73s, host844552KiB). Inspection now identifies the remaining null exactly: pack_state_d is allocated only inside #ifdef BUILD_HIP in the selected solver; it is not retained CUDA storage. Corrected CUDA audit to cover the15 actually allocated CUDA arrays, retaining RHS/flow/SGS derivative checks; did not permit null fields or weaken byte comparisons. Added CPU namespace regression with deliberately null outer buffers and null HIP-only pack_state;16 focused preparation/binding tests pass. Expanded real native/Python loopback checks cover lost activation, replay-handoff, advance and finish replies;24 focused cases passed before v4. Source-row checker separately CPU-verified against all1024 retained Stage3 rows with unchanged feature/viscosity bounds. No further solver attempt run; another fresh attempt requires user approval. First v2 actual live16-step success remains historical; stronger actual preservation/source audit still unverified. Combined solver diagnostic output ~324MiB, below1GiB.

User approved one more fresh16-step <=300s idle-GPU test after the identified HIP-only buffer correction; combined run-output ceiling remains1GiB. Fourth authorized actual solver attempt will use a fresh v5 identity/directory and rebuilt project-local audit executable. No longer CFD run or additional attempt is authorized.
<!-- SECTION:NOTES:END -->
