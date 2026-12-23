---
title: "The end of the jack of all trades LLM?"
description: "Ten benchmarks, four winners: why the newest model is no longer a safe default for every kind of work."
status: drafting
idea: end-of-the-jack-of-all-trades-llm
register: essay
ai_draft: true
image: /assets/images/end-of-the-jack-of-all-trades-llm-1.png
---

Is this the end of the jack of all trades LLM?

Claude Opus 5.6 and Sonnet 5.6 came out this week. I compared them with the 5.5 models on ten benchmarks and split the results by how I'd use them: Code and Cowork.

![Table of ten AI benchmarks. Opus 5.6 leads all four Code tests, while the six Cowork tests are split between Gemini 4 Neon, Opus 5.5, Sonnet 5.5 and Opus 5.6.](/assets/images/end-of-the-jack-of-all-trades-llm-1.png)

For Code, the answer is easy. Opus 5.6 has the top score on all four tests.

For Cowork, six tests produced four different winners:

- Business workflows: Gemini 4 Neon
- Knowledge work: Opus 5.5 on one test, Sonnet 5.5 on two
- Legal and healthcare: Opus 5.6

The knowledge work results surprised me most. These tests are the closest to everyday office work, and the older models lead all three. On GDPval-AA, Opus dropped from 1866 to 1766 with the new version.

To be fair, Opus 5.6 is still the stronger all-rounder. It more than doubled its predecessor's score on business workflows, from 27% to 63%. And one release isn't a trend.

But "just use the newest model" is no longer a safe default. My take:

1. Pick the model by task, not by release date.
2. Test it on your own work before you switch. Benchmarks don't know your documents, connectors or prompts.
3. Give someone ownership of that decision, because it will change with every release.

The jack of all trades isn't dead. The default model might be.

## Sources

- [Anthropic launches Claude Opus 5.6 and Sonnet 5.6](https://the-decoder.com/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-with-improved-computer-use-and-spatial-reasoning/), The Decoder, December 2026 (all scores in the graphic)
- [Claude Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6), Anthropic, December 2026

The Code and Cowork grouping is mine, not the benchmark makers'. For GDP.pdf, only Claude Opus and Sonnet scores were reported.
