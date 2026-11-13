---
id: TASK-102
title: Audit CMA training correctness against sensitivity campaign
status: In Progress
assignee:
  - '@codex'
created_date: '2026-11-13 18:19'
updated_date: '2026-11-13 18:20'
labels: []
dependencies: []
ordinal: 98000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User observes poor mean-profile improvement in the sigma0=0.3 sensitivity campaign and requests an end-to-end read-only correctness audit.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Trace candidate actor delivery and native inference, objective computation and minimization, and diagnostic sampling with source evidence
- [ ] #2 Cross-check saved campaign records and run relevant tests; document confirmed findings and validation limits
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Trace controller, exchange, actor installation, solver timing, objective and diagnostics. 2. Independently cross-check saved campaign snapshots, receipts, optimizer boundaries and histogram totals. 3. Run focused existing regression tests and record a source-linked audit with limitations; do not alter training code or launch solver jobs.
<!-- SECTION:PLAN:END -->
