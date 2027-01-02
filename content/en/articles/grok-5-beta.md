---
title: Grok 5 is in beta, close behind Claude and GPT
slug: grok-5-beta
locale: en
translationGroupId: grok-5-beta
translationStatus: original
dek: SpaceX Super Intelligence opened Grok 5 in a limited beta on December 31, with an independent score of 60 that puts it just behind the best Claude and GPT models.
format: news
topics: [AI, Grok, SpaceXSI]
author: hey.nous
publishedAt: 2027-01-02
updatedAt: 2027-01-02
readingMinutes: 4
cover:
  src: /assets/covers/cover-grok-5-beta.jpg
  alt: Soft 3D editorial illustration of a large looping ribbon of light rising toward a small rocket silhouette
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - SpaceX Super Intelligence launched Grok 5 in beta on December 31, 2026, for coding, engineering, and knowledge work.
  - Artificial Analysis scores it 60 on its Intelligence Index, up from 34 for Grok 4.7 and behind Claude Opus 5.6 at 65 and GPT-6.3 Astra at 61.
  - The company says Grok 5 is a 1.8 trillion parameter looped transformer trained on 100 trillion tokens on 220,000 NVIDIA GPUs in 11 days.
  - Access is by application, with API pricing at $2 per million input tokens and $6 per million output, half price during the beta. No general release date was given.
primarySources:
  - title: "Introducing Grok 5 (SpaceX Super Intelligence)"
    url: https://spacexsi.com/news/grok-5
    publishedAt: 2026-12-31
  - title: "Grok 5 Enters Limited Beta for Enterprise Teams (TSN)"
    url: https://tsnmedia.org/grok-5-beta-launch/
    publishedAt: 2027-01-01
relatedSlugs: [claude-opus-5-6-sonnet-5-6, openai-gpt-63-astra]
status: published
seo:
  title: Grok 5 beta scores 60, near the frontier | hey.nous
  description: Grok 5 opened in limited beta on December 31. It scores 60 on the Artificial Analysis index, close behind Claude Opus 5.6 and GPT-6.3 Astra, at half-price API rates.
---

Grok 5 is finally here, but only as a ==closed beta==, and its best independent score still leaves it chasing Anthropic and OpenAI.

## What happened

SpaceX Super Intelligence, the company formerly known as xAI, launched ==Grok 5== in beta on December 31, 2026. It pitches the model at coding, engineering, and knowledge work, including chip design, flight software, and vehicle simulation. Access is by application, enterprise customers are told to contact their account team, and no general release date was announced.

The headline number comes from outside the company. Artificial Analysis gives Grok 5 a score of ==60 on its Intelligence Index==, up sharply from 34 for Grok 4.7. That still trails Claude Opus 5.6 at 65 and GPT-6.3 Astra at 61 in the comparison table SpaceX published, with Claude Fable 5.2 also reported ahead at 62.

SpaceX's own claims go further. It says Grok 5 exceeds all publicly available models on real-world SpaceX and Tesla engineering benchmarks, sets a record on its TeslaBench test at 85.3 percent, and costs far less per task than rivals on several knowledge-work tests. Those engineering tasks are internal, so readers cannot rerun them. Treat them as vendor results, separate from the independent index score.

Under the hood, the company describes a ==1.8 trillion parameter looped transformer== trained on 100 trillion tokens. It was the first model on a new C++ training stack, run across 220,000 NVIDIA GPUs in 11 days, and it is served by a new in-house inference engine. A detailed safety model card is still to come.

:::ringkasan
Grok 5 is a real jump over Grok 4.7 and close to the frontier, but it is not yet the leader on the independent score its own launch cites, and most people cannot use it yet.
:::

## Why the gap matters

For a year the frontier has been a two-horse race in most public rankings. A third model within a point of GPT-6.3 Astra changes the negotiating table for API buyers, even in beta, because price is where Grok 5 looks strongest. List pricing is $2 per million input tokens and $6 per million output tokens, with $0.20 cached input, and the beta halves API prices while raising usage limits. Long context of 1 million tokens is promised after the beta at three times the standard price.

That combination, near-frontier quality at a lower listed price, is the real pressure point. It does not need to beat Opus 5.6 outright to force rivals to answer on cost per finished task, which is exactly the metric SpaceX chose to highlight.

## What it means for you

If you build with APIs, apply for the beta and test it on your own hardest coding or document task, comparing cost per successful result, not just price per token. The developer documentation lists the model as grok-5-beta with a 576,000-token context window, limited to selected enterprise teams during the beta, so access is not guaranteed.

If you just use chatbots, nothing changes today. There is no general release, no announced subscription change, and no independent hands-on consensus yet. Wait for the model card and wider access before switching workflows based on launch charts.

What is still unclear: when Grok 5 opens to everyone, how it performs outside SpaceX and Tesla's own engineering tests, and what the upcoming model card says about safety. None of those had answers at launch.
