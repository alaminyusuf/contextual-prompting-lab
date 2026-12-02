# Research Notes: Notification Service

- Status: Research synthesis
- Last updated: 2026-12-02
- Scope assumption: transactional email, one trusted application caller, one initial provider
- Decision status: findings inform design; technology choices remain open

## Research question

How should a notification service accept, persist, process, retry, and report email notification requests when delivery depends on an external provider that can fail, respond slowly, or behave unpredictably?

## Findings

### 1. Queue delivery is not exactly-once processing

Amazon SQS documents at-least-once delivery for standard queues. A message can be delivered more than once, and a message can become visible again if it is not deleted before its visibility timeout expires.

**Implication:** the worker must tolerate duplicate messages. A broker does not remove the need for idempotent processing or durable application state.

Source: [Amazon SQS visibility timeout and at-least-once delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)

### 2. The database-to-broker hand-off is a dual-write problem

If the application commits a notification to its database and separately publishes a broker message, either operation can succeed while the other fails. AWS describes the transactional outbox pattern: write the business change and an outbox record in the same database transaction, then publish the outbox record asynchronously.

The outbox publisher may publish more than once, so downstream consumers still need idempotency.

**Implication:** the outbox is a strong candidate when notification persistence and enqueue intent must be atomic. It protects the database-to-broker hand-off; it does not guarantee exactly-once email delivery.

Source: [AWS transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

### 3. Retry policy must distinguish transient and permanent failures

AWS reliability guidance recommends bounded retries, exponential backoff and jitter for transient failures. Retrying permanent errors, retrying at multiple layers, or retrying non-idempotent operations can amplify incidents.

Google Cloud Tasks exposes configurable attempt counts, retry duration and backoff settings. This is a useful example of the controls a managed task system may offer, not a recommendation to adopt that product.

**Implication:** define failure categories and retry limits explicitly. A dead-letter path also needs alerting, inspection, correction and controlled replay; it is not a substitute for recovery design.

Sources:
- [AWS: Retry with backoff](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp03.html)
- [Google Cloud Tasks: Configure retry](https://docs.cloud.google.com/tasks/docs/configure-retry-task)

### 4. Idempotency has more than one boundary

HTTP semantics distinguish idempotent methods from non-idempotent ones. Repeating a non-idempotent request can cause additional effects unless the application provides a way to recognise a repeat.

For this system, distinguish:
- **API idempotency:** repeated caller submission with the same key does not create another logical notification.
- **Worker idempotency:** redelivery or repeated execution does not duplicate internal state transitions or side effects.
- **Provider submission idempotency:** repeated provider calls do not create duplicate emails, but only if the provider offers a suitable mechanism and its guarantees are understood.

A local idempotency key cannot, by itself, resolve the case where a provider accepted an email but the service timed out before receiving the response.

Source: [RFC 9110: HTTP Semantics, idempotent methods](https://www.rfc-editor.org/rfc/rfc9110.html)

### 5. Provider acceptance and delivery are different facts

Email providers expose multiple event types. Amazon SES distinguishes sending events from delivery, bounce, complaint, reject and delay events. Its delivery event means the receiving mail server accepted the message; it does not establish that the message reached the recipient's inbox or was read.

SendGrid similarly distinguishes processed, delivered, deferred, dropped and bounce events.

**Implication:** internal status names must have precise meanings. Provider webhooks are useful evidence about later delivery events, but they may be duplicated, delayed or arrive out of order. The receiver should authenticate events, deduplicate them and apply guarded state transitions.

Sources:
- [Amazon SES event publishing](https://docs.aws.amazon.com/ses/latest/dg/event-publishing-retrieving-sns-contents.html)
- [Amazon SES monitoring sending activity](https://docs.aws.amazon.com/ses/latest/dg/monitor-sending-activity.html)
- [Twilio SendGrid Event Webhook reference](https://www.twilio.com/docs/sendgrid/for-developers/tracking-events/event)

### 6. Observability and data protection are part of the design

OpenTelemetry's messaging semantic conventions provide a reference for tracing and measuring message operations, although the conventions are marked as Development and should not be treated as a mandatory schema.

OWASP recommends protecting logs and excluding, masking or otherwise protecting credentials, tokens and sensitive personal data. Recipient addresses and message content therefore should not be logged indiscriminately.

Sources:
- [OpenTelemetry messaging semantic conventions](https://opentelemetry.io/docs/specs/semconv/messaging/)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

## Architecture implications

1. Persist the notification and the intent to publish work before acknowledging acceptance.
2. Use an outbox publisher to move committed work to a broker if the chosen architecture uses a separate broker.
3. Make consumers safe under duplicate delivery and worker restarts.
4. Bound retries and classify failures before retrying.
5. Treat provider submission and provider-reported delivery as separate states.
6. Authenticate, deduplicate and safely order webhook events.
7. Preserve enough provider event metadata for diagnosis without retaining unnecessary sensitive payloads.
8. Instrument queue depth, oldest message age, attempts, provider latency, terminal failures and webhook processing.

## Options to evaluate

| Decision | Candidate options | Evaluation criteria |
|---|---|---|
| Background work | Database-backed worker; broker-backed worker | Delivery semantics, operational burden, recovery, expected volume |
| Broker | Managed broker; self-hosted broker | Deployment complexity, durability, visibility/retry controls, local development |
| Atomic hand-off | Direct dual write; transactional outbox | Failure windows, complexity, consistency |
| Provider feedback | Send-response only; signed webhooks | Status accuracy, implementation cost, reconciliation |
| Provider integration | Direct integration; small adapter boundary | Initial simplicity versus testability and future substitution |

## Provisional direction

The current working preference is a broker-backed worker with a transactional outbox and provider webhooks.

This is a **design hypothesis**, not an accepted technology decision. The broker and provider remain unselected. The architecture must still explain why a broker is justified over a database-backed worker for this experiment, and what operational complexity it introduces.

## Open questions

- Which email provider offers the event semantics and webhook security needed for the experiment?
- What volume and delivery-delay targets should the system demonstrate?
- What is the idempotency-key scope and retention period?
- How should uncertain provider submission outcomes be reconciled?
- Does the initial caller need a status-query API, or are callbacks also required?
- What retention and deletion rules apply to recipient data, message bodies and provider events?
- What is the minimum useful dead-letter and replay workflow?
