# Week 20 report — Celery and reliable background work

Original roadmap dates: 24–30 November 2026. Actual implementation started on
29 November. Technical acceptance and learner review completed on 4 December.
The product merged in [OpsDesk PR #54](https://github.com/ozdemirr1/opsdesk/pull/54)
at `9acca51`, and the education records merged in
[bootcamp PR #20](https://github.com/ozdemirr1/ai-backend-bootcamp/pull/20) at `9f3cfd3`.
All six OpsDesk workflows passed on the merge commit. The
[Month 5 report](../monthly-reports/month-05.md) records operational follow-up.
The daily entries below preserve the evidence available at each checkpoint.

## 29 November — planned 24 November, learner lab

OpsDesk branch `feature/week-20-celery-reliable-jobs` was created from origin/main.
The learner used an isolated temporary Python environment with Celery 5.7.0 and
a dedicated Redis broker published on a loopback ephemeral port. Initial PING
returned connection refused; inspecting startup logs and repeating the bounded
connection check established readiness without replacing or deleting the broker.

Producer PID 21490 sent task `080b99a0-6f1f-4ad7-8c51-1cbdbeeab6c6` for synthetic
Ticket 101. Queue length was 1 before worker startup. Worker PID 21610 logged the
same task ID as received, notification_simulated and succeeded. Queue length then
became 0. The worker shut down warmly and the broker was stopped, not deleted.
The learner correctly explained why sending and task execution are separate.

## OpsDesk implementation and mentor verification

Added a small jobs module with explicit environment settings, JSON serialization,
no result backend, no automatic publication retry and a manually sent simulation.
API/Ticket creation remains unchanged. Added a separate internal Redis broker
with PING healthcheck, dedicated AOF volume and noeviction, plus a non-root worker
from the existing application image. No host broker port is published.

Validation observed locally:

- 13 focused jobs tests passed without warnings after fixing task registration
  to be app-local instead of sharing registrations between factory instances.
- 867 non-integration tests passed; 303 integration tests were deselected.
- Ruff passed; format check passed for 163 files; git diff whitespace check passed.
- Compose config validation and the application/worker image build passed,
  including the existing frontend production build.
- A real Compose producer sent task `05c8d137-6a1d-4b79-bb5c-ddd21c07bc0d`.
  Broker was healthy; queue length was 1 with no worker running. Starting the
  worker produced matching received/simulation/succeeded logs and queue length 0.
  Producer and worker UID were both 10001. Worker PID 1 is inside its container,
  not a host process identifier.
- Only new broker/worker services were started and stopped. The exited producer
  container was retained; no containers, volumes or unrelated data were deleted.

The product README links a repeatable background-jobs guide. Concept notes are
in [Celery execution and reliability](../notes/celery/retry-idempotency.md).

## Limits and remaining work

This is a logging-only simulation, not real email, AI or automatic Ticket events.
There is no DB-backed task result, retry policy, idempotency or outbox yet.
DB-dependent worker migration gating will be added when tasks start using the DB;
the first worker has no DB credentials. AOF configuration alone is not recovery
evidence. Broker restart, worker crash/redelivery, durability and stronger delivery
guarantees were not tested. No destructive PostgreSQL tests were run in this slice.

Technical work for the planned 24 November slice is verified locally. No Week 20
merge or hosted deployment has occurred.

## Learner closure — 29 November

The learner correctly explained why broker messages and derived cache results
need different eviction/persistence policies, and why the current logging-only
worker does not need DB credentials or migration readiness. Review clarified
that durable intent and explicit replay can recover work after message loss;
that mechanism is later outbox work and is absent from this first demo.

The planned 24 November learning review is complete. Publication is recorded
below; remote CI is a separate verification gate and does not establish a real
worker CI test, which remains scheduled for the later Week 20 CI slice.

## Product publication — 29 November

Product commit `6f20b5664af293baf5d0326107975b29943a2922` was pushed to
`feature/week-20-celery-reliable-jobs`, with upstream tracking set to that branch.
This education checkpoint records the implementation evidence and learner review.
Remote checks were not yet verified at the time of this publication record.
No PR merge, deployment, container deletion or volume deletion was performed.

## 30 November — planned 25 November local retry/timeout verification

Before work, product head `6f20b56` was clean. All five exact-head CI runs were
successful: Backend 46290181460, Frontend 46290181284, Docker 46290181253,
PostgreSQL 46290181293 and Redis 46290181237. Docker answered, Compose config was
valid and disk had 7.8 GiB available. Existing services were stopped.

The learner completed the deterministic Python exercise and correctly explained
the initial attempt versus retry count and the cost of retrying permanent errors.
This exercise calculated waits; it did not execute real Celery retries.

Added an opt-in synthetic failure task, production opt-in rejection and bounded
retry policy. The regular notification task remains logging-only without retries
or Ticket creation integration. Compose now selects prefork/concurrency 1 for
Linux soft/hard time-limit support. Default task limits are 5/10 seconds; lab
overrides are 2/4 seconds. No result backend or durable failure record was added.

Local checks: 29 focused jobs tests passed; full non-integration suite 883 passed,
303 deselected in 8.77 seconds. Ruff and formatting passed (166 files). Compose
configuration and worker/application image build passed. No destructive DB tests
were run; previous CI results belong to the previous commit, not these changes.

### Real broker/worker observations

A separately named, opt-in worker consumed a unique lab queue on the dedicated
Compose broker. Scenarios ran sequentially with bounded evidence waits:

| Scenario | Task ID | Observed result |
| --- | --- | --- |
| Eventual success | d085a843-edf0-4b4d-97d4-4be3ce0082ba | 3 attempts, 2 retries, succeeded |
| Permanent failure | 96f2cee0-1bde-4836-b40d-493309ddfcd5 | 1 attempt, no retry, failed |
| Retry exhaustion | ae9c377f-6c7c-4774-a419-9ef5de6e92c8 | 4 attempts, 3 retries, failed |
| Soft timeout | 73a87d62-aa12-4cdd-afbb-542612e40b27 | 1 attempt, no retry, soft-limit failure |
| Hard timeout | 8ea4e14f-0815-45ae-a8da-60205350ec72 | Soft warning then hard 4-second limit; no success log |
| Replacement-child progress | df7e842f-ea3f-459c-8557-3bd8f8dde976 | New child completed the next task in 3 attempts |

For the first success, retry countdowns were 0.152 and 1.777 seconds. Exhaustion
used 0.818, 1.230 and 2.037 seconds; assertions checked counts/outcomes rather
than exact jitter values. Hard-limit termination was followed by execution in
ForkPoolWorker-2. This demonstrates replacement-child progress, not replay of
the terminated task or recovery of its side effects.

The lab worker and broker were stopped; containers and volumes were retained.
No API, database or unrelated Redis service was started or modified. Product
guide and concept notes describe repeat commands and limits. Final learner review,
commit/push and remote checks for this slice remain pending.

### Final learner review — 30 November

The learner correctly explained that a hard timeout terminates the child without
guaranteed cleanup, while a database commit or external effect may already have
occurred. Repeating an ambiguously completed task can duplicate its effects;
retry does not provide idempotency or roll back completed work.

They also correctly separated broker connection waiting from task execution:
the three-second connection bound does not impose a three-second task duration.
The planned 25 November learning review is complete. Commit/push and remote
checks remain pending; no merge or hosted deployment is claimed.

### Publication and remote verification — 30 November

Product commit `2b0a58db417b63968ca9d45559c4b675c4f30269` was pushed to
`feature/week-20-celery-reliable-jobs`. All five exact-head workflows completed
successfully:

- [Backend CI](https://github.com/ozdemirr1/opsdesk/actions/runs/46385713909)
- [Frontend CI](https://github.com/ozdemirr1/opsdesk/actions/runs/46385713802)
- [Docker CI](https://github.com/ozdemirr1/opsdesk/actions/runs/46385714015)
- [PostgreSQL CI](https://github.com/ozdemirr1/opsdesk/actions/runs/46385713833)
- [Redis CI](https://github.com/ozdemirr1/opsdesk/actions/runs/46385713803)

The planned 25 November technical and learner checkpoint is complete. This
education publication records its closure. The real Celery worker experiment
remains local evidence; no dedicated remote worker smoke job is claimed yet.
No main merge, hosted deployment or resource deletion was performed. Durable
simulation outcomes and idempotency remain the next planned 26 November slice.


## 3 December — planned 26 November durable simulation

The learner correctly distinguished logical event identity from Ticket identity
and explained restart, process isolation and concurrency limits of an in-memory
dictionary. This assessment is recorded without claiming unprovided terminal
output for the small dictionary exercise.

Product commit `68fdc2cb8ef9e8a7dc541b0bfd80155696794525` adds Alembic revision
`a72026d00101`, persisted events with a tenant-consistent Ticket foreign key, and
one completed simulation row per event. The task takes only an event UUID. A
transactional PostgreSQL conflict-safe insert arbitrates simultaneous duplicate
processing. Unknown events/invalid UUIDs fail; rollback leaves no result. Engines
are created/disposed inside task processes, and DB errors are sanitized.

Compose worker now joins the private data network and waits for migration success
as well as broker health. It uses the existing application role, not migration
credentials; a dedicated worker-only Compose role is not claimed. No Ticket
creation hook, dispatcher, external email or automatic publication was added.

### Local evidence

- Ruff/format, Compose configuration and shared Docker build passed.
- Non-integration regression: 891 passed, 310 integration cases deselected.
- Guarded isolated PostgreSQL schema suite: five passed; no Alembic drift.
- Guarded isolated PostgreSQL data suite: 295 passed, ten Redis cases intentionally
  skipped. Seven new durable-result cases all executed, including eight simultaneous
  calls producing exactly one new result and seven duplicate outcomes.
- Independent events and organizations, sequential replay, unchanged completion
  timestamp, rollback/retry, unknown event, cross-tenant relationship rejection,
  duplicate event identity and duplicate/orphan results were checked.
- Real Linux prefork worker with two children and an isolated Redis processed eight
  messages, then was stopped/restarted and received a ninth message with a new task
  ID. One durable result and eight duplicate logs remained. The isolated runtime
  role had only required SELECT/INSERT privileges, without schema ownership.

Real-worker event: `f207fff9-672b-4790-b378-f15ff596217a`.
First task: `ab8e4764-d1a0-4805-bda6-710ea8a34df5`.
Post-restart task: `b0cc4115-939f-4c3c-b0a6-b91e1f398bab`.
The local real-worker evidence is separate from existing remote CI; dedicated
worker CI remains planned 29 November. Test targets were only fresh isolated
`opsdesk_product_test` databases. Containers were stopped and retained; no existing
development/hosted data was changed or resources deleted.

### Publication and remote verification — 4 December

The implementation was published as `68fdc2c`; a subsequent documentation-only
commit `fe45b26ffbee172fcbb6f6548776c782ffaf7b20` separates the current source/test
schema from historical hosted evidence. All five workflows passed at that final
head, verified after the interrupted session resumed:

- [Backend CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47172686875)
- [Frontend CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47172687061)
- [Docker CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47172687158)
- [PostgreSQL CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47172687011)
- [Redis CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47172687012)

The planned 26 November technical and learner checkpoint is complete. This
education publication records closure on 4 December while preserving the original
roadmap dates. The next slice remains planned 27 November: Ticket/event atomic
creation and the commit/publish gap. No main merge or deployment occurred; Month 5
and the remaining Week 20 acceptance gates are not yet closed.


## 4 December — planned 27 November atomic Ticket/event creation

Starting state: clean Week 20 product branch at `fe45b26`, five successful CI
workflows, Docker server responding and Compose configuration valid. The learner
reported 5.4 GiB free disk space and ran the two in-memory failure/outbox examples.
Both passed; final outbox example state was one Ticket, one event and no messages.
Assessment questions were deferred to the end of the day at the learner's request.

OpsDesk's repository now stages the Ticket and notification event in the same
Session. Both flushes occur before the service-owned commit. IDs and organization
come from trusted creation context/persisted Ticket data. The HTTP response stays
unchanged. No broker call occurs in this path and no new migration is required.
The reviewed Compose runtime permission now permits INSERT on notification_events.
A future hosted rollout must apply and verify schema/runtime grants separately.

Local verification: 891 non-integration tests; five schema tests; 298 PostgreSQL
data tests with ten Redis-only cases skipped; Ruff/format passed and Alembic found
no schema drift. A forced event primary-key collision caused a real PostgreSQL
failure after Ticket flush: the new Ticket rolled back while prior work remained.
Commit failure, authorization and invalid-input cases left no event. Successful
creation produced one matching event; two separate POSTs still produced two
Tickets/events. Processing one event twice left one result and the other event
untouched. No dispatcher, publication marker, HTTP idempotency or email is claimed.

Tests used a fresh isolated opsdesk_product_test database, stopped and retained
after verification. No development/hosted records or unrelated resources changed.
See [commit/publish notes](../notes/celery/commit-publish-gap.md) for the learning
boundary. Learner review is complete; commit/push and exact-head CI verification
are the remaining closure steps.


### Learner review — 4 December, planned 27 November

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


### Publication and remote verification — 4 December

OpsDesk commit `a4a0aa01fba3728cc50f7109fff678e6fd9c46e0` was pushed to the
Week 20 branch. All five exact-head workflows completed successfully:

- [Backend CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47312906645)
- [Frontend CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47312906504)
- [Docker CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47312906432)
- [PostgreSQL CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47312906498)
- [Redis CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47312906483)

The planned 27 November technical and learner checkpoint is complete. This
education publication records closure. No main merge, hosted deployment or
resource deletion occurred. The next slice remains planned 28 November: bounded
dispatch, publication/recording gaps and recovery. Month 5 is not yet closed.


## 4 December — planned 28 November bounded dispatcher

The learner's in-memory example passed: outage retained the event; publish followed
by a simulated crash left pending work; redispatch created two messages, and the
simulated worker retained one logical result. Questions remain deferred until the
end-of-day review, as requested.

Revision b82026d00102 adds dispatch state, attempts/total attempts, replay count,
due time, claim token/lease, publication time and constrained safe error codes.
Existing event/result records survive migration. Short SKIP LOCKED claims commit
before broker IO. Each claimed event uses a thirty-second lease, up to three
attempts per cycle and five/ten-second retry spacing. A run handles at most ten
candidates. Stale tokens cannot overwrite new claims. Expired final claims and
permanent publication failures remain visible as failed.

The CLI can list failed events, inspect individual state/completion, and explicitly
reprepare incomplete failed/published events with matching replay counts. Replay
keeps event identity and cumulative attempts. Completion is derived separately
from the durable result, not publication. The command is one-shot; no scheduled
daemon or automatic API publication was introduced. Runtime UPDATE grants cover
only dispatch lifecycle columns, not event identity/tenant/Ticket keys.

### Local evidence

- Non-integration: 911 passed, 330 integration cases deselected.
- Schema: six passed; existing event/result predecessor-cycle preservation passed;
  Alembic reported no drift.
- PostgreSQL: 314 passed, ten Redis-only cases intentionally skipped.
- Ruff/format and Compose configuration validation passed.
- Real isolated Redis/Celery outage failed in 1.95 seconds with retained intent.
  After recovery, published was observed while completion was still false.
- A producer exited after actual broker acceptance before recording publication.
  Worker restart and real thirty-second lease expiration were followed by
  redispatch: another message, no extra durable result. Completed replay failed.

Recovery event: c0bb4f09-7755-4b1d-981f-dada9847984d.
Publish/record-gap event: 74b6a538-e98b-4532-a4c1-0bd2eba013ba.
The worker test used an existing image with current source mounted read-only, not
a newly rebuilt image. Existing Docker/DB targets were preserved; disposable test
containers were stopped and retained. No development or hosted data was changed.

See [dispatcher/recovery notes](../notes/celery/dispatcher-recovery.md) and the
product guide for explicit command/permission boundaries. Learner review is now
complete; publication and exact-head remote CI are the remaining closure steps.
Month 5 is not yet closed.


### Learner review — planned 28 November

The learner correctly explained that claim-token checks prevent an old dispatcher
from overwriting a replacement claim. They distinguished publication from
completion: a published task may still be queued or executing. They also explained
that explicit replay must retain event identity so the durable unique result can
deduplicate it; a fresh event ID would represent new work and could create a
second result. The review is complete. Token fencing protects database updates,
not an already delayed external send; worker idempotency remains necessary.


### Publication and remote verification — planned 28 November closure

OpsDesk commit `4dfd62850b71ebb1bbffb3580e4cad6381100f65` was published on the
Week 20 branch. All five exact-head workflows completed successfully:

- [Backend CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47322124028)
- [Frontend CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47322123813)
- [Docker CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47322123906)
- [PostgreSQL CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47322123878)
- [Redis CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47322123818)

The remote Docker job also verified image construction from the published source;
it does not replace the separate local real-worker recovery evidence. The planned
28 November technical and learner checkpoint is complete on 4 December. This
education publication records closure. No main merge, hosted deployment or resource
deletion occurred. Dedicated real-worker CI remains planned 29 November; Month 5
acceptance and handoff remain open.

## Planned 29 November — local Compose and trace exercise

At product commit `4dfd628`, a fresh isolated Compose project started with
separate database and broker volumes. With 2.2 GiB free on the host, this
exercise reused the local application image and mounted the current source and
migrations read-only. PostgreSQL became healthy, the migration exited
successfully at revision `b82026d00102`, the broker returned PONG, and the API
readiness endpoint returned ready.

A synthetic HTTP Ticket creation returned 201. Its response header matched the
API log request ID `11e37504-837c-403b-836d-c596042bf291`. The response's
Ticket ID (1) and organization identified pending event
`5d611367-0c83-4474-9efb-184c6b7e5d9d`. An explicit one-event dispatcher run
published it. The worker logged that event with task ID
`48a018e8-bc9e-4f29-b0fe-a64074791673`, and PostgreSQL contained exactly one
result for the event. The exercise linked the HTTP response to the outbox
through the Ticket.

### Dedicated Worker CI and downloaded diagnostics

Product commit `46a785d` added a push/PR workflow. The [Worker CI run](https://github.com/ozdemirr1/opsdesk/actions/runs/47324264606)
passed in 40 seconds. An in-process HTTP client used the normal Ticket route,
the dispatcher published through Redis, and a separate Celery prefork worker
committed one result in the guarded PostgreSQL test database.

The downloaded seven-day `worker-smoke-report` artifact contained the job step
outcomes, last workflow stage and two JSON reports. The successful report
linked event `af509e6c-d946-4587-8913-0e8e5ab6a1ba` to worker task
`9102535d-02c6-4181-9964-0ec90d8d78c4` and one result. A separate Ticket
on a queue without a worker produced zero results and a failing probe with
`stage=await_worker_result` and `error=completion_timeout`. The job checked
that expected failure explicitly. Upload runs with `always()` and uses a fixed
list of report files.

### Learner review and closure

Furkan matched the worker log's event ID to the report and verified that
PostgreSQL contained exactly one result for that event. For a completion
timeout, he would first check that the Celery worker is running and consumes
the same Redis queue to which the dispatcher published the message.

All six workflows passed at OpsDesk commit `46a785d`:
[Worker](https://github.com/ozdemirr1/opsdesk/actions/runs/47324264606),
[Backend](https://github.com/ozdemirr1/opsdesk/actions/runs/47324264324),
[Frontend](https://github.com/ozdemirr1/opsdesk/actions/runs/47324264714),
[Docker](https://github.com/ozdemirr1/opsdesk/actions/runs/47324264212),
[PostgreSQL](https://github.com/ozdemirr1/opsdesk/actions/runs/47324264168)
and [Redis](https://github.com/ozdemirr1/opsdesk/actions/runs/47324264379).
The planned 29 November checkpoint closed on 4 December 2026.

## Planned 30 November — first three acceptance checks

At OpsDesk commit `46a785d`, the learner confirmed that all six CI workflows
passed and checked both reports in the downloaded worker artifact. Delivery
produced one result, and the queue without a worker timed out with zero results.

After restarting the existing isolated Compose stack, the migration exited 0,
the broker answered PONG, and Ticket 1 retained one durable result for event
`5d611367-0c83-4474-9efb-184c6b7e5d9d`. The first readiness request received
an empty reply immediately after API startup. A subsequent request to the same
local binding returned HTTP 200 and `{"status":"ready"}`. This check reused
existing containers and volumes. Rebuilding and starting the documented stack
from the published source remains a separate acceptance item.

### Published-source rebuild, persistence and failed startup

On 4 December the acceptance exercise built the application image from a Git
archive of OpsDesk commit `46a785d` with the repository Dockerfile and lockfiles.
The Compose overrides assigned a distinct image tag and a free loopback HTTP
port. The project started with fresh PostgreSQL and broker volumes and ran the
packaged source and migrations. Migration reached `b82026d00102`. The API
served the React entry page and returned ready after querying PostgreSQL.

Ticket 1 returned HTTP 201 (request `f24bf8d6-e841-43af-896b-f07623d7183c`).
The one-shot dispatcher published event `aa97e153-bcf4-4bce-8ffc-2597140123be`.
Worker task `098fdbd5-0e5d-41a7-9975-072ea5b16732` logged that event and the
database held one simulation result. After a full Compose stop/start, the API
served the React page, readiness succeeded, the broker replied PONG, and the
same event still had one result.

A second isolated project used an incorrect migration password. Compose startup
failed, the migration exited 1, and the API and worker stayed in the created
state. Both acceptance projects were stopped with their volumes retained.
In the final review, Furkan traced the 201 response to the joint commit of the
Ticket and event. He explained how a dispatcher crash after publication allows
redelivery and how uniqueness of the result's event ID prevents a second
durable outcome. He chose migration logs for blocked API/worker startup and
worker health and queue subscription for a published event awaiting completion.

Week 20 and Month 5 acceptance closed on 4 December 2026.
See the [monthly report](../monthly-reports/month-05.md) and
[OpsDesk Week 20 PR](https://github.com/ozdemirr1/opsdesk/pull/54).
