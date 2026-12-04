---
id: TASK-026
title: Implement consistent-boundary checkpoint capture
status: Done
assignee:
  - '@openai'
created_date: '2026-10-24 22:16'
updated_date: '2026-10-31 18:53'
labels:
  - stage-6
milestone: m-5
dependencies:
  - TASK-025
references:
  - implementation_plan.md
type: task
ordinal: 26000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M6.1. Source: implementation_plan.md §8 Stage 6; §§3, 6, 9.

Purpose and scope
A learner-only checkpoint cannot restart a continuing simulation. Implement consistent-boundary capture, solver capture integration and a complete, versioned checkpoint manifest. TASK-027 owns restore execution, interrupted-episode recovery and actual solver validation. Restart continues an interrupted run toward its original endpoint; extending a normally completed run is explicitly out of scope.

Agreed capture contract
Capture after a completed episode has been handed to replay, its learning cycle has completed (including a legitimate not_ready outcome), and the next immutable policy has been published, but before next-episode activation. Keep the solver paused during capture. Do not capture mid-collection, mid-update or failed/partially applied cycles. Record the final boundary as completed without authorizing another episode.

Audit the selected solver before fixing the exact capture hook: establish what result.sles saves, what startup rebuilds, and which policy/prepared fields are needed to reproduce the uninterrupted next-step sequence. A restart hash alone does not prove restart completeness. Permit old-policy installation/preparation where the audit establishes it is necessary, but do not prescribe or add an extra old-policy step. Save any additional required state or document explicit limits. Bring back material scope changes or choices that alter uninterrupted-continuation requirements for user approval.

Save retained replay directly, including arrays, metadata and insertion order, rather than relying on admission history or released live payloads. Save actor/critic weights, both optimizer states, all applicable RNG states, exploration/base-policy/update/episode counters, transaction history needed to prevent duplicate updates, current and pending policy provenance/bytes, tracking-plan position, configuration/schema/build identities and the matching solver restart association. Process-local connections and expired monotonic deadlines are not reusable continuation state.

Run storage
Restructure live-run storage into one persistent parent with shared configuration/tracking/input information, execution-segment subdirectories holding solver/learner logs and outputs, and a checkpoint area. A future restore creates a fresh sibling segment without modifying previous segment outputs. Preserve persistent run/environment identity and record segment/checkpoint lineage. TASK-026 defines and saves that contract; TASK-027 implements restore startup. Copy small configuration/tracking/reference artifacts; allow large immutable inputs such as mesh to remain external with mandatory hash validation. Store the matching flow restart inside the checkpoint. Exact directory names remain an implementation choice.

Checkpoint policy
Default periodic interval is 100 completed episodes, counted across the persistent run, with an explicit final-only option. Always capture on normal completion, without duplicating an already captured identical final boundary. Final checkpoints represent completed runs, not permission to extend them. Stop on capture failure and report final-checkpoint failure distinctly from successful training completion. Keep only the latest committed checkpoint by default, with an option to retain all checkpoints. Stage and verify a replacement before publishing it or deleting the previous valid checkpoint; budget temporary space for both.

Compatibility, resources and verification
Initial support is the existing single-environment, single-rank, unchanged-mesh setup with compatible pinned solver/learner builds and numerical settings. Target continuation as though execution had not stopped in that pinned environment; do not promise identical results across different hardware/software. Choose, justify and serialize finite capture memory/storage/time limits during implementation, including interaction with boundary deadlines, using existing project budget guidelines. Review prerequisite handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.

TASK-026 verification is a solver audit plus bounded deterministic state-export, fake-boundary, integrity and interrupted-publication tests. Actual GPU/CFD solver capture/restart smoke tests and uninterrupted-versus-restarted comparisons are explicitly deferred to TASK-027. Document that distinction; mocks do not establish solver restart equivalence. No GPU/CFD execution is authorized by this task update. Long validation remains a documented handoff requiring explicit approval.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A documented solver audit identifies saved/rebuilt flow, controller and prepared state, the required old/next-policy sequence, safe capture hooks and restart limits. The implemented handshake captures after episode handoff/cycle/next publication and before next activation while paused, binding solver step/time/restart hashes to the completed transaction and policy provenance; failed or partial cycles are rejected.
- [x] #2 The versioned checkpoint saves actor/critic weights and both optimizers; retained replay arrays, metadata and insertion order; all applicable RNG states and continuation counters; duplicate-update history; current/pending immutable policies and provenance; run/environment/episode/tracking position; configuration/schema/build identities; and required solver restart state. Admission records or a learner-only artifact are not presented as a complete flow restart.
- [x] #3 Live-run storage has a persistent parent for shared inputs/tracking, checkpoint storage and separate solver/learner execution segments. Capture records stable run identity and checkpoint/segment lineage suitable for a fresh sibling segment on future restore, preserves previous outputs, copies small shared artifacts, hash-binds external large inputs and includes the matching flow restart within the checkpoint.
- [x] #4 Resolved configuration supports a default checkpoint interval of 100 completed episodes across segments, an explicit final-only option, and mandatory normal-completion capture without duplicate capture of the same final boundary. Completed-run extension is unsupported and final state does not authorize an additional episode.
- [x] #5 Checkpoint publication is atomic under a documented durability contract and integrity validation detects missing, corrupt or mismatched components. Default retention keeps only the latest committed checkpoint, with a retain-all option; failed replacement preserves the previous valid checkpoint. Capture failure stops advancement and a failed required final checkpoint prevents an unqualified successful-completion report.
- [x] #6 Bounded deterministic state-export and fake-boundary tests cover state consistency, replay order/RNG capture, policy/transaction binding, interval/final behavior, directory lineage, retention, corrupted/mismatched components and interrupted publication. No actual solver/GPU/CFD validation is required to complete TASK-026; actual solver equivalence and restore tests are explicitly handed to TASK-027.
- [x] #7 Document and serialize justified finite capture storage/memory/time limits, temporary old-plus-new checkpoint space and boundary-timeout behavior using existing resource guidelines. Document supported compatibility, unsupported restart cases and exact bounded test results; provide TASK-027 with audit findings and a proposed solver capture/restart comparison procedure, prerequisites and budgets without claiming that solver equivalence or restore is verified.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Finish and document selected single-rank LOCAL_ACTOR/PI/WM_BFM_EXCHANGE audit. Capture at the existing completed-collection pause before pressure-filter/diagnostic/sync tail; export prepared state without recomputation and hand restore-tail requirements to TASK-027.
2. Add bounded versioned checkpoint storage, integrity checks, atomic latest-pointer publication/retention and direct deterministic learner/replay/RNG export. Test each slice first on CPU.
3. Extend boundary commands with capture prepare/commit, binding completed transaction/current+pending policies to solver step/time/flow+companion; prevent activation/final acknowledgement until due capture commits; latch failures.
4. Add project-local solver capture bridge and streaming device export, deferring final acknowledgement until capture. No GPU/CFD execution.
5. Restructure managed live storage into persistent shared inputs/checkpoints and immutable segment outputs; serialize interval100/final-only, budgets, build identities and lineage.
6. Run bounded CPU regression/native-host checks and integrity/fault tests; document exact evidence, compatibility limits and TASK-027 restore/comparison handoff. No solver-equivalence claim.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved scope clarification: pre-activation completed-boundary capture; direct retained replay; persistent run parent and fresh execution segments; interval 100/final-only plus mandatory final capture; latest-only default/retain-all; stop on capture failure. Completed-run extension excluded. Resource limits may be chosen and justified during implementation. Solver audit belongs here; actual solver validation and restore belong to TASK-027. This update records requirements only: no implementation, acceptance checks, status change or GPU/CFD authorization.

Preliminary source audit found a continuation blocker; implementation paused for user clarification as requested. See docs/checkpoint-solver-audit.md. The selected WM_BFM_EXCHANGE case consumes a volume pressure-filter history (p_f_d_avg) not preserved by the ordinary restart, and startup RHS preparation updates already-saved wall-filter histories again. Old-policy reconstruction alone is insufficient. Boundary wait is also before the per-step pressure filter and normal host sync. Proposed direction: project-local companion export of missing/prepared state and an explicit restore-hook contract preserving the uninterrupted sequence, with restore execution/actual solver tests remaining TASK-027. No runtime code changes, builds, tests or GPU/CFD execution; no criteria checked.

User approved project-local companion state export and an explicit startup/restore hook contract; this may modify the project-owned solver integration/mirror but not external/reference sources or legacy smarties. Continue audit and implementation; stop again for any additional blockers. Actual restore/GPU/CFD execution stays TASK-027.

Implementation complete. See docs/checkpoints.md (contracts/resources/evidence/TASK-027 procedure) and docs/checkpoint-solver-audit.md (saved/rebuilt state and exact restore-tail contract). Implemented checkpoint schema1 with non-pickle JSON+NPY learner/replay/RNG export; current/pending policy files; flow.sles plus18-field prepared companion and int64 cell order; transaction/policy/endpoint binding and activation/final gates; interval100/final-only/final de-duplication; atomic fsynced directory+LATEST publication and latest-only/retain-all; persistent copied inputs plus immutable execution segments and lineage. Capture remains at post-collection/pre-pressure-filter-tail-v1.
Resolved defaults: total2GiB, flow512MiB, prepared512MiB, learner arrays1GiB, metadata64MiB, scratch1280MiB, timeout120s constrained by remaining original boundary deadline, 65536 arrays; solver host8*N+1MiB, no additional GPU allocation; shared copies64MiB; reserve4GiB temporary old+new checkpoint disk beyond logs/shared inputs. Serializes configuration/build/environment/tracking/segment pins. Latest pointer is the commit point; unreferenced directories are never promoted. Final capture/marker failures prevent completed reporting, including a partially written failure marker.
Verification (LD_PRELOAD=/home/hcairney/miniforge3/lib/libstdc++.so.6; CUDA_VISIBLE_DEVICES empty; OMP/OPENBLAS/MKL threads1): timeout300 /usr/bin/time -v .venv/bin/python -m pytest -q =>1433 passed,182 optional skips,185.74s,392696KiB peak; evidence/task026/full-cpu-closeout.log. Connected development suite72 passed69.02s/370656KiB, connected-cpu.log. CPU-only final actual-mesh preparation: timeout300 /usr/bin/time -v .venv/bin/python evidence/task026/prepare-only.py -final =>16.33s/380592KiB; consumed runs/task026_preparation_only-final, validated18 pins and preserved8 prior input/executable pins via closeout.py. Final native adapter build8.86s/431076KiB; independent local solver compilation/link10.72s/437204KiB, -j2, logs adapter-final-build.log and solver-final-build.log. Solver SHA2560fa43ae2be8ee926bc8ee206ee3e09cbfac0e7788db043ff93f9fd839915c569. git diff --check passes. All exact commands/paths and earlier failing checks are retained in docs/checkpoints.md and evidence/task026; cumulative bounded CPU checks below20min, no command exceeded300s, measured RSS below2GiB; local mirror210MiB.
Changed paths: new src/channel_sgs/{checkpoints,run_storage}.py; boundary/boundary_protocol/replay/live_run plus current/legacy analysis layout helpers; native/adapter/checkpoint.inc, native/include/channel_sgs/checkpoint.hpp and adapter/collection/rows/boundary/solver bridge interfaces; host native fixture; checkpoint/boundary/storage/failure/qualification tests; live templates, README and audit/checkpoint docs. External/reference solver and legacy smarties sources remain inspection-only. No additional audit blocker beyond the approved companion-state issues.
Implemented and CPU verified only: actual solver binary was compiled, NEVER invoked. No GPU/CFD capture, restart, equivalence, interrupted recovery or long-run check was performed or authorized. TASK-027 must implement new-sibling startup, rebuild allocations then restore histories/prepared arrays without repeating history updates, resume the pending pressure-filter/diagnostic tail once, re-create connections/deadlines, preserve persistent episode/update counts and reject completed-run extension. Proposed32-step comparison and explicit prerequisite/resource/approval budget are documented; no resume CLI exists yet and no pending solver milestone gate is claimed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented completed-boundary checkpoint capture, approved solver companion export, persistent run/segment storage, full learner/replay/RNG state and atomic verified retention/final gates. Final bounded suite:1433 passed/182 optional device skips; native adapter and project-local solver compile/link; actual-mesh preparation and18 pins verified without launching children. Audit and exact TASK-027 restore-tail/comparison handoff in docs/checkpoint-solver-audit.md and docs/checkpoints.md. No GPU/CFD capture/restart/equivalence or long-run qualification claimed.
<!-- SECTION:FINAL_SUMMARY:END -->
