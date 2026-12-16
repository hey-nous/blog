---
title: DeepSeek's cheapest model learned to use your computer
slug: deepseek-v41-flash-1214
locale: en
translationGroupId: deepseek-v41-flash-1214
translationStatus: original
dek: DeepSeek-V4.1-Flash-1214 replaced the old Flash model on December 14 with no price change, adding parallel tool calls and computer use. The benchmark jumps are DeepSeek's own numbers, and the old version is gone from the API.
format: news
topics: [AI, models, agents, DeepSeek]
author: hey.nous
publishedAt: 2026-12-16
updatedAt: 2026-12-16
readingMinutes: 4
cover:
  src: /assets/covers/cover-deepseek-v41-flash-1214.jpg
  alt: Illustration of a small glowing whale-like orb operating a desktop with parallel tool trails
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - DeepSeek released V4.1-Flash-1214 on December 14, 2026 across web, app, and API. The API name stays deepseek-flash and pricing is unchanged, so existing apps switched models automatically.
  - The headline changes are ==parallel tool calls==, which DeepSeek says cut task time, and much stronger ==computer use== for long tasks in harnesses like DeepSeek Harness, Codex, Claude Code, and OpenCode.
  - DeepSeek's own table puts Terminal-Bench 4.1 at 61.1, up from 39.2 for the October build, and OSWorld V2.1 at 83.3 on an offline subset. These are vendor-reported, not independently verified.
  - The weights are published on Hugging Face and ModelScope under the MIT license, and DeepSeek says the model was jointly trained on NVIDIA and Ascend 950DT GPUs.
  - There is no API rollback to the October build. If your prompts behaved better before, the old weights remain downloadable, but the hosted name now serves 1214.
primarySources:
  - title: "DeepSeek API Change Log: DeepSeek-V4.1-Flash-1214 Update (DeepSeek)"
    url: https://api-docs.deepseek.com/updates/
    publishedAt: 2026-12-14
  - title: "DeepSeek V4.1-Flash-1214: what's new in the December update (Faradot)"
    url: http://faradot.com/en/news/deepseek-v4-1-flash-1214-update/
    publishedAt: 2026-12-15
relatedSlugs: [openai-skydive-chatgpt-mac, gemini-computer-use-mac]
status: published
seo:
  title: DeepSeek Flash learns computer use | hey.nous
  description: DeepSeek V4.1-Flash-1214 adds parallel tool calls and computer use at the same price. What changed, what the scores mean, and what is unverified.
---

DeepSeek quietly swapped the model behind its cheapest API on December 14, and the new build can operate your computer.

## What happened

DeepSeek's changelog says V4.1 Flash has been updated to ==DeepSeek-V4.1-Flash-1214== and is now live across web, app, and API. The calling method and pricing remain unchanged. You still call `deepseek-flash`, and that name now serves the new weights.

This is the third V4.1 Flash build in three months, after the September release and the October 1017 update. It is not a new generation. The architecture stays the same, with new trained weights on top.

Two changes lead the announcement. First, ==parallel tool calls==: instead of requesting one tool, waiting, then requesting the next, the model can request several independent actions in one turn. DeepSeek says total output length is similar to before, but fewer waits sharply shorten end-to-end task time. It publishes no clean timing table, so treat the speed claim as directional, not measured for your workload.

Second, ==computer use==. With an agent harness, permission, and clear instructions, DeepSeek says the model can work in the background, read the screen, and carry out a series of operations. It is supported in DeepSeek Harness, Codex, Claude Code, and OpenCode, with backends such as DSH CUA, Trycua, and Codex CUA. Coverage of DeepSeek's guide notes the limits: macOS 14 or later and Windows 11 x64, no WSL, off by default in DeepSeek Harness, and only apps you approve.

:::peringatan
Benchmark scores here are DeepSeek's own. Terminal-Bench 4.1 jumps from 39.2 to 61.1 and OSWorld V2.1 reaches 83.3 on an 82-task offline subset, but independent reproduction was still thin as of December 15.
:::

DeepSeek also says project building improved, including 3D modeling and reconstructing dynamic scenes from video, plus skills needed for model self-training like kernel authoring. That last part is a direction statement, not proof the model improves its own successor. The evidence offered is internal benchmarks and demo videos.

One line matters beyond the scores. DeepSeek says the model was jointly trained on NVIDIA and Ascend 950DT GPUs, naming American and Huawei hardware in the same sentence. The weights are also published on Hugging Face and ModelScope under the MIT license.

## What it means for you

If you use the DeepSeek app or website, there is nothing to do. You already have 1214.

If you build on the API, you also already have it, whether you planned the upgrade or not. That is the trade. No migration, no price change, and no polite rollback button. The old October weights remain downloadable, but no hosted API name stays on 1017. Test your agent prompts again, especially anything that depended on careful one-step-at-a-time tool use. Parallel calls are faster when actions are truly independent, and messier when they are not.

For computer use, approve only the apps a task needs. While it runs, the model receives images of the window it operates, including everything visible in it. Start with a low-stakes desktop task you can watch, not your main work account.

What is still unclear: how 1214 performs outside DeepSeek's harness choices, how much faster parallel calls are on real tasks, and whether the computer-use gains hold on messy, logged-in software. DeepSeek itself says the model still trails leading closed models on benchmarks. The interesting bet is different: a cheap, open-weight model that finishes agent work faster, at the same price as yesterday.
