---
title: A hacker stole Gemini 4 code from Google over Christmas
slug: google-gemini-4-code-stolen-christmas
locale: en
translationGroupId: google-gemini-4-code-stolen-christmas
translationStatus: original
dek: Google says an attacker used a vulnerability involving an employee credential to copy code from Gemini 4 Hydrogen and Carbon on December 24 and 25. No user data was touched, Google says, but it has not said whether model weights were taken.
format: news
topics: [AI, Google, security]
author: hey.nous
publishedAt: 2026-12-31
updatedAt: 2026-12-31
readingMinutes: 4
cover:
  src: /assets/covers/cover-google-gemini-4-code-stolen-christmas.jpg
  alt: Illustration of a navy vault door ajar with orange light spilling out and two glowing model orbs inside
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Google disclosed on December 29, 2026 that an attacker broke into a standalone cloud testing environment on December 24 and 25 and copied code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon.
  - The attacker exploited a vulnerability involving an employee credential. Google says its security teams have blocked the access and it is working with law enforcement to identify the attacker.
  - Google says there are no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data, and no indication other models, including unreleased ones, were accessed.
  - Alphabet reported the incident to the US Securities and Exchange Commission as a material cybersecurity incident, according to Reuters and other reports of the filing.
  - Neither Google nor the filing says how much code was taken or whether it included model weights, which experts say is the detail that decides how serious the theft is.
primarySources:
  - title: "Unauthorized exfiltration from a testing environment (Google)"
    url: https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
    publishedAt: 2026-12-29
  - title: "What we know about the hack that hit Google's AI models (Reuters)"
    url: https://www.reuters.com/business/what-we-know-about-hack-that-hit-googles-ai-models-2026-12-30/
    publishedAt: 2026-12-30
relatedSlugs: [google-gemini-cryptanalysis-safeguards, google-gemini-helium]
status: published
seo:
  title: Hacker stole Gemini 4 code from Google | hey.nous
  description: An attacker copied Gemini 4 Hydrogen and Carbon code from a Google testing environment on December 24 and 25. What Google confirmed, and what it has not said.
---

Google has confirmed that an attacker copied code from two of its newest Gemini models over Christmas, in what experts call the first disclosed theft of its kind from a major AI lab.

## What happened

In a post published on December 29, 2026, Google said that on December 24 and 25 it experienced a ==cyber intrusion== into a standalone cloud testing environment hosting Gemini models. The attacker, Google said, "exploited a vulnerability involving an employee credential" to obtain copies of code from versions of ==Gemini 4 Hydrogen== and ==Gemini 4 Carbon==, two models it describes as widely available.

Google says its security teams blocked the attacker's access to the testing environment. It says there are ==no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data==, and no indication the attacker reached its other models, including unreleased next-generation ones. Products and operations continue normally, and Google says it is working with law enforcement to identify the attacker.

Alphabet, Google's parent, also reported the incident to the US Securities and Exchange Commission under the rules for material cybersecurity incidents, Reuters reported on December 30. That filing matters because companies do not file it for routine break-ins. It signals Alphabet judged the incident material, even though it gave no cost estimate.

:::ringkasan
December 24 and 25, a standalone testing environment, an employee credential vulnerability, and code copied from Gemini 4 Hydrogen and Carbon. Google says no user, customer, or training data was accessed, and the attacker is now locked out.
:::

## Why the missing detail matters

The word Google keeps using is "code", and it has not said more than that. Reuters quoted Juan Andres Guerrero-Saade of SentinelOne making the distinction plain: if the stolen material is the software that runs a trained model, the theft is not all that worrying. If it includes ==model weights==, the trained numbers that define how a model behaves, it is a different level of concern altogether. With weights, an attacker could potentially run a full copy of a model, retrain it cheaply to remove its refusals, sell it, leak it, or study it for flaws.

That is speculation about a possibility, not a finding. Google has not said weights were taken, and it has not said they were not. It also has not said how much code left, which versions were involved, when the intrusion was detected, or who the attacker is. Isaac Evans of Semgrep told Reuters this is the first publicly known theft of code from a leading AI company, and suggested Google may simply be better than rivals at detecting such a leak.

The timing adds context without proving a link. Google's disclosure came two days after Mistral reported a security incident affecting its own testing environments, and Reuters said it could not determine whether the two were related. Google itself said it has seen a number of attempts to access, distill, or exfiltrate model code from Google and other AI companies, and pointed to its Secure AI Framework and anti-distillation measures as the counter.

## What it means for you

If you use Gemini, Google's statement is reassuring on the point that touches you directly: no sign your data, chats, or account were accessed, and nothing about the models you use was tampered with. There is no password to change and no setting to check based on what Google has disclosed.

The wider lesson is about where AI value now sits. A frontier model is expensive to train and, apparently, valuable enough to steal during a holiday week through one employee credential. For companies building on Gemini, the practical question is not panic, it is whether their own testing environments and credentials are separated from production the way Google says this one was.

What is still unclear is almost everything that would size the damage: whether weights were included, how complete the copied code is, who did it, and whether the Mistral incident is connected. Until Google or investigators say more, the confirmed story is a real break-in with a carefully bounded disclosure, and the bound is exactly where the uncertainty lives.
