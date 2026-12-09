# Month 6 · Reliable AI suggestions for OpsDesk

Study plan prepared on 6 December 2026 for Weeks 21–24

**Month-end demonstration.** A support agent requests an analysis for a ticket they can access. OpsDesk suggests a summary, category and priority, and gives a short reason. The agent compares the suggestion with the original ticket and accepts or rejects it. Use the same set of examples to explain how accurate the suggestions are, how long they take and what they cost.

## Starting point and schedule

Month 5 verified organization and role checks backed by PostgreSQL, the React ticket screen, the Redis broker, the Celery worker, the transactional outbox and six CI workflows. Use the notification simulation to trace how a job is delivered. Use the existing priority operation to identify who can change a ticket. Plan a separate job type and record for AI suggestions. [Month 5 acceptance](../monthly-reports/month-05.md) · [OpsDesk project status](https://github.com/ozdemirr1/opsdesk/blob/main/docs/project-status.md)

| Daily plan | Proposed dates | Question for the week | Demonstration |
| --- | --- | --- | --- |
| [21 · First model call](../weekly-reports/week-21-plan.md) | 7–13 December 2026 | What data should reach the model, and what should happen if it never responds? | A synthetic ticket summary, tests that run without an API key, and the first labeled cases |
| [22 · Validated suggestions](../weekly-reports/week-22-plan.md) | 14–20 December | Which outputs can the application store? | Pydantic validation, a pending suggestion in PostgreSQL, and tests for invalid responses |
| [23 · Background jobs and staff review](../weekly-reports/week-23-plan.md) | 21–27 December | What can the model read, and who can approve a change? | Analysis through a real worker, bounded tool calls, and accept/reject actions in React |
| [24 · Evaluation and portfolio demo](../weekly-reports/week-24-plan.md) | 28 December 2026 – 3 January 2027 | What evidence supports showing this version? | Sixty synthetic cases, security tests, measured results and a reproducible demo |

The proposed start is 7 December. Use the earlier term-time estimate of 14–16 hours per week. Week 23 brings the worker, authorization and UI together. Re-estimate the remaining work on Wednesday and move the acceptance review or demo if needed. Start each session with a concept and a small example, then implement it, observe a failure and answer the review question. Record the tests you ran, what you observed and one decision you can explain.

### Daily work and repository records

Use the monthly chat for roadmap decisions and one working chat per week. Begin with the day's expected result and a small analogous example. Furkan predicts what will happen, changes one condition, observes the result and explains it before closing. A hand calculation or a comparison of two inputs can demonstrate a concept before product code exists.

In Bootcamp, add dated evidence to one weekly report, update `WEEKLY_STATUS.md` with the next starting point and keep reusable explanations under `notes/`. In OpsDesk, commit product code, migrations, tests, versioned evaluation cases, CI and instructions for running the product. Link to those changes from the learning report. Keep documentation in English. Synthetic ticket text can use either evaluation language.

Close each session with the relevant files, week-based commit and publication status. Push scoped commits to the week's branch and continue its PR through the week. Use a normal merge after review. Record the environment and observed outcome for hand exercises, fake-provider tests and live measurements.

## How a suggestion moves through OpsDesk

1. **Request.** The proposed first release covers active agents, admins and owners who can use the existing priority operation. FastAPI checks the current organization, membership, ticket and quota. Using the request ID, it saves the analysis job and the intent to dispatch it in one transaction, then returns HTTP 202 with the job ID.
2. **Execution.** The dispatcher publishes the job to the broker. The worker loads the record by ID, rechecks access and sends only the necessary ticket fields after removing sensitive data. Release database transactions and row locks before the network call. Read job status and results from PostgreSQL.
3. **Suggestion.** The schema contains a short summary, an allowed category, a priority, a brief reason grounded in the ticket, and a `needs_human_review` flag. Reuse the OpsDesk priorities `low`, `medium`, `high` and `urgent`. Maintain a small, versioned category list. Flag ambiguous cases for review. Every suggestion awaits a user decision.
4. **Decision.** React displays the current and proposed priorities together. On acceptance, the backend rechecks the role, ticket state and whether the suggestion still applies. Commit the review decision and priority update in one transaction. Rejection updates only the review record. The summary and category stay on the suggestion in this release.
5. **Tracking.** Track queued, running, completed and failed jobs separately from the suggestion's review status. Record the organization, ticket, job ID, model, prompt version, token usage, duration, reviewer and timestamp. Diagnostic logs contain identifiers, duration and outcome codes. Keep API keys, JWTs, raw tickets and comments out of logs and CI output.

**Redelivery and cost.** Recognize repeated analysis requests on the server and skip the model call for completed jobs. Claim work atomically and enforce one durable suggestion per job in the database. If the provider responds and the worker stops before saving the result, the call may already have incurred a charge. Surface the uncertain outcome, bound automatic retries and identify missing usage data in the cost report.

## Measuring quality

Start a small dataset in Week 21. Give each case an ID, language, primary scenario, expected priority and category, and facts the summary should preserve. Mark cases that warrant human review. Build up to **60 distinct synthetic tickets** in six primary groups: 20 routine, 10 critical, 10 ambiguous or incomplete, 5 long, 10 containing misleading instructions, and 5 Turkish/English language cases. Tag language across the other groups as well. Report development and held-out results separately.

Suggested cumulative planning checkpoints are 8 labeled cases in Week 21, 30 in Week 22, 42 in Week 23 and 60 in Week 24. Record actual counts by scenario and language. Assign development or held-out IDs before prompt comparisons and keep related variants together. Use development cases for tuning. Freeze the model, prompt and dataset before the final held-out run and report its own denominators. When reporting the ten-critical-case target across the full set, identify which cases were used in development.

| Measure | Starting target and reporting method |
| --- | --- |
| Schema validity and response coverage | Require 100% of stored suggestions to pass validation. Against total requests, also report how many returned a valid suggestion, a refusal, an incomplete response or an error. |
| Priority and category accuracy | Target ≥85% for each field separately. Use every case labeled for that field as the denominator. Count missing responses as errors and show misclassified examples. |
| Critical-ticket recall | Before the run, define the critical label as the expected `urgent` priority. Aim to identify at least nine of the ten critical cases. Count routine tickets incorrectly marked urgent. |
| Summary quality and human review | Manually check Turkish and English summaries for preserved facts, invented details and appropriate referrals for review. Explain one correct result and one failure. |
| Authorization and resource use | Target zero unauthorized reads or writes in tests. Inspect tool and provider call counts for out-of-scope requests. Exercise request, token, tool-call and retry limits. |
| Latency and cost | Report mean and p95 for both the model call and end-to-end processing, including queue time. Estimate cost per ticket from token usage and a dated model price. Identify attempts, retries and calls with missing measurements. |

Use Python to compute the metrics and Promptfoo to check fields and rules on versioned cases. Run PR checks with synthetic records and a fake provider, without an API key. Measure real model quality and latency in a separate Responses API run with a set budget. If that run cannot take place, record those measurements as pending. [OpenAI evaluation guide](https://developers.openai.com/api/docs/guides/evaluation-best-practices) · [Promptfoo assertions](https://www.promptfoo.dev/docs/configuration/expected-outputs/)

## Month-end acceptance

- [ ] In a fresh local Compose environment, an authorized user requests a synthetic ticket analysis, sees the result and records a decision. Submitting the same decision twice produces one change.
- [ ] Exercise another organization, a hidden ticket, role loss, a closed ticket and a late UI response against the real access rules. Misleading instructions in a ticket cannot expand a tool's read or write permissions.
- [ ] Demonstrate what users see after a provider failure, timeout, invalid output, duplicate delivery or worker interruption. Tests that clean database records run only against the guarded `opsdesk_product_test` target.
- [ ] Retain backend, frontend, Docker, PostgreSQL, Redis and worker checks. Add AI contract and Promptfoo checks to the relevant PR workflow. Record the commit and environment for each result.
- [ ] Include setup and demo steps in the README, learning evidence in weekly reports, and model, prompt and dataset versions alongside measured results in the monthly report. Furkan explains one incorrect suggestion, one access denial and one cost decision in his own words.

Prepare a local demo or a short recording for the portfolio. A hosted release requires a separate decision and verification of service availability, restore from a hosted backup, and worker and dispatcher scheduling. The 6 December checkpoint recorded HTTP 404 for the homepage and readiness endpoint. After direct tool calling, briefly compare its purpose with MCP. MCP integration and DocuMind's RAG and pgvector work belong to later months.
