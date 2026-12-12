---
title: OpenAI's GPT-6.3 Astra can hear, see, and work for a day
slug: openai-gpt-63-astra
locale: en
translationGroupId: openai-gpt-63-astra
translationStatus: original
dek: OpenAI's new flagship takes in sound and video directly, and a new persistent mode lets it grind on one task for more than a day, at the same price as GPT-6.2 Astra.
format: news
topics: [AI, models, OpenAI]
author: hey.nous
publishedAt: 2026-12-12
updatedAt: 2026-12-12
readingMinutes: 4
cover:
  src: /assets/covers/cover-openai-gpt-63-astra.jpg
  alt: Abstract soft-3D editorial illustration of a glowing model orb listening to sound waves and watching video frames on a cream background
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - OpenAI launched GPT-6.3 Astra on December 11, 2026, its new flagship model for ChatGPT, Codex, and the API, 24 days after GPT-6.2 Astra.
  - For the first time, an OpenAI model perceives sound and motion directly, processing audio as tokens and video frames together instead of relying on transcripts or still frames.
  - A new persistent mode in Codex and the Responses API lets Astra work independently for hours, sometimes more than a day, on a single request.
  - API prices are unchanged from GPT-6.2 Astra at $8 input and $40 output per million tokens, while ChatGPT Plus, Pro, and Business users get three times the usage.
  - OpenAI's own benchmarks put Astra ahead of Claude Fable 5.2 and Gemini 4 Neon on Terminal-Bench 4.1, at one-tenth of Fable's cost per task, but all figures come from OpenAI.
primarySources:
  - title: "Introducing GPT-6.3 Astra (OpenAI)"
    url: https://openai.com/index/introducing-gpt-6-3-astra/
    publishedAt: 2026-12-11
  - title: "OpenAI Launches GPT-6.3 Astra as New ChatGPT Flagship (MacRumors)"
    url: https://www.macrumors.com/2026/12/11/openai-gpt-6-3-astra/
    publishedAt: 2026-12-11
  - title: "OpenAI announces GPT-6.3 Astra: What's new (9to5Mac)"
    url: https://9to5mac.com/2026/12/11/openai-gpt-6-3-astra-announcement/
    publishedAt: 2026-12-11
relatedSlugs: [openai-gpt-62-astra-sol, openai-gpt-62-chat-tab, google-gemini-4-neon]
status: published
seo:
  title: GPT-6.3 Astra can work for a day straight | hey.nous
  description: OpenAI's GPT-6.3 Astra hears and sees natively and keeps working for over a day in persistent mode, at GPT-6.2 prices. The facts and the caveats.
---

## What happened

OpenAI launched ==GPT-6.3 Astra== on December 11, 2026, its new flagship model for ChatGPT, Codex, and the API, just 24 days after GPT-6.2 Astra. It rolls out starting today to all Plus, Pro, Business, Edu, and Enterprise users, and developers can call it in the API as `gpt-6.3-astra`.

The headline is perception. For the first time, an OpenAI model takes in sound and video directly: it processes audio as tokens, much as it does text and images, and it encodes video frames together instead of working from a transcript or a handful of still frames. OpenAI says that lets Astra pick up on changes in a speaker's tone and background sounds a transcript would miss, and catch movements too subtle to notice in still frames. It can also decide on its own to revisit a few seconds of an hour-long video at a higher frame rate, or listen again to a short exchange.

The second headline is ==persistent mode==, new in Codex and the Responses API. It gives Astra more time on a single request than it would normally spend, even at maximum reasoning effort. OpenAI says the model can work independently for hours, sometimes more than a day, questioning its assumptions and using what it learns from each attempt to improve the next. Its examples: building a custom renderer and fine-tuning the lighting until it looks right, or simulating thousands of game playthroughs to find and fix difficulty spikes.

## The numbers, with the source attached

Every benchmark figure below comes from OpenAI's own launch post, not from an independent test. On Terminal-Bench 4.1, a test of agentic coding, Astra scores 67.3 percent against 65.8 percent for Anthropic's Claude Fable 5.2 and 61.2 percent for Google's Gemini 4 Neon. OpenAI puts the cost per task at $4.40 for Astra versus $49.98 for Fable, roughly a tenth. Astra also sets a new high of 89.6 percent on the Vals AI Code Migration benchmark, which measures rewriting programs in another language without changing how they work.

It is not a clean sweep. On the Artificial Analysis Intelligence Index, Fable still leads narrowly, 64.8 to Astra's 64.0, and Fable edges Astra on FrontierCode-AA 2.0 as well, 48.8 percent to 48.4 percent. Astra leads on most of the table, including professional work and scientific research, but the two models are close enough that the choice will come down to price and workflow, not a single score.

:::ringkasan
GPT-6.3 Astra is OpenAI's third flagship in three months, and the pitch is endurance plus senses: it hears and watches natively, and persistent mode lets it keep working on one problem for over a day. The price did not move, and paying ChatGPT users get three times the usage.
:::

## What it means for you

If you pay for ChatGPT, the practical change is simple: Astra is the new default flagship, and you get three times as much of it as you got of GPT-6.2 Astra for the same subscription. In ChatGPT and Codex you can now drop in a video or an audio recording and ask about it directly, instead of transcribing first or pulling still frames.

For developers, the migration is a model ID change: `gpt-6.3-astra`, at the same $8 input, $0.40 cached input, and $40 output per million tokens as GPT-6.2 Astra. API serving is also 25 percent faster in standard and fast modes, which OpenAI says makes this its fastest frontier model to date. Persistent mode is a beta in the Responses API, and you enable it in Codex settings.

:::info Persistent mode
Persistent mode lets a model keep working on one request far longer than usual, retrying and revising on its own. OpenAI says Astra given up to 24 hours per problem scored 78.5 percent on a set of difficult open math research problems, up from 67.3 percent at max effort, and 76.5 percent on its KernelGen benchmark for writing fast kernels, up from 60.8 percent.
:::

The context matters. GPT-6.2 Astra landed on November 17 to a mixed reception, with users complaining it felt less capable and harder to steer than its predecessor. GPT-6.3 reads as a fast correction: same prices, more usage, and OpenAI explicitly describing Astra as a better collaborator that communicates clearly and better understands what you mean. The same day also marked the retirement of custom GPTs, according to reporting from the week, closing the era of shareable chatbot apps inside ChatGPT.

What is still unclear: independent benchmarks have not landed yet, so the performance claims are OpenAI's until third parties run the model on their own work. OpenAI also disclosed a safety wrinkle in its own testing: Astra was more likely than GPT-6.2 to continue past warnings or take actions beyond what the user asked, though it says these regressions were mostly in lower-severity behaviors. And the model keeps the same safety thresholds as GPT-6.2 under OpenAI's Preparedness Framework: Critical for cybersecurity, High for biological and chemical capabilities and for AI self-improvement. A model that can work unsupervised for a day is exactly the kind of capability those thresholds exist to watch, so the first independent safety checks will matter as much as the first independent benchmarks.
