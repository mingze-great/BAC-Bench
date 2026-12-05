# Gold Answer, Evidence, and Oracle Standard

![Gold Dataset workflow showing the T1/T2 admission gate, T3 candidate quarantine, oracle and mutation checks, and independent scoring](../../../docs/assets/gold-dataset.png)

## 1. Gold answer format

Represent expected answers as atomic facts:
- `fact_id`
- `statement`
- `importance` (`critical`, `major`, `minor`)
- `evidence_refs`
- `verification_status`
- `reviewer_or_authority`

A prose answer may accompany facts, but must not replace them.

## 2. Evidence requirements

Every official fact must have a traceable source:
- repository path and line/range or symbol;
- OKF document ID and section;
- issue/PR/commit identifier;
- test identifier;
- API/schema contract location;
- domain-owner approval reference.

Record source version and content hash. Avoid copying secrets or personal data into the benchmark.

## 3. Truth tiers

- T1: domain-owner-approved rules, workflows, and expected business behavior.
- T2: independently validated tests, contracts, accepted implementation behavior, or approved historical artifacts.
- T3: unverified model inference, undocumented assumptions, or unverified current implementation.

Only T1/T2 facts may enter the official Gold Dataset. Keep T3 material in the candidate set until independent verification establishes T1 or T2.

Current code is not automatically correct. If code, docs, OKF, and tests conflict, mark `needs_review`.

## 4. Oracle types

Preferred order:
1. deterministic executable tests;
2. exact structured answer checks;
3. evidence-grounded atomic fact checks;
4. blinded expert rubric;
5. LLM judge as a secondary signal only.

LLM judges must not be the sole authority for critical business correctness. If used, freeze judge model/prompt/version and calibrate against human-labeled examples.

For a code-change task, verify that the baseline fails the acceptance check for the targeted behavior and that a reference solution passes acceptance and regression tests in the pinned environment. For a read-only task, validate the atomic expected facts against their evidence and check that the evaluator rejects plausible unsupported or contradictory answers.

## 5. Mutation testing

For each code-change task, mutate at least one critical decision or boundary condition. The hidden test suite should fail for the mutated implementation.

Report:
- mutation operators;
- mutants attempted;
- killed mutants;
- survived mutants;
- equivalent mutants excluded with rationale.

A surviving critical mutant means the oracle is insufficient. Resolve it before promoting the task to `official`. Document unresolved cases in the candidate or review set.

## 6. Freeze and isolate

Freeze the task inputs, Workspace commit, OKF snapshot, evidence, Gold Answer, reference solution, hidden test versions, and evaluator configuration together. Give the evaluated agent only the task prompt and the context allowed by its condition. Keep Gold Answers, expected patches, and hidden tests private to the independent evaluator. Transfer the agent's answer or patch to the evaluator for scoring in a separate environment.
