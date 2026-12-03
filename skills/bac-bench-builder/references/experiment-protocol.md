# Experiment Protocol

## Conditions

- A / Base: model without Workspace or OKF; diagnostic only.
- B / Code-only: fixed Workspace commit, no OKF.
- C / Code+OKF: same Workspace commit plus frozen OKF snapshot.

Primary comparison: paired C versus B on the same tasks.

## Controlled variables

Fix model/provider/version, agent version, system prompt, tools (except OKF access), reasoning setting, token/time budget, task prompt, repository commit, dependency environment, network policy, and evaluator version.

Record any unavoidable differences.

## Repetitions

Run at least 3 independent repetitions per task and condition for an initial formal experiment. Increase repetitions when variance is high. Use fresh disposable worktrees/containers and reset state between runs.

## Metrics

- task-level and aggregate correctness;
- GES/KIS/BES;
- OKF retrieval success, understanding, and application;
- hidden test pass rate;
- mutation score;
- latency, token use, cost, retries, tool calls;
- failure category and safety violations.

## Ablation

Where feasible, compare full OKF with controlled removal of one knowledge category at a time. Keep all other inputs fixed. Never modify the production knowledge base; use immutable experimental snapshots.

## Counterfactual knowledge

Optional diagnostic: compare correct, missing, or controlled-conflict knowledge snapshots in an isolated experiment. Clearly label conflict conditions as adversarial diagnostics, not normal benchmark conditions.

## Reproducibility manifest

Record repository commit, dataset release, OKF snapshot/hash, model and agent versions, prompts, tools, environment image, dependency lock, evaluator version, random seeds where applicable, budgets, and run artifacts.
