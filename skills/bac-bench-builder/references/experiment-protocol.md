# Experiment Protocol

## Conditions

- A — Code-only. Fixed Workspace commit with OKF access disabled.
- B — Code + OKF. Same Workspace commit with the full frozen OKF snapshot.
- C — Code + Partial OKF. Same Workspace commit with one category removed from the frozen snapshot per variant.

Use task-level paired `B - A` as the primary contrast. Report GCB as an independent baseline. See the [methodology](../../../docs/methodology.md) for the analysis and reporting procedure.

## Controlled variables

Fix model/provider/version, agent version, system prompt, tools (except OKF access), reasoning setting, token/time budget, task prompt, repository commit, dependency environment, network policy, and evaluator version.

Record any unavoidable differences.

## Repetitions

Run at least 3 independent repetitions per task and condition for an initial formal experiment. Increase repetitions when variance is high. Use fresh disposable worktrees/containers and reset state between runs.

## Metrics

- task-level and aggregate correctness;
- GES by GCB suite and KIS/BES for WKB;
- OKF retrieval success, understanding, and application;
- hidden test pass rate;
- mutation score;
- EES (Execution Efficiency Statistics), including latency, token use, cost, retries, and tool calls;
- failure category and safety violations.

## Ablation

For a category ablation study, compare B with six C variants that remove Business, Flow, Rules, Architecture, History, or Code. Use the same task IDs and report paired `B - C` for each variant. Pin each variant's snapshot and retrieval index, record the removed items, and keep all other inputs fixed. Use immutable experimental snapshots and keep the production knowledge base read-only.

## Counterfactual knowledge

Optional diagnostic: compare correct, missing, or controlled-conflict knowledge snapshots in an isolated experiment. Clearly label conflict conditions as adversarial diagnostics, not normal benchmark conditions.

## Reproducibility manifest

Record repository commit, dataset release, OKF snapshot/hash, model and agent versions, prompts, tools, environment image, dependency lock, evaluator version, random seeds where applicable, budgets, and run artifacts.
