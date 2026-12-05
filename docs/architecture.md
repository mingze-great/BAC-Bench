# BAC-Bench Architecture

![Read-only Workspace and OKF discovery, upstream suite selection, Gold Dataset construction, isolated agent runs, independent evaluation, and reporting](assets/architecture.png)

## Design principle

Separate benchmark authoring from benchmark execution.

The figure shows the target architecture. v0.3.0 provides the Builder Skill, dataset contracts, suite registry, and methodology. The BAC-Bench evaluator, experiment runner, and execution adapters are planned.

- Skill: orchestrates discovery, task authoring, evidence collection, and review.
- Dataset contract: defines a portable task format.
- Evaluator: executes deterministic tests and computes scores.
- Experiment runner: applies the [A/B/C conditions](methodology.md#experiment-conditions) with controlled variables.
- Reporter: aggregates results and records threats to validity.

## Build and execution flow

1. Inspect the Workspace and OKF read-only. Use upstream suite metadata to identify GCB coverage before authoring any BAC-native task.
2. Generate WKB candidates from repository evidence. Review business truth, validate oracles and critical mutations, and freeze the Gold Dataset. The [Gold Dataset standard](../skills/bac-bench-builder/references/gold-standard.md) defines these gates.
3. Give the evaluated agent the task prompt, a disposable copy of the pinned Workspace, and the OKF access allowed by its condition. Pass the resulting answer or patch to the independent evaluator. Keep gold answers, reference patches, and hidden tests outside the agent's environment.
4. Run external GCB suites through their [upstream harnesses](external-benchmarks.md). The common reporting layer records each suite's native metrics and reports WKB paired results separately.

## Trust boundaries

1. Target Workspace: read-only during discovery; code changes only in disposable copies.
2. OKF: read-only snapshot; no edits to production knowledge.
3. Evaluated agent: sees task prompt and permitted context, never gold data or hidden test source.
4. Evaluator: holds hidden tests, gold answers, and scoring secrets.
5. Human reviewer: approves T1 facts and resolves source conflicts.

## Suggested evaluator components

- task schema validator;
- environment provisioner;
- task dispatcher;
- hidden test runner;
- diff and policy checker;
- scoring engine;
- report generator.

Keep evaluator interfaces stable and versioned. Do not let task generation code execute arbitrary commands from untrusted task JSON.
