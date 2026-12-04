---
id: TASK-145
title: Set up the channel_sgs development clones and Pi sandbox
status: To Do
assignee: []
created_date: '2026-12-02 05:35'
updated_date: '2026-12-02 06:06'
labels:
  - development-workflow
dependencies: []
documentation:
  - docs/implement_development_workflow.md
type: task
ordinal: 141000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Set up independent development and incremental-build checkouts on TXE1 without changing the production checkout. Pi stays on the login node in Bubblewrap. This workflow explicitly permits direct Slurm submission from the box; it does not contain code run by Slurm on compute nodes.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Record the exact production SHA used to start both standalone clones. The agent clone has its own Python environment and neither clone shares writable build or run paths with production. After bootstrap, make workflow changes and Backlog updates in the agent clone.
- [ ] #2 The documented login-node launcher uses the cluster Pi/Node installation, preserves the agent clone’s absolute path, and lets boxed Pi use Git while leaving the production and build checkouts and the normal host Pi profile unmounted.
- [ ] #3 Boxed Pi can read published results at /results but cannot write there, and can reach the Slurm controller and authenticate through the required Slurm config, identity entries and MUNGE socket without mounting the MUNGE key.
- [ ] #4 The setup records the direct-sbatch permission trade-off and does not launch a solver or change production files.
<!-- AC:END -->
