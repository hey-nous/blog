---
title: Google's Lyria 4 lets you edit one part of a song
slug: google-lyria-4-music-editing
locale: en
translationGroupId: google-lyria-4-music-editing
translationStatus: original
dek: Lyria 4 plans a timestamped song outline before it generates, builds around your own recordings, and lets you rework one section or instrument. It is rolling out in Flow Music, the Gemini API, AI Studio, and the Gemini app for Ultra subscribers.
format: news
topics: [AI, models, music, Google]
author: hey.nous
publishedAt: 2026-12-17
updatedAt: 2026-12-17
readingMinutes: 4
cover:
  src: /assets/covers/cover-google-lyria-4-music-editing.jpg
  alt: Illustration of a song timeline with one glowing section being lifted out and reworked
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Google introduced Lyria 4 on December 15, 2026. It plans a ==timestamped song outline== before generating audio, for tracks from 45 seconds to five minutes at 48kHz.
  - You can start from your own recording, then use ==section editing== and ==stem editing== to change one verse or instrument while the rest stays put.
  - It is rolling out in Google Flow Music, the Gemini API, and Google AI Studio, plus an early preview in the Gemini app for eligible Google AI Ultra subscribers. Editing in the app comes later.
  - The Gemini API charges $0.10 per request, including each edit turn, with no free tier. A finished song that takes several edits costs several requests.
  - Every generated or edited track carries a ==SynthID== watermark. Google's quality claims are its own so far, with no independent listening test published at launch.
primarySources:
  - title: "Lyria 4: Evolving music generation into co-production (Google)"
    url: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/
    publishedAt: 2026-12-15
  - title: "Lyria 4: Google Releases Music Model With Song Editing (TSN)"
    url: https://tsnmedia.org/google-lyria-4-music-model/
    publishedAt: 2026-12-16
relatedSlugs: [google-nano-banana-3, google-flow-five-artist-tools]
status: published
seo:
  title: Lyria 4 edits one part of a song | hey.nous
  description: Google's Lyria 4 plans a song before generating, builds on your recordings, and edits single sections or stems. Where it is live and what it costs.
---

Google's new music model does not ask you to start over when one verse is wrong. That is the whole pitch of Lyria 4.

## What happened

Google introduced Lyria 4 on December 15, 2026, calling it a collaborator in the studio rather than a prompt box. Early AI music models worked in one shot: type a prompt, get a clip, regenerate everything if anything was off. Lyria 4 is built for the back-and-forth after that first clip.

The mechanism is a ==timestamped song outline==. Before generating a note, the model maps sections from intro and build-up to verse, chorus, bridge, and outro, alongside tempo, instrumentation, styling, and lyrics. Tracks run from 45 seconds to five minutes and render at 48kHz. Because the plan stays structured, you can steer it in conversation and revise specific parts after listening.

You can also start from your own sound. Upload a drum beat, guitar loop, synth line, or vocal take, and Lyria 4 layers new instruments around it or builds a full track anchored to that clip. A hummed melody can become an instrument. Google notes the limits by surface: the Gemini API currently takes instrumental uploads only, with vocal uploads coming soon.

Then comes the editing. ==Section editing== reworks one window, such as rewriting a verse's lyrics, while the rest of the song stays unchanged. ==Stem editing== extracts, swaps, or re-orchestrates individual instruments, and a whole track can flip genre, for example from Island Pop into R&B. Lyria 4 can also translate lyrics across languages including English, Spanish, French, Italian, Portuguese, and Japanese while keeping the singer's timbre and melody. Indonesian is not on that list.

:::info Stem
A stem is one isolated layer of a song, such as just the drums, just the bass, or just the vocal. Editing stems means changing one layer without touching the others.
:::

## Where you can use it, and what it costs

Lyria 4 is rolling out in Google Flow Music, where you can edit stems and sections and export into a DAW workflow, plus the Gemini API and Google AI Studio. In the Gemini app it is an early preview for eligible Google AI Ultra subscribers, with editing capabilities and broader access promised in the coming months. It is also coming to YouTube's Dream Track, rolling out now in Shorts and soon in Studio, and it is in private preview in Gemini for business via the API.

For developers, coverage of the Gemini API release notes puts Lyria 4 at $0.10 per request on the paid tier, with no free tier, and each edit turn counts as a request. So the headline price is the cost of one generation or one edit, not the cost of a finished song you iterated on five times.

Every generated or edited track carries an imperceptible ==SynthID== audio watermark that can be checked in the Gemini app or at Google's detection portal. On training, Google says it used materials that YouTube and Google has a right to use under its terms, partner agreements, and applicable law. That is a claim about rights, not a published training list.

:::peringatan
Google's sound quality claims are Google's own. No independent listening test was published alongside the launch, and Google itself lists limits still improving: very short tweaks inside a dense mix, fine mixing adjustments, complex time-signature shifts, and lyric pronunciation in some languages.
:::

## What it means for you

If you make music, the useful change is iteration cost in time, not just money. Keeping a chorus you love while replacing the verse removes the slot-machine feeling of earlier models. Starting from your own riff or hum also means the model decorates your idea instead of inventing a generic one.

If you only use the Gemini app, temper expectations for now. Ultra subscribers get the upgraded musicality and audio uploads first, but the editing that makes Lyria 4 interesting arrives later. Flow Music is where the full workflow lives today.

What is still unclear: how good the edits sound outside Google's demos, when editing and broader access reach the Gemini app, and whether lyric translation expands beyond the six languages named. The direction, though, matches what image models already did this year. Generation is becoming editing, and music just got its version.
