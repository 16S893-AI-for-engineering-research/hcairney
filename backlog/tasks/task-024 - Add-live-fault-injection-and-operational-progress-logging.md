---
id: TASK-024
title: Add live fault injection and operational progress logging
status: Done
assignee:
  - '@openai'
created_date: '2026-10-24 22:16'
updated_date: '2026-10-31 05:33'
labels:
  - stage-5
milestone: m-4
dependencies:
  - TASK-022
  - TASK-023
references:
  - implementation_plan.md
  - docs/task023-audit.md
type: task
ordinal: 24000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M5.4. Source: implementation_plan.md §8 Stage 5; §§3, 6–7, and §8 Stage 5.

Failure semantics must be explicit before trusting a live training run. Own focused fault tests and logs across the service/client boundary. Exclude durable checkpoint recovery handled in Stage 6.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Audit existing prerequisite coverage and add deterministic faults for incomplete/malformed/conflicting delivery, lost replies and reconnects around handoff/training/activation/finish, learner failure before/after updates, publication failure after successful training, stalled delivery/exhausted deadlines, learner/solver exits and launcher interruption. Assert absence of duplicate replay insertion, training, publication, installation and unauthorized solver advancement; document retry versus abort outcomes.
- [x] #2 Simplify learner.log and local RL messages in solver.log to concise meaningful transitions and errors instead of full protocol replies or repeated contracts. Log starts/outcomes of potentially slow operations; suppress unchanged status polls and routine per-cell/per-step/per-chunk/per-optimizer-step output. Detailed verification traces remain explicitly enabled and compatible with existing checks; ordinary CFD diagnostics are not silently changed.
- [x] #3 Preserve all saved log history: no rotation, automatic deletion or truncation of saved records. Reduce volume at source; summarize repeated connection errors with first occurrence, counts, recovery/exhaustion. Bound individual event/error descriptions and identify shortening. Document that total output still grows with run length and existing CharLES output/diagnostic files are separately considered.
- [x] #4 Write compact structured events during execution to events.jsonl, one event per line, with applicable timestamps/elapsed time, per-component sequence, component/severity/event/phase, run/environment/episode/transaction identities, base version/exact snapshot identity, durations/update counts and failure details. Launcher owns the file and collects child events continuously through startup, training and shutdown using bounded buffering and explicit failure handling, without blocking children indefinitely. Flush promptly; omit payloads, model parameters and repeated contracts.
- [x] #5 Write one bounded result.json safely at the end of managed execution after attempting cleanup: completed/failed/interrupted, stable reason/message, last known phase/episode/policy and processing state, child exits and separate learner/solver cleanup outcomes. Preserve original and secondary cleanup errors; represent unknown/partial effects honestly. Test success, failure, interruption and required-record write failures; absence of the result never implies success or rollback.
- [x] #6 Fix the process-group cleanup defect in docs/task023-audit.md: apply the grace period to the owned group, escalate against surviving members even if its leader exited, and attempt both learner and solver cleanup even if either operation fails. Bounded CPU tests cover living/exited leaders with SIGTERM-resistant descendants, interruption and cleanup errors; unresolved cleanup is explicit. Document supported group membership and SIGKILL/external-supervision limits.
- [x] #7 Fix the audit checker gaps: enforce initial activation and finish ordering, match final publication identity to finish acknowledgement and derive its non-installation from evidence rather than a literal report value. Add invalid-order/identity rejection tests and reanalyse retained TASK-023 solver evidence CPU-only without rewriting historical evidence.
- [x] #8 Verify with small fake-peer/process tests plus a bounded real native C++/Python CPU smoke using actual service/replay/learner composition where appropriate. Clearly distinguish scripted installation, connected CPU verification, retained actual solver evidence and blocked/unverified device paths. No new GPU/CFD or long run is assumed; expensive execution requires separate explicit approval and a fresh resource budget.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Audit prerequisite safeguards/tests and retain their fault coverage; correct process-group cleanup and independent trace checker first, with failing regression tests.
2. Add schema-v1 operational events through a launcher-owned Unix datagram socket: nonblocking child sends <=4096 bytes, bounded kernel buffering (64KiB requested), continuous collector thread with no user-space queue, prompt JSONL flush, explicit collection/write/exhaustion failure and no saved-history deletion. Store fixed limits in resolved.json. Bound descriptions to512 characters with shortening marker; aggregate connection failures first/count/recovery/exhaustion.
3. Emit concise learner/native lifecycle transitions at mutation boundaries (not polls), preserve detailed solver traces behind existing verification mode, and retain ordinary CFD diagnostics. Capture processing effects/counts without asserting rollback after missing responses.
4. Refactor managed launch to attempt both group cleanups, atomically write bounded result.json after cleanup, preserve primary/secondary errors and separate cleanup outcomes, and provide required exit codes. Group grace checks living members, not leader lifetime; Linux /proc distinguishes zombies.
5. Add bounded fake-peer/process, record-write and fault regressions; exercise actual native C++/Python admission/replay/learner composition. CPU-only reanalyse retained v6 evidence into new task024 output. Document exact settings/commands/evidence mapping and later-run handoff without upgrading historical evidence.
Budget before execution: CPU only; OMP/OPENBLAS/MKL=1, CUDA_VISIBLE_DEVICES empty, existing libstdc++ preload; <=300s per test/check command, <=20min total CPU test/build wall time, <=2 concurrent tiny host compiler jobs at <=120s each, <=2GiB test RSS target, <=256MiB new temporary/output files. No solver/CUDA rebuild, GPU/CFD, production payload allocation or long validation. Runtime constants: event4096 bytes, descriptions512 chars, socket receive65536 bytes, connection summaries every32 failures, collector poll50ms, cleanup poll20ms, existing configured shutdown grace for TERM plus same bounded grace for KILL. No restart/learning changes.

Resolved final details: atomic exclusive result publication uses result.pending plus hard link; result ceiling32768 bytes and collector close allowance1s are serialized with the other constants. Python/native event schema shares4096-byte records,512-character descriptions and component sequences; existing verification settings enable solver trace environment. Normal and four lost-reply native/Python smokes both run. Linux /proc group inspection ignores nonexecuting zombies and fails explicitly when unavailable. No new scientific/run recovery behavior.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved conversation requirements only; this update does not authorize implementation or execution.

Purpose and current-code handoff
- TASK-024 makes failures across the connected live loop safe and observable; reuse TASK-021/022/023 safeguards and tests rather than rebuild the learning or transport design. Audit current code and prerequisite evidence before implementation planning. Key paths: src/channel_sgs/{live_run,boundary,boundary_protocol,live_run_check}.py; native adapter/lifecycle/boundary code; tests/test_{boundary,live_protocol,native_boundary,live_run,live_shutdown,live_trace}.py; docs/task023-audit.md.
- Explicitly incorporate both audit findings: surviving solver descendants after group-leader exit, and insufficient activation/finish ordering/final-publication checks. Historical TASK-023 results are not rewritten or upgraded by this requirements update.

Concise readable logs and structured events
- learner.log contains short learner progress/errors and diagnostic exceptions. solver.log retains ordinary CharLES console output plus short local RL lifecycle/error messages. events.jsonl is the structured record; brief readable messages may duplicate its essentials, not full objects.
- Meaningful transitions: run/configuration accepted; learner ready and solver started; acknowledged policy activation; episode collection complete/delivery; replay handoff; training started and completed/not_ready/failed; snapshot ready; connection loss/recovery/exhaustion; deadline/failure; finish/interruption; cleanup start/outcome. Starts of potentially slow operations must be visible. Receiving, locally installing and acknowledging activation are distinct; training completion does not imply publication. A typical 6-8 readable messages across learner/solver per episode is a readability target, not a cap that suppresses important transitions.
- Save events as transitions occur, not only at exit. Launcher owns events.jsonl and collects child messages while servicing startup/training/shutdown. Exact collection mechanism, bounded buffering and failure behavior must be resolved before coding; never introduce indefinite child blocking or an unbounded in-memory event queue. Prompt flush is intended, not physical disk synchronization after every event. Event sequence is per component, not a claim of globally synchronized ordering.
- Include identities only where applicable. Run/environment/episode identify work; transaction identity links retries of the same processing operation; base version identifies the learned actor; full snapshot hash identifies exact deployed bytes, including exploratory behaviors sharing a base. Keep schema version and stable event names; exact names/layout are implementation details. No payloads, arrays, model parameters or repeated feature/network/deployment contracts.
- User rejected rotation/deletion. Earlier proposed 8MiB events +16MiB learner +16MiB solver retained limits are withdrawn; do not implement those limits. Preserve complete concise saved history. Bound individual descriptions (explicit shortening), summarize repeated errors and suppress unchanged polling rather than deleting saved records. Exact per-message bounds/summary intervals are implementation choices, serialized where run-affecting. No fixed total file-size guarantee: finite episodes and concise transitions bound normal expectations, but CharLES output and diagnostics remain separately budgeted. Detailed per-step/source/preservation verification is opt-in and must remain usable by checkers.

Terminal outcome contract
- One small result.json per run, safely written after managed cleanup attempts, not rewritten every episode; events.jsonl provides live progress. Keep existing detailed completion evidence as needed; result is a concise outcome, not a restart record or substitute for transaction safety.
- Outcomes: completed, failed, interrupted. Recommended stable reason categories: invalid_input, conflicting_retry, transport_exhausted, boundary_timeout, learner_failure, solver_exit, installation_failure, logging_failure, cleanup_failure, internal_error. Detailed event/reason naming is an implementation detail to document and test.
- Exit codes: 0 completed; 1 operational failure; 2 configuration/preparation rejection; 130 SIGINT; 143 SIGTERM. Required-record/log write failure stops advancement and initiates cleanup; stderr/nonzero exit is the fallback if result writing itself fails. No silent continuation or fabricated success. Pre-directory preparation failure may only report to terminal.
- Report last known processing state, completed update counts/partial effects and unknown when the owner cannot establish what happened. Timeout, missing reply and process death do not prove rollback/cancellation/no updates. Keep the original error plus bounded secondary cleanup errors, and report learner/solver groups independently; unresolved cleanup is prominent.
- Result writing is best-effort under abrupt SIGKILL, machine/storage failure; absence means incomplete/unobserved outcome, never success. Python cannot execute finally/cleanup after SIGKILL. Learner and solver launch command are direct children in separate process groups; solver/MPI workers may be descendants. Cleanup must address surviving group members, not just leader.wait(). Descendants deliberately escaping their group require stronger supervision; guaranteed teardown after launcher SIGKILL needs external scheduler/service containment, outside this task.

Verification and exclusions
- Cover meaningful state boundaries rather than every byte/fault combination. Existing coverage may satisfy requirements when explicitly mapped. Check side effects/counts as well as error messages; successful retry must reuse outcomes, never retry a failed/partial training cycle automatically.
- Required smoke level: bounded CPU real C++/Python integration, real admission/replay/learner where appropriate, normal completion plus representative faults/cleanup. Tiny host helpers may compile within a declared CPU/build budget. Correct the independent checker and reanalyse retained v6 evidence CPU-only. Simulated install bookkeeping does not verify GPU allocation/retained-field failure behavior or physical validity.
- No new GPU/CFD campaign or long validation is required by default. Any such run needs fresh explicit approval, validated inputs and CPU/GPU/CFD/time/memory/output budgets; historical task permissions do not carry forward.
- Broader production mode is deferred: run-directory restructuring, consolidation of generated configuration/readiness/ownership files, sharing large immutable collection inputs and general CFD diagnostic reduction are not TASK-024 work. Log simplification is in scope. Do not silently alter CFD settings. No learning-algorithm changes, asynchronous/multi-environment learning, automatic restart, durable checkpoint recovery or scientific qualification; later tasks retain those scopes.
- No major user decisions remain. Resolve/document exact event names/schema/message wording, event transport/buffering, description bounds/error-summary intervals, shutdown grace/group checks and exact bounded test budgets during implementation planning. Preserve To Do/unassigned, all AC/DoD unchecked; no implementation plan, source changes, tests, GPU/CFD execution or milestone completion claimed.

Implemented project-local operational.py and native operational.hpp: launcher-owned continuous nonblocking bounded Unix datagram events, concise transition logging with opt-in old verification traces, fixed serialized limits, exclusive bounded atomic terminal result, original/secondary failure preservation and exit codes. Corrected whole-group TERM grace/KILL escalation even after leader exit, independent cleanup attempts, and initial/finish ordering plus final identity/non-installation evidence checks. New deterministic faults cover record saturation/write failures and learning/publication boundaries. Initial four red regressions reproduced both audit findings; interim stdout pollution fixed by native readable stderr. Focused final CPU 199 passed in71.56s (peak371100KiB); strict g++ -Wall -Wextra -Werror host build passed. Prior full CPU 1343 passed/182 optional skips124.21s (peak371584KiB); final unchanged-behavior logging refinements being rechecked. Retained v6 CPU-only reanalysis passes to new evidence/task024/check-v6.json; original evidence/audit untouched. No GPU/CFD/solver rebuild or long-run qualification. Current contracts and coverage mapping: docs/live-faults.md.

Completed TASK-024 within declared CPU-only budget. Final full command: LD_PRELOAD=/home/hcairney/miniforge3/lib/libstdc++.so.6 OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1 CUDA_VISIBLE_DEVICES="" timeout300 /usr/bin/time -v .venv/bin/python -m pytest -q:1345 passed,182 existing optional device/native skips in133.94s, peak371188KiB (evidence/task024/full-complete.log). Focused transport/fault/native service suite199 passed71.56s before two final added cases; both added cases pass full suite. Strict bounded g++14 -Wall -Wextra -Werror native host build passes; pip check and git diff --check pass. CPU-only retained v6 check exits0 to evidence/task024/check-v6.json, deriving final non-installation without rewriting historical records. Initial audit-defect red4 failures and interim refinements retained. Total test/build wall time below20min; retained evidence~2.2MiB and recent fixture directories<100MiB; measured RSS<2GiB. AC1-8 evidence mapping, exact commands, paths, schema/limits, retry-vs-abort rules, process containment limits and later-task approval/configuration handoff are in docs/live-faults.md. README/docs/live-run.md link current behavior. All saved managed logs exclusive/no rotation/deletion/truncation. Required event/log/result failures stop/fail explicitly; both groups attempted; primary and cleanup errors retained; failed/interrupted effects after last event unknown. Implemented/small-CPU verified only: normal/lost-reply actual native transport and real Python admission/replay/actor/critic, scripted installation bookkeeping, fake managed process exits/interrupts and resistant descendants. Retained actual solver evidence is historical; new adapter device paths/GPU allocation faults, new CharLES/CFD execution, long-run/learning/physical/restart qualification remain unverified/outside this task. No later milestone gate or expensive run authorized; no follow-on task started.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented concise live progress logging, continuously collected bounded schema-v1 events.jsonl, exclusive bounded terminal result.json with honest observed/unknown effects and exit codes, whole-group cleanup despite leader exit, and corrected independent activation/finish/final-publication checks. Reused prerequisite fault safeguards and added required-record, learning/publication-boundary, process/interrupt and descendant regressions; actual native C++/Python admission/replay/learning smokes cover normal completion and four lost-reply locations. Final CPU1345 passed/182 optional skips133.94s; strict host build, pip check and diff check pass. Historical v6 CPU reanalysis passes without evidence rewriting. Contracts/commands/scope/handoff: docs/live-faults.md. No new GPU/CFD, device-fault, long-run, physical-validity or restart qualification.
<!-- SECTION:FINAL_SUMMARY:END -->
