# Experiment 001: Notification Service

**Status:** Proposed  
**Purpose:** Explore whether structured engineering context leads to more understandable, verifiable AI-assisted implementation.

## Why this experiment?

Notification delivery looks simple at first: accept a request and send a message. The interesting engineering questions appear around asynchronous work, retries, duplicate requests, delivery state, provider failures, user preferences, and observability.

This makes it a useful first experiment. The goal is not to force a particular architecture or stack, but to investigate what the problem actually requires.

## Current artifacts

1. [Problem statement](01-problem.md)
2. [Research brief](02-research.md)
3. [Requirements](03-requirements.md)
4. [Architecture](04-architecture.md)
5. [Decisions](05-decisions/)
6. [Agent context](06-agent-context/)
7. [Testing](08-testing/)
8. [Security](09-security/)
9. [Evaluation](10-evaluation.md)

## Technology policy

No language, framework, queue, database, or provider is selected yet. Candidate technologies may be researched, but a choice belongs in an accepted ADR with a rationale tied to requirements.

## Questions

- What delivery guarantees are realistic with the chosen provider?
- What does the system mean by queued, sent, delivered, and failed?
- How should retries avoid duplicate user-visible messages?
- What is the minimum useful observability?
- Which parts need to be synchronous, and which can be asynchronous?
