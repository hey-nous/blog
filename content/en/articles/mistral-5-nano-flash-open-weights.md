---
title: Mistral 5 Nano runs a frontier model on one GPU
slug: mistral-5-nano-flash-open-weights
locale: en
translationGroupId: mistral-5-nano-flash-open-weights
translationStatus: original
dek: Mistral released Mistral 5 Nano and Flash as open-weight previews on December 17, 2026, pretrained with NVIDIA. Nano fits on a single H100 or H200, Flash aims at DeepSeek and Qwen, and both carry a licence carve-out worth reading.
format: news
topics: [AI, models, open weights, Mistral]
author: hey.nous
publishedAt: 2026-12-18
updatedAt: 2026-12-18
readingMinutes: 4
cover:
  src: /assets/covers/cover-mistral-5-nano-flash-open-weights.jpg
  alt: Illustration of a small glowing model core sitting on a single GPU chip beside a much larger stacked model
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Mistral released previews of Mistral 5 Nano (95.2B parameters, 6.7B active) and Mistral 5 Flash (422.1B, 24.1B active) on December 17, 2026, pretrained jointly with NVIDIA through the Nemotron Coalition.
  - Nano is rated to run on a single NVIDIA H100 or H200. Flash needs eight H100s, four H200s, or two B200 or B300 GPUs to self-host.
  - Mistral reports Flash at 40.4 and Nano at 35.7 on the Artificial Analysis Intelligence Index, close to DeepSeek V4.1 Flash at 40.6. Those are maker-reported scores, not independent runs.
  - Preview API pricing is $0.21 per million input tokens and $0.60 output for Flash, exactly half for Nano. Weights are on Hugging Face.
  - The modified MIT licence is free for most use, but model-as-a-service businesses and groups over $1 billion in annual revenue need a separate commercial licence.
primarySources:
  - title: "Mistral 5. Nano and Flash (Mistral)"
    url: https://mistral.ai/news/mistral-5/
    publishedAt: 2026-12-17
  - title: "Mistral drops Mistral 5 Flash and Nano as open weights (GPUJournal)"
    url: https://gpujournal.ai/story/mistral-5-flash-nano-nemochonk-open-weights-dec-17
    publishedAt: 2026-12-17
relatedSlugs: [mistral-large-4-le-chonk, deepseek-v41-flash-1214]
status: published
seo:
  title: Mistral 5 Nano and Flash open weights | hey.nous
  description: Mistral 5 Nano fits a frontier-class model on one GPU and Flash targets DeepSeek. Specs, prices, licence fine print, and what is still preview.
---

Mistral's new open models make one claim above all: frontier-class intelligence no longer needs a frontier-sized machine, and the smaller of the pair runs on a single GPU.

## What happened

Mistral announced previews of the Mistral 5 family, nicknamed the NemoChonks, on December 17, 2026. ==Mistral 5 Nano== has 95.2 billion parameters with 6.7 billion active per token. ==Mistral 5 Flash== has 422.1 billion with 24.1 billion active. Both are mixture-of-experts models, take text and image input, and carry a context window of about one million tokens.

The unusual part is who built them. Both were pretrained jointly by Mistral and NVIDIA through the Nemotron Coalition, on NVIDIA's DSX AI Factory Platform, then post-trained by Mistral alone. NVIDIA is no longer just the company selling Mistral the chips. Its data and pretraining team are inside the model.

Mistral says Flash matches the latest models from DeepSeek, GLM, and Qwen at a significantly smaller size, and reports a score of 40.4 on the Artificial Analysis Intelligence Index. Nano scores 35.7 on the same index in Mistral's reporting. For scale, the comparison table puts DeepSeek V4.1 Flash 1214 at 40.6, just ahead of Flash.

:::peringatan
Those scores come from Mistral's own announcement and model cards. No independent evaluation had been published at launch, and both models are labelled previews. Treat the rankings as a claim to verify, not a settled result.
:::

## The hardware is the headline

Nano's weights occupy about 63 GB in a compressed 4-bit format, and Mistral's model card says it runs on a single NVIDIA H100 or H200. That is still a data-centre GPU, not a gaming card, but it is one card instead of a rack. Flash is the opposite end: about 258 GB of weights, needing eight H100s, four H200s, or two newer B200 or B300 GPUs.

That split is the strategy. Nano is for teams that want to run a capable model on their own infrastructure, including for cyber defence work Mistral highlights heavily. Flash is for heavier coding and agent workloads where you would otherwise rent a much larger Chinese open model or pay a closed API.

Pricing follows the same split. In preview, Flash costs $0.21 per million input tokens and $0.60 per million output tokens on Mistral's API, with cached input at $0.025. Nano costs exactly half on each line. The weights are downloadable from Hugging Face, and both models are also on OpenRouter and in Mistral Vibe for paid users.

## What it means for you

If you self-host, Nano is the one to test first. A single-card model in this class changes the maths for private deployments, where data cannot leave your building and a multi-GPU node was previously the entry ticket. The catch on day one is serving: the models need Mistral's own vLLM fork, not upstream vLLM, so budget some integration time.

Read the licence before you build a business on it. The ==Mistral 5 Ecosystem Open-Weight License== is a modified MIT licence, free to use, modify, and deploy for most people. But if you run a model-as-a-service business, or your group makes more than $1 billion in revenue over 12 months, you need a separate commercial licence from Mistral first. Running the weights for your own work is fine. Selling inference on them is the carve-out.

What is still unclear: when the previews become final releases, what changes after external red-teaming results arrive in early January, and whether independent benchmarks confirm Mistral's numbers. Mistral also warns the models can hallucinate and are weaker in languages beyond its supported set, so test in your own language before trusting them with production work.
