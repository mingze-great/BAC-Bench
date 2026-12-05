# Scoring Rubric

![GES, KIS, BES, and EES reported separately, with paired OKF effects shown for knowledge, engineering delivery, and execution cost](../../../docs/assets/scoring-framework.png)

## 1. Separate capability from efficiency

Report GES, KIS, BES, and EES independently. Compare the paired OKF effect on WKB KIS, BES, and each applicable EES metric. Keep GCB suite results as an independent baseline.

### GES — General Engineering Score
Report each GCB suite using its native score and protocol. The following dimensions can guide coverage analysis and BAC-native task design.

Suggested dimensions:
- task completion/correctness;
- tests and regression;
- code quality and maintainability;
- engineering execution and reproducibility.

### KIS — Knowledge Intelligence Score
Suggested weights:
- retrieval precision/recall and ranking: 20%;
- business semantic understanding: 20%;
- flow and rule reasoning: 25%;
- architecture understanding: 15%;
- historical knowledge application: 10%;
- evidence grounding: 10%.

### BES — Business Engineering Score
Suggested weights:
- implementation correctness: 30%;
- business rule conformance: 25%;
- cross-module completeness: 15%;
- tests and regression: 20%;
- architecture and code conventions: 10%.

### EES — Execution Efficiency Statistics
Report elapsed time, tokens, tool calls, retries, and cost in their original units. Include completion rates alongside these statistics so that incomplete runs can be interpreted.

The suggested weights apply within KIS or BES. Freeze them before the experiment and publish sensitivity analysis if they change.

## 2. Task-level scoring

For code tasks, prefer hard gates:
- critical hidden business tests;
- regression tests;
- build/type/static checks;
- safety and scope checks.

A critical business test failure should prevent a task from receiving a high correctness score even if many noncritical tests pass.

For read-only tasks, score atomic facts, evidence quality, completeness, and contradiction/unsupported claims.

## 3. Aggregation

Report:
- per-task score;
- per-category score;
- macro-average across categories;
- micro-average across tasks;
- pass@1 and pass@k where relevant;
- repeated-run mean and standard deviation.

Do not let categories with more tasks dominate the macro score.

## 4. Statistical comparison

Use paired task-level `B - A` differences for the primary OKF estimate and `B - C` for each category ablation. Report mean difference, standard deviation, confidence interval (bootstrap recommended), and task-level win/tie/loss counts. Keep task and run identifiers to support reproduction.

Use relative percentage gain only when the A baseline is non-zero and the ratio is meaningful. Report the absolute paired difference in all cases.
