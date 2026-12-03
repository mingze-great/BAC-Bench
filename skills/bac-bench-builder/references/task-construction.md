# Task Construction Guide

## 1. Task sources

Use only authorized, traceable artifacts:
- source code and tests;
- product/domain docs;
- API and database schemas;
- architecture diagrams and ADRs;
- issue/PR/commit history;
- OKF knowledge items;
- approved synthetic fixtures derived from verified rules.

Never fabricate business scenarios and present them as facts about the target Workspace.

## 2. Read-only task patterns

Examples of patterns (not ready-made answers):
- identify a domain entity's lifecycle and evidence;
- explain a state transition and its guard conditions;
- determine whether an operation is permitted under supplied conditions;
- map a feature's module dependencies and API/data contracts;
- find a historical defect and explain whether its fix remains applicable;
- identify the repository's prescribed error handling or logging pattern.

Each question should specify enough scope to be answerable and avoid hidden assumptions.

## 3. Code-change task patterns

- controlled bug injection into a disposable branch;
- bounded behavior extension based on an approved rule;
- regression repair where a test demonstrates the expected behavior;
- refactoring with behavior-preservation assertions.

Prefer tasks with a deterministic oracle. Do not use an open-ended feature request as a scored task unless acceptance criteria can be independently defined.

## 4. Task independence and leakage

- Avoid near-duplicate questions that test the same fact.
- Avoid using the exact wording of gold answers in task prompts.
- Separate public task metadata from private gold/evaluator data.
- Do not expose hidden test names if they reveal expected behavior.
- Record cross-task dependencies; ideally each task is independently runnable.

## 5. Difficulty calibration

Difficulty must be based on actual evidence and dependency complexity, not subjective labels alone. Record:
- number of relevant files;
- number of evidence sources;
- number of modules;
- number of constraints;
- expected change surface;
- test complexity.

Pilot tasks with more than one agent/model or human reviewer when feasible.
