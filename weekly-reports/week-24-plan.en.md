# Week 24 · Suggestion quality, security and the OpsDesk demo

[Türkçe](week-24-plan.md) · [Month 6 plan and metrics](../monthly-plans/month-06.en.md) · Proposed dates 28 December 2026 – 3 January 2027

**Weekly outcome.** Produce a repeatable evaluation of one version, authorization tests and a portfolio demo of staff review. As a small exercise, calculate critical-ticket recall when the model identifies nine out of ten critical tickets. Then explain what users experience if it also marks nine routine tickets as urgent.

| Day | Work and expected output | End-of-day question |
| --- | --- | --- |
| Mon | Complete the dataset of 60 distinct synthetic cases. Freeze the expected labels, facts to preserve in summaries, development/held-out split and dataset version. | Can you assign the expected priority before seeing the model’s answer? |
| Tue | Use Python to calculate accuracy, critical-ticket recall, valid-output rate and a breakdown of failures. Use Promptfoo to check schema and fields on recorded outputs. Demonstrate that CI catches a deliberately incorrect fixture. | Which quality question stays open when tests pass with a fake provider? |
| Wed | Test safe behavior for an out-of-scope ticket, lost membership, sensitive input, misleading instructions, tool limits and overlong text. Check that audit records exclude raw text and credentials. | If a model follows a misleading instruction, which data and operations must still be inaccessible? |
| Thu | Set the budget and call count, then run the live-model evaluation. Record model, prompt and dataset versions, timeouts, tokens, mean and p95 latency, and cost per ticket. Explain how dataset size affects interpretation. | For the slowest tickets, did the time go into the queue or the provider call? |
| Fri | Manually inspect false positives, missed critical cases and invented details. Try one prompt change on development cases, then measure the chosen version on held-out cases. For a missed threshold, report an example and the denominator. | Which trade-off would you accept to reduce a particular error? |
| Sat | In Compose, demonstrate analysis, result and acceptance, then a separate rejection. Document a demo path that requires no API key and identify any steps using a real model. Add setup instructions, a short recording or screenshot, architecture and observed limits to the README. | Which result can someone watching the demo reproduce on their own machine? |
| Sun | Inspect the six existing CI checks and the added AI checks at the relevant commit. Write the weekly and monthly reports. Independently explain one failure, one authorization decision and one cost calculation. Record an evaluation method you can carry into DocuMind. | Which portfolio claim can you support with measurements from this version? |

**Notes and delivery.** Suggested branch `feature/week-24-ai-evaluation`. Example commit `week-24: evaluate ticket assistance quality and isolation`. Report measured values, failed or unexecuted checks, and the reason for the next experiment. Record the environment and date separately for the local demo and any hosted release.
