# Let Developers Choose UUID4 or UUID7 to Generate Idempotency Keys

## Status

accepted.

## Context

This is a choice between high concurrent writes and efficient indexing.

When using monotonically increasing values like `uuid7`, index inserts
hit the right-most leaf page.

On extremely high concurrent inserts, this becomes a bottleneck: multiple
transactions will contend to acquire an exclusive lock on the buffer page.

This becomes particularly significant on the inbox side: when multiple
busy consumer groups share the same inbox table.

On the other hand, by using random keys like `uuid4` we can spread writes
across different leaf pages, narrowing the contention window down.

## Decision

We must introduce a setting that lets developers to choose `uuid4` or `uuid7`
as idempotency key generator.

## Consequences

Both come with their own trade-offs.

By using `uuid4`, we scatter idempotency keys across keyspace, causing less
concurrent contention. But we also cause 50/50 random page splits, increased
index bloat and decreased buffer cache hit rate.

And by using `uuid7`, we concentrate writes on the right-most region, causing
contention on extremely high concurrent writes. But on the other hand we decrease
index bloat and increase cache hit rate, increasing the overall performance of the
index.
