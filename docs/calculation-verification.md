# Calculation verification

Every calculation and matrix in the report and the deck was recomputed from the stated inputs while preparing this repository (2 Dec 2026). **67 checks were run, and all of them match the reported values** within the precision the report uses. One check showed a floating-point artifact (9,500 × 0.41 computed as 3,894.9999 = 3,895), not a discrepancy. The checks change no number in the assessment. Where the inputs themselves are assumptions, the check confirms the arithmetic, not the assumption.

## Workload (section 1)

| Item | Recomputed | Reported |
|---|---|---|
| Contacts per 100 orders | 9,500 ÷ 22,000 = 43.2 | 43 |
| Team cost | 7 × 4,300 = 30,100 | R$ 30,100 |
| Demand | 9,500 × 7 ÷ 60 = 1,108.3 h | 1,108 h |
| Capacity | 7 × 140 = 980 h | 980 h |
| Utilization | 113.1% | 113% |
| Demand mix | Each share × 9,500 = 3,895 / 1,710 / 1,140 / 1,045 / 760 / 570 / 380. Shares sum to 100%, counts to 9,500 | Same |
| Pre-sale uplift | 1,140 × 10% = 114 orders × R$ 210 = R$ 23,940 | about R$ 24,000 |
| Temporary staff | 3 × 3 × 4,300 = 38,700 | R$ 38,700/year |
| Share with no AI | 41% + 8% = 49% | 49% |

## AI suitability matrix

| Option | Recomputed | Reported |
|---|---|---|
| Rules | 0.30·2 + 0.20·5 + 0.15·5 + 0.15·5 + 0.10·4 + 0.10·5 = 4.00 | 4.00 |
| Classical ML | 3.40 | 3.40 |
| LLM direct | 3.20 | 3.20 |
| Agent | 2.55 | 2.55 |
| Hybrid | 4.20 | 4.20 |
| Sensitivity: coverage weight 15%, other weights × 85/70 | Rules 4.429, Hybrid 4.029 (also ML 3.486, LLM direct 3.029, Agent 2.025) | 4.43 vs 4.03 |

**Reviewer addition.** Under the same proportional rescaling, the Hybrid–Rules difference equals 4w − 1, where w is the coverage weight. The two options therefore tie at **w = 25%**.

The deck shows the same matrix with the two cost criteria merged into one 20% column ("3/4" = implementation 3, operation 4). The scores and totals are identical.

## Model test (section 3)

| Item | Recomputed | Reported |
|---|---|---|
| GPT-6 Sol consistency | 28 ÷ 30 = 93.3% | 93% |
| Claude Sonnet 5.5 consistency | 25 ÷ 30 = 83.3% | 83% |
| Fields changed between runs, range | 0/30 to 5/30 = 0% to 16.7% | 0% to 17% |

## API cost

| Model | Per call (no reasoning) | R$/month | Per call (reasoning) | R$/month (reasoning) | Reported |
|---|---|---|---|---|---|
| GPT-6 Sol | US$ 0.0100 | 2,052.00 | US$ 0.0250 | 5,130.00 | 0.010 · 2,052 · 5,130 |
| Claude Sonnet 5.5 | US$ 0.0100 | 2,052.00 | US$ 0.0250 | 5,130.00 | 0.010 · 2,052 · 5,130 |
| Gemini 4 Hydrogen | US$ 0.0075 | 1,539.00 | US$ 0.01875 | 3,847.50 | 0.0075 · 1,539 · 3,848 |
| Gemini 3.5 Flash-Lite | US$ 0.0019 | 389.88 | US$ 0.00565 | 1,159.38 | 0.0019 · 390 · 1,159 |

All cases use 38,000 calls (9,500 × 4) and R$ 5.40 per US$.

Other checks:
- **"Flash-Lite costs 4 to 5 times less per call."** Without reasoning, the ratio is 5.3× against GPT-6 Sol and Claude and 3.9× against Hydrogen. With reasoning, it is 4.4× and 3.3×. The claim is broadly right. Against Hydrogen the ratio is a little under 4.
- **"The most expensive scenario equals 1.2 agents."** 5,130 ÷ 4,300 = 1.19.
- **"Hydrogen is 25% cheaper than models of the same tier."** 1.50 ÷ 2.00 = 0.75 on input, and 7.50 ÷ 10.00 = 0.75 on output.

## Model benchmark matrix

| Model | Recomputed | Reported |
|---|---|---|
| GPT-6 Sol | 0.35·4 + 0.20·4 + 0.20·3 + 0.15·5 + 0.10·4 = 3.95 | 3.95 |
| Gemini 4 Hydrogen | 4.15 | 4.15 |
| Claude Sonnet 5.5 | 3.625 | 3.63 (rounded half up) |
| Gemini 3.5 Flash-Lite | 2.95 | 2.95 |

## Risk matrix

| Risk | P × I | Band (≥ 15 critical, 8–14 high, ≤ 7 moderate) | Reported |
|---|---|---|---|
| R1, R2, R3 | 3 × 5 = 15 | Critical | 15, critical |
| R4, R5, R11 | 4 × 3 = 12 | High | 12, high |
| R6, R8, R9 | 3 × 3 = 9 | High | 9, high |
| R7 | 2 × 4 = 8 | High | 8, high |
| R10 | 2 × 3 = 6 | Moderate | 6, moderate |

## Impact and financials

| Item | Recomputed | Reported |
|---|---|---|
| Hours freed by tracking | 3,895 × 0.85 × 7 ÷ 60 = 386.3 h | 386 h |
| Hours freed by the copilot | (9,500 − 3,310.75) × 2.5 ÷ 60 = 257.9 h | 258 h |
| Total freed | 644.1 h | 644 h |
| Utilization after | (1,108.3 − 644.1) ÷ 980 = 47.4% | about 47% |
| Hourly cost | 4,300 ÷ 140 = R$ 30.71 | R$ 30.70 |
| Value of freed hours | 644 × 30.71 = R$ 19,780 | about R$ 19,800 |
| Net gain at 50% realization | 9,890 − 3,300 = R$ 6,590 | about R$ 6,600 |
| Payback | 38,000 ÷ 6,590 = 5.8 months | about 6 months |

The R$ 3,300 operating cost used for the net gain is the midpoint of the stated R$ 2,100–4,500 range. The report does not state this. Over the whole range, the payback runs from 4.9 to 7.1 months ([financial analysis](financial-analysis.md#sensitivity-reviewer-checks-not-in-the-report)).

## Wording notes

These are not calculation errors. They are places where the text and the arithmetic, or the report and the deck, say slightly different things.

1. **Run count.** The report and the deck state 12 runs across 4 models. Results are reported for 11: 3 under structure A (three models) and 8 under B/C (four models × 2). No structure-A result is shown for Gemini 3.5 Flash-Lite.
2. **"Raise conversion by 10%".** The calculation treats the uplift as 10% of the 1,140 pre-sale questions turning into orders. That is not a relative 10% increase over a baseline conversion rate, which the report does not give. The report flags the assumption itself as unvalidated.
3. **The deck's headline.** The deck says that with the policy "the three models got the 6 messages right". The report says the three models got the **intent** right for all 6 messages, and it documents policy misreadings in M3 and the standard delivery time still being quoted in M6. The report's narrower wording is the accurate one.
4. **The Flash-Lite consistency score.** In the benchmark matrix, Flash-Lite is scored on a success rate ("50% success"), not on field agreement between two valid runs.
5. **The copilot's hour savings.** They apply to all contacts not automated, including categories that section 2.1 assigns to rules or agents. Restricting them to the four LLM-assisted categories would give about 186 h instead of 258 h ([financial analysis](financial-analysis.md#sensitivity-reviewer-checks-not-in-the-report)).
