---
id: TASK-048
title: Support larger live update cycles with compact replies and episode diagnostics
status: Done
assignee:
  - '@pi'
created_date: '2026-11-04 00:19'
updated_date: '2026-11-04 00:43'
labels: []
dependencies: []
ordinal: 51000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The approved level2 production run needs 100 critic and 10 actor updates per episode. Live preparation currently caps each role at 20, and full diagnostic transaction replies tie update counts to the 64 KiB control ceiling. The user approved compact coordination replies and extending the existing training-records.jsonl cycle records with per-update diagnostics. Preserve solver continuation, retry and checkpoint semantics; no production preparation or launch is authorized.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Live preparation accepts 100 critic plus 10 actor updates with bounded, independently accounted diagnostic history; invalid or excessive schedules remain rejected
- [x] #2 Boundary replies omit detailed update results but preserve fields required by the existing C++ client, retries, failures and checkpoint capture; tests demonstrate no repeated training and unchanged control ceilings
- [x] #3 Each cycle journal record durably contains available per-update diagnostics and outcome, including not-ready and failed-cycle handling, without duplicate records on retry and with checkpoint/resume consistency
- [x] #4 Tests and documentation cover 100/10 cycles, journal size budgets, failures, retries and resume; production draft no longer blocked by update/message limits but still requires successful precursor and separate launch approval
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Keep C++ and 64 KiB wire ceilings unchanged. Project transaction replies in BoundarySession to coordination-only fields; retain full Python service records for checkpoints and completed.json. Test existing native client and lost-reply paths.
2. Add shared bounded diagnostic sizing (maximum 256 total updates/cycle, 2 KiB per update plus fixed overhead), permit 100/10 at live preparation, independently charge retained diagnostic history, and enforce actual serialized result bounds. Increase only the production config history budget as needed.
3. Extend cycle journal records additively with full existing cycle diagnostics; size journal reservations from the configured update count. Commit diagnostics when learning returns, before publishing the next behavior; record partial CycleFailure results without exporting an actor or allowing checkpoint/continuation. Preserve existing fsync/retry/segment-prefix behavior.
4. Add failing CPU tests first, then implement; run Python regressions, unchanged native boundary/retry/checkpoint tests, and 100/10 checkpoint/resume checks. Update configs/docs; do not prepare or launch the production run.

5. Update the existing 1000-episode example to 2 GiB history: its prior 1 GiB budget no longer covers independently reserved diagnostics, as demonstrated by the long-preparation regression.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented compact protocol transaction replies with unchanged C++ source and 64 KiB control ceilings. Full cycle diagnostics remain in service/checkpoint/completed state. Added independent cycle/history sizing and 256-total-update bound; production history raised to 512 MiB (reservation 300359680 bytes), existing 1000-episode example to 2 GiB. Cycle journal records now include cycle_diagnostics_version=1 and full existing results, fsynced before next behavior publication; caught failed cycles log partial results but cannot checkpoint or continue. Same-writer retries compare an in-memory diagnostic identity, avoiding a new numerical-result hash in checkpoint state. CPU tests cover batch256/minimum8/100+10, invalid schedules, independent history budget, failure phases, duplicate/conflicting retries and 100/10 resume. Native tests exercise unchanged C++ at both small and 100/10 schedules with lost activation/handoff/advance/finish/capture replies. Final main regression 274 passed; native boundary suite 20 passed; checkpoint boundary/restore/restore-validation group 76 passed. Initial native build attempts lacked local header paths and used Conda g++; reran successfully with system g++ and documented local JSON/fmt include paths. Earlier broad combined run timed out, then groups passed separately. No production preparation or solver launch.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Enabled the requested 100 critic / 10 actor update schedule with a 256-total-update bound and separate diagnostic memory accounting. Python now sends coordination-only transaction replies; C++ source and wire ceilings remain unchanged. Per-episode cycle journal records include full existing update diagnostics and caught partial failures, using existing durable writes and retry/restore protections. Production history budget is 512 MiB; configs/docs updated without preparing or launching the run. Verification: 274 Python regression tests, 20 unchanged-native-client boundary tests (including 100/10 and lost replies), and 76 checkpoint boundary/restore tests passed; production config arithmetic validates a 300359680-byte history reservation. Older prepared runs/checkpoints are not automatically migrated.
<!-- SECTION:FINAL_SUMMARY:END -->
