# Bounded dispatcher and recovery

## Planned 28 November — implemented 4 December 2026

The learner reproduced broker outage and a crash after publish but before the
publication record in a small in-memory exercise. The final queue held two
messages for the same event and the simulated worker produced one result.
Published was explicitly observed before any completed result. This is conceptual
lab evidence, not proof of persistence or simultaneous worker behavior.

## Selected operating contract

The dispatcher publishes persisted event IDs to the broker; the worker executes
them. A run takes at most ten candidates and exits. It claims each candidate just
before publishing, rather than leasing a whole batch that may expire while waiting.
A random claim token and thirty-second lease identify temporary ownership.

PostgreSQL FOR UPDATE SKIP LOCKED skips another selector's locked rows. The claim
transaction commits before broker IO. Final updates are conditional on the same
event/token/attempt, claimed state and an unexpired lease; stale owners cannot
overwrite replacement claims. A token fences DB updates, not external sends.
Duplicate delivery remains possible and is handled by the unique durable result.

Each cycle allows at most three claimed dispatch attempts, including crashed
attempts. Temporary errors wait five seconds then ten seconds. Recognized permanent
errors fail immediately. An expired third claim becomes failed. Neither failed
rows nor successful results are silently removed.

A separate completed flag comes from notification_results. Published does not
establish completion; absence of a result does not prove a message was lost.
An operator may inspect and explicitly reprepare an incomplete failed/published
event using its UUID and expected replay_count. This resets the per-cycle budget
while retaining total_attempts and incrementing replay_count. Completed, pending,
claimed or stale-count replay requests are rejected. A worker may finish during
replay, so idempotency still matters. No fresh event ID is created for replay.

## Observed verification

- 911 non-integration tests passed; Ruff/format and Compose validation passed.
- Six schema tests passed, including predecessor upgrade/downgrade with an existing
  event and result preserved; no Alembic drift.
- 314 guarded PostgreSQL data tests passed, with ten Redis-only cases skipped.
- Concurrent claims were distinct; locked rows were skipped. Expired/old tokens
  could not finalize a replacement claim. Exhaustion, retry spacing, explicit
  replay, batch limits, failed listing and schema constraints were checked.
- Real isolated broker outage failed in 1.95 seconds and retained the event. Broker
  recovery allowed publication; completion remained false until the worker ran.
- A producer exited after real publish without updating the claim. After worker
  restart and real thirty-second lease expiry, redispatch produced a duplicate
  message but no extra result. Completed-event replay was rejected.

The real-worker check used an existing image with current source mounted read-only
and PYTHONPATH configured, avoiding another local image build under low disk space.
It is not a rebuilt-image or remote worker-CI claim. Test targets were only fresh
isolated opsdesk_product_test databases. Containers were stopped, not deleted;
existing development/hosted data was unchanged.

The dispatcher is an explicit one-shot command, not a scheduler. Dedicated real
worker CI is planned 29 November. Learner review is complete; publication and
exact-head remote verification are recorded in the Week 20 report.


## Learner review — planned 28 November

The learner correctly explained that claim-token checks prevent an old dispatcher
from overwriting a replacement claim. They distinguished publication from
completion: a published task may still be queued or executing. They also explained
that explicit replay must retain event identity so the durable unique result can
deduplicate it; a fresh event ID would represent new work and could create a
second result. The review is complete. Token fencing protects database updates,
not an already delayed external send; worker idempotency remains necessary.
