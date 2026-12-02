# 4. Model benchmark

Gemini 4 Hydrogen scored highest (4.15), followed by GPT-6 Sol (3.95). With a sample of 6 messages, the report considers this gap too small to decide, and both models go on to a shadow-mode test. Gemini 3.5 Flash-Lite is the cheapest but failed in half of its runs and is left out of the pilot. Source: report, section 4 (pp. 11–13).

## 4.1 Cost (estimate)

> **Estimate from published list prices and assumed volumes.** The prices are the API list prices as cited in the report, from third-party pricing pages checked on 17 Nov 2026. The volumes and token counts are assumptions.

Assumptions:
- **Calls:** 9,500 tickets a month × 4 messages each = **38,000 calls a month**.
- **Tokens per call:** about 3,000 input (policy, retrieved passages, history) and 400 output (JSON and draft).
- **Reasoning scenario:** 1,500 additional reasoning tokens per call, billed as output.
- **Exchange rate: R$ 5.40 per US$.** The October–November 2026 rate was R$ 5.00–5.17. The author added Brazil's IOF tax and the international card spread.

| Model | API price (US$ per 1M tokens, input / output) | Cost per call | R$ per month, no reasoning | R$ per month, with reasoning |
|---|---|---|---|---|
| GPT-6 Sol | 2.00 / 10.00 | US$ 0.010 | R$ 2,052 | R$ 5,130 |
| Claude Sonnet 5.5 | 2.00 / 10.00 | US$ 0.010 | R$ 2,052 | R$ 5,130 |
| Gemini 4 Hydrogen | 1.50 / 7.50 | US$ 0.0075 | R$ 1,539 | R$ 3,848 |
| Gemini 3.5 Flash-Lite | 0.30 / 2.50 | US$ 0.0019 | R$ 390 | R$ 1,159 |

Formula: `cost per call = (3,000 × input price + 400 × output price) / 1,000,000`. In the reasoning scenario, the output term uses 1,900 tokens. `monthly cost = cost per call × 38,000 × 5.40`. All 12 values were recomputed and match ([verification](calculation-verification.md#api-cost)).

Three measures would lower these costs:
- **Prompt caching** of the fixed part of the prompt (the policy), billed at about 5–10% of the normal price.
- **Batch processing**, at a 50% discount, for overnight reclassifications.
- **Low reasoning for triage**, with high reasoning only for cases flagged as ambiguous.

Even in the most expensive scenario, R$ 5,130 a month, API spend equals the cost of about 1.2 agents (5,130 / 4,300). The report therefore weighs cost below quality and reliability.

## 4.2 Latency (observed, web interface)

With reasoning on, the three main models took **18–20 seconds** to answer the 6-message batch in the web interface. The differences were within run-to-run variation. The report's target for triage inside the helpdesk is about 10 seconds per message, which it considers achievable through the API with low reasoning and one message per call. Latency did not separate the models, and the report says it should be measured in the pilot at the 95th percentile.

## 4.3 Quality and fit (weighted matrix)

Scores from 1 to 5, based on the section 3 results. **The scores are the author's judgment.** Only the consistency percentages are counted values.

| Criterion (weight) | GPT-6 Sol | Gemini 4 Hydrogen | Claude Sonnet 5.5 | Gemini 3.5 Flash-Lite |
|---|---|---|---|---|
| Quality: intent and policy adherence (35%) | 4 | 4 | 4.5 | 3 |
| Consistency between runs (20%) | 4 (93%) | 5 (100%) | 3 (83%) | 1 (50% success) |
| Cost (20%) | 3 | 4 | 3 | 5 |
| Format reliability (15%) | 5 | 5 | 3 | 2 |
| Vendor maturity and risk (10%) | 4 | 2 | 4 | 4 |
| **Weighted score** | **3.95** | **4.15** | **3.63** | **2.95** |

All four weighted scores were recomputed and match. Claude's exact value is 3.625, rounded to 3.63.

The scores that drove the result, according to the report:
- **Claude Sonnet 5.5** got 4.5 on quality. It gave the best reading of the ambiguous case (M3) and was the only model to lower its confidence on doubtful cases. It lost points on consistency (5 fields changed between runs) and on format (typographic quotes in the JSON).
- **Gemini 4 Hydrogen** got 4 on quality. It answered well with context ("I don't have that information in our policy") but invented the most without context (structure A). The report says it should only operate with mandatory policy retrieval.
- **Gemini 4 Hydrogen** got 2 on maturity. It launched on 12 Nov 2026, five days before the test, and had little history of stability or pricing. The same vendor was about to double the price of its Carbon and Argon models on 1 Dec 2026, from US$ 2/10 to US$ 4/20.
- **GPT-6 Sol** performed evenly on every criterion. It is the natural control and backup model.

*Author's note:* for Flash-Lite, the consistency criterion scores a success rate (1 failed run of 2), not field agreement, because no consistency pair exists. The criterion is not measured the same way for all four models.

## 4.4 Benchmark conclusion (proposed roles for the pilot)

| Role | Model | Reason |
|---|---|---|
| Primary model | Gemini 4 Hydrogen | Highest consistency, reliable format, and a price 25% below models of the same tier (US$ 1.50 vs 2.00 input) |
| Control and backup | GPT-6 Sol | Even performance, more maturity, and a different vendor, which reduces dependency |
| Reassess after the pilot | Claude Sonnet 5.5 | Best on ambiguous cases. Could be tested as a second opinion on low-confidence tickets only |
| Out of this phase | Gemini 3.5 Flash-Lite | Failed completely in 1 of 2 runs. Could be reassessed for simple batch classification |

The report makes the final choice conditional on a shadow-mode comparison with 300 real tickets ([recommendation](06-recommendation-and-pilot.md)).
