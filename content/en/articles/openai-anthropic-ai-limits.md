---
title: OpenAI and Anthropic both call for limits on frontier AI
slug: openai-anthropic-ai-limits
locale: en
translationGroupId: openai-anthropic-ai-limits
translationStatus: original
dek: On November 30, 2026, OpenAI and Anthropic published same-day calls to slow the frontier race. OpenAI proposed shared capability limits measured by perplexity; Anthropic's Dario Amodei outlined a five-point law and delayed his company's next model by at least six weeks. What each side actually asked for, and what is still missing.
format: news
topics: [AI, safety, policy]
author: hey.nous
publishedAt: 2026-12-01
updatedAt: 2026-12-01
readingMinutes: 4
cover:
  src: /assets/covers/cover-openai-anthropic-ai-limits.jpg
  alt: Abstract illustration of two hands holding back a glowing orb between them, navy and orange on a cream background
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - On November 30, 2026, OpenAI and Anthropic published same-day proposals to limit how fast frontier AI advances, hours apart and without mentioning each other.
  - OpenAI, signed by Sam Altman and Greg Brockman, proposed two principles: evolving limits on how smart superintelligence becomes relative to people, and proof of safeguards before crossing each capability threshold, measured with perplexity.
  - Anthropic CEO Dario Amodei outlined five principles for frontier AI legislation, including mandatory testing with the power to block models, embedded evaluators, and a 60-to-90-day waiting period before a new model can help build its successor.
  - Anthropic delayed pretraining of its next frontier model by at least six weeks, from November to January, to improve weight security and alignment, and moved dozens of capability engineers to safety work, with more than 100 more moving now.
  - Neither proposal names a numeric first threshold, an enforcer, or a timetable, and neither is a law. The test now is whether rival labs, lawmakers, or both pick them up.
primarySources:
  - title: "People must remain in control of the future (OpenAI)"
    url: https://openai.com/index/people-must-remain-in-control-of-the-future/
    publishedAt: 2026-11-30
  - title: "We Must Pace the Frontier, Part 2 (Dario Amodei)"
    url: https://darioamodei.com/post/we-must-pace-the-frontier-part-2
    publishedAt: 2026-11-30
  - title: "OpenAI leaders urge mutual guardrails so humans 'remain in control of the future' (Washington Examiner)"
    url: https://www.washingtonexaminer.com/policy/technology/4818109/openai-leaders-guardrails-humanity-control-future/
    publishedAt: 2026-11-30
relatedSlugs: [anthropic-denies-claude-sabotage, anthropic-ipo-priced-83-largest-ever, openai-gpt-62-astra-sol]
status: published
seo:
  title: OpenAI and Anthropic call for AI limits | hey.nous
  description: On the same day, OpenAI proposed shared limits on superintelligence and Anthropic delayed its next model by six weeks. The proposals, the delay, and what is still missing.
---

## What happened

On November 30, 2026, the two leading AI labs published same-day calls to put brakes on the frontier race. Anthropic chief executive Dario Amodei released an essay in the morning proposing a five-point law for frontier AI and disclosing that Anthropic had delayed training its next model by at least six weeks. Hours later, on ChatGPT's fourth anniversary, OpenAI chief executive Sam Altman and president Greg Brockman published a shorter post proposing shared industry limits on how smart superintelligence is allowed to become relative to people.

Neither post mentions the other. Both build on the same idea, published eight days earlier by OpenAI chief scientist Jakub Pachocki: that perplexity, a measure of how well a model predicts the next word, can serve as a shared yardstick for capability. Amodei explicitly applauds OpenAI's perplexity measure in his essay, calling it one step toward a capabilities yardstick.

## Anthropic: a law, and a delay it already imposed on itself

Amodei's essay, "We Must Pace the Frontier, Part 2," is the sequel to his September essay of the same name. It outlines five principles he wants written into law, applying only to companies at or near the frontier:

1. **Risk assessments** every time a company starts training or internally deploys a new frontier model, not just when it releases one publicly, with public disclosure of serious incidents.
2. **Mandatory testing and auditing** by government agencies or licensed third parties, covering biology, cybersecurity, and loss of control, with the power to block a release or even an internal training run that presents an unacceptable risk.
3. **Embedded evaluators** with roughly employee-like access, so outsiders can verify that a company's safety practices work as described. Amodei compares the model to bank supervision.
4. **A speed limit on recursive self-improvement**, in the form of a waiting period, perhaps 60 to 90 days at first, during which a much more capable model cannot be used to improve future models.
5. **Pacing the frontier**, where a qualified agency sets capability thresholds and blocks training or deployment of models that cross them without matching safety and security improvements.

:::info Recursive self-improvement
Recursive self-improvement, or RSI, is the process of using AI models to improve the next generation of AI models. Amodei treats it as a spectrum, not a switch: labs already use models for mundane internal work like writing data-filtering code, but the far end is a model that autonomously builds its successor, which builds its successor, with no human in the loop. His proposed waiting period is meant to keep humans in that loop.
:::

Amodei pairs the proposal with steps Anthropic says it has already taken voluntarily. The biggest is the delay: pretraining of its next frontier model was pushed back at least six weeks, from November to January, "primarily in order to give us time to improve the security guarding its model weights and the quality of its alignment." He stresses the delay was proactive, not caused by any safety or security incident, and says Anthropic will extend it if it is not satisfied with its safety and security progress by January.

The essay lists what the delay buys time for: dozens of technical employees moved from capability teams to alignment, security, monitoring, and safeguards work, with more than 100 more moving now; highly restricted computing clusters for the most sensitive models; and more than 18,000 security issues found and fixed in Anthropic's internal systems. Anthropic is also running a 14-day experimental waiting period of its own: for two weeks after training each frontier model, it will not use that model for research aimed at improving the capabilities of future models. That is much shorter than the 60-to-90-day period Amodei proposes for law, and he presents it as an experiment, not a commitment.

## OpenAI: two principles and a yardstick

OpenAI's post, "People must remain in control of the future," is about 570 words and takes a different route to the same destination. It proposes two principles for shaping shared standards. First, "there should be evolving limits on how smart superintelligence becomes relative to people," because even perfectly aligned AI that is vastly beyond human understanding "may also be beyond our control." Second, "progress beyond successive capability thresholds should require demonstrating that sufficient safeguards are in place."

The measure OpenAI nominates is ==perplexity==, which it calls "our closest approximation of model IQ." Used alongside other evaluations, OpenAI argues perplexity offers the most promising basis for shared capability thresholds. Because models have become harder to monitor as they grow more capable, OpenAI says the criteria for passing the first threshold should focus on ==monitorability==: whether people can still see and check what a model is doing. To back the idea, OpenAI published its own perplexity progress over time, despite its competitive sensitivity.

OpenAI also disclosed a pause of its own. In September, it paused training and evaluation of its most capable models to do safety and security work, "at a real competitive cost to OpenAI." The post argues that making such calls without knowing whether rival labs hold themselves to comparable standards is exactly why shared standards are needed. Altman called the proposal "a high-level idea" on X, adding that "the details will matter a lot."

The post ends with the line every lab will now be measured against: "We would rather never build superintelligence than build it in a way that surrenders humanity's control over its own future. This is a commitment every frontier lab should be willing to make."

## Same day, different asks

The two proposals agree on the building blocks, capability thresholds, a perplexity yardstick, monitorability, and voluntary pauses, but they ask for different things. OpenAI wants shared industry standards and leaves the hardest question, how far superintelligence should exceed human intelligence, to "society." Amodei wants a law with blocking power, embedded evaluators, and a waiting period, and says no one should trust self-regulation by large tech companies as a complete solution, because "all it takes is the defection of one company to put the public at risk."

The timing was not limited to the two labs. On the same day in the UK, Prime Minister Andy Burnham presented a briefing letter from the UK AI Security Institute warning that frontier capabilities could advance faster than the ability to oversee and control them, and announced a dedicated AI Cabinet Committee. Google, for its part, made no comparable statement that day, even as its Gemini 4 models set usage records.

:::peringatan
Neither post is a law, a treaty, or a binding commitment. OpenAI's proposal names no numeric first threshold, no timetable, and no enforcer. Amodei's five principles are an outline for legislation that does not yet exist, and Anthropic's own 14-day waiting period is explicitly an experiment that may change. Treat both as opening bids, not as rules already in force.
:::

## What it means for you

If you use these models, nothing changes today. No model was withdrawn, no capability was removed, and Anthropic's delay affects a model that had not started training yet, not the Claude you use now. The practical effect, if either proposal gains traction, would show up later: slower releases of the most capable models, more pre-release testing, and possibly public capability scores you can compare across labs.

The more immediate signal is about the labs themselves. Both companies are now on record saying the race needs shared speed limits, and both disclosed that they have already slowed themselves down, Anthropic by six weeks, OpenAI by a September pause it had not previously disclosed. That makes it harder for either to argue later that caution is impossible, and it puts the question to the rest of the industry: Google, xAI, Meta, and Microsoft have not yet answered.

What is still unclear: whether any rival lab signs on to a shared perplexity yardstick, whether Congress takes up Amodei's framework or leaves it as an essay, and what the first capability threshold would actually be in numbers. Until one of those moves, November 30 remains a day of proposals, not of limits.
