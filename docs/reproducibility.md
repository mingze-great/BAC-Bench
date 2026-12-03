# Reproducibility Manifest

Every benchmark release and experiment run should record:

- release ID and creation timestamp;
- repository URL and exact commit;
- dependency lockfile hashes and container image digest;
- OKF snapshot ID and per-document hashes;
- task dataset and schema versions;
- gold answer/evidence revision;
- evaluator and hidden test versions;
- model/provider/version;
- agent version, system prompt, tool configuration;
- reasoning settings and budgets;
- network and sandbox policy;
- random seeds where supported;
- run IDs, logs, artifacts, and final scores.

A release is immutable. Corrections create a new release with a changelog and migration notes.
