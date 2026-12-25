---
title: Tencent's Hy4.1 flash is open, cheap, and can use a PC
slug: tencent-hy41-flash-open-weights
locale: en
translationGroupId: tencent-hy41-flash
translationStatus: original
dek: Tencent released Hy4.1 flash as open weights on December 24, 2026, a 220B multimodal model with only 12B active per token, a 1M context window, and the same API price as Hy4 flash. The catch is the licence and the hardware.
format: news
topics: [AI, Tencent, models]
author: hey.nous
publishedAt: 2026-12-25
updatedAt: 2026-12-25
readingMinutes: 4
cover:
  src: /assets/covers/cover-tencent-hy41-flash-open-weights.jpg
  alt: Illustration of a small orange sphere moving through a large navy lattice of connected nodes on a cream background
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Tencent released Hy4.1 flash and an INT4 build as open weights on December 24, 2026, on Hugging Face, ModelScope, and AtomGit.
  - The model has 220B total parameters but only about 12B active per token, takes text and image input, and supports a context window of up to 1,048,576 tokens.
  - Tencent reports 74.9% task success on OSWorld 2.1 computer use, up 6.8 points from Hy4 flash, and says the hosted price is unchanged from Hy4 flash.
  - The weights use the custom Tencent Hy License, not Apache 2.0, with extra commercial terms for large model-as-a-service businesses.
  - Self-hosting is server work. Tencent's own vLLM recipe uses tensor parallelism across 8 GPUs.
primarySources:
  - title: "tencent/Hy4.1-flash model card (Tencent Hunyuan, Hugging Face)"
    url: https://huggingface.co/tencent/Hy4.1-flash
    publishedAt: 2026-12-24
  - title: "Tencent releases Hy4.1 flash: a 220B open-weight multimodal MoE (GPUJournal)"
    url: https://gpujournal.ai/story/tencent-hy4-1-flash-open-weights-dec-24
    publishedAt: 2026-12-24
relatedSlugs: [kimi-k3-2-flash, tencent-hy4-vision-computer-use]
status: published
seo:
  title: Tencent Hy4.1 flash open weights, 1M context | hey.nous
  description: Hy4.1 flash is a 220B open-weight model with 12B active per token and a 1M window. Price, computer-use claims, licence, and hardware needs.
---

Tencent's cheapest tier just got much stronger on paper: ==Hy4.1 flash== is out as open weights with a million-token window, image input, and computer use, at the same hosted price as the model it replaces.

## What happened

Tencent released Hy4.1 flash and a quantized Hy4.1 flash-INT4 build as ==open weights== on December 24, 2026, publishing them on Hugging Face, ModelScope, and AtomGit. Tencent calls it its most cost-effective Hy model to date.

The headline numbers need unpacking. The model has 220B total parameters, but only about ==12B active per token==. That split is the whole design: a 155.5B mixture-of-experts backbone where each token activates 16 of 512 routed experts, plus 63.5B of Engram n-gram embedding tables, a 0.43B vision encoder, and a built-in 0.85B drafter for speculative decoding. It accepts text and image input, generates text, and supports a context window of up to 1,048,576 tokens.

Tencent says the gains came from scaled-up post-training rather than a new base model, with its WorkBuddy agent harness brought into the reinforcement learning loop. The claimed improvements are in everyday knowledge work such as slides, documents, and spreadsheets, in frontend development, and in computer use. On OSWorld 2.1, Tencent reports a 74.9% task success rate, up 6.8 points from Hy4 flash. Computer use with the model is available in WorkBuddy, Tencent's desktop agent.

:::ringkasan
Open weights, 220B total and about 12B active, 1M context, text and image in. Tencent's own computer-use score is 74.9% on OSWorld 2.1, and the hosted price did not move.
:::

## The price, the licence, and the hardware

Tencent says Hy4.1 flash is priced the same as Hy4 flash. Independent coverage puts that at $0.07 per million input tokens and $0.281 per million output tokens, which is cheap for a model in this class. Treat the per-token price with some care, though: a model that thinks longer can cost more per finished task even at the same token rate, and that is exactly the kind of number launch posts do not show.

Two practical limits matter more than the benchmark table. First, the licence. The weights ship under the ==Tencent Hy License==, a custom licence derived from Apache 2.0 with additional commercial terms. Large model-as-a-service businesses need a separate written licence. That is permissive for most self-hosting, but it is not Apache 2.0, and anyone planning to sell access should read the commercial clause before building on it.

Second, the hardware. Open weights does not mean laptop weights. Tencent's own vLLM recipe serves the INT4 build with tensor parallelism across 8 GPUs, and prebuilt vLLM and SGLang images are provided. Transformers support is still a pull request that Tencent says will merge soon. For most teams, the hosted API is the realistic route today, and the weights are an option for organisations with real serving infrastructure.

## What it means for you

If you already use cheap flash-tier models for high-volume work, this is a straightforward test: same price as its predecessor, a much longer window, image input, and stronger claimed agent skills. Run your own tasks through it before trusting the OSWorld number, because every quality figure so far is Tencent's own and there is no independent evaluation yet.

Tencent is also candid about two limits worth planning around. Multi-app coordination and specialised professional workflows remain, in its words, active areas of improvement, so single-app tasks like web navigation, form filling, and file organisation are the safer bet. And its base model trails the larger Hy4 base on most knowledge tests in Tencent's own table, with a disclaimer that synthetic instruction data in mid-training can distort few-shot scores.

What is still unclear: independent benchmark results, real cost per finished task once token counts are included, and how the licence clause will be applied in practice. The release itself is solid and verifiable. Whether Hy4.1 flash is as good as its card says is the part still waiting for outside evidence.
