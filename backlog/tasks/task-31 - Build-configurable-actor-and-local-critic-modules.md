---
id: TASK-31
title: Build configurable actor and local critic modules
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
updated_date: '2026-10-11 04:36'
labels:
  - decision-needed
milestone: m-5
dependencies:
  - TASK-27
  - TASK-6
references:
  - implementation_guide.md
ordinal: 31000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.1; 6.3; DECISIONS.md D15.

Small stateless models must preserve separate inference schemas and physical action gradients.

Approved provisional design: independently configurable actor/critic widths, starting example [64, 64], and support for both tanh and ReLU hidden activations. Xavier-uniform hidden weights for tanh; Kaiming-uniform hidden weights for ReLU; zero hidden biases. Linear scalar critic output uses Xavier-uniform gain 1 and zero bias. Actor final head retains the TASK-27 zero weights and bias 0.4 contract. ReLU support explicitly supersedes the earlier smooth-only preference. Final calibrated model selection belongs to TASK-35; these are not silent production defaults.

Remaining construction details: specify exact hidden initialization gains/mode, critic action-column layout, independent initialization generators and versioned model reconstruction metadata.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Shared batched actor and scalar local critic accept explicit schemas, double dtype and the agreed action map; baseline outputs match scripted evaluation.
- [ ] #2 No recurrence, dropout or batch normalization enters initial inference; critic inputs use physical C and exclude automatic post-solve velocity profiles.
- [ ] #3 Model initialization and architecture serialize with independent RNG and version identifiers.
<!-- AC:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @pi
created: 2026-10-11 04:36
---
User approved supporting both tanh and ReLU with activation-specific initialization. Guide Section 6.1 and D15 updated to record the provisional design. No network implementation requested or performed; task remains To Do. Exact construction details are still to be pinned down.
---
<!-- COMMENTS:END -->
