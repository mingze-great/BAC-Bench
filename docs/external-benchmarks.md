# External Benchmark Reuse Policy

**Current selection review (2026-12-05).** External datasets and harnesses evolve. Re-check upstream release, license, status, and known issues before every formal release. The [suite registry](../benchmark/external/external-benchmarks.json) records source coordinates. The BAC-Bench execution adapters are planned in v0.3.0. Use each upstream harness for execution.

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

- Dataset: `ScaleAI/SWE-bench_Pro`, `default` config, `test` split, revision `2d52cb3df914a3fcf80c7f66738b3a88ae37fc50`.
- Release: V2 (`v2.0.0` in the dataset card, 2026-09-22), 642 public tasks.
- Published language mix: Go, Python, JavaScript, TypeScript.
- Optional `hard` config: 51 tasks; use as a stress-test subset, not a representative replacement for the full set.
- Harness/protocol: official `scaleapi/SWE-bench_Pro-os` V2 task directories in Harbor format.
- The dataset card states that the harness/tooling is MIT, while task content is derived from 11 upstream repositories and remains subject to each upstream repository's license.
- Follow the locked V2 protocol. Use the sanitized Linux/amd64 task image, restrict agent network access to the model endpoint, and apply the upstream 50-minute task budget. Re-grade the captured patch in a pristine image with the unchanged verifier and report that score alongside original trial results.

Official sources:
- [Pinned dataset card](https://huggingface.co/datasets/ScaleAI/SWE-bench_Pro/blob/2d52cb3df914a3fcf80c7f66738b3a88ae37fc50/README.md)
- [Pinned V2 harness and locked protocol](https://github.com/scaleapi/SWE-bench_Pro-os/blob/66f92766bba642462d4bbe5479e83f91f9211862/v2/README.md)
- [V2 leaderboard](https://labs.scale.com/leaderboard/swe_bench_pro_public_v2)

### 2. Multi-SWE-bench — multilingual core secondary

- Official editions include the [full benchmark](https://huggingface.co/datasets/ByteDance-Seed/Multi-SWE-bench), [Flash](https://huggingface.co/datasets/ByteDance-Seed/Multi-SWE-bench-flash) (300 tasks), and [Mini](https://huggingface.co/datasets/ByteDance-Seed/Multi-SWE-bench_mini) (400 tasks).
- The full dataset card describes 1,632 tasks across seven languages. The NeurIPS paper reports 2,132 across eight by including 500 Python tasks from SWE-bench Verified. Record the exact dataset revision, task list and language inventory used in a run. [Dataset card](https://huggingface.co/datasets/ByteDance-Seed/Multi-SWE-bench) · [NeurIPS paper](https://openreview.net/attachment?id=MhBZzkz4h9&name=pdf)
- The harness is Apache-2.0. The data cards describe CC0 for ByteDance-owned rights and require compliance with each source repository's license. [Official harness](https://github.com/multi-swe-bench/multi-swe-bench)
- Choose the edition based on the target languages, runtime budget, and whether a fast smoke test or fuller comparison is required.
- Run the official Docker-backed evaluator with `python -m multi_swe_bench.harness.run_evaluation --config <config.json>`. Supply agent patches and the selected task list. Pin the harness commit, dataset revision and image digests, then report resolved rate with the evaluator artifacts. Compare runs on the same edition and task list.
- Check upstream source repository licensing before redistributing task code or patches.

### 3. Terminal-Bench 4.1.0 — optional diagnostic

- Release: upstream tag `v4.1.0`. The Hugging Face mirror is `harborframework/terminal-bench@v4.1.0`.
- Run through Harbor, for example:
  `harbor run -d terminal-bench/terminal-bench@4.1.0 -a <agent> -m <model>`
- The full suite has 66 tasks and uses Apache-2.0. Use a GPU-capable backend for the full suite, or label the official 63-task CPU-only variant separately. Pin the Harbor version, resource settings, attempt count, and verifier revision. Preserve trial-level rewards and logs.
- A third-party review of Terminal-Bench 4.0.0 reported scoring defects in 30/66 tasks. That finding must not be automatically attributed to 4.1.0; it is a reason to inspect the new release and validate changed tasks before headline reporting.
- Keep terminal/system-operation results separate from repository patch-resolution results.

Sources:
- [Official v4.1.0 release](https://github.com/harbor-framework/terminal-bench/releases/tag/v4.1.0)
- [Official Harbor run instructions](https://www.tbench.ai/run)
- [Dataset mirror and pinned instructions](https://huggingface.co/datasets/harborframework/terminal-bench)
- [Epoch AI's original review of v4.0.0](https://epoch.ai/benchmarks/terminal-bench-4/review)

### 4. LiveCodeBench — optional code foundation diagnostic

- Covers code generation, execution, self-repair, and test-output prediction.
- For the code-generation diagnostic, select upstream `release_v6` (1,055 problems from May 2023 through April 2025). Pin the harness commit, dataset revision, scenario, checker, timeout, sampling settings, and whether the Lite or full test corpus was used.
- Run the official harness with `python -m lcb_runner.runner.main --model <model> --scenario codegeneration --evaluate --release_version release_v6`. Report the applicable pass@k result and task window as code-foundation metrics. [Runner and releases](https://github.com/LiveCodeBench/LiveCodeBench#running-livecodebench)
- The harness is MIT. The Lite data card uses the generic `cc` label without identifying a specific Creative Commons variant. Check the pinned data card and original problem sources before redistribution. [Harness license](https://github.com/LiveCodeBench/LiveCodeBench/blob/main/LICENSE) · [Lite data card](https://huggingface.co/datasets/livecodebench/code_generation_lite)

### 5. CrossCodeEval — optional repository-context diagnostic

- The NeurIPS 2023 benchmark covers cross-file completion in Python, Java, TypeScript, and C#. Use the official code and bundled data at a Git commit because upstream publishes no version tag. The reviewed code and data snapshot is `40c68d2b7ca2a8eae95d901ac80e6a540a84a53d`. Record the data archive hash for formal runs. [Upstream code and data](https://github.com/amazon-science/cceval/tree/40c68d2b7ca2a8eae95d901ac80e6a540a84a53d)
- Use upstream generation and metric scripts. Pin the language, retriever, prompt settings, and context mode. Report code exact match and edit similarity, plus identifier exact match and F1. Label retrieval with reference as an upper-bound diagnostic. [Official evaluation protocol](https://github.com/amazon-science/cceval#evaluation-on-crosscodeeval) · [Project page](https://crosscodeeval.github.io/)
- The project is Apache-2.0. Audit any underlying source terms before redistributing code or data. [Project license](https://github.com/amazon-science/cceval/blob/40c68d2b7ca2a8eae95d901ac80e6a540a84a53d/LICENSE) · [Third-party notices](https://github.com/amazon-science/cceval/blob/40c68d2b7ca2a8eae95d901ac80e6a540a84a53d/THIRD_PARTY_LICENSES)

## Deprecated or non-preferred

### SWE-bench Verified

Use for historical trend comparisons with an explicit caveat. OpenAI's February 23, 2026 review reported contamination and significant test issues in its audit and recommended SWE-bench Pro. [OpenAI review](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)

### BigCodeBench

The project repository was archived on July 20, 2026. Include it only for historical or model-generation comparisons when necessary. [Archived project](https://github.com/bigcode-project/bigcodebench)

## Reporting

Publish independent GES rows for GCB suites and keep them separate from WKB metrics:
- `GCB-SWE-Pro-V2`
- `GCB-Multi-SWE`
- `GCB-Terminal`
- `GCB-CodeFoundation` (optional)
- `GCB-CrossFileContext` (optional)
- `WKB-KIS`
- `WKB-BES`
- `WKB-EES` (execution efficiency and cost in original units)

Use the same agent/model configuration when comparing systems within a suite. For external public benchmark reproducibility, follow that benchmark's official protocol; do not silently modify its prompts, tests, or runtime constraints.

## When to write BAC-Bench-native GCB tasks

Only create native generic tasks if the external portfolio leaves a documented gap, such as:
- a target language/framework not covered by selected public suites;
- an important agent workflow unavailable in the public sets;
- a required internal tool-use behavior not represented elsewhere.

Each native task must satisfy BAC-Bench gold-truth and oracle validation. Label it `BAC-native`; never present it as an upstream benchmark score.
