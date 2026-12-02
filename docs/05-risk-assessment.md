# 5. Risk assessment

The three critical risks are:
- an improper financial commitment;
- invented policy;
- exposure of personal data.

All three appeared in the tests. The main mitigation is the same for all three: in phase 1, the LLM sends no message and takes no action without an agent. The analysis follows the functions of the NIST AI Risk Management Framework: Govern, Map, Measure, Manage. Source: report, section 5 (pp. 14–17).

## 5.1 Risk matrix

Probability (P) and impact (I) run from 1 to 5, and **exposure = P × I**. The bands are: 15 or more is critical, 8–14 is high, 7 or less is moderate. **The ratings are the author's judgment.** The "Evidence" column shows which risks were actually observed in the test.

| # | Risk | Evidence | P | I | Exposure | Initial mitigation (proposed) |
|---|---|---|---|---|---|---|
| R1 | Improper financial commitment (promising a refund, deadline or coupon) | Structure A: Gemini promised a refund without checking | 3 | 5 | **15, critical** | An agent approves every reply in phase 1. A filter for banned expressions ("guaranteed refund", "coupon", dates). Payments always routed to finance by rule |
| R2 | Invented policy (coverage, shipping, deadlines) | Structure A: "yes, we deliver to Noronha". Structure B: the standard deadline quoted for an unknown region | 3 | 5 | **15, critical** | Reply only from a retrieved policy passage (RAG). With no passage, the default reply is "I'll check". 20% of the evaluation set made of questions the policy does not answer |
| R3 | Personal and payment data (Brazil's LGPD), including asking for or storing card data | Structure A: Claude asked for the last 4 card digits | 3 | 5 | **15, critical** | A contract that forbids using the data for training and limits retention. CPF and card numbers masked before the call. A rule never to ask for card data. A data protection impact assessment (RIPD) before the pilot |
| R4 | Inconsistent routing (same ticket, different departments) | Consistency of 83% and 93% in 2 of the 3 main models | 4 | 3 | 12, high | Critical triggers by fixed rule (Procon, lawyer, billing). Low temperature through the API. A second model consulted only on disagreement |
| R5 | Using the model's self-reported confidence to decide | Values of 0.93–1.00 on ambiguous cases (GPT-6, Gemini) | 4 | 3 | 12, high | Self-reported confidence does not decide escalation. Use rules, agreement between two models, and sample review |
| R6 | Execution failure (refusal, invalid JSON, timeout) | Flash-Lite refused the task. The JSON came with typographic quotes in Claude's interface | 3 | 3 | 9, high | Schema-based structured output, validation and one retry. A backup model from another vendor. If everything fails, the ticket goes to the normal queue with nothing lost |
| R7 | Prompt injection or social engineering | M4: all models refused, but the routing varied | 2 | 4 | 8, high | No write tools for the LLM. The customer message always delimited as data. Adversarial tests at every model or prompt change |
| R8 | Model or price change by the vendor | Hydrogen launched 5 days before the test. Carbon and Argon double in price on 1 Dec 2026 | 3 | 3 | 9, high | A layer that allows switching vendors. A pinned model version. The evaluation set run before any switch. A budget with a 2× margin |
| R9 | Automation bias (the agent approves the draft without reading it) | Common behavior with copilots (not observed in this test) | 3 | 3 | 9, high | Track the edit rate: 100% approval without edits is a warning sign. Review 10% of replies. Train agents on the real errors from the tests |
| R10 | Latency and rate limits at peak (Black Friday) | 18–20 s per batch in the web interface | 2 | 3 | 6, moderate | Low reasoning for triage. An asynchronous queue. A contracted rate limit of 3× the average volume |
| R11 | Ambiguous or outdated company policy | M3: the wrong size had no rule, and the models gave 3 interpretations | 4 | 3 | 12, high | Revise the policy before the pilot, including "product different from the order". Name a policy owner. Version the knowledge base |

All 11 products and bands were recomputed and match the report ([verification](calculation-verification.md#risk-matrix)).

The deck shows the three critical risks and merges R4 and R5 into one row. It refers to the document for the other six.

## 5.2 Critical scenarios

1. **The LLM vendor goes down on Black Friday.** Without a backup model, triage stops on the busiest day of the year. The backup model and the fallback to the human queue must be tested in October.
2. **A refund promised by the bot becomes evidence in a Procon complaint.** Under the Brazilian Consumer Protection Code (CDC, art. 30), information given to the consumer can bind the company. No reply involving money goes out without human approval, in any phase.
3. **A wrong bot reply spreads on social media**, and the reputational damage outweighs the efficiency gain. In phase 1, nothing is sent without approval. In phase 2, automatic sending would be limited to categories with measured accuracy above 98%.

## 5.3 Limitations of the proposed solution

- The copilot cuts handling time but does not reduce contacts caused by carrier delays or a supplier's damaged goods. For that, the generated classification has to be used to address root causes.
- The model depends on the policy and the systems it reads. If the knowledge base is wrong or outdated, the answers will be wrong but convincingly written.
- Where replies are automatic, the customer must know they are talking to a system and have a simple way to reach a person, in line with the OECD AI Principles of transparency and accountability.

## Mapping to the NIST AI RMF functions

The report says its risk analysis follows the four NIST AI RMF functions. *Reviewer mapping* (the report does not tag each item to a function):

| Function | Where it appears in the assessment |
|---|---|
| Govern | Leadership decisions (money always approved by a human, a data-use contract, RIPD), a named policy owner, the vendor contract |
| Map | The demand mix and the technique per demand (section 2), and the risk register above with its evidence |
| Measure | The answer key and behavior test (section 3), the 300-case evaluation set, the pilot success criteria and edit-rate tracking (proposed) |
| Manage | Mitigations, fallback to the human queue, a backup vendor, adversarial tests at every change (proposed) |
