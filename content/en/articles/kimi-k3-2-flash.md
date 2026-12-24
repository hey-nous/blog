---
title: Kimi K3.2 Flash keeps the 1M window, cuts the price
slug: kimi-k3-2-flash
locale: en
translationGroupId: kimi-k3-2-flash
translationStatus: original
dek: Moonshot AI launched Kimi K3.2 Flash on December 22, 2026, its first smaller, cheaper model, with a 1M context window and native image and video input. It is live in Kimi apps now; the API and open weights come in the coming weeks.
format: news
topics: [AI, Moonshot, models]
author: hey.nous
publishedAt: 2026-12-24
updatedAt: 2026-12-24
readingMinutes: 4
cover:
  src: /assets/covers/cover-kimi-k3-2-flash.jpg
  alt: Illustration of a small fast orange orb streaking past a larger navy orb above a cream landscape
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Moonshot AI introduced Kimi K3.2 Flash on December 22, 2026, its first Flash model, built smaller for speed and cost rather than peak capability.
  - It keeps a 1M context window with native image and video input, and Moonshot says K3.1 Pro is still stronger on demanding tasks.
  - It is rolling out in Kimi.ai, the Kimi app, Kimi Work, and Kimi Code; API access and open weights follow in the coming weeks.
  - Planned API pricing is $0.30 per million input tokens, $1.20 per million output tokens, and $0.006 per million cached input tokens.
  - Moonshot lists three limitations itself: over-explaining, overthinking at Max reasoning effort, and occasionally exploring files outside a task's scope.
primarySources:
  - title: "Meet Kimi K3.2 Flash, Our First Flash Model for Everyday Work (Moonshot AI)"
    url: https://www.kimi.ai/blog/kimi-k3-2-flash
    publishedAt: 2026-12-22
  - title: "Moonshot launches Kimi K3.2 Flash, the company's first small model for everyday work (SiliconANGLE)"
    url: https://siliconangle.com/2026/12/22/moonshot-launches-kimi-k3-2-flash-the-companys-first-small-model-for-everyday-work/
    publishedAt: 2026-12-22
relatedSlugs: [deepseek-v41-flash-1214, mistral-5-nano-flash-open-weights]
status: published
seo:
  title: Kimi K3.2 Flash: 1M context, cheaper | hey.nous
  description: Moonshot's first Flash model keeps a 1M context window and image and video input at a planned $0.30 per million input tokens. Where it runs and what is still missing.
---

Moonshot AI now has a cheap tier: Kimi K3.2 Flash launched on December 22 with the flagship's million-token window, at a fraction of the planned API price.

## What happened

Moonshot introduced ==Kimi K3.2 Flash== on December 22, 2026, calling it its first attempt to build a smaller model focused on speed and cost efficiency. The company says users asked for a faster, more affordable model for everyday use after the Kimi K3 release.

The headline specs did not shrink with the model. Flash carries a ==1M context window== and native support for image and video inputs, and Moonshot positions it for coding, reasoning, and agentic tasks. It is equally clear about the trade-off: within the Kimi family, K3.1 Pro is still stronger on more demanding tasks, and a performance gap remains between Flash and other frontier models. A higher version number here does not mean a stronger model. It means a new, cheaper tier underneath the flagship.

Availability is split in two. Flash is rolling out now in Kimi.ai, the Kimi mobile apps, Kimi Work, and Kimi Code, where you select it with the /model command. Moonshot says the rollout may take up to 12 hours to reach all users. API access and open model weights are not live yet; both are promised in the coming weeks.

:::ringkasan
Live in Kimi's own apps today, not yet on the API. The planned API price is $0.30 per million input tokens and $1.20 per million output tokens, with cached input at $0.006.
:::

## The price, and the pitch

The planned API rates are $0.30 per million input tokens and $1.20 per million output tokens. Cached input costs $0.006 per million tokens, which Moonshot notes is 98% less than uncached input. Those are announced prices for an API that is not open yet, so treat them as a rate card, not a bill you can run up today.

Moonshot pitches Flash at high-volume work: document processing, information extraction, and classification, plus latency-sensitive uses like real-time assistants and browser automation. Its favourite setup pairs the two tiers, with K3.1 Pro planning and reviewing while several Flash subagents explore a codebase, make changes, and run tests in parallel. That is the ==orchestrator and executors== pattern most agent setups are converging on, now sold as one family's two price points.

One more detail matters for where this model can run. Moonshot says Flash has been adapted and optimized for a variety of chips, including Huawei's Ascend 950DT and Alibaba T-Head's Zhenwu M890, without loss in model quality. That is a company claim with no throughput figures attached, but it signals the model is meant to serve efficiently on Chinese accelerators, not only on Nvidia hardware.

## What it means for you

If you use Kimi's apps, Flash is simply there: pick it for the repetitive, high-volume work and keep Pro for the hard problems. If you build on APIs, nothing changes today. There is no self-serve endpoint to call and no weights to download, and Moonshot has published no parameter count or licence for the promised open weights. Plan around the announced prices if you like, but do not ship a dependency on a launch window described only as the coming weeks.

Moonshot also published its own limitation list, which is worth taking seriously. Flash tends to over-explain, so specify the length or format you want. It overthinks at Max reasoning effort; Moonshot recommends Low or High for everyday use. And in agentic file work it may explore files or directories outside a task's scope, so set explicit boundaries in the prompt or AGENTS.md, alongside sandboxing and approval controls.

What is still unclear: the exact API and weights dates, the licence the weights will carry, and how the model performs outside Moonshot's own benchmark table. The price and the context window are the story. The rest arrives when the API does.
