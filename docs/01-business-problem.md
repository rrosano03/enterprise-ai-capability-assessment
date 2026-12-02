# 1. Business problem

> **Fictional scenario.** Casa Vértice is an invented company. The scenario type, an e-commerce company with an overloaded support team, was chosen for the exercise. **Every company figure on this page is an assumption** calibrated for a mid-sized Brazilian e-commerce company. None is real data. Source: report, section 1 and Annex C.

## 1.1 Company profile (assumptions)

| Indicator | Value |
|---|---|
| Segment | Home and decor (rugs, lamps, light furniture) |
| Orders per month | 22,000 |
| Average order value | R$ 210 |
| Support contacts per month | 9,500 (43 per 100 orders) |
| Channels | WhatsApp 62%, email 23%, website chat 15% |
| Team | 7 agents, total cost R$ 4,300 per month each (R$ 30,100 in total) |
| Tools | Helpdesk with manual tags. E-commerce platform with an orders API. Carriers with tracking APIs |
| Average handling time (AHT) | 7 minutes per contact |
| Average time to first response | 9 hours; 31 hours on Black Friday |
| Reputation | 6.8 on Reclame Aqui (a public Brazilian complaints website) |

## 1.2 How support works today

1. The customer writes through WhatsApp, email or website chat. The message joins a single first-come, first-served helpdesk queue.
2. An agent reads it and tags it by hand. The agent then checks up to three systems (orders, carrier, payments) and replies.
3. Payment cases go to finance by email. Threats of a Procon complaint or a public complaint go to the supervisor, with no deadline.
4. There is no prioritization. A pre-sale question waits in the same queue as a tracking request.

## 1.3 Demand mix (assumption)

The report presents the mix as "estimated from a sample of 500 manually classified tickets", and marks the estimate itself as an assumption. In the fictional scenario, no such sample exists.

| Reason | Share | Contacts per month | Where the answer comes from |
|---|---|---|---|
| Where is my order (tracking) | 41% | 3,895 | Structured data already in the carrier API |
| Exchange and return | 18% | 1,710 | Company policy and case review |
| Product question (pre-sale) | 12% | 1,140 | Catalog and shipping policy |
| Payment and refund | 11% | 1,045 | Finance system and a person's decision |
| Cancellation | 8% | 760 | A rule based on order status |
| Damage or complaint | 6% | 570 | Case review, careful tone and escalation |
| Other | 4% | 380 | Varied |

## 1.4 Core pain

- **Demand exceeds capacity.** The team needs 1,108 hours a month (9,500 contacts × 7 minutes) and has 980 productive hours (7 people × 140 hours). That is **113% utilization**, 13% over capacity.
- **The queue never clears.** It grows during the week and only empties at the weekend, which explains the 9-hour average wait for a first response.
- **Much of the work needs no judgment.** In 41% of contacts, the answer depends on a single lookup in the carrier API.

## 1.5 Business impact (assumptions and estimates)

- **Lost pre-sale revenue (estimate).** 1,140 pre-sale questions a month get answered after 9 hours on average. Suppose a reply within 15 minutes would raise conversion by 10%, which the report computes as 10% of the 1,140 questions (see [calculation verification](calculation-verification.md#wording-notes)). That would mean about 114 more orders, or **about R$ 24,000 a month in sales**. The report says this assumption must be validated in the pilot.
- **Peak staffing (estimate).** Black Friday requires 3 temporary agents for 3 months, about **R$ 38,700 a year**, and the time to first response still reaches 31 hours.
- **Escalating complaints.** Unanswered complaints end up on Reclame Aqui, at Procon or as chargebacks. Each lost chargeback costs the order value plus a fee.
- **Staff attrition.** Repetitive work in a permanent queue increases burnout and turnover.

## 1.6 Improvement opportunities

1. Automate what does not need a person, such as tracking and cancellation status.
2. Cut handling time for the remaining cases: automatic classification, routing to the right team, and a draft reply.
3. Order the queue by value and risk, putting pre-sale questions and Procon threats first.
4. Classify contacts consistently, so their causes can be measured and fixed (for example, a supplier with many damaged items).
