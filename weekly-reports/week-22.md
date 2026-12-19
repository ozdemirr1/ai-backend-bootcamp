# Week 22 · Validated ticket suggestions

## 16 December 2026 · Monday exercise scheduled for 14 December

Furkan wrote two suggestions by hand using the five fields from Sunday's
draft. Both matched the expected category, priority and human-review flag in the
[v1 development cases](https://github.com/ozdemirr1/opsdesk/blob/9c53925/evals/ticket_summaries/v1.json).

| Case | Category | Priority | Extra review | Evidence |
| --- | --- | --- | --- | --- |
| TR-002 | `ticket_management` | `medium` | Yes | The Open view is empty. Clearing the filter brings records back. The number of affected users is unknown. |
| EN-001 | `ticket_management` | `urgent` | No | All 18 agents in one organization report a 500 when assigning or replying. Furkan tied the 25 minutes to the queue observation alone. |

Furkan kept filtering under `ticket_management`. The summary can preserve the
filter name, and a separate routing need has yet to be identified. A narrower
`ticket_filtering` label would overlap with the existing category.

### Closing review

The first TR-002 reason assumed the filter was broken. In a worked example,
all three tickets had other statuses, so a correct Open filter returned zero
rows. Furkan revised his reason to keep both unknowns explicit.

> The user reports that the list looks empty with the Open filter selected
> and that records reappear when the filter is cleared. Whether the unfiltered
> list contains any open tickets and how many users are affected remain unclear.

Furkan explained why `urgent` would pass the proposed priority check. It is
an allowed value, but TR-002 gives no evidence of a team-wide interruption.
He would compare the suggestion with the expected label and check each claim
in the reason against the ticket. A self-reported confidence of 0.99 cannot
supply missing evidence or establish a calibrated probability of correctness.

For EN-001, `needs_human_review: false` means the classification is clear.
Under the proposed contract, every suggestion starts as `pending`. An
authorized staff member must accept it before the priority can change.

### Offline verification

The [OpsDesk contract](https://github.com/ozdemirr1/opsdesk/commit/d107f1b)
documents five required fields and four categories. All eight example IDs
matched their category rows. From the local OpsDesk checkout,
`.venv/bin/python -B scripts/check_summary_cases.py` validated eight cases
and 16 source quotations. The three fixture tests passed with
`.venv/bin/python -B -m pytest -q -p no:cacheprovider tests/test_summary_cases.py`.

Monday's manual review is complete. Tuesday's exercise starts with the
[suggestion schema and validation tests](week-22-plan.md).

## 17–18 December 2026 · Tuesday exercise scheduled for 15 December

On 17 December, Furkan predicted all five refund validation outcomes and
the effect of removing strict mode. The local Pydantic 2.13.5 run confirmed
that the string `"true"` became a boolean only in the default mode. Five
spaces met a five-character minimum until whitespace trimming was enabled.
Both versions produced the same JSON Schema field definitions.

On 18 December, Furkan wrote the five-field `TicketSuggestion` model. He
explained how a default of `False` could hide a missing review flag and why
the model should reuse `TicketPriority`. The backend verifies the organization
and ticket and owns review status. Ticket lifecycle status is a separate concern.

### Local verification

The same TR-002 candidate went through `model_validate_json` with three
priority values. `super_urgent` raised `literal_error`. Both `urgent` and
`medium` passed validation. Only `medium` matched the development label.

The OpenAI Python SDK 3.66.0 sent a strict JSON Schema to an in-memory HTTP
transport. The test inspected the five required fields, both enums and the
ban on extra properties. The SDK parsed the synthetic reply into a trimmed
`TicketSuggestion`. A reply containing only spaces in the reason failed
local validation. This run used synthetic responses throughout.

From the OpsDesk checkout with Python 3.14.7, the two new modules passed
**23 tests**. The full non-integration run included those tests and reported
**960 passed, 330 deselected**. Ruff lint and format checks passed.

```sh
env -u OPENAI_API_KEY -u OPENAI_MODEL .venv/bin/python -B -m pytest -q -p no:cacheprovider tests/test_ticket_suggestion.py tests/test_openai_suggestion_provider.py
env -u OPENAI_API_KEY -u OPENAI_MODEL .venv/bin/python -B -m pytest -q -p no:cacheprovider -m 'not integration'
```

### Closing review · 18 December

Furkan independently ran both modules with `OPENAI_API_KEY` and `OPENAI_MODEL`
unset. His terminal reported **23 passed in 0.49s** on Python 3.14.7 and
pytest 9.1.1. He explained how `text_format=TicketSuggestion` supplies the
request schema and how `output_parsed` exposes a validated object. He used
the whitespace experiment to identify a local rule absent from the schema.

For TR-002, Furkan identified `super_urgent` as an invalid enum value and
`urgent` as a valid value with insufficient evidence. He would check the
label and the source facts to evaluate the latter. He also explained that
the synthetic replies exercise SDK integration. Measuring classification
quality requires actual model outputs on labeled cases.

A separate offline check with SDK 3.66.0 clarified when parsing can fail.

| Synthetic response | Observed SDK result |
| --- | --- |
| Completed, empty output | `output_parsed` was `None` |
| Incomplete, valid suggestion JSON | `output_parsed` contained a `TicketSuggestion` |
| Completed, invalid priority | `responses.parse()` raised `ValidationError` with `literal_error` |
| Incomplete, truncated JSON | `responses.parse()` raised `ValidationError` with `json_invalid` |

The adapter checks both completion and the parsed result. A parsing exception
can occur before either check runs. Tuesday's exercise is complete.
[OpsDesk schema, adapter and tests](https://github.com/ozdemirr1/opsdesk/commit/ff60895)

## 18 December 2026 · Wednesday exercise scheduled for 16 December

Furkan classified all five refund examples correctly. He chose manual review
for a refusal, token exhaustion, an invalid decision and a content-filter stop.
He explained why repeating the same request with the same token budget can
add latency and cost. A valid decision to request review counts as a successful
suggestion even when a staff member must make the final decision.

### Offline adapter experiment

With OpenAI Python SDK 3.66.0, `text_format=TicketSuggestion` kept the strict
request schema. Setting `parse_as=None` let the adapter inspect the stop reason
before calling `TicketSuggestion.model_validate_json`. In a five-request
simulation using an in-memory HTTP transport, only E returned a suggestion.

| Case | Synthetic OpsDesk response | Observed result |
| --- | --- | --- |
| A | Completed with a refusal | `SuggestionRefused` |
| B | JSON cut off at the output limit | `SuggestionTokenLimitExceeded` |
| C | Completed with priority `super_urgent` | `SuggestionInvalidOutput` |
| D | Valid JSON with an incomplete response due to content filtering | `SuggestionIncomplete` |
| E | Completed with valid JSON and `needs_human_review=true` | `TicketSuggestion` |

The focused suite passed **34 tests**. The non-integration run reported
**971 passed, 330 deselected**. Ruff lint and formatting checks passed.
The adapter exposes a fixed manual review message for each failure.

### Independent run and closing review

Furkan ran the selected adapter tests with Python 3.14.7 and pytest 9.1.1.
His terminal reported **9 passed, 7 deselected in 0.49s**.

```sh
env -u OPENAI_API_KEY -u OPENAI_MODEL .venv/bin/python -m pytest -v \
  tests/test_openai_suggestion_provider.py -k 'stop_reason or refusal or final_answer'
```

Furkan predicted both handler orders correctly. A separate run with the
OpsDesk exceptions printed `Incomplete response` when the parent class came
first and `Token limit exceeded` when the subclass came first. Python selects
the first matching handler, so the specific handler must come first to
preserve a distinct outcome for token exhaustion.

He explained why checking completion first preserves the cause of truncated
JSON and prevents valid-looking content from an incomplete response from
becoming a suggestion. In the closing three-case exercise, he selected only
the completed, validated suggestion with `needs_human_review=true` as eligible
for future storage. The incomplete response and refusal produced no suggestion.

Wednesday's exercise is complete. The next exercise covers the database
relationship between a suggestion, its ticket and its organization.
[OpsDesk adapter, exceptions and tests](https://github.com/ozdemirr1/opsdesk/commit/2766c40)

## 18 December 2026 · Thursday exercise scheduled for 17 December

Furkan predicted all six organization and ticket combinations correctly.
He identified the one mismatch that two independent foreign keys would allow.
He also explained why a pending suggestion preserves the ticket priority
and why a read still requires authorization and an organization-scoped query.

The exercise used temporary tables after verifying the guarded
`opsdesk_product_test` database and runner. Each insert ran in a savepoint.

| Case | Organization | Ticket | Separate foreign keys | Composite foreign key |
| --- | ---: | ---: | --- | --- |
| A | 10 | 101 | Accepted | Accepted |
| B | 10 | 103 | Accepted | Rejected (23503) |
| C | 20 | 103 | Accepted | Accepted |
| D | 20 | 999 | Rejected (23503) | Rejected (23503) |
| E | 30 | 101 | Rejected (23503) | Rejected (23503) |
| F | 10 | 102 | Accepted | Accepted |

Deleting the referenced parent ticket under `ON DELETE RESTRICT` raised
`RestrictViolation` (23001). After rollback, the temporary table lookup
returned null.

### Review metadata and migration

Furkan wrote a check that requires both reviewer and timestamp for accepted
and rejected rows and leaves both null while pending. He explained how unique
job IDs allow repeated analysis of a ticket and why missing token counts stay
null. The reviewer foreign key verifies the organization of the membership.
The service must still check the reviewer's current role and active status.

The guarded local test database started at `84c2f9a17d60`. The two existing
notification revisions brought it to `b82026d00102`. Alembic reported no
drift before generating the new revision. Revision `c92026d00103` added
`ticket_suggestions` and its ticket history index. PostgreSQL reported
19 columns, two composite foreign keys, a unique job ID and 11 checks.

The data tests exercised all 12 combinations of review status, reviewer
presence and timestamp presence. Only the three valid combinations passed
the check. PostgreSQL rejected mismatched tickets and reviewers (23503),
duplicate job IDs (23505) and inconsistent review fields (23514).
Two separate jobs could propose a priority for the same ticket. Its current
priority stayed medium after a pending urgent suggestion was inserted.

The following commands ran sequentially with the guarded local test settings.

```sh
.venv/bin/python scripts/ci/run_postgresql.py schema
.venv/bin/python scripts/ci/run_postgresql.py data
```

The schema suite passed **7 tests**, including a downgrade to the predecessor
and restoration to head. The data suite passed **342 tests** with **10**
isolated Redis tests skipped. Alembic reported no new upgrade operations.
The separate non-integration run passed **971 tests**. Ruff lint and format
checks passed.

### Independent migration review and closing exercise

Furkan ran the following commands and inspected the generated table, constraints,
index and version update. The migration history showed a single head at
`c92026d00103`, immediately after `b82026d00102`.

```sh
.venv/bin/python -m alembic heads
.venv/bin/python -m alembic history
.venv/bin/python -m alembic upgrade b82026d00102:c92026d00103 --sql
```

The last command printed SQL offline. The guarded schema run above verified
the applied migration. Furkan distinguished the source heads, the connected
database revision (`current`) and the changes Alembic can detect through
autogeneration (`check`). A query referencing an unmigrated column can fail
with `UndefinedColumn`.

Two follow-up experiments on the guarded database refined the closing answers.

- With a hypothetical null review status, the review expression returned
  unknown when the reviewer and timestamp were both absent or both present.
  It returned false when only one was present. The column's `NOT NULL`
  constraint closes the gap because a check accepts unknown.
- Two transactions attempted the same job UUID. PostgreSQL reported that
  the second writer was waiting for the first. Rolling back the first let the
  second insert succeed. Both transactions were rolled back and the synthetic
  rows were absent afterward. A separate test observed 23505 for a duplicate
  of a committed job. Furkan explained why this limits stored rows per job
  while duplicate provider calls can still incur costs.

Furkan separated backend authorization from database referential integrity.
Thursday's exercise is complete. Friday starts with the scoped repository
and transaction owner. [OpsDesk model, migration and tests](https://github.com/ozdemirr1/opsdesk/commit/178bd4d)

## 20 December 2026 · Friday exercise scheduled for 18 December

Furkan predicted all six transaction outcomes in the price proposal exercise.
He mapped the 19 storage fields to their sources, drafted the repository
protocol and explained seven authorization decisions. In the
[OpsDesk implementation](https://github.com/ozdemirr1/opsdesk/commit/b0ad790e6e3f0a60bdc06deb523180f64cade5fa),
the service owns commit and rollback. The repository flushes the insert and
checks active staff visibility in the same query as the organization, ticket
and suggestion IDs.

### What the PostgreSQL tests demonstrated

| Experiment | Observed result |
| --- | --- |
| Save an urgent suggestion with `needs_human_review=false` | A fresh session read a pending row with no reviewer or review time. The ticket remained medium and all its fields matched the original. |
| Change the ticket or organization in the read, use an outsider or revoke staff access | The query returned no suggestion. Revoked membership also prevented a subsequent save. |
| Change medium to high, then repeat with a change back to medium | Both saves raised `StaleSuggestionError`. No suggestion persisted. The intervening staff changes remained in place. |
| Raise an application error after flush and before commit | The writing transaction could see the inserted row. The service rolled back before session close. An independent session found no suggestion and an unchanged ticket. |
| Reuse a committed job UUID | PostgreSQL rejected the duplicate with 23505. The original suggestion survived and the same session could read it after rollback. |

### Independent run and closing review

Furkan ran the following command locally on macOS with Python 3.14.7.
All **13 tests passed** in 0.11 seconds.

```sh
env -u OPENAI_API_KEY -u OPENAI_MODEL .venv/bin/python -m pytest -v tests/test_ticket_suggestion_service.py
```

He identified the ABA problem in the return to medium. Here the priority
operation also changes `updated_at`, so the full ticket snapshot detects the
intervening update. The snapshot covers the ticket row. Comments are separate.
He explained why `prepare()` releases locks before the provider request and
why `save_pending()` rechecks access and ticket state after that gap.

The two failures exercise different rollback paths. SQLAlchemy rolls back
the database transaction on a failed flush. An explicit session rollback
restores the session for reuse. When application code fails after a successful
flush, the service rolls back the still-open transaction.

In his interview answer, Furkan kept model output separate from trusted
identifiers and review decisions. A false uncertainty flag grants no approval.
The job UUID limits stored suggestions per job. A worker and staff review
actions remain Week 23 work.

### Verification

```sh
env -u OPENAI_API_KEY -u OPENAI_MODEL .venv/bin/python -m pytest -q -m "not integration"
.venv/bin/python scripts/ci/run_postgresql.py data
```

The first run passed **984 tests**, including the 13 above. The guarded
`opsdesk_product_test` run passed **350 tests** and skipped **10** isolated
Redis tests. Alembic detected no new upgrade operations. Ruff lint and
format checks passed. A focused rerun of 85 tests also passed. These tests
used synthetic provider data. The caller supplied run metadata separately.

Saturday starts with the eight development cases. Add 22 cases and reserve
the final evaluation IDs before comparing prompts on the development split.
