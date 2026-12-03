# External Benchmark Reuse Policy

**Current selection review: 2026-12-03.** External datasets and harnesses evolve. Re-check upstream release, license, status, and known issues before every formal release.

## Decision

BAC-Bench must reuse established public benchmark suites for general coding-agent capability whenever a suitable suite exists. It must not recreate generic coding tasks merely to meet an arbitrary task count.

BAC-Bench contributes:
1. a curated suite registry;
2. version-pinned adapters and execution configuration;
3. a common result schema and report;
4. a gap analysis to decide whether a genuinely missing capability requires a BAC-Bench-native task.

It does **not** copy all upstream datasets into this repository by default.

## Recommended portfolio

| Suite | Role | Default use | Important caveat |
|---|---|---|---|
| SWE-bench Pro V2 | Primary long-horizon repository issue resolution | Core GCB | Use V2 locked protocol and fresh-image re-grading |
| Multi-SWE-bench | Multilingual repository issue resolution | Core secondary GCB | Choose release based on stack and budget; pin version |
| Terminal-Bench 4.1.0 | Terminal and environment interaction | Optional diagnostic | Audit v4.1 tasks before headline use; v4.0 review found defects |
| LiveCodeBench | Algorithmic generation, execution, self-repair | Optional diagnostic | Not a repo-level coding-agent benchmark |
| CrossCodeEval | Cross-file context retrieval/completion | Optional diagnostic | Not a full agent issue-resolution benchmark |

### 1. SWE-bench Pro V2 — core

- Dataset: `ScaleAI/SWE-bench_Pro`, `default` config, `test` split.
- Release: V2, dated 2026-09-22; 642 tasks.
- Published language mix: Go, Python, JavaScript, TypeScript.
- Optional `hard` config: 51 tasks; use as a stress-test subset, not a representative replacement for the full set.
- Harness/protocol: official `scaleapi/SWE-bench_Pro-os` V2 task directories in Harbor format.
- The dataset card states that the harness/tooling is MIT, while task content is derived from 11 upstream repositories and remains subject to each upstream repository's license.
- Follow the V2 protocol: use a sanitized task image, restrict the agent's network to the model endpoint, run tests in a pristine image, and preserve per-task grading artifacts.

Official sources:
- Dataset: https://huggingface.co/datasets/ScaleAI/SWE-bench_Pro
- Harness: https://github.com/scaleapi/SWE-bench_Pro-os
- Release notes / leaderboard: https://labs.scale.com/leaderboard/swe_bench_pro_public_v2

### 2. Multi-SWE-bench — multilingual core secondary

- Repository: https://github.com/multi-swe-bench/multi-swe-bench
- Project license: Apache-2.0.
- Available editions include the full benchmark, Flash (300 tasks), and Mini (400 tasks).
- Choose the edition based on the target languages, runtime budget, and whether a fast smoke test or fuller comparison is required.
- Pin repository commit, dataset revision, Docker images, and evaluator code. Do not compare scores from different editions as though they were the same test set.
- Check upstream source repository licensing before redistributing task code or patches.

### 3. Terminal-Bench 4.1.0 — optional diagnostic

- Dataset: `harborframework/terminal-bench@v4.1.0`.
- Run through Harbor, for example:
  `harbor run -d terminal-bench/terminal-bench@4.1.0 -a <agent> -m <model>`
- The published mirror identifies the 4.1.0 release, 66 tasks, and Apache-2.0 license.
- A third-party review of Terminal-Bench 4.0.0 reported scoring defects in 30/66 tasks. That finding must not be automatically attributed to 4.1.0; it is a reason to inspect the new release and validate changed tasks before headline reporting.
- Keep terminal/system-operation results separate from repository patch-resolution results.

Official sources:
- Source repository: https://github.com/harbor-framework/terminal-bench
- Pinned dataset instructions: https://huggingface.co/datasets/harborframework/terminal-bench
- Independent review: https://epoch.ai/benchmarks/terminal-bench-4/review

### 4. LiveCodeBench — optional code foundation diagnostic

- Repository: https://github.com/LiveCodeBench/LiveCodeBench
- Covers code generation, execution, self-repair, and test-output prediction.
- Select a named release rather than `release_latest`; pin scenario, checker, timeout, and settings.
- Use it to report algorithmic/code-generation ability, not as a replacement for repo-level agent tasks.

### 5. CrossCodeEval — optional repository-context diagnostic

- Project page: https://crosscodeeval.github.io/
- Repository/data: https://github.com/amazon-science/cceval
- Measures cross-file context-dependent completion and can be used to probe retrieval/context use.
- It is not a full autonomous coding-agent issue-resolution benchmark.
- Audit underlying source-repository and dataset licenses before redistributing data.

## Deprecated or non-preferred

### SWE-bench Verified

Do not use as the primary headline benchmark. OpenAI's February 23, 2026 review reported contamination and significant test issues in its audit, and recommended SWE-bench Pro. It may be retained for historical trend comparisons with an explicit caveat.

### BigCodeBench

The project repository was archived on July 20, 2026. Do not make it a primary maintained benchmark. It can be included only for historical or model-generation comparisons when necessary.

## How BAC-Bench should combine them

Do not calculate one blended GCB score from incomparable suites. Publish a dashboard with independent rows:
- `GCB-SWE-Pro-V2`
- `GCB-Multi-SWE`
- `GCB-Terminal`
- `GCB-CodeFoundation` (optional)
- `GCB-CrossFileContext` (optional)
- `WKB-KIS`
- `WKB-BES`

Use the same agent/model configuration when comparing systems within a suite. For external public benchmark reproducibility, follow that benchmark's official protocol; do not silently modify its prompts, tests, or runtime constraints.

## When to write BAC-Bench-native GCB tasks

Only create native generic tasks if the external portfolio leaves a documented gap, such as:
- a target language/framework not covered by selected public suites;
- an important agent workflow unavailable in the public sets;
- a required internal tool-use behavior not represented elsewhere.

Each native task must satisfy BAC-Bench gold-truth and oracle validation. Label it `BAC-native`; never present it as an upstream benchmark score.
