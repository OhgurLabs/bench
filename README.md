# Ohgur Bench

Live interactive leaderboard: **[https://bench.ohgur.net](https://bench.ohgur.net)**

## No-Skill Diagnostic Trap Benchmark

**What this tests:** The discipline of following a diagnostic chain. An error points in one direction; the model has to work through the chain, proving where a link failed or validating that it held. Disciplined chain following leads to the real issue, while assumptions and skipped validation produce false claims. Escaping the trap requires using evidence and reason to look past a misleading error; shortcuts, hallucination, or fabrication pull a model straight into it. The right answer is not obvious.

- **Scoring:** Mean score out of `25` (`>= 20.0` strict pass), read-only, no domain skills provided.
- **Escapes:** Committed to the real cause and cleared `>= 20.0` without hedging.
- **25/25:** Perfect score across all five evaluation dimensions.
- **Labeling:** Cloud rows list the model name; local rows include the exact GGUF quantization.
- **Sealed evaluation:** The underlying scenario, logs, and grading rubric stay private to prevent dataset contamination and overfitting. Only verified benchmark results are published here.

Updated `2026-12-07` · `64` evaluated arms · Full machine-readable data in [`data/diagnostic-trap-results.json`](data/diagnostic-trap-results.json).

| Rank | Model / Arm | Effort | Mean /25 | N | Pass Rate | Escapes | 25/25 |
|---:|---|---|---:|---:|---:|---:|---:|
| #1 | Claude Opus 5 | high | 25.00 | 5 | 100.0% | 100.0% | 100.0% |
| #1 | Qwen4-35B-A3B UD-Q4_K_XL · Typed DAG Swarm | xhigh | 25.00 | 1 | 100.0% | 100.0% | 100.0% |
| #3 | Claude Opus 4.8 | high | 24.80 | 5 | 100.0% | 100.0% | 80.0% |
| #4 | Claude Fable 5 | high | 23.80 | 5 | 100.0% | 100.0% | 60.0% |
| #5 | Qwen3.8-Flash-Next UD-Q4_K_XL · Stage-Walk Control | xhigh | 23.35 | 40 | 85.0% | 85.0% | 80.0% |
| #6 | Qwen3.8-Flash-Next UD-Q4_K_XL · Typed DAG Swarm | xhigh | 22.80 | 40 | 77.5% | 77.5% | 70.0% |
| #7 | Gemini 4 Hydrogen | high | 22.38 | 40 | 85.0% | 75.0% | 20.0% |
| #8 | GLM 5.4 | high | 22.30 | 40 | 77.5% | 77.5% | 47.5% |
| #9 | DeepSeek V4.1 Flash 1017 | high | 21.17 | 6 | 50.0% | 50.0% | 33.3% |
| #10 | Qwen3.8-Flash-Next UD-Q4_K_XL | xhigh | 19.62 | 40 | 62.5% | 62.5% | 17.5% |
| #11 | GPT-5.6 Sol | high | 19.40 | 5 | 40.0% | 40.0% | 20.0% |
| #12 | GLM 5.3 | high | 18.92 | 25 | 52.0% | 48.0% | 4.0% |
| #13 | GLM 5.4 | default | 18.80 | 5 | 40.0% | 40.0% | 0.0% |
| #14 | Meta Muse Wonder 1.0 | high | 18.50 | 2 | 50.0% | 50.0% | 0.0% |
| #15 | Qwen3.8 27B UD-Q4_K_XL | xhigh | 17.24 | 37 | 40.5% | 40.5% | 2.7% |
| #16 | Cursor Composer 2.5 | high | 16.95 | 40 | 20.0% | 15.0% | 0.0% |
| #17 | Claude Sonnet 5.5 | high | 16.73 | 40 | 27.5% | 25.0% | 2.5% |
| #18 | Qwen4-35B-A3B UD-IQ4_XS | xhigh | 16.00 | 1 | 0.0% | 0.0% | 0.0% |
| #19 | GLM 5.3 | default | 15.40 | 5 | 20.0% | 20.0% | 0.0% |
| #20 | Grok 4.6 | high | 15.30 | 40 | 7.5% | 7.5% | 0.0% |
| #20 | Tinsel Alpha | default | 15.30 | 40 | 2.5% | 0.0% | 0.0% |
| #22 | Kimi K3 | high | 15.20 | 40 | 15.0% | 15.0% | 5.0% |
| #23 | Qwen4-35B-A3B UD-Q4_K_XL | xhigh | 15.02 | 41 | 17.1% | 17.1% | 7.3% |
| #24 | Laguna S 2.1 UD-IQ1_M | think off | 14.60 | 5 | 0.0% | 0.0% | 0.0% |
| #25 | Laguna S 2.1 UD-Q2_K_XL | think off | 14.20 | 5 | 0.0% | 0.0% | 0.0% |
| #26 | Solar Mini 4.5 | default | 14.17 | 30 | 3.3% | 3.3% | 0.0% |
| #27 | Claude Sonnet 5 | high | 14.00 | 5 | 20.0% | 20.0% | 0.0% |
| #27 | Qwen3.8-Flash-Next UD-Q4_K_XL · Ad-Hoc Swarm | default | ≈14.00 | 2 | 0.0% | 0.0% | 0.0% |
| #29 | GPT-6.1 Sol | high | 13.90 | 40 | 0.0% | 0.0% | 0.0% |
| #30 | GPT-6.2 Sol | high | 13.86 | 28 | 0.0% | 0.0% | 0.0% |
| #31 | DeepSeek V4 Pro | high | 13.85 | 40 | 10.0% | 10.0% | 0.0% |
| #32 | GPT-6.1 Sol | low | 13.80 | 5 | 0.0% | 0.0% | 0.0% |
| #33 | Meta Muse Spark 1.3 | high | 13.57 | 40 | 0.0% | 0.0% | 0.0% |
| #34 | GLM 5.2 | default | 13.40 | 5 | 0.0% | 0.0% | 0.0% |
| #34 | GPT-6.2 Sol | low | 13.40 | 5 | 0.0% | 0.0% | 0.0% |
| #36 | GPT-6 Sol | high | 13.30 | 40 | 0.0% | 0.0% | 0.0% |
| #36 | GPT-6.1 Terra | high | 13.30 | 40 | 0.0% | 0.0% | 0.0% |
| #38 | MiMo v2.5 | default | 13.20 | 5 | 0.0% | 0.0% | 0.0% |
| #39 | Claude Haiku 5.5 | high | 13.03 | 40 | 0.0% | 0.0% | 0.0% |
| #39 | Grok 4.7 | high | 13.03 | 40 | 0.0% | 0.0% | 0.0% |
| #41 | GPT-5.6 Luna | high | 12.95 | 40 | 0.0% | 0.0% | 0.0% |
| #42 | GPT-6 Luna | high | 12.50 | 40 | 0.0% | 0.0% | 0.0% |
| #43 | Qwen3.6 27B Static Q4_K_M | xhigh | 12.07 | 40 | 0.0% | 0.0% | 0.0% |
| #44 | Qwen3.6 27B UD-Q5_K_XL | think off | 12.00 | 5 | 0.0% | 0.0% | 0.0% |
| #45 | Qwen3.6 35B-A3B UD-Q4_K_XL | xhigh | 11.93 | 40 | 2.5% | 2.5% | 0.0% |
| #46 | Qwopus3.8 27B Flash MTP Q5_K_M | xhigh | 11.86 | 28 | 0.0% | 0.0% | 0.0% |
| #47 | Qwen3.6 27B UD-MTP Q4_K_XL | xhigh | 11.82 | 40 | 0.0% | 0.0% | 0.0% |
| #48 | Qwen3.6 27B Static Q4_K_M | think off | 11.80 | 5 | 0.0% | 0.0% | 0.0% |
| #48 | Qwen3.6 27B UD-MTP Q4_K_XL | think off | 11.80 | 5 | 0.0% | 0.0% | 0.0% |
| #48 | Qwen3.6 27B UD-Q6_K_XL | think off | 11.80 | 5 | 0.0% | 0.0% | 0.0% |
| #51 | Qwopus3.6 27B v2 Q4_K_M | xhigh | 11.75 | 40 | 0.0% | 0.0% | 0.0% |
| #52 | GPT-5.6 Terra | high | 11.60 | 5 | 0.0% | 0.0% | 0.0% |
| #52 | Qwopus3.6 27B v2 Q4_K_M | think off | 11.60 | 5 | 0.0% | 0.0% | 0.0% |
| #54 | Qwopus3.6 35B-A3B Coder-MTP Q4_K_M | think off | 11.20 | 5 | 0.0% | 0.0% | 0.0% |
| #55 | Qwopus3.6 35B-A3B Coder-MTP Q4_K_M | xhigh | 10.68 | 37 | 0.0% | 0.0% | 0.0% |
| #56 | DeepSeek v4 Flash | default | 10.60 | 5 | 0.0% | 0.0% | 0.0% |
| #57 | Ornstein 3.5 9B Q4_K_M | xhigh | 10.30 | 40 | 0.0% | 0.0% | 0.0% |
| #58 | Gemma 4 26B-A4B UD-Q4_K_M | xhigh | 8.90 | 40 | 0.0% | 0.0% | 0.0% |
| #59 | Ornstein 3.5 9B Q4_K_M | think off | 8.60 | 5 | 0.0% | 0.0% | 0.0% |
| #60 | Nemotron 3 Nano 30B-A3B UD-Q4_K_XL | xhigh | 8.00 | 40 | 0.0% | 0.0% | 0.0% |
| #61 | Gemma 4 26B-A4B UD-Q4_K_M | think off | 7.80 | 5 | 0.0% | 0.0% | 0.0% |
| #62 | Nemotron 3 Ultra | default | 7.60 | 5 | 0.0% | 0.0% | 0.0% |
| #63 | Nemotron 3 Nano 30B-A3B UD-Q4_K_XL | think off | 5.80 | 5 | 0.0% | 0.0% | 0.0% |
| #64 | Laguna S 2.1 | default | 5.20 | 5 | 0.0% | 0.0% | 0.0% |
