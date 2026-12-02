# Limitations

## The scenario

- **Fictional company.** Casa Vértice and every figure describing it are invented ([assumptions](assumptions.md)). The method can be reused, but the numbers say nothing about any real business.
- **No real support data.** The demand mix, handling times and response times were not measured. The "sample of 500 tickets" behind the demand mix is part of the fictional premise.

## The model test

- **Small sample.** 6 messages, 2 runs per model under the structured prompt, and 1 run per model under the minimal prompt. This is enough to show that failure modes exist, but not to estimate accuracy or rank models with confidence. The report says this itself (section 3.6).
- **Consumer web interfaces.** No temperature control, app-specific system prompts and memory, vendor-specific default reasoning levels. The timings include rendering and network.
- **No raw outputs.** The model answers are summarized in the report and were not submitted as transcripts or screenshots, so the results cannot be independently re-checked. The repository transcribes the report's tables.
- **Run count.** 12 runs are stated and results for 11 are documented ([note](calculation-verification.md#wording-notes)).
- **Model versions are dated.** The model names, prices and release dates are as of November 2026. One recommended model had been released five days before the test.
- **Single annotator.** The author wrote the answer key and judged the answers. No second reviewer was involved.

## The scoring

- **Judgment, not measurement.** The 1–5 scores in both weighted matrices and the probability and impact ratings in the risk matrix are the author's judgment. The weights are also choices, and the AI-suitability ranking flips when the coverage weight falls below 25% ([verification](calculation-verification.md#ai-suitability-matrix)).
- **A close benchmark.** The gap between the top two models (4.15 vs 3.95) is, as the report notes, too small to decide on this sample.

## The financial analysis

- **Every input is an assumption or a list price.** Nothing was measured.
- **The payback depends on unstated choices.** "About 6 months" uses the midpoint of the operating-cost range and a 50% realization haircut. Over the stated cost range, payback runs from 4.9 to 7.1 months ([financial analysis](financial-analysis.md)).
- **Full rollout, not the pilot.** The 644 freed hours assume all channels, but the pilot covers WhatsApp only.
- **The implementation cost is not itemized.**

## The proposal

- **Not implemented.** The architecture, the RAG retrieval, the rules layer, the measurement layer, the pilot and its success criteria are recommendations. No code exists for them, and no pilot was run.
- **It depends on the policy.** The report notes that wrong or outdated policy content would produce convincing wrong answers, and that the copilot does not reduce contacts caused by carriers or suppliers.

## Not implemented

| Item | Status |
|---|---|
| Rules layer (tracking and cancellation through the APIs) | Proposed |
| LLM copilot with RAG over the policy and catalog | Proposed |
| Human approval panel in the helpdesk | Proposed |
| Measurement layer and evaluation set (300 real + 60 adversarial cases) | Proposed |
| Shadow-mode comparison of Gemini 4 Hydrogen and GPT-6 Sol | Proposed |
| 8-week pilot and its success criteria | Proposed. No results |
| Automatic sending, agents with tools, an in-house distilled classifier | Possible later steps, explicitly out of the pilot |
| API-based testing with controlled temperature and structured output | Recommended by the report. Not done |
