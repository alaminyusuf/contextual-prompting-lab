# Contributing

This repository values traceable reasoning over polished claims.

## Before changing an experiment

- Read the experiment's problem statement, requirements, architecture, and accepted ADRs.
- Identify which artifact your change affects.
- If the change alters scope, constraints, interfaces, or a recorded decision, update the relevant document.
- Do not silently change an accepted decision in code.

## Working with an AI agent

1. Give the agent the relevant source artifacts, not just a broad task description.
2. Ask it to summarize its understanding and identify conflicts or missing information.
3. Keep implementation within the agreed scope.
4. Require tests that map to acceptance criteria.
5. Review the diff yourself, including security-sensitive changes and dependency changes.
6. Record meaningful deviations and lessons in the experiment evaluation.

The repository is agent-agnostic. Do not make the core process depend on a particular vendor, model, editor, or proprietary instruction format.

## Pull requests

A useful pull request explains:
- the problem being addressed;
- the requirements and decisions it relies on;
- what changed and what did not change;
- tests and checks performed;
- known limitations, risks, and follow-up work.

## Evidence and honesty

Distinguish between:
- **Decision** — a choice accepted for this experiment.
- **Hypothesis** — something to test.
- **Observation** — what happened in a specific run.
- **Conclusion** — what the available evidence supports.

Do not present a single successful run as proof that a method is universally effective.
