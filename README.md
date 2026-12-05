# BAC-Bench

**Business-Aware Coding Agent Benchmark**  
A reproducible framework and agent skill for measuring general coding-agent ability and the incremental value of Workspace/OKF business knowledge.

<img width="1536" height="1024" alt="BAC-Bench architecture" src="https://github.com/user-attachments/assets/4da1912b-49b4-4af9-a39c-d617b7b70be4" />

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

Task families include business QA, process/state reasoning, rule inference, architecture/impact analysis, historical knowledge reuse, code localization, project-specific conventions, controlled bug fixing, and bounded feature changes.

<details>
<summary>GCB and WKB evaluation overview</summary>

![BAC-Bench overview showing the GCB and WKB tracks, their execution and evaluation layer, and separate scoring dimensions](docs/assets/overview.png)

</details>

## Primary research question

Does access to OKF improve the agent's performance over the same code-only Workspace?

- **A — Code-only.** Fixed Workspace commit with OKF access disabled.
- **B — Code + OKF.** Same Workspace commit with access to the full frozen OKF snapshot.
- **C — Code + Partial OKF.** Same Workspace commit with one of the six knowledge categories removed from the snapshot per variant.

The primary estimate is the task-level paired difference `B - A`. Each ablation measures `B - C` for one knowledge category. Match the agent and model versions, task, Workspace commit, prompts, execution budgets, and other tool permissions across conditions. See the [experiment methodology](docs/methodology.md).

GCB provides the general engineering baseline. Reports present GES (General Engineering Score) by suite, WKB KIS (Knowledge Intelligence Score) and BES (Business Engineering Score), and EES (Execution Efficiency Statistics) separately. See the [scoring rubric](skills/bac-bench-builder/references/scoring-rubric.md).

## Repository contents

- `skills/bac-bench-builder/`: reusable construction Skill and references.
- `schemas/`: task and workspace contracts.
- `benchmark/external/`: pinned external benchmark registry; upstream data are not vendored by default.
- `benchmark/gcb/`: BAC-native GCB gap tasks, only when a documented gap exists.
- `benchmark/wkb/`: generated Workspace-specific tasks.
- `evaluator/` and `scripts/`: placeholders for the planned evaluator, runner, and supporting scripts.
- `docs/`: methodology, suite reuse, security, and reproducibility.
- `examples/`: safe synthetic examples.

## Quick start

1. Install `skills/bac-bench-builder/` into the coding agent's skill directory.
2. Open the target Workspace.
3. Ask the agent to construct a BAC-Bench MVP.
4. Review `MANUAL_REVIEW.md`; approve all business truth requiring owner confirmation.
5. Run external GCB suites using their upstream pinned harnesses.
6. Validate WKB tasks with the BAC-Bench schemas and an independently provisioned isolated test runner.
7. Freeze the release and execute paired A/B experiments. Add the six C variants for a category ablation study.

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

v0.3.0 ships the methodology, Builder Skill, schemas, suite registry, and architecture diagrams. The BAC-Bench evaluator, experiment runner, and execution adapters are planned. Validate any future implementation against synthetic fixtures before production use.
