---
id: TASK-044
title: Restore CPU test portability on the Slurm cluster
status: To Do
assignee: []
created_date: '2026-11-03 05:24'
labels: []
dependencies: []
type: bug
ordinal: 47000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The new checkout uses Python 3.12, GCC 13 and OpenSSL 3. Targeted CPU runs exposed strict-build failures, pretraining settings leaking into later tests, virtual-environment interpreter paths being dereferenced during launch, and socket/ready-file test portability issues. User approved narrowly scoped fixes and CPU regression runs only; no installations or GPU/CFD changes.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Affected C++ tests compile with strict warnings and retain existing hashes and transport behavior.
- [ ] #2 Pretraining restores caller PyTorch settings after success and failure.
- [ ] #3 Live and precursor launches retain virtual-environment interpreter paths while executable identity checks remain intact.
- [ ] #4 Socket and ready-file tests do not depend on long pytest paths or partially published files.
- [ ] #5 Affected CPU tests are rerun in a scheduler allocation and results and remaining limits are recorded.
<!-- AC:END -->
