---
title: DeepMind's Gemini 4 turned 28,000 papers into Lean code
slug: deepmind-formal-papers-lean
locale: en
translationGroupId: deepmind-formal-papers
translationStatus: original
dek: Google DeepMind quietly published Formal Papers on GitHub: Lean 4 formalizations of roughly 28,000 math and computer science papers, generated autonomously by Gemini 4. Every proof is machine-checked, but DeepMind warns the translation from paper to code can still be wrong.
format: news
topics: [AI, research, math]
author: hey.nous
publishedAt: 2026-12-09
updatedAt: 2026-12-09
readingMinutes: 4
cover:
  src: /assets/covers/cover-deepmind-formal-papers-lean.jpg
  alt: Abstract soft-3D editorial illustration of stacked paper sheets folding into glowing navy geometric proof blocks on a cream background
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Google DeepMind quietly published Formal Papers on GitHub between December 2 and 4, 2026: Lean 4 formalizations of roughly 25,000 to 28,000 math and computer science papers, generated autonomously by AI, with no blog post or announcement.
  - Almost all entries name Gemini 4 as the model that did the work, and every proof is checked by the Lean 4 kernel with no unfinished steps, but DeepMind warns the translation from paper to Lean can still be wrong.
  - 1,109 papers, about 4 percent, carry a section titled "Refuted Key Results", but DeepMind says these notes should not be read as claims of errors in the source papers, and about a quarter of the flagged papers already have a newer arXiv version.
  - The count itself is moving: DeepMind's changelog says about 25,000 papers at release, while an independent count on December 5 found 27,939, and later counts found fewer as entries were added and removed.
  - The stated goal is reusable Lean libraries, not an audit of the literature: the shared PaperLib library holds about 85,800 Lean files for future formalization work.
primarySources:
  - title: "Formal Papers (Google DeepMind, GitHub)"
    url: https://github.com/google-deepmind/formal-papers
    publishedAt: 2026-12-04
  - title: "DeepMind Formal Papers: 27,939 Papers in Lean 4 (i10X News)"
    url: https://i10x.ai/news/deepmind-formal-papers-lean-4-gemini-4-27939-papers-refuted-results
    publishedAt: 2026-12-05
  - title: "DeepMind quietly releases ~25,000 AI-formalised maths papers in Lean 4 (Dealroom)"
    url: https://dealroom.co/news/179197-deepmind-quietly-releases-25-000-ai-formalised-maths-papers-in-lean-4/
    publishedAt: 2026-12-06
relatedSlugs: [claude-riemann-hypothesis-proof, deepmind-ai-agents-rsa-1024]
status: published
seo:
  title: DeepMind turned 28,000 papers into Lean code | hey.nous
  description: Gemini 4 rewrote roughly 28,000 math and CS papers as machine-checked Lean code. The proofs compile, the translation is unreviewed, and 1,109 papers are flagged.
---

## What happened

Google DeepMind has published one of the largest collections of machine-checked mathematics so far, and it did so without a blog post. Its new ==Formal Papers== project on GitHub holds ==Lean 4== formalizations of published research papers that, according to the project's README, "were generated autonomously by AI systems". The repositories appeared between December 2 and December 4, 2026, and the index repository was created on December 4.

Each paper becomes a standalone Lean project with its own metadata file. In Lean, a proof only compiles if every step checks out, so a formalization turns a paper's claims into something a computer can verify. DeepMind says every proof in the collection is checked by the Lean 4 kernel without `sorry`, the placeholder Lean uses for an unfinished step. The papers sit in 42 repositories sorted by publication period, plus a shared library called ==PaperLib== that the formalizations build on.

The scale is the story. An independent count of the metadata files on December 5 found 27,939 papers and 237,968 Lean files, with 27,286 entries naming ==Gemini 4== as the model that did the work. Almost all of them are recent: 94 percent were published in 2020 or later, and the oldest formalized works are from 2004, even though repositories exist for earlier periods. DeepMind's own changelog gives a rounder number, about 25,000 papers at the December 5 release, and the total has shifted since as entries were added and removed. Mathematics accounts for almost half the collection, led by optimization and control, followed by computer science.

## The catch: checked proofs, unchecked translations

The headline that spread online is that DeepMind's AI found errors in published papers. The data supports a narrower statement. The count found 1,109 papers, about 4 percent, carrying a section titled "Refuted Key Results". A refutation here is a Lean proof that a formalized claim is false. In one 2024 ergodic theory paper, for example, the notes list several results as refuted on the boundary of a circle while related statements inside the disc are proved.

That is a strong signal for the authors to look at. It is not yet a verdict on the paper, because DeepMind itself warns that its formalization notes often reflect omitted conventions, hidden assumptions, or translation mistakes by the AI, and "should not be read as claims of errors in the source papers". Every entry is marked agent-reviewed, and the original authors were not contacted. In about a quarter of the flagged cases where versions could be compared, the authors had already posted a newer arXiv version than the one Gemini 4 worked from, so some flagged problems may already be fixed.

:::info Lean
Lean is a proof assistant: a programming language for writing mathematics so a computer can check every step. A proof written in Lean is not an argument read and judged by a human, but code that either compiles against the theorem as stated or fails. That is what makes a proof of 17 million lines checkable in a day, and also what makes the translation from paper to code the fragile part.
:::

There is one more honest wrinkle. Where a paper relies on a well-known result that would take too much theory to prove, PaperLib states it as a "megatheorem": a tagged declaration backed by a visible axiom, so the dependency stays traceable. Only 27 papers rely on such axioms, and three of them use a Riemann hypothesis megatheorem that cites the Lean proof published by Anthropic's Levent Alpöge in November. The proofs are checked; the statements they rest on are, in those cases, assumed.

## What it means for you

If you are a researcher, the practical use is already there. Search a period repository for your arXiv ID, read the notes before reacting to a flag, and check which arXiv version was formalized first. DeepMind offers an issue template for discrepancy reports and author notes, and says there is no expectation that authors spend time reviewing these formalizations. For anyone formalizing a related result, PaperLib and the per-paper modules can save setup work, but treat them as unreviewed. "Formalized by DeepMind" means kernel-checked against an AI-written statement, not peer-reviewed.

:::peringatan
Do not quote the 1,109 flags as 1,109 papers proven wrong. DeepMind's stated goal is to build reusable Lean libraries, not to audit the mathematical literature, and its README says to treat all contents of these repositories as experimental research artifacts. The useful next step is unglamorous: authors confirming or correcting their entries. Until then, the flags are leads, not findings.
:::

What is still unclear: DeepMind has not announced the project or said how much compute it took, how the papers were selected, or whether it will contact authors about refuted results. It has also not said whether journals or arXiv will link to these formalizations. The release follows a remarkable few weeks for Lean: the claimed Riemann Hypothesis proof in November, and now a library of nearly 28,000 papers turned into checkable code by the same kind of system. The checking is real. The reading is still to come.
