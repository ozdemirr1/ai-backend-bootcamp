# Week 23 · Background analysis, read-only tools and staff review

[Türkçe](week-23-plan.md) · [Month 6 plan](../monthly-plans/month-06.en.md) · Proposed dates 21–27 December 2026

**Weekly outcome.** Start an analysis from the ticket detail screen, process it with a real Celery worker and store the result in PostgreSQL for an authorized staff member to review. For a small example, have the model request the allowed categories. The backend runs the function, returns its result to the model and ends the loop within a fixed number of steps.

| Day | Work and expected output | End-of-day question |
| --- | --- | --- |
| Mon | Design the contracts for requesting analysis, reading job status and recording a decision. Define checks for active membership, role, ticket visibility, per-user and per-organization quotas, and request identity. Save the request and outbox record together. | What must already be durable when the API returns HTTP 202? |
| Tue | Deliver the new job type to a real worker through the dispatcher and Redis broker. Send only the job ID. Recheck access, call the provider outside the transaction and save the validated result in a short transaction. | Which call must be blocked if membership is removed while the job is queued? |
| Wed | Deliver the same message twice, then exercise concurrent delivery. Test job expiry, worker interruption, a transient failure and an uncertain provider outcome. For a completed job, verify the call counter and single database result. | Can one suggestion row tell you how many calls the provider charged for? |
| Thu | Use Responses function calling to read the allowed categories and, if needed, comments on the current ticket. Validate tool names and arguments. Derive organization, user and ticket from server context. Bound the rounds, comments and tokens. Briefly explain how MCP differs from this direct call. | What should happen if the model makes a well-formed request for a tool outside its permissions? |
| Fri | Recheck current role and ticket state on accept or reject. If the original priority has changed, present the stale suggestion as a conflict. Account for the existing priority service’s internal commit. Test the existing endpoint as you put the shared checks and writes under one transaction owner. | If recording the decision fails, what should happen to the priority change? |
| Sat | On the React ticket detail screen, show analysis request, waiting and failure states, current and proposed priorities, summary, category, reason and accept/reject actions. Test a double-click and a stale response after an organization switch. | Why should a result from the previous organization disappear? |
| Sun | Demonstrate the local workflow with two organizations and two roles. Test rejection, role demotion, a closed ticket and concurrent review decisions. Add the observed failure types to the month-end dataset. | Which records let you follow a job ID through to the final decision? |

**Notes and delivery.** Draw a short sequence diagram for redelivery and human review. Suggested branch `feature/week-23-ticket-ai-jobs`. Example commit `week-23: review ticket suggestions with current permissions`. Report the real-worker/fake-provider test, paid provider experiment and UI test separately. [Function calling guide](https://developers.openai.com/api/docs/guides/function-calling)
