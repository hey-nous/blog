---
title: ChatGPT can now see while it talks to you
slug: openai-gpt-live-1-2-video
locale: en
translationGroupId: openai-gpt-live-1-2-video
translationStatus: original
dek: OpenAI released GPT-Live-1.2 on December 18, 2026, adding live camera video and phone screen sharing to ChatGPT Voice. Paid plans get it by default, Free and Go get a lighter Quip variant, and developers get it in the API.
format: news
topics: [AI, voice, models, OpenAI]
author: hey.nous
publishedAt: 2026-12-19
updatedAt: 2026-12-19
readingMinutes: 4
cover:
  src: /assets/covers/cover-openai-gpt-live-1-2-video.jpg
  alt: Illustration of a phone camera eye and sound waves merging into one glowing orb
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - OpenAI released GPT-Live-1.2 on December 18, 2026. It can listen, speak, and process live video at the same time, adding camera video and phone screen sharing to ChatGPT Voice.
  - It is now the default voice model for Plus, Pro, Business, and Enterprise in ChatGPT, Codex, and Dots, with live video on iOS and Android. Free and Go users get GPT-Live-1.2 Quip for voice, without the video features named for paid plans.
  - ChatGPT gains 15 new voices, for 41 across 11 languages. The API gains 10, for 40 total, plus a speech_eagerness control for how quickly the model responds.
  - OpenAI says it tied or led on 4 of 5 video benchmarks and led on 4 of 5 voice benchmarks. Those are OpenAI's own evaluations, not independent tests.
  - OpenAI warns live video can miss quick movements, misread small text, or claim you finished a step you skipped.
primarySources:
  - title: "Introducing GPT-Live-1.2 with full-duplex video (OpenAI)"
    url: https://openai.com/index/introducing-gpt-live-1-2/
    publishedAt: 2026-12-18
  - title: "OpenAI adds live video chat to ChatGPT (TechCrunch)"
    url: https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/
    publishedAt: 2026-12-18
relatedSlugs: [openai-skydive-chatgpt-mac, google-gemini-4-live-translate]
status: published
seo:
  title: GPT-Live-1.2 brings live video to ChatGPT | hey.nous
  description: GPT-Live-1.2 lets ChatGPT listen, speak, and see at once, with live camera and screen sharing for paid plans. Who gets it, and what can still go wrong.
---

ChatGPT Voice can now watch what your phone camera sees while it keeps listening and talking, with no pause to take turns.

## What happened

OpenAI released ==GPT-Live-1.2== on December 18, 2026. The earlier GPT-Live models could listen and speak at the same time, an architecture OpenAI calls ==full-duplex==. This version extends that to video: the model continuously processes your speech and the video frames from your camera or shared phone screen, decides when to chime in, and hands harder reasoning to one of OpenAI's frontier models in the background.

In practice, you start a voice conversation in the ChatGPT app on iOS or Android, tap the video icon, and talk about what the camera sees. Screen sharing sits under the plus menu. OpenAI's examples are deliberately ordinary: step-by-step help assembling furniture, troubleshooting a dishwasher, translating a menu or street sign while traveling, and talking through a form or an unfamiliar app on your screen. The camera is only active when you turn live video on.

The release also adds 15 new voices to ChatGPT, in UK, Indian, Australian, and Irish English, Egyptian Arabic, Mandarin Chinese, Spain Spanish, and Turkish, bringing the total to 41 voices across 11 languages. OpenAI says instruction following improved too, including how much detail to give and when to interrupt, and that the model can tell speakers apart in noisy rooms.

:::info Full-duplex, in plain terms
Most voice assistants wait for you to finish, then think, then reply. A full-duplex model takes in sound (and now video) while it is speaking, so it can react mid-sentence, the way a person on a call does.
:::

## Who gets what

GPT-Live-1.2 is now the default voice model for Plus, Pro, Business, and Enterprise users in ChatGPT, and it also powers voice in Codex and calls with your dot. Live video and screen sharing are included for those plans on iOS and Android, and OpenAI says turning video on does not use up your allowance any faster on Plus, Pro, and Business. The older Advanced Voice engine that used to power these features was retired earlier this month.

Free and Go users get ==GPT-Live-1.2 Quip== as their default voice model instead. OpenAI describes Quip as smarter than GPT-Live-1.1 with better audio perception and instruction following, but live video and screen sharing are listed only for the paid plans above.

Developers can use GPT-Live-1.2 in the OpenAI API, including the video input, with 10 new API voices bringing that total to 40. A new speech_eagerness parameter controls how quickly the model jumps in, from fast back-and-forth to giving people more time to pause and think.

## What it means for you

The honest comparison is Google's Gemini Live, which already let you show it your surroundings and, as TechCrunch notes, recently learned to take actions like updating a list. ChatGPT has now closed the seeing gap. The difference OpenAI is selling is the conversation itself: a model that watches, listens, and speaks in one stream, and can proactively comment when something changes in front of the camera, like your form wavering mid-exercise.

The use case with real weight behind it is accessibility. Be My Eyes, the app that connects blind and low-vision users with sighted help, has been testing GPT-Live-1.2 for real-time guidance about surroundings and everyday tasks. That is the setting where a few seconds of lag or a missed detail matters most, and where this kind of model earns its keep if it works.

:::peringatan
OpenAI is explicit that live video still makes mistakes: it can miss quick movements, misread small text, or tell you a step is done when you actually skipped it. Treat it as a guide looking over your shoulder, not as verification that the job is finished.
:::

What is still unclear: whether independent testing backs OpenAI's benchmark claims (it says GPT-Live-1.2 tied or led on 4 of 5 video benchmarks and led on 4 of 5 voice benchmarks, all in its own evaluations), how the feature behaves outside the 11 voice languages, and when, if ever, live video reaches Free and Go users. If you are on a paid plan, it is already your default voice model, so the test is simple: point it at something you are fixing and see if it keeps up.
