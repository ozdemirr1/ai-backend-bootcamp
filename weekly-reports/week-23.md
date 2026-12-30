# Week 23 · Ticket analysis jobs and staff review

[Weekly plan](week-23-plan.md) · [OpsDesk PR #61](https://github.com/ozdemirr1/opsdesk/pull/61) · [Product commit a520600](https://github.com/ozdemirr1/opsdesk/commit/a520600392cd338d2eff4c7606e618a93bd8057c)

## 29 December 2026 · Session 1 (Monday exercise)

### How I handled repeated requests

I wanted to know what happens if OpsDesk accepts an analysis request but the
client never receives the response. I started by predicting the stock updates
and all four payment responses. In the payment exercise, reusing the same key
with a different amount silently returned the old payment. I changed the
function to reject that request. When I retried with 900, the original
payment stayed at 500 and the record count stayed at two.

I applied the same rule to OpsDesk. I scoped the key to the organization and
user. I left the ticket ID out of the unique constraint so that reusing a key
on another ticket raises a conflict. A new key still lets me request another
analysis of the same ticket.

I drafted the contracts for requesting analysis, checking its status and
reviewing a suggestion. The backend identifies the user and loads the ticket.
I kept job completion separate from staff approval. A new suggestion starts
as `pending`. When I add acceptance, the backend will apply the priority
stored in the suggestion.

### What the transaction tests showed me

My predictions matched all six PostgreSQL scenarios. The split commit showed
why the job and outbox entry belong in one transaction. Once the order had
committed, rolling back the outbox insert left the order without a dispatch
record. In the single transaction, the writer could see both rows after
flush while a second session saw neither. Commit made both visible to the
second session. Rollback left both tables empty.

I also learned why two independent foreign keys can accept a user paired
with someone else's membership. I wrote a composite foreign key covering
the organization, membership and user. PostgreSQL rejected the mismatched
combination with SQLSTATE `23503`. I checked the generated SQL to confirm
that Alembic creates the matching unique constraint before the jobs table.

When I drafted the repository protocol, I considered two users competing
for the last quota slot. Their keys differ, so both inserts could pass the
uniqueness check. I predicted that locking the organization before counting
would make the second request wait and then see the first committed job.

### Implementation and results

The [request service](https://github.com/ozdemirr1/opsdesk/blob/a520600392cd338d2eff4c7606e618a93bd8057c/src/opsdesk/tickets/analysis.py)
checks access before looking up a repeat. Only new work requires an eligible
ticket and available quota. One PostgreSQL statement counts the user's and
organization's jobs over the same rolling hour. Configurable defaults are
5 per user in the organization and 20 across the organization.

| Check | Observed outcome |
| --- | --- |
| Before the first HTTP response | A separate session saw the queued job and its pending outbox record before 202 reached the client. |
| Replay after recreating the FastAPI app | Same job ID, new diagnostic request ID, one job and one outbox record. |
| Two concurrent requests with one key | PostgreSQL reported the second writer waiting. Both received 202 for the same job. |
| Two users competing for the last slot | With the organization limit set to one, the first received 202 and the second 429. Only one pair committed. |
| Wrong target or lost access | Key reuse on another visible ticket returned 409. Removal or demotion blocked replay and scoped reads. |
| Controlled failure after both flushes | The API returned a safe 500. A fresh reader found zero jobs and zero outbox records. |
| Status and review | Synthetic running, failed and completed rows exercised polling. A later GET reflected a seeded review change. |

Local macOS verification used Python 3.14.7 and PostgreSQL on the guarded
`opsdesk_product_test` target at Alembic revision `d12026d00104`.
Ruff lint and formatting passed. The non-integration suite passed 1,020 tests.
The separate migration suite passed 8 tests. The data suite passed 399 tests
and skipped 10 isolated Redis tests. These totals include the new 27 storage,
12 HTTP/repository and 11 service/configuration cases. Alembic found no drift.

To reproduce these results, I need the [guarded test settings](https://github.com/ozdemirr1/opsdesk/blob/a520600392cd338d2eff4c7606e618a93bd8057c/docs/development.md#database-configuration-and-test-execution)
and an empty disposable database. The database suites clear test rows and
must run one at a time.

```sh
.venv/bin/python -m pytest -q -m "not integration"
.venv/bin/python scripts/ci/run_postgresql.py schema
.venv/bin/python scripts/ci/run_postgresql.py data
```

### What I’ll test next

My [request identity and recovery notes](../notes/ai/analysis-request-idempotency.md)
cover both races. The tests confirmed my main requirement. A separate session
could read both records before HTTP 202 reached the client. Worker delivery,
staff decisions and the dashboard flow still need testing. This session
included no live model calls or deployment. I’m keeping the six held-out
cases for Week 24.

Next I’ll send only the job ID through Redis to a real Celery worker using
a fake provider. I’ll compare an authorized request with one where I revoke
membership while the job is queued. I expect zero provider calls for the
second job, so I’ll count calls separately from saved suggestions.

## 30 December 2026 · Session 2 (Tuesday exercise)

[OpsDesk 46eb8b6](https://github.com/ozdemirr1/opsdesk/commit/46eb8b6cfd8b0b567173f6d62af281a307d6f3cb) · [Delivery test](https://github.com/ozdemirr1/opsdesk/blob/46eb8b6/tests/integration/test_analysis_delivery.py) · [Transaction tests](https://github.com/ozdemirr1/opsdesk/blob/46eb8b6/tests/integration/test_analysis_worker.py)

### When I check access

I chose to send just the job UUID. A role copied into a message can go
stale while the message waits. I expected revoking membership at that
point to prevent the provider call. I also expected a different outcome
if I moved the same change inside the call. The request could already
have incurred a cost, but I could still prevent the suggestion from being saved.

I split the worker into [two short transactions](../notes/ai/analysis-worker-transactions.md).
The first checks current access and commits the running state. The second
checks access and the ticket snapshot again before committing the pending
suggestion and the completed job together. I kept the provider call outside
both transactions so another session could still change membership.

### What I observed

The dispatcher published two UUIDs to Redis. A separate Celery process
consumed them. I counted fake calls by task ID and checked the saved rows
in a new PostgreSQL session. Both outbox rows showed `published`.

| Condition | Job outcome | Fake calls | Pending suggestions | Ticket priority |
| --- | --- | ---: | ---: | --- |
| Active agent | completed | 1 | 1 | medium |
| Membership removed after publication, before execution | failed / access_denied | 0 | 0 | medium |

The authorized job proposed urgent priority. The status API returned
`pending`. The former member received 404 for the job status URL.

In a separate PostgreSQL test, I changed the timing of revocation. A second
session saw `running` and acquired the job and membership locks with
`NOWAIT` during the fake call. The result was one call, zero suggestions
and a failed job with `access_denied`. A changed ticket timestamp alone
also invalidated a response. An injected error after the suggestion flush
rolled back the insert. A fresh session saw `internal_error` and no proposal.

Ruff lint and formatting passed. The offline suite passed 1,024 tests.
The guarded `opsdesk_product_test` data suite passed 424 tests, including
the [Redis delivery check](https://github.com/ozdemirr1/opsdesk/blob/46eb8b6/docs/background-jobs.md#analysis-delivery-test).
Ten tests for a separate Redis lab were skipped locally. Alembic found no
schema drift. I used a fake provider throughout. No live model call or
deployment took place.

### Closing review

I explained why I commit `running` before the provider call. A separate
reader can see the claim, and the worker releases its locks before waiting
for the response. Revoking membership during that wait can prevent a write
even though the call has already happened. Splitting the final commit could
leave a pending suggestion attached to an unfinished job or a completed
job without a suggestion.

I traced a hypothetical crash after the provider replied and before the
worker saved the result. I expect the job to stay `running` with no
suggestion. If the message arrives again, the current worker returns
`skipped` because it only claims queued jobs. A recovery policy that
reopens the job could trigger a second paid call. `UNIQUE(job_id)`
limits stored suggestions, so I need a separate call counter. I still
need to test this failure window.

### Next experiment

I’ll deliver the same completed job again, then try two consumers at once.
I’ll compare the provider call count with the suggestion count and revisit
the 14–16 hour estimate before adding more recovery scenarios.
