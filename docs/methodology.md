# Methodology Overview

BAC-Bench is a paired, repository-grounded evaluation framework.

## Primary research question

Does structured OKF access improve a Coding Agent's business understanding and engineering outcome over access to the same code repository alone?

## Experiment conditions

| Group | Condition | Visible context |
|---|---|---|
| A | Code-only | The pinned Workspace with OKF access disabled |
| B | Code + OKF | The same Workspace and the full frozen OKF snapshot |
| C | Code + Partial OKF | The same Workspace and a snapshot with one knowledge category removed per variant |

Match the Coding Agent and model/provider versions, system and task prompts, task IDs, Workspace commit, runtime and dependency versions, reasoning settings, token and time budgets, other tool permissions, network policy, and evaluator revision. Vary only the permitted OKF context. Use fresh isolated runs and independent repetitions. Record the configuration and any deviations in the [reproducibility manifest](reproducibility.md).

## Primary contrast

![Matched Code-only and Code plus OKF runs go to an independent evaluator to compute paired OKF gain](assets/okf-comparison.png)

For each WKB task `i` and applicable capability metric, compute `d_i = score_B_i - score_A_i`. For repeated runs, use each condition's mean for the task before taking the difference. Use at least three independent repetitions per task and condition for an initial formal comparison. Report the number of pairs, mean and distribution of the task-level differences, standard deviation, a task-level bootstrap confidence interval, and win/tie/loss counts. Define retry and missing-pair handling before the run and report failures and exclusions.

Score task completion, business accuracy, code correctness, and regression test pass rate with the same independent evaluator across conditions. Report token use, elapsed time, and cost in their own units. A positive `B - A` cost or time difference means higher cost or longer time in B. GCB is an independent baseline and is excluded from the WKB OKF delta.

## Knowledge ablation

![Full OKF compared with six single-category removals on the same WKB tasks](assets/okf-ablation.png)

Compare B with each C variant on the same WKB tasks. Starting with the frozen B snapshot, remove one category per variant: Business, Flow, Rules, Architecture, History, or Code. Rebuild or filter retrieval against that snapshot and clear any caches that could expose removed items. Record the removed item IDs and treatment of multi-category items. The Code ablation removes OKF code knowledge while retaining the same Workspace source code.

For category `k`, report paired `score_B_i - score_C_(i,k)` as its marginal contribution in the presence of the other knowledge categories. Report KIS, BES, and EES deltas independently where applicable. Category deltas can overlap because knowledge sources interact.

## Threats to validity

- imperfect gold answers;
- stale or contradictory OKF;
- test leakage;
- model stochasticity;
- task selection bias;
- unequal tool access or token budgets;
- repository changes between runs;
- hidden-test overfitting;
- LLM judge bias;
- small sample size.

Document mitigations and remaining limitations in every report.
