---
id: TASK-041
title: Plot cumulative global absolute error by window or episode
status: To Do
assignee: []
created_date: '2026-11-02 16:44'
labels: []
dependencies: []
ordinal: 44000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare cumulative diagnostic histories whose windows or episodes begin at different solver times, using the existing instantaneous plotting script as the command-line model.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Each window or episode is plotted separately, with repeated bin globals included once per endpoint.
- [ ] #2 Every series starts at zero flow-through times and plots expose both flow-through times and solver steps.
- [ ] #3 Usage documents the time origin and checks cover grouping, offsets, and malformed input.
<!-- AC:END -->
