# BAC-Bench Manual Review Register

For every item, record reviewer, date, decision, evidence, and rationale.

| Review ID | Task ID | Question / disputed fact | Authoritative evidence | Decision | Reviewer | Date |
|---|---|---|---|---|---|---|
| MR-001 | | | | pending | | |

## Allowed decisions
- approved
- rejected
- revise
- needs_more_evidence

## Mandatory review triggers
- business rule or workflow ambiguity;
- conflict between code, docs, tests, and OKF;
- current implementation assumed to be correct without independent evidence;
- hidden test expected behavior derived only by LLM;
- task has no deterministic or expert-verifiable oracle;
- task requires sensitive data or unsafe external side effects.
