---
title: Ant's Ling-3.3-flash is open under MIT, 1M context
slug: ant-ling-3-3-flash-open-weights
locale: en
translationGroupId: ant-ling-3-3-flash
translationStatus: original
dek: Ant Group's inclusionAI posted Ling-3.3-flash to Hugging Face on December 24, 2026, a 560B multimodal model with 25B active per token and a 1M-token window, under a plain MIT license. The claimed 11-point jump needs a closer look.
format: news
topics: [AI, models, open weights]
author: hey.nous
publishedAt: 2026-12-26
updatedAt: 2026-12-26
readingMinutes: 4
cover:
  src: /assets/covers/cover-ant-ling-3-3-flash-open-weights.jpg
  alt: Illustration of a navy lattice sphere of connected nodes with a few glowing orange nodes on a cream background
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Ant Group's inclusionAI posted Ling-3.3-flash to Hugging Face on December 24, 2026, with the model card updated on December 25, under an MIT license.
  - The model has 560B total parameters with 25B active per token, takes text, image, and video input, and supports a 1M-token context window.
  - inclusionAI reports a score of 41 on the Artificial Analysis Intelligence Index v5.1.1, up 11 points from Ling-3.2-flash at the same parameter scale, but the numbers are self-reported.
  - Several benchmark suites were modified by the team itself, and only one listed result was evaluated by Artificial Analysis directly.
  - Serving the full context takes eight 141GB-class GPUs, so this is a server model, not a laptop model.
primarySources:
  - title: "inclusionAI/Ling-3.3-flash model card (inclusionAI, Hugging Face)"
    url: https://huggingface.co/inclusionAI/Ling-3.3-flash
    publishedAt: 2026-12-25
  - title: "Ant's inclusionAI ships Ling-3.3-flash: 560B open weights, 1M context (Chip Dispatch)"
    url: https://chipdispatch.com/articles/ant-s-inclusionai-ships-ling-3-3-flash-560b-open-weights-1m-context
    publishedAt: 2026-12-25
relatedSlugs: [tencent-hy41-flash-open-weights, kimi-k3-2-flash]
status: published
seo:
  title: Ling-3.3-flash open weights under MIT | hey.nous
  description: Ant's Ling-3.3-flash is a 560B open-weights model with 25B active, 1M context, and an MIT license. The claimed scores, the caveats, and the hardware.
---

Ant Group quietly gave away a frontier-sized model over Christmas: ==Ling-3.3-flash== is downloadable under MIT, with a million-token window and text, image, and video input.

## What happened

inclusionAI, Ant Group's artificial general intelligence initiative, posted Ling-3.3-flash to Hugging Face on December 24, 2026, with the model card updated on December 25. It is a native multimodal ==mixture-of-experts== model: 560B total parameters, of which 25B are active for each token, across a 1M-token context window.

The architecture is a hybrid-linear design with 72 layers, split between 63 KDA layers and 9 compressed sparse attention layers. A router picks 8 of 512 routed experts per token, plus one shared expert. The card ships serving recipes for both SGLang and vLLM, a companion DSpark draft model for speculative decoding, and a public training-content summary. Thinking mode is on by default and can be switched off per request.

The headline claim is the jump. At the same parameter scale as Ling-3.2-flash, inclusionAI reports a score of 41 on the Artificial Analysis Intelligence Index v5.1.1, up 11 points from 30. It also reports Terminal-Bench-Science rising from 19.1% to 39.0%, AutomationBench-AA from 64.4 to 78.7, and the hallucination rate on AA-Omniscience falling from 34.7% to 20.8%, while accuracy there moved only from 31.8% to 34.0%.

:::ringkasan
Open weights under MIT, 560B total and 25B active, 1M context, text, image, and video in. The 41 is inclusionAI's own number, and the card itself explains why it needs independent checking.
:::

## The license is the clean part, the scores are not

Start with what is solid. The weights carry a plain ==MIT license==, with no revenue cap and no managed-service clause. That stands out this week: Tencent's Hy4.1 flash, released a day earlier, ships under a custom license with extra commercial terms for large model-as-a-service businesses. Ling-3.3-flash asks for none of that. If you can run it, you can build on it.

The scores deserve more caution, and inclusionAI says so itself in the card's evaluation notes. Several coding and document benchmarks were run with Claude Code as the agent harness. The team also changed the tests: it improved 32 of the 87 SkillsBench tasks and 28 of the 108 Toolathlon tasks, refining rubrics, fixing environments, and adding anti-benchmark-hacking safeguards. Those changes may be fair fixes, but they mean the results are not directly comparable with runs on the original suites. Of the listed results, only FrontierCode-AA 2.0 was evaluated by Artificial Analysis directly. Everything else is self-reported, and independent reproductions had not appeared when this was written.

:::peringatan
Treat the 41 as a vendor claim, not a verified ranking. The model card benchmarks Ling-3.3-flash only against its own predecessor, on partly modified suites.
:::

## What it means for you

For most readers, the practical question is hardware, and the answer is blunt. Serving the full 1M-token context takes eight 141GB-class GPUs, such as H200s or B200s, or a four-GPU GB300 setup, following inclusionAI's own recipes. This is not a model you run at home. It is a model a company with a GPU node, or a cloud budget, can now run without asking Ant for permission or paying per token.

That still matters. An MIT-licensed model at this scale, with video input and a million-token window, gives teams a credible self-hosted option for long-document and multimodal work, and it pressures every lab still hiding behind custom licenses. The training-content summary is a smaller but real plus for teams that have to answer provenance questions.

What is still unclear: there is no hosted API price in the model card, so anyone who cannot self-host has no official way to buy access yet. And until independent testers run the unmodified benchmarks, nobody outside Ant knows how much of that 11-point jump survives contact with someone else's harness.
