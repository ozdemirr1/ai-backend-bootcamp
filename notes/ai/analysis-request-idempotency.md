# Idempotency and admission control for ticket analysis

An HTTP retry can arrive after the database commits but before the client
receives a response. Use a stable key for one user intent. A second click
during a pending submission should reuse that key. Generate a new one for a
deliberate reanalysis. Each HTTP attempt has a separate diagnostic request ID.

| Identifier | Scope | What it tells us |
| --- | --- | --- |
| X-Request-ID | HTTP attempt | Which attempt produced this log entry |
| Organization, user and Idempotency-Key | Logical request | Whether the client already requested this analysis |
| Job UUID | Background work | Which job to read and eventually deliver |
| Suggestion ID | Review | Which recommendation the staff member reviewed |

## Two races

A unique request key protects against two inserts for the same intent.
Excluding the ticket from the uniqueness constraint lets the service detect
a reused key on a different ticket. Check current authorization before looking
up the key. An old key gives a former member no access.

Two different keys can still compete for the final quota slot. OpsDesk locks
the organization row before counting recent jobs. Under READ COMMITTED the
next count sees the previous writer's commit. Every admission path must follow
the same locking protocol. A busy organization can cause lock waits, so the
transaction excludes broker and provider calls.

## Recovery boundaries

| Failure point | Durable result | Recovery |
| --- | --- | --- |
| After flush, before commit | Neither record survives rollback | Retry the same request |
| After commit, before HTTP receipt | Job and dispatch intent | Replay the key after a fresh access check |
| Broker accepts a message before the dispatcher records publication | Redelivery is possible | Check worker claims and outcomes |
| Provider returns before the worker persists the output | The call may already cost money | Account for uncertain usage separately |

A targeted PostgreSQL ON CONFLICT DO NOTHING returns no row on a duplicate.
Read the winning job under the same scope. A different uniqueness violation
still needs error handling. The outbox foreign key allows zero or one entry
per job. The service must stage both rows before committing.

The last two failure points are worker and dispatcher test targets. See the
[Week 23 evidence](../../weekly-reports/week-23.md) for the checks completed.
