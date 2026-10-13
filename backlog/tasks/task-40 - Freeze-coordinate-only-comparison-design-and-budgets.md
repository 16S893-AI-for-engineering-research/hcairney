---
id: TASK-40
title: Freeze coordinate-only comparison design and budgets
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-13 17:40'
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
- [ ] #1 docs/task-40-coordinate-only-experiment.md records the approved Re550 N64 tanh a=2 unforced case, fixed baseline initialisation, separate actor/critic coordinate schemas, and exact reuse of TASK-35 frozen settings apart from declared reward/replay axes.
- [ ] #2 The document and configurations specify all six combinations: local/global equal-cell/global volume rewards crossed independently with equal-cell/volume replay sampling. E_volume selection and common reporting metrics are unchanged.
- [ ] #3 Three explicit unused seed triples for initialisation, exploration and replay are assigned after checking prior usage and reservations, and matched across all six configurations; 18 .toml configurations have unique run IDs and non-colliding output locations.
- [ ] #4 Each run declares 1,000 training evaluations and performance checks at boundary 0 and every 10 completed training evaluations after updates, with final-boundary reuse: 101 selection solves and 1,101 planned total solves per normally completed run; 19,818 across 18 runs before extra diagnostics. Training, selection, extra diagnostic, attempted and failed work are accounted for separately, preserving pause-on-failure and no automatic retries.
- [ ] #5 Best-policy selection retains reloadable actor-only weights and persisted evaluation results; resumable checkpoints are saved only at normal completion. The document explains the interruption/restart trade-off and does not confuse actor-only weights with resumable checkpoints.
- [ ] #6 TASK-24 individual-fit criteria and baseline comparisons remain unchanged; outcomes across all three triples, best/final E_volume, learning curves, convergence/failures, saturation and actual solve counts are designated for later reporting and user review, without a new automatic across-seed pass rule.
- [ ] #7 All 18 .toml files validate through the existing configuration path without launching training, and a consistency check verifies the full six-by-three matrix, matched common settings/seeds, budgets, cadence and unique outputs against the document.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 The experiment document and all 18 initial run configurations exist, with exact seed triples, run IDs, output paths and manual launch guidance recorded.
- [ ] #2 Configuration validation and document/matrix consistency checks pass; their commands and results are recorded as completion evidence without campaign solves.
- [ ] #3 All acceptance criteria are verified against delivered files and validation evidence; no training run or post-run analysis script is required to finish TASK-40.
- [ ] #4 The handoff clearly separates user-launched TASK-41 runs and TASK-42 analysis/evidence review from any separately approved follow-up investigation.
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
<!-- SECTION:NOTES:END -->
