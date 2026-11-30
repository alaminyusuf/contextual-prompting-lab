# Requirements: Notification Service

- Status: Draft
- Last updated: 2026-11-30

This document is intentionally incomplete. Requirements should be made testable before architecture is selected.

## Goals

- Accept valid notification requests from an authorized caller.
- Process delivery without coupling provider latency to the caller's request.
- Expose useful processing state.
- Handle expected failures in a controlled and observable way.

## Non-goals (initial hypothesis)

- Multi-channel delivery
- Campaign management
- A visual template editor
- A guarantee that a human recipient read a message

## Functional requirements (provisional)

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-001 | Accept a notification request | High | To be specified |
| FR-002 | Validate required request data | High | To be specified |
| FR-003 | Process accepted requests asynchronously | High | To be specified |
| FR-004 | Track processing state | High | To be specified |
| FR-005 | Handle retryable and non-retryable failures differently | High | To be specified |

## Non-functional requirements

Targets for throughput, latency, retention, availability, and recovery are not yet defined. Research and stakeholder assumptions must inform them.

## Open questions

- Which notification channel is in the first release?
- What authentication model protects the API?
- Is idempotency required at the API boundary?
- Which status transitions are meaningful and supportable?
- What data retention and deletion rules apply?
