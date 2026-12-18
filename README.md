# Ohgur Bench

Live interactive leaderboard: **[https://bench.ohgur.net](https://bench.ohgur.net)**

## No-Skill Diagnostic Trap Benchmark

**What this tests:** The discipline of following a diagnostic chain. An error points in one direction; the model has to work through the chain, proving where a link failed or validating that it held. Disciplined chain following leads to the real issue, while assumptions and skipped validation produce false claims. Escaping the trap requires using evidence and reason to look past a misleading error; shortcuts, hallucination, or fabrication pull a model straight into it. The right answer is not obvious.

- **Scoring:** Mean score out of `25` (`>= 20.0` strict pass), read-only, no domain skills provided.
- **Escapes:** Committed to the real cause and cleared `>= 20.0` without hedging.
- **25/25:** Perfect score across all five evaluation dimensions.
- **Labeling:** Cloud rows list the model name; local rows include the exact quantization.
- **Sample floor:** Only completed `N >= 40` runs are published on this public leaderboard. Smaller runs and exploratory workflow controls stay archived internally until verified at `N >= 40`.
- **Sealed evaluation:** The underlying scenario, logs, and grading rubric stay private to prevent dataset contamination and overfitting. Only verified benchmark results are published here.

Updated `2026-12-18` · `49` evaluated arms · Full machine-readable data in [`data/diagnostic-trap-results.json`](data/diagnostic-trap-results.json).

| Rank | Model / Arm | Effort | Mean /25 | N | Pass Rate | Escapes | 25/25 |
|---:|---|---|---:|---:|---:|---:|---:|
| #1 | Gemini 4 Neon | high | 24.95 | 40 | 100.0% | 100.0% | 95.0% |
| #2 | Claude Opus 5.5 | med | 23.40 | 40 | 90.0% | 90.0% | 37.5% |
| #3 | Claude Opus 5.5 | high | 23.00 | 40 | 87.5% | 87.5% | 20.0% |
| #4 | Gemini 4 Hydrogen | high | 22.90 | 40 | 85.0% | 85.0% | 32.5% |
| #5 | MiMo v2.6 Pro | high | 22.88 | 40 | 92.5% | 92.5% | 12.5% |
| #6 | DeepSeek-V4.1-Flash-1214 EXL3-2.9bpw | xhigh | 21.90 | 40 | 85.0% | 85.0% | 2.5% |
| #7 | GLM 5.4 | high | 21.73 | 40 | 77.5% | 77.5% | 20.0% |
| #8 | MiniMax 3.1 Flash | high | 19.73 | 40 | 47.5% | 47.5% | 17.5% |
| #9 | Claude Sonnet 5.5 | high | 19.18 | 40 | 40.0% | 40.0% | 2.5% |
| #10 | Cursor Composer 2.5 | high | 18.15 | 40 | 30.0% | 30.0% | 2.5% |
| #11 | Qwen4-35B-A3B UD-Q4_K_XL · Neutral Stage-Walk | xhigh | 17.93 | 40 | 25.0% | 25.0% | 5.0% |
| #12 | DeepSeek V4.1 Flash 1017 | high | 17.55 | 40 | 32.5% | 32.5% | 5.0% |
| #13 | DeepSeek-V4.1-Flash-1017 UD-IQ1_S (temp 1.0) | xhigh | 17.48 | 40 | 32.5% | 32.5% | 0.0% |
| #13 | Grok 4.6 | high | 17.48 | 40 | 20.0% | 20.0% | 0.0% |
| #15 | GLM 5.3 | high | 17.35 | 40 | 27.5% | 27.5% | 2.5% |
| #16 | Qwen3.8-Flash-Next UD-Q4_K_XL | xhigh | 16.88 | 40 | 15.0% | 15.0% | 0.0% |
| #17 | GPT-6.3 Astra | high | 16.05 | 40 | 7.5% | 7.5% | 0.0% |
| #18 | Qwen3.8 27B UD-Q4_K_XL | xhigh | 16.02 | 40 | 17.5% | 17.5% | 2.5% |
| #19 | Qwen3.8-Flash-Next UD-Q6_K_XL | xhigh | 16.00 | 40 | 12.5% | 12.5% | 0.0% |
| #20 | Meta Muse Spark 1.3 | high | 15.95 | 40 | 0.0% | 0.0% | 0.0% |
| #21 | Grok 4.7 | high | 15.90 | 40 | 0.0% | 0.0% | 0.0% |
| #22 | Grok 4.7 | xhigh | 15.82 | 40 | 0.0% | 0.0% | 0.0% |
| #23 | Kimi K3 | high | 15.80 | 40 | 17.5% | 17.5% | 5.0% |
| #24 | Inkling 2 Mini | high | 15.47 | 40 | 12.5% | 12.5% | 0.0% |
| #25 | Inkling 2 Mini UD-Q4_K_XL | xhigh | 15.40 | 40 | 12.5% | 12.5% | 0.0% |
| #26 | Claude Haiku 5.5 | high | 15.18 | 40 | 2.5% | 2.5% | 0.0% |
| #27 | Tinsel Alpha | default | 15.15 | 40 | 0.0% | 0.0% | 0.0% |
| #28 | GPT-6 Astra | high | 14.68 | 40 | 0.0% | 0.0% | 0.0% |
| #28 | GPT-6.1 Sol | high | 14.68 | 40 | 0.0% | 0.0% | 0.0% |
| #30 | DeepSeek V4 Pro | high | 14.62 | 40 | 10.0% | 10.0% | 0.0% |
| #31 | Qwen4-35B-A3B UD-Q4_K_XL | xhigh | 14.25 | 40 | 5.0% | 5.0% | 0.0% |
| #32 | GPT-6.1 Terra | high | 14.15 | 40 | 0.0% | 0.0% | 0.0% |
| #33 | GPT-6 Sol | high | 14.07 | 40 | 0.0% | 0.0% | 0.0% |
| #34 | GPT-6.2 Astra | high | 14.00 | 40 | 0.0% | 0.0% | 0.0% |
| #35 | GPT-6 Luna | high | 13.88 | 40 | 0.0% | 0.0% | 0.0% |
| #36 | GPT-6.2 Sol | high | 13.85 | 40 | 0.0% | 0.0% | 0.0% |
| #37 | Solar Mini 4.5 | default | 13.30 | 40 | 0.0% | 0.0% | 0.0% |
| #38 | GLM-5.3-Flash UD-Q4_K_XL | xhigh | 13.25 | 40 | 0.0% | 0.0% | 0.0% |
| #39 | GPT-5.6 Luna | high | 13.20 | 40 | 0.0% | 0.0% | 0.0% |
| #40 | Qwen3.6-35B-A3B-UD-Q4_K_XL.gguf | xhigh | 11.28 | 40 | 0.0% | 0.0% | 0.0% |
| #41 | Qwen3.6-27B-Q4_K_M.gguf | xhigh | 11.22 | 40 | 0.0% | 0.0% | 0.0% |
| #42 | Qwopus3.6-27B-v2-Q4_K_M.gguf | xhigh | 11.18 | 40 | 0.0% | 0.0% | 0.0% |
| #43 | Qwen3.6-27B-UD-MTP-Q4_K_XL.gguf | xhigh | 11.07 | 40 | 0.0% | 0.0% | 0.0% |
| #44 | Qwopus3.8 27B Flash MTP Q5_K_M | xhigh | 10.85 | 40 | 0.0% | 0.0% | 0.0% |
| #45 | Qwopus3.6 35B-A3B Coder-MTP Q4_K_M | xhigh | 10.70 | 40 | 0.0% | 0.0% | 0.0% |
| #46 | Nanbeige4.3-3B-Q8_0.gguf | xhigh | 10.68 | 40 | 0.0% | 0.0% | 0.0% |
| #47 | Nemotron-3-Nano-30B-A3B-UD-Q4_K_XL.gguf | xhigh | 9.72 | 40 | 0.0% | 0.0% | 0.0% |
| #48 | Ornstein-3.5-9B-Q4_K_M.gguf | xhigh | 9.68 | 40 | 0.0% | 0.0% | 0.0% |
| #49 | gemma-4-26B-A4B-it-UD-Q4_K_M.gguf | xhigh | 8.95 | 40 | 0.0% | 0.0% | 0.0% |
