# Week 21 · First ticket summaries

## 7 December 2026 · How context changes a summary

Furkan summarized the blank-page ticket in one sentence and kept both the timing
after sign-in and the second attempt. He identified the sentence that gave “the
same thing” its meaning. A connection timeout would justify checking database
logs for evidence of a crash.

In a four-record hand exercise, each word counted as one token. After `ekran`,
the next words were `boş` (2/4), `dondu` (1/4) and `karardı` (1/4).
After `Ödeme sonrası ekran`, only two records matched. Furkan calculated an
even split between `dondu` and `karardı`. For a new message ending at
`ekran`, he chose to ask what the user saw.

In a second exercise, removing the first message removed both the reference to
the screen and the timing after payment. The remaining message still supported
the observation that the order appeared in the list after a refresh. Furkan
explained why payment success would require separate evidence.

Monday's review is complete. The exercises used hand counts and manual summary
comparison. See the [token and context note](../notes/ai/tokens-and-context.md).
The next session covers developer instructions, ticket text and
supporting context in the [weekly plan](week-21-plan.md).

## 7 December 2026 · Tuesday exercise completed ahead of schedule

Furkan drafted two inputs by hand for the same synthetic ticket. Both used the
instruction “Sorunu Türkçe tek cümlede özetle.” and the ticket text “Girişten sonra
sayfa boş kaldı. İkinci denememde de aynısı oldu.” Only the supporting context varied.

| Input | Supporting context |
| --- | --- |
| A, concise | Kayıt kanalı: mobil uygulama. |
| B, extra detail | Kayıt kanalı: mobil uygulama. Mor tema, sütunlar tarih/durum/başlık. |

Before removing the channel from A, Furkan predicted that the claim “Kayıt mobil
uygulamadan açıldı” would lose its evidence. The channel identified where the user
submitted the report. The device on which the page went blank remained unknown.
With and without the channel, his manual summary was identical:

> Kullanıcı girişten sonra iki denemede de sayfanın boş kaldığını bildiriyor.

For a paper comparison using `gpt-5.4-mini` and `reasoning.effort = "none"`,
Furkan chose `max_output_tokens = 64` over 16 to leave room for the timing,
symptom and recurrence. He predicted that the shorter budget could cut off the
summary. On a live response he would check for `status == "incomplete"` and
`incomplete_details.reason == "max_output_tokens"` before attributing the
outcome to the cap. Actual token use and completion status remain unmeasured.

## 8 December 2026 · Wednesday provider exercise completed ahead of schedule

Furkan designed the synchronous `summarize(ticket_text: str) -> str` contract.
He supplied a fake, injected it into the service and changed its reply to
“Alternative summary.” He predicted that both assertions would pass because
the service forwards the original input once and returns the provider's reply.
His terminal run confirmed the prediction. He also wrote the Responses adapter,
the output check and settings for the server-side model and key.

An in-memory HTTP transport exercised OpenAI Python SDK 3.66.0. Before the
output check, a simulated response with status `incomplete` returned the
fragment “The page stayed”. After the change, the same case raised a
`ValueError`. A completed response containing only spaces also raised an
error. A completed response with text retained its internal spaces while
leading and trailing whitespace was removed.

Furkan ran the following command in the local OpsDesk virtual environment:

```sh
env -u OPENAI_API_KEY -u OPENAI_MODEL .venv/bin/python -m pytest -q tests/test_ticket_summary_service.py tests/test_openai_summary_provider.py
```

His result was **8 passed in 0.69s**. On final review, two cases were added for
environment variables set to the empty string. The original cases deleted the
variables. The final local run passed all **10 focused tests**. The full backend
non-integration run passed **921 tests**, including the focused group, with 330
deselected. Ruff lint and format checks passed.

In the closing review Furkan explained how to supply another adapter when
constructing the service. He identified three pending live checks: Turkish
single-sentence output, preservation of the ticket's facts, and whether the
64-token cap leaves enough room. Thursday starts with the synthetic input,
retention settings, timeout and budget before the first live measurement.
[OpsDesk commit f865209](https://github.com/ozdemirr1/opsdesk/commit/f865209) ·
[OpsDesk PR #58](https://github.com/ozdemirr1/opsdesk/pull/58)

## 9 December 2026 · Thursday's first live summary

Before the call, Furkan removed the contact sentence, theme and case identifier
from the synthetic input. He kept the timing after sign-in and the recurrence
on both attempts. He marked an inferred root cause as a failure criterion.
An offline inspection of the SDK request verified the following input:

```text
Title: Blank page after sign-in
Description: I signed in twice. Both times the page stayed blank.
```

The adapter sent the text with an instruction to summarize the reported facts
in one Turkish sentence, `store=False` and a 64-token output cap. The local
measurement command used a 20-second SDK timeout and zero retries. The session
review covered response storage and the separate default abuse-monitoring
retention policy. [OpenAI data controls](https://developers.openai.com/api/docs/guides/your-data)

Furkan ran `.venv/bin/python scripts/measure_ticket_summary.py` once. His
terminal printed the following measurement and summary. The script sets the
case ID locally and prints the summary separately from the JSON record.

```json
{"case_id":"DEMO-THU-01","model":"gpt-5.4-mini-2026-03-17","attempts":1,"status":"completed","duration_ms":3108,"input_tokens":49,"output_tokens":28}
```

> Kullanıcı iki kez giriş yaptıktan sonra her iki seferinde de sayfanın boş kaldığını bildiriyor.

Furkan identified the words preserving the symptom, its timing and both
attempts. The single Turkish sentence added no diagnosis. His input selection
and the offline inspection establish which fields were sent. The live result
demonstrates summary quality and sufficient output budget for this one case.

At the standard text rates reviewed on 9 December ($0.75 per million input
tokens and $4.50 per million output tokens), the estimate assuming uncached
input is $0.00016275. The terminal reported token counts and elapsed time.
[Model pricing](https://developers.openai.com/api/docs/models/gpt-5.4-mini)

Local verification passed 13 focused tests and 924 backend non-integration
tests including the focused tests. Ruff checks passed. New offline cases
exercise successful completion, incomplete output and timeout for the
measurement command. Friday starts with predicting when a failed request merits
a retry and when retrying would repeat the same failure.
[OpsDesk commit e8e4840](https://github.com/ozdemirr1/opsdesk/commit/e8e4840) ·
[OpsDesk PR #58](https://github.com/ozdemirr1/opsdesk/pull/58)

## 10 December 2026 · Friday provider failures and retry review

Furkan predicted the HTTP count and user outcome for each synthetic failure.
With SDK retries disabled, the first recovery test initially stopped at the
service call with an SDK 503 exception. Furkan implemented exception translation
and one bounded service retry. Repeating the test produced the expected
summary on the second HTTP attempt. The service waits 250 ms before that retry.

| Simulated condition | HTTP attempts | Observed outcome |
| --- | ---: | --- |
| 503 followed by success | 2 | Recovered summary returned |
| Two 503 responses | 2 | Temporary failure with a generic availability message |
| Read timeout | 1 | Timeout message acknowledges that the response did not arrive in time |
| 429 with exhausted quota | 1 | Generic availability message |
| Required API key missing | 0 | Configuration validation blocks client creation; the command reports the generic availability message |

Furkan wrote the two English user messages and explained why a read timeout
leaves the provider's completion and cost uncertain. Tests matched the messages
exactly, preserved the original SDK causes, and distinguished a separate
rate-limit code from exhausted quota. Coverage is at the service and command
line. The measurement command retains its single-attempt policy.

Furkan predicted three HTTP attempts per invocation with two SDK retries, and
six across two outer executions. An in-memory HTTP transport observed 3 + 3
attempts on persistent 503s. A loop simulated the outer job retry. The product
service instead retries a 503 once and disables SDK retries in the provider
factory. Its bound applies to one service invocation.

Local keyless verification passed 23 focused tests and 934 backend
non-integration tests including the focused cases (330 deselected). Ruff lint
and format checks passed. All Friday scenarios ran offline.
[OpsDesk commit 663372f](https://github.com/ozdemirr1/opsdesk/commit/663372f) ·
[OpsDesk PR #58](https://github.com/ozdemirr1/opsdesk/pull/58)

## 11 December 2026 · Saturday's first labeled summary cases

Furkan wrote eight distinct synthetic tickets (four Turkish and four English).
Before inspecting a candidate summary, he identified two expected facts per
ticket, quoted supporting text, justified a priority and named an unsupported
claim. The set contains three routine, two critical and three ambiguous cases.
The three ambiguous cases include follow-up questions and a human-review flag.
The v1 fixture assigns all eight to development and uses provisional categories.

The offline command `.venv/bin/python scripts/check_summary_cases.py` validated
eight records and 16 verbatim source quotations. Changing the second ID to
`TR-001` in a temporary copy produced exit code 1 and the duplicate ID. Three
focused pytest tests passed, covering the original data, a duplicate ID and a
quotation absent from its source. Ruff lint and format checks passed.

In the closing review, Furkan marked “ileti müşterinin spam klasörüne düştü”
in a hand-written candidate for EN-004. Maya described the customer thread;
Liam reported the audit log status at 10:16 AM. Neither observation established
where the message went. Furkan explained how a single Turkish sentence with
correct attribution could still invent a cause or destination. This was an
offline review of one deliberately flawed candidate.
[OpsDesk fixture and checker](https://github.com/ozdemirr1/opsdesk/commit/1f55ebd) ·
[OpsDesk PR #58](https://github.com/ozdemirr1/opsdesk/pull/58)
