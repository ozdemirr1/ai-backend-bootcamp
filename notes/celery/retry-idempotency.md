# Celery execution and reliability

## 29 November — planned 24 November foundation

A task is a unit of work. The producer sends its message to a broker; a queue
holds pending messages and a separate worker executes the registered function.
Celery supplies the Python task/worker machinery; Redis is the broker in this
exercise. A task ID is a correlation identifier, not completion evidence.

The learner predicted and observed that without a worker the task remains queued
and no simulation log appears. The isolated lab showed queue length 1 before
worker startup, matching received/simulation/succeeded task IDs, different host
producer/worker PIDs, and queue length 0 afterwards. The learner correctly
explained the distinction between sending a message and executing its function.

The first PING failed because Redis was not yet accepting connections. A later
PONG and a bounded Python ping confirmed readiness. Container start alone does
not establish service readiness; the Compose implementation uses a healthcheck.

OpsDesk now has an explicitly configured jobs module and a manual synthetic
notification task. Separate broker and worker services share an internal network.
The worker uses the application image under UID 10001; it does not use the DB or
receive migration credentials. API configuration remains independent of jobs.

The broker uses its own volume and AOF every-second fsync, with noeviction.
AOF records Redis writes to disk; it does not guarantee exactly-once execution
or eliminate loss under every failure. Cache and broker need distinct resource
policies, not merely different key prefixes or logical database numbers.

The worker's solo pool is the initial learning setup. Retry, task timeouts,
idempotency, DB-backed outcomes and outbox recovery are not implemented yet.
Direct task tests verify behavior in-process; the separate real Compose run
verifies actual message delivery. Neither proves future crash recovery.

The queue length can fall before a task finishes because a worker reserves work.
Use the matching task ID and success log for this simulation's completion evidence.
No result backend is configured, and no real email was sent.

Final learner review completed on 29 November: the learner correctly explained
the different eviction/persistence consequences of derived cache data and pending
broker messages, and why a logging-only worker needs neither PostgreSQL credentials
nor migration readiness. Review clarified that lost messages are not necessarily
unrecoverable when durable intent and an explicit replay mechanism exist; the
later outbox slice addresses that boundary. No such recovery exists in this demo.

## 30 November — planned 25 November retry and timeout

The learner ran the pure-Python policy example: eventual success required three
attempts/two retries, permanent input failure one attempt/no retry, and persistent
temporary failure four attempts/three retries. They explained that retry excludes
the initial attempt and unchanged invalid input cannot benefit from repetition.

Backoff caps are 1/2/4 seconds. Full jitter chooses a delay between zero and the
current cap, so individual delays need not increase. A fixed seed is only a
reproducible teaching device, not the real worker's retry policy. Celery countdown
schedules another delivery; it does not sleep inside the current task to wait.

Only explicitly classified temporary simulation errors are retried. Permanent
errors and soft time-limit exceptions fail without automatic retry. Retry may
repeat side effects and is not durable idempotency; that remains the next slice.

Broker connect/socket timeout (3 seconds), per-execution soft/hard limits and CI
whole-job timeout protect different boundaries. Time limits do not include queue
waiting or earlier attempts and cannot undo external effects. Operation-specific
I/O timeouts remain the first protection; hard termination is a last boundary.

The worker moved from solo to Linux prefork, concurrency 1. Normal task limits
are 5/10 seconds. Opt-in lab tasks use 2/4 seconds, deliberately blocking only
synthetic work. The hard-limit scenario ignores the soft exception solely to
demonstrate child termination. The next task ran in a replacement child.

The lab is unregistered by default and prohibited when environment is production.
It has no result backend, DB or real notification side effect. Terminal failure
is currently log evidence, not a persisted failed-job record. Early acknowledgement
and lack of outbox mean no lost-work recovery claim is justified.

Final learner review completed on 30 November. The learner explained that hard
termination provides no guaranteed in-task cleanup and does not undo already
committed or external side effects. Retrying after an ambiguous outcome can
duplicate effects without durable idempotency. They also distinguished the
broker connection timeout from task soft/hard execution limits: connecting within
three seconds says nothing about the duration of the subsequent task.


## 3 December — planned 26 November durable idempotency

Idempotency means repeating the same logical operation does not create another
logical result. An event ID identifies the work; a Celery task ID identifies its
message/execution lineage. A fresh publication may have a different task ID while
retaining the original event ID. A Celery retry normally retains its task ID.

The learner correctly explained why Ticket ID alone is too broad: several valid
notification events can concern the same Ticket. They also explained why a Python
dictionary is insufficient: process restart loses memory, separate workers do not
share it, and check-then-write is not an atomic concurrent operation.

OpsDesk now stores the event's organization and Ticket in PostgreSQL, guarded by
a composite foreign key. The worker accepts only the event UUID and reads that
persisted relationship. A primary key on the result's event ID plus PostgreSQL
`ON CONFLICT DO NOTHING` prevents concurrent duplicate outcomes. The result row
is itself the simulated effect, committed in one transaction. Rollback leaves no
completion row. Distinct events for the same Ticket remain independent.

Logging occurs after commit, so a process can commit and stop before logging.
Replaying the event then reports a duplicate. This is one durable simulated
outcome, not exactly one log, real email or HTTP Ticket creation. The producer
must retain event identity across replay; generating a new event ID defeats the
logical deduplication contract. Ticket/outbox integration remains planned 27 November.
