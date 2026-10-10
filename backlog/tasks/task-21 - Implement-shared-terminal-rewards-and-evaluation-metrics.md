---
id: TASK-21
title: Implement shared terminal rewards and evaluation metrics
status: In Progress
assignee:
  - '@codex'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 18:55'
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
- [ ] #1 A reusable Python module, proposed as python/channel_rans/rewards.py, prepares validated mesh-specific targets with owned read-only arrays, target/mesh identities and fixed physical scales; derives normalized volume and equal-cell weights from actual geometry; and has no PyTorch or learner dependency and introduces no reward or target dependency into the C++ solver.
- [ ] #2 Accepted profiles use delta_i_plus=(mean_U_i-Utarget_i)/u_tau and e_i=delta_i_plus/max(abs(Utarget_i/u_tau),1). Local returns are -e_i^2; global mode assigns -E_volume or -E_cells identically to every cell, with explicit global weighting and no replay-sampling argument, reward scaling, regularization or failure penalty.
- [ ] #3 Every accepted evaluation exposes its mean profile, per-cell absolute and floored-relative errors, and all four named metrics: E_volume=sum((Delta_y_i/h)*e_i^2), E_cells=mean(e_i^2), E_volume_abs=sum((Delta_y_i/h)*delta_i_plus^2), E_cells_abs=mean(delta_i_plus^2). Metrics are independent of reward scope and global-return weighting.
- [ ] #4 Scoring accounts for every prescribed realization, including missing attempts, and requires a nonempty complete ensemble with all realizations successful. Errors are calculated after averaging profiles; individual-profile metrics and profile spread are diagnostic only. Single-profile evaluation is the M=1 case.
- [ ] #5 Failed or incomplete evaluations return an explicit unaccepted result and reason, with no accepted mean profile, metrics or returns; requesting returns from a rejected result fails. Malformed/nonfinite inputs, invalid geometry or scales, shape mismatches and mismatched meshes are rejected without silent repair, successful-subset scoring, retries or fabricated numeric scores.
- [ ] #6 Separate optional reporting and a runnable inspection script provide a concise terminal summary and JSON output containing target/mesh identities, acceptance/rejection information, prescribed/successful counts, reward settings, all common metrics, per-cell geometry/target/mean/error/denominator/weights/returns, and ensemble diagnostics. Rejected evaluations use null accepted metrics/returns, and inspection does not alter calculations or trigger automatic persistence.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused automated tests pass for hand-calculated unequal-width metrics, values below/at/above the unit floor, local/global routing, weighting independence, single-profile/ensemble consistency, opposite-error cancellation and complete-ensemble requirements.
- [ ] #2 Validation tests cover malformed/nonfinite data, shape and mesh mismatch, invalid geometry/scales, failed and missing realizations, refusal to assign rejected returns, and report contents including null rejected scores and unchanged results when reporting is enabled.
- [ ] #3 A runnable inspection example demonstrates the shared scoring path, terminal summary and optional JSON report using the TASK-20 target and a compatible saved valid profile, without introducing learner or solve-orchestration machinery.
- [ ] #4 Python interface, input units/shapes/ownership, rejection behavior, ensemble diagnostics and inspection usage are documented; the guide explicitly defines E_volume_abs with Delta_y_i/h independently of training weights, with D10 updated only as needed to reflect agreed contracts.
- [ ] #5 Implementation notes record verification commands/results and evidence against every acceptance criterion; the implementation plan matches delivery before criteria are checked or the task is closed, without unsupported physical-accuracy or model-validation claims.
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
<!-- SECTION:NOTES:END -->
