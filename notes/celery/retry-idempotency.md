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
