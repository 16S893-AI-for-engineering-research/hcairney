---
id: TASK-035
title: Add live-training cumulative bin-return collection diagnostics
status: To Do
assignee: []
created_date: '2026-10-31 18:50'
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
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The human-managed charles_ig.in accepts COLLECTION_DIAGNOSTIC N, with exactly one positive integer N measured in accepted collection steps. Absence disables diagnostics without creating a diagnostic CSV. Malformed, duplicate/conflicting, or unsupported use without the required live-training collection setup fails clearly before flow advancement. No extra user-supplied output path or scientific setting is required.
- [ ] #2 Live preparation validates the directive and records the resolved diagnostic interval and output location in resolved run settings. It does not rewrite the human-managed CharLES input or introduce a competing configuration entry point.
- [ ] #3 During each episode, output occurs after every N accepted collection steps counted from the start of collection, excludes all warmup, and always includes the final collection endpoint exactly once. The counter and cumulative averaging reset between episodes. N greater than the collection length produces only the final endpoint.
- [ ] #4 Each diagnostic uses all scored owned cells, the existing fixed bin/reference/floor contract, and the cumulative time-weighted post-step velocity since collection began. Temporal averaging precedes volume-weighted bin averaging and error calculation; it is neither an instantaneous-error average nor a moving/disjoint window. Readout does not finalize or reset accumulation, and normal sampling continues afterward.
- [ ] #5 A single collection-diagnostic.csv in the live run directory contains one row per bin per diagnostic endpoint, with episode identity, actual deployed policy identity, solver step/time, accepted collection count/duration, bin identity/label, observed and reference bin means, signed normalized discrepancy z_b, absolute bin return -abs(z_b), squared bin return -(z_b*z_b), and final-endpoint indicator. Volume-weighted global absolute and squared returns are also retained with an unambiguous documented representation. Finite values and sufficient numeric precision permit independent checking against the fixed scoring contract.
- [ ] #6 The CSV is created without overwriting existing output, written progressively, and flushed after each diagnostic endpoint so completed records remain available after interruption. Creation/write/flush failures stop clearly rather than silently disabling requested diagnostics; interrupted output is not presented as a completed run.
- [ ] #7 Diagnostic enablement changes neither solver fields, collection length, policy installation/scheduling, learner updates, replay data, nor final training labels. Live training retains the current global-volume absolute-error objective; squared diagnostic returns do not change training configuration. Disabled behaviour remains compatible with existing runs.
- [ ] #8 Automated CPU/native/device tests as applicable independently check intermediate cumulative scores against known histories and existing numerical bounds; warmup exclusion and episode reset; continued accumulation after repeated readouts; final diagnostic agreement with terminal scoring; interval 1, non-dividing intervals, and intervals longer than collection; configuration and output failure paths; and disabled behaviour. No tolerance is enlarged merely to accommodate a failure.
- [ ] #9 A short actual single-rank live-training solver regression reproduces the retained clean TASK-023 v6 / TASK-025 four-episode, 16-step validation case with matching numerical inputs, seeds, tracking and learner settings, fresh identities/directories, and diagnostics enabled at intermediate collection endpoints. Matching retained source/native fields and final restart numerical fields are exactly identical to the applicable retained baseline, excluding only expected identity/path/timestamp/timing differences. Existing continuity, deployed-policy, learning, final-score and field-preservation checks still pass. Investigate any numerical difference; do not silently substitute tolerance-based acceptance.
- [ ] #10 Documentation describes the CharLES directive, fixed CSV schema/location, cumulative scoring equations and units, warmup/reset/final-endpoint behaviour, interruption/error handling, and distinction between diagnostic cadence and total collection duration. It explains that cumulative smoothing alone is not evidence of convergence and makes no physical or useful-learning claim.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Before solver execution, identify and pin the exact TASK-023/025 baseline, matching input/build/settings and fresh run command; declare CPU/build/GPU/CFD time, memory and output budgets and obtain explicit execution approval. Historical task approvals are consumed, not inherited; use the existing fail-closed idle-GPU checks and no unapproved retries or production-length run.
- [ ] #2 Retain reproducible commands/results, build and input identities, CSV examples and independent numerical/unchanged-field comparison reports. Record changed paths, measured short-run overhead and finite output/memory accounting; distinguish CPU/native/device tests, actual solver verification and any blocked checks. Do not claim solver acceptance from mocks or close the task with the required actual solver regression unverified.
<!-- DOD:END -->
