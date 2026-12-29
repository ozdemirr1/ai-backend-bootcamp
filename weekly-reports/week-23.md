# Week 23 · Ticket analysis jobs and staff review

[Weekly plan](week-23-plan.md) · [OpsDesk PR #61](https://github.com/ozdemirr1/opsdesk/pull/61) · [Product commit a520600](https://github.com/ozdemirr1/opsdesk/commit/a520600392cd338d2eff4c7606e618a93bd8057c)

## 29 December 2026 · Session 1 (Monday exercise)

### Learning evidence

Furkan predicted the repeated stock updates and all four payment responses.
He changed the payment function to reject a different amount under the same
key. His output preserved the original 500 payment and two stored records.
He chose uniqueness across organization, user and key. The ticket identifies
the requested target, so changing it under an existing key conflicts.

Furkan designed the request, status and staff decision contracts. The server
derives the actor, loads ticket text and applies only a stored priority on
future acceptance. A completed analysis initially leaves a pending suggestion.
A later staff decision changes the review status independently.

He predicted all six transaction outcomes, including a lost response and a
split commit that left an order without an outbox entry. A PostgreSQL exercise
confirmed the predictions. After both flushes the writer saw two records and
another session saw neither. Commit made both visible and rollback left none.
Two independent foreign keys accepted a mismatched user and membership.
The combined foreign key rejected it with SQLSTATE 23503.

Furkan supplied the SQLAlchemy constraints and repository protocol, inspected
the generated SQL order and explained why two different keys can exceed a
quota even under a unique constraint. He predicted that the second writer
would wait for the organization lock before counting. The implementation
and final automated verification below were completed on his behalf.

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

Run the database suites sequentially with the [guarded test settings](https://github.com/ozdemirr1/opsdesk/blob/a520600392cd338d2eff4c7606e618a93bd8057c/docs/development.md#database-configuration-and-test-execution).
They require an empty disposable database and clear product test rows.

```sh
.venv/bin/python -m pytest -q -m "not integration"
.venv/bin/python scripts/ci/run_postgresql.py schema
.venv/bin/python scripts/ci/run_postgresql.py data
```

### Handoff

[Request identity and recovery notes](../notes/ai/analysis-request-idempotency.md)
explain the two races. The acceptance check covers durable admission.
No analysis worker, decision endpoint, dashboard flow, live model call or
deployment was exercised. The six held-out cases remain reserved for Week 24.

Next, publish only the job ID through Redis to a real Celery worker with a
fake provider. Compare a valid request with a queued request whose membership
is revoked before execution. Count provider calls separately from saved rows.
