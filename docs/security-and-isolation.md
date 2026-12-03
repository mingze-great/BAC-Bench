# Security and Isolation

- Never run benchmark patches in the primary working tree.
- Use disposable Git worktrees or ephemeral containers/VMs.
- Start with network disabled; allowlist only explicitly required endpoints.
- Do not mount production credentials, cloud credentials, SSH keys, personal tokens, or production database access.
- Use synthetic or sanitized test fixtures.
- Protect hidden tests, gold answers, and evaluator secrets from the evaluated agent.
- Apply CPU, memory, time, process, disk, and token budgets.
- Record every command and file change.
- Reject tasks that require destructive actions or live external side effects.
- Clean up worktrees, containers, temporary branches, and test data after each run.
