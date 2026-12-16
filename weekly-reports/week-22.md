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
