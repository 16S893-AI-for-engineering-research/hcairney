---
id: TASK-40
title: Freeze coordinate-only comparison design and budgets
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-13 18:11'
labels:
  - implementation
milestone: m-6
dependencies:
  - TASK-39
references:
  - implementation_guide.md
ordinal: 40000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.4; 7 Phase 9.

User-approved initial coordinate-only comparison: all six reward/replay combinations on NASA TMR Re550 (Re_tau=546.73907), N64 tanh a=2, M=1 and f=0. Cross local, global equal-cell-weighted and global volume-weighted rewards with equal-cell and volume-weighted replay sampling. Use TASK-35 frozen settings except for these declared comparison axes.

Run three matched seed triples (initialisation, exploration, replay) per configuration: 18 initial runs. The implementing assistant may assign unused triples after checking existing usage/reservations. Each run has 1,000 training evaluations; measure unperturbed reconverged performance at boundary 0 and every 10 completed training evaluations after updates. E_volume is the common comparison and best-policy selection metric. Retain reloadable best-policy actor weights; save a resumable checkpoint only at normal completion. The final scheduled performance check also serves as the final check.

TASK-40 completes with docs/task-40-coordinate-only-experiment.md and 18 validated .toml run configurations, not training results. The user will launch training and review the evidence. TASK-41 covers execution; the post-run analysis script and findings belong with TASK-42. Further investigation or budget extensions require separate agreement and must preserve the initial sweep results.

Preserve TASK-24 individual-fit criteria, existing failure/selection contracts and matched budgets/settings. No new across-seed success fraction is imposed: report all seeds for user review. No training launch, analysis script or physical-validation claim is in scope. This update records planning only; no source/config/document implementation is authorised yet.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 docs/task-40-coordinate-only-experiment.md records the approved Re550 N64 tanh a=2 unforced case, fixed baseline initialisation, separate actor/critic coordinate schemas, and exact reuse of TASK-35 frozen settings apart from declared reward/replay axes.
- [x] #2 The document and configurations specify all six combinations: local/global equal-cell/global volume rewards crossed independently with equal-cell/volume replay sampling. E_volume selection and common reporting metrics are unchanged.
- [x] #3 Three explicit unused seed triples for initialisation, exploration and replay are assigned after checking prior usage and reservations, and matched across all six configurations; 18 .toml configurations have unique run IDs and non-colliding output locations.
- [x] #4 Each run declares 1,000 training evaluations and performance checks at boundary 0 and every 10 completed training evaluations after updates, with final-boundary reuse: 101 selection solves and 1,101 planned total solves per normally completed run; 19,818 across 18 runs before extra diagnostics. Training, selection, extra diagnostic, attempted and failed work are accounted for separately, preserving pause-on-failure and no automatic retries.
- [x] #5 Best-policy selection retains reloadable actor-only weights and persisted evaluation results; resumable checkpoints are saved only at normal completion. The document explains the interruption/restart trade-off and does not confuse actor-only weights with resumable checkpoints.
- [x] #6 TASK-24 individual-fit criteria and baseline comparisons remain unchanged; outcomes across all three triples, best/final E_volume, learning curves, convergence/failures, saturation and actual solve counts are designated for later reporting and user review, without a new automatic across-seed pass rule.
- [x] #7 All 18 .toml files validate through the existing configuration path without launching training, and a consistency check verifies the full six-by-three matrix, matched common settings/seeds, budgets, cadence and unique outputs against the document.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 The experiment document and all 18 initial run configurations exist, with exact seed triples, run IDs, output paths and manual launch guidance recorded.
- [x] #2 Configuration validation and document/matrix consistency checks pass; their commands and results are recorded as completion evidence without campaign solves.
- [x] #3 All acceptance criteria are verified against delivered files and validation evidence; no training run or post-run analysis script is required to finish TASK-40.
- [x] #4 The handoff clearly separates user-launched TASK-41 runs and TASK-42 analysis/evidence review from any separately approved follow-up investigation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect TASK-24 qualification, TASK-35 frozen settings, TASK-37 selection, TASK-38 checkpoint and TASK-39 runner/configuration contracts. Confirm how existing TOML options express the six axes, evaluation cadence and final-only resumable saving; flag unsupported requirements rather than silently changing scope.
2. Audit existing used and reserved initialisation/exploration/replay seeds. Assign three unused explicit triples and record the audit basis. Define six configuration names and 18 unique run IDs/output paths, matching triples across configurations.
3. Write docs/task-40-coordinate-only-experiment.md with every approved decision, the six-by-three run table, common case/settings/input identities, budgets and failure accounting, selection versus resumable saving, unchanged qualification criteria, manual launch guidance and later analysis handoff.
4. Create 18 .toml configurations using existing validated conventions and TASK-35 settings, varying only the reward/replay axes, matched triple and run/output identities. Set the 1,000-training budget, cadence 10 and final-only resumable checkpoint policy explicitly.
5. Validate all files through the existing configuration path without launching training. Check matrix completeness, seed reuse only as intended, common settings, budgets/cadence, output uniqueness and agreement with the document; add focused non-training checks only if needed.
6. Record validation evidence and review delivered scope. Follow the finalization guide before checking criteria or marking TASK-40 complete; hand off launch to the user and leave execution/analysis to TASK-41/TASK-42.

Scope gate: obtain user approval for a final-only checkpoint option, with focused tests and documentation, because the existing configuration path cannot express AC #5. Do not substitute interval=1000 or disable checkpoints as either violates the approved policy.

Approved implementation: add checkpoints.policy="final_only" to TOML (no interval for that policy), preserve the existing initial/periodic/final default and legacy compatibility; final-only policy persists in training compatibility and rejects cadence overrides. Test real bounded software fixtures for completion, failure and extension; campaign remains dry-run only. Then execute existing seed audit/document/matrix plan.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User request to complete TASK-40 authorizes the documented implementation scope; no training or analysis is authorized.

Inspected TASK-24/35/37/39, TOML schema and production runner. Blocking mismatch: enabled checkpoints always publish boundary 0, periodic boundaries and normal completion (python/channel_rans/train.py); TOML exposes only enabled plus positive interval, so final-only resumable saving cannot be expressed. Even interval=1000 would save boundary 0. No source/config/document implementation or training performed. Awaiting approval for a narrowly scoped final-only checkpoint option before continuing.

User approved narrowly scoped final-only checkpoint option with tests/documentation, then completion of the original document/config matrix scope.

Delivered docs/task-40-coordinate-only-experiment.md, 18 explicit TOML files under configs/task-40/, scripts/check_task40_matrix.py, and the user-approved final-only checkpoint option with documentation/tests. Prior-use/reservation audit included ignored run evidence and found zero occurrences of the nine assigned integers before declaration; matched triples are 4000111/4000112/4000113, 4000121/4000122/4000123, 4000131/4000132/4000133. Existing reserved351xx seeds untouched. All 18 production CLI dry-runs and the full loader/document/matrix checker pass with zero campaign solves/outputs/models/noise draws. Exact scientific settings match the hash-pinned TASK-35 freeze apart from declared reward/replay axes; all budgets/cadence/output rows checked. Final-only completion/extension/error/interruption tests preserve reloadable actor-only evidence and no initial/periodic/failure resumable saves; default schedules and exact-resume regression remain passing. Baseline TOML suite 36 passed; final focused suite 142 passed (134.47s); complete Python suite 839 passed (626.88s); existing standalone Release CTest 29/29 passed (5.11s); git diff --check passed. Existing CPU Torch CUDA-driver warning only. Initial CTest invocation in the editable package build found no tests; used standalone Release instead. Logs /tmp/task40-{dry-runs,full-python,focused-final,ctest}.log. No C++ changes, clean rebuild or Debug rerun. Document records fixed case/input identities/actor and critic schemas, independent six-by-three axes, 1000+101=1101 solves per normal run and 19818 overall, separate failure/extra-work accounting, unchanged TASK-24 qualification, full-seed reporting and TASK-41/TASK-42 handoff. No campaign training or post-run analysis launched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Frozen the approved coordinate-only six-reward/replay-by-three-seed comparison in docs/task-40-coordinate-only-experiment.md and 18 validated TOML configurations. Added the explicitly approved final-only resumable save policy, preserving legacy schedules and separate reloadable selected actors. Full loader/matrix/document check and 18 CLI dry-runs pass; 839 Python tests, final 142 focused tests and 29 Release CTest checks pass. No campaign solves or training outputs created. User launches TASK-41; post-run analysis/review remains TASK-42; further investigation/extensions require separate agreement.
<!-- SECTION:FINAL_SUMMARY:END -->
