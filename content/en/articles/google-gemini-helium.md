---
title: Google's Gemini Helium replaces Hydrogen after a month
slug: google-gemini-helium
locale: en
translationGroupId: google-gemini-helium
translationStatus: original
dek: Gemini Helium is Google's new fast model for high-volume work and parallel subagents. It matches Hydrogen's top score with far fewer output tokens, at the same API price, and it is rolling out now.
format: news
topics: [AI, models, Google]
author: hey.nous
publishedAt: 2026-12-20
updatedAt: 2026-12-20
readingMinutes: 4
cover:
  src: /assets/covers/cover-google-gemini-helium.jpg
  alt: Illustration of a large orange sphere rising fast above smaller navy spheres linked by light trails
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Google introduced ==Gemini Helium== on December 18, 2026, a little over a month after Hydrogen, and positioned it as the faster, more efficient replacement.
  - At its default thinking setting, Google says Helium matches Hydrogen's top intelligence score while using ==over 40% fewer output tokens==.
  - The API price is unchanged at $1.50 per million input tokens and $7.50 per million output tokens, with a 1 million-token context window.
  - Helium is rolling out in the Gemini API, AI Studio, Antigravity, Gemini for business, and the Gemini app, where it becomes the default model for the new Gemini agent.
  - Most performance numbers so far come from Google's own tests and benchmarks it selected. Independent results are still thin.
primarySources:
  - title: "Gemini Helium: fast AI for high-volume workloads (Google)"
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
    publishedAt: 2026-12-18
  - title: "Google announces Gemini Helium to replace Hydrogen (9to5Google)"
    url: https://9to5google.com/2026/12/18/gemini-helium/
    publishedAt: 2026-12-18
relatedSlugs: [google-gemini-4-hydrogen, google-gemini-4-neon]
status: published
seo:
  title: Gemini Helium replaces Hydrogen | hey.nous
  description: Google's Gemini Helium matches Hydrogen with over 40% fewer output tokens at the same price. Where it is live, who gets it, and what is still unproven.
---

Google replaced its fast Gemini model after barely a month, and the pitch is simple: same smarts, far less talking.

## What happened

Google introduced Gemini Helium on December 18, 2026, describing it as a model for ==high-volume workloads==, ==parallel subagents==, and complex everyday tasks. It succeeds Gemini Hydrogen, which launched a little over a month earlier. Google is also dropping the generation number from the name, so this one is just Helium, not Gemini 4 Helium.

The headline claim is efficiency. At its default thinking setting, Helium matches Hydrogen's top intelligence score while using over 40% fewer output tokens, according to Google. On the Artificial Analysis Intelligence Index v5.1, it scores 55 at its xhigh thinking level, up from 50 for Hydrogen. In Google's internal live coding tests, estimated costs fell 20% to 30% at medium thinking, and coding turns finished up to two times faster at xhigh.

Google also says Helium is more disciplined. In its internal evaluations it cut unrequested actions by more than half compared with Hydrogen, reduced repeat file reads by 54%, and developers cancelled or reverted its edits 40% less often. On Zapier's AutomationBench v1.5, which tests multi-step business workflows, Helium scores 52.0%, ahead of Hydrogen's 44% reported by 9to5Google.

:::info Subagent
A subagent is a smaller helper model that a larger model sends off to do one scoped job, like searching files or fixing one bug, while the main model plans and coordinates. Helium is built to run many of those jobs in parallel.
:::

## Where you can use it, and what it costs

Helium is rolling out globally in the Gemini API, Google AI Studio, Google Antigravity, and Gemini for business. In the Gemini app it is rolling out for Google AI Pro and Ultra subscribers, with free users able to reach it through Auto model selection, according to 9to5Google. It is also coming to AI Mode in Google Search and Google Workspace apps for Pro and Ultra subscribers, and it becomes the default model for the new Gemini agent.

The API price is the same as Hydrogen: $1.50 per million input tokens and $7.50 per million output tokens, with a 1 million-token context window. Google is also bringing back a minimal thinking level for developers, aimed at latency-sensitive routing and labeling jobs where a fast, cheap answer matters more than deep reasoning.

## What it means for you

If you pay for Gemini by the token, the interesting number is not the list price, which did not move. It is the output token count. Output tokens cost five times more than input tokens at this price, so a model that reaches the same result while writing over 40% less can cut a real bill even with an unchanged price tag. That only holds if the saving shows up on your own workloads, which is worth testing before you switch a production route.

If you use the Gemini app, you may not need to do anything. Helium arrives through the rollout and through Auto selection, and the agent now runs on it by default. Expect faster replies on multi-step tasks rather than a visibly different personality.

The bigger signal is the pace. Hydrogen was the fast model for about five weeks. Google is now treating its speed tier like a rolling release, which is good for capability and awkward for anyone who pinned prompts, evals, or budgets to a specific model name. Keep a fallback route and re-run your own checks when the default changes under you.

What is still unclear: Google has not said when Hydrogen will be retired from the API, or when free users get Helium in AI Mode. Most of the performance figures come from Google's internal tests or benchmarks Google chose to highlight, so treat the efficiency claim as promising rather than proven until independent testing catches up.
