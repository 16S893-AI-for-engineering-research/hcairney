---
id: TASK-117
title: Include cs2 and musgs profiles in CMA analysis outputs
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-16 01:02'
updated_date: '2026-11-16 01:02'
labels: []
dependencies: []
ordinal: 115000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CMA analysis currently renders only velocity probe profiles. The user wants available cs2 and musgs profiles organized in sibling segment output directories, using the existing scalar plotting support.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 CMA analysis creates cs2 and musgs sibling directories with raw per-worker and per-step plots only when corresponding data exists.
- [ ] #2 Persistent and fresh-process probe layouts preserve distinct outputs; each quantity has comparable axes; absent optional probes remain harmless and malformed probes fail.
- [ ] #3 Analysis includes scalar frame directories in movie generation, and regression tests and usage documentation cover the new outputs.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Extend CMA probe discovery to the two optional scalar quantities while retaining worker/evaluation naming. 2. Reuse raw scalar reading and figures, with independent shared axes per quantity and no reference dependency for scalar-only data. 3. Include scalar output folders in analysis movies; test discovery, rendering, missing/malformed inputs and wrapper routing.
<!-- SECTION:PLAN:END -->
