---
id: TASK-48
title: Freeze the full unforced state-only comparison matrix
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-19 16:25'
labels:
  - implementation
milestone: m-7
dependencies:
  - TASK-46
  - TASK-47
  - TASK-78
  - TASK-82
  - TASK-83
  - TASK-84
references:
  - implementation_guide.md
  - scripts/check_task48_matrix.py
documentation:
  - docs/task-48-state-only-experiment.md
  - docs/task-48-verification.md
ordinal: 48000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md Sections 1.4 and Phase 9; user-approved revised scope in this conversation.

Freeze an unforced Re550 N64 tanh a2 comparison: two TASK-78 frozen activation winners (tanh/ReLU, [16,16]) initialized from their pretrained actor-only exports, each paired with a fresh matching-activation [16,16] critic. Actor and state-dependent critic inputs use adjacent three-cell stencils with fixed TASK-75 reference scaling after log1p(chi); coordinate critics use y_plus with fixed scaling after log1p, consistently in combined critics. Preserve the 18-way critic/reward/replay matrix per seed per network, totaling 108 runs using the three TASK-40 seed triples.

Common settings: actor/critic rates 1e-4/1e-3, 16 critic steps then one actor step per eligible evaluation, replay capacity64/warmup16/batch128, parameter noise .003, 10000 training evaluations, performance interval_evaluations=100, initial/final checks with final reuse, final-only resumable checkpoints, enabled paired actor-update diagnostics, velocity relaxation .5 and other approved numerical settings unchanged. Each solve starts from matching saved C=kappa velocity; select by unperturbed reconverged E_volume. Fresh critic/optimizers/replay/counters; no coordinate checkpoint migration.

User investigations here and on another machine are the accepted decision basis: no new calibration pilots required and TASK-42 is explicitly removed as a blocking prerequisite. This supersedes the historical TASK-42 gate comment. Preserve TASK-24 assessment criteria and failure/pause/no-retry contracts. Scope is documentation, configurations, automated matrix/compatibility validation and handoff only; no study training launch or physical-validation claim.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Deliver exactly 108 validated TOML configurations: two frozen TASK-78 activation winners x three matched TASK-40 seed groups x 18 unique critic/reward/replay combinations, with unique run IDs/output paths and pinned pretrained artifact identities.
- [x] #2 Automated checks verify three critic contexts and independent local/global reward/replay coverage; local reward has no global weighting. Actors and state-dependent critics use adjacent three-cell fixed-scaled state inputs; coordinate inputs use consistently fixed-scaled log1p(y_plus).
- [x] #3 Document and verify all user-approved common learner/exploration/replay/numerical settings, 10000-training budgets, interval100 checks, final-only resumable saving, enabled diagnostics, fixed C=kappa solve start, E_volume selection and separate solve accounting.
- [x] #4 Validate production configuration/loading and pretrained architecture/schema compatibility without launching campaign solves; focused regressions verify incompatible coordinate/scalar/state/stencil replay/checkpoint/initial-weight combinations are rejected.
- [x] #5 Publish reproducible study instructions and full run table, unchanged TASK-24 criteria and limitations, seed/pretraining provenance and Task49/50 handoff. Task42 is not a blocker and no calibration pilot or study launch is required.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Study document, 108 configurations and automated matrix checker exist and agree.
- [x] #2 Relevant checks pass with commands/results recorded; no campaign training or study outputs created.
- [x] #3 Acceptance criteria verified; handoff separates configuration freeze from Task49 execution and Task50 assessment.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect existing task40 matrix tooling, Task78 frozen exports, Task83 stencil support, scaling, relaxation and production configuration contracts; verify all prerequisites and identities.
2. Add a focused matrix/compatibility validation check and tests against the approved 2x3x18 contract. Generate 108 configurations using existing production options; do not alter learner/solver behavior.
3. Document full run table, exact input/pretraining provenance, settings, budgets/diagnostics, launch/check commands, failure policy, unchanged assessment and Task49/50 handoff. Update guide/decision references to this approved scope without rewriting historical evidence.
4. Run matrix validation, production CLI dry-runs and relevant bounded regressions; verify no campaign outputs. Record objective evidence and finalize through Backlog CLI.

User correction after initial freeze: switch outputs.training_evidence to checkpoint_only in all108 configs; update the strict matrix checker, add drift rejection coverage and clarify retention/final-only recovery limits in the study/verification docs; revalidate without training.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Updated scope as explicitly approved: 108 runs, pretrained tanh/ReLU winners, actor/critic stencils, scaled y_plus, exact settings/cadence and no TASK-42 prerequisite. Existing TASK-83 and TASK-84 support the requested interfaces; no learner/solver source changes are needed. Delivered configurations and read-only checker; initial matrix test failed as intended (0 configs versus108), then all14 new tests passed (8.98s). Full production-loader matrix and108 CLI dry-runs pass, no runs/task-48 output. Pretrained export hashes and frozen winner provenance verified.
Full Python attempt:1474 passed,1 skipped,9 failures in503.88s. Eight failures are missing TASK25_RUN_SOLVER environment configuration; one unchanged TASK-80 test assumes its already-completed retained output directory does not exist. No historical output deletion or unrelated test edits. Will rerun missing-environment tests with the matched existing runner and run focused regressions; record the full-suite limitation honestly.

Final verification: corrected-environment focused production/compatibility suite613 passed in156.89s, including all eight earlier missing-runner failures. Matrix-only14 passed in8.98s; all108 production CLI dry-runs passed; final read-only matrix check and git diff --check pass. One existing CPU Torch CUDA-driver warning. Broad-suite historical TASK-80 fresh-output assertion remains disclosed, not fixed or hidden; no full-suite-green claim. docs/task-48-verification.md records exact commands/results and limitations. No C++/production source edits, rebuild or campaign solves.
AC evidence: #1/#2 exact108 production-loaded configs and strict independent 2x3x18 matrix, schema/scaling/order/pretrained hash checks plus mutation tests; #3 full authored/resolved settings, unchanged numerical source except effective relaxation .5, E_volume/final-only/diagnostics/cadence/budget checks and documented accounting; #4 production dry-runs and613 bounded regressions for transfer/fresh state, replay/checkpoint incompatibility, exact resume, relaxation and diagnostics; #5 full checked108-row run table, seeds/identities, unchanged TASK-24 assessment, explicit removed TASK-42 gate and TASK-49/50 handoff in study document. Normal plan10201 solves/run,1101708 campaign; actual TASK-48 campaign work/output directories zero. All six direct dependencies complete; historical evidence/input/export bytes preserved.

Applied user-requested correction: all108 configs now set training_evidence="checkpoint_only"; save_debug_state=false and every other scientific/operational setting unchanged. Strict matrix checker verifies authored and effective evidence mode; new drift case rejects full. Updated study/verification docs: training rows live in memory/retained final-checkpoint replay, no per-evaluation training files, selection/paired diagnostic evidence unchanged, no interrupted-run recovery under final-only. Revalidation: all108 production-loaded configurations pass,15 matrix tests passed in8.67s, git diff --check passed, no runs/task-48 directory or campaign training. Existing Done status retained for this completed mechanical correction.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @hcairney
created: 2026-10-14 17:22
---
Dependency gate adjusted for parallel work: TASK-43 implementation may proceed while TASK-41/42 run elsewhere, but TASK-48 directly waits for TASK-42 so the state-only comparison cannot be frozen before coordinate-only assessment.
---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Updated the user-approved scope and removed TASK-42 as a blocker. Delivered108 validated TOMLs for two fixed-scaled three-cell pretrained TASK-78 networks x three matched seeds x18 critic/reward/replay combinations, exact approved settings and relaxation .5. Published docs/task-48-state-only-experiment.md with full run table, pinned identities, budgets, unchanged assessment and execution handoff; added strict matrix checker and14 tests. All108 CLI dry-runs, matrix checks and613 focused regressions pass; git diff --check clean. Broader suite limitation: unchanged TASK-80 test assumes its historical output is absent; eight missing-environment failures pass with corrected runner setting. No learner/solver source change or campaign training launched. Task49 execution and Task50 assessment remain separate.

User correction applied: training_evidence="checkpoint_only" in all108 configs. Checker/tests/docs updated; all108 production loads and15 matrix tests pass. Other settings unchanged; no training launched.
<!-- SECTION:FINAL_SUMMARY:END -->
