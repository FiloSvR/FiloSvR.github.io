---
title: "Qwen4-35B-A3B on one 16 GB GPU: engine, quant and context, measured"
date: 2026-12-08 21:50:00 +0200
categories: benchmark
excerpt: >-
  Twenty-one configurations, three engines and four quantizations of Qwen4-35B-A3B on a single RX 7800 XT:
  3,400–3,700 tokens/s prefill and 105–122 tokens/s decode at 262,144 tokens of context, and what the tuning sweep
  and the quality suites actually showed.
---

Benchmarks are usually run in a datacenter. This one was not. The machine is a desktop: an AMD Radeon RX 7800 XT
(16 GB, RDNA3), a Ryzen 5 7600, 64 GB of RAM, CachyOS and ROCm 10.2. The question was whether that box could serve
Qwen4-35B-A3B — a 35B-parameter mixture-of-experts model with about 3B active parameters — fast enough to be a usable
coding agent, at a context window long enough for real repositories.

The answer is yes, comfortably, but only with the right engine and the right settings. Getting there took 21
configurations, three inference engines, four quantizations of the same model, a tuning sweep of batch size and
speculative decoding, four quality suites and the better part of a day of GPU time. Below are the results, and the
parts that surprised me.

[![Speed of every configuration measured, prefill and decode at four prompt depths](/assets/images/benchmark-speed.png)](/assets/images/benchmark-speed.png)

## The machine

| Part | What it is | Why it matters |
|---|---|---|
| GPU | AMD Radeon RX 7800 XT, 16 GB, `gfx1101` (RDNA3), 220 W power cap | holds the dense weights, the KV cache and a cache of the hottest experts |
| CPU | AMD Ryzen 5 7600, 6 cores / 12 threads | computes the experts that are not resident on the GPU |
| RAM | 64 GB DDR5 | the experts that do not fit in VRAM live here |
| OS / stack | CachyOS, ROCm 10.2, no CUDA | the whole point: AMD, not NVIDIA |

The model is about 37 GiB in the quantization served, of which roughly 18 GiB is dense weights and the rest is
expert weights. It cannot fit in 16 GB of VRAM in any useful quantization — the point of a mixture-of-experts model
this shape is that you keep the dense parts and the hot experts on the GPU and stream the rest from system RAM.

## How this was measured

Four kinds of measurement, because speed alone says very little about whether a setup is usable:

1. **Speed probe.** One request at each of four prompt depths — about 13k, 69k, 128k and 262k tokens — decoding 256
   tokens. Prefill and decode are reported separately, because they scale differently and the mix is what an agent
   actually experiences.
2. **A 10-task coding suite.** Real repository tasks graded by acceptance tests, not by an LLM judge: a task passes
   only if every acceptance group passes. Nothing is graded on wording.
3. **An agentic suite.** Codebase questions with an answer key, planted bug hunts with hidden reproduction tests, and
   replay tasks built from merged pull requests. These run end to end through a coding agent with thinking on, so they
   measure the whole loop: tool calls, edits, test runs, retries.
4. **An image suite.** 30 generated cases (code screenshots, terminal output, UIs, diagrams, charts, document pages)
   plus samples from public sets.

Throughout every run a hardware logger sampled GPU temperature, clocks, power, VRAM and system RAM every 30 seconds.
That last part matters more than it sounds: a benchmark that runs into thermal throttling or swap is measuring the
machine's limits, not the model's.

## Speed: the engine is the whole story

Qwen4-35B-A3B as Avalon-IQ4K on the Avalon engine at 262,144 tokens of context:

| | 13k | 69k | 128k | 262k |
|---|---|---|---|---|
| Prefill (tokens/s) | 3,572 | 3,678 | 3,579 | 3,426 |
| Decode (tokens/s) | 110.5 | 121.7 | 115.9 | 104.6 |

Two things stand out. Prefill is essentially **flat from 13k to 262k** — there is no depth cliff — and decode stays
between **105 and 122 tokens/s** across that whole range. For an agent that reads a repository into context and then
works inside it, this is the shape you want: the expensive long-prompt step costs about the same at 262k as at 13k,
taking roughly 77 seconds instead of 4.

Against the alternatives on the same machine:

- **1.2–1.3× faster prefill and 1.4–1.5× faster decode** than the next best setup (Strata q4-lite with Unsloth's
  UD-Q4_K_XL half-way quant: 2,782–2,915 tokens/s prefill, 79–82 tokens/s decode, 256k context).
- **1.5–1.6× faster prefill** than the same engine running Qwen3.8-Flash-Next, a larger model.
- **3.5× faster prefill at 13k and more at depth** than [llama.cpp](https://github.com/ggml-org/llama.cpp) with the
  experts offloaded to the CPU via `--n-cpu-moe`: 3,572 against 1,017 tokens/s, widening to 3,579 against 588–728 at
  128k. Decode is 110.5 against 57.7 at 13k and 104.6 against 33.9–41.6 at 128k — and llama.cpp's offloaded
  configurations were capped at 150k of context, while Avalon holds 262k.

The last row is the headline. Both engines put the experts in system RAM, but llama.cpp's offload path loses most of
its speed as the prompt grows, while [Avalon](https://github.com/freriadoc/Avalon) — a llama.cpp fork built
specifically for "dense weights and the hot experts on the GPU, the rest in RAM" — stays flat. Different software,
same silicon, several times the throughput.

Memory, for reference, at 262k context: **16.8 GB VRAM and 40.6–44.2 GB of system RAM in use**. The next-best engine
needed about 31 GB of RAM but was slower; serving the larger model on the same engine needed 57–59 GB and was also
slower.

## What the tuning sweep changed

The winning configuration was not the most obvious one. Seven variants of the same model, same engine, same 262k
context:

| Variant | Prefill 13k / 69k / 128k / 262k (tokens/s) | Decode 13k / 69k / 128k / 262k | System RAM |
|---|---|---|---|
| `-b 32768 -ub 32768` | 3,364 / 3,451 / 3,538 / 3,408 | 110.3 / 104.0 / 116.1 / 101.3 | 41.5–45.3 GB |
| `-b 16384 -ub 16384` | 3,160 / 3,583 / 3,522 / 3,348 | 92.7 / 114.1 / 115.0 / 102.5 | 40.7–44.5 GB |
| **`-b 8192 -ub 8192`** | **3,572 / 3,678 / 3,579 / 3,426** | **110.5 / 121.7 / 115.9 / 104.6** | 40.6–44.2 GB |
| `-b 4096 -ub 4096` | 3,299 / 3,312 / 3,342 / 3,197 | 107.9 / 116.3 / 113.5 / 101.0 | 40.5–44.1 GB |
| `-ub 32768`, 3 draft tokens | 3,589 / — / 3,542 / — | 103.8 / — / 113.3 / — | 41.5–42.1 GB |
| `-ub 32768`, 4 draft tokens | 3,474 / — / 3,533 / — | 103.5 / — / 113.7 / — | 41.6–42.2 GB |
| `-ub 32768`, **no speculative decoding** | 2,613 / — / 3,648 / — | 74.6 / — / 81.4 / — | 39.2–39.8 GB |

Three lessons:

- **Speculative decoding is worth more than any batch-size tuning.** Turning off the model's built-in MTP draft model
  costs about a third of decode speed (74.6 against 110.5 tokens/s at 13k). Going *deeper* than 2 draft tokens,
  however, buys nothing and costs a little: speculative decoding only pays when the acceptance rate stays high.
- **A mid-size ubatch wins.** 8192 gave the best combination at every depth; 32k was not better, 4k lost about 10 %
  of prefill at long context. The differences are small next to the engine choice, but they are free.
- **Drafting is not automatically good.** On the larger Qwen3.8 model the same engine, with an n-gram drafter added
  on top of MTP, *halved* decode at depth (37.3 tokens/s at 69k, against 97.7 at 13k with MTP alone). A drafter that
  guesses from context can guess wrong; measure the acceptance rate, not the feature list.

## Quality: it is a coding model, and a fast one

Speed with bad output is worthless, so every configuration that won on speed went through the quality suites. The
summary, with the full tables, is in the image below:

[![Coding suite, agentic benchmark and image-understanding results](/assets/images/benchmark-quality.png)](/assets/images/benchmark-quality.png)

- **Coding suite:** 10/10 tasks passed, and across three full repeat runs 28 of 30. One task — a layered-configuration
  merge with deletion markers — is genuinely weaker: 4 passes in 6 runs. Every other task passed in every run.
- **Agentic, end to end:** on codebase questions it scored 2/2 tasks and 50/50 checks in 61 seconds, against 0/2 tasks
  (scoring 0.96 and 0.98 — near misses) and 153 seconds for the larger Qwen3.8 model. On the debugging tasks the two
  are equal at 10/12 but Qwen4 takes 600 seconds against 1,014 — roughly 2× faster for the same quality. On replay
  tasks the larger model was more thorough (3/3 against 2/3), at nearly three times the wall-clock time.
- **Images:** with the vision encoder loaded, 93.3 % on the practical set, 99.4 % on DocVQA, 90 % on OCR-style text,
  80 % on charts, 74 % on MMMU and 62 % on UI screen-grounding. Vision costs the same VRAM and about 7 % of decode
  speed at full context, so it stayed on.

This is the useful part of the exercise: the fastest configuration was also the one that passed the most quality
checks. On this machine there was no speed/quality trade-off to make.

## Two things the benchmark taught me about benchmarking

- **Behaviour checks matter, not wording.** One debugging task failed in *every* run, for every model, because its
  hidden test only accepted one exact error message. Models that fixed the actual bug in a different, equally correct
  way were scored as failures. A grader that matches strings measures string-matching.
- **Context length is a quality parameter.** With stock llama.cpp limited to 150k, two tasks failed through context
  compaction — the agent lost part of its earlier context and then lost the plot. At 262k the same engine passed
  both, at about 40 tokens/s decoding. A shorter context does not just truncate the prompt; it changes what the agent
  can do.

And one thing I still cannot explain: during the first long quality run the server stopped answering requests after
about an hour and a half, with no GPU fault in the kernel log and no thermal event in the hardware samples. Replaying
the exact request that hung, and several hours of later soak and agentic load, never reproduced it. It is recorded as
one unexplained event, not a fix — which is the honest state of that particular question.

Hardware-wise the machine was fine throughout: 963 samples over an overnight agentic run, GPU junction peak 95 °C,
CPU 80 °C, available RAM never below 4.3 GiB, no faults, no throttling.

## Reproducing it

The winning setup is one command (model paths abbreviated):

```bash
llama-server -m qwen4/Qwen4-35B-A3B-Avalon-IQ4K-00001-of-00003.gguf \
  --jinja -c 262144 -b 8192 -ub 8192 -fa on -ctk q8_0 -ctv q4_0 --parallel 1 \
  -md qwen4/mtp-Qwen4-35B-A3B-Q8_0.gguf --spec-type draft-mtp \
  --spec-draft-n-max 2 -ubd 1024 -ctkd q8_0 -ctvd q8_0 \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0 --presence-penalty 0.0
```

Built from Avalon at commit `fb78456`, on ROCm 10.2. The KV cache is quantized (`q8_0` keys, `q4_0` values) — which
is what makes 262k of context fit in 16.8 GB of VRAM alongside the dense weights and the expert cache.

## Caveats

- **One machine, one GPU.** These are single-run measurements on a consumer desktop, not a lab rig; treat the ratios
  as indicative, not exact.
- **Quality numbers are pass counts over a handful of repeats**, not statistically robust means. That is why the
  weaker task shows as 4/6 rather than as a single pass or fail.
- **Smaller quants at lower context** (a 2-bit quant held entirely in VRAM at 64k) were faster in one narrow sense —
  1,775 tokens/s prefill and 103.7 tokens/s decode — but 64k of context is not enough for real repository work, so
  that setup did not compete on the thing that mattered.
- **The alternative engines are not bad**, they are simply aimed elsewhere. Strata offers a one-click install for
  every platform and is second-fastest on this model; stock llama.cpp is portable everywhere and is the reference
  implementation. On this specific hardware, doing this specific job, the specialized fork won by a wide margin.
