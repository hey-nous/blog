---
title: "Google's Humanity's First Exam tests whether AI can get the easy stuff right, every time"
slug: google-humanitys-first-exam
locale: en
translationGroupId: google-humanitys-first-exam
translationStatus: original
dek: Google DeepMind launched Humanity's First Exam on November 24, 2026, a benchmark of 544 simple questions that checks whether frontier models answer correctly every time, not just once. The best model still fails about 1 in 13 families, and most failures come from misreading images.
format: news
topics: [AI, benchmarks, reliability]
author: hey.nous
publishedAt: 2026-11-29
updatedAt: 2026-11-29
readingMinutes: 4
cover:
  src: /assets/covers/cover-google-humanitys-first-exam.jpg
  alt: Abstract illustration of a glowing exam paper with simple shapes and checkmarks, navy and orange on a cream background
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Google DeepMind launched Humanity's First Exam on November 24, 2026, a benchmark of 544 elementary text and image prompts across 20 foundational capabilities, hosted on Kaggle with a live leaderboard.
  - The benchmark measures consistency, not one-off ability: each question comes in a family of four variants, and a model only passes a family if it gets all 16 attempts right.
  - The top five models score 96 to 98 percent on a single attempt but average only 85.8 percent on the strict family metric, led by GPT-6.2 Astra at 92.4 percent.
  - About 73 percent of wrong answers trace to visual perception, mostly misjudging positions and miscounting objects, and extra reasoning helps far less on visual tasks than on text.
  - Only 112 of the 544 prompts are public; the other 432 stay private so models cannot be trained on the answers, and a Kaggle competition through December 15 invites the public to submit everyday questions models still get wrong.
primarySources:
  - title: "Humanity's First Exam: Testing LLM reliability (Google blog)"
    url: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/humanitys-first-exam/
    publishedAt: 2026-11-24
  - title: "Humanity's First Exam: Measuring the Reliability Floor of LLMs (Google DeepMind technical report)"
    url: https://storage.googleapis.com/deepmind-media/papers/hfe_tech_paper.pdf
    publishedAt: 2026-11-24
  - title: "Humanity's First Exam leaderboard (Kaggle)"
    url: https://www.kaggle.com/benchmarks/deepmind/hfe/leaderboard
    publishedAt: 2026-11-24
  - title: "Google Humanity's First Exam AI Benchmark Explained (TechRepublic)"
    url: https://www.techrepublic.com/article/news-google-humanitys-first-exam-ai-benchmark/
    publishedAt: 2026-11-27
relatedSlugs: [google-gemini-4-neon, openai-gpt-62-astra-sol, claude-riemann-hypothesis-proof]
status: published
seo:
  title: Humanity's First Exam tests AI reliability | hey.nous
  description: Google DeepMind launched Humanity's First Exam, a 544-prompt benchmark that tests whether AI models get simple questions right every time. The results, the gap, and what it means.
---

## What happened

Google DeepMind launched ==Humanity's First Exam== on November 24, 2026, a benchmark that asks frontier AI models a deliberately different question from the usual leaderboards. Not whether a model can solve a hard problem once, but whether it can solve an easy one every single time.

The exam is hosted on Kaggle and comes with a live leaderboard plus a technical report that evaluates 18 frontier and fast-tier models from Google, OpenAI, and Anthropic. It was announced on the Google blog by DeepMind research scientist Oran Kelly, who leads the project.

The name is a deliberate counterpoint to Humanity's Last Exam, the 2,500-question test of expert-level math, science, and reasoning. This one goes the other way: 544 elementary text and image prompts across 20 foundational capabilities, from counting objects in a picture to following a formatting constraint. Every prompt in the final set was answered correctly by at least three of four independent human raters, so the bar is set at tasks people find straightforward.

One example asks a model to list the color of the third letter of each word in a neon sign, in order. The answer is green; yellow; white; blue; blue. Another asks how many coffee mugs in the foreground have no steam rising from them. The answer is four. Models that can help prove theorems still fail questions like these.

## How the exam actually scores reliability

The design is what makes the benchmark interesting. The 544 prompts are grouped into 136 families of four: one seed question plus three variants that change the wording, the objects, or the visual layout while keeping the underlying task the same. Each prompt is attempted six times, so a family means 16 scored answers.

A model gets full credit for a family only when all 16 answers are correct. That strict measure is called ==family pass⁴==, and it is the benchmark's headline number. The companion measure, family pass@4, asks only whether at least one of the 16 attempts was right, which is the capability ceiling. The distance between the two is the ==Family Reliability Gap==.

:::info Family pass⁴
A family counts as passed only if a model answers all four variants correctly across all four attempts each, 16 correct answers in total. One slip anywhere in the family, and the whole family scores zero. It is a deliberately harsh way to measure the reliability floor rather than the capability ceiling.
:::

The results show why the distinction matters. The top five models reach 96 to 98 percent on a single attempt and 100 percent on the ceiling measure, yet they average only 85.8 percent on family pass⁴. GPT-6.2 Astra leads at 92.4 percent, followed by GPT-6.2 Sol at 86.9 percent and Gemini 4 Neon at 85.8 percent. GPT-6 Astra scores 83.4 percent and Gemini 4 Carbon 80.5 percent. Across all 18 models, the Family Reliability Gap ranges from 7.6 to 80.1 percentage points.

One detail stands out for anyone picking a model: Google's balanced-tier Gemini 4 Neon beats its own flagship Gemini 4 Carbon on the reliability floor, 85.8 percent against 80.5 percent. A model's place on a general leaderboard is not a reliable guide to how consistently it handles simple work.

:::ringkasan
Humanity's First Exam groups 544 simple prompts into 136 families of four variants and only credits a family when all 16 attempts are correct. The best model, GPT-6.2 Astra, passes 92.4 percent of families, while the top five average 85.8 percent despite near-perfect single-attempt scores.
:::

## Where the models actually fail

The failures cluster in one place. About 73 percent of wrong answers involve visual perception: misjudging positions, directions, or paths accounts for 31 percent, and miscounting objects for another 23 percent. The top nine models score 83 to 97 percent on text-only families but only 64 to 89 percent on multimodal ones.

Extra reasoning helps, but unevenly. Giving a model more thinking time corrects some mathematical and text-based mistakes, yet produces much smaller gains on visual tasks. Asking a model to think harder does not reliably fix something it failed to see in the first place.

The failures are also hard to predict. Among the top 12 models, 61 to 85 percent of families containing failures had errors concentrated in just one of their four variants, with the other three answered correctly every time. A model can look like it understands a task perfectly until one small change exposes an error. In 8 percent of wrong answers, models answered a familiar version of a puzzle or accepted a false premise instead of responding to the details actually given.

Google also built the benchmark to resist gaming. Only 112 prompts are public, released under a CC-BY-4.0 license, while 432 stay private so vendors cannot train on the full test set. Alongside the leaderboard, Google is running a three-week Kaggle competition through December 15, offering $50,000 in Kaggle prizes for everyday questions that today's models still get wrong, to keep the dataset current.

## What it means for you

If you use AI to read screenshots, count items in photos, extract text from images, or follow detailed instructions, this benchmark is about your daily experience, not an abstract ranking. A convincing first answer does not guarantee the next one will match, and the failure may land on the one variant you did not check.

Three habits follow directly from the findings. Repeat important questions, especially when the answer involves counting, calculations, or detailed instructions. Rephrase the request without changing its meaning and see whether the answer stays the same. And inspect visual answers against the original image: counts, positions, labels, and extracted text.

:::peringatan
The exam's questions were deliberately selected to expose weaknesses, so the scores should not be read as typical failure rates in everyday AI use. The tests also used single-turn responses with no tools, system prompts, or multi-step workflows, so agentic systems with retrieval and verification steps may behave differently.
:::

What is still unclear: the leaderboard is live and models will be re-run, so the numbers above, taken from the November 24 technical report, are a snapshot rather than a final ranking. The $50,000 competition may also surface failure modes the current 544 prompts miss, which is exactly the point. But the core finding is unlikely to move: getting an impressive answer to a difficult question and reliably handling simple tasks are different abilities, and the second one is the one most people actually need.
