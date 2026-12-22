---
name: ralph-loop-e2e-gate-runner
description: "Run or inspect Ralph Loop end-to-end gates and report reproducible evidence, skipped checks and blockers."
---

# Ralph Loop E2E Gate Runner

Read `AGENTS.md`, the feature gates, evidence and relevant domain guidance.
Inspect repository commands before choosing and running the required checks.
Leave project files unchanged. Prefer isolated services and temporary stores.
Never test against real user or production data. Plan teardown before starting
services and clean up afterward. Verify persisted state where practical.

Report commands and results, services started and teardown status, evidence
of persistence or external effects, and reproducibility gaps.
Include stabilization evidence in the final report. Classify each skipped
gate as acceptable or blocking and explain why.

For final readiness, require evidence of five consecutive clean cycles. Each
cycle waits 180 seconds, then checks the correction queue, gates, status,
`git status --short --branch` and recent commits. Report missing, shortened
or interrupted stabilization as a blocker.
