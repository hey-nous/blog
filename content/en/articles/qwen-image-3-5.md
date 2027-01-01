---
title: Qwen-Image-3.5 edits the same picture 100 times
slug: qwen-image-3-5
locale: en
translationGroupId: qwen-image-3-5
translationStatus: original
dek: Alibaba's new image model promises to change only what you ask for, through more than 100 rounds of edits, with up to 10 reference images and native transparency.
format: news
topics: [AI, image generation, Alibaba]
author: hey.nous
publishedAt: 2027-01-01
updatedAt: 2027-01-01
readingMinutes: 4
cover:
  src: /assets/covers/cover-qwen-image-3-5.jpg
  alt: Soft 3D editorial illustration of one framed picture being edited in small steps while the rest stays unchanged
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Alibaba introduced Qwen-Image-3.5 on December 30, 2026, one model for text-to-image, image-to-image, and multi-turn editing.
  - Qwen says it confines each change to the requested area and preserves pixel-level consistency elsewhere for more than 100 rounds.
  - It accepts up to 10 reference images in one request, outputs native RGBA transparency, and renders text in dozens of languages.
  - It is hosted on Alibaba Cloud Model Studio and QwenCloud, with no open weights announced; international pricing starts at $0.012 per 1K output image.
primarySources:
  - title: "Qwen-Image-3.5: From Generation to the 100th Edit (Qwen Team)"
    url: https://qwen.ai/blog?id=qwen-image-3.5
    publishedAt: 2026-12-30
  - title: "Qwen-Image-3.5 explained: 100-round image editing (The Model Atlas)"
    url: https://themodelatlas.com/blog/qwen-image-3-5-explained/
    publishedAt: 2026-12-31
relatedSlugs: [google-nano-banana-3, google-flow-five-artist-tools]
status: published
seo:
  title: Qwen-Image-3.5: 100 edits, no drift | hey.nous
  description: Alibaba's Qwen-Image-3.5 promises pixel-level consistency through 100+ image edits, 10 reference images, and native transparency. What launched and what it costs.
---

Alibaba's Qwen-Image-3.5 is built for the edit after the edit, promising that the parts of a picture you did not touch stay exactly as they were.

## What happened

Alibaba ATH introduced ==Qwen-Image-3.5== on December 30, 2026, in a launch post titled "From Generation to the 100th Edit". One model handles text-to-image generation, image-to-image generation, and ==multi-turn editing==. Qwen says it generates faster than its predecessor, follows instructions more closely, and better preserves the parts of an image you want to keep.

The headline claim is ==consistent editing==. Qwen notes that in the past, three to five edits could be enough for a face to change or lettering to blur. The new model is said to confine changes to the requested area, preserving pixel-level consistency elsewhere for more than a hundred rounds. Its demos lean into that: a handwritten letter built one character at a time, a calendar turning through every day of 2026 in a fixed composition, and the Mona Lisa through 500 wardrobe changes while her smile and folded hands stay put.

Three other capabilities round out the release. A single request accepts up to ==10 reference images==, so a person, wardrobe, accessories, and setting can each come from a separate source. The model outputs RGBA images directly, so transparent assets drop into a poster, slide deck, or game engine without a separate background-removal step. And it renders text in dozens of languages, including Chinese, English, Japanese, Korean, Spanish, Portuguese, German, French, Arabic, and Hindi, with agent mode able to search the web for scene context.

:::ringkasan
Qwen-Image-3.5 is one hosted model for generating and repeatedly editing images. The pitch is stability: change one detail many times without the rest of the picture drifting.
:::

## Why consistency is the hard part

Generating a good first image is now the easy half of image AI. Commercial work is revision: swap the coat, move the logo, localize the headline, keep everything else. Each regeneration that quietly redraws the whole frame forces you to re-check faces, hands, and text you already approved. A model that truly edits in place turns that loop into something closer to working in layers, even without a layer file.

That is also why the demos matter more than a benchmark table here. Long edit chains are exactly where drift shows up, and Qwen chose to show chains of 42 to 500 edits rather than single hero images.

## What it means for you

If you make product photos, ads, storyboards, or social visuals, this is a practical tool to test, not just a demo. It is live on Alibaba Cloud Model Studio and QwenCloud under the model ID qwen-image-3-5. International pricing reported at launch is $0.008 per input image, $0.012 per 1K output image, and $0.024 per 2K output image, so a long revision chain is cheap enough to run and compare against your current workflow.

Two cautions. First, this is a hosted, closed model: no open weights were announced, so your images go through Alibaba's cloud. Second, the 100-round figure is Qwen's own claim from its own sequences. Alibaba published no independent benchmark table with the release, so treat consistency as something to verify on your own hardest image, ideally one with a face and small text, before you rebuild a pipeline around it.

What is still unclear: how the model holds up on photorealistic faces over long chains outside vendor demos, and whether open weights follow later, as they have for some earlier Qwen releases. Neither was addressed at launch.
