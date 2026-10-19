---
id: TASK-41
title: Run reproducible coordinate-only physical fits
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-19 13:01'
labels:
  - implementation
milestone: m-6
dependencies:
  - TASK-40
references:
  - implementation_guide.md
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
- [ ] #1 Every predeclared local/global run uses matched budgets/settings, immutable perturbations and fixed baseline initialization with complete provenance.
- [ ] #2 Periodic/final unperturbed reconverged metrics and checkpoints persist; all attempted and failed solves count under the declared budget policy.
- [ ] #3 Run failures pause rather than trigger automatic retries or a changed experimental configuration.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
## Approved scope and starting point
Close out execution using the already collected original campaign; do not launch training. The primary study is exactly the 18 outputs under runs/task-40/, corresponding to configs/task-40/*.toml. The user approved an execution audit followed by TASK-42 analysis. Other task-40* collections are supplementary follow-up studies, not replacement runs and not required to pass the original execution criteria. Preserve the original acceptance criteria and frozen design.

This plan is for a fresh-context agent. Start with backlog instructions overview, task-execution, and backlog task view 41 --plain. Check the current checkout and TASK-40 dependency, then assign yourself/mark In Progress when actually beginning work. TASK-42 is a separate dependent task; do not implement it here.

## Required reading and contracts
Read docs/task-40-coordinate-only-experiment.md in full, docs/task-24-fit-qualification.md, docs/task-37-selection.md, the TASK-38 checkpoint documentation identified through its task record, configs/task35-frozen-settings-v1.json, and the relevant implementation_guide.md sections. Inspect scripts/check_task40_matrix.py, python/channel_rans/{train,selection,checkpoint,exploration,records}.py and their focused tests before choosing verification APIs. The current matrix checker was written before outputs existed; do not assume its fresh-output assertions can audit an executed campaign.

Frozen case: NASA TMR Re550, Re_tau=546.73907, N64 tanh a=2, M=1, f=0. Cross local/global equal-cell/global volume reward with cells/volume replay. Three matched seed triples (network, exploration, replay): S1=4000111/4000112/4000113; S2=4000121/4000122/4000123; S3=4000131/4000132/4000133. All solves start from docs/task-22/initialization.json; the actor starts at C=0.4. TASK-35 scientific settings are unchanged except declared reward/replay axes. Per run: 1,000 attempted training evaluations, unperturbed selection at 0 and every 10 completed evaluations after updates, final check reused at 1000, 101 selection solves, 1,101 total. Only normal completion saves a resumable checkpoint; selection actors are not resumable checkpoints. Failures consume attempted work and pause without automatic retry/noise redraw/configuration changes.

## Implementation steps
1. Inventory the expected six-by-three matrix from the frozen document/configurations, not merely discovered run directories. Preserve all inputs and run evidence read-only. Create an offline execution-audit script (suggested scripts/verify_task41_execution.py) and durable report docs/task-41-execution-audit.md, with a compact machine-readable audit table under docs/task-41/. Keep generated output outside campaign directories and fail/report clearly on missing, corrupt, duplicate or inconsistent evidence.
2. For AC #1, compare every saved run.json resolved/authoring configuration with its declared TOML and frozen settings, allowing only documented axes and operational identities. Verify all seed triples, physics/mesh/target, numerical controls, fixed flow and actor initialization, noise settings, update schedule, replay, budgets/cadence and save policy. Verify retained input hashes and software/build/thread identities; distinguish historical software from the current checkout. Inspect snapshot/behavior and attempt provenance for fixed behavior within each evaluation and recorded exploration identity. State what is verified from saved evidence versus only supported by software tests; do not pretend logs prove unavailable RNG history.
3. For AC #2, reconcile history.jsonl, performance.jsonl, store/attempts.jsonl, committed evaluation evidence, input/result files and terminal run_stop records. Verify unique attempted/returned/failed training and selection work, exact boundary cadence, successful finite reconverged scores, final-boundary reuse, and separate accepted/rejected/nonlinear/unavailable work. Failed work is part of attempted work, not extra work to add twice. Truncated or non-returned work remains unknown/lower-bound. Verify selection actor/reference and committed evidence hashes, recompute best/latest choice from successful E_volume with later-boundary tie handling, and check final checkpoint integrity using existing loaders without stepping training. Load best and final actors for every original run; do not rerun physical evaluations. Check all scheduled saved selections/evidence for integrity, not just best-policy file presence.
4. For AC #3, inspect all original histories and available launch/stdout/stderr/exit evidence for errors, repeated starts, retries, seed/config overrides and post-error work. If no campaign failure occurred, say so: the campaign did not exercise pause-on-failure. Use relevant existing focused failure-path tests as separate software evidence and retain the recorded historical source identity. Do not infer absence of retries solely from zero failed returned solves. Explicitly record missing launcher evidence and assess whether it prevents a criterion being verified; ask the user rather than silently waiving it.
5. Test the audit with focused small fixtures for matrix completeness, mismatched settings/hashes, missing/truncated logs, duplicate attempt accounting, failed/incomplete selections and inconsistent best/final/checkpoint references. Prefer offline tests with solver/training work forbidden; do not create campaign solves. Run the full original audit and relevant existing selection/checkpoint/failure regressions as practical, distinguishing temporary software fixtures from campaign work. Record exact commands, environment, pass/fail counts and limitations in the report.
6. Report one row per original run and aggregate costs; map evidence explicitly to AC #1-3. Handoff to TASK-42 the verified matrix, best/final references, accounting and any unresolved limitations. Do not claim physical validity or write TASK-42 findings in this task.

## Preliminary observations to independently verify
A prior read-only inspection found 18 normal run_stop records at boundary 1000, each with 101 selection_result boundaries 0,10,...,1000 and one final checkpoint manifest. Terminal ledgers sum to 18,000 training + 1,818 selection = 19,818 returned/attempted solves, zero failed returned solves and zero unavailable solver work. These are leads, not completed integrity checks or pre-checked acceptance criteria.

## Stop conditions and finalization
No replacement runs, new training, campaign reconvergence/diagnostic solves, configuration changes, relaxed tolerances, seed changes or rewriting saved evidence are authorised. Use the compatible recorded environment/code for loading where necessary; if unavailable or evidence cannot be verified, document the blocker and ask the user. Do not regenerate missing physical inputs or treat current software tests as proof of historical execution. Changes to production behaviour or expanded study scope require review.

Before closing, read backlog instructions task-finalization, objectively verify each criterion, record the report/check commands and limitations in implementation notes, check only proven criteria, add a concise final summary and mark Done only if justified. Leave unresolved execution criteria open for user review. No new Definition of Done items or scientific gates are imposed by this plan.

User-approved revision: proceed with offline historical-source/artifact/structural-state integrity checks despite normal-loader environment mismatch. Do not patch environment identity, edit historical manifests or weaken production loaders. Verify payload/model/optimizer/replay/RNG structure without training; explicitly leave exact resume on this machine uncertified. Accidental LLSUB.404794 resubmission is separately documented and excluded from original solve accounting.

Closeout: review the completed docs/task-41/execution-audit.json against its unchanged auditor and original evidence, run focused offline-audit/selection/checkpoint/failure regressions, replace the preliminary report with final criterion mapping and per-run handoff, and finalize TASK-41 only within the approved offline-integrity scope. Exact resume remains explicitly uncertified; no campaign solves or TASK-42 analysis.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Preliminary audit paused for user review; see docs/task-41-execution-audit.md. All 18 original LLSUB.650666 logs report exit 0; saved histories report 1000 boundaries/run, 101 selection checks/run at 0:10:1000 and combined 19,818 attempted/returned solves with zero reported solver failures. These are inventory/reported totals, not completed evidence reconciliation. Found a later LLSUB.404794 submission: all 18 duplicate launches exit 2 because output directories already exist; each rank continues to its remaining configs after errors. Do not count these as solver failures or silently omit them from pause-on-failure review. Need user confirmation whether this was an accidental separate resubmission rather than an automatic retry/original workflow. No saved data/configuration modified, no training/resume/solve run, no acceptance criteria checked. Full auditor, actor/checkpoint integrity verification, regressions and criterion mapping remain. Project interpreter import succeeded with one-thread settings; default shell Python lacks package. Task remains In Progress pending review.

User confirmed LLSUB.404794 was an accidental resubmission. Retain its rejected-launch evidence separately, exclude it from original solve accounting, and resume the approved read-only audit. This resolves the submission-intent question, not the remaining integrity checks.

Submission review resolved by user confirmation. Continued with direct read-only checkpoint loading: representative original task40-local-replay-cells-s1 normal load_checkpoint fails required environment/software/build mismatch. Recorded CPU Platinum 8260 vs current Gold 6130; recorded extension e390db27... differs from both retained build candidates (098f1599... and 4de406e1...). Python source identity also differs. Best/final actor-only loads pass recorded hashes at boundaries 910/1000. No solves/training or bypasses performed. Per approved stop condition, request original compatible environment or approval to revise to offline artifact/source/structural-state integrity checks while explicitly leaving exact-resume compatibility uncertified. Updated docs/task-41-execution-audit.md; all criteria remain open.
<!-- SECTION:NOTES:END -->
