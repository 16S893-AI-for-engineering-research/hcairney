---
id: TASK-24
title: Predeclare physical-fit acceptance criteria
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 20:57'
labels:
  - documentation
milestone: m-3
dependencies:
  - TASK-23
references:
  - implementation_guide.md
  - docs/task-24-fit-qualification.md
ordinal: 24000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 7 Phase 6; 9.

User-approved qualification: treat the supplied DNS mean profile as fixed ground truth for this project, without target-uncertainty weighting or an uncertainty blocker. A converged learned profile with lower common E_volume than the matching undamped C=kappa baseline is progress; lower E_volume than the matching van-Driest baseline is ideal, not mandatory. No additional absolute-accuracy or percentage-improvement threshold is required.

Document this qualification before physical learning. Comparisons use identical case, mesh, target and scoring, unperturbed reconverged profiles, qualified convergence controls and improvements distinguishable from numerical stopping error. Report secondary spatial/absolute metrics and failures. TASK-23 provides numerical evidence; study-design tasks own seed counts, budgets and study-level reporting.

This is a documentation/decision task, not a new study or evaluator implementation. It does not require coefficient recovery, exact local sensitivity or establish transfer/general physical validity.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Versioned documentation declares DNS as project ground truth, progress as lower E_volume than matching C=kappa, and the ideal outcome as lower E_volume than matching van Driest, before physical learning; no invented absolute or percentage threshold or target-uncertainty blocker.
- [x] #2 Documentation specifies common E_volume, matching case/mesh/target/scoring, unperturbed reconverged profiles, qualified sustained convergence and numerical stopping-error checks; secondary spatial/absolute metrics and failures are reported.
- [x] #3 The implementation guide and baseline/sensitivity handoffs consistently reference the agreed qualification and its limits; coefficient recovery, exact local sensitivity, learner implementation, seed counts and study budgets remain outside scope.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review completed TASK-22/23 evidence and existing guide contracts.
2. Publish version-1 baseline-relative qualification and convergence/comparison rules; align guide and baseline/sensitivity handoffs.
3. Verify evidence hashes, document consistency and diff formatting; record results and complete TASK-24.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Published docs/task-24-fit-qualification.md, decision version 1, before physical learning. User decisions: DNS is fixed project ground truth without target uncertainty; lower common E_volume than matching C=kappa is sufficient progress, lower than matching van Driest is ideal but not mandatory. No absolute/percentage cutoff, uncertainty blocker or coefficient-recovery requirement.
Aligned D10/D13, target-import convention, Phase 6 gate and completion checklist in implementation_guide.md; added explicit subsequent-decision handoffs to TASK-22/23 reports without rewriting their historical study limitations. Recorded matching references, unperturbed reconvergence, inherited sustained controls, finite-budget/failure rules and numerical stopping checks. Tiny unresolved improvements remain inconclusive; tenfold tightening and separated score ordering resolve borderline comparisons. Seed counts/budgets and study-level rates remain later study-design responsibilities.
Verification: manual review against each revised acceptance criterion and the approved conversation; TASK-23 is Done. python3 scripts/action_sensitivity.py --verify docs/task-23/evidence.json verified all 36 entries without failures/unresolved separation; python3 scripts/check_baseline_study.py --verify docs/task-22/evidence.json verified evidence hashes and initialization identity. build/task-4-dev-venv/bin/python -m pytest tests/python/test_rewards.py -q: 9/9 passed. Documentation check resolved all 42 local links across the four edited/new documents and checked qualification clauses and whitespace; git diff --check passed. Documentation-only delivery; no solver/learner implementation, new study runs or claim of physical-model validation.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Declared initial physical-fit qualification v1: DNS is project ground truth without target uncertainty; lower common E_volume than matching C=kappa qualifies as progress, lower than van Driest is ideal. Documented convergence, matching-reference, stopping-error and reporting rules without invented physical-accuracy thresholds. Updated implementation guide and TASK-22/23 handoffs. Verified reference/sensitivity evidence, 9/9 reward tests, 42 local documentation links and clean diff formatting.
<!-- SECTION:FINAL_SUMMARY:END -->
