---
id: TASK-077
title: Prepare single-GPU CMA worker-sharing benchmark configs
status: To Do
assignee: []
created_date: '2026-11-09 09:11'
labels: []
dependencies: []
ordinal: 77000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Prepare short, non-scientific worker-sharing comparisons without launching jobs. User approved population 2 for the one-worker case because CMA requires at least two candidates; other populations match worker counts.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Four configurations use one GPU and 1/2/4/8 workers with populations 2/2/4/8 and one generation.
- [ ] #2 Every candidate receives 1000 warmup plus 9000 collection steps, including the second sequential candidate.
- [ ] #3 Document launch preparation and limitations; validate without solver execution or changes to original checkout.
<!-- AC:END -->
