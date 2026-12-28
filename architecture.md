# Requirements

## Functional Requirements

- Developers can publish messages atomically with their business transaction using a public interface.
- Developers can catch custom exceptions defined by the package and react to them accordingly.
- Developers can choose between `uuid4` or `uuid7` as idempotency key generator. See [ADR 02](./ADRs/02_uuid4-uuid7-idempotency-key.md).

## Non-functional Requirements

- Messages publish atomically with business logic -- this is the core concept of transactional outbox. See [ADR 00](./ADRs/00_atomicity.md) for full info.
- Message delivery must be at-least-once -- See [ADR 01](./ADRs/01_at-least-once-delivery.md).
- Preserve ordering when poller publishes them to broker.
- Early validation ([ADR 03](./ADRs/03_early-validation.md))
  - Package must warn developers about gurantee-breaking configuration properties and reject them on startup.
  - Check whether specified topic or partition actually exist.
  - Validate payload and headers to ensure they're serializable. 

## Extended requirements

- Observability & alerting
  - Logging
  - Prometheus metrics
  - Tracing

# Public Interface

The public interface is simply a python function that the developer calls within
their `transaction.atomic()` block. It takes the responsibility of validating
arguments and inserting the outbox row.

```python
publish(
    topic: str,
    payload: Any,
    message_key: str | None = None,
    partition: int | None = None,
    headers: dict[str, str | bytes | None] | None = None,
)
```

## Exceptions

| Exception                 | Description                                                        |
| ------------------------- | ------------------------------------------------------------------ |
| `KafkaOutboxError`        | Base exception class. All other exceptions inherit from this one.  |
| `InvalidConfiguration`    | Raised when something is wrong with the configuration settings.    |
| `DuplicateIdempotencyKey` | A message with this idempotency key already exist.                 |
| `InvalidTopic`            | The topic the developer wants to publish message to doesn't exist. |
| `InvalidPartition`        | The specified partition doesn't exist.                             |
| `InvalidPayload`          | The message payload can't be serialized.                           |
| `InvalidHeaders`          | The message headers is invalid.                                    |
