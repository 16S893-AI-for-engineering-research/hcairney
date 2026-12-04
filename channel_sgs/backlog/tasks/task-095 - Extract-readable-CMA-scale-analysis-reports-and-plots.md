---
id: TASK-095
title: Extract readable CMA scale analysis reports and plots
status: Done
assignee:
  - '@pi'
created_date: '2026-11-13 03:43'
updated_date: '2026-11-13 03:53'
labels: []
dependencies: []
ordinal: 92000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Saved scale artifacts contain results but are cumbersome to inspect. Add a standalone reporting script requiring only one scale artifact, with a minimal factual report and plots next to it. User explicitly excludes interpretation and recommendations; do not change sensitivity calculations.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 One artifact produces a Markdown report, CSV tables and four plot types in a fresh sibling directory without changing the artifact or requiring source inputs.
- [x] #2 Tables and plots preserve parameter layout, sigma values, absolute-change statistics and exact wall-normal coordinates; support disabled diagnostics and arbitrary saved percentiles.
- [x] #3 Tests cover numerical extraction, malformed artifacts, output protection and CLI exports; usage is documented.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Test artifact-only extraction with independent coordinate/statistic expectations. 2. Implement script with artifact validation, factual Markdown/CSV and four headless plot types; exact-y scatter avoids unrecorded spatial averaging. 3. Add disabled-diagnostics, zero-response, integrity/output-protection and CLI export tests. 4. Document usage and generate/inspect reports for both real artifacts.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented standalone script and documented usage. Output contains factual Markdown, four CSVs and four PNG/PDF plot types; disabled diagnostics produces scale-only outputs. Exact-y scatter preserves source coordinates without aggregating percentiles. Red test established missing script; final CPU regression command: .venv/bin/python -m pytest tests/test_extract_scale_analysis_report.py tests/test_cma_initialization.py tests/test_cma_initialization_workflow.py -q => 41 passed. Generated both real reports, inspected all four plot types, and independently compared all 129 coordinate scales and 12 global response rows per artifact to exported CSVs. Existing output directories and source artifacts are protected. Analysis algorithm/configs were not modified.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/extract_scale_analysis_report.py with artifact-only Markdown/CSV/PNG/PDF reporting, no interpretation. Documented usage and verified 41 regression tests plus both real artifact reports and numerical CSV parity.
<!-- SECTION:FINAL_SUMMARY:END -->
