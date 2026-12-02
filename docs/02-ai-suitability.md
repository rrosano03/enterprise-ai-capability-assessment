# 2. AI suitability analysis

Only part of the problem calls for AI. Rules and integrations serve tracking and cancellation (49% of volume) better than a model would. The other 51% involves free text, several topics in one message, and decisions that need interpretation, and that is where an LLM helps. Source: report, section 2.

## 2.1 The right technique for each type of demand

| Demand | Share | The answer depends on | Suitable technique | Uses AI? |
|---|---|---|---|---|
| Tracking | 41% | Exact system data | Rule plus carrier API | No |
| Cancellation | 8% | Order status (before or after shipping) | Rule plus orders API; an agent if the order has shipped | No |
| Exchange and return | 18% | Policy and interpretation of the customer's account | LLM classifies and drafts; an agent approves | Yes |
| Pre-sale | 12% | Catalog, shipping and free text | LLM with catalog retrieval (RAG), **proposed** | Yes |
| Payment and refund | 11% | Finance system and a risky decision | LLM for triage only; a person always decides | Partly |
| Damage or complaint | 6% | Context, tone and legal risk | LLM for triage and priority; an agent replies | Partly |
| Other | 4% | Varied | Agent | No |

The report applies a warning sign from the course: when the answer is an exact piece of data, AI is the wrong tool. Tracking fits this case. A rule solves it, and AI would add cost and risk. An LLM that reports an order status without checking the system can be wrong with the same confidence as when it is right.

## 2.2 The five alternatives

| Approach | How it would work here | Strengths | Limitations |
|---|---|---|---|
| Fixed rules and integrations | The bot asks for the order number, queries the API and reports the status | Predictable, auditable and cheap | Does not understand off-script messages and cannot draft replies |
| Classical ML | A classifier trained on labelled tickets (TF-IDF with logistic regression, or a Portuguese BERT) | Cheap and stable; the same input gives the same output | Needs thousands of labelled examples, and the current tags are inconsistent. Does not generate text. Needs retraining for every new reason |
| LLM answering the customer directly | The model classifies the message and sends the reply | Understands informal language, separates topics and writes well, with no training | Can invent policy and varies between runs. Sending without review needs an evaluation process the company does not have yet |
| Agent with tools | Besides replying, the LLM opens exchanges, prints labels, issues refunds and grants coupons | Resolves the whole ticket | An error or a prompt injection becomes a real financial loss. The most expensive option to build, test and audit |
| **Hybrid** | Rules for exact data. An LLM copilot that classifies, routes and drafts, with human approval. The LLM's tools are read-only | Uses each technique where it works best and limits the risk | Requires integrating three layers and keeping the policy up to date |

## 2.3 Weighted decision matrix

Scores from 1 to 5, where 5 is the best option for Casa Vértice. For cost and risk, 5 means cheaper and safer. **The scores are the author's judgment.** They are not measurements.

| Criterion (weight) | Rules | Classical ML | LLM direct | Agent | Hybrid |
|---|---|---|---|---|---|
| Demand coverage (30%) | 2 | 3 | 4 | 5 | 5 |
| Operational and legal risk (20%) | 5 | 4 | 2 | 1 | 4 |
| Control and predictability (15%) | 5 | 4 | 2 | 1 | 4 |
| Time to value (15%) | 5 | 2 | 4 | 2 | 4 |
| Implementation cost (10%) | 4 | 3 | 4 | 2 | 3 |
| Operating cost (10%) | 5 | 5 | 3 | 2 | 4 |
| **Weighted score** | **4.00** | **3.40** | **3.20** | **2.55** | **4.20** |

All five weighted scores were recomputed and match ([verification](calculation-verification.md#ai-suitability-matrix)).

The report's reading of the matrix:

- **Pure rules come second.** They are safe and quick to deploy, but serve only half the demand, so they become the first layer of the hybrid solution.
- **Sensitivity.** If the weight of coverage drops from 30% to 15%, with the other weights rescaled proportionally, pure rules take first place (**4.43 vs 4.03**, recomputed and confirmed). For leadership that only wants a quick win without AI, phase 1 of the plan is enough. Choosing the hybrid depends on the company valuing the 51% of unstructured demand.
  - *Reviewer check (not in the report):* with the same proportional rescaling, the two options tie at a coverage weight of about 25%. The hybrid ranks first only while coverage weighs more than that.
- **The agent covers the most cases and gets the lowest score.** Autonomy carries high risk as long as there is no continuous evaluation and no audit trail.
- **Classical ML can return later to cut cost.** After 3 to 6 months of pilot, the LLM classifications corrected by agents can train a cheaper in-house classifier (distillation). This is a proposal and was not implemented.
