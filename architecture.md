# Requirements

## Functional Requirements

- Developers can publish messages atomically with their business transaction using a public interface.
- Developers can catch custom exceptions defined by the package and react to them accordingly.
- Developers can choose between `uuid4` or `uuid7` as idempotency key generator. See [ADR 02](./ADRs/02_uuid4-uuid7-idempotency-key.md).

## Non-functional Requirements

- Messages publish atomically with business logic -- this is the core concept of transactional outbox. See [ADR 00](./ADRs/00_atomicity.md) for full info.
- Message delivery must be at-least-once -- See [ADR 01](./ADRs/01_at-least-once-delivery.md).
- Preserve ordering when poller publishes them to broker.
- Package must warn developers about gurantee-breaking configuration properties and reject them on startup.

## Extended requirements

- Observability & alerting
  - Logging
  - Prometheus metrics
  - Tracing
