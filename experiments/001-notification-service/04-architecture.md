# Architecture: Notification Service

- Status: Draft — provisional component model
- Last updated: 2026-12-02
- Related requirements: [03-requirements.md](03-requirements.md)
- Related research: [02-research.md](02-research.md)

## Current direction

The working hypothesis is an API + relational database + transactional outbox publisher + message broker + worker + email provider + provider webhook receiver.

This is not yet an accepted technology architecture. Database, broker, framework and provider selections require explicit decisions with trade-offs.

## Component responsibilities

1. **Notification API**
   - Authenticates the trusted caller.
   - Validates request shape and business constraints.
   - Enforces API idempotency.
   - Persists the notification and outbox record in one transaction.
   - Returns a notification identifier without waiting for email delivery.

2. **Relational persistence**
   - Owns notification state, idempotency records and outbox records.
   - Provides the transaction boundary for notification creation and publish intent.
   - Stores provider identifiers and event-deduplication metadata as needed.

3. **Outbox publisher**
   - Finds committed, unpublished outbox records.
   - Publishes messages to the broker.
   - Marks publication progress safely.
   - Tolerates a crash after broker publication but before recording publication completion; duplicate publication must be harmless.

4. **Message broker**
   - Decouples API acceptance from worker execution.
   - Buffers work during temporary worker unavailability.
   - Provides the delivery, acknowledgement and redelivery semantics required by the design.

5. **Notification worker**
   - Consumes broker messages.
   - Loads authoritative notification state.
   - Applies duplicate-safe processing.
   - Calls the email provider.
   - Records submission outcomes and schedules bounded retries where appropriate.

6. **Provider webhook receiver**
   - Verifies provider authenticity.
   - Validates and normalizes provider events.
   - Deduplicates events.
   - Applies valid, monotonic state transitions.
   - Retains enough event metadata for diagnosis without indiscriminately storing sensitive payloads.

7. **Status API**
   - Returns the notification state and timestamps useful to the authorized caller.
   - Enforces caller ownership and does not expose internal secrets or unnecessary provider payloads.

## High-level flow

```mermaid
flowchart TD
    A[Trusted application] --> B[Notification API]
    B --> C[(Database transaction)]
    C --> D[Notification record]
    C --> E[Outbox record]
    E --> F[Outbox publisher]
    F --> G[Message broker]
    G --> H[Notification worker]
    H --> I[Email provider]
    I --> J[Provider webhook]
    J --> K[Webhook receiver]
    K --> C
    B --> L[Status API]
    L --> C
```

## Critical failure paths to design and test

- Database commit succeeds, broker publish fails: outbox remains available for later publication.
- Broker publish succeeds, publisher crashes before marking the outbox record complete: duplicate publication is possible and must be safe.
- Worker crashes before acknowledging a message: broker may redeliver; processing must be duplicate-safe.
- Provider accepts a message but the client times out: submission outcome is uncertain; do not assume it failed.
- Provider webhook is duplicated or delayed: deduplicate and validate state transitions.
- Provider webhook arrives before the worker has persisted its submission response: correlate using provider identifiers and define a safe reconciliation strategy.
- Provider is unavailable for an extended period: bound retries, observe backlog age and define terminal handling.

## Decisions still open

- Database and schema design.
- Broker technology and delivery configuration.
- Outbox polling versus change-data-capture publication.
- Worker acknowledgement and retry mechanics.
- Email provider and webhook authentication.
- Public versus internal status states.
- Dead-letter inspection, alerting and replay process.
- Deployment topology and local development environment.

## Architecture acceptance rule

Do not mark this architecture accepted until each component is justified by requirements, failure paths are specified, and the key trade-offs are recorded in decision records under [05-decisions](05-decisions/).
