# Week 22 · Turning model output into a suggestion staff can review

[Month 6 plan](../monthly-plans/month-06.md) · Proposed dates 14–20 December 2026

**Monday starting point.** Use the [Week 21 Sunday draft](week-21.md#draft-suggestion-for-tr-002)
and the eight development cases. Compare the ambiguous TR-002 with the
critical EN-001. Decide whether filtering needs its own category or belongs
under the existing `ticket_management` label. Record the decision before
testing the schema and assessing the evidence for each priority.

**Weekly outcome.** Validate a suggestion against the allowed fields and store it against the ticket in the correct organization. Compare two responses. One contains an invalid priority. The other returns a valid `urgent` value with no supporting evidence in the ticket. A schema test should catch the first problem and a labeled case should expose the second.

| Day | Work and expected output | Independent check and where to record it | End-of-day question |
| --- | --- | --- | --- |
| Mon | Define the summary, category, priority, brief reason and human-review fields. Reuse the product’s priority values. Document the first category list and give examples of how to label ambiguous tickets. | Label two tickets, including one ambiguous case. Record the category vocabulary and schema contract in OpsDesk and explain the ambiguity in Bootcamp. | Which decision cannot be made from a model-generated confidence percentage alone? |
| Tue | Connect the Pydantic schema to Structured Outputs in the Responses API. Write tests for an unknown field, overlong text and an invalid enum value. | Run one invalid priority and one allowed but unsupported priority through the validator. Keep the tests in OpsDesk and explain which error needs a labeled case in Bootcamp. | What content error could still pass the schema? |
| Wed | Handle refusals, incomplete responses, output cut off by a token limit, and validation failures separately. Give the user a path to retry or request manual review. | Feed the fake provider a refusal and a truncated answer. Assert separate outcomes and zero successful suggestions in OpsDesk. | Which response can be saved as a successful suggestion? |
| Thu | Design the suggestion table and Alembic migration. Enforce the relationship between the ticket and its organization in the database. Define fields for model, prompt version, usage, duration and review. | Apply and check the migration on the guarded test target. Attempt a ticket/organization mismatch and record the rejected write. Save migration and schema tests in OpsDesk. | Which layers reject an accidental link to another organization’s ticket? |
| Fri | Store a pending suggestion using the synchronous repository and service, then read it through a scoped query. Test rollback on write failure, cross-organization access denial and preservation of the original ticket. | Observe rollback after a failed write and the unchanged ticket priority. Commit the scoped read and regression tests to OpsDesk. | Why should the current priority stay in place while the suggestion is pending? |
| Sat | Expand the labeled cases. Compare two prompt versions on the same examples. Keep the held-out cases outside the development loop. | Target 30 labeled cases across all six primary groups. Assign split IDs before comparing prompts on development cases. Commit cases and split assignments to OpsDesk. Record changed and regressed examples in Bootcamp. | Where did the new version improve, and where did it regress? |
| Sun | Demonstrate one valid suggestion and one rejected output. Report schema drift, rollback and authorization check results. Sketch job states and review states separately for next week. | Reproduce one rejected output and one stored pending suggestion. Record commands, outcomes and the two state diagrams or sketches in Bootcamp with the product PR. | What changes between a suggestion becoming available and a person accepting it? |

**Notes and delivery.** Explain the output contract and the `pending / accepted / rejected` transitions on one page. Suggested branch `feature/week-22-ticket-suggestions`. Example commit `week-22: persist validated ticket suggestions`. Record the guarded PostgreSQL test and schema-check results in the weekly report. [Structured Outputs guide](https://developers.openai.com/api/docs/guides/structured-outputs)
