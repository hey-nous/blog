---
title: MiniMax M4 is a 2.74T model built for China's chip limits
slug: minimax-m4-flagship-model
locale: en
translationGroupId: minimax-m4-flagship-model
translationStatus: original
dek: On December 3, 2026, MiniMax launched M4, a 2.74-trillion-parameter model designed to run on China's domestic chips instead of Nvidia's. It is fast, cheap to call, and its open weights are still a promise, not a download.
format: news
topics: [AI, models, open weights]
author: hey.nous
publishedAt: 2026-12-06
updatedAt: 2026-12-06
readingMinutes: 4
cover:
  src: /assets/covers/cover-minimax-m4-flagship-model.jpg
  alt: Abstract illustration of a towering stack of glowing model layers rising from a computer chip, navy and orange on a cream background
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - On December 3, 2026, MiniMax launched M4, a natively multimodal mixture-of-experts model with 2.74 trillion total parameters, 66 billion active per token, and a 1-million-token context window.
  - M4 is built to run on domestic Chinese chips, including Huawei's Ascend 950DT, using a new sparse attention design called MSA2 that cuts per-token memory needs.
  - The model is live on MiniMax's API at $0.80 per million input tokens and $3.10 per million output tokens, but the open weights are not out yet.
  - MiniMax says it will release the weights after internal and third-party safety evaluations, which it hopes to finish within the next few weeks.
  - MiniMax also says M4 broke cryptographic schemes and found unknown vulnerabilities during development, and that the public version has had some cybersecurity capabilities reduced. Those claims are MiniMax's own and have not been independently verified.
primarySources:
  - title: "MiniMax M4: The Intelligence Frontier Under Compute Constraints (MiniMax)"
    url: https://www.minimax.io/blog/m4
    publishedAt: 2026-12-03
  - title: "MiniMax launches M4 flagship model with million-token context and domestic chip support (TechNode)"
    url: https://technode.com/2026/12/04/minimax-launches-m4-flagship-model-with-million-token-context-and-domestic-chip-support/
    publishedAt: 2026-12-04
  - title: "MiniMax-AI/MiniMax-M4 technical-report repository (GitHub)"
    url: https://github.com/MiniMax-AI/MiniMax-M4
    publishedAt: 2026-12-03
relatedSlugs: [amazon-ergo-open-weights-model, glm-5-4-loop-transformer, kimi-hosted-agents]
status: published
seo:
  title: MiniMax M4: 2.74T model built for chip limits | hey.nous
  description: MiniMax launched M4, a 2.74T model built to run on domestic Chinese chips. The specs, the API price, and why the open weights are not out yet.
---

## What happened

On December 3, 2026, MiniMax introduced ==MiniMax M4==, its new flagship model, and called it "the most intelligent model we have ever trained." It is a natively multimodal mixture-of-experts model with 2.74 trillion parameters in total, 66 billion of them active for any single token, and a context window of 1 million tokens. The model is aimed at long software engineering work, research, computer use, and creative production, and MiniMax says it stands "at the intelligence frontier of both Chinese and open-source models."

M4 is available now through MiniMax's API, the M Plan subscription, and MiniMax Code, its coding agent. It also appeared the same day on Vercel's AI Gateway. What is not available is the model itself: the weights are not downloadable yet, and MiniMax says they will follow after internal and third-party safety evaluations, which it hopes to complete "within the next few weeks."

## Built for domestic chips

The engineering story is the point of this launch. MiniMax says it designed M4 to run efficiently across different chip families, and names Huawei's Ascend 950DT and T-Head's Zhenwu M890 SuperNode among the chips it used. The reason is plain: high-bandwidth memory is scarce for Chinese labs, so the model had to be shaped around that constraint rather than around Nvidia hardware.

The centerpiece is a new attention mechanism, ==MSA2== (MiniMax Sparse Attention 2), used in all 68 of M4's attention layers. MiniMax says it cuts per-token KV cache requirements by four times compared with the previous version, while prefill throughput rises 4.48 times and decoding throughput 8 times. A companion system, MFlashKV, offloads most of the KV cache to SSDs during decoding, keeping only hot blocks and indices in memory.

The company translates that into a striking comparison: at 100 tokens per second per user, M4 on Huawei's 950DT delivers three times the throughput of Kimi K3.1 running on Nvidia's most advanced GB300, even though the 950DT has only half the GB300's memory capacity and 13 percent of its compute. That is MiniMax's own comparison, using Kimi benchmark data it cites from SemiAnalysis, not an independent test.

MiniMax also says early versions of M4 helped build M4 itself, taking part in reinforcement learning data construction, infrastructure work, and monitoring, accounting for roughly 15 percent of total research compute. On Posttrain Bench v1.2, a test of post-training capability, M4 scores 38.2, which MiniMax describes as steadily approaching proprietary frontier models.

## API now, weights later

Calling M4 costs $0.80 per million input tokens and $3.10 per million output tokens, with cached input at $0.05 per million tokens. MiniMax calls that the most competitive pricing among flagship models. Reasoning is always on, with lower-effort settings that trade some reasoning for lower latency.

The open-weights question is where the announcement gets careful. MiniMax's release notes call M4 a "New Open-Weight Flagship," and partner pages describe it as an open-weight model, but the GitHub repository published with the launch holds only a 78-page technical report and the line "We will release the weights soon." Until the files and a license actually appear, "open-weight" describes an intention, not a download. No license terms have been published for the coming weights, and MiniMax has not said whether any country will be excluded, as happened with an earlier model's license.

:::info Mixture-of-experts, in one paragraph
A mixture-of-experts model splits its network into many specialist sub-networks and activates only a few of them for each token. M4 has 2.74 trillion parameters in total but switches on 66 billion per token, so most of the model sits idle on every step. That is how a very large model can stay fast and cheap to serve, and why the active-parameter number matters more than the total when you compare running costs.
:::

## The benchmarks, with the caveat attached

On benchmarks, MiniMax's own report puts M4 at the top of the open-weight field, and the independent Artificial Analysis index's December 4 edition scored M4 at 47, level with Kimi K3.1 Pro as the top open-weight model. MiniMax itself is candid about the gap to the closed frontier, writing that "a substantial gap remains compared with the very best overseas models." Treat M4 as the strongest open-weight-track option on these tests, not as a match for the best proprietary models.

The launch also came with a showcase: MiniMax gave M4 a 24-hour window and an empty directory and asked it to build a graphical desktop browser from scratch, without Chromium, WebKit, or any existing engine. Over more than 4,000 tool calls it wrote 120,000 lines of Rust, including a JavaScript engine of 32,000 lines, and the resulting browser scored 100 out of 100 on the Acid3 compatibility test. It is a demonstration, not a benchmark, but it is the kind of long-horizon agent work MiniMax is positioning M4 for.

:::ringkasan
MiniMax M4 is a 2.74-trillion-parameter model built to run on domestic Chinese chips, using a new sparse attention design to work around scarce high-bandwidth memory. It is live on MiniMax's API at $0.80 per million input tokens and $3.10 per million output tokens, and it leads the open-weight field on the benchmarks reported so far. The weights themselves are not out yet, and MiniMax hopes to release them within weeks after safety evaluations.
:::

## What it means for you

If you build with models, M4 is a new cheap flagship to call: $0.80 and $3.10 per million tokens undercuts most frontier pricing, and the 1-million-token context window suits long coding sessions and agent work. The model is also on Vercel's AI Gateway, so you can try it without a MiniMax account. But if you were waiting to download and self-host it, nothing changes today. The weights are a promise with a weeks-long horizon, and the license is unknown.

For the open-model race, M4 is the second big open-weights story in a week, after Amazon's Ergo on December 1, and it shows the center of gravity shifting: the most interesting engineering in this launch is not the parameter count but the work to make a frontier model run well on non-Nvidia hardware. MiniMax's Hong Kong-listed shares rose about 17 percent the day after the announcement, which says the market read it the same way.

:::peringatan
Do not treat M4 as an open-weight model yet. The weights are not published, the license is not published, and the "open-weight" labels on release notes and partner pages run ahead of the repository. Also, the cybersecurity claims in MiniMax's post are the company's own account, not verified findings, and the public version of M4 has deliberately reduced cybersecurity capabilities, so do not test offensive security work against the public API and expect the full model.
:::

## What is still unclear

The open questions are narrow and concrete: when the weights actually appear, on what license, and whether any country is carved out. MiniMax has also said it will offer a separate Cyber edition of M4 to compliant security research institutions, with no date and no access process published. Independent evaluations beyond the first index scores have not landed yet, so M4's real ranking against GPT-6, Claude, and Kimi K3.1 Pro is still to be settled by third parties. The model is available now through the API, so those answers will arrive quickly.
