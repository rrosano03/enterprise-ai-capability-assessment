# Financial analysis

> **Estimates built on fictional assumptions.** Every company figure (volume, team, costs, handling time) is an assumption of the fictional scenario. Only the API list prices are published data (November 2026). Nothing here was measured. Sources: report, executive summary and sections 1.4, 1.5, 4.1 and 6.5. All figures were recomputed ([verification](calculation-verification.md)).

## Inputs

| Input | Value | Type |
|---|---|---|
| Support contacts per month | 9,500 | Assumption |
| Share of tracking contacts | 41% (3,895) | Assumption |
| Agents, productive hours | 7 people × 140 h = 980 h/month | Assumption |
| Cost per agent | R$ 4,300/month (R$ 30.71/h) | Assumption |
| Handling time today | 7 min per contact | Assumption |
| Tracking resolved by the integration | 85% | Assumption (also a pilot target) |
| Handling time with the copilot | 4.5 min | Assumption (also a pilot target) |
| Implementation | R$ 38,000 (6 weeks, 2 developers) | Estimate, not itemized |
| Operation | R$ 2,100–4,500/month (LLM API, infrastructure, monitoring) | Estimate |
| API list prices, exchange rate | See [model benchmark](04-model-benchmark.md#41-cost-estimate) | Published prices; assumed rate of R$ 5.40 |

## Workload today

| Quantity | Formula | Value |
|---|---|---|
| Demand | 9,500 × 7 min ÷ 60 | 1,108 h/month |
| Capacity | 7 × 140 h | 980 h/month |
| Utilization | 1,108 ÷ 980 | **113%** |

## Capacity freed (full rollout)

| Quantity | Formula | Value |
|---|---|---|
| Tracking automated | 3,895 × 85% | 3,311 contacts |
| Hours freed by tracking | 3,311 × 7 min ÷ 60 | **386 h** |
| Contacts still handled by agents | 9,500 − 3,311 | 6,189 |
| Hours freed by the copilot | 6,189 × (7 − 4.5) min ÷ 60 | **258 h** |
| Total freed | 386 + 258 | **644 h/month** |
| Utilization after | (1,108 − 644) ÷ 980 | **about 47%** |

## Value and payback

| Quantity | Formula | Value |
|---|---|---|
| Value of the freed hours | 644 h × R$ 30.71 | **about R$ 19,800/month** |
| Realized value (report's haircut) | 50% × 19,800 | about R$ 9,890/month |
| Net monthly gain | 9,890 − 3,300 (midpoint of the operating cost) | **about R$ 6,600/month** |
| Payback | 38,000 ÷ 6,590 | **about 6 months** (5.8) |

The report applies the 50% haircut because freed hours only become value if they are used: absorbing growth, dropping temporary staff, or moving agents to pre-sale. It excludes the possible pre-sale revenue uplift (up to about R$ 24,000/month), which it says must be measured in the pilot before entering any estimate.

## Other figures

| Figure | Formula | Value | Type |
|---|---|---|---|
| Possible pre-sale uplift | 1,140 questions × 10% × R$ 210 | about R$ 24,000/month | Estimate on an unvalidated assumption. Excluded from the payback |
| Black Friday temporary staff | 3 people × 3 months × R$ 4,300 | R$ 38,700/year | Estimate |
| Highest API scenario | GPT-6 Sol or Claude with reasoning | R$ 5,130/month ≈ 1.2 agents | Estimate |
| Pilot API budget | — | Up to R$ 5,000/month | Target |

## Sensitivity (reviewer checks, not in the report)

These checks recompute the report's own formulas with its own ranges. They add no new data.

| Question | Result |
|---|---|
| **Payback across the operating-cost range.** The report quotes "about 6 months", using the midpoint of R$ 3,300 without saying so | R$ 2,100/month: net R$ 7,790, payback **4.9 months**. R$ 3,300/month: net R$ 6,590, **5.8 months**. R$ 4,500/month: net R$ 5,390, **7.1 months** |
| **Which contacts get the copilot's 2.5-minute saving?** The 258 h apply it to all 6,189 contacts left after automation. That includes cancellations, "other" and the 15% of tracking not automated, which section 2.1 assigns to rules or agents, not to the LLM | Restricted to the four LLM-assisted categories (exchange, pre-sale, payment, damage: 4,465 contacts), the saving would be **about 186 h** instead of 258 h. The report's figure is consistent with the architecture in section 6.1, where the copilot classifies every ticket that reaches an agent |
| **Pilot vs full rollout.** The pilot covers WhatsApp only (62% of contacts), but the capacity and value figures assume all channels | The figures describe full rollout. They are not the expected outcome of the 8-week pilot |
| **What the operating-cost range implies.** R$ 2,100–4,500 against a Hydrogen API cost of R$ 1,539–3,848 | Implied infrastructure and monitoring of about R$ 560–650/month. The report does not itemize this |

## What this analysis is not

- **Not a business case with real data.** The company, its volumes and its costs are invented.
- **Not a measured return.** No system was built and no pilot was run.
- **Not a full cost model.** It leaves out the agents' time for labelling and review in phase 0, change management, and vendor price changes beyond the 2× budget margin mentioned in the risk register. The implementation estimate is not itemized.
