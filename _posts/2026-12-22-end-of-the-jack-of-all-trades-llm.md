---
layout: post
title: "The end of the jack of all trades LLM?"
description: "Ten benchmarks, four winners: why the newest model is no longer a safe default for every kind of work."
image: /assets/images/end-of-the-jack-of-all-trades-llm-1.png
---

Claude Opus 5.6 and Sonnet 5.6 came out this week. When I looked at the release post, two of my favorite benchmarks were missing: GDPval-AA v2.1 and AA-Briefcase v1.1, both from Artificial Analysis. I find them helpful because they cover a wide range of knowledge work tasks, and as it turns out, that is exactly where the older models still win.

![Table of ten AI benchmarks. Opus 5.6 leads all four Code tests, while the six Cowork tests are split between Gemini 4 Neon, Opus 5.5, Sonnet 5.5 and Opus 5.6.](/assets/images/end-of-the-jack-of-all-trades-llm-1.png)

The newest model is no longer a safe default for every kind of work. The benchmarks split into two groups: Code and Cowork.

For Code, the answer is easy. Opus 5.6 has the top score on all four tests.

For Cowork, six tests produced four different winners and something I found interesting was that the older models lead three Cowork-related knowledge-work tests:

- Business workflows: Gemini 4 Neon
- Knowledge work: Opus 5.5 on one test, Sonnet 5.5 on two
- Legal and healthcare: Opus 5.6


To be fair, Opus 5.6 is still the stronger all-rounder, but I am wondering out loud if the jack of all trades LLM is coming to an end. By jack of all trades, I mean the single model that is the best at coding and knowledge work. We all have experienced this in our personal careers as well. Being a jack of all trades is a great way to get started, but eventually you need to specialize. The frontier model makers might be reaching that point with their new releases as well. I could see a future where we have more specialized LLMs for Code and Cowork, and maybe even more specialized models down the line.

I started to build my own benchmarking process to test new models before I switch. I run five tasks that cover a range of work that I typically do, and I compare the results to my current model. Today I had Opus 5.5 and 5.6 summarize the Anthropic release notes and compared their outputs. If the new model is better, then I switch. If not, I stick with my current model.

Have you developed your own benchmarking process? If so, I would love to hear about it.

## Sources

- [Anthropic launches Claude Opus 5.6 and Sonnet 5.6](https://the-decoder.com/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-with-improved-computer-use-and-spatial-reasoning/), The Decoder, December 2026 (all scores in the graphic)
- [Claude Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6), Anthropic, December 2026

The Code and Cowork grouping is mine, not the benchmark makers'. For GDP.pdf, only Claude Opus and Sonnet scores were reported.
