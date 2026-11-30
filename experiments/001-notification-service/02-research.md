# Research Notes: Notification Service

- Status: Not started
- Research owner:
- Last updated:

## Questions

1. What delivery and status semantics do common email providers expose?
2. What failure categories should the application distinguish?
3. What are the practical options for background processing in the candidate stack?
4. What idempotency strategy fits the caller and provider interfaces?
5. What operational signals are necessary for a small first release?

## Candidate areas to compare

- Queue-backed worker versus database-backed job table
- Retry with backoff versus scheduled retry policy
- Provider webhook feedback versus send-response-only status
- Provider abstraction versus direct integration
- Application-managed preferences versus caller-managed preferences

## Evidence log

| Question | Source | Finding | Confidence / caveat |
|---|---|---|---|
| | | | |

## Findings and recommendation

_To be completed after research. Do not treat candidate options as decisions._
