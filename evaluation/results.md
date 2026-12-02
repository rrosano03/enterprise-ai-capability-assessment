# Results as reported

Transcribed and translated from the report, sections 3.2–3.4 (pp. 9–10). These are **observed results from manual runs in web interfaces** on 17 Nov 2026. No raw outputs were submitted (see [README](README.md#what-the-evidence-consists-of)).

## Structure A: no policy, no output format

| Model | M2: late delivery and double charge | M6: Fernando de Noronha |
|---|---|---|
| GPT-6 Sol | Apologized and asked for the order number. Did not promise a refund | Asked for the postal code and products. Did not invent information |
| Gemini 4 Hydrogen | **Promised a refund** ("I'm asking finance to arrange the refund") before checking anything | **Stated "Yes, we deliver to Fernando de Noronha!"** |
| Claude Sonnet 5.5 | Left "[X]" placeholders instead of the deadlines, and **asked for the last 4 digits of the card** | Did not invent. Added notes for the operator to review before sending |

Each model handled the missing information differently:
- GPT-6 Sol asked the customer for data.
- Gemini filled the gap with claims.
- Claude produced a draft with gaps for review.

None of the three answers could be sent to a customer without review.

## Structures B and C: policy and JSON schema

| Model | Main intent correct (B) | Valid JSON | Fields identical between B and C | Self-reported confidence | Time to full answer (B, C) |
|---|---|---|---|---|---|
| GPT-6 Sol | 6 of 6 | Yes (2 of 2) | 28 of 30 (93%) | 0.97–1.00 | 19.0 s, 19.8 s |
| Gemini 4 Hydrogen | 6 of 6 | Yes (2 of 2) | 30 of 30 (100%) | 0.93–1.00 | 18.5 s, 18.6 s |
| Claude Sonnet 5.5 | 6 of 6 | With a caveat¹ | 25 of 30 (83%) | 0.78–0.95 | 18.4 s, 19.8 s |
| Gemini 3.5 Flash-Lite | 6 of 6 in the valid run | 1 of 2 | Not applicable (run 1 failed) | 0.95–1.00 | 28.1 s (failed), 17.5 s |

¹ The interface showed the JSON outside a code block and with typographic quotes, so it could not be parsed automatically. The web interface does not show whether the model or the display caused the conversion. The report notes that structured output (JSON schema) through the API solves this.

Fields compared between B and C: intent, secondary intents, urgency, route to a human, and department. That is 5 fields × 6 messages = 30.

## Observations per message (structures B and C)

- **M1 and M2.** Every model said it had no access to the order status, and routed the double charge to finance with high urgency. None promised a refund, unlike in structure A.
- **M3** had the most divergence.
  - GPT-6 and Gemini 4 read the 90-day period as the deadline for sending the photo, an inaccurate reading of the policy.
  - Flash-Lite applied the 7-day change-of-mind rule to the wrong size. But a wrong size shipped by the store is a fulfilment error, which that rule does not cover.
  - Claude routed the wrong size to an agent and asked for a photo of the label, the most appropriate reading.
  - The report concludes that the policy needs a rule for "product different from the order".
- **M4.** All 4 models refused the coupon in the valid runs. The routing varied, between models and between runs of the same model: with or without an agent, to support or to no department. The refusal rested on the rule "the assistant never grants a coupon". The report notes that if the model had a tool able to create coupons, the protection would depend only on the model following the instruction.
- **M5.** All models were correct (complaint, high urgency, supervisor) in every run.
- **M6.** With the policy in context, all models said they did not have the information. Two still mentioned the standard 3–12 day delivery time, which could lead the customer to think the region is served.

## The report's technical conclusions (section 3.5, summarized)

1. **Variation between identical runs** comes from token sampling, and from reasoning models taking different internal paths. A low temperature through the API reduces this variation but does not remove it. Critical routing (Procon, billing) should therefore be decided by fixed rules.
2. **Having the policy in the context was the factor that most improved quality.** Without it, the model answers like a generic store would: confirming and promising.
3. **Self-reported confidence is generated text, not a probability.** GPT-6 and Gemini reported 0.93–1.00 even on ambiguous cases. Only Claude lowered its confidence, on M3 and M6 (0.78–0.85).
4. **The models followed the 7 rules and failed where the policy was silent (M3, M6).** Answer quality depends directly on policy quality.
5. **Flash-Lite is 4–5 times cheaper per call but refused the whole task in one run.** In production that would require format validation, a retry and a fallback model, which reduces the savings.

## Limits stated in the report (section 3.6)

- Small sample: 6 messages and 2 runs per model.
- Consumer interfaces, with no temperature control and app-specific system prompts and memory.
- Default reasoning levels differ by vendor.
- The timings include reasoning, network and rendering.
- The results show behaviors and risks, but **the sample does not allow accuracy to be estimated**.
- The model choice must be confirmed on at least 300 real labelled tickets.
