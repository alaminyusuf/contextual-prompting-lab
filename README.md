# Contextual Prompting Lab

An open engineering notebook for exploring how deliberate context changes the way AI systems help us build software.

This repository documents experiments from problem discovery through research, requirements, system design, implementation handoff, verification, and retrospective. It is not a finished methodology. It is a place to test assumptions, record decisions, and improve the process through working software.

## Working principle

**Don't just tell AI what to build. Give it the context required to understand why, how, and under what constraints it should build it.**

A prompt is only one delivery mechanism. The useful material is the engineering context behind it: the problem, evidence, requirements, constraints, architecture, trade-offs, expected behaviour, edge cases, security considerations, and tests.

## The experiment loop

```text
Idea
  → Research
  → Requirements
  → System design
  → Decisions and trade-offs
  → Implementation context
  → AI-assisted implementation
  → Testing and security review
  → Evaluation
  → Iteration
```

Each stage should leave behind an artifact that the next stage can use. Important decisions should remain inspectable rather than disappearing into a chat history.

## Repository map

| Path | Purpose |
|---|---|
| `principles/` | Current principles and the working process |
| `templates/` | Reusable documents for each stage |
| `experiments/` | End-to-end records of individual experiments |
| `apps/` | Working software produced by experiments |
| `.github/` | Issue, pull-request, and automation conventions |
| `docs/` | Optional cross-experiment notes and publishing material |

The first experiment is proposed as a **notification service**. Its technology choices are intentionally open until research and requirements give us a reason to choose.

## How to follow an experiment

1. Start with its `README.md`.
2. Read the problem statement and research notes.
3. Follow the requirements and architecture documents.
4. Inspect the ADRs (Architecture Decision Records).
5. Read the implementation brief before reviewing code.
6. Run the tests and inspect the evaluation.
7. Compare the published article with the underlying repository artifacts.

## AI-agent policy

This project is **agent-agnostic**. Instructions should describe outcomes, constraints, interfaces, and verification criteria rather than depend on one vendor's command syntax or hidden memory.

An agent may propose changes, but:
- requirements and accepted decisions remain the source of truth;
- proposed architecture changes must be surfaced, not silently introduced;
- tests and review are required evidence, not optional decoration;
- secrets and private data must never be placed in prompts or committed;
- a human reviews and approves changes before merge.

Tool-specific instruction files may be added later as thin adapters to the shared project guidance.

## Getting started

- Read [`principles/contextual-prompting.md`](principles/contextual-prompting.md).
- Read [`principles/workflow.md`](principles/workflow.md).
- Copy the relevant files from `templates/` into a new experiment.
- Use the experiment issue template to define the problem before implementation.

## Status

This repository is an evolving lab. Documents may change as experiments reveal gaps or better ways to work. Claims should be backed by artifacts, tests, or clearly labelled observations.

## License

Unless stated otherwise, the repository is released under the MIT License. See [`LICENSE`](LICENSE).
