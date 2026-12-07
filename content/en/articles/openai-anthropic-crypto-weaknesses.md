---
title: AI models found cracks in the internet's cryptography
slug: openai-anthropic-crypto-weaknesses
locale: en
translationGroupId: openai-anthropic-crypto-weaknesses
translationStatus: original
dek: On December 5, 2026, OpenAI and Anthropic said their unreleased models had separately found weaknesses in some of the cryptography that protects the internet. They say the flaws are old, do not touch NIST's post-quantum standards, and are not an immediate threat, but they are not naming the affected algorithms or publishing how they found them.
format: news
topics: [AI, security, cryptography]
author: hey.nous
publishedAt: 2026-12-07
updatedAt: 2026-12-07
readingMinutes: 4
cover:
  src: /assets/covers/cover-openai-anthropic-crypto-weaknesses.jpg
  alt: Abstract illustration of a cracked padlock dissolving into geometric fragments, navy and orange on a cream background
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - On December 5, 2026, OpenAI and Anthropic published a joint statement saying researchers at both companies separately found weaknesses in some of the cryptography that protects the internet while testing unreleased models.
  - The companies say the weaknesses are in the underlying mathematics and have always existed, do not affect NIST's post-quantum cryptography standards, and are not an immediate threat to the public.
  - Both companies reported the findings to the US government, which referred to the discoveries in its December 2 announcement urging a faster move to post-quantum cryptography.
  - The statement names no affected algorithm, publishes no method, and gives no exact discovery timeline. Both companies say they have restricted access to the findings and tightened security around their most capable models.
  - Both companies are pulling their own migration to post-quantum cryptography forward, from several years out to the first half of 2027, with critical systems finishing earlier.
primarySources:
  - title: "Joint statement from Anthropic and OpenAI on recent advances in cryptography (Anthropic)"
    url: https://www.anthropic.com/news/joint-statement-cryptography
    publishedAt: 2026-12-05
  - title: "OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat' (TechCrunch)"
    url: https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/
    publishedAt: 2026-12-05
  - title: "OpenAI and Anthropic confirm their models found weaknesses in the internet's encryption (Engadget)"
    url: https://www.engadget.com/2337128/openai-and-anthropic-confirm-their-models-found-weaknesses-in-the-internets-encryption/
    publishedAt: 2026-12-05
relatedSlugs: [openai-anthropic-ai-limits, deepmind-ai-agents-rsa-1024, anthropic-denies-claude-sabotage]
status: published
seo:
  title: AI models found cracks in internet cryptography | hey.nous
  description: OpenAI and Anthropic say unreleased models found weaknesses in internet cryptography. What the December 5 statement says, and what it does not.
---

## What happened

On December 5, 2026, OpenAI and Anthropic published a joint statement with a sentence the internet security world had been waiting days to read: "In recent months, while testing unreleased models, researchers at Anthropic and OpenAI separately found weaknesses in some of the cryptography that protects the internet."

The statement is short, and its most important words are the ones that limit it. The weaknesses, the companies say, "are in the underlying mathematics and have always existed." They add three reassurances in the same breath: the findings "do not affect NIST's post-quantum standards and they aren't an immediate threat to the public."

Both labs say they promptly reported the weaknesses to the US government and have been working closely with it since, including on what to disclose and when. The government, the statement says, referred to the discoveries in its December 2 announcement, when the Office of the National Cyber Director, the NSA, and CISA urged operators of national security systems to accelerate their move to ==post-quantum cryptography==.

:::ringkasan
Two rival labs, testing separate unreleased models, independently found weaknesses in cryptography that is in use today. They told the US government first, and the government pointed at the discoveries in its December 2 call to move faster to post-quantum standards. The labs say the flaws are old and not an immediate threat, but they are not naming the affected algorithms.
:::

## The week that led here

The December 5 statement was the last of several publications in six days, and the order matters. On November 30, Anthropic published four theoretical papers on lattice cryptography, with a Lean formalization of the results. The December 5 statement says the new findings are unrelated to those papers.

On December 2, the government agencies issued their advisory, and nine major tech companies, Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle, published a separate statement backing the guidance to prioritize the shift to post-quantum cryptography. Neither the government advisory nor the industry statement mentioned any discovery at the time.

The December 5 statement fills that gap, and only that gap. It does not name an algorithm, describe a method, or give an exact timeline for when the weaknesses were found. The companies say they have "restricted access to these findings, tightened security around our most capable models, and are not publishing our methods or exact discovery timelines." They are also increasing safeguards around their commercial and internal models to prevent them from helping to develop new attacks on widely used cryptography.

Their stated reasoning is that finding weaknesses early gives defenders time to act. "This is best practice in cryptography: systems earn trust by surviving repeated attempts to break them," the statement says, quoting Turing Award-winning cryptographer Shafi Goldwasser: slowing legitimate research will not prevent adversaries from making similar discoveries.

## What it means for you

If you run systems or ship software, the practical message is the same one the government gave on December 2: move to post-quantum cryptography faster than planned. The labs are doing it themselves, and on an aggressive schedule. Both say they are "aggressively bringing forward the migration of our own systems from several years out to the first half of 2027, with critical systems finishing migration earlier."

Nothing in the statement says to change a password, rotate a key today, or stop using a specific product. The labs' own assessment is that there is no immediate threat to the public, and the new NIST standards rely on different mathematical principles that, according to the statement, do not share the same weaknesses.

The finding that should make security teams sit up is the independence of it. Two separate teams, testing separate ==unreleased models==, converged on the same class of problem. That is the detail that turns this from a single lab's result into evidence that AI systems are now capable of finding weaknesses in the math underneath widely used cryptography, and that the capability is not confined to one company.

:::peringatan
No algorithm has been named. Online speculation since December 5 has attached names to the weaknesses, including specific elliptic curves, but none of that appears in the statement, the government advisory, or any official publication. Treat every named algorithm as unconfirmed inference until a lab or an agency says it. The statement also does not mention P = BQP, and nothing published claims that result.
:::

What is still unclear: which algorithms are affected, how severe the weaknesses are in practice, when exactly they were found, and whether any other lab has found the same thing. The companies have chosen not to answer those questions, and they say the restriction is deliberate, so the details cannot be reused. Until the migration to post-quantum standards is further along, the honest summary is the one the labs gave: something real was found, it is not an emergency, and the clock on replacing old cryptography just got faster.
