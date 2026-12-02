# Model behavior test: protocol and materials

The materials of the model test in the report's section 3. The test is a small qualitative probe of model behavior. It is not an accuracy benchmark.

| | |
|---|---|
| Date | 17 Nov 2026 |
| How it was run | **Official consumer web interfaces**, with the default settings of the paid plans. No API was used |
| Models | ChatGPT with GPT-6 at reasoning "High" (served by GPT-6 Sol) · Gemini 4 Hydrogen at reasoning "High" · Claude Sonnet 5.5 at effort "Medium" · Gemini 3.5 Flash-Lite as an extra low-cost test |
| Messages | 6 customer messages (M1–M6), each probing one behavior |
| Input structures | **A**, minimal prompt with no policy and no format (2 messages) · **B**, structured prompt with a 7-rule policy, a no-invention rule, a closed-category JSON format and all 6 messages · **C**, B repeated in a new conversation, to measure consistency |
| Answer key | Defined before the test ([answer-key.md](answer-key.md)) |
| Runs | The report states 12 runs across 4 models. Results are reported for 11 (see note) |

## Files

| File | Contents |
|---|---|
| [prompts/structure-a.pt.txt](prompts/structure-a.pt.txt) | Structure A prompt, Portuguese original (report, Annex A) |
| [prompts/structure-b.pt.txt](prompts/structure-b.pt.txt) | Structure B/C prompt, Portuguese original (report, Annex A) |
| [prompts/prompts.en.md](prompts/prompts.en.md) | English translation of both prompts, plus a glossary of the JSON fields |
| [answer-key.md](answer-key.md) | Expected values and required behavior per message (report, Annex B) |
| [results.md](results.md) | The results as reported in sections 3.2–3.4 |

## What the evidence consists of

- **No raw outputs were submitted.** The report summarizes the model answers in tables and quotes a few of them. Transcripts, screenshots and the JSON outputs are not part of the submission, so the results in [results.md](results.md) cannot be recomputed. They are transcribed from the report, with page numbers.
- **The scores in the benchmark matrix are the author's judgment** on a 1–5 scale ([model benchmark](../docs/04-model-benchmark.md)). Only the consistency percentages come directly from counting fields.
- **The setup was not controlled.** In consumer interfaces there is no temperature control, and each app adds its own system prompt and memory. The default reasoning level also differs between vendors. The timings include reasoning, network and rendering, so they do not measure API latency.

**Note on the run count.** Reported results:
- 3 runs under structure A (GPT-6 Sol, Gemini 4 Hydrogen, Claude Sonnet 5.5);
- 8 runs under structures B and C (4 models × 2).

That makes 11 runs. The report and the deck both state 12 runs, "6 messages in 3 input structures". No structure-A result is reported for Gemini 3.5 Flash-Lite. This repository reports the results that are documented and does not infer the missing one.

## Rerunning the test

The test can be repeated by pasting the prompts into the same interfaces. Model versions, default settings and app-level system prompts change over time, so a rerun will not reproduce the original answers. No rerun was done for this repository, and no model was called.
