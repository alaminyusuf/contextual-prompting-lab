# Contextual Prompting

## Working definition

Contextual Prompting is an approach to AI-assisted software development in which the model receives structured, relevant engineering context before it is asked to perform a task.

The aim is not to make a prompt longer for its own sake. The aim is to reduce ambiguity and make the reasoning behind an implementation available to the system doing the work.

## The distinction

A task-only instruction might say:

> Build a notification service.

A contextual instruction would also provide:
- the problem and intended users;
- functional and non-functional requirements;
- constraints and existing system boundaries;
- architecture and interface decisions;
- accepted and rejected trade-offs;
- expected behaviour and failure modes;
- security requirements;
- acceptance criteria and test expectations.

The second instruction gives the agent something concrete to work against and something reviewers can use to evaluate its output.

## Context is an engineering artifact

Useful context should be:
- **Relevant:** include information that changes the decision or implementation.
- **Structured:** separate requirements, decisions, assumptions, and open questions.
- **Traceable:** link decisions to the problem or evidence that motivated them.
- **Current:** identify superseded documents and keep the active source of truth clear.
- **Verifiable:** state how success will be tested.

More context is not automatically better. Contradictory, stale, or irrelevant context can make results worse.

## The working sequence

1. Understand the problem before proposing a solution.
2. Research options and identify unknowns.
3. Turn findings into testable requirements.
4. Design the system and document trade-offs.
5. Prepare a task-specific implementation brief.
6. Ask the agent to confirm its understanding before changing code.
7. Implement in small, reviewable increments.
8. Verify against acceptance criteria, including failure and security cases.
9. Evaluate the result and update the process.

## Human responsibility

AI can help research, challenge assumptions, draft designs, write code, and identify possible gaps. It does not remove the responsibility to judge whether the evidence is sound, whether a design fits the actual problem, or whether a change is safe to merge.

## What this lab is testing

- Does structured context improve implementation quality?
- Which artifacts materially help an agent, and which create noise?
- Can decisions and constraints survive handoffs between stages or tools?
- How should an agent report uncertainty and deviations?
- What forms of verification catch plausible but incorrect output?

These are working questions, not settled conclusions.
