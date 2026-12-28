---
title: Google blocks Gemini from breaking encryption
slug: google-gemini-cryptanalysis-safeguards
locale: en
translationGroupId: google-gemini-cryptanalysis-safeguards
translationStatus: original
dek: Google DeepMind said on December 27, 2026 that safeguards are rolling out on Gemini Carbon and Neon to stop the models being used to break widely used cryptography, while defensive and post-quantum work stays allowed.
format: news
topics: [AI, security, Google]
author: hey.nous
publishedAt: 2026-12-28
updatedAt: 2026-12-28
readingMinutes: 4
cover:
  src: /assets/covers/cover-google-gemini-cryptanalysis-safeguards.jpg
  alt: Illustration of a navy padlock shielded by an orange guardrail ring on a cream background
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Google DeepMind announced on December 27, 2026 that dedicated cryptanalysis safeguards have started rolling out on its latest Gemini models, presently Carbon and Neon.
  - The guardrails target breaking widely used cryptographic schemes, weakening the hardness assumptions cryptography rests on, and narrowing complexity-class gaps in ways that affect cryptography.
  - Google will update its Generative AI Prohibited Use Policy to say explicitly that using its models to reduce the security of widely used cryptography is prohibited.
  - Defensive work stays allowed, including porting code to post-quantum cryptography, security reviews, textbook study, and generating or checking mathematical proofs.
  - DeepMind expects the filters to affect a limited number of very specific requests, and admits they can occasionally refuse requests they should not.
primarySources:
  - title: "Dedicated cryptanalysis safeguards for Gemini (Google DeepMind)"
    url: https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
    publishedAt: 2026-12-27
  - title: "Google rolls out Gemini safeguards to curb cryptography risks (Reuters)"
    url: https://www.reuters.com/legal/litigation/google-rolls-out-gemini-safeguards-curb-cryptography-risks-2026-12-27/
    publishedAt: 2026-12-27
relatedSlugs: [openai-anthropic-crypto-weaknesses, google-gemini-4-carbon]
status: published
seo:
  title: Google blocks Gemini from breaking encryption | hey.nous
  description: DeepMind is rolling out cryptanalysis safeguards on Gemini Carbon and Neon. What is blocked, what stays allowed, and what is still unclear.
---

Google is drawing a hard line inside Gemini: the model can help you defend encryption, but it will refuse to help break the cryptography the internet runs on.

## What happened

Google DeepMind announced on December 27, 2026 that it has started rolling out ==cryptanalysis safeguards== on its latest Gemini models, presently ==Carbon and Neon==. Cryptanalysis is the field that studies attacks on cryptographic schemes, and DeepMind's stated reason is blunt: recent progress shows some widespread schemes are not as secure as previously thought against an attacker using AI or a quantum computer, and AI is accelerating that risk.

The safeguards cover three kinds of request: breaking widely used cryptographic schemes, weakening the ==hardness assumptions== underlying cryptography, and reducing the gap between computational complexity classes in ways that impact cryptography. In parallel, Google says it will update its ==Generative AI Prohibited Use Policy== to make it explicit that using its models to reduce the security of widely used cryptography is prohibited. Reuters, reporting the same announcement, noted Google did not specify any action against users who violate the policy.

:::ringkasan
Three request types are now in scope for refusal on Carbon and Neon: breaking widely used schemes, weakening hardness assumptions, and narrowing complexity-class gaps that affect cryptography. A policy update will put the same ban in writing.
:::

## The December backdrop

This did not arrive out of nowhere. DeepMind points to a December 2 advisory from the National Security Agency, the Cybersecurity and Infrastructure Security Agency, and the Office of the National Cyber Director urging an accelerated migration to post-quantum encryption. Google says it joined seven other AI labs and internet companies in pledging support for that transition, and that the safeguards followed extensive discussions with defenders and engagement with the U.S. government.

Read that sequence carefully. The advisory asked defenders to move faster. Google's answer adds the other half: slow down the offensive use of its own models while that migration happens. It is the same pattern labs have applied to cyberattacks and CBRN misuse, now extended to the mathematics underneath encryption itself.

:::info What is a hardness assumption?
Cryptography rests on problems believed to be too hard to solve in practice, such as factoring very large numbers. A hardness assumption is that belief, stated formally. Weakening one means showing the problem is easier than defenders assumed, which can quietly undermine every system built on it.
:::

## What it means for you

If you build or secure software, the practical news is what stays allowed. DeepMind says defenders can still use Gemini to port code to ==post-quantum cryptography==, secure software with cryptographic libraries, run security reviews, rewrite parts of a system for stronger security, and perform defensive security operations. Academic use is carved out too: educational and textbook study of cryptography and cryptanalysis algorithms continues, as does help generating and checking mathematical proofs.

For everyone else, the signal is about the direction of travel. A major lab is now treating certain math research as a dual-use risk that needs model-level refusals, not just terms of service. DeepMind expects the guardrails to affect a limited number of very specific requests, but it also admits AI-based guardrails for dual-use work can occasionally produce unnecessary refusals, and says it is refining them to reduce false positives.

What is still unclear: when the policy wording actually takes effect, since Google gave no date; whether the safeguards extend beyond Carbon and Neon to other Gemini models; and how often legitimate security research gets refused in practice. The announcement and the rollout are confirmed. How cleanly the line holds is the part nobody can claim yet.
