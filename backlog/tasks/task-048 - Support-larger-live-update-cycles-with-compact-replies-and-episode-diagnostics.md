---
id: TASK-048
title: Support larger live update cycles with compact replies and episode diagnostics
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-04 00:19'
updated_date: '2026-11-04 00:19'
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
