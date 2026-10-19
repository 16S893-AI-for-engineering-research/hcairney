---
id: TASK-42
title: Assess coordinate-only fitting against predeclared gates
status: Done
assignee:
  - '@agent'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-19 14:30'
labels:
  - implementation
milestone: m-6
dependencies:
  - TASK-41
references:
  - implementation_guide.md
ordinal: 42000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.4; 7 Phase 9; 9.

A scientifically useful outcome includes diagnosing a plateau rather than equating critic loss with physical success.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Report common spatial/absolute velocity metrics, baseline improvement, convergence reliability, saturation and variation across all declared seeds.
- [x] #2 Observed outcomes are assessed against predeclared thresholds; unresolved numerical/data/bounds/model/learner causes are distinguished without changing success criteria post hoc.
- [x] #3 Any failed gate or scope revision is explicit; single-case fitting is not claimed as coefficient identification, transfer or LES validation.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
## Approved scope and starting point
Assess existing coordinate-only results, without launching more training or campaign solver runs. The original 18 runs in runs/task-40/ are the primary frozen comparison; the other task-40* collections are explicitly separated supporting follow-up evidence. The user approved this split, not a new parameter search or revised success criteria. A failed physical-fit outcome or plateau can still be a completed assessment if reported honestly; missing required evidence is not an automatic pass.

This plan is for a fresh-context agent. Start with backlog instructions overview and task-execution, then backlog task view 42 --plain and backlog task view 41 --plain. TASK-41 must be completed first. Read its delivered docs/task-41-execution-audit.md and machine-readable audit outputs (or find their actual recorded paths in TASK-41 notes). If TASK-41 remains incomplete, report the dependency rather than assuming its preliminary checks are verified. Assign yourself/mark In Progress when eligible and beginning work. Do not start TASK-48 or create follow-up tasks without approval.

## Required reading and frozen assessment rules
Read docs/task-40-coordinate-only-experiment.md and docs/task-24-fit-qualification.md in full, docs/task-22-baselines.md and the retained full-precision baseline evidence it identifies, docs/task-37-selection.md, implementation_guide.md sections 2.4, Phase 9 and 9, and scripts/README.md reporting sections. Inspect existing scripts/rank_training_runs.py, plot_training_history.py, plot_best_learned_profile.py, plot_best_learned_coefficients.py and task_40_summary_plots.py before reusing them. Rankings contain minima of successful saved selections, not proof of run completion, and ranking averages alone do not satisfy this task.

Primary matrix: NASA TMR Re550 (Re_tau=546.73907), N64 tanh a=2, unforced M=1; local/global equal-cell/global volume reward crossed independently with cells/volume replay; S1=4000111/4000112/4000113, S2=4000121/4000122/4000123, S3=4000131/4000132/4000133. Original budget is 1,000 training + 101 selection solves per run; selection boundaries 0,10,...,1000. Every policy is evaluated unperturbed and reconverged from the fixed saved C=0.4 flow. E_volume is volume-weighted mean squared floored-relative velocity error, not RMS, independent of training reward/replay.

TASK-24 qualification: a valid learned profile must have strictly lower E_volume than the matching undamped C=0.4 baseline to show progress (saved N64 value 0.15037852534989893). Beating sampled van Driest (kappa=0.4, A_plus=26, outer_model=none; approximately 0.002341162724) is ideal, NOT mandatory. Load full-precision retained baseline scores and verify matching case/mesh/target/normalization. No new absolute cutoff, percentage improvement, regional/coefficient gate or across-seed pass fraction is permitted. DNS is the fixed ground truth convention without added uncertainty weighting or target perturbations.

## Implementation steps
1. Implement a reproducible offline analysis entry point (suggested scripts/report_task42_coordinate_fits.py), a findings report docs/task-42-coordinate-only-assessment.md, and machine-readable per-run/selection/collection tables under docs/task-42/. Read all campaign evidence without modifying it; write reports/figures only to explicit separate destinations. Carry TASK-41 verification status and limitations into the analysis. Detect expected missing runs rather than trusting discovery or a pre-existing ranking.
2. For all 18 original runs, extract every successful saved unperturbed selection and identify the best and true final policy separately under the existing E_volume/tie rule. Report best boundary, best/final E_volume, reductions versus both baselines, E_cells, E_volume_abs and E_cells_abs. Report regional/profile diagnostics and bulk-velocity error, raw/executed coefficient ranges and endpoint-inclusive volume-weighted saturation. Recover these from saved diagnostics/profiles or offline actor inference where possible; document region definitions and formulas as descriptive diagnostics, not new gates. Never substitute exploratory reward or critic loss for physical performance. Keep absent/failed/incomplete finals missing with an explicit reason.
3. Produce full actual-selection learning curves for all six configurations and all three seeds, showing regressions alongside optional running-best curves and both baselines. Show seed-level tables as well as descriptive summaries; do not present only the best seed or means. Compare best-versus-final behaviour and seed variation without inventing a reliability pass percentage. If publication/presentation figures are produced, load and follow the figure-styling skill.
4. Report convergence reliability and work from the verified execution audit and saved evidence: attempted/returned/failed training, selection and extra diagnostics separately, accepted/rejected steps, nonlinear iterations and unavailable work. Distinguish valid physical non-improvement from failed/unconverged/missing evidence. Reconcile totals rather than multiplying nominal budgets and assuming completion.
5. Add a clearly labelled supplementary section for runs/task-40-extended/, runs/task-40-longruns/, runs/task-40_scaled_inputs_sweep/ and runs/task-40_pretrained_actor_sweep/, with corresponding configs/task-40-extended/, configs/task-40-longruns/, configs/task-40-scaled_inputs_sweep/ and configs/task-40-pretrained_actor_sweep/. Inventory declared settings/seed groups versus retained outputs, completion/failures, best/final summaries and separately counted available work. Identify changed coordinates/activation/noise/update/batch settings, longer budgets/cadence, scaling/replay changes and pretrained actor sources. The original fixed-baseline initialization rule does not describe pretrained actors. Resolve archive versus extracted duplicates and any true continuations by run/segment identities and hashes; do not count repeated evidence twice or assume similarly named long runs resume earlier ones. Do not extract archives over existing evidence. Follow-up seeds reuse original triples: these are not fresh independent replications. Record any unavailable training detail (including checkpoint_only retention) as unknown/lower-bound rather than inventing it. Existing rankings are leads to verify, not acceptance evidence on their own. Keep the main full diagnostic reporting focused on the original 18; supplementary studies support interpretation and do not replace the frozen comparison or require a new equally extensive campaign qualification.
6. Assess outcomes against unchanged TASK-24 rules. Distinguish evidence about numerical stopping/convergence, input/data consistency, action-bound saturation, representational/model limits and learner instability. Label causal explanations as hypotheses unless demonstrated; do not equate low critic loss with success. Explain material regressions and plateaus and whether the follow-up studies provide controlled support or only suggest possible explanations. State failed gates and scope differences explicitly. Single-case fitting establishes neither coefficient identification, transfer, continuum accuracy, LES validation nor general physical validity.
7. Add focused offline tests for metric/baseline formulas, best/final distinction and later-tie handling, missing/failed/non-finite selections, seed completeness, endpoint-inclusive volume saturation, duplicate/continuation accounting and truncated/unknown work. Ensure the analysis cannot train, step a solver or mutate campaign inputs. Run relevant reporting tests and regenerate the complete report/tables/figures from the retained evidence; record exact commands, environment and reproducibility/input identities. Reuse TASK-41 audit rather than duplicating its full integrity implementation.

## Preliminary observations to independently verify
Prior inspection of terminal records found original best E_volume between 0.004606049128034162 and 0.005595581668527595: all 18 below C=0.4, none below van Driest. Three original final policies regress beyond C=0.4: global-cells/replay-cells/S1 (~0.2718628972), global-cells/replay-volume/S1 (~0.2704022029), global-volume/replay-volume/S1 (~0.2772647601). All originals recorded 1000 training and 101 selection solves with zero failed returned solves. Follow-up ranking headers list 1944 runs each for extended/longruns and 972 each for scaled/pretrained; headers neither establish completeness nor exclude duplicate/continued work. These observations are starting leads, not findings to copy without verification.

## Decisions reserved to the user and finalization
No new training, campaign solver/reconvergence runs, replacement evidence, altered thresholds/tolerances, seed search or production-learning changes are authorised. TASK-24 requires tenfold-tighter candidate/reference rescoring only if a claimed gain is comparable to numerical stopping differences; it is not an automatic requirement for every fit. If that condition or another evidence gap arises, report it and ask for approval before new solves; otherwise assess with existing evidence and state limits. Do not silently expand the supplementary section into a new full study or claim reused seeds establish independent validation.

Before closing, read backlog instructions task-finalization. Map report sections and objective checks to AC #1-3, retain unresolved scientific causes explicitly, record validation commands/limitations in implementation notes, check only supported criteria, add a concise evidence-based final summary and mark Done if the assessment is complete. A negative scientific finding does not by itself block completion; an unreported or waived requirement does. Preserve acceptance criteria and existing dependencies unchanged.

Approved refinement: use existing follow-up plots and text summaries for supplementary evidence; do not inventory huge raw follow-up folders exhaustively. Flag unsupported work and duplicates as unknown. Keep original 18-run evidence fully assessed.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User approved using existing follow-up plots/text summaries instead of exhaustive raw follow-up folder analysis. Delivered docs/task-42-coordinate-only-assessment.md, offline scripts/report_task42_coordinate_fits.py, generated original selection/run/diagnostic/collection tables and six PDF curves under docs/task-42. Original 18 verified against existing TASK-41 audit and saved array hashes; supplementary ranking snapshots explicitly lack completion/final/unique-work certification. Validation: OMP_NUM_THREADS=MKL_NUM_THREADS=OPENBLAS_NUM_THREADS=1 /home/gridsan/hcairney/.conda/envs/channel-rans-dev/bin/python -m pytest tests/python/test_task42_report.py -q (5 passed); same interpreter scripts/report_task42_coordinate_fits.py --output docs/task-42 --plots (18 reported); git diff --check passed. pdfinfo unavailable for optional figure metadata inspection; PDF generation succeeded. No campaign solve/training run.

Final hardening: offline report rejects destinations beneath runs/ or configs/ before reading inputs; added regression test. Final focused suite 6 passed (1.08s), regenerated 18-run report, git diff --check passed. Replaces earlier 5-test count.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Assessed all 18 original runs against unchanged TASK-24 gates: all selected best policies beat C=0.4, none beats optional van Driest, and three final policies regress beyond C=0.4. Published full-precision seed/selection diagnostics, six learning curves, audited work and clearly limited follow-up ranking summaries. Six offline tests pass; no new campaign solves or physical-validation claim.
<!-- SECTION:FINAL_SUMMARY:END -->
