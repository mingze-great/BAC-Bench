# BAC-Bench Architecture

## Design principle

Separate benchmark authoring from benchmark execution.

- Skill: orchestrates discovery, task authoring, evidence collection, and review.
- Dataset contract: defines a portable task format.
- Evaluator: executes deterministic tests and computes scores.
- Experiment runner: applies A/B/C conditions with controlled variables.
- Reporter: aggregates results and records threats to validity.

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
