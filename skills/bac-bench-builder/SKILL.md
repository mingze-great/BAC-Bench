---
name: bac-bench-builder
description: Construct a reproducible Coding Agent benchmark for a target software Workspace, including general engineering tasks (GCB), Workspace and OKF knowledge tasks (WKB), verified gold answers, acceptance tests, mutation checks, and fair Code-only versus Code+OKF experiments. Use when asked to build, expand, audit, or prepare a benchmark for a code repository or business knowledge base.
---

# BAC-Bench Builder

## Mission

Build a **valid, reproducible, auditable benchmark**, not merely a large list of generated questions.

The benchmark has two tracks:

- **GCB (General Coding Benchmark):** general software engineering ability.
- **WKB (Workspace & OKF Benchmark):** business-aware understanding and engineering enabled by the target Workspace and its OKF knowledge.

The primary scientific question is whether access to OKF improves outcomes over the same code-only context.

## Non-negotiable rules

1. Never invent business facts, workflows, rules, architecture, or historical incidents.
2. Never treat current implementation as correct business truth without independent validation.
3. LLM-generated gold answers are provisional until verified against authoritative evidence and, where necessary, by a domain owner.
4. Do not allow the evaluated agent to read gold answers, hidden test source, expected patches, or evaluator secrets.
5. Never modify the user's primary working tree, production environment, production database, or live OKF during benchmark construction or execution.
6. Run code-change tasks in disposable worktrees or isolated containers with sanitized data and restricted credentials/network.
7. Keep candidate tasks, human-review-pending tasks, and official tasks in separate states.
8. Every official task must have a stable repository commit, knowledge snapshot, verified T1/T2 evidence, scoring rubric, and acceptance criteria.
9. Report failures and uncertainty. Do not silently discard hard tasks or inflate scores.
10. Keep efficiency metrics separate from capability scores.


## External benchmark first (mandatory)

Before inventing generic coding tasks, read `docs/external-benchmarks.md` and `benchmark/external/external-benchmarks.json`.

Default policy:
1. Reuse SWE-bench Pro V2 as the primary general repository issue-resolution suite.
2. Add Multi-SWE-bench when multilingual coverage or language diversity is needed.
3. Add Terminal-Bench 4.1.0 only as an optional terminal-agent diagnostic after a release-specific quality check.
4. Use LiveCodeBench and CrossCodeEval only as separate diagnostic dimensions, not as substitutes for full repository-agent evaluation.
5. Do not use SWE-bench Verified as a headline score; retain it only for historical comparison with caveats.
6. Do not vendor upstream task corpora by default. Fetch official pinned releases at run time, preserve attribution, and obey upstream/source-project licenses.
7. Record exact dataset release, revision/commit, harness version, evaluator version, container/image digest, model, agent configuration, and run count.
8. Report GCB results suite by suite in their native metrics. Keep GCB separate from the WKB OKF comparisons.

Only create BAC-native GCB tasks if the suite coverage matrix identifies a real gap. Label those tasks `BAC-native`, keep them separate from upstream scores, and apply the same truth/oracle gates as WKB.

The BAC-Bench runner, evaluator, and execution adapters are planned in v0.3.0. For external suites, document the exact upstream commands, versions, and environment. Record execution only when trial artifacts are available.

## Workflow

Execute the phases in order. Do not skip a phase to meet a target task count.

### P0 — Scope, safety, and environment profile

Inspect only the authorized Workspace. Identify:
- languages, frameworks, build/test commands;
- repository structure and major modules;
- existing test suites and CI;
- docs, API contracts, schemas, migrations;
- Git history availability;
- OKF location, format, versioning, and access method;
- sensitive files, secrets, customer data, external integrations;
- permitted and prohibited operations.

Create `workspace-profile.yaml` using the template. Do not print secret values. If the scope or permission boundary is unclear, stop and ask.

### P1 — Workspace and OKF inventory

Build a source inventory and knowledge map across:
- Business
- Flow
- Rules
- Architecture
- History
- Code

For each knowledge item, record source, location, version/hash, authority level, freshness, ambiguity, and links to related code/tests. Identify conflicts, stale content, duplicates, and missing evidence.

Do not infer that all six categories exist. Mark coverage as `present`, `partial`, `missing`, or `conflicted`.

### P2 — Candidate task generation

First complete the external-suite coverage matrix. Reuse official GCB suites as defined above; do not generate generic tasks that duplicate them. Generate BAC-native candidate tasks only for documented coverage gaps. For WKB, generate tasks from real repository artifacts:
- read-only repository questions;
- business concepts and entity relationships;
- workflows and state transitions;
- rule/edge-case reasoning;
- architecture and impact analysis;
- historical issue/decision reuse;
- code convention application;
- controlled bug repair;
- bounded feature extension;
- tests and regression analysis.

For every candidate:
- specify the target skill and knowledge categories;
- classify difficulty L1–L4;
- identify the minimum evidence needed;
- state whether it is read-only or code-changing;
- state whether an executable oracle is possible;
- identify ambiguity and leakage risks.

Do not create tasks whose answer cannot be grounded.

### P3 — Gold answer and evidence construction

Create atomic expected facts, not only free-form prose. Every fact must link to evidence.

Evidence priority:
- T1: domain-owner-approved business rules, workflows, contracts, and expected behavior;
- T2: independently validated tests, contracts, implementation behavior, or accepted historical artifacts;
- T3: LLM inference or undocumented assumptions. Keep these in the candidate set until independent verification establishes T1 or T2.

When T1/T2 sources conflict, mark the task `needs_review`. Do not choose whichever source is easier.

For code-change tasks, define:
- pre-change failing behavior or missing behavior;
- expected observable behavior;
- allowed change scope;
- hidden tests and regression tests;
- forbidden shortcuts/hardcoding;
- rollback and isolation instructions.

### P4 — Oracle and benchmark validation

For read-only tasks:
- validate each required fact against evidence;
- define exact/semantic scoring rules;
- use deterministic checks where possible;
- use blinded human review for subjective elements;
- require evidence citation or source location where appropriate.

For code-change tasks:
1. Run baseline tests before agent execution.
2. Prove the target defect/missing behavior exists in the baseline.
3. Keep hidden test source inaccessible to the evaluated agent.
4. Run hidden business tests, regression tests, build, and static checks after execution.
5. Inspect the diff for unrelated changes, hardcoded test outputs, test deletion/weakening, unsafe operations, and architecture violations.
6. Run mutation tests to check that critical incorrect behaviors are caught.
7. Confirm the task is solvable under the declared environment and budget.

A task that cannot distinguish a correct solution from a plausible wrong solution is not ready for the official set.

### P5 — Freeze and release

Freeze:
- repository URL and commit;
- dependency lockfiles/container image;
- OKF snapshot identifier and content hashes;
- task JSON and schema version;
- gold/evaluator version;
- visible and hidden test versions;
- model/agent/tool configuration for each experiment;
- benchmark release ID.

Never update a frozen release in place. Create a new release and document changes.

### P6 — Run experiments and analyze

Required conditions:
- A — Code-only. Pinned Workspace commit with OKF access disabled.
- B — Code + OKF. Same Workspace commit with the full frozen OKF snapshot.
- C — Code + Partial OKF. Same Workspace commit with one of Business, Flow, Rules, Architecture, History, or Code removed from the frozen snapshot per variant.

Use paired `B - A` as the primary WKB comparison and paired `B - C` for each category ablation. Match model and agent versions, system and task prompts, other tool permissions, reasoning settings, execution budgets, task inputs, Workspace commit, environment, and evaluator revision. See the [experiment protocol](references/experiment-protocol.md).

Run at least 3 repetitions per task and condition for an initial formal comparison. Report per-task paired differences, mean, standard deviation, confidence intervals, pass rates, cost, latency, and failure categories. Do not use only aggregate averages.

### P7 — Report and maintain

Produce:
- benchmark coverage and task inventory;
- task quality gate results;
- gold evidence and manual-review status;
- GCB suite results for GES (General Engineering Score);
- WKB KIS (Knowledge Intelligence Score), BES (Business Engineering Score), and EES (Execution Efficiency Statistics) reported separately;
- paired WKB `B - A` comparisons and `B - C` ablation results where available;
- mutation score and oracle limitations;
- failures, uncertainty, and known threats to validity;
- release manifest and reproduction steps.

## Task quality states

Use exactly these states:
- `candidate`
- `needs_review`
- `validated`
- `official`
- `deprecated`

Only `official` tasks enter headline benchmark scores.

## Suggested MVP

Start with:
- GCB: run the selected official external suite(s); do not create a fixed quota of generic tasks. Add BAC-native GCB tasks only for documented gaps.
- WKB: 10 read-only + 5 code-change tasks.

Expand only after the MVP pipeline is reproducible. A smaller verified set is better than a larger ungrounded set.

## Output layout

Create or update:
- `BAC-Bench/workspace-profile.yaml`
- `BAC-Bench/inventory/`
- `BAC-Bench/candidates/`
- `BAC-Bench/benchmark/external/` (pinned suite registry and run manifests)
- `BAC-Bench/benchmark/gcb/` (BAC-native gap tasks only)
- `BAC-Bench/benchmark/wkb/`
- `BAC-Bench/MANUAL_REVIEW.md`
- `BAC-Bench/reports/construction-report.md`
- `BAC-Bench/release/manifest.yaml`

Use the repository schemas and reference standards. Do not overwrite user data or pre-existing benchmark releases.
