---
id: TASK-85
title: Build a tested summary script for RL training sweeps
status: Done
assignee:
  - '@pi'
created_date: '2026-10-19 19:47'
updated_date: '2026-10-19 21:32'
labels: []
dependencies: []
references:
  - scripts/rank_training_runs.py
  - runs/task-40_scaled_inputs_sweep
  - runs/task-40_pretrained_actor_sweep
documentation:
  - agent_development/implementation-plan.md
priority: high
type: feature
ordinal: 84000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Why
We want a specialised pi agent that reviews finished RL training sweeps and proposes next runs (see `agent_development/implementation-plan.md`, phases 1–2). The agent must not read raw logs or do arithmetic: one sweep has ~1000 runs and a single `history.jsonl` can exceed 300k lines. This script turns a sweep into a short, reliable, tested summary that the review agent reads instead. It is also useful by itself for manual sweep review.

## Context a fresh agent needs
- Decisions (from the plan): main score is best successful, unperturbed `E_volume`, same definition as `scripts/rank_training_runs.py` (`performance.jsonl`, `event == "selection_result"`, `status == "completed_valid"`, `metrics.E_volume`). Health = convergence: rejected steps, failed solves, retries/nonlinear iterations, unavailable work, incomplete runs. A seed group = runs differing only by the final `-s<number>` suffix (3 seeds: `network_initialization`, `parameter_space_exploration`, `replay_sampling` under `resolved.seeds` in `run.json`). Setups are only judged by seed-group statistics.
- Run folder layout: `run.json`, `performance.jsonl`, `history.jsonl`, `segment.json`, `inputs/submitted.toml`, `selection/`, `checkpoints/`, `store/`.
- Useful records found during planning (confirm before relying on them):
  - `history.jsonl` final `run_stop` event: `reason` (e.g. `attempted_solve_limit`), `work` and `actual_work` totals (`attempted_solves`, `returned_solves`, `failed_returned_solves`, `returned_accepted_steps`, `returned_rejected_steps`, `returned_nonlinear_iterations`, `returned_nonlinear_work_unavailable`, `unavailable_solver_work`, `work_completeness`, `unreadable_history_tails`), `excluded_training_attempts`. Prefer this over scanning the whole history; fall back gracefully (flag as incomplete) if missing.
  - `history.jsonl` `solve_returned` events: per-solve `status` and `work`.
  - `performance.jsonl` `selection_result` events: `metrics` (`E_volume`, `E_volume_abs`, `E_cells`, `E_cells_abs`), `accepted_steps`, `rejected_steps`, `nonlinear_iterations`, `status`, `completed_boundary`, `best_so_far`, `promoted`. About 101 checks per 10k-solve run.
- Test sweeps: `runs/task-40_scaled_inputs_sweep` and `runs/task-40_pretrained_actor_sweep`. Each has families `relu_cell`, `relu_volume`, `tanh_cell`, `tanh_volume`, 324 seed groups / 972 runs, plus existing `training_run_ranking_seeds.txt` and `training_run_ranking_raw.txt` produced by `rank_training_runs.py` (use as reference).
- Existing related code: `scripts/rank_training_runs.py` (+ `tests/test_rank_training_runs.py`), `scripts/plot_training_history.py`, `scripts/task_40_summary_plots.py`, `scripts/nonlinear-print.mplstyle`. Reuse rather than duplicate (e.g. import `best_error`/grouping logic).
- Run data under `runs/` must never be modified.

## Implementation plan (suggested; verify against current code before starting)
1. Read the plan document, `rank_training_runs.py`, its tests, and one run folder from each test sweep. Confirm the field names above and which settings differ between seed groups (diff `inputs/submitted.toml` / `run.json` across groups; ignore seeds, paths, hashes, timestamps).
2. Write failing tests first using small synthetic run folders in a temp directory (a few groups, one with a missing seed, one with no successful results, one with rejected steps, one with a missing `run_stop`).
3. Implement `scripts/summarize_runs.py <sweep_dir> [--out DIR] [--limits FILE]`:
   - discover runs (dirs containing `run.json`), group by seed suffix, keep parent dirs in group names like the ranking script;
   - per run: best `E_volume`, check index/solve count where it occurred, final `E_volume`, trend over the last part of training (improving / flat / worse, with the rule documented), health totals, stop reason, completeness;
   - per group: mean, std, min, max of best `E_volume`; worst-seed health; flags `incomplete`, `unreliable` (any seed over a health limit), `seed_mismatch` (members differ in non-seed settings);
   - detect varied settings automatically and report them per group as a compact key → value map;
   - stream files line by line (history files are large); finishing both test sweeps should take minutes, not hours (consider parallel workers).
4. Health limits: compute the distribution of each health measure across both test sweeps, propose starting limits, store them in a small editable file (e.g. `agent_development/health_limits.json`) with a note on how they were chosen, and load it via `--limits`.
5. Outputs in `--out` (default: `<sweep_dir>/agent_summary/`, never overwriting run data): `summary.json` (full), `summary.md` (ranked table, flags, varied settings, short notes on health limits; sized so an agent can read it whole, e.g. top N groups plus per-family best and all flagged groups), and a few plots (score vs. each varied setting, training curves for top groups) using the repo style file.
6. Check rankings against the existing `training_run_ranking_seeds.txt` for both sweeps; add this as a test or a documented check script.
7. Write `docs/summarize-runs.md`: usage, field definitions, trend rule, health-limit file, and known limits.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Running `scripts/summarize_runs.py <sweep_dir>` on both `runs/task-40_scaled_inputs_sweep` and `runs/task-40_pretrained_actor_sweep` writes `summary.json`, `summary.md` and plots to an output folder outside the run folders, without modifying any run data
- [x] #2 Runs are grouped into seed groups by the final `-s<number>` suffix, and groups whose members differ in anything other than seeds are flagged
- [x] #3 For each seed group the summary reports best `E_volume` per seed and its mean, standard deviation, minimum and maximum, using the same definition as `scripts/rank_training_runs.py`
- [x] #4 Group ordering by mean best `E_volume` matches the existing `training_run_ranking_seeds.txt` for both test sweeps (checked by a test or documented check)
- [x] #5 For each run the summary reports when the best `E_volume` occurred, the final `E_volume`, and a trend label (improving, flat, worse) using a documented rule
- [x] #6 For each run the summary reports convergence health: rejected steps, failed solves, nonlinear iterations, unavailable solver work, stop reason and completeness; group values use the worst seed
- [x] #7 Health limits are stored in an editable file, derived from the distribution across both test sweeps with the method written down, and groups over any limit are flagged unreliable
- [x] #8 Groups with missing seeds, no successful results, unreadable files or no stop record are flagged incomplete instead of crashing the script
- [x] #9 The settings that vary between groups are detected automatically and shown per group
- [x] #10 `summary.md` is short enough to be read whole by an agent (ranked top groups, best per family, all flagged groups) and readable by a person
- [x] #11 Unit tests on small synthetic run folders cover grouping, statistics, trend labels, health flags and incomplete cases, and pass with the project test command
- [x] #12 `docs/summarize-runs.md` documents usage, field definitions, the trend rule and health limits
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Summary outputs for both test sweeps reviewed with the user and judged correct and readable
- [x] #2 Full summary of each test sweep completes in a reasonable time (time recorded in implementation notes)
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Research done: run_stop record has actual_work (training+selection) totals; stop reasons attempted_solve_limit/interrupted/error; settings differ in submitted.toml (seeds, run.name, run.output ignored).
2. Refactor rank_training_runs.py slightly so the summary script reuses its score rule (successful_score) and seed_group.
3. Write failing tests first (tests/test_summarize_runs.py) on synthetic run folders: grouping, stats, trend labels, health flags, incomplete cases, varied settings, ordering vs rank script.
4. Implement scripts/summarize_runs.py (parallel workers, streaming, tail-read of history for run_stop).
5. Compute health measure distributions across both sweeps, propose limits in agent_development/health_limits.json (method written down), rerun with limits.
6. Add summary.md/json, plots; add check script/test comparing ordering with training_run_ranking_seeds.txt for both sweeps.
7. Write docs/summarize-runs.md; record timings. Leave task open for user review of summary output.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented scripts/summarize_runs.py, scripts/propose_health_limits.py, agent_development/health_limits.json, docs/summarize-runs.md, tests/test_summarize_runs.py (35 tests incl. slow RealSweeps ranking check). rank_training_runs.py: extracted successful_score() (behaviour unchanged; its 8 tests pass).
Timing: ~11-14 s per 972-run sweep with 32 workers (history.jsonl is never scanned; only its final run_stop line is read). Ranking check: match for both sweeps (324 groups each).
Findings: all rejected steps / failed solves / unavailable work / failed checks are 0 in all 1944 runs; only nonlinear iterations per solve varies (median 209, p99 444, max 538) -> limit 450, flags 15 groups (all tanh, sigma 0.03, scaled-inputs sweep). Pretrained sweep: 0 flagged. Activation, actor.initial_weights and critic.activation always change together; capacity and warmup also change together (reported as linked_settings).
Summaries written to <sweep>/agent_summary/ (outside run folders). AWAITING USER REVIEW of summary outputs; ACs and DoD not checked, task not closed.

Final validation: tests/test_summarize_runs.py 36 tests OK (incl. real-sweep ranking check), test_rank_training_runs.py 8 OK, test_task_40_summary_plots.py OK. Run folders unmodified (only agent_summary/ added). Summary time ~10-14 s per sweep. User reviewed trend rule, 450 it/solve limit, summary.md layout; subplot titles of training_curves_top_groups.png changed to 'Rank N, Average Best E_volume = ...'. Docs note added that scores come from unperturbed checks.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/summarize_runs.py (seed-group scores, trend, health, flags, varied settings, summary.json/md, plots), scripts/propose_health_limits.py, agent_development/health_limits.json (iterations/solve limit 450, others 0), docs/summarize-runs.md and tests/test_summarize_runs.py; refactored rank_training_runs.py to share successful_score(). Verified: 36 new tests plus existing ranking tests pass; ranking matches training_run_ranking_seeds.txt for both TASK-40 sweeps (324 groups each); each sweep summarised in ~10-14 s; outputs reviewed with the user.
<!-- SECTION:FINAL_SUMMARY:END -->
