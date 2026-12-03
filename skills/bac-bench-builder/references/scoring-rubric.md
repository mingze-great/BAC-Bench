# Scoring Rubric

## 1. Separate capability from efficiency

### GES — General Engineering Score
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

### EES — Efficiency statistics
Report latency, tokens, tool calls, retries, cost, and completion rate separately.

Weights are starting defaults, not universal truths. Freeze them before the experiment and publish sensitivity analysis if weights change.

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

Use paired task-level C-B differences. Report mean difference, standard deviation, confidence interval (bootstrap recommended), and task-level win/tie/loss counts. Keep task and run identifiers to support reproduction.

Never report relative percentage gain when the baseline is zero without explaining that the ratio is undefined.
