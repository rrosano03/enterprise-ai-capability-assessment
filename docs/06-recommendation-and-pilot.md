# 6. Recommendation and pilot plan

> **Proposal, not an implemented system.** The architecture, pilot plan, targets and next steps on this page are recommendations to the fictional company's leadership. Nothing was built, deployed or piloted. Source: report, section 6 (pp. 17–21) and deck, slide 7.

The recommendation is an 8-week pilot of the hybrid approach on WhatsApp, the channel with 62% of the volume. It needs an investment of about R$ 38,000 and has objective criteria for deciding whether to continue. The pilot starts with tracking automation, which uses no AI. LLM replies reach customers only after the results have been measured.

## 6.1 Proposed architecture

```mermaid
flowchart TD
    MSG["Customer message (WhatsApp)"] --> RULES{"Rules layer (no AI)<br/>identify order · check APIs<br/>risk terms?"}
    RULES -- "tracking or cancellation status" --> AUTO["Automatic reply from orders and carrier APIs"]
    RULES -- "risk terms: Procon, Reclame Aqui,<br/>lawyer, refund, chargeback" --> ROUTE["Routed by rule to finance or supervisor"]
    RULES -- "everything else" --> LLM["LLM copilot<br/>classify intent, urgency, department<br/>retrieve policy and catalog passages (RAG)<br/>draft a reply · flag policy gaps<br/>schema-validated JSON"]
    LLM --> HUMAN{"Agent<br/>approve · edit · discard"}
    ROUTE --> HUMAN
    HUMAN --> SEND["Reply sent by the agent"]
    LLM -. "model output, prompt version" .-> LOG["Measurement layer"]
    HUMAN -. "agent edits" .-> LOG
    LOG -. "evaluation set; future in-house classifier" .-> EVAL["Evaluation and retraining data"]
```

*Redrawn from the four layers described in the report, section 6.1. Proposed, not implemented.*

1. **Rules layer, no AI.** Identifies the order by phone number or order number, queries the orders and carrier APIs, and answers tracking and cancellation-status questions. It also routes messages with risk terms automatically: Procon, Reclame Aqui, lawyer, refund, chargeback.
2. **LLM copilot layer.** Classifies intent, urgency and department. Retrieves the relevant policy and catalog passages (RAG), drafts a reply, and flags when the policy does not cover the case. The output is JSON validated against a schema.
3. **Human layer.** The agent receives the ticket already classified, prioritized and drafted, and decides whether to approve, edit or discard the draft. **Payments, coupons, refunds and legal threats are always decided by people.**
4. **Measurement layer.** Logs the model output, the prompt version and the agent's edits. These records feed the evaluation set and, later, the training of an in-house classifier.

Proposed model roles: **Gemini 4 Hydrogen** as the primary model and **GPT-6 Sol** as control and backup. The final choice would come from a shadow-mode comparison in weeks 3–4, with the same prompt on both models.

## 6.2 Rationale

- **Response time falls.** Tracking contacts (41%) leave the queue, and the rest reach agents already prepared.
- **Risk is proportional to value.** The LLM only reads and suggests, so the three critical risks from section 5 stay under human approval.
- **The decision is reversible.** If the LLM misses its targets, the rules layer keeps working and will already have paid back part of the investment.
- **The architecture follows the test results.** The models got the intent right when they had context. Without context, they varied in routing and invented information.

## 6.3 Pilot scope

| Phase | Weeks | Deliverables | Criterion to advance |
|---|---|---|---|
| 0. Preparation | 1–2 | 500 labelled tickets. An evaluation set of 300 real cases plus 60 adversarial or unanswerable ones. A policy revision (a rule for "product different from the order"). RIPD and vendor contract. Baseline measurement of first-response and handling time | Evaluation set and policy approved by the support supervisor |
| 1a. Rules and shadow mode | 3–4 | Automatic tracking on WhatsApp. The LLM classifies in parallel, invisible to agents. Hydrogen vs Sol comparison | Tracking resolved without an agent in at least 85% of cases. Model chosen on the evaluation set |
| 1b. Visible copilot | 5–6 | A helpdesk panel with classification, priority and draft. Mandatory human approval | The criteria in 6.4, measured for 2 weeks |
| 2. Decision | 7–8 | A results report. A decision on expanding to email and chat. A list of categories that are candidates for automatic sending | Leadership approval |

**Out of the pilot:**
- automatic sending of LLM-generated replies;
- tools that change data (exchange, refund, coupon);
- the email and chat channels;
- voice support.

## 6.4 Success criteria (decision in week 8)

| Metric | Today (assumed) | Pilot target |
|---|---|---|
| Time to first response on WhatsApp | 9 hours | Up to 1 hour |
| Average handling time on copilot tickets | 7 minutes | Up to 4.5 minutes |
| Tracking resolved without an agent | 0% | At least 85% |
| Intent accuracy on the 300-ticket set | Not measured | At least 92% |
| Routing of critical cases (Procon, finance) | Manual | 100%, by rule |
| Replies sent with an improper financial commitment | Not measured | None |
| Draft edit rate | Not measured | 20% to 60% (investigate outside this range) |
| Customer satisfaction (CSAT) | To be measured in phase 0 | No drop |
| API cost | Not applicable | Up to R$ 5,000 a month |

These are **targets**. No pilot was run, so none of them has a measured result.

## 6.5 Implementation feasibility (author's assessment)

| Dimension | Rating | Comment |
|---|---|---|
| Technical | High | The orders, carrier and helpdesk APIs already exist, and the models offer APIs with structured output |
| Data | Medium | The historical tags are inconsistent. Labelling 500 tickets in phase 0 addresses this |
| Organizational | Medium | Depends on a policy owner and on team buy-in. A copilot meets less resistance than a replacement |
| Legal (LGPD and CDC) | Medium | RIPD, vendor contract and a rule never to promise amounts, all completed before phase 1 |
| Financial | High | R$ 38,000 to implement and R$ 2,100–4,500 a month to operate, against about R$ 19,800 a month in freed hours |

Financial details and their assumptions: [financial analysis](financial-analysis.md).

## 6.6 Next steps (proposed)

| Action | Owner |
|---|---|
| Approve the pilot and the phase 0 budget | Leadership |
| Name an owner for the support policy and revise it | Support supervisor |
| Start the RIPD and review the LLM vendors' data-use terms | Legal or data protection officer |
| Export 6 months of tickets and label 500 | Support and technical team |
| Build the evaluation set with real, adversarial and unanswerable cases | Technical team |
| Measure current first-response time, handling time and CSAT for 2 weeks | Support |

After the pilot, from month 4 and depending on results, the report lists possible next steps:
- automatic sending in categories with accuracy above 98%;
- an agent with read tools that can open an exchange, subject to approval;
- an in-house classifier trained on pilot data, to cut cost.

## Decisions requested from leadership

From the executive summary:

1. No reply involving money (refund, coupon, reimbursement deadline) is sent without human approval.
2. The LLM vendor contract must forbid using the data for training, and the data protection impact assessment (RIPD) must be done before the pilot.
3. The recommended model was released on 12 Nov 2026. The final choice will be made on 300 real tickets in shadow mode, beyond this sample.

The immediate ask is to approve phase 0 (2 weeks): label 500 historical tickets and build the evaluation set.
