# Requirements: Notification Service

- Status: Draft — scope refined from initial research
- Last updated: 2026-12-02
- Related research: [02-research.md](02-research.md)

Requirements are intentionally technology-neutral. The selected broker, database, framework and email provider must be justified in an accepted decision record.

## Working scope assumptions

These assumptions bound the first experiment. They should be revisited if research or implementation evidence contradicts them.

- First channel: transactional email.
- Initial integration: one trusted application caller using an authenticated API.
- Initial provider: one email provider; provider substitution is not a first-release requirement.
- Processing: asynchronous.
- Delivery feedback: provider webhooks are in scope.
- Persistence-to-broker hand-off: transactional outbox is the preferred candidate.
- A broker-backed worker is the preferred direction, but the broker technology and the case for operating it remain to be evaluated.

## Goals

- Accept valid email notification requests from an authorized caller.
- Persist accepted work before acknowledging it.
- Process delivery asynchronously through a worker and broker.
- Prevent duplicate logical requests and tolerate duplicate message processing.
- Expose meaningful notification status.
- Incorporate authenticated provider delivery events.
- Handle failures and recovery in a bounded, observable way.

## Non-goals

- Multi-channel orchestration.
- Marketing campaigns and bulk campaign management.
- A visual template editor.
- Multiple provider failover or active-active provider routing.
- Guaranteeing inbox placement, human receipt or message reading.
- Exactly-once delivery across the external email provider boundary.

## Functional requirements

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-001 | Accept an email notification request | High | An authenticated caller submits a valid request and receives a unique notification identifier. |
| FR-002 | Validate request data | High | Invalid or incomplete requests receive a clear client error and do not create deliverable work. |
| FR-003 | Support API idempotency | High | Repeating a request with the same valid idempotency key and equivalent payload returns the original logical result rather than creating another notification. Key scope and retention are specified before implementation. |
| FR-004 | Persist notification and publish intent atomically | High | The notification record and outbox record are committed in one database transaction. A failed transaction leaves neither committed. |
| FR-005 | Publish outbox work to the broker | High | A background publisher publishes committed outbox records and can resume after interruption. Duplicate publication is safe. |
| FR-006 | Process notifications asynchronously | High | A worker consumes broker messages; API acceptance does not wait for provider delivery. |
| FR-007 | Tolerate duplicate processing | High | Repeated delivery of the same broker message does not create duplicate internal notification records or uncontrolled state changes. |
| FR-008 | Submit email to provider | High | The worker records provider submission outcome and any provider message identifier available. |
| FR-009 | Expose notification status | High | An authorized caller can query the status of a notification by identifier without accessing another caller's data. |
| FR-010 | Receive provider events | High | A webhook endpoint validates provider authenticity before accepting event data. |
| FR-011 | Deduplicate provider events | High | Re-delivery of the same provider event does not apply its effects more than once. |
| FR-012 | Handle event ordering | High | Duplicate, delayed or out-of-order events cannot silently regress a notification to an invalid state. |
| FR-013 | Classify and retry failures | High | Transient failures follow a bounded retry policy; permanent failures are not retried; exhausted work reaches an inspectable terminal path. |
| FR-014 | Recover interrupted processing | High | Persisted work can be recovered after publisher or worker interruption, with duplicate-safe processing. |
| FR-015 | Record operational evidence | High | The service records processing attempts, provider outcomes, webhook outcomes and terminal failures with correlation identifiers. |

## Proposed status semantics

These are internal service meanings. Provider-specific events should be mapped into them without pretending providers use identical terminology.

| Status | Meaning |
|---|---|
| accepted | Request validated and accepted by the API. |
| queued | Notification and its processing intent are durably stored; work is awaiting or undergoing dispatch. |
| submitted | Provider accepted the submission request. |
| delivered | Provider reports acceptance by the recipient's mail server. This does not prove inbox placement or reading. |
| failed | A terminal failure is known, or the configured retry policy is exhausted. |
| submission_unknown | Provider submission outcome is ambiguous, for example a timeout after the provider may have accepted the request. This may be an internal state rather than a public API status. |

The exact state machine, including whether queued and accepted are externally distinct, must be defined in the architecture and tested.

## Non-functional requirements

| Area | Requirement | Target |
|---|---|---|
| Reliability | Accepted work survives application and worker restarts. | Define in verification plan. |
| Consistency | Database-to-broker hand-off has no unhandled dual-write gap. | Transactional outbox candidate. |
| Performance | API acceptance is independent of provider response time. | Define latency and throughput targets. |
| Retry safety | Retries are bounded and use appropriate backoff. | Define max attempts and elapsed time. |
| Security | Caller authentication and webhook authenticity are enforced. | Select mechanisms before implementation. |
| Privacy | Recipient and message data are not unnecessarily exposed in logs. | Define retention and deletion policy. |
| Observability | Queue health, processing, provider and webhook outcomes are measurable. | Define metrics and alert thresholds. |
| Maintainability | Provider-specific payloads do not leak throughout the domain model. | Validate with implementation and tests. |

## Initial verification scenarios

1. Valid request is accepted and durably recorded.
2. Invalid request is rejected without creating work.
3. Repeated request with the same idempotency key does not create a second logical notification.
4. Database transaction failure leaves no partially committed notification/outbox pair.
5. Broker unavailable after database commit does not lose the outbox record.
6. Outbox publisher restart eventually republishes pending work.
7. Duplicate broker delivery does not cause unintended duplicate processing.
8. Worker crash and message redelivery do not silently lose work.
9. Transient provider failure is retried within configured bounds.
10. Permanent provider rejection is not retried.
11. Provider timeout after possible acceptance enters a reconciliation-safe path rather than blindly assuming failure.
12. Invalid webhook signature is rejected.
13. Duplicate webhook event is safely ignored.
14. Out-of-order webhook events do not produce an invalid state transition.
15. Status query enforces caller ownership/authorization.
16. Logs and traces do not expose credentials or unnecessary message content.

## Open questions before architecture is accepted

- Which provider will be used for the first implementation, and what are its webhook signature and event-retry guarantees?
- Which broker is appropriate for the learning goals and operational budget?
- What database and transaction capabilities are available in the candidate stack?
- What are the expected request volume, delivery latency and recovery objectives?
- What idempotency-key retention and conflict behaviour should the API promise?
- What data must be retained, for how long, and how can it be deleted?
- Should callers receive only status-query access, or should callbacks be supported later?
