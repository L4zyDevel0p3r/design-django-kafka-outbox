# Message Delivery Must be At-least-once

## Status

accepted.

## Context

Delivering at-most-once breaks the whole point of transactional outbox by forgetting a message that is lost by a network error or crash.

Publisher must wait for an acknowledgement from the broker and keep retrying (until it hits the retry limit) before marking it as sent.

## Decision

We must:

- Prevent developers from setting `acks=0`. It must either be a higher number or `all`.
- Implement retries with backoff and jitter.

## Consequences

Delivering at-least-once causes a message to be delivered and persisted more than once.

- Message delivers &rarr; It persists on the broker &rarr; Broker responds with an acknowledgement &rarr; Producer fails to receive the ack (due to a network failure or crash) &rarr; Producer redelivers the message.
- Producer receives the ack &rarr; It fails to mark the DB row as sent &rarr; It redelivers the message.

To fix this issue, consumers must be idempotent. Each message must be stamped with a unique `idempotency_key` and consumers must deduplicate based on it.
