# Tokens and context in ticket summaries

A language model predicts a distribution over the next token using the preceding context. A token may be a word fragment. The context window limits how many tokens fit in a request and its response.

In the 7 December hand exercise we counted each word as one token. Of four examples containing `ekran` (“screen”), two continued with `boş` (“blank”). Restricting the context to `Ödeme sonrası ekran` (“screen after payment”) left two examples with different continuations. These frequencies describe the exercise. A real model computes probabilities using learned parameters.

For a support summary, check each claim against the ticket. If removing the first message also removes the reference to payment, the summary can still say the user saw an order after refreshing. Whether the payment succeeded needs separate evidence.

[Week 21 exercises](../../weekly-reports/week-21.md)
