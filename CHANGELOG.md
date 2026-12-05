# Changelog

## 0.3.0 — 2026-12-05

- Added six repository-local PNG diagrams covering the overall architecture, build and execution workflow, paired OKF experiment, knowledge ablation, Gold Dataset acceptance, and scoring.
- Standardized A as Code-only, B as Code + OKF, and C as Code + Partial OKF. WKB reports paired `B - A` and uses `B - C` for each category ablation.
- Clarified the T1/T2 evidence gate, private evaluator inputs, oracle validation, and separate reporting of GES, KIS, BES, and EES.
- Verified external suite sources, releases, licensing scope, and upstream evaluation protocols. Documented the repository's evaluator and runner implementation status.

## 0.2.0 — 2026-12-03

- Changed GCB from a primarily custom task set to a reuse-first portfolio of public benchmark suites.
- Added SWE-bench Pro V2 as the primary general repository issue-resolution benchmark.
- Added Multi-SWE-bench as multilingual issue-resolution coverage.
- Added Terminal-Bench 4.1.0 as an optional, audited terminal-agent diagnostic.
- Added LiveCodeBench and CrossCodeEval as separate optional diagnostics.
- Added explicit deprecation guidance for SWE-bench Verified as a headline score.
- Added external benchmark manifest and schema.
- Updated the Skill so BAC-native GCB tasks are created only for documented coverage gaps.
- Added upstream provenance fields to task schema.
