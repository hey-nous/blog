---
title: Amazon releases Ergo, its first open-weights frontier model
slug: amazon-ergo-open-weights-model
locale: en
translationGroupId: amazon-ergo-open-weights-model
translationStatus: original
dek: On December 1, 2026, Amazon introduced Ergo at AWS re:Invent, a 1.1-trillion-parameter model for coding and AI agents that anyone can download. It is fast, cheap on Bedrock, and deliberately not open source. Here is what was actually released, and what the fine print says.
format: news
topics: [AI, models, open weights]
author: hey.nous
publishedAt: 2026-12-03
updatedAt: 2026-12-03
readingMinutes: 4
cover:
  src: /assets/covers/cover-amazon-ergo-open-weights-model.jpg
  alt: Abstract illustration of a large open gate releasing glowing code blocks, navy and orange on a cream background
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - On December 1, 2026, Amazon introduced Ergo at AWS re:Invent, a 1.1-trillion-parameter model built for software engineering and long-running agent work, and released its weights for anyone to download.
  - Ergo is a mixture-of-experts model with 55 billion parameters active per token, a 1-million-token context window, and up to 128,000 tokens of output.
  - On Amazon Bedrock it costs $1 per million input tokens and $3 per million output tokens, running at over 400 output tokens per second on Amazon's Trainium3 chips.
  - Amazon says Ergo ranks first among US open-weights models on all seven coding benchmarks it reports, but those are Amazon's own numbers and the model still trails the best closed models.
  - Open weights is not open source: Ergo ships under Amazon's own license, which permits commercial use and fine-tuning but carries its own conditions.
primarySources:
  - title: "Introducing Amazon Ergo: A fast, cost-effective open-weights model (About Amazon)"
    url: https://www.aboutamazon.com/amazon-ergo
    publishedAt: 2026-12-01
  - title: "Amazon releases free coding AI tool Ergo that takes on Anthropic, a company it backs (CoinDesk)"
    url: https://www.coindesk.com/markets/2026/12/02/amazon-releases-free-coding-ai-tool-ergo-that-takes-on-anthropic-a-company-it-backs
    publishedAt: 2026-12-02
relatedSlugs: [crowdstrike-aws-falcon-guardian, kimi-hosted-agents, openai-gpt-62-astra-sol]
status: published
seo:
  title: Amazon Ergo: open-weights AI model for coding | hey.nous
  description: Amazon released Ergo, a 1.1T open-weights model for coding and agents, at re:Invent. The specs, the Bedrock price, and why it is not open source.
---

## What happened

On December 1, 2026, Amazon introduced ==Ergo== at AWS re:Invent in Las Vegas, its first frontier model built in-house by the Amazon Frontier Model Research team. It is an agentic reasoning model designed for software engineering and long, multi-step agent work, and the headline is not just what it can do. It is that you can download it and run it yourself.

Ergo is a ==mixture-of-experts== model with 1.1 trillion parameters in total, but only 55 billion of them switch on for any single token. That design is the point: most of the network stays idle on each step, which keeps inference fast and cheap. The model takes up to 1 million tokens of context and can produce up to 128,000 tokens of output in a single run. It is text-only in this release, so it cannot look at screenshots, diagrams, or photos.

The weights are on Hugging Face under the Amazon-FMR/Ergo repository, in three precisions: a 626 GB MXFP4 build, a 1.17 TB MXFP8 build, and a 2.22 TB BF16 build. Amazon says the model works with vLLM and SGLang from day one, and it is also live on Amazon Bedrock and in Kiro, Amazon's developer workspace.

## Speed and price on Bedrock

On Bedrock, Ergo runs on Amazon's own ==Trainium3== chips at more than 400 output tokens per second, and costs $1 per million input tokens and $3 per million output tokens, with cached input at $0.03 per million tokens. Amazon says that is not introductory pricing. A faster Turbo mode, pairing Trainium3 with a specialized SRAM-based chip called Trainium3SR, can reach up to 2,200 output tokens per second, but it is in limited preview with pricing still to come.

Amazon also says Ergo is fast and cheap per task, not just per token. On its internal AI software engineering benchmark, Ergo averaged 14.3 minutes and $1.41 per task, which Amazon describes as 50 percent faster than Kimi K3.1 Pro at about 10 percent lower cost. On Bedrock, Amazon promises zero data retention: prompts and outputs are not stored and are never used to train models.

## Open weights, not open source

The distinction matters, and Amazon is careful about it. Ergo is ==open-weights==, not open source. The weights are free to download, fine-tune, modify, and build into commercial products, but they ship under Amazon's own Ergo Open-Weights License, not Apache 2.0 or MIT. The license carries its own conditions, including terms for companies that want to offer the model as a hosted service, so read it before building a business on it.

:::info Open weights vs open source
An open-weights model publishes its trained parameters, so anyone can download and run it. Open source, under the Open Source Initiative's definition, also requires the code used to train and run the model and enough data information to build a substantially equivalent system. Ergo ships the weights only, which is why Amazon calls it open-weights and not open source.
:::

## The benchmarks, with the caveat attached

Amazon reports that Ergo ranks first among US open-weights models on all seven coding benchmarks it publishes, and first or second among all open-weights models it compares against. On DeepSWE, a software engineering benchmark, Ergo scored 74.2 percent, second among the models compared, behind Kimi K3.1 Pro. On FMR-Bench, Amazon's internal collection of held-out real-world tasks drawn from its own businesses, Ergo scored 65.4 on the AI software engineering evaluation and beat every open-weights model tested, as well as the previous generation of closed models, GPT-5.5 and Opus 4.8.

Those are Amazon's own numbers, and no independent group has finished testing the model yet. Amazon's own framing is candid about the gap: its executives say Ergo is not quite as good as the latest generation of closed-weight models, but it is close. Amazon also says it built the infrastructure behind Ergo from scratch in 11 months, pretraining on large GPU clusters and post-training on a mix of accelerators including Trainium.

:::ringkasan
Amazon's first in-house frontier model is a download, not just an API. Ergo is a 1.1-trillion-parameter coding and agent model with open weights, a 1-million-token context window, and Bedrock pricing of $1 per million input tokens and $3 per million output tokens. It leads US open-weights models on Amazon's own benchmarks, trails the best closed models, and ships under Amazon's own license rather than an open-source one.
:::

## What it means for you

If you run coding agents, Ergo gives you a new option at the cheap end of the frontier: a model you can call through Bedrock at $1 and $3 per million tokens, or take with you and self-host. The 626 GB smallest download means self-hosting is a server-room job, not a laptop one, so most teams will meet Ergo through Bedrock or Kiro first. The zero data retention promise on Bedrock is the other practical draw for companies that do not want their prompts leaving their cloud.

For the open-model market, Ergo is a US answer to a race Chinese labs have led. Moonshot's Kimi K3.1 Pro still beats Ergo on several of Amazon's own charts, and the model arrives as Amazon consolidates its in-house efforts behind fewer frontier projects. The interesting test is not the launch week benchmarks. It is whether developers actually fine-tune and deploy a 626 GB model, or whether the weights mostly serve as a signal that Amazon is now a model builder, not just a model host.

:::peringatan
Benchmarks in the announcement are Amazon's own, measured on benchmarks Amazon chose, and Ergo still trails the latest closed models by Amazon's own admission. Also note the knowledge cutoff: the Hugging Face and Bedrock model cards give different dates, June and May 2026, so check the card for the version you use before trusting Ergo on anything recent.
:::

## What is still unclear

Independent evaluations have not landed yet, so the real ranking of Ergo against GPT-6, Claude, and Kimi K3.1 Pro is still to be settled by third parties. Regional availability on Bedrock is not listed in the announcement, so check the console for your region. Turbo mode pricing is unannounced, and the full conditions of the Ergo Open-Weights License, especially for hosted services, will only become clear once lawyers and early adopters have read it in practice. The model is available now, so the answers to those questions will arrive quickly.
