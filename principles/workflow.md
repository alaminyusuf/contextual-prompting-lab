# Repository Workflow

## 1. Open an experiment

Create an issue using the Experiment Proposal template. State the problem, intended outcome, known constraints, and what is not yet known.

## 2. Research and requirements

Collect relevant evidence and alternatives. Convert the problem into functional requirements, non-functional requirements, constraints, and acceptance criteria.

Do not let an AI-generated research summary become unquestioned fact. Verify important claims and retain useful source links.

## 3. Design and decisions

Document the proposed architecture and major interfaces. Create an ADR for each consequential decision. Mark decisions as proposed until accepted.

## 4. Prepare the implementation handoff

Create an implementation brief that points to the exact requirements, architecture, ADRs, and tests the agent must follow. Ask the agent to identify ambiguity before coding.

## 5. Implement on a branch

Use a focused branch and small commits. The agent should report files changed, assumptions made, tests run, and deviations from the brief.

## 6. Verify

Run automated checks and review the implementation against acceptance criteria. Add negative, boundary, failure, and security tests where relevant.

## 7. Review and merge

Use a pull request. Human review is required. Any material deviation from an accepted decision must be discussed and documented before merge.

## 8. Evaluate and publish

Record what worked, what failed, what was surprising, and what remains unproven. The article should link to the relevant repository artifacts and distinguish observation from conclusion.

## Branch and commit conventions

Suggested branches:
- `docs/<short-description>`
- `experiment/<number>-<short-description>`
- `feature/<short-description>`
- `fix/<short-description>`

Suggested commit prefixes:
- `docs:`
- `research:`
- `design:`
- `feat:`
- `fix:`
- `test:`
- `chore:`

## Agent-neutral handoff

The repository's Markdown artifacts are the shared source of truth. If a coding tool supports project instruction files, those files should point back to these documents rather than duplicate or redefine them.
