---
id: TASK-102
title: Audit CMA training correctness against sensitivity campaign
status: Done
assignee:
  - '@codex'
created_date: '2026-11-13 18:19'
updated_date: '2026-11-13 18:33'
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
- [x] #1 Trace candidate actor delivery and native inference, objective computation and minimization, and diagnostic sampling with source evidence
- [x] #2 Cross-check saved campaign records and run relevant tests; document confirmed findings and validation limits
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Trace controller, exchange, actor installation, solver timing, objective and diagnostics. 2. Independently cross-check saved campaign snapshots, receipts, optimizer boundaries and histogram totals. 3. Run focused existing regression tests and record a source-linked audit with limitations; do not alter training code or launch solver jobs.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Audit report: docs/cma-training-audit-2026-11-13.md. Independent first-32-generation replay exactly reproduced all 256 candidate vectors; snapshot float32 conversions and hashes match; all fitness values independently reproduce exactly; 256 collection CSV endpoints agree within 2.94e-14. Native host tests pass after configuring dependencies and local /tmp for RLIMIT_FSIZE failure injection. Existing history shading test mismatch remains; no training changes or solver jobs.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed source-and-data audit. No wrong-actor, reversed-sign, ordering, or objective arithmetic defect found. Documented history-dependent evaluation risk, pre-viscosity-cap histogram semantics, volume-weighted CSV global fields, mixed warmup/collection probe windows, observed wall-bin deterioration, test results, and validation limits. Recommended fixed-actor control and common-restart policy comparisons before optimizer tuning.
<!-- SECTION:FINAL_SUMMARY:END -->
