# Publishing Messages Must be Atomic with Business Logic

## Status

accepted.

## Context

> This is not a feature.
>
> It's the core concept and gurantee of the outbox pattern.

When a service wants to write some changes to its database and notify other services
by publishing a message to a broker, 3 inconsistencies may occur:

- **DB write succeeds, publishing message fails**: other services never know about the change.
- **Publishing message succeeds, DB write fails**: other services react to an event that never occured.
- **Crash right after one of the two steps**: the system is left in a half‑finished state.

To fix this **dual write problem** without introducing distributed transactions,
we can write the message into a special outbox table within the same database transaction
as the business data, then publish it to the broker using a separate message relay -- 
which can be a simple poller or a CDC tool.

In this way, if the DB write fails, both the business write and the outbox write rolls back.
Nothing commits, nothing publishes, nothing happens.

## Decision

We define a public `publish(...)` function which developers use in their `transaction.atomic()` block
to publish messages atomically with their business logic.

## Consequences

### Extra load

Outbox pattern adds a bit of extra database load. It introduces an additional `INSERT`.
And the message poller then continuously `SELECT`s unprocessed rows and `UPDATE`s/`DELETE`s them.
That’s 3 extra operations per message.

But it's usually fine and acceptable given the fact that we're gaining atomicity. Plus that:

- The outbox table is structurally simple, so the overhead is low.
- We can batch the polling
- or use **CDC** to eliminate polling.
- We can also point the poller or CDC tool to a **read replica**.

### Idempotency

Message relay delivers at‑least‑once. It may re‑deliver a message if it crashes before marking it as processed.
Therefore every message must be stamped with a unique `idempotency_key` and consumers must deduplicate based on it.
