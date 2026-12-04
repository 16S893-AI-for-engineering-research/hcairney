---
id: TASK-21
title: Implement shared terminal rewards and evaluation metrics
status: Done
assignee:
  - '@codex'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 19:02'
labels: []
milestone: m-3
dependencies:
  - TASK-20
references:
  - implementation_guide.md
ordinal: 21000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.6, 6.8 and 1.4; D10 in DECISIONS.md.

Approved conversation scope: implement reusable Python-only scoring, terminal-return assignment and optional inspection output. Keep targets, rewards and all RL machinery separate from the C++ solver. Training reward scope, global-return weighting and replay sampling remain independent choices.

Use fixed wall scales, target cell averages and the unit floor. Initially use identity reward scaling, no coefficient regularization and no failure penalties or partial-ensemble admission. E_volume remains the common primary metric regardless of training settings; E_volume_abs always uses actual cell-width/h weights.

TASK-20 supplies the identified mesh-specific target and scales. Physical-fit thresholds belong to TASK-24; study matrices, replay, learner integration, solve orchestration, persistence of full lifecycle records and pause/recovery behavior belong to their later owner tasks. This task provides scoring and inspection, not those systems.

Scope guard: preserve the guide contracts and milestone gate. Focused tests verify calculations and rejection behavior, not physical-model validity. This update records agreed work only; no source or documentation implementation is authorized yet.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A reusable Python module, proposed as python/channel_rans/rewards.py, prepares validated mesh-specific targets with owned read-only arrays, target/mesh identities and fixed physical scales; derives normalized volume and equal-cell weights from actual geometry; and has no PyTorch or learner dependency and introduces no reward or target dependency into the C++ solver.
- [x] #2 Accepted profiles use delta_i_plus=(mean_U_i-Utarget_i)/u_tau and e_i=delta_i_plus/max(abs(Utarget_i/u_tau),1). Local returns are -e_i^2; global mode assigns -E_volume or -E_cells identically to every cell, with explicit global weighting and no replay-sampling argument, reward scaling, regularization or failure penalty.
- [x] #3 Every accepted evaluation exposes its mean profile, per-cell absolute and floored-relative errors, and all four named metrics: E_volume=sum((Delta_y_i/h)*e_i^2), E_cells=mean(e_i^2), E_volume_abs=sum((Delta_y_i/h)*delta_i_plus^2), E_cells_abs=mean(delta_i_plus^2). Metrics are independent of reward scope and global-return weighting.
- [x] #4 Scoring accounts for every prescribed realization, including missing attempts, and requires a nonempty complete ensemble with all realizations successful. Errors are calculated after averaging profiles; individual-profile metrics and profile spread are diagnostic only. Single-profile evaluation is the M=1 case.
- [x] #5 Failed or incomplete evaluations return an explicit unaccepted result and reason, with no accepted mean profile, metrics or returns; requesting returns from a rejected result fails. Malformed/nonfinite inputs, invalid geometry or scales, shape mismatches and mismatched meshes are rejected without silent repair, successful-subset scoring, retries or fabricated numeric scores.
- [x] #6 Separate optional reporting and a runnable inspection script provide a concise terminal summary and JSON output containing target/mesh identities, acceptance/rejection information, prescribed/successful counts, reward settings, all common metrics, per-cell geometry/target/mean/error/denominator/weights/returns, and ensemble diagnostics. Rejected evaluations use null accepted metrics/returns, and inspection does not alter calculations or trigger automatic persistence.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused automated tests pass for hand-calculated unequal-width metrics, values below/at/above the unit floor, local/global routing, weighting independence, single-profile/ensemble consistency, opposite-error cancellation and complete-ensemble requirements.
- [x] #2 Validation tests cover malformed/nonfinite data, shape and mesh mismatch, invalid geometry/scales, failed and missing realizations, refusal to assign rejected returns, and report contents including null rejected scores and unchanged results when reporting is enabled.
- [x] #3 A runnable inspection example demonstrates the shared scoring path, terminal summary and optional JSON report using the TASK-20 target and a compatible saved valid profile, without introducing learner or solve-orchestration machinery.
- [x] #4 Python interface, input units/shapes/ownership, rejection behavior, ensemble diagnostics and inspection usage are documented; the guide explicitly defines E_volume_abs with Delta_y_i/h independently of training weights, with D10 updated only as needed to reflect agreed contracts.
- [x] #5 Implementation notes record verification commands/results and evidence against every acceptance criterion; the implementation plan matches delivery before criteria are checked or the task is closed, without unsupported physical-accuracy or model-validation claims.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Deliver the approved Python-only target preparation, complete-ensemble scoring and separate terminal return API using strict NumPy inputs and owned read-only outputs. Validate TASK-20 content identities and physical scales. Make package extension access lazy so scoring works without a built solver extension.
2. Use test-first hand calculations, then add routing, ensemble cancellation/completeness, malformed input, ownership and report checks.
3. Add separate reporting and a saved-profile inspection CLI with explicit success/status and exact mesh checks; demonstrate against a TASK-20 projection and compatible saved steady profile. No orchestration or learner features.
4. Document interfaces, diagnostics and usage; clarify absolute-volume weights in the guide and D10.
5. Run focused and available regression checks, record criterion evidence and finalize.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning-only update from the user-approved conversation: Python-only reusable scoring and return assignment; complete-ensemble error-of-mean objective; all four invariant metrics; no accepted score for failed/incomplete evaluations; optional separate terminal/JSON inspection; explicit absolute-volume weights. TASK-20 now shows completed. No source or documentation edits performed, no verification claimed and no criteria checked. Task remains To Do; decision-needed label removed because remaining physical thresholds and study choices are owned elsewhere.

Implementation authorized by the user request to implement TASK-21; this supersedes the earlier planning-only restriction. Delivered plan reviewed and matches source, reporting, saved-artifact inspection and documentation. No C++ solver code, learner, replay, lifecycle persistence, recovery or physical-fit thresholds changed.

Verification: build/task-4-dev-venv/bin/python -m pytest tests/python/test_rewards.py -q: 9 passed. Full tests/python: 41 passed (one existing CUDA-driver warning from CPU learner-spike tests). TASK-20 unittest discovery: 6 passed. ctest --test-dir build/task20-release --output-on-failure -j4: 27/27 passed. git diff --check passed. Initial hand-calculation test failed on the missing rewards API before implementation; reporting test failed on the missing report module before implementation.

AC1: validation/ownership and projection tests exercise fixed scales, content IDs, geometry-derived unequal weights, owned read-only target/result/attempt arrays. A clean subprocess imports scoring without torch or channel_rans._channel_rans. Lazy optional-extension access preserves existing binding tests; full Python and standalone CTest suites passed.
AC2: hand-calculation, floor/routing and non-unit-wall-scale tests verify delta_plus, unit-floor errors, local returns and identical explicit volume/cells global returns; invalid and irrelevant weighting is refused.
AC3: hand-calculated E_volume=3.25, E_cells=2.5, E_volume_abs=12.25 and E_cells_abs=8.5 verified for widths .25/.75; metrics remain unchanged across return routes.
AC4: tests verify M=1, duplicated-profile consistency, prescribed ordering, opposite-error mean cancellation with nonzero individual metrics/population spread, nonempty prescribed IDs, missing attempts and all-success requirements.
AC5: tests verify failed/missing explicit rejection with absent accepted mean/metrics and refused returns; malformed/nonfinite vectors, duplicate/unknown IDs, mesh/shape mismatch, geometry/scales and arithmetic overflow raise ValueError without repair or numeric penalties.
AC6: report tests verify identities, counts, settings, all metrics, per-cell geometry/errors/weights/returns, diagnostics, null rejected scores and unchanged calculations. Explicit writer refuses overwrite. Real saved-profile inspection tests verify accepted JSON/summary, rejected metadata (exit 1 with null scores) and mismatched geometry (exit 2).

Runnable example: generated TASK-20 target runs/task21/target.json, separately ran the solver with runs/task21/inspection_config.json, then inspected saved runs/task21/profile/channel_final_profile.csv and metadata using scripts/inspect_rewards.py --scope global --global-weighting cells --json-output runs/task21/report.json. Accepted 1/1; E_volume=0.0023411627, E_cells=0.0012995516, E_volume_abs=0.97045994, E_cells_abs=0.51793865. Inspection itself never runs the solver. This is a smoke-test profile, not an adopted physical baseline or physical-model validation.

Interface, units, ownership, malformed-input versus rejection behavior, diagnostics, optional report format and runnable commands documented in docs/task-21-terminal-rewards.md and linked from READMEs. Guide absolute-volume formula clarified to Delta_y/h independently of training weights; D10 records only agreed implementation contracts. Later milestone gates remain unchanged.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented Python-only target preparation, complete-ensemble shared metrics, separate local/global terminal returns, optional reporting and saved-profile inspection. Documented contracts and clarified fixed absolute-volume weights. Verified 9 focused tests, 41 full Python tests, 6 TASK-20 tests, 27 standalone Release checks and a real saved-profile inspection. No physical-fit or model-validity claim; later lifecycle and learner work remain out of scope.
<!-- SECTION:FINAL_SUMMARY:END -->
