# BAC-Bench

**Business-Aware Coding Agent Benchmark**  
A reproducible framework and agent skill for measuring general coding-agent ability and the incremental value of Workspace/OKF business knowledge.
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/4da1912b-49b4-4af9-a39c-d617b7b70be4" />


## Core design

BAC-Bench is **reuse-first**:

- Reuse established public benchmarks for general coding-agent ability (GCB).
- Build only the adapters, version pins, provenance records, and unified reporting that are missing.
- Construct Workspace-specific tasks (WKB) from the target repository and OKF, with verified gold answers and independent oracles.
- Never mix incomparable external benchmark scores into one opaque total.

## Two evaluation tracks

### GCB — General Coding Benchmark

The default public suite portfolio is:
- **SWE-bench Pro V2** — primary long-horizon repository issue-resolution benchmark.
- **Multi-SWE-bench** — multilingual issue-resolution supplement.
- **Terminal-Bench 4.1.0** — optional terminal/agent execution diagnostic, subject to a version-specific quality audit.
- **LiveCodeBench** — optional algorithmic/code-generation diagnostic.
- **CrossCodeEval** — optional cross-file context retrieval/completion diagnostic.

See [`docs/external-benchmarks.md`](docs/external-benchmarks.md) and [`benchmark/external/external-benchmarks.json`](benchmark/external/external-benchmarks.json).

### WKB — Workspace & OKF Benchmark

Build tasks against the actual Workspace and its OKF:
- Business
- Flow
- Rules
- Architecture
- History
- Code

Task families include business QA, process/state reasoning, rule inference, architecture/impact analysis, historical knowledge reuse, project-specific conventions, controlled bug fixing, and bounded feature changes.

## Primary research question

Does access to OKF improve the agent's performance over the same code-only Workspace?

- B: Code-only
- C: Code + OKF

The primary estimate is paired `C - B` on identical WKB tasks. GCB is an independent baseline of general agent ability; it is not part of the OKF delta.

## Repository contents

- `skills/bac-bench-builder/`: reusable construction Skill and references.
- `schemas/`: task and workspace contracts.
- `benchmark/external/`: pinned external benchmark registry; upstream data are not vendored by default.
- `benchmark/gcb/`: BAC-native GCB gap tasks, only when a documented gap exists.
- `benchmark/wkb/`: generated Workspace-specific tasks.
- `evaluator/`: local task validator, isolated runner, scorer, reporter.
- `docs/`: methodology, suite reuse, security, and reproducibility.
- `examples/`: safe synthetic examples.

## Quick start

1. Install `skills/bac-bench-builder/` into the coding agent's skill directory.
2. Open the target Workspace.
3. Ask the agent to construct a BAC-Bench MVP.
4. Review `MANUAL_REVIEW.md`; approve all business truth requiring owner confirmation.
5. Run external GCB suites using their upstream pinned harnesses.
6. Validate WKB tasks with the BAC-Bench schemas and isolated test runners.
7. Freeze the release and execute paired Code-only vs Code+OKF experiments.

## MVP

- External GCB: run a small smoke subset first; then use the official full suite or a declared pinned subset. Never report a convenience sample as an official score.
- WKB: 10 read-only tasks + 5 isolated code-change tasks.
- Repeat WKB experiments at least 3 times per task/condition for an initial formal comparison.

## Safety and truth

- Never modify the primary Workspace or production OKF.
- Use disposable worktrees/containers, sanitized data, and least-privilege credentials.
- LLM-generated gold answers are candidates only.
- Only T1/T2 verified facts may enter official WKB ground truth.
- Hide gold answers and hidden test source from the evaluated agent.
- Keep external benchmark licensing and attribution obligations.

## Status

The repository contains methodology, Skill, schemas, and suite registry. The complete execution/evaluation adapters are a staged implementation task and must be validated against synthetic fixtures before production use.
