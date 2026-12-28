# Validate configuration and public interface arguments early in the Django application

## Status

accepted.

## Context

Imagine developer sets wrong Kafka credentials in the configuration settings. Or they write
`publish(topic="non-existent", ...)` and try to publish a message to a topic that doesn't
exist. Or the message payload can't be serialized.

When they do this, nothing raises in the Django app. The transaction commits without any problem
and they will think everything is right. But when the message poller tries to connect to Kafka,
or tries to publish the message, it fails.

We don't want this. We don't want to allow developers to store an invalid message in the outbox table
and commit a transaction that must fail.

## Decision

The package must validate configuration on startup and validate the public interface arguments
in the function itself, rather than postponing it to the poller.

## Consequences

Nothing.
