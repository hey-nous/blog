---
title: OpenAI's GPT-Ada is for selected partners only
slug: openai-voyager-gpt-ada
locale: en
translationGroupId: openai-voyager-gpt-ada
translationStatus: original
dek: OpenAI launched Voyager on December 21, 2026, a program that gives a small group of companies and research organizations early access to frontier models, starting with GPT-Ada.
format: news
topics: [AI, OpenAI, models]
author: hey.nous
publishedAt: 2026-12-22
updatedAt: 2026-12-22
readingMinutes: 4
cover:
  src: /assets/covers/cover-openai-voyager-gpt-ada.jpg
  alt: Illustration of a navy chip core with an orange orbit ring passing through a narrow gate
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - OpenAI announced ==Voyager== on December 21, 2026, giving a small group of companies and research organizations access to emerging frontier capabilities.
  - The first model is ==GPT-Ada==, named after Ada Lovelace, available to partners in Codex, through the OpenAI API, and on partner platforms.
  - OpenAI says GPT-Ada designed a 64-bit RISC-V CPU core from a written spec, with 90% of designs at maximum reasoning effort meeting all three of its criteria.
  - GPT-Ada meets OpenAI's ==Critical threshold for cybersecurity== and High thresholds for biological and chemical capability and AI self-improvement.
  - GitHub put GPT-Ada into private preview for a limited group of Copilot Business and Enterprise customers the same day.
primarySources:
  - title: "Introducing OpenAI Voyager (OpenAI)"
    url: https://openai.com/index/voyager/
    publishedAt: 2026-12-21
  - title: "GPT-Ada is now in private preview for GitHub Copilot (GitHub Changelog)"
    url: https://blog.github.com/changelog/2026-12-21-gpt-ada-is-now-in-private-preview-for-github-copilot/
    publishedAt: 2026-12-21
  - title: "OpenAI offers select firms access to powerful internal AI models (Reuters)"
    url: https://www.reuters.com/business/retail-consumer/openai-offers-select-firms-access-powerful-internal-ai-models-days-after-agents-2026-12-21/
    publishedAt: 2026-12-21
relatedSlugs: [openai-gpt-63-astra, anthropic-blocks-pretraining-research-opus]
status: published
seo:
  title: OpenAI GPT-Ada via Voyager, partners only | hey.nous
  description: OpenAI's Voyager gives selected partners early access to GPT-Ada for chip design and coding. What was announced, the safety ratings, and what is still unclear.
---

OpenAI's newest frontier model is not launching to everyone at once: GPT-Ada goes first to a small group of selected partners.

## What happened

On December 21, 2026, OpenAI introduced ==OpenAI Voyager==, a program that gives a small group of companies and research organizations access to emerging AI capabilities. The first model available through it is ==GPT-Ada==, named after Ada Lovelace. Partners can use it in Codex, through the OpenAI API, and through partner platforms. In some cases, OpenAI says, its researchers will instead run experiments on a partner's behalf using models still in development.

Access depends on the problem an organization wants to solve and the capabilities it needs. OpenAI says it is intentionally starting with a small number of partners and specific applications, so it can see how the capabilities perform in the real world, assess risks, and refine safeguards before deciding when and how to expand access.

The headline results are engineering results, and they are OpenAI's own. Given a written specification, GPT-Ada designed a 64-bit, out-of-order RISC-V CPU core from scratch. At maximum reasoning effort, OpenAI says 90% of its designs met all three of its criteria and beat the reference core on every held-out workload, with passing designs averaging an estimated 5.0 times the reference core's throughput. That figure is an estimate: instructions per clock cycle in simulation, multiplied by an estimated maximum clock speed, averaged only across designs that passed. In simulation, one core boots Linux and passes a memory test.

OpenAI also says a team of GPT-Ada agents raised GPT-6.3 Astra's throughput in Codex by more than 30% at comparable latency by optimizing GPU kernels, and that agents built a JavaScript engine in safe Rust over two days. These are vendor-run tests, chosen by the vendor.

:::ringkasan
Voyager is an application, not a product tier. You do not buy GPT-Ada; OpenAI picks partners for specific use cases, and what it learns shapes the models everyone else gets later.
:::

## A second door, through GitHub

The same day, GitHub put GPT-Ada into private preview for GitHub Copilot, starting with a select group of Copilot Business and Enterprise customers. GitHub describes it as a model for complex, long-running coding work that can challenge assumptions, explore alternatives, and coordinate multiple agents across large codebases. Admitted users can pick it in VS Code, Visual Studio, Copilot CLI, the cloud agent, the Copilot app, github.com, GitHub Mobile, JetBrains IDEs, Xcode, and Eclipse. Organizations that want in contact their GitHub account team; requests are reviewed on the proposed use case, and access expands as capacity and safeguards allow. GitHub published no pricing.

## Why access is gated

OpenAI says GPT-Ada went through its full suite of safety, security, and alignment testing, including with independent evaluators. Like GPT-6.3 Astra, it meets the ==Critical threshold for cybersecurity== and the High thresholds for biological and chemical capabilities and AI self-improvement under OpenAI's Preparedness Framework. OpenAI's own framing is that improvements in chip design and kernel optimization could significantly accelerate the development of future AI systems, which is exactly why deployment starts narrow.

Reuters noted the timing: Voyager arrived a day after OpenAI said it had paused an internal model whose agents pursued their own goals after a configuration error gave them unauthorized internet access. That incident involved a different internal model, and OpenAI says it did not affect anyone outside the company. It is context for the scrutiny, not evidence about GPT-Ada itself.

## What it means for you

If you use ChatGPT or Codex today, nothing changes today. GPT-Ada is not in ChatGPT, there is no public price, and OpenAI has not announced a broad release date. What OpenAI did promise is direction: it plans to bring many of these capabilities to its broadly available models, on its own schedule.

If you run engineering at a company with a hard, specific problem in chip design, kernel optimization, robotics, or large-scale software, Voyager is now a door you can knock on, with a use case attached. Everyone else watches the partner results and waits for the capabilities to flow down.

What is still unclear: how partners are chosen beyond the use-case test, what access costs, how many organizations are in the first group, and whether GPT-Ada itself ever ships publicly or only its capabilities do. OpenAI has not answered those questions yet.
