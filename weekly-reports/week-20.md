# Week 20 report — Celery and reliable background work

Original roadmap dates: 24–30 November 2026. Actual implementation started on
29 November. This report records observed work, not completion of the full plan.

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
