---
id: TASK-035
title: Add live-training cumulative bin-return collection diagnostics
status: In Progress
assignee:
  - '@openai'
created_date: '2026-10-31 18:50'
updated_date: '2026-11-01 20:14'
labels: []
dependencies:
  - TASK-025
references:
  - native/src/collector.cu
  - src/channel_sgs/live_run.py
documentation:
  - docs/returns.md
  - docs/device-returns.md
  - docs/live-run.md
  - docs/live-qualification.md
type: feature
ordinal: 36000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Production collection duration is currently provisional. Add an optional diagnostic to the existing live-training solver path so a user can inspect how cumulative bin-profile returns develop within episodes under the actual deployed policies. The user will analyse the CSV later, independently or with another agent; this task does not choose a collection duration, add analysis/plots, run a production campaign, or change learning behaviour. Live training may legitimately reuse policies during replay warmup; record actual policy identities rather than requiring distinct weights every episode. Keep project changes local; reference and legacy solver sources remain unchanged. The agreed configuration entry point is the human-managed CharLES input, not a second TOML override.

TASK-035 is independent of TASK-037 in implementation, enablement and completion. Coordinate a consistent documented CSV contract, not a dependency between diagnostics. Keep shared accumulation/scoring/output machinery reusable for TASK-036, which owns learner-free precursor support and qualification. Training diagnostic CSV output belongs to the current fresh run segment, including on restart, rather than the persistent run root.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The human-managed charles_ig.in accepts COLLECTION_DIAGNOSTIC N, with exactly one positive integer N measured in accepted collection steps. Absence disables diagnostics without creating a diagnostic CSV. Malformed, duplicate/conflicting, or unsupported use without the required live-training collection setup fails clearly before flow advancement. No extra user-supplied output path or scientific setting is required.
- [ ] #2 Live preparation validates the directive and records the resolved diagnostic interval and output location in resolved run settings. It does not rewrite the human-managed CharLES input or introduce a competing configuration entry point. The output is resolved within the current training segment, including resumed runs.
- [ ] #3 During each episode, output occurs after every N accepted collection steps counted from the start of collection, excludes all warmup, and always includes the final collection endpoint exactly once. The counter and cumulative averaging reset between episodes. N greater than the collection length produces only the final endpoint.
- [ ] #4 Each diagnostic uses all scored owned cells, the existing fixed bin/reference/floor contract, and the cumulative time-weighted post-step velocity since collection began. Temporal averaging precedes volume-weighted bin averaging and error calculation; it is neither an instantaneous-error average nor a moving/disjoint window. Readout does not finalize or reset accumulation, and normal sampling continues afterward.
- [ ] #5 A single collection-diagnostic.csv in the current training segment directory contains one row per bin per diagnostic endpoint, with episode identity, actual deployed policy identity, solver step/time, accepted collection count/duration, bin identity/label, observed and reference bin means, signed normalized discrepancy z_b, absolute bin return -abs(z_b), squared bin return -(z_b*z_b), and final-endpoint indicator. Volume-weighted global absolute and squared returns are also retained with an unambiguous documented representation. Finite values and sufficient numeric precision permit independent checking against the fixed scoring contract.
- [ ] #6 The CSV is created without overwriting existing output, written progressively, and flushed after each diagnostic endpoint so completed records remain available after interruption. Creation/write/flush failures stop clearly rather than silently disabling requested diagnostics; interrupted output is not presented as a completed run. Interruption does not fabricate a completed collection endpoint.
- [ ] #7 Diagnostic enablement changes neither solver fields, collection length, policy installation/scheduling, learner updates, replay data, nor final training labels. Live training retains the current global-volume absolute-error objective; squared diagnostic returns do not change training configuration. Disabled behaviour remains compatible with existing runs. COLLECTION_DIAGNOSTIC is independent of INSTANTANEOUS_DIAGNOSTIC; neither implementation nor enablement of TASK-037 is required. When both are available they may be enabled separately or together, with separate CSVs and no interference with either cadence or accumulator.
- [ ] #8 Automated CPU/native/device tests as applicable independently check intermediate cumulative scores against known histories and existing numerical bounds; warmup exclusion and episode reset; continued accumulation after repeated readouts; final diagnostic agreement with terminal scoring; interval 1, non-dividing intervals, and intervals longer than collection; configuration and output failure paths; and disabled behaviour. No tolerance is enlarged merely to accommodate a failure. Fixtures also verify completed-step episode/policy ownership, shared CSV conventions, fresh segment-local output on resume without modifying prior files, and unchanged restoration behaviour. Joint-diagnostic checks apply when both implementations are available and do not block independent completion on TASK-037.
- [ ] #9 A short actual single-rank live-training solver regression reproduces the retained clean TASK-023 v6 / TASK-025 four-episode, 16-step validation case with matching numerical inputs, seeds, tracking and learner settings, fresh identities/directories, and diagnostics enabled at intermediate collection endpoints. Matching retained source/native fields and final restart numerical fields are exactly identical to the applicable retained baseline, excluding only expected identity/path/timestamp/timing differences. Existing continuity, deployed-policy, learning, final-score and field-preservation checks still pass. Investigate any numerical difference; do not silently substitute tolerance-based acceptance.
- [ ] #10 Documentation describes the CharLES directive, fixed CSV schema/location, cumulative scoring equations and units, warmup/reset/final-endpoint behaviour, interruption/error handling, and distinction between diagnostic cadence and total collection duration. It explains that cumulative smoothing alone is not evidence of convergence and makes no physical or useful-learning claim. Document the shared CSV conventions, segment-local training paths and restart provenance, and the distinct cumulative versus instantaneous sampling/reset rules.
- [ ] #11 The cumulative and instantaneous CSVs use consistent names, units, ordering and empty-value conventions for shared columns: run identity/type, training segment identity where applicable, actual deployed actor/policy identity, solver step/time, phase, episode/window identity, bin identity/label, observed/reference velocity means, signed normalized discrepancy, and bin/global absolute and squared negative returns. Non-applicable episode/window fields are empty, not invented identities; existing identifiers and indexing conventions are documented. Diagnostic-specific columns retain their distinct meaning, including cumulative count/duration/final-endpoint versus instantaneous sample reason and phase/policy-age counters. A shared documented CSV contract does not require either diagnostic to be implemented or enabled before the other; neither task depends on the other for completion.
- [ ] #12 During training the fixed output location is the current segment directory, segments/segment-NNNNNN/, under the persistent run root, not the persistent root or a previous segment. Preparation records the resolved segment-local path. Fresh training and each resumed invocation create their own CSV exclusively in their fresh segment; no earlier CSV is appended to, overwritten or relocated. Rows retain actual solver step/time and segment/source-state provenance; historical rows remain historical even if continuation starts from an earlier committed boundary. CSV files and diagnostic-only counters are not restored as checkpoint state; scientific collection/restoration behaviour is unchanged. Precursor output uses its fresh run output directory and does not introduce precursor resume support.
- [ ] #13 Cumulative readouts, including the final endpoint, retain the episode and actual deployed policy that produced the completed collection step, even if boundary handling immediately advances the episode or installs another policy. Cadence and cumulative averaging reset at collection start in each episode; no initial-state or warmup samples are added. The accumulation, scoring and CSV implementation is reusable without embedding learner/replay requirements. TASK-036 owns extending supported execution to learner-free precursor measurement windows, using window identities and resetting only measurement counters/accumulators at window transitions; precursor execution, package handoff and its solver qualification are not TASK-035 requirements.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Before solver execution, identify and pin the exact TASK-023/025 baseline, matching input/build/settings and fresh run command; declare CPU/build/GPU/CFD time, memory and output budgets and obtain explicit execution approval. Historical task approvals are consumed, not inherited; use the existing fail-closed idle-GPU checks and no unapproved retries or production-length run.
- [ ] #2 Retain reproducible commands/results, build and input identities, CSV examples and independent numerical/unchanged-field comparison reports. Record changed paths, measured short-run overhead and finite output/memory accounting; distinguish CPU/native/device tests, actual solver verification and any blocked checks. Do not claim solver acceptance from mocks or close the task with the required actual solver regression unverified.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Audit current collection/lifecycle, fresh/resumed segment preparation, and retained exact TASK025/TASK023 baseline.
2. Add test-first CharLES directive validation and segment-local resolved configuration without rewriting input.
3. Add reusable non-finalizing cumulative collector readouts and exclusive progressively flushed CSV output, capturing completed-step episode/policy ownership before boundary handling. Preserve terminal science and disabled behavior.
4. Verify CPU/native/device fixtures, configuration and I/O failures, episode reset/cadence, final agreement, segment-local resume provenance and unchanged restoration.
5. Pin fresh inputs/build and run the single approved guarded 4-episode/16-step solver attempt with interval2; independently require exact retained source/native/final restart numerical equality and existing learning/provenance checks.
6. Document shared CSV contract, evidence, resource/overhead accounting and limitations; finalize only objectively verified criteria.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User explicitly approved current-conversation limits: CPU one numerical thread <=300s/command <=20min total <=2GiB; builds <=2 jobs <=1800s/build <=16GiB host <=5GiB new files; idle-GPU small tests <=10min total <=256MiB explicit GPU test buffers; exactly ONE actual solver attempt 4 episodes/16 steps, one rank/thread <=300s <=512MiB new output <=2GiB host <=8GiB GPU. Both fail-closed idle checks mandatory, no retry/long run. Baseline runs/task025_live_v1 (exactly qualified against TASK023 v6); verified retained executable SHA ccae7879311f2c71eb823af2b2de9191eed496ca5b245cc23a05e91040454dfe and actor/mesh/mapping/reference hashes match receipt. Fresh evidence/task035/smoke-v1.toml, runs/task035_live_v1 and runs/task035_solver_v1; new local executable pinned before execution, COLLECTION_DIAGNOSTIC 2. Approval not yet consumed.
<!-- SECTION:NOTES:END -->
