---
id: TASK-107
title: 'Add precursor configs for extracted w0 actors at generations 1, 23 and 45'
status: Done
assignee:
  - '@pi'
created_date: '2026-11-14 09:03'
updated_date: '2026-11-14 09:09'
labels: []
dependencies: []
ordinal: 105000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Evaluate three saved actors from cma-Re550-L0-11bins-sensitivity-sigma0-0p3 independently from the original campaign starting restart. User confirmed one TOML/solver-input pair per actor and consecutive collection windows.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Three config pairs use the exact extracted actors with saved contracts and complete-file hashes.
- [x] #2 Each schedule has 100000 settling steps followed by consecutive 250000 and 500000 step windows.
- [x] #3 Physical inputs and solver settings match the training campaign; configs pass preparation checks without launching a solver.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Use the saved campaign settings and extracted provenance to create three snapshot-based precursor config pairs. Preserve physical inputs, direct forcing, DT and supported diagnostics; omit WRITE_IMAGE because precursor preparation rejects it. 2. Validate actors, physical settings, schedules and full CPU-only preparation on debug-gpu using temporary run roots; launch no solver. 3. Record verification and config paths.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Created configs/precursor_Re550_level0_sens03_w0_gen{1,23,45}, each containing precursor.toml and charles_ig.in. Snapshot hashes taken from extraction provenance. Saved campaign mesh/mapping/reference, original STEP-5000000 flow restart, MPI command, DT, direct forcing, boundary conditions and supported outputs retained. WRITE_IMAGE omitted because current precursor preparation rejects it; physics unchanged. Full CPU-only preparation on default_group/debug-gpu job 6247582 passed for all three with the TXE1 environment, temporary output roots, exact actor byte checks, saved physical-line comparisons and endpoint STEP 5850000 assertions. Evidence: artifacts/task107/check_configs.py and checks-6247582.log. Earlier checker attempts needed comment filtering and the TXE1 environment; no config changes were needed. No production run roots, solver launches or native changes.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added three extracted-w0 actor precursor config pairs with 100k settling and consecutive 250k/500k windows, pinned snapshot hashes and original training-case inputs. Full temporary preparation checks passed for all three on debug-gpu job 6247582; no solver launched.
<!-- SECTION:FINAL_SUMMARY:END -->
