# Assumptions and data sources

The report states (Annex C): *"Casa Vértice's volume, demand mix, team, costs, handling time and response time are assumptions created for this study and should be replaced with real data when the method is applied to a company. The model tests, API prices and release dates are real and were checked on 17 Nov 2026."*

## Fictional scenario

**Casa Vértice is a fictional company.** The report says so in its executive summary, in section 1 and in Annex C. The deck says it on its cover, and the structured test prompt itself calls it "(empresa fictícia)". Any resemblance to a real business of the same name is unintended. The scenario type (an e-commerce company with an overloaded support team) was chosen for the exercise.

A web search on 2 Dec 2026 found no home-decor or e-commerce company named "Casa Vértice". Several unrelated Brazilian companies use "Vértice" in their names, mostly in real estate and engineering. The search was not a trademark search.

## Classification of every figure

| Type | What it covers | Examples |
|---|---|---|
| **Assumption (fictional)** | Company figures invented for the scenario | 22,000 orders, 9,500 contacts, the demand mix, 7 agents, R$ 4,300 per agent, 140 h per agent, 7-minute handling time, 9 h / 31 h first-response time, the 6.8 Reclame Aqui score, R$ 210 average order, 3 temporary staff, the channel split |
| **Assumption (planning)** | Parameters of the estimates | 4 messages per ticket, 3,000 input / 400 output / 1,500 reasoning tokens per call, R$ 5.40 per US$, 85% tracking automation, 4.5-minute handling time with the copilot, 50% realization of freed value, 10% pre-sale conversion uplift, R$ 38,000 implementation, R$ 2,100–4,500 operation |
| **Published data** (checked by the author on 17 Nov 2026, not re-verified here) | External facts | API list prices, model release dates, the Carbon and Argon price change on 1 Dec 2026, the exchange-rate range of R$ 5.00–5.17 |
| **Observed** | The manual model test | Every result in [evaluation/results.md](../evaluation/results.md) |
| **Author's judgment** | Ratings | The 1–5 scores in both weighted matrices, and the probability and impact ratings in the risk matrix |
| **Estimate** | Arithmetic on the rows above | API cost per month, hours freed, utilization after, value of freed hours, payback |
| **Proposal** | Recommendations | Architecture, pilot phases, success targets, next steps |

## Sources cited in the report

As listed on p. 23, with the links embedded in the submitted PDF. Link check on 2 Dec 2026: every link responded, except one that refused automated access (HTTP 403). Page contents were not re-verified, and prices may have changed since November 2026.

- NIST AI Risk Management Framework, the structure of the risk map: https://www.nist.gov/itl/ai-risk-management-framework
- OECD AI Principles, transparency and accountability: https://oecd.ai/en/ai-principles
- OpenAI, GPT-6 in ChatGPT (GPT-6 at the Instant to Extra High levels uses GPT-6 Sol): https://help.openai.com/en/articles/11909943-gpt-56-and-gpt-6-pro-in-chatgpt. It now redirects to https://help.openai.com/en/articles/20001354-gpt-6-and-other-models-in-chatgpt
- OpenAI API pricing, Oct 2026 (BenchLM): https://benchlm.ai/openai/api-pricing
- Claude Sonnet 5.5 pricing (Apidog): https://apidog.com/blog/claude-sonnet-5-5-pricing/
- Gemini 4 Hydrogen pricing (Apidog): https://apidog.com/blog/gemini-4-hydrogen-pricing/
- Gemini 4 Hydrogen launch, and Carbon and Argon prices from 1 Dec: https://letsdatascience.com/news/llm-gemini-037-released-as-google-launches-gemini-4-hydrogen-3f592c7a (HTTP 403 to automated requests, so it could not be checked)
- Gemini 3.5 Flash-Lite pricing (Developers Digest): https://www.developersdigest.tech/models/gemini-3-5-flash-lite
- Also linked in the PDF: https://www.developersdigest.tech/models/claude-sonnet-5-5
- Module reference material (no links): *Attention Is All You Need*, *The Illustrated Transformer*, *Scaling Laws for Neural Language Models*, the Hugging Face Course

The pricing sources are third-party aggregators, not the vendors' own price pages.
