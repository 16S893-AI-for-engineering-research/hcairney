---
id: TASK-41
title: Run reproducible coordinate-only physical fits
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-19 13:14'
labels:
  - implementation
milestone: m-6
dependencies:
  - TASK-40
references:
  - implementation_guide.md
  - docs/task-41-execution-audit.md
  - docs/task-41/execution-audit.json
ordinal: 41000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 7 Phase 9 initial study.

This milestone tests whether terminal local records can improve velocity, not recover synthetic coefficients.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Every predeclared local/global run uses matched budgets/settings, immutable perturbations and fixed baseline initialization with complete provenance.
- [x] #2 Periodic/final unperturbed reconverged metrics and checkpoints persist; all attempted and failed solves count under the declared budget policy.
- [x] #3 Run failures pause rather than trigger automatic retries or a changed experimental configuration.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Use the completed docs/task-41/execution-audit.json and execution-audit.log for the original 18-run matrix; do not rerun training, campaign solves or the audit.
2. Review the saved complete-matrix status, auditor identity, per-run evidence, work totals and best/final/checkpoint references against the existing auditor.
3. Replace the preliminary docs/task-41-execution-audit.md with final acceptance-criterion mapping, per-run handoff and explicit limitations. Preserve the user-approved offline-integrity scope: exact resume remains uncertified, and LLSUB.404794 is a separate accidental rejected resubmission.
4. Record existing verification results and the unsuccessful redundant closeout checks honestly, check supported execution criteria and mark Done. Leave TASK-42 analysis untouched.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Preliminary audit paused for user review; see docs/task-41-execution-audit.md. All 18 original LLSUB.650666 logs report exit 0; saved histories report 1000 boundaries/run, 101 selection checks/run at 0:10:1000 and combined 19,818 attempted/returned solves with zero reported solver failures. These are inventory/reported totals, not completed evidence reconciliation. Found a later LLSUB.404794 submission: all 18 duplicate launches exit 2 because output directories already exist; each rank continues to its remaining configs after errors. Do not count these as solver failures or silently omit them from pause-on-failure review. Need user confirmation whether this was an accidental separate resubmission rather than an automatic retry/original workflow. No saved data/configuration modified, no training/resume/solve run, no acceptance criteria checked. Full auditor, actor/checkpoint integrity verification, regressions and criterion mapping remain. Project interpreter import succeeded with one-thread settings; default shell Python lacks package. Task remains In Progress pending review.

User confirmed LLSUB.404794 was an accidental resubmission. Retain its rejected-launch evidence separately, exclude it from original solve accounting, and resume the approved read-only audit. This resolves the submission-intent question, not the remaining integrity checks.

Submission review resolved by user confirmation. Continued with direct read-only checkpoint loading: representative original task40-local-replay-cells-s1 normal load_checkpoint fails required environment/software/build mismatch. Recorded CPU Platinum 8260 vs current Gold 6130; recorded extension e390db27... differs from both retained build candidates (098f1599... and 4de406e1...). Python source identity also differs. Best/final actor-only loads pass recorded hashes at boundaries 910/1000. No solves/training or bypasses performed. Per approved stop condition, request original compatible environment or approval to revise to offline artifact/source/structural-state integrity checks while explicitly leaving exact-resume compatibility uncertified. Updated docs/task-41-execution-audit.md; all criteria remain open.

Completed closeout using the existing docs/task-41/execution-audit.json and execution-audit.log, as explicitly requested by the user; neither saved result was regenerated or changed. Report complete_matrix=true, all 18 rows offline_integrity_verified, and recorded auditor hash matches scripts/verify_task41_execution.py (44b7e962...). Reconciled saved totals: 18000 training + 1818 selection = 19818 attempted/returned solves; zero failed/unavailable work; 304049 accepted steps, zero rejected, 3585850 nonlinear iterations. All rows verify 101 selections at 0:10:1000, best/final references, final checkpoint hashes and model/optimizer/replay/RNG structure. Replaced preliminary docs/task-41-execution-audit.md with final AC #1-3 evidence, per-run boundaries, provenance, separate duplicate-submission review and TASK-42 handoff. Historical failure pause was not exercised; separate existing software regression evidence is explicitly distinguished. Exact resume remains uncertified under the previously approved offline-audit revision; no loader bypass or saved-run/config modification. Existing baseline log records 189 passed in 501.47s but lacks command attribution. Redundant closeout suite timed out after 600s (not claimed passing); combine-only check refused differing inspection environment, wrote no replacement report and did not audit runs or solve. No further reruns after user clarification. All three original execution criteria supported within the approved offline scope; physical assessment remains TASK-42.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed the original 18-run coordinate-only execution study using its existing offline audit. Verified saved evidence covers matched settings/provenance, 18000 training plus 1818 unperturbed selections, all best/final actors and final checkpoint integrity, with zero failed or unavailable solves. Final report: docs/task-41-execution-audit.md; detailed evidence: docs/task-41/execution-audit.json. Accidental duplicate submission remains separate; exact resume on this machine remains explicitly uncertified under the approved offline-audit scope. No new campaign training/solves or TASK-42 assessment.
<!-- SECTION:FINAL_SUMMARY:END -->
