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

## 25 December 2026 · Saturday exercise scheduled for 19 December

### Dataset and scoring

The [OpsDesk comparison](https://github.com/ozdemirr1/opsdesk/commit/e016378cf78a8033f411721fdfd7429f960e6407)
preserved eight original cases and added 22. The checker found 75 verbatim
source quotations. The split was fixed before prompt comparison. Each language
has 12 development cases and three reserved cases.

| Split | Routine | Critical | Ambiguous | Long | Misleading | Language | Total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Development | 9 | 4 | 4 | 2 | 4 | 1 | 24 |
| Held-out | 1 | 1 | 1 | 1 | 1 | 1 | 6 |

Furkan labeled examples, separated unsupported claims from evidence and
implemented priority scoring. In his eight-case exercise, coverage was 7/8,
accuracy 4/8 and urgent precision and recall both 2/3. He explained why
missing predictions count against accuracy and why precision is undefined
when there are no positive predictions. With two missing urgent predictions,
recall is zero.

Furkan reproduced the preview and 15 initial offline tests on macOS with
Python 3.14.7. A scripted SDK test kept priority accuracy at 10/24 by fixing
EN-001 and breaking TR-001. He explained the different costs of these errors.
After adding local measurement and review support, 62 focused tests and the
full 1,009-test non-integration suite passed. Ruff checks passed.

```sh
.venv/bin/python scripts/check_summary_cases.py evals/ticket_summaries/v2.json
.venv/bin/python scripts/evaluate_suggestions.py
env -u OPENAI_API_KEY -u OPENAI_MODEL .venv/bin/python -m pytest -q tests/test_suggestion_evaluation.py
```

### Live development comparison

Furkan ran the following command once with credentials supplied locally.
Both versions returned `gpt-5.4-mini-2026-03-17` for all 24 tickets. The
runner used a 1,024-token output limit and zero SDK retries. It sent only
ticket text as case input. The six held-out cases received no requests.

```sh
OPENAI_MODEL=gpt-5.4-mini .venv/bin/python scripts/evaluate_suggestions.py --live --max-calls 48 --save-local
```

| Measure | V1 | V2 |
| --- | ---: | ---: |
| Valid responses | 24/24 | 24/24 |
| Priority | 19/24 (79.17%) | 21/24 (87.50%) |
| Category | 23/24 (95.83%) | 22/24 (91.67%) |
| Human-review flag | 21/24 (87.50%) | 19/24 (79.17%) |
| All three labels correct together | 15/24 | 16/24 |
| Urgent precision | 5/5 (100%) | 6/7 (85.71%) |
| Urgent recall | 5/6 (83.33%) | 6/6 (100%) |
| Mean request and validation time | 1,415.6 ms | 1,345.7 ms |
| p95 request and validation time | 3,172 ms | 1,723 ms |
| Input / output tokens | 6,384 / 2,896 | 8,160 / 3,288 |
| Estimated total cost | $0.017820 | $0.020916 |

The six expected urgent cases include EN-009 and EN-011 from other scenario
groups. All 48 attempts had usage data and zero cached input tokens. Using
the [GPT-5.4 mini standard text prices](https://developers.openai.com/api/docs/models/gpt-5.4-mini)
checked on 25 December 2026 ($0.75 per million input tokens and $4.50 per
million output tokens), the estimated total was $0.038736. The estimate
per ticket rose from $0.0007425 to $0.0008715, up 17.37%. Billing may differ.
The nearest-rank p95 is the 23rd ordered observation out of 24. Each ticket
ran once per prompt with V1 first, so the lower V2 latency needs replication.

### Changes and manual review

- **Priority.** V2 fixed TR-003 (high to urgent), TR-009 (high to medium)
  and EN-010 (medium to low). It raised EN-005 from high to urgent. The only
  agent on duty was blocked. Colleagues could sign in but were off duty.
  This boundary case deserves review before changing the priority rubric.
  TR-001 and TR-004 remained medium against low labels.
- **Category.** TR-006 regressed from account preferences to ticket management.
  TR-010 changed from ticket management to notifications. Both missed the
  active signature preference request.
- **Review.** V2 added unnecessary review flags to EN-001 and TR-004.
  Both versions missed the review flag on TR-002 and added it on EN-005
  and TR-007.
- **Four paired text samples.** On EN-005, V2 returned Spanish text for an
  English ticket. On TR-010, V2 spent most of the summary on resolved history
  and ended mid-word at 500 characters. Its response passed validation and
  reported 222 output tokens. Both versions preserved the outage evidence on
  EN-011 and the unclicked action and Turkish interface labels on EN-012.

The measured priority gain makes V2 a candidate for further development.
V1 remains the product default. The final evaluation stays separate until
the model, prompt and dataset are frozen. Local responses remain outside Git.

### Saturday closing review

Furkan recommended keeping V1 as the default while developing a V3 candidate.
V2 detected all six urgent tickets, but only one additional ticket matched
all three labels. He weighed the category and review regressions, the two
text defects and the 17.37% higher estimated cost per ticket. He reserved
the held-out cases for the final evaluation. No V3 run or deployment took place.

He proposed the following checks for the next development iteration.

- **TR-010.** The adapter checks completion before Pydantic validates the
  five fields. A 500-character string can pass validation and end mid-word.
  The cause of that ending is unknown. Ask for two or three short sentences
  and flag possible truncation for inspection. A length or punctuation
  warning alone cannot establish a defect.
- **EN-005 and EN-012.** Check the summary and reason separately against
  the expected language. Include Spanish or an unknown-language outcome
  so the detector can identify an unexpected language. Mask known UI labels
  only for language detection and check their spelling in the original output.
  Route uncertain detections to manual review and report their count.

The local timing records show why repeated comparisons matter. V2 was
faster on 14 of 24 paired tickets. TR-010 took 3,172 ms on V1 and 1,438 ms
on V2. As a sensitivity check, omitting this pair alone would change the
means to 1,339.3 and 1,341.7 ms respectively. The published figures above
include all 24 pairs. The timings cannot identify a queueing delay. Furkan
proposed repeated measurements with randomized prompt order within pairs.

The final evaluation test file passed all 18 tests locally after the
measurement changes. Saturday's exercise is complete.

## 28 December 2026 · Sunday exercise scheduled for 20 December

[OpsDesk PR #59](https://github.com/ozdemirr1/opsdesk/pull/59) ·
[Workflow and integration tests](https://github.com/ozdemirr1/opsdesk/commit/3ba6dd9fd7a6f9ef272b931e6f759742f3e5dd3f) ·
[Suggestion contract and review policy](https://github.com/ozdemirr1/opsdesk/blob/3ba6dd9fd7a6f9ef272b931e6f759742f3e5dd3f/docs/ticket-suggestions.md)

### Predictions and integration evidence

Furkan predicted the write outcome, review state and final ticket priority
correctly for all ten cases. He distinguished a provider refusal from a
staff rejection and explained why access checks must precede the request.

The local run used the Responses SDK with synthetic HTTP replies and a real
PostgreSQL database. The HTTP handler verified that the writer had released
its transaction. A fresh session checked the stored suggestion and compared
the tickets with their original values before fixture cleanup. Each case
ran in isolation. Counts below are per case.

| Case | Mock requests | Suggestions flushed | Suggestions committed | Result | Ticket priority |
| --- | ---: | ---: | ---: | --- | --- |
| A | 1 | 1 | 1 | Pending, urgent proposed, review flag false | medium |
| B | 1 | 1 | 1 | Pending, high proposed, review flag true | medium |
| C | 1 | 0 | 0 | Invalid priority rejected by the adapter | medium |
| D, E, F | 0 | 0 | 0 | Customer, external actor or inactive membership denied | medium |
| G | 0 | 0 | 0 | Closed ticket blocked | low |
| H | 1 | 0 | 0 | Provider refused | medium |
| I | 1 | 1 | 0 | Application error after flush, successful rollback | medium |
| J | 1 | 1 | 1 | Pending in the second organization, low proposed | high |

In A, B and J the review time and reviewer stayed null. Authorized staff
could retrieve the suggestion under its organization and ticket. A user
from the other organization received no suggestion. Every ticket retained
its priority, status and update timestamp.

Run these commands from OpsDesk with the restricted test role and the
disposable local `opsdesk_product_test` database configured. The data suite
clears test tables. Run it alone.

```sh
env -u OPENAI_API_KEY -u OPENAI_MODEL PYTEST_ADDOPTS="-vv -s -k test_suggestion_workflow" .venv/bin/python scripts/ci/run_postgresql.py data
env -u OPENAI_API_KEY -u OPENAI_MODEL .venv/bin/pytest -p no:cacheprovider -q -m "not integration" --tb=short
env -u OPENAI_API_KEY -u OPENAI_MODEL .venv/bin/python scripts/ci/run_postgresql.py data
```

The focused run passed 10 tests. The full PostgreSQL data suite included
those cases and reported 360 passed and 10 skipped. The non-integration
suite passed 1,009 tests. Alembic reported no new upgrade operations at
`c92026d00103`. The run made zero live provider calls.

### Job and review lifecycles proposed for Week 23

Furkan drew two separate state diagrams. The synchronous workflow above
ends at pending storage. These sketches describe how a future worker and
staff review should behave.

**Analysis job**

```text
queued ──▶ running ──▶ completed
               │
               └──▶ failed
```

**Staff review**

```text
pending ──▶ accepted
   │
   └──▶ rejected
```

The exercise starts with a medium-priority ticket and an urgent proposal.
Each failure assumes the attempt is final. An empty review column means
there is no suggestion row.

| Scenario | Job | Review | Ticket priority |
| --- | --- | --- | --- |
| A. Request queued | queued | — | medium |
| B. Worker starts | running | — | medium |
| C. Valid suggestion committed | completed | pending | medium |
| D. Provider refusal | failed | — | medium |
| E. Invalid `super_urgent` priority | failed | — | medium |
| F. Insert rolled back and failure recorded | failed | — | medium |
| G. Authorized staff member accepts a current suggestion | completed | accepted | urgent |
| H. Authorized staff member rejects it | completed | rejected | medium |

Furkan explained why staff rejection leaves the analysis complete. Track
job success, valid model responses and staff decisions separately. Even a
false `needs_human_review` flag leaves the decision with the reviewer. A
fresh analysis request after completion gets its own job ID.

He proposed locking the ticket and suggestion in a consistent order,
checking current access and freshness, and allowing only a pending row
to change. Acceptance must commit the priority change, decision, reviewer
membership and timestamp together. A competing reviewer must observe the
first decision without overwriting it. Rejection keeps the ticket unchanged.

Two transaction boundaries need tests in [Week 23](week-23-plan.md).

- **Failure recording.** A rollback also undoes any job status written in
  that transaction. After rolling back the insert in F, record the final
  failure in a separate transaction and check it from a fresh session.
- **Concurrent decisions.** If a conditional review update affects zero
  rows, roll back any attempted priority change. Verify that exactly one
  decision survives and the priority agrees with it.

### Weekly outcome

The five-field contract rejected an unsupported priority value. TR-002
showed why an allowed value still needs evidence. The integration run
preserved the current ticket on success and failure. The live development
comparison exposed a trade-off between urgent recall and review accuracy.
The six held-out cases remain reserved. Background jobs, staff decisions
and the React controls are still planned.

### Final review and handoff

Furkan completed the six closing questions on 28 December. His interview
answer followed a suggestion from the provider response to a staff decision.

| Topic | Evidence from the review |
| --- | --- |
| Output quality | EN-005 switched to Spanish and TR-010 ended mid-word. Both passed validation. The 500-character length alone cannot establish why the text ended there. |
| Transactions | Release locks during the provider request. Before saving, recheck access, the ticket state and the full snapshot, including `updated_at`. |
| Tenant isolation | Authorization determines who may act. Scoped queries limit which records are reachable. Composite foreign keys enforce matching organization and resource IDs on writes. |
| Prompt selection | Keep V1 as the default. Compare future candidates on development labels, regressions, text quality, cost and repeated timings with randomized order. |
| Staff review | A pending row preserves the ticket. The proposed acceptance transaction must record the reviewer and time together with the priority change after checking freshness. |
| Interview answer | Connect failure handling and pending storage to measurable model quality. Explain which guarantees apply to a stored row and which require separate tests. |

**Interview clarification.** A unique `job_id` permits at most one stored
suggestion per job. Two workers could both call the provider before either
tries to insert. In Week 23, count provider requests and committed rows
separately when testing repeat delivery.

**Evaluation schedule.** The current six reserved cases were set aside in
Week 22. [Week 24](week-24-plan.md) calls for freezing the dataset, model
and chosen prompt before the final held-out run. Include response coverage
and review-flag accuracy alongside priority, category and urgent-case metrics.

**Publication.** On 28 December, [OpsDesk PR #59](https://github.com/ozdemirr1/opsdesk/pull/59)
passed all reported checks at `3ba6dd9` across backend, frontend, Docker,
PostgreSQL, Redis and worker workflows. [Bootcamp PR #25](https://github.com/ozdemirr1/ai-backend-bootcamp/pull/25)
contains the learning evidence. Both PRs were open drafts at the checkpoint.

**Next exercise.** In [Week 23](week-23-plan.md), trace a repeated request
ID. Before returning HTTP 202, verify that the analysis job and its outbox
record committed together. Inspect both from a new database session.
