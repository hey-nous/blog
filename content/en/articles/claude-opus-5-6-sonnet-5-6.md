---
title: Claude Opus 5.6 and Sonnet 5.6 are here, free tier too
slug: claude-opus-5-6-sonnet-5-6
locale: en
translationGroupId: claude-opus-5-6-sonnet-5-6
translationStatus: original
dek: Anthropic launched Claude Opus 5.6 and Sonnet 5.6 on December 21, 2026 at the same prices as the 5.5 generation, made Sonnet 5.6 the free-plan default, and shipped both behind stricter safeguards.
format: news
topics: [AI, Anthropic, models]
author: hey.nous
publishedAt: 2026-12-23
updatedAt: 2026-12-23
readingMinutes: 4
cover:
  src: /assets/covers/cover-claude-opus-5-6-sonnet-5-6.jpg
  alt: Illustration of two glowing model orbs, one large navy and one smaller orange, above a cream landscape
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Anthropic launched Claude Opus 5.6 and Claude Sonnet 5.6 on December 21, 2026, for coding, analysis, and design, at unchanged prices.
  - Sonnet 5.6 is now the default model on the free Claude plan, and both models are on all paid plans, AWS, Google Cloud, and Microsoft Foundry.
  - Opus 5.6 costs $4 per million input tokens and $20 per million output tokens; Sonnet 5.6 costs $2 and $10.
  - Both ship with strong safeguards for biology, cybersecurity, and cryptography, and Opus 5.6 also blocks LLM pretraining research.
  - Anthropic says it held back the general release of Opus 5.6 to strengthen those protections, and admits the safeguards may block some valuable work at first.
primarySources:
  - title: "Introducing Claude Opus 5.6 and Claude Sonnet 5.6 (Anthropic)"
    url: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
    publishedAt: 2026-12-21
  - title: "Anthropic's New Claude Models Can Design 3D Objects (MacRumors)"
    url: https://www.macrumors.com/2026/12/21/anthropic-claude-opus-5-6/
    publishedAt: 2026-12-21
relatedSlugs: [openai-voyager-gpt-ada, anthropic-blocks-pretraining-research-opus]
status: published
seo:
  title: Claude Opus 5.6 and Sonnet 5.6 launch | hey.nous
  description: Claude Opus 5.6 and Sonnet 5.6 are out at the same prices, with Sonnet free by default and stricter safeguards. What changed and what to watch.
---

Anthropic's newest Claude models are not behind an invitation: Opus 5.6 and Sonnet 5.6 launched for everyone on December 21, and the cheaper one is now free by default.

## What happened

Anthropic announced ==Claude Opus 5.6== and ==Claude Sonnet 5.6== on December 21, 2026, calling them two much more intelligent models for coding, analysis, and design. Opus 5.6 is described as a substantial improvement on Opus 5.5, more conscientious about reading sources deeply and checking its work, with particular gains in vision and spatial awareness: building simulations and visualizations, front-end web work, reading dense charts and documents, producing 3D models, and creating its own images and videos by writing software.

Sonnet 5.6 is the everyday model. Anthropic says it is greatly improved over Sonnet 5.5, more dependable on high-volume work, and clearer in everyday conversation according to early testers. It is now the ==default model on the free plan== on claude.ai.

Both models are available on all paid Claude plans and surfaces, and through Amazon Web Services, Google Cloud, and Microsoft Foundry. Developers can use them on the Claude Platform as claude-opus-5-6 and claude-sonnet-5-6. Prices did not move: Opus 5.6 is $4 per million input tokens and $20 per million output tokens, Sonnet 5.6 is $2 and $10. Both are also rolling out in Claude Duet, Anthropic's proactive agent, and their spatial skills power Claude 3D Builds, a new artifact type where you describe an object and Claude builds a 3D model you can refine and export for building or 3D printing.

For the holidays, Anthropic is raising usage limits up to 2x on eligible Pro, Max, Ultra, Team, and seat-based Enterprise plans from December 21 to January 3 at 4 p.m. PT, for accounts created before December 21 at 10 a.m. PT.

:::ringkasan
Same prices, wider access. The free tier gets Sonnet 5.6 by default, paid plans get both models, and developers keep the 5.5 price table.
:::

## Stronger, with stricter brakes

The other half of the launch is safeguards. Anthropic says it held back the general release of Opus 5.6 to strengthen protections in high-risk areas. Classifiers on both models cover biology, cybersecurity, and cryptography, and in most cases redirect a flagged request to an earlier model and notify the user. Opus 5.6 adds a classifier that blocks research on ==LLM pretraining==, covering pretraining data, tokenizers, architectures, optimizers, and scaling. Anthropic estimates that triggers in fewer than 0.1% of sessions. Sonnet 5.6 does not have that classifier.

Anthropic is explicit about the trade-off: the safeguards are conservative at present and might prevent some users from doing valuable work. It says it would rather start too strict and narrow them as false positives fall. On biology, Anthropic says Opus 5.6 without safeguards meets its CB-2 threshold, meaning it could provide the scarce expertise a well-resourced team would need to build a novel chemical or biological weapon. Blocked biology requests on Opus 5.6 redirect to Opus 5, and on Sonnet 5.6 to Sonnet 5.5.

The benchmark table is Anthropic's own, at each model's highest effort setting unless noted. On the AA Intelligence Index v5.1 in that table, Opus 5.6 scores 65 and Sonnet 5.6 scores 59, against 61 for GPT-6.3 Astra and 59 for Gemini 4 Neon. Treat those as vendor-reported numbers, not independent verification.

:::peringatan
Thinking is always on for both 5.6 models on the API, and requests that turn it off return an error. If your integration disables thinking, test before you switch the model string.
:::

## What it means for you

If you use Claude for free, you already have the upgrade: Sonnet 5.6 is your default, no action needed. If you pay, both models are in the apps now, and the holiday limit increase runs until January 3. If you build on the API, the price table is unchanged, but check two things before migrating: the always-on thinking behaviour, and whether your workload touches the safeguarded areas, where requests may silently land on an older model with a notice.

What is still unclear: how often the new classifiers misfire on ordinary work in biology, maths, and security, and how quickly Anthropic narrows them. Anthropic promises to work quickly on false positives, but it has not published a timeline. The 3D Builds artifact is also new, so how good its exported models are outside Anthropic's demos is still an open question.
