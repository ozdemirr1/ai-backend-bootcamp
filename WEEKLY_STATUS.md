# Weekly Status

## Current checkpoint — Week 23 session 2 · 30 December 2026

The [session report](weekly-reports/week-23.md#30-december-2026--session-2-tuesday-exercise)
records the dispatcher, Redis and real Celery worker check in
[OpsDesk 46eb8b6](https://github.com/ozdemirr1/opsdesk/commit/46eb8b6cfd8b0b567173f6d62af281a307d6f3cb).
Revocation while queued prevented the fake provider call. Revocation during
the call prevented persistence. Both tickets kept their priorities. Worker
delivery is test-only. No deployment or paid provider call took place.

The [closing review](weekly-reports/week-23.md#closing-review) covers all
four questions. The crash after a provider reply is a prediction. The
existing worker skips a running job and has no automatic recovery for it.

Resume with [session 3](weekly-reports/week-23-plan.md) on the existing
`feature/week-23-ticket-ai-jobs` branches. Predict and measure provider
calls and stored suggestions for a completed job delivered again, then for
two concurrent deliveries. Reassess the 14–16 hour budget using actual
time spent. Assign dates to any deferred expiry, interruption, transient
failure and uncertain outcome tests. Keep V1 and reserve the six held-out
cases for Week 24.

[Bootcamp PR #26](https://github.com/ozdemirr1/ai-backend-bootcamp/pull/26)
still targets the branch of draft PR #25. Check its base after #25 merges.
Keep [OpsDesk PR #61](https://github.com/ozdemirr1/opsdesk/pull/61) open.
Merging requires a separate request.

## Previous checkpoint — Week 23 session 1 completed on 29 December 2026

The [session report](weekly-reports/week-23.md) records the request contract,
quota race and rollback checks. [OpsDesk PR #61](https://github.com/ozdemirr1/opsdesk/pull/61)
contains the job and outbox migration, admission service, POST and status GET
at `a520600`. A fresh session saw both rows before 202. A retry reused the job.
New requests remain queued until analysis delivery is connected.

Resume with [Week 23 session 2](weekly-reports/week-23-plan.md) on the existing
`feature/week-23-ticket-ai-jobs` branches. Send only the job ID via the
dispatcher and Redis to a real Celery worker. Recheck current access and use
a fake provider outside the transaction. Verify zero calls after membership
loss. Track calls and stored suggestions separately. Keep V1 and reserve the
six held-out cases. Reassess the weekly estimate at session 3.

Bootcamp PR #25 was still a draft at session close. Week 23 branches from
its head so the new review can isolate this session. Check the PR base after
the Week 22 merge. Merging requires a separate request.

## Previous checkpoint — Week 22 learning review completed on 28 December 2026

The [Sunday demonstration](weekly-reports/week-22.md#predictions-and-integration-evidence)
passed all ten scenarios with the real SDK, simulated HTTP replies and
PostgreSQL. Valid suggestions stayed pending. Invalid output produced no
row, and a post-flush error rolled back. Every ticket kept its priority.
See [OpsDesk PR #59](https://github.com/ozdemirr1/opsdesk/pull/59).

Furkan completed the [six closing questions](weekly-reports/week-22.md#final-review-and-handoff)
and sketched analysis jobs and staff decisions separately. All reported
OpsDesk checks passed at `3ba6dd9`. OpsDesk PR #59 and [Bootcamp PR #25](https://github.com/ozdemirr1/ai-backend-bootcamp/pull/25)
were open drafts at this checkpoint. Confirm the merge status before
branching from main.

Start [Week 23 Monday](weekly-reports/week-23-plan.md) with a small example
of a repeated request. Design the analysis request, status and decision
contracts, including access checks and quotas. Show what must survive a
restart after HTTP 202 by reading the job and outbox record from a new
session. Test a repeated request ID. Later, count provider calls separately
from saved suggestions. Keep the six held-out cases reserved for Week 24.

## Previous checkpoint — Week 22 Saturday exercise completed on 25 December 2026

Furkan ran both prompts on the same 24 development tickets. All 48 responses
passed validation. Six held-out tickets remain reserved. V2 caught all six
urgent cases but lost accuracy on category and human review. The product
still defaults to V1. See the [Week 22 report](weekly-reports/week-22.md)
and [OpsDesk comparison](https://github.com/ozdemirr1/opsdesk/commit/e016378cf78a8033f411721fdfd7429f960e6407).

Furkan recommended developing V3 on development cases before a final
evaluation. He proposed language and sentence checks after reviewing EN-005
and TR-010. V3 remains a proposal.

Resume the 20 December Sunday exercise in the [Week 22 plan](weekly-reports/week-22-plan.md).
Show one pending suggestion under the correct organization and ticket and one
invalid model output rejected before storage. Verify the ticket priority in
both paths. Sketch job states separately from review states. Staff decisions
remain Week 23 work.

## Previous checkpoint — Week 22 Friday exercise completed on 20 December 2026

Furkan reproduced 13 service tests and explained the priority change from
medium to high and back, renewed access checks and rollback after a flush.
The [Week 22 report](weekly-reports/week-22.md) links the
[OpsDesk service and tests](https://github.com/ozdemirr1/opsdesk/commit/b0ad790e6e3f0a60bdc06deb523180f64cade5fa).
The pending suggestion left the ticket unchanged.

Resume with the 19 December Saturday exercise in the [Week 22 plan](weekly-reports/week-22-plan.md).
Review the eight development cases in OpsDesk's `evals/ticket_summaries/v1.json`.
Add 22 labeled cases for a total of 30 across six primary groups. Assign
development and held-out IDs before comparing the two prompts. Compare only
the development cases and record both improvements and regressions.

## Previous checkpoint — Week 22 Thursday exercise completed on 18 December 2026

Furkan reviewed the generated SQL and explained the review check, job
uniqueness and organization boundaries. The guarded test database reached
`c92026d00103`. See the [Week 22 report](weekly-reports/week-22.md) and
[OpsDesk migration and tests](https://github.com/ozdemirr1/opsdesk/commit/178bd4d).

Resume with the 18 December exercise in the [Week 22 plan](weekly-reports/week-22-plan.md).
Use the synchronous repository and service to store a pending suggestion.
Read it by organization and ticket, reject access across organizations,
force a write failure and verify rollback and the original ticket priority.

## Previous checkpoint — Week 22 Wednesday exercise completed on 18 December 2026

Furkan reproduced nine selected adapter tests and explained exception order,
stop reasons and which outputs qualify for storage. The
[Week 22 report](weekly-reports/week-22.md) records the five offline cases and
the [OpsDesk failure handling changes](https://github.com/ozdemirr1/opsdesk/commit/2766c40).

Resume with the 17 December exercise in the [Week 22 plan](weekly-reports/week-22-plan.md).
Design the suggestion table and Alembic migration. Verify the ticket and
organization relationship by attempting a mismatched write on the guarded
`opsdesk_product_test` database. Record the migration and schema check results.

## Previous checkpoint — Week 22 Tuesday exercise completed on 18 December 2026

Furkan wrote the suggestion schema and reproduced all 23 focused tests offline.
He explained why an allowed priority can lack evidence. The
[Week 22 report](weekly-reports/week-22.md) records the SDK parsing experiment
and the [OpsDesk implementation](https://github.com/ozdemirr1/opsdesk/commit/ff60895).

Resume with the 16 December exercise in the [Week 22 plan](weekly-reports/week-22-plan.md).
Distinguish refusal, incomplete output, token-limit truncation and validation
failure. A truncated response can raise during parsing before the adapter
can inspect its status. Exercise these paths offline, verify zero successful
suggestions and explain when to retry or request manual review.

## Previous checkpoint — Week 22 Monday exercise completed on 16 December 2026

Furkan labeled TR-002 and EN-001, corrected an unsupported filter diagnosis
and explained why a valid priority can lack evidence. The
[Week 22 report](weekly-reports/week-22.md) links the
[OpsDesk suggestion contract](https://github.com/ozdemirr1/opsdesk/commit/d107f1b)
and records the offline checks.

Resume with the 15 December exercise in the [Week 22 plan](weekly-reports/week-22-plan.md).
Define the Pydantic schema for Responses API Structured Outputs. Test an
unknown field, overlong text and an invalid priority. Compare that failure
with an allowed `urgent` suggestion for TR-002 and check the evidence.

## Previous checkpoint — Week 21 learning closed on 13 December 2026

Furkan reproduced the successful retry and exhausted retry without an API key,
explained the provider boundary and drafted a five-field suggestion for TR-002.
The [Week 21 report](weekly-reports/week-21.md) records his run, the separate
26-test Sunday verification and the single live measurement from 9 December.
Product evidence is on [OpsDesk PR #58](https://github.com/ozdemirr1/opsdesk/pull/58).

Week 22 starts on 14 December. Use the [Week 22 plan](weekly-reports/week-22-plan.md)
in the next weekly working chat. Compare two cases, settle the category
vocabulary and distinguish an invalid priority from an allowed priority with
insufficient evidence.

## Previous checkpoint — Week 21 Saturday exercise completed on 11 December 2026

Eight synthetic development cases and their source quotations passed the first
offline check. Furkan identified a fabricated spam-folder claim in the EN-004
manual review. See the [Week 21 report](weekly-reports/week-21.md).
Sunday starts with reproducing one success and one failure without an API key,
sketching the provider boundary and drafting the Week 22 field list.

## Previous checkpoint — Week 21 Friday exercise completed on 10 December 2026

Furkan completed the offline retry-count and safe-message review. The
[Week 21 report](weekly-reports/week-21.md) records the failure cases, the
six-attempt simulation and the product change in [OpsDesk PR #58](https://github.com/ozdemirr1/opsdesk/pull/58).
Saturday starts with eight synthetic Turkish and English tickets spanning
routine, urgent and ambiguous cases. Label expected facts before inspecting
outputs, run the first Python check and identify one invented detail by hand.

## Previous checkpoint — Week 21 Thursday exercise completed on 9 December 2026

Furkan ran one live summary on a minimized synthetic ticket. The response
completed in 3,108 ms with 49 input and 28 output tokens. His review found
that the Turkish sentence preserved both attempts and the symptom after sign-in
without adding a cause. The [Week 21 report](weekly-reports/week-21.md) links
the product commit and records the input, output, model and cost estimate.
Friday starts with timeout, transient error, quota and configuration simulations.
Predict the retry policy and call count before exercising each failure offline.

## Previous checkpoint — Week 21 Wednesday exercise completed on 8 December 2026

The OpsDesk summary service and Responses adapter passed offline verification.
Furkan ran the eight original tests and explained provider substitution and the
limits of simulated output. The final local suite included two further cases
for empty configuration values. See the [Week 21 report](weekly-reports/week-21.md)
and [OpsDesk PR #58](https://github.com/ozdemirr1/opsdesk/pull/58).
Thursday starts with data minimization, sensitive-field removal, timeout,
storage and retention review. One budgeted synthetic call is planned to
measure usage and duration.

## Previous checkpoint — Week 21 Tuesday exercise completed on 7 December 2026

Furkan compared synthetic inputs by hand, removed the submission channel and
explained why his one-sentence summary still held. He chose a 64-token cap for
the request draft and identified the response fields that would confirm a
token-limit interruption. See the [Week 21 report](weekly-reports/week-21.md).
Wednesday starts with the OpsDesk provider interface and a service test using
a fake provider without an API key. Live measurements remain pending.

## Previous checkpoint — Week 21 Monday learning, 7 December 2026

Furkan completed Monday's manual exercises on next-token prediction and
context. He explained how shortening the input changes the evidence available
for a ticket summary. The [Week 21 report](weekly-reports/week-21.md) records
his calculations and review. Tuesday starts with developer instructions,
ticket text and supporting context. Provider implementation and evaluation
remain scheduled later in the week.

## Previous checkpoint — Month 6 plan prepared, 6 December 2026

The [Month 6 plan](monthly-plans/month-06.md) sets out Weeks 21–24 for
OpsDesk AI assistance. The proposed first session is [Week 21, day 1](weekly-reports/week-21-plan.md).
Implementation, learner exercises and model evaluation are pending.

## Previous checkpoint — Month 5 closed, 4 December 2026

Furkan completed the independent architecture and failure-diagnosis review.
The [monthly report](monthly-reports/month-05.md) records the verified
development environment, CI evidence and outstanding hosting work.

## Previous checkpoint — planned 30 November technical acceptance

The published OpsDesk image source was rebuilt and started in a fresh Compose
project. The worker completed one event and its result survived restart. A failed
migration blocked both API and worker startup. Independent learner review and PR
closure remain open. See the [Month 5 evidence and handoff](monthly-reports/month-05.md).

## Previous checkpoint — 4 December 2026: planned 29 November work closed

The full local Compose trace and the dedicated Worker CI run both completed.
The downloaded artifact records one durable result for a consumed event and a
completion timeout for an event on a queue without a worker. All six OpsDesk
workflows passed at `46a785d`. The learner explained how to verify completion
and where to start diagnosing a timeout. Month 5 acceptance is next.
See the [Week 20 report](weekly-reports/week-20.md).

## Previous checkpoint — 4 December 2026: planned 28 November work closed

Bounded dispatch, expiring/token-fenced claims and explicit replay are implemented.
Local evidence: 911 non-integration tests, six schema tests and 314 PostgreSQL
tests (ten Redis-only skips), plus real broker-outage and publish/record-gap recovery
across worker restart. The run used current source mounted into an existing image.
Ruff/format and Compose validation passed. Learner review is complete. Product
commit `4dfd628` is published and all five exact-head workflows passed, including
the remote image build. Dedicated worker CI remains planned 29 November.
See the [Week 20 report](weekly-reports/week-20.md).

## Previous checkpoint — 4 December 2026: planned 27 November work closed

Ticket creation now stages its notification event in the same database transaction.
Local checks passed: 891 non-integration tests, five schema tests and 298 PostgreSQL
tests; ten Redis cases were intentionally skipped in the DB suite. Event-write
failure rolls back the new Ticket, and the request path does not publish to Redis.
Learner end-of-day review is complete. Product commit `a4a0aa0` is published,
and all five exact-head CI workflows passed. Dispatcher and recovery remain
the next planned 28 November slice. See the [Week 20 report](weekly-reports/week-20.md).

## Previous checkpoint — 4 December 2026: planned 26 November work closed

Durable notification events and one committed simulation outcome per event are
implemented in OpsDesk `68fdc2c`; documentation head is `fe45b26`.
Learner identity/restart assessment passed.
Local evidence: 891 non-integration tests, five schema tests, 295 PostgreSQL tests,
Docker build and real-worker duplicate processing across restart. Ten Redis-only
tests were skipped in the DB suite. All five exact-head remote CI workflows passed
at `fe45b26`; verified on 4 December after resuming the interrupted session.
Ticket/outbox integration remains the planned 27 November slice; no hosted release
or exactly-once external email is claimed. See the [Week 20 report](weekly-reports/week-20.md).

## Previous checkpoint — 30 November 2026: planned 25 November work closed

Learner retry/backoff/jitter exercise and explanation passed. OpsDesk now includes
an opt-in, production-blocked failure lab and a prefork worker with time limits.
Real worker checks observed transient recovery, permanent failure, three-retry
exhaustion, soft/hard timeout and successful work in a replacement child. Local
regressions: 883 passed; Ruff, format and Docker build passed. No durable task
outcome, idempotency or outbox is claimed. Final learner review is complete:
hard termination does not undo side effects, and broker and task timeouts protect
different stages. Product `2b0a58d` is published on the Week 20 branch and all five
exact-head workflows passed. This documentation checkpoint records the learning
closure; no main merge or hosted deployment occurred. Real worker integration
remains local evidence, distinct from existing remote CI checks.
See the [Week 20 report](weekly-reports/week-20.md).

## Previous checkpoint — 29 November 2026: planned 24 November learning complete

The learner completed the isolated Celery producer/broker/worker lab and explained
why task ID creation does not prove execution. OpsDesk now has a manual simulation
task plus separate Compose broker/worker services. Local checks: 13 focused tests,
867 non-integration tests, Ruff/format, Docker build and a real queued-message
worker smoke run passed. No DB or Ticket creation integration was introduced.

See the [Week 20 report](weekly-reports/week-20.md) for evidence and limitations.
Final learner review is complete, including broker-loss/replay and least-privilege
boundaries. Remote CI is tracked separately from local evidence. Nothing was
deleted; no live deployment or hosted Redis enablement occurred. Remaining Week 20
reliability slices keep their original order.

## Previous checkpoint — 28 November 2026: Week 20 plan prepared

Week 19 product PR #53 merged as `2fbe552`; education PR #19 merged as `3c3051a`.
All five product workflows passed at the merge commit. The next uncompleted
learning slice is planned 24 November. Completing the 23 November checkpoint on
28 November gives a five-calendar-day lag; it is not a measured effort deficit.

The [Week 20 plan](weekly-reports/week-20-plan.md) is expanded in English on
`feature/week-20-celery-reliable-jobs`, preserving the original 24–30 November
sequence and Month 5 boundaries. All seven learning slices remain. At one slice
per day beginning today, 4 December is an illustrative completion date, not an
approved rebaseline. No Celery implementation, product branch or new deployment
was introduced by preparing the plan. Hosted availability remains unresolved.

The plan also maps the original background-job/email-simulation/AI-queue brief to
bounded deliverables, includes Linux/networking review, and defines Month 5
closure gates and evidence-dependent CV wording. AI implementation, real email,
session redesign and a separate React container are not added to this scope.

## Previous checkpoint — 28 November 2026: planned 23 November acceptance review

Both Week 19 branches were synchronized with GitHub before documentation edits;
each was seven commits ahead of its own main. Product `c0d08f0` passed Backend,
Frontend, Docker, PostgreSQL and Redis CI. The acceptance review mapped scoped
authorization, cache behavior, post-commit invalidation, races and limiter failure
boundaries to unit/API and isolated integration tests. Product documentation now
describes the verified Redis CI recovery rather than planned work.

The [Week 19 report](weekly-reports/week-19.md) records exact-head evidence and its
limits. Final weekly learner review is recorded, including the correction that
invalidation is best-effort and TTL is not a commit-relative freshness guarantee.
Documentation was published. Product PR #53 merged normally as `2fbe552` after
all five push and PR workflows passed at `de66cc2`. Education PR #19 carries
this final publication record for normal merge. Week 19 learning is complete.
Hosted deployment is not verified: the linked Railway project had no active
deployment and its readiness address returned 404 before the product merge.
No hosted Redis enablement or provider reconfiguration was performed.
Unrelated LinkedIn assets remain outside this checkpoint.

## Previous checkpoint — 27 November 2026: planned 22 November work closed

Isolated Redis CI and downloadable JUnit artifacts are verified. Deliberate wrong-
port commit `aad1c10` produced 10 fixture errors while preserving its artifact;
recovery `c0d08f0` restored the service port and all 10 Redis tests passed.
Dependency cache/artifact/application cache and broker-isolation concepts are
recorded in [CI notes](notes/ci/cache-artifacts.md). Learner review is complete. This documentation checkpoint records
the planned 22 November closure. No main merge or live change.

## Previous checkpoint — 24 November 2026: planned 21 November work closed

Default-disabled atomic login/register limiting is implemented in OpsDesk. Local
checks passed: 853 non-integration regressions, expanded 26-case limiter suite,
10 real Redis checks and 288 guarded PostgreSQL tests with no schema drift.
429/Retry-After, fail-closed 503, scope, expiry and proxy-spoofing boundaries are
covered. Learner review is complete; product commit `d19e502` publishes this
checkpoint on the Week 19 branch. Remote CI is tracked separately; Redis CI is
still planned 22 November work. No live enablement or main merge.
See the [Week 19 report](weekly-reports/week-19.md#24-november--planned-21-november-atomic-authentication-limiter).

## Previous checkpoint — 24 November 2026: planned 20 November policy reviewed

The sequential limiter lab and learner review passed. Login/register thresholds,
IP scope, proxy trust and 429/Retry-After/503 behavior are recorded in the
[Redis notes](notes/redis/cache-and-rate-limiting.md#24-november--planned-20-november-limiter-contract).
This is a written contract, not implemented enforcement. Original daily scope is
unchanged; atomic implementation and concurrent tests remain planned 21 November
work. The planned 20 November learning checkpoint is closed; this documentation
checkpoint records the agreed contract and learner evidence.

## Previous checkpoint — 21 November 2026: planned 19 November work closed

Generation-based post-commit invalidation and learner review are complete.
Local evidence: 828 non-integration tests, 288 PostgreSQL tests and 3 real Redis
tests passed. Product commit `44374f0` was published on the Week 19 feature branch.
Redis invalidation is best-effort; TTL is not a commit-relative freshness bound.
Cache remains disabled by default; no main merge or deployment. Remote CI is
tracked separately. Limiter and Redis CI remain subsequent work. See the
[Week 19 report](weekly-reports/week-19.md#learner-review-and-publication--21-november).

## Previous checkpoint — 19 November 2026: planned 18 November work closed

Planned 18 November Redis work now has learner lab evidence and default-disabled
Ticket statistics cache-aside. Fresh local checks: 821 backend non-integration;
287 PostgreSQL data plus 2 Redis checks passed, with no Alembic drift. Current
access precedes cache reads. Learner review completed; product `99bd2c2` was
pushed and all four exact-head CI workflows passed. Real Redis checks remain local
opt-in evidence. Invalidation/races, limiter and Redis CI remain pending. No main
merge, deployment or live enablement. See [Week 19](weekly-reports/week-19.md).

## Earlier checkpoint — 17 November 2026: uncached statistics verified locally

Week 19 adds authorized Ticket status counts without Redis. Backend checks passed
808 non-integration tests; guarded PostgreSQL data checks passed 286 tests and
Alembic found no schema drift. See [Week 19 evidence](weekly-reports/week-19.md).
Product `7c9661c` is pushed and all four exact-head CI workflows passed.
Learner closure remains pending; no PR merge or deployment occurred.

## Earlier checkpoint — 16 November 2026: Week 18 merged and published

Bootcamp PRs #16 and #17 merged normally; main reached 6f233b8. OpsDesk PR #52
merged normally as 4cc7bbe; all four merge-head CI workflows passed and Q03 #25
was closed. Railway deployment 8549a60b-13cc-4c5e-88b2-097021de8175 succeeded
for that source. Public HTTPS live/ready, unauthenticated-profile rejection and
frontend asset checks passed. Full browser/recovery/audit checks were not repeated.
See [Week 18 release evidence](weekly-reports/week-18.md). Week 19 is ready as a
plan; no Redis product feature has been implemented. Retained resources and
unrelated LinkedIn assets were preserved.

## Earlier checkpoint — 16 November 2026: Week 18 review

Week 18 learning and bounded local/CI acceptance have been reviewed against the
recorded evidence. All four product workflows at ec645a4 were rechecked successful
on GitHub; no tests were rerun today. Issue #25 remains open and no product PR is
open. Normal PR/merge and live-release review remain pending, distinct from the
learning closure. Week 19 (17–23 November) planning is updated; implementation has
not started. See [weekly review](weekly-reports/week-18.md) and
[next-week plan](weekly-reports/week-19-plan.md). No resources were deleted.

## Earlier checkpoint — 15 November 2026: combined learning closure

Learner stop/start and separate restore snapshots match (one Ticket and Comment,
sequence state included). Restore target retained; no source overwrite or deletion.
CI wrong-port failure617d175 and recovery80f62a0 verified; all five recovery workflows
passed. Product ec645a4 adds independently passed read-only Compose acceptance and
seven focused safety tests. See Week18 report for boundaries and run evidence.
Learner review completed for persistence/restore, needs/network isolation and proxy
trust boundaries. Planned 13–15 November learning slices are closed within their
recorded scope. All four workflows at ec645a4 passed. Weekly review and Q03/PR
acceptance remain open. Local temporary backup is not off-device disaster recovery.
No deployment or merge occurred.

## Earlier checkpoint — 13 November 2026: PostgreSQL CI verified

OpsDesk implementation 72ee274 passed separate guarded schema (5) and data (281)
CI suites, with needs ordering and no Alembic drift. Backend 783 tests / 286
deselected, frontend and Docker CI passed at that head. Initial bootstrap failure
and recovery are recorded in weekly-reports/week-18.md and the PostgreSQL CI note.
Product evidence docs pushed as f52a790; no merge/deployment or issue closure.
Learner review and Week 18 persistence/restore/acceptance remain open.

## Earlier checkpoint — 12 November 2026: readiness/timeout learning closed

Week 18 Compose role/migration implementation was pushed as OpsDesk c18775c;
its backend/frontend/Docker CI passed at the 11 November checkpoint. Today's
learner-run experiments verified delayed startup ordering, local DB outage
live 200 / ready 503, recovery to ready 200 without API restart, missing-config
exit 1 / normal-config exit 0, and two connection timeouts (2.07s, 2.09s; total
5.15s including a one-second interval). End-of-session retry/idempotency reasoning
is recorded in [Week 18](weekly-reports/week-18.md) and the
[Compose note](notes/docker/compose-networking.md).

The 10–12 November learning slices are complete within their recorded scope.
No new product retry code, deployment, destructive test or deletion occurred in
this closure. Next: planned 13 November GitHub Actions PostgreSQL service-container
and guarded schema/data CI learning. Week 18 acceptance remains open.

## Earlier checkpoint — 11 November 2026: Week 17 deployed

With explicit learner approval, OpsDesk PR #51 merged normally as `7dfed5a`.
Railway deployment `7baedb6e-ae13-4903-b00a-d35eb23781a3` succeeded with the
Dockerfile builder, direct installed Uvicorn/Alembic commands and port 8080.
Public HTTPS liveness/readiness/static assets passed. A synthetic account passed
registration, login and authenticated profile/organization reads; it is retained.
No data was deleted and no destructive tests ran. Merge-head backend/frontend/
Docker CI all passed. See the dated [Week 17 release evidence](weekly-reports/week-17.md).

Week 17 release gate is closed. Bootcamp PR #15 had already merged as `d7f7211`.
Week 18 preparation remains ready; Compose implementation has not started.

## Earlier checkpoint — 10 November 2026: Week 17 review and Week 18 preparation

Planned 9 November tasks verified today: independent cached build and isolated
runtime smoke passed, including missing config, non-root, static files, live 200,
expected ready 503 and SIGTERM exit 0 in 0.374s. Reusable smoke script and product
instructions added. Prior product head 5f6f291 passed all three CI workflows.
Current product head 2cda8fb passed all three push and PR workflows. Technical
Week 17 evidence is complete with documented limits. OpsDesk draft PR #51 and
bootcamp PR #15 hold the reviewable changes; product merge/release is not claimed.
Railway follows main, so product merge requires a concrete release decision.

Week 18 preparation reviewed current migration/test guards and selected isolated
Compose service/config boundaries. Existing test guard remains exact; separate
Compose migration target must be implemented/tested. No Compose services, volumes
or databases were created. See [Week 18 plan](weekly-reports/week-18-plan.md) and
[preparation report](weekly-reports/week-18.md). Preserve unrelated LinkedIn assets.

## Earlier checkpoint — 9 November 2026: planned 8 November learning closure

The learner pushed exit-code failure/recovery commits 2c59021 and d9eb142.
GitHub job metadata confirms the failed step skipped its successor, then all
three steps passed after correction. Separate backend/frontend workflows passed
on both commits. Evidence is in notes/ci/github-actions-foundations.md and the
Week 17 report.

Subsequent Docker CI evidence: a35af07 build passed; f294911 deliberately failed
on missing COPY source /frontend/dist-missing after frontend build succeeded;
67500f2 restored the path and passed Docker, backend and frontend CI. Verified
GitHub runs/logs are recorded in the CI note. Planned 8 November technical
exercises are complete. Final learner explanation supplied; review clarified
workflow versus job names and build-only CI limits. Product documentation updated.
The planned 8 November slice is closed on 9 November; documentation commit/push
follows. Week 17 review/PR/handoff remains open, not automatically completed by CI.

## Earlier checkpoint — 9 November 2026: multi-stage verification

The scheduled 7 November scope continued on 9 November, earlier than the
previously stated intention to resume on 10 November. Learner evidence confirms
the small multi-stage/non-root exercises and the OpsDesk Node build/Python runtime
image. UID/GID 10001, selected image exclusions, Node/npm absence, denied /app
writes, static-file HTTP 200, liveness 200, unavailable-DB readiness 503 and
controlled missing-frontend failure passed. SIGTERM exited 0 in 0.478 seconds.
Unchanged rebuild used cached layers. Ruff passed (141 formatted files), backend
740 passed/286 deselected in 9.71 seconds, frontend 356 passed in 16.62 seconds,
frontend lint clean. Evidence came from learner terminal output, not independent
reruns. Product documentation updated; final learner explanation supplied and
reviewed, closing the planned 7 November learning slice on 9 November.
Commit/push follows this closure. GitHub Actions learning/Docker CI has not been
completed. No browser/container DB persistence or new deployment is claimed.

Docker API had stalled; after the learner rebooted the Mac, direct checks
confirmed Engine 28.5.1 answered and existing containers remained listed. No
deletion/reset was performed. Disk free rose to 7.6 GiB after reboot, then 5.5 GiB
before the runtime checks. Historical no-space log matches do not prove root cause.

## Earlier checkpoint — 9 November 2026: basic product image learning closure

Continuing the scheduled 6 November task on the actual date of 9 November.
The learner created the product branch `feature/week-17-docker-foundation` and
the initial single-stage Dockerfile plus allowlist .dockerignore. Actual local
file review confirmed the intended content and valid whitespace/continuations;
the files are included in this closure. Learner build output confirms a successful
`opsdesk:week17-basic` image build with exit 0, Python 3.14.7 and 31 installed
runtime packages. Network-disabled import checks passed (pytest absent), and
default startup without config failed as expected on missing JWT secret with
exit 1. Learner's isolated runtime check then passed: PID 1 startup, liveness
200, expected unavailable-DB readiness 503, and SIGTERM shutdown in 0.456 seconds
with exit 0. No successful real-DB readiness or persistence is claimed.

Host disk initially had only 513 MiB available. After the learner's restart/cleanup
pause, a fresh check showed about 2.4 GiB. Docker Desktop was opened and Engine
28.5.1 responded. No agent cleanup or volume deletion was performed. Capacity
remains constrained: the latest check showed 442 MiB free. Scoped image-filesystem
exclusion checks passed; full layer-secret scanning is not claimed. Local regression
passed on learner evidence: Ruff clean, 141 files formatted, 740 tests passed and
286 deselected in 9.98 seconds. Product Docker documentation, README and dated
project status now describe the verified scope. Final learner review was supplied
and corrected for the limited health-check and image-secret evidence. The planned
6 November learning slice is closed on 9 November; commit/push is authorized.
The learner plans to continue the 7–8 November scope on 10 November, subject to
learning checks and disk capacity, without treating those tasks as completed.
Multi-stage/frontend, non-root and Docker CI remain later
work. See the [Week 17 report](weekly-reports/week-17.md).

## Earlier checkpoint — 6 November 2026: systems-plan continuation

The 4 November closure was pushed as `c908860`. Continuing the remaining
5 November learning scope on the actual date of 6 November: the product venv
(Darwin/Python 3.14.7/FastAPI present) and base container
(Linux/Python 3.14.10/FastAPI absent) comparison passed on learner evidence.
A Docker version probe initially timed out; subsequent client/server and tiny
container checks succeeded. Root cause/recovery action are not established.
TLS/HTTPS experiments also passed on learner output: verified public TLS 1.3 and
HTTP/2 200, plus a local HTTP/TLS mismatch (curl 35 and server malformed-request
logs). The example server was stopped. Final review was supplied and corrected:
container isolation is not absolute, base-image contents are not standard-library
only, and -k cannot fix HTTPS sent to a plain-HTTP server. No independent revised
answer is claimed. The 5 November systems session is closed on 6 November.
No product image implementation or new product test run
is claimed; see the [Week 17 report](weekly-reports/week-17.md).

## Earlier checkpoint — 6 November 2026: 4 November learning closure

The learner supplied the final review for the 4 November session and requested
closure without another experiment. Image/source snapshots, rebuilds and command
defaults; build-context exclusion/cache recovery; HTTP/connection/exit-code
distinctions; port conflict/name resolution; and bounded shutdown behavior have
learner-supplied exercise evidence. The final explanation was accepted with
clarifications about bind-mount reload and configured access logging.

The 4 November work is closed; Week 17 remains in progress. This is not evidence
of work on 5 November or completion of the scheduled 6 November product image.
OpsDesk remains unchanged; no product Dockerfile, new CI job, product test run
or deployment is claimed. GitHub Actions foundations still require full teaching.
Next session resumes the weekly prerequisites before a bounded basic product image.
See the [Week 17 closure](weekly-reports/week-17.md#6-november--review-and-closure-of-the-4-november-session).

## Earlier checkpoint — 4 November 2026

Month 05's main working conversation has begun. Week 17's repository/build/CI
and local Docker baseline is inspected; product implementation has not started.
After fetching both origins, bootcamp main matched `8e2408a` and OpsDesk main
matched `f8f42be`. Existing untracked LinkedIn assets were preserved.

Docker Desktop was started and Engine 28.5.1 now responds as Linux/ARM64;
Compose v2.40.2 is available. About 5 GiB host disk space remains, so image-build
capacity needs attention. No product tests or deployment ran.
The first container exercise succeeded in learner-supplied terminal evidence:
Linux, PID 1, retained logs and Exited (0), matching the accepted prediction.
Controlled failure diagnosis and recovery also passed on learner-supplied output
(RuntimeError/exit 1 → corrected command/exit 0). The learner removed the two
failure/recovery containers only. A later minimal custom learning image,
`week17-python-demo:v1`, built and ran successfully with `/app` and exit 0 in
learner-supplied output. No OpsDesk product image has been built.
HTTP exercises verified port forwarding, wrong-port connection failure and
HTTP status versus curl exit code (including `--fail`). The learner stopped the
HTTP container and investigated Exited (137): a three-second SIGTERM stop took
3.235 seconds with exit 137/OOM false; SIGINT took 0.250 seconds with exit 0 and
an explicit shutdown log. The comparison supports timeout escalation; the
container is now stopped. This is not an OpsDesk SIGTERM acceptance result.
See the [Week 17 report](weekly-reports/week-17.md)
and [Docker foundations](notes/docker/docker-foundations.md).

## Earlier checkpoint — 3 November 2026

Month 05 scope and Week 17–20 plans are prepared, not implemented. GitHub Actions fundamentals, incremental examples and
independent failure diagnosis are included; existing test counts do not replace learning. Follow the
[monthly plan](monthly-plans/month-05.md). Celery is selected; existing CI will be
extended with Docker build and isolated integration checks. Product #19/#24 were
closed with evidence; #25 is targeted in Week 18. Other product backlog and the
Month 04 operational follow-ups remain visible; no broad completion claim.

Month 05 starts on **4 November 2026**; planned closure is 30 November.
Continue in a new month-scoped conversation using the
[Month 05 handoff](monthly-plans/month-05-handoff.md).

## Earlier checkpoint — 2 November 2026, release evidence and handoff

Month 04 UI/integration is delivered through OpsDesk PR #49 (`8a633d0`). The
documentation follow-up PR #50 (`f8f42be`) passed main CI, deployed successfully
and passed post-deploy health/root checks. Hosted
persistence, scoped access, isolated backup/restore and prior-runtime read checks
are recorded. Fresh PostgreSQL results: 281 data tests and 5 schema tests; no drift.
The [Month 04 review](monthly-reports/month-04.md) contains two learner answers,
schedule variance and the Month 05 handoff. Personal reflection remains open.

This closes the technical evidence package, not all operational acceptance gates:
hosted-export recovery, abuse controls, provider audit/current usage and development
dependency maintenance remain explicit follow-ups before broader demo exposure.
See the [Week 16 closure](weekly-reports/week-16.md#2-november--recovery-release-records-and-month-04-review).

## Earlier checkpoint — 2 November 2026, two acceptance checks completed

The deployed OpsDesk source `8a633d0` passed the hosted create-Ticket, Comment,
priority and logout/relogin persistence walkthrough. A real release defect was
fixed: the runtime database role lacked SELECT/INSERT on Comments; narrow table
and identity-sequence grants restored the flow without a code redeploy.

Customer/staff and two-Organization acceptance passed against the guarded local
product test database: 98 focused PostgreSQL tests, 88 focused frontend tests,
plus a real browser/API fixture walkthrough. Invalid sessions and late-response
cleanup are covered by the frontend tests; hosted role mutation was not performed.
See the [dated evidence](weekly-reports/week-16.md#2-november--live-flow-and-authorization-acceptance).

These results close the two requested checks, not all Month 04 gates. Operational
recovery, publication/documentation cleanup and the retrospective remain open.

## Earlier checkpoint — 1 November 2026, Saturday 31 October tasks completed

Ticket creation, safe POST handling and success/detail navigation are implemented.
The remaining Saturday work adds actionable empty states, distinct loading/error
surfaces, page/filter recovery, accessible validation feedback and keyboard focus
handling. Closed empty Tickets no longer invite comments. Pagination has named
navigation landmarks.

Frontend: **356 tests / 17 files**, build and lint passed on 1 November. Browser
checks at 1280/700/320 CSS pixels and keyboard/error recovery passed in an isolated
synthetic-response harness. The combined create/detail/comment/priority/logout
UI test uses real adapters with synthetic HTTP responses; no fresh PostgreSQL or
hosted walkthrough is claimed. Backend evidence remains dated 30 October (740
non-integration, 281 data) and 28 October (5 schema).

Friday's package is committed as product `19dfaff`. Saturday's implementation and
this continuation remain uncommitted. No new GitHub/CI or Railway action was taken.
Sunday's final persistence/cross-identity regression, PR/CI, deployment/smoke,
operational recovery and Month 04 retrospective gates remain open. Existing
development-dependency audit findings still require their separate review.

## Earlier checkpoint — 29 October 2026, Comment API tasks 1–3

Comment service authorization, GET/POST routes, content validation, rollback and
real PostgreSQL contention tests are implemented locally in OpsDesk. Fresh results:
702 backend non-integration and 237 PostgreSQL data tests passed; Ruff passed.
Schema/frontend checks retain their 28 October results. No commit/push/deployment
was performed for this increment; CommentForm/list and priority work remain open.
See the [task evidence](weekly-reports/week-16.md#29-october--comment-service-and-api-tasks-13).

## Earlier checkpoint — 29 October 2026, closing the 28 October release

[OpsDesk PR #47](https://github.com/ozdemirr1/opsdesk/pull/47) and
[bootcamp PR #11](https://github.com/ozdemirr1/ai-backend-bootcamp/pull/11) merged
normally. Product runtime `2013248` passed both CI workflows and deployed on
Railway from `main`; its pre-deploy migrated the hosted schema to `84c2f9a17d60`.
The last verified development schema is still `31be9023cfb2`.

Hosted browser smoke on 29 October passed register, login, workspace creation and
selection, real Ticket list/detail, combined search/status filter, session check,
private-detail reload/login return and logout. Anonymous root shows Login; private
API requests without a token return 401. Two synthetic Tickets were created by API
because Ticket creation UI is not implemented. No existing data was deleted.

28 October test evidence remains: 234 frontend tests, build/lint; 589 backend
non-integration, 204 PostgreSQL data and 5 schema tests; Ruff passed. This closure
adds hosted smoke, not a new run of all suites. See the
[release record](weekly-reports/week-16.md#29-october--release-verification-closing-the-28-october-work).

The 28 October publication/check gate is closed. Comment service/API/form,
cooperating locks, role mutations and the full Month 04 UI/learning gates remain.
No separate daily report was introduced.

## Earlier checkpoint — 27 October 2026, Tuesday close

Tuesday tasks 4–6 are complete as local implementation and automated verification.
The Workspaces screen lists current memberships, displays Organization-specific
roles and supports creation with a name-only request. Protected hash addresses
cover the directory, real Ticket dashboard and Ticket detail. Anonymous entry
shows Login at the intended internal address; successful login resumes it. Reload
clears the in-memory session and requires login again. Unknown/external/unsafe
paths never become redirect destinations.

The private dashboard uses the real validated HTTP adapters, server title/status
filters, total counts and pagination. The public mock dashboard remains separate.
Changing Organization resets private filters/detail/results. Session-scoped keys,
loader identity and effect cleanup prevent old responses from reappearing after
scope change, logout or a newer query, even when fetch ignores cancellation.
401 clears the session; 403 removes inaccessible workspace context; missing details
show a safe unavailable state; network/malformed responses offer retry without
turning into empty success. Organization creation is never automatically retried.

Fresh frontend verification: 233 tests / 12 files, build and lint passed.
The in-app browser confirmed signed-out direct-route/reload protection. Actual
PostgreSQL browser integration and hosted deployment remain separate checks.
Changes are local and uncommitted; the public Railway preview is unchanged.

Navigation refinement: Workspaces is hidden before login and after sign-out.
Normal login opens the directory; guarded deep links keep their intended route.

## Earlier checkpoint — 27 October 2026, tasks 1–3

Tuesday tasks 1–3 are complete locally: backend read coverage review,
Organization/session flow design, and validated Organization/Ticket HTTP adapters.
The dashboard still uses labelled mocks; protected routes, Organization screens
and real Ticket loading remain the next increment. No deployment was performed.

Fresh checks: 77 focused backend query/service/API tests passed; 209 frontend
tests across 11 files passed with one worker, plus build and lint. The 178
PostgreSQL integration results are from 26 October, not a new run. The API layer
has 68 new cases for malformed data, scope, pagination, query encoding, errors
and cancellation. No new dependency, migration or browser token storage was added.

See the [flow design](notes/react/ticket-search-filter.md#organization-and-session-flow--27-october-2026) and [Week 16 report](weekly-reports/week-16.md).

## Previous checkpoint — 26 October 2026

Week 16, Month 04; 26 October–1 November. Monday tasks 1–6 are complete locally:
baseline/access/search contract, scoped Ticket list/detail implementation, new
tests and Railway usage review. See the [Week 16 report](weekly-reports/week-16.md).

Final backend checks: 583 non-integration tests passed / 181 deselected; 178
PostgreSQL data tests passed on guarded local `opsdesk_product_test`; Ruff lint
and format passed. The three schema tests were not rerun (no migration change).
Frontend is unchanged: today's earlier 141-test/10-file one-worker run, lint and
build passed after an initial ENOSPC failure. Disk capacity remains a limitation.

Railway Usage in Chrome: $0.54 current usage, $4.46 remaining, 22 days; two services
online. No paid upgrade or deployment/settings change was made. The public preview
continues to use mock Tickets. GET reads are published and normally merged through
[OpsDesk PR #46](https://github.com/ozdemirr1/opsdesk/pull/46) at `fff4e47`.
Backend and frontend PR CI passed at source `a28cff2`. The new reads are not
deployed; Railway metadata still identifies `255f937` on the Week 15 branch.
Next: the Tuesday read-integration checkpoint, including hosted collation and
frontend runtime guards.

The 25 October intensive plan was published through normally merged bootcamp
PR #9 and OpsDesk PR #45. Current Week 16 product code is in PR #46; this bootcamp update records its evidence.

## Previous checkpoint — 25 October 2026

Week 15, Month 04; 19–25 October. Railway deployment recovered on 25 October. The
learner reports the latest live interface works. Keep the existing provider;
the conditional 26 October Azure migration is no longer needed for this blocker.
No Azure provisioning or paid upgrade is authorized by this checkpoint.

## Product and verification

- Product branch: `feature/week-15-railway-preview`; source head `255f937`.
- [Week 15 product PR #43](https://github.com/ozdemirr1/opsdesk/pull/43) merged normally at `122c052` on 25 October after both PR CI workflows passed.
  Daily commits are preserved; do not delete the branch while Railway uses it
  as its source. Merge-commit [Backend CI](https://github.com/ozdemirr1/opsdesk/actions/runs/40193369253)
  and [Frontend CI](https://github.com/ozdemirr1/opsdesk/actions/runs/40193369467)
  passed. At the PR #43 checkpoint, `origin/main` and the deployed feature head
  had identical file trees. Later documentation-only changes do not change the
  deployed runtime source.
- Exact-head [Frontend CI](https://github.com/ozdemirr1/opsdesk/actions/runs/40129941595)
  and [Backend CI](https://github.com/ozdemirr1/opsdesk/actions/runs/40129941691)
  passed, rechecked on 25 October. Backend CI covers Ruff and non-integration
  pytest; it does not run PostgreSQL integration/schema tests.
- Last local frontend verification on 24 October: 141 tests across ten files,
  TypeScript/Vite build and ESLint passed. No product code changed on Sunday.
  Historical backend count: 506 passed / 160 deselected on 19 October;
  this is not a fresh Sunday test run.
- Railway deployment `e7aa38ac-cb26-46f1-937a-e044241a8405`, created
  25 October at 15:19:33 Europe/Istanbul, succeeded. Deployment metadata identifies
  source commit `255f9374a6506e1e50dfec0181f39c0b93fec2f4`.
- Independent public checks on 25 October: `/health/live` returned 200 with
  `{"status":"ok"}`; `/health/ready` returned 200 with `{"status":"ready"}`.
  Readiness checks database connectivity, not every permission or identity flow.
- [Live preview](https://opsdesk-production-448f.up.railway.app/): same-origin
  React/FastAPI plus persistent PostgreSQL. Registration/login/session operations
  use the API; access tokens remain in memory. The learner confirmed current live
  behavior, but today's duplicate/wrong-password/reload cases were not separately
  documented or independently retested.

## What is complete and what is still missing

The mock dashboard has a table, readable badges, combined title/status filters,
clear/count/empty states and a detail card below the table. Session termination
reset behavior is tested. The Ticket display adapter has four unit tests; it is
not wired to HTTP and does not validate unknown JSON.

Real Ticket list/detail endpoints and their database authorization tests are still
missing. Organization selection, protected real-data screens, pagination and stale
request handling must precede claiming real Ticket integration. Comments,
role-dependent mutations and the full UI pass remain open. The original complete
frontend MVP is not yet delivered.

The learner reported credential rotation on 23 October. Recovery does not prove
there was no incident exposure. Audit review, public negative/reload evidence,
abuse controls, current trial usage/stop-export procedure and isolated restore/
rollback evidence remain open; do not mark them complete from green health checks.

## Next work

Follow the [Week 16 plan](weekly-reports/week-16-plan.md), starting 26 October:
the learner approved an intensive 26 October–1 November calendar on 25 October,
with 42 focused hours and up to 8 contingency hours. Required deliveries are
scoped Ticket reads/search, real Organization/list/detail integration and protected
routes, persisted comments, a role-aware priority operation, and the full original
Tailwind/responsive/sidebar/empty-state/toast/modal/accessibility package.
Feature tests, release verification and the monthly learning handoff are included.
Assignment, membership administration and the full status workflow remain separate
backend backlog; completing the priority subset does not close all of F12.
Tuesday/Friday checkpoints re-estimate remaining work; no unfinished Month 04
requirement is silently removed. This is planned work, not completion evidence.
Docker/Redis stay in Month 05; AI stays in Month 06.

Sunday's learning review is in the [Week 15 report](weekly-reports/week-15.md).
The [deployment notes](notes/deployment/opsdesk-railway-preview.md) preserve the
incident and recovery evidence. Earlier status history is retained in the
[status archive](weekly-reports/archive/status-before-2026-10-19-preview.md).

The weekly bootcamp documentation is collected in
[PR #7](https://github.com/ozdemirr1/ai-backend-bootcamp/pull/7), including the
Sunday package `a5e1915` and the Week 16 plan.

The subsequent documentation consistency correction is collected in
[bootcamp PR #8](https://github.com/ozdemirr1/ai-backend-bootcamp/pull/8) and
[OpsDesk PR #44](https://github.com/ozdemirr1/opsdesk/pull/44). It aligns README
entry points, historical status boundaries and the carry-over ledger; no runtime
behavior or Railway source-branch setting changes. GitHub shows their publication
and merge state; the Week 15 report records the documentation checks.
