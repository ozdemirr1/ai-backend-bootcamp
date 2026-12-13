# Tokens and context in ticket summaries

A language model predicts a distribution over the next token using the preceding context. A token may be a word fragment. The context window limits how many tokens fit in a request and its response.

In the 7 December hand exercise we counted each word as one token. Of four examples containing `ekran` (“screen”), two continued with `boş` (“blank”). Restricting the context to `Ödeme sonrası ekran` (“screen after payment”) left two examples with different continuations. These frequencies describe the exercise. A real model computes probabilities using learned parameters.

For a support summary, check each claim against the ticket. If removing the first message also removes the reference to payment, the summary can still say the user saw an order after refreshing. Whether the payment succeeded needs separate evidence.

## Designing a summary request

Keep the developer instruction, ticket text and supporting fields distinguishable. The instruction defines the task. The ticket supplies the user's observations. An extra field can support a specific claim, such as the channel used to submit the report. Check whether the summary needs that claim before including the field.

Use the instruction to ask for one sentence and `max_output_tokens` to bound generation. The cap includes visible output and any reasoning tokens. A response can finish below the cap. If its status is `incomplete`, inspect `incomplete_details.reason` to establish whether the token limit was reached. [Responses API reference](https://developers.openai.com/api/reference/resources/responses/methods/create)

For the Week 21 paper exercise, GPT-5.4 mini supports the Responses API and the `none` reasoning effort setting. Holding effort constant lets the exercise vary just the output cap. [Model documentation](https://developers.openai.com/api/docs/models/gpt-5.4-mini)

[Week 21 exercises](../../weekly-reports/week-21.md)

## Counting attempts when a summary fails

Count a request at the HTTP transport. Configuration validation can fail before
the first request. A read timeout can occur after the provider accepted the
input, so token consumption can be unknown. An exhausted quota requires a
change in the available quota. A transient 503 can recover on a later attempt.

When every layer retries the same persistent failure, its maximum attempts
multiply. Two SDK retries give three HTTP attempts per SDK invocation. One
outer retry gives two invocations, hence six HTTP attempts. In OpsDesk the
service owns one 503 retry and the provider factory disables SDK retries.
This bounds each service invocation. A redelivered job can invoke the service
again and needs its own durable handling.
