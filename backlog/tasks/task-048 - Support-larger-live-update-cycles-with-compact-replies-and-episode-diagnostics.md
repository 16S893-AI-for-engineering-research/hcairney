---
id: TASK-048
title: Support larger live update cycles with compact replies and episode diagnostics
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-04 00:19'
updated_date: '2026-11-04 00:20'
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
- [ ] #1 Live preparation accepts 100 critic plus 10 actor updates with bounded, independently accounted diagnostic history; invalid or excessive schedules remain rejected
- [ ] #2 Boundary replies omit detailed update results but preserve fields required by the existing C++ client, retries, failures and checkpoint capture; tests demonstrate no repeated training and unchanged control ceilings
- [ ] #3 Each cycle journal record durably contains available per-update diagnostics and outcome, including not-ready and failed-cycle handling, without duplicate records on retry and with checkpoint/resume consistency
- [ ] #4 Tests and documentation cover 100/10 cycles, journal size budgets, failures, retries and resume; production draft no longer blocked by update/message limits but still requires successful precursor and separate launch approval
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Keep C++ and 64 KiB wire ceilings unchanged. Project transaction replies in BoundarySession to coordination-only fields; retain full Python service records for checkpoints and completed.json. Test existing native client and lost-reply paths.
2. Add shared bounded diagnostic sizing (maximum 256 total updates/cycle, 2 KiB per update plus fixed overhead), permit 100/10 at live preparation, independently charge retained diagnostic history, and enforce actual serialized result bounds. Increase only the production config history budget as needed.
3. Extend cycle journal records additively with full existing cycle diagnostics; size journal reservations from the configured update count. Commit diagnostics when learning returns, before publishing the next behavior; record partial CycleFailure results without exporting an actor or allowing checkpoint/continuation. Preserve existing fsync/retry/segment-prefix behavior.
4. Add failing CPU tests first, then implement; run Python regressions, unchanged native boundary/retry/checkpoint tests, and 100/10 checkpoint/resume checks. Update configs/docs; do not prepare or launch the production run.
<!-- SECTION:PLAN:END -->
