---
id: TASK-107
title: 'Add precursor configs for extracted w0 actors at generations 1, 23 and 45'
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-14 09:03'
updated_date: '2026-11-14 09:03'
labels: []
dependencies: []
ordinal: 105000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Evaluate three saved actors from cma-Re550-L0-11bins-sensitivity-sigma0-0p3 independently from the original campaign starting restart. User confirmed one TOML/solver-input pair per actor and consecutive collection windows.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Three config pairs use the exact extracted actors with saved contracts and complete-file hashes.
- [ ] #2 Each schedule has 100000 settling steps followed by consecutive 250000 and 500000 step windows.
- [ ] #3 Physical inputs and solver settings match the training campaign; configs pass preparation checks without launching a solver.
<!-- AC:END -->
