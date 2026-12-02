# Executive summary

> Fictional company. Assumed company figures. Real model tests (manual, in web interfaces) and real API list prices as of 17 Nov 2026. Translated and condensed from the report's executive summary. Nothing here was implemented.

**Recommendation: a hybrid approach for Casa Vértice's customer support.**
- **Tracking requests (41% of volume)** are answered by an integration with the carrier, without AI.
- **All other contacts** get an LLM copilot that classifies the message and drafts a reply for an agent to review before sending.

The report proposes an 8-week pilot, with Gemini 4 Hydrogen as the primary model and GPT-6 Sol as control and backup. Agents with permission to refund, exchange products or grant coupons are out of this phase.

**Situation (assumed).** Casa Vértice is a fictional home and decor e-commerce company:
- 22,000 orders and 9,500 support contacts a month, handled by 7 agents;
- demand of 1,108 hours a month against 980 available, so 113% utilization;
- an average first-response time of 9 hours, reaching 31 hours on Black Friday;
- a 6.8 rating on Reclame Aqui.

**Where AI fits.** In 41% of contacts, the customer asks where the order is, and the carrier API already has the answer. A rule-based integration handles these cases at near-zero marginal cost and with no risk of an invented answer. The LLM is useful for the rest: free-form messages, mixed topics and problems that need interpretation, such as exchanges, defects, complaints and pre-sale questions.

**Test results (observed).** 12 runs across 4 models on 17 Nov 2026 (results are documented for 11):
- **With the company policy in the prompt**, the three main models got the intent right for all 6 messages and refused a fake 50% coupon request.
- **Without the policy**, one model claimed the store delivers to Fernando de Noronha and promised a refund before any check. The policy in context mattered more for quality than the choice of model.
- **Consistency.** Repeating the same prompt changed the routing decisions: between 0% and 17% of the compared classification fields.
- **The cheapest model (Flash-Lite)** failed the task in 1 of 2 attempts.
- **Self-reported confidence.** Two of the three main models reported 0.93–1.00 even on ambiguous messages, so that number cannot decide when to escalate.

**Expected impact (estimate on assumptions):**
- With 85% of tracking requests resolved by the integration, the team recovers about 386 hours a month.
- The copilot cuts handling time from 7 to 4.5 minutes and frees another 258 hours.
- Utilization falls from 113% to about 47%.

**Cost (estimate):**
- Implementation of about R$ 38,000 (6 weeks, 2 developers).
- Operation of R$ 2,100–4,500 a month (LLM API, infrastructure and monitoring).
- The freed hours are worth about R$ 19,800 a month. If only half of that materializes, the investment pays back in about 6 months.

**Decisions for leadership:**
1. No reply involving money (refund, coupon, reimbursement deadline) is sent without human approval.
2. The LLM vendor contract must forbid using the data for training, and the data protection impact assessment (RIPD) must be done before the pilot.
3. The recommended model was released on 12 Nov 2026. The final choice will be made on 300 real tickets in shadow mode.

**Next step:** approve phase 0 (2 weeks) to label 500 historical tickets and build the evaluation set.
