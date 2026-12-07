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
