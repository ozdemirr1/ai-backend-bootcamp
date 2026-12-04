# Ticket commit, publication and the outbox

## Planned 27 November — exercised 4 December 2026

Commit makes a database transaction durable. Publish sends a message to the
broker. They are separate operations: changing their order does not make them
atomic across PostgreSQL and Redis.

The learner ran both bounded in-memory failure examples:

- Commit then failed publish left a Ticket with no queued work.
- Publish then rollback left a message for a Ticket that did not exist.

The second exercise staged Ticket and outbox together. Its final state was one
Ticket, one pending event and zero queue messages. An injected event-write failure
left the previously committed state unchanged. These exercises explain the gap;
they do not prove database durability or concurrency safety.

## Product transaction boundary

The existing Ticket creation service retains explicit transaction ownership. Its
repository stages the Ticket, flushes to obtain the ID, then stages a UUID event
with the same organization/Ticket relationship and flushes again. Flush sends SQL
but does not commit. A single service commit persists both; any earlier failure
rolls both back. The event is durable work intent, not proof of sent email.

The event schema already exists from planned 26 November; this increment needs
no new migration. Compose runtime permissions add only the event INSERT grant.
The API does not call the broker or require its availability for this write.
Publication, claims, attempt limits and recovery belong to the next dispatcher
slice. Absence of a result cannot establish that a message was never published.

The event ID remains stable across task replay. Distinct HTTP POSTs still create
distinct Tickets/events: HTTP idempotency is a separate feature. The worker's
unique event result protects reprocessing of the same event, not repeated new
requests. No external email or exactly-once log output is promised.

## Observed verification

891 non-integration tests passed. Five guarded schema tests and 298 PostgreSQL
data tests passed; ten Redis-only cases were intentionally skipped by the DB run.
Real PostgreSQL event-key collision after Ticket flush rolled back the new Ticket
while preserving the original Ticket/event. Commit failure, invalid input and
unauthorized cases left no new event. Successful HTTP creation stored the event
without a broker; manual processing of one event produced one outcome and left
the other unprocessed. Ruff/format checks passed.

Only a fresh isolated opsdesk_product_test target was used for destructive tests.
Its container was stopped and retained. Hosted/development data was not changed.
Learner end-of-day review is complete; publication/remote verification is recorded
in the Week 20 report.


## Learner review — 4 December, planned 27 November

The learner correctly explained that a committed outbox event records durable
work intent rather than publication or completion; a dispatcher will send it
later. They explained why failure to persist that intent rolls back the Ticket
in the same transaction, avoiding committed Tickets with missing notification
work. They also distinguished two HTTP requests, which currently create two
Tickets and two event IDs, from replay of one existing event.

Clarifications recorded: idempotency does not prevent task execution from being
repeated; it prevents a second durable result for the same event. The current
schema has no separate pending field; pending is the conceptual awaiting-dispatch
state in this slice. Durable event persistence alone generally does not establish
whether a message has already been published. The dispatcher lifecycle will make
those distinctions explicit in the next slice.
