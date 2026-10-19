---
id: TASK-86
title: Build a pi review skill that summarises RL sweeps and proposes next runs
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-19 19:47'
updated_date: '2026-10-19 23:15'
labels: []
dependencies:
  - TASK-85
references:
  - runs/task-40_scaled_inputs_sweep
  - runs/task-40_pretrained_actor_sweep
documentation:
  - agent_development/implementation-plan.md
priority: high
type: feature
ordinal: 85000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Why
The user wants a specialised agent that reviews a finished RL sweep and proposes reasoned next runs, as the first building block of a later propose → run → summarise loop (see `agent_development/implementation-plan.md`, phase 2 and section 6). This task builds that agent as a pi skill on top of the summary script, and tests it on past sweeps before any loop is built. For now the agent only reviews and proposes; the user launches all runs.

## Context a fresh agent needs
- Read first: `agent_development/implementation-plan.md`, the summary script docs (`docs/summarize-runs.md`) and pi skill docs (`docs/skills.md` in the pi install; find it with `npm root -g` → `@earendil-works/pi-coding-agent/docs/skills.md`; also `docs/cli.md`).
- Decisions:
  - Skill location: `.pi/skills/rl-run-review/SKILL.md` (project skill; may include `references/` such as the proposal form and an example report).
  - Model: Claude Opus 5.5 (`MIT-parley/bedrock/claude-opus-5-5`), high thinking. Record model + thinking level in every report.
  - Tools: read-only use, `--tools read,bash`; the skill must instruct the agent not to edit or write files except the report output location, and never to launch jobs (no LLSUB / `sbatch` / `submit_training.sh`).
  - Judge setups only by seed-group statistics (3 seeds). Differences smaller than the seed spread are reported as "unclear". Setups flagged `unreliable` (health over limits) or `incomplete` cannot be called the best without saying so.
  - Proposals may change existing configurable settings only: number values and existing options. No code changes. `kind` is always `"settings"`. Each proposal is one seed group (`runs` is 3 per setup).
- Report layout (fixed):
  1. What was tested (settings varied, sweep size)
  2. Key results with spread across seeds
  3. Health concerns and anything odd
  4. Verdict: what is clearly better, what is unclear
  5. 1–3 proposed next setups
  6. A final fenced `json` block: a list of proposals in the fixed form
- Proposal form (draft, from the plan):
  `id`, `kind`, `based_on` (seed group dir), `question`, `changes` (setting path → new value), `expected_result`, `would_change_my_mind`, `evidence` (numbers from the summary), `cost` (`runs`, attempted solve limit taken from the base run, not a guessed value), `priority`.
- Test sweeps: `runs/task-40_scaled_inputs_sweep`, `runs/task-40_pretrained_actor_sweep`.

## Implementation plan (suggested; verify against current state before starting)
1. Read the documents above and run the summary script on both test sweeps; note what the agent will see.
2. Write `references/proposal-form.md` (fields, meanings, rules) and a JSON schema or small checker (e.g. `agent_development/check_review.py`) that verifies a report has all layout sections and a valid final proposal block, and that every `changes` key exists in the base group's `inputs/submitted.toml`. Test the checker with good and bad examples.
3. Write `SKILL.md`: description that routes correctly; steps (run summary if missing → read `summary.md` and plots → optionally inspect specific runs for detail → write report); the rules above; the report layout; where to save output (e.g. `agent_development/reviews/<sweep-name>/review.md`, so run folders stay untouched).
4. Add a small wrapper `agent_development/review_sweep.sh <sweep_dir>` that runs the non-interactive command:
   `pi -p --no-session --model MIT-parley/bedrock/claude-opus-5-5 --thinking high --tools read,bash --skill .pi/skills/rl-run-review "Review <sweep_dir>"`
   and saves the output plus the model name and date.
5. Run it on both test sweeps, run the checker, and give the reports to the user for comparison with their own conclusions. Refine the skill text based on feedback; keep the final reports and a short notes file on what changed.
6. Document usage in `agent_development/README.md`.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A project skill exists at `.pi/skills/rl-run-review/SKILL.md`, loads without warnings in pi, and is usable as `/skill:rl-run-review <sweep_dir>`
- [x] #2 A wrapper command runs the review non-interactively with Claude Opus 5.5 at high thinking and read/bash tools only, and saves the report outside the run folders with the model, thinking level and date recorded
- [x] #3 The skill uses the TASK-85 summary output as its source of numbers and does not compute statistics from raw logs itself
- [x] #4 Each report follows the fixed layout: what was tested, key results with seed spread, health concerns, verdict, 1–3 proposals, and a final JSON proposal block
- [x] #5 Reports compare setups only by seed-group statistics, call differences smaller than the seed spread unclear, and never present an unreliable or incomplete group as best without saying so
- [x] #6 Every proposal uses the fixed form with kind "settings", changes only settings that exist in the base group submitted.toml, uses one seed group (3 runs) per setup, and takes its solve limit from the base run
- [x] #7 A checker script verifies report layout and the proposal block, with tests covering valid and invalid examples
- [x] #8 The skill instructs the agent never to edit run data, write outside the review output folder, or launch jobs
- [x] #9 Reviews of `runs/task-40_scaled_inputs_sweep` and `runs/task-40_pretrained_actor_sweep` are produced, pass the checker, and are saved for comparison
- [x] #10 `agent_development/README.md` documents how to run a review and where outputs go
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 The user has compared both test reviews with their own conclusions and agreed they are sound, or the remaining differences are recorded
- [x] #2 Changes made to the skill after feedback are recorded in implementation notes
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Read docs, run summary on both sweeps (summaries already exist in runs/<sweep>/agent_summary).
2. Write references/proposal-form.md + agent_development/check_review.py (layout, JSON block, changes keys vs base submitted.toml, solve limit, kind, runs=3) with tests in tests/test_check_review.py.
3. Write .pi/skills/rl-run-review/SKILL.md (report is the final answer text; wrapper saves it; agent writes no files except optional summary output).
4. Write agent_development/review_sweep.sh (pi -p, Opus 5.5, high thinking, read,bash) saving review.md + metadata.
5. Run on both sweeps, run checker, hand reports to user; refine after feedback.
6. Document in agent_development/README.md.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented: .pi/skills/rl-run-review (SKILL.md, references/proposal-form.md), agent_development/check_review.py + tests/test_check_review.py (24 tests pass), agent_development/review_sweep.sh, agent_development/README.md. First reviews of both TASK-40 sweeps saved in agent_development/reviews/ and pass the checker. Waiting for user comparison with own conclusions (DoD #1); no AC checked yet.

Moved summarize_runs.py, propose_health_limits.py (from scripts/), check_review.py and review_sweep.sh into agent_development/scripts/. health_limits.json stays in agent_development/. Updated paths in docs, README, SKILL.md, plan and both test files; all 36 tests pass. Note: TASK-85 text still mentions the old scripts/ paths.

No skill changes were needed after feedback: user inspected both reviews and found them sound. Re-ran wrapper from agent_development/scripts/ after the move on the pretrained sweep: saved, checker OK (kept as review-rerun-after-move.md; the inspected review stays as review.md).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added the rl-run-review pi skill (.pi/skills/rl-run-review with proposal-form reference), a wrapper (agent_development/scripts/review_sweep.sh: Opus 5.5, high thinking, read+bash, saves report with model/thinking/date), and a format checker (agent_development/scripts/check_review.py, 24 tests). Summary and health-limit scripts from TASK-85 moved into agent_development/scripts/ with docs and tests updated (36 tests pass). Reviews of both TASK-40 sweeps pass the checker and were inspected and accepted by the user. README documents usage and outputs.
<!-- SECTION:FINAL_SUMMARY:END -->
