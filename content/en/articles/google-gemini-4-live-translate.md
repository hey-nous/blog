---
title: Google's Gemini 4 Live talks back in 0.39 seconds
slug: google-gemini-4-live-translate
locale: en
translationGroupId: google-gemini-4-live
translationStatus: original
dek: Google's new real-time audio models answer more than three times faster than the last generation, translate live speech across 70+ languages, and can speak up unprompted when the camera sees something change.
format: news
topics: [AI, models, voice]
author: hey.nous
publishedAt: 2026-12-04
updatedAt: 2026-12-04
readingMinutes: 4
cover:
  src: /assets/covers/cover-google-gemini-4-live-translate.jpg
  alt: Abstract illustration of sound waves turning into speech bubbles in navy and orange on a cream background
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Google announced Gemini 4 Live and Gemini 4 Live Translate on December 2, 2026, successors to Gemini 3.8 Live and Gemini 3.5 Live Translate.
  - Gemini 4 Live cuts time to first audio to 0.39 seconds, more than three times faster than its predecessor, and scores 79.6% on the Tau Voice v2 benchmark at high thinking, up from 65.1%.
  - Gemini 4 Live Translate nearly halves the wait before live translation starts, from over three seconds to under two, across more than 70 languages.
  - Both models are rolling out in the Gemini app, Google Translate, Google Meet, Google AI Studio, and the Gemini Live API, and will power Google's intelligent eyewear launching December 10.
  - Every audio stream carries an imperceptible SynthID watermark so AI-generated speech stays detectable.
primarySources:
  - title: "Gemini 4 Live & Gemini 4 Live Translate: Real-time AI (Google Blog)"
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
    publishedAt: 2026-12-02
  - title: "Google's Gemini 4 Live and Gemini 4 Live Translate models are much faster and smarter (SiliconANGLE)"
    url: https://siliconangle.com/2026/12/02/googles-gemini-4-live-and-gemini-4-live-translate-models-are-much-faster-and-smarter/
    publishedAt: 2026-12-02
relatedSlugs: [google-gemini-4-neon, gemini-computer-use-mac, google-gemini-4-hydrogen]
status: published
seo:
  title: Gemini 4 Live: Google's fastest voice AI yet | hey.nous
  description: Google's Gemini 4 Live answers in 0.39 seconds and translates live speech in 70+ languages. The facts, the rollout, and what it means for you.
---

## What happened

Google announced Gemini 4 Live and Gemini 4 Live Translate on December 2, 2026, a pair of real-time audio models that replace Gemini 3.8 Live and Gemini 3.5 Live Translate. The headline number is speed: ==Gemini 4 Live== starts speaking 0.39 seconds after you finish talking, more than three times faster than the previous generation, which took over a second.

The speed comes with a thinking dial. Developers can set a low thinking level for quick turns and turn it up for harder tasks. At high thinking, Google reports a 79.6% score on the Tau Voice v2 benchmark, up from 65.1% for Gemini 3.8 Live. When a request needs multi-step tool calls behind the scenes, the model acknowledges you right away and keeps the conversation moving while it works, instead of leaving you in silence.

## A translator that keeps up

==Gemini 4 Live Translate== is the interpreter of the pair. Google says it cuts the initial wait before live translation starts nearly in half, from over three seconds to under two seconds, across more than 70 languages, with higher accuracy overall, including on language pairs with very different word order such as English and Hindi. On Google's own S2S AutoMQM benchmark it scored 0.64, up from 0.54 for the previous model. Improved echo handling keeps it from picking up and re-translating its own audio through speakers, which matters for hands-free use.

:::ringkasan
Two models, two jobs: Gemini 4 Live is the conversationalist, answering in 0.39 seconds with adjustable thinking. Gemini 4 Live Translate is the interpreter, starting live translation in under two seconds across 70+ languages. Both are rolling out now.
:::

## It can speak first now

The more unusual addition is ==proactive video==. Gemini 4 Live can watch a live camera or screen feed and speak up when the scene changes, without waiting to be asked. It is available as a toggle in Google AI Studio and in preview through the Gemini Live API. Google says the model leads on two public benchmarks that test when a streaming model should speak, OmniInteract and ProactiveVideoQA.

The first real-world test Google names is Aira, whose app connects blind and low-vision people with trained visual interpreters over live video. Aira is testing a prototype that calls out new details as they enter the frame, alongside its human team.

## Where you will find it

Gemini 4 Live is already live in the Gemini app and in Antigravity, Google's developer tool, where it powers a hands-free voice mode for brainstorming, multi-file tasks, and debugging. In Search Live it is rolling out globally over the coming weeks, adding glanceable visual responses alongside the audio. Developers get both models through Google AI Studio and the Gemini Live API, with more than 2,000 preset voices to choose from, plus custom voice replication for Tier 3 API projects, backed by verbal consent verification. The Gemini app also gains new voices with local accents from the U.S., U.K., India, Indonesia, South Korea, and Brazil.

Gemini 4 Live Translate reaches the Google Translate app on Android and iOS worldwide, where it works with any headphones, and Google Meet, where eligible Google AI subscribers and Workspace customers get lower-latency speech translation inside multilingual calls. The Meet rollout is gradual and can take up to 15 days to reach every domain. Both models also ship inside Google's intelligent eyewear, which launches on December 10.

:::info SynthID watermark
Every audio stream from both models carries an imperceptible SynthID watermark, Google's marker for AI-generated media, so the speech stays detectable as synthetic even when it sounds human. Custom voice replication also requires verbal consent verification.
:::

## What it means for you

For most people the change lands in three familiar places: talking to Gemini in the app gets noticeably snappier, Translate becomes usable for real conversation rather than turn-taking, and multilingual Meet calls get translation that starts in under two seconds instead of over three. Developers get the same models through AI Studio and the Live API, with 2,000 voices to pick from and a voice-cloning option for brand voices.

The eyewear angle is the one to watch: both models ship inside Google's intelligent eyewear on December 10, where live translation and on-demand visual help are the point of the device, not a demo feature.

What is still unclear: Google has not published API pricing for the new models, so the cost of building on them is unconfirmed. The speed and accuracy figures are Google's own benchmarks, with no independent testing published yet, and the Meet rollout is gradual, so your workspace may not see it for up to 15 days.
