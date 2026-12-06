# Week 22 · Turning model output into a suggestion staff can review

[Türkçe](week-22-plan.md) · [Month 6 plan](../monthly-plans/month-06.en.md) · Proposed dates 14–20 December 2026

**Weekly outcome.** Validate a suggestion against the allowed fields and store it against the ticket in the correct organization. Compare two responses. One contains an invalid priority. The other returns a valid `urgent` value with no supporting evidence in the ticket. A schema test should catch the first problem and a labeled case should expose the second.

| Day | Work and expected output | End-of-day question |
| --- | --- | --- |
| Mon | Define the summary, category, priority, brief reason and human-review fields. Reuse the product’s priority values. Document the first category list and give examples of how to label ambiguous tickets. | Which decision cannot be made from a model-generated confidence percentage alone? |
| Tue | Connect the Pydantic schema to Structured Outputs in the Responses API. Write tests for an unknown field, overlong text and an invalid enum value. | What content error could still pass the schema? |
| Wed | Handle refusals, incomplete responses, output cut off by a token limit, and validation failures separately. Give the user a path to retry or request manual review. | Which response can be saved as a successful suggestion? |
| Thu | Design the suggestion table and Alembic migration. Enforce the relationship between the ticket and its organization in the database. Define fields for model, prompt version, usage, duration and review. | Which layers reject an accidental link to another organization’s ticket? |
| Fri | Store a pending suggestion using the synchronous repository and service, then read it through a scoped query. Test rollback on write failure, cross-organization access denial and preservation of the original ticket. | Why should the current priority stay in place while the suggestion is pending? |
| Sat | Expand the labeled cases. Compare two prompt versions on the same examples. Keep the held-out cases outside the development loop. | Where did the new version improve, and where did it regress? |
| Sun | Demonstrate one valid suggestion and one rejected output. Report schema drift, rollback and authorization check results. Sketch job states and review states separately for next week. | What changes between a suggestion becoming available and a person accepting it? |

**Notes and delivery.** Explain the output contract and the `pending / accepted / rejected` transitions on one page. Suggested branch `feature/week-22-ticket-suggestions`. Example commit `week-22: persist validated ticket suggestions`. Record the guarded PostgreSQL test and schema-check results in the weekly report. [Structured Outputs guide](https://developers.openai.com/api/docs/guides/structured-outputs)
