# Methodology Overview

BAC-Bench is a paired, repository-grounded evaluation framework.

## Primary research question

Does structured OKF access improve a Coding Agent's business understanding and engineering outcome over access to the same code repository alone?

## Primary contrast

For each task `i`, compute `d_i = score_C_i - score_B_i`. Report the distribution of paired differences, not only independent aggregate averages.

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
