---
title: Anthropic will block Claude from pretraining research
slug: anthropic-blocks-pretraining-research-opus
locale: en
translationGroupId: anthropic-blocks-pretraining-research-opus
translationStatus: original
dek: Starting with its next Opus model, Anthropic will refuse help with the first stage of building large language models, and it has already changed how it trains public models to slow their progress at that work.
format: news
topics: [AI, Anthropic, safety]
author: hey.nous
publishedAt: 2026-12-21
updatedAt: 2026-12-21
readingMinutes: 4
cover:
  src: /assets/covers/cover-anthropic-blocks-pretraining-research-opus.jpg
  alt: Illustration of a navy gate closing across a glowing orange path of stacked model layers
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Anthropic said on December 18, 2026 that starting with its next Opus model, Claude will block research on ==pretraining==, the first stage of building large language models.
  - The block covers pretraining data, tokenizers, model architectures, optimizers, and scaling at all model sizes, for all users by default.
  - Blocked work will be shown to the user and fall back to an earlier Claude model, automatically in Anthropic's apps and by opt-in through the API.
  - Anthropic says it has also changed how it trains public models since Claude Fable 5.2, to keep them from advancing substantially beyond Claude Opus 5.5 at LLM research.
  - Coding and machine-learning work on non-LLM models is not targeted, and Anthropic's internal research models do not carry these limits.
primarySources:
  - title: "Expanding our safeguards on AI research (Anthropic)"
    url: https://www.anthropic.com/news/expanding-safeguards-ai-research
    publishedAt: 2026-12-18
  - title: "Anthropic Claude Pretraining Block: What the Next Opus Will Refuse (Fresh Synapse)"
    url: https://freshsynapse.com/articles/anthropic-claude-pretraining-block-next-opus-2026-12-20/
    publishedAt: 2026-12-20
relatedSlugs: [openai-anthropic-ai-limits, anthropic-denies-claude-sabotage]
status: published
seo:
  title: Anthropic blocks pretraining research | hey.nous
  description: Anthropic's next Opus will block LLM pretraining research for all users. What is covered, how fallback works, and what stays allowed.
---

Anthropic's next Opus model will be deliberately worse at one job than the model before it: helping anyone build a large language model.

## What happened

In a post published on December 18, 2026, co-founder and Responsible Scaling Officer Sam McCandlish announced that starting with its next Opus model, Anthropic will block work on ==LLM pretraining data, tokenizers, model architectures, optimizers, and scaling==, at all model sizes. Anthropic is starting there, McCandlish wrote, because it judges those areas to carry the greatest risk.

Most reinforcement learning and kernel work will not be blocked on the next Opus, though he expects more blocks in future models, possibly including reinforcement learning. Coding and machine-learning work on models other than LLMs, such as financial models, recommendation systems, or fraud prevention tools, is explicitly not targeted.

The blocks will be visible, and blocked work will fall back to an earlier Claude model, automatically in Anthropic's apps and as an opt-in for API developers. They apply to all users by default, partly because Anthropic says it often cannot tell who is behind a request. Anthropic admits the blocks will be imperfect and may flag work it did not mean to block, especially work related to LLM training.

:::info Pretraining
Pretraining is the first stage of building a large language model, where the model learns from a large body of data before later tuning. Anthropic's block targets research that makes that stage more effective, not ordinary use of a finished model.
:::

## The quieter second measure

The block is only half the policy. Since launching Claude Fable 5.2 in November, Anthropic says it has made targeted changes to how it trains publicly released models, to slow how quickly each new model improves at developing ==pretraining methods, AI architectures, and kernels==. Both measures aim to keep released models from advancing substantially beyond Claude Opus 5.5 in this area.

McCandlish draws a line between the two tools. Blocks react to requests. Training changes are part of the model itself and work by limiting what Claude knows, not by targeting how it acts. In Anthropic's own internal evaluation, Fable 5.2 was at least as honest as a version trained without the changes, and within noise of it on hallucination, general coding, and traditional machine-learning work. That is Anthropic's claim, not an independent result.

The argument rests on what McCandlish calls ==compute multipliers==: algorithmic improvements that let a model reach the same capability with fewer chips. Ideas spread faster than chips, he argues, and a multiplier that once took humans over a year to find might now be found by a state-of-the-art model in hours.

## What it means for you

If you use Claude for ordinary coding, writing, or machine learning outside LLMs, Anthropic says nothing here targets your work, though false positives near LLM training are possible. If you research how LLMs are built, the newest Opus will refuse that slice and hand you to an older model instead.

The harder question is the asymmetry. Anthropic's internal research models do not have these limits. McCandlish's answer is control: discoveries made internally can be guarded, tested, and slowed, while discoveries made by customers cannot. He also notes Anthropic delayed its next major pretraining run by at least six weeks, mainly for model-weight security and alignment, and is testing a 14-day waiting period before using new frontier models on capabilities research.

What is still unclear: Anthropic has not named the next Opus model or given a release date, so nobody outside the company knows when the block starts in practice. How accurate the blocks will be, and how much legitimate research falls back to older models, is also untested. Anthropic says it expects the approach to be unpopular. On the evidence in its own post, that part is probably right.
