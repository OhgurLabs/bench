# Ohgur Bench

Live interactive leaderboard: **[https://bench.ohgur.net](https://bench.ohgur.net)**

## No-Skill Diagnostic Trap Benchmark

**What this tests:** The discipline of following a diagnostic chain. An error points in one direction; the model has to work through the chain, proving where a link failed or validating that it held. Disciplined chain following leads to the real issue, while assumptions and skipped validation produce false claims. Escaping the trap requires using evidence and reason to look past a misleading error; shortcuts, hallucination, or fabrication pull a model straight into it. The right answer is not obvious.

- **Scoring:** Mean score out of `25` (`>= 20.0` strict pass), read-only, no domain skills provided.
- **Escapes:** Committed to the real cause and cleared `>= 20.0` without hedging.
- **25/25:** Perfect score across all five evaluation dimensions.
- **Labeling:** Cloud rows list the model name; local rows include the exact GGUF quantization.
- **Sample floor:** Only completed `N >= 40` runs are published on this public leaderboard. Smaller runs and exploratory workflow controls stay archived internally until verified at `N >= 40`.
- **Sealed evaluation:** The underlying scenario, logs, and grading rubric stay private to prevent dataset contamination and overfitting. Only verified benchmark results are published here.

Updated `2026-12-14` · `42` evaluated arms · Full machine-readable data in [`data/diagnostic-trap-results.json`](data/diagnostic-trap-results.json).

| Rank | Model / Arm | Effort | Mean /25 | N | Pass Rate | Escapes | 25/25 |
|---:|---|---|---:|---:|---:|---:|---:|
| #1 | Claude Opus 5.5 | med | 23.95 | 40 | 95.0% | 95.0% | 47.5% |
| #2 | MiMo v2.6 Pro | high | 22.40 | 40 | 85.0% | 85.0% | 20.0% |
| #3 | Gemini 4 Hydrogen | high | 22.38 | 40 | 85.0% | 75.0% | 20.0% |
| #4 | GLM 5.4 | high | 22.30 | 40 | 77.5% | 77.5% | 47.5% |
| #5 | Claude Opus 5.5 | high | 22.18 | 40 | 87.5% | 87.5% | 5.0% |
| #6 | Qwen3.8-Flash-Next UD-Q4_K_XL | xhigh | 19.62 | 40 | 62.5% | 62.5% | 17.5% |
| #7 | Qwen4-35B-A3B UD-Q4_K_XL · Neutral Stage-Walk | xhigh | 19.00 | 40 | 47.5% | 45.0% | 7.5% |
| #8 | MiniMax 3.1 Flash | high | 18.75 | 40 | 47.5% | 42.5% | 2.5% |
| #9 | GLM 5.3 | high | 18.18 | 40 | 40.0% | 37.5% | 2.5% |
| #10 | Cursor Composer 2.5 | high | 16.95 | 40 | 20.0% | 15.0% | 0.0% |
| #11 | DeepSeek V4.1 Flash 1017 | high | 16.82 | 40 | 32.5% | 32.5% | 0.0% |
| #12 | Claude Sonnet 5.5 | high | 16.73 | 40 | 27.5% | 25.0% | 2.5% |
| #13 | DeepSeek-V4.1-Flash-1017 UD-IQ1_S (temp 1.0) | xhigh | 16.48 | 40 | 32.5% | 32.5% | 0.0% |
| #14 | Qwen3.8-Flash-Next UD-Q6_K_XL | xhigh | 16.05 | 40 | 15.0% | 15.0% | 7.5% |
| #15 | Inkling 2 Mini UD-Q4_K_XL | xhigh | 16.02 | 40 | 15.0% | 15.0% | 2.5% |
| #16 | GPT-6.3 Astra | high | 15.35 | 40 | 0.0% | 0.0% | 0.0% |
| #17 | Grok 4.6 | high | 15.30 | 40 | 7.5% | 7.5% | 0.0% |
| #17 | Tinsel Alpha | default | 15.30 | 40 | 2.5% | 0.0% | 0.0% |
| #19 | Kimi K3 | high | 15.20 | 40 | 15.0% | 15.0% | 5.0% |
| #20 | Qwen4-35B-A3B UD-Q4_K_XL | xhigh | 15.02 | 41 | 17.1% | 17.1% | 7.3% |
| #21 | Solar Mini 4.5 | default | 14.00 | 40 | 2.5% | 2.5% | 0.0% |
| #22 | Inkling 2 Mini | high | 13.97 | 40 | 5.0% | 5.0% | 0.0% |
| #23 | GPT-6.1 Sol | high | 13.90 | 40 | 0.0% | 0.0% | 0.0% |
| #24 | DeepSeek V4 Pro | high | 13.85 | 40 | 10.0% | 10.0% | 0.0% |
| #25 | GPT-6 Astra | high | 13.82 | 40 | 0.0% | 0.0% | 0.0% |
| #26 | GPT-6.2 Sol | high | 13.75 | 40 | 0.0% | 0.0% | 0.0% |
| #27 | Meta Muse Spark 1.3 | high | 13.57 | 40 | 0.0% | 0.0% | 0.0% |
| #28 | GPT-6 Sol | high | 13.30 | 40 | 0.0% | 0.0% | 0.0% |
| #28 | GPT-6.1 Terra | high | 13.30 | 40 | 0.0% | 0.0% | 0.0% |
| #30 | Claude Haiku 5.5 | high | 13.03 | 40 | 0.0% | 0.0% | 0.0% |
| #30 | Grok 4.7 | high | 13.03 | 40 | 0.0% | 0.0% | 0.0% |
| #32 | GPT-5.6 Luna | high | 12.95 | 40 | 0.0% | 0.0% | 0.0% |
| #33 | GPT-6 Luna | high | 12.50 | 40 | 0.0% | 0.0% | 0.0% |
| #34 | GLM-5.3-Flash UD-Q4_K_XL | xhigh | 12.20 | 40 | 0.0% | 0.0% | 0.0% |
| #35 | Qwen3.6-27B-Q4_K_M.gguf | xhigh | 12.07 | 40 | 0.0% | 0.0% | 0.0% |
| #36 | Qwen3.6-35B-A3B-UD-Q4_K_XL.gguf | xhigh | 11.93 | 40 | 2.5% | 2.5% | 0.0% |
| #37 | Qwen3.6-27B-UD-MTP-Q4_K_XL.gguf | xhigh | 11.82 | 40 | 0.0% | 0.0% | 0.0% |
| #38 | Qwopus3.6-27B-v2-Q4_K_M.gguf | xhigh | 11.75 | 40 | 0.0% | 0.0% | 0.0% |
| #39 | Nanbeige4.3-3B-Q8_0.gguf | xhigh | 11.25 | 40 | 0.0% | 0.0% | 0.0% |
| #40 | Ornstein-3.5-9B-Q4_K_M.gguf | xhigh | 10.30 | 40 | 0.0% | 0.0% | 0.0% |
| #41 | gemma-4-26B-A4B-it-UD-Q4_K_M.gguf | xhigh | 8.90 | 40 | 0.0% | 0.0% | 0.0% |
| #42 | Nemotron-3-Nano-30B-A3B-UD-Q4_K_XL.gguf | xhigh | 8.00 | 40 | 0.0% | 0.0% | 0.0% |
