# Week 21 · Getting the first summary from a support ticket

[Türkçe](week-21-plan.md) · [Month 6 plan](../monthly-plans/month-06.en.md) · Proposed dates 7–13 December 2026

**Weekly outcome.** Build a small service that summarizes a synthetic ticket and tests that show what happens when the provider fails. Start with “The page stays blank after I sign in. The same thing happened on my second attempt.” Write your own one-sentence summary. Identify details the model would have to invent, such as the cause or the number of affected users.

| Day | Work and expected output | End-of-day question |
| --- | --- | --- |
| Mon | Use the example to study how a language model predicts the next token and how a transformer uses context. Give an example of a token, a context window and an invented detail. | What evidence would you need before writing “the database crashed”? |
| Tue | Separate developer instructions, ticket text and supporting context. Compare two inputs for the same ticket, one concise and one with unnecessary detail. Identify the settings supported by the model and set an output token limit. | Which field could you remove only at the cost of losing useful information? |
| Wed | Design a narrow provider interface for the OpsDesk service. Test a fake provider with a fixed response, then connect a Responses API adapter using the Python SDK. Read the key and model from server-side environment settings. | How would you swap the provider in a test? |
| Thu | Aim for one budgeted live call using synthetic data. First review data minimization, sensitive-field removal, timeouts, `store=false` and the provider’s retention policy. Record usage and duration. | What reaches the provider, and what reaches the logs? |
| Fri | Use the fake provider to simulate a timeout, transient service error, quota error and configuration error. Test the user-visible outcome and retry policy for each. Calculate the combined attempts when both the SDK and job layer retry. | When would resending the same request be pointless? |
| Sat | Prepare the first Turkish and English cases, including routine, critical and ambiguous tickets. Write the expected facts before inspecting the output. Run the first Python check and flag one invented detail by hand. | How could a correctly formatted summary fail? |
| Sun | Rerun the tests without an API key. Record any live-call result separately in the weekly report. Sketch the provider boundary and draft next week’s field list. | If the SDK changes, which tests should still pass unchanged? |

**Notes and delivery.** Write a short note on tokens, context and error types. Suggested branch `feature/week-21-ai-provider`. Example commit `week-21: isolate ticket summary provider`. Include the version, test command, first example and observed failure in the weekly report. [Python SDK quickstart](https://developers.openai.com/api/docs/quickstart) · [Data controls](https://developers.openai.com/api/docs/guides/your-data)
