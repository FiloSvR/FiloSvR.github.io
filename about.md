---
layout: page
title: About
permalink: /about/
---

I run local language models on a home desktop — an AMD RX 7800 XT (16 GB), a Ryzen 5 7600 and 64 GB of RAM — and
write down what the measurements actually say. The focus is on the parts that are easy to get wrong: which engine,
which quantization, how much context, and which "faster" settings only look faster until you test them on realistic
prompts.

The benchmark harness behind these posts is a small set of Python scripts: a speed probe at fixed prompt depths, a
10-task coding suite graded by acceptance tests, an agentic suite (codebase questions, planted bugs, replays of merged
pull requests), an image-understanding suite, and a hardware logger that samples temperatures, clocks and memory
throughout every run, so a "fast" result can be checked against the thermal and memory state that produced it.
