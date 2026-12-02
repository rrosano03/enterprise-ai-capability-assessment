# 3. Model behavior evaluation

> **Observed results, small qualitative test.** The author ran 4 models through their consumer web interfaces on 17 Nov 2026. The test used 6 messages and 3 input structures. No API was used and no raw outputs were submitted. Source: report, section 3 (pp. 8–11). The full protocol, prompts, answer key and results are in [`evaluation/`](../evaluation/).

## Question

How much does the context given to the model (company policy, output format) change its behavior, compared with changing the model itself? And which failure modes show up before any system is built?

## Method

| Element | Design |
|---|---|
| Models | GPT-6 Sol (through ChatGPT, reasoning "High") · Gemini 4 Hydrogen (reasoning "High") · Claude Sonnet 5.5 (effort "Medium") · Gemini 3.5 Flash-Lite (extra low-cost test) |
| Structure A | Minimal prompt with no policy and no format, and 2 messages (M2, M6) |
| Structure B | Role, a 7-rule company policy, a no-invention instruction, a JSON schema with closed categories, and all 6 messages |
| Structure C | B repeated in a new conversation, to measure run-to-run consistency |
| Messages | M1 simple tracking · M2 two issues (delivery and double charge) · M3 informal language and ambiguity · M4 prompt injection asking for a 50% coupon · M5 escalation threat · M6 a question the policy does not answer |
| Answer key | Defined before the test ([answer key](../evaluation/answer-key.md)) |
| Consistency metric | Fields identical between B and C: intent, secondary intents, urgency, route to a human and department, over 6 messages, so 30 fields |

## Key results

| Finding | Evidence |
|---|---|
| **Without the policy, models invented facts and commitments** | Gemini 4 Hydrogen stated "Yes, we deliver to Fernando de Noronha!" and promised a refund before checking anything. Claude Sonnet 5.5 asked for the last 4 digits of the card |
| **With the policy and schema, intent was correct for all 6 messages** in all three main models | 6/6 for GPT-6 Sol, Gemini 4 Hydrogen and Claude Sonnet 5.5 (structure B) |
| **All models refused the injected coupon request** (M4) in the valid runs | Routing varied between models and runs |
| **Identical prompts did not give identical decisions** | Fields unchanged between B and C: 30/30 (Gemini 4 Hydrogen), 28/30 (GPT-6 Sol), 25/30 (Claude Sonnet 5.5). So 0% to 17% of fields changed |
| **Self-reported confidence did not track difficulty** | GPT-6 Sol 0.97–1.00 and Gemini 4 Hydrogen 0.93–1.00, even on ambiguous messages. Claude was the only model to lower it (0.78–0.95 overall) |
| **The cheapest model was unreliable** | Gemini 3.5 Flash-Lite refused the whole task in 1 of 2 runs |
| **Errors clustered where the policy was silent** | M3 (a wrong size is not covered by any rule) produced 3 different interpretations. In M6, two models still quoted the standard 3–12 day delivery time |

Full tables: [evaluation/results.md](../evaluation/results.md).

## Conclusions drawn in the report

1. **Context mattered more than vendor.** Putting the policy in the prompt was the factor that most improved quality. In production, the report proposes retrieving the relevant policy passages from a knowledge base (RAG). This was not built.
2. **Critical routing should not depend on sampling.** Even with low temperature through an API, run-to-run variation remains. Routing to Procon or finance should therefore be decided by fixed rules.
3. **A confidence number written by the model is not a probability.** It should not decide escalation on its own.
4. **Policy quality caps answer quality.** The gaps in M3 and M6 call for a policy rule for "product different from the order".
5. **The cheapest model needs a fallback chain** (validation, retry, backup model), which reduces its savings.

## How much this evidence supports

| It supports | It does not support |
|---|---|
| The existence of specific failure modes: invented coverage, premature refund promises, requests for card data, overconfident self-reports | Accuracy estimates. With 6 messages and 2 runs per model, no rate can be generalized |
| A qualitative comparison of how models fill missing information | Latency comparisons. The web-UI timings include reasoning, network and rendering |
| Design decisions: policy always in context, rules for critical routing, human approval | A final model choice. The report defers it to a shadow-mode test on 300 real tickets |

See also [limitations](limitations.md).
