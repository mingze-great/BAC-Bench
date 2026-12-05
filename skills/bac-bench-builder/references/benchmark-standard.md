# BAC-Bench Standard

## 1. Purpose

BAC-Bench evaluates general coding-agent engineering competence and the incremental contribution of structured business knowledge (OKF) to repository-grounded work.

It must distinguish:
- retrieval: locating relevant knowledge;
- understanding: interpreting it correctly;
- application: using it in reasoning or implementation;
- engineering outcome: producing a correct, safe, maintainable result.

## 2. Tracks

### GCB — General Coding Benchmark

Recommended task families:
- code comprehension and localization;
- bug diagnosis and repair;
- bounded feature implementation;
- refactoring with behavior preservation;
- test design and quality assurance;
- build, debug, and tool execution.

Reuse established [public GCB suites](../../../docs/external-benchmarks.md) first. Consider a BAC-native GCB task only for a documented coverage gap. Record task provenance and report each suite's native metrics independently.

### WKB — Workspace & OKF Benchmark

Required knowledge categories:
- Business: domain terms, entities, relationships, business semantics;
- Flow: workflows, lifecycle, state transitions, exception paths;
- Rules: constraints, permissions, calculations, priorities, edge cases;
- Architecture: modules, boundaries, dependencies, contracts;
- History: prior bugs, decisions, changes, incidents, lessons;
- Code: repository conventions, reusable patterns, implementation guidance.

Recommended task families:
- business semantic QA;
- workflow/state reasoning;
- business rule reasoning;
- architecture and impact analysis;
- historical experience retrieval/application;
- project-specific code knowledge;
- controlled bug repair;
- bounded feature extension.

## 3. Coverage and difficulty

Use L1–L4:
- L1: single concept/file, direct evidence;
- L2: multiple files or a short dependency chain;
- L3: cross-module reasoning, multiple evidence sources;
- L4: ambiguous-looking but resolvable constraints, multi-step reasoning, competing constraints.

For a GCB MVP, start with a pinned upstream smoke subset and document the covered task families. For a WKB MVP, include 10 read-only and 5 code-change tasks. For the formal WKB set, target 50–70 tasks and cross knowledge categories with task types.

Do not force a category quota if the Workspace has no authoritative evidence for that category. Report the gap.

## 4. Benchmark score dimensions

Report separately:
- GES: General Engineering Score;
- KIS: Knowledge Intelligence Score;
- BES: Business Engineering Score;
- EES: Execution Efficiency Statistics.

Report GES by GCB suite, KIS and BES for WKB, and EES in the original units. Keep the four dimensions separate.

## 5. Knowledge contribution

Compare the same WKB tasks across A (Code-only) and B (Code + OKF). Use C (Code + Partial OKF) for six one-category removals. See the [experiment protocol](experiment-protocol.md).

- Primary paired difference: `OKF_delta = score_B - score_A`.
- Relative gain: `OKF_gain_pct = 100 * (score_B - score_A) / score_A`, only when `score_A` is non-zero and the denominator is meaningful.
- Category contribution: `score_B - score_C` for each C variant.

If a model-only, no-Workspace diagnostic is useful, label it separately from A/B/C and exclude it from WKB paired estimates.

## 6. Validity requirements

A benchmark release must document:
- construct validity: tasks represent intended capabilities;
- content validity: categories and workflows are covered appropriately;
- criterion validity: outcomes map to verified expected behavior;
- internal validity: A, B, and each C variant differ only in permitted OKF knowledge;
- external validity: limits on generalization to other repositories;
- reliability: repeated runs and stable scoring;
- leakage resistance: hidden tests and gold artifacts protected.
