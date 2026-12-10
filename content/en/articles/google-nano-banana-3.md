---
title: Nano Banana 3 turns image generation into editing
slug: google-nano-banana-3
locale: en
translationGroupId: google-nano-banana-3
translationStatus: original
dek: Google's new image model splits pictures into editable layers, keeps characters consistent across edits, and ships with transparent backgrounds. It is rolling out now in the Gemini app, Google Search, and the Gemini API.
format: news
topics: [AI, image generation, Google]
author: hey.nous
publishedAt: 2026-12-10
updatedAt: 2026-12-10
readingMinutes: 4
cover:
  src: /assets/covers/cover-google-nano-banana-3.jpg
  alt: Abstract soft-3D editorial illustration of a flat picture peeling into separate floating layers of background, object, and text on a cream background
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Google announced Nano Banana 3 on December 8, 2026, calling it its best and most precise image model yet, with object-level editing, native layers, and transparent backgrounds.
  - The headline feature is layering: the model can split a flat image into background, object, and text layers, fill in what was hidden behind each piece, and let you edit one layer without touching the others.
  - It also adds exact hex-code recoloring, font restyling, SVG output with live editable text in the API and Google Flow, native 1K and 2K generation with upscaling to 4K and 8K, and multi-turn consistency.
  - Every image carries a SynthID watermark and C2PA Content Credentials. The model is rolling out globally in the Gemini app, Google Search, Gemini Notebook, Google Flow, and the Gemini API, with integrations in Adobe, Figma Weave, Comfy, and Unreal Engine on the way.
primarySources:
  - title: "Nano Banana 3 brings precise creative control to your images (Google Blog)"
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
    publishedAt: 2026-12-08
  - title: "Google's Nano Banana 3 adds layers to take on pro image editing (TechCrunch)"
    url: https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/
    publishedAt: 2026-12-08
  - title: "Google Pics rolls out Nano Banana 3 (Google Blog)"
    url: https://blog.google/products-and-platforms/products/workspace/nano-banana-google-pics/
    publishedAt: 2026-12-08
relatedSlugs: [google-flow-five-artist-tools, google-gemini-4-live-translate]
status: published
seo:
  title: Nano Banana 3 edits images in layers | hey.nous
  description: Google's Nano Banana 3 splits images into editable layers, adds transparent backgrounds and SVG output, and rolls out in the Gemini app, Search, and API.
---

## What happened

Google launched ==Nano Banana 3== on December 8, 2026, its newest image generation and editing model, and the pitch is precision rather than novelty. In the announcement, Google DeepMind product leads Bea Alessio and Nicole Segaran call it the company's "best image model yet", built to give people "more precision and control over their creations". The model is rolling out globally starting today in the Gemini app, Google Search, Gemini Notebook, Google Flow, and the Gemini API, with Google Pics getting it the same day for AI Pro, Ultra, and AI Pro for Education subscribers.

The change that matters most is ==layers==. Nano Banana 3 can take a flat image and split it into separate background, object, and text layers, filling in whatever was hidden behind each piece as it goes. Edit one layer and the rest of the scene stays intact, which is the non-destructive workflow professional design tools have offered for decades and image generators have not. You can also isolate a single object with a tap, a doodle, or a prompt, then move it, recolor it, or remove it while the lighting adjusts around the change.

The rest of the feature list reads like a response to a year of user complaints. Recolor an object with an exact hex code, or restyle on-image text by naming a font. Export logos and stickers on transparent backgrounds. Request SVG output in the API or Google Flow and the image becomes a layered vector file with live editable text, shadows that shift dynamically, and labels that conform to curved surfaces. Generation runs natively at 1K and 2K, with upscaling to 4K and 8K, and Google says character and product consistency now holds across multiple scenes and many turns of editing.

## A model built for design tools, not just prompts

The positioning is deliberate. Google is not selling a better prompt box; it is selling an editing surface that fits inside the tools designers already use. Integrations are rolling out in Adobe, Figma Weave, Comfy, and Unreal Engine, and Google says it worked with studios including Zaha Hadid Architects and artist Temi Coker to shape the model around real creative workflows. For developers, the Gemini API keeps the same pricing as the previous version, according to reports, and the model is also available in Google Antigravity and Google Ads Asset Studio.

:::ringkasan
Nano Banana 3 is Google's third generation of its image model, and the first aimed squarely at professional editing: split an image into layers, change one piece at a time, and export transparent or vector files. It is live now in the Gemini app, Google Search, and the API, with design-tool integrations following.
:::

There is also a provenance story Google wants told. Every image generated or edited with Nano Banana 3 carries an imperceptible SynthID watermark and C2PA Content Credentials, so its origin and edit history can be checked in the Gemini app, Google Search, Gemini in Chrome, or by uploading the file to Google's SynthID Detector. As image editing gets precise enough to pass as photography, that check is becoming part of the product, not an afterthought.

## What it means for you

If you make images for work, the practical shift is that fixing one detail no longer means regenerating the whole picture. Swap a poster headline without breaking the layout, move a product while the lighting adjusts, or pull a subject out onto a transparent background for a sticker or icon. Free users can generate up to four images per prompt, according to reports, while Google AI Pro and Ultra subscribers get ten. If you are a designer, the integrations to watch are Figma Weave and Adobe, where the layer and SVG output could replace a round trip through a separate editor.

:::info Nano Banana
The name is Google's consumer branding for its image generation line. Earlier versions carried their underlying Gemini designation, such as Gemini 3.1 Flash Image for Nano Banana 2. This release goes by the consumer name alone, and Google has not said which Gemini model powers it.
:::

What is still unclear: Google's announcement gives no usage caps, resolution limits, or performance figures, and its improvement claims rest on Google's own examples, so real-world quality still needs independent testing. The company also has not said whether the model belongs to the Gemini 4 family, or when the Adobe and Figma integrations will reach all users. The layer editing is the headline, but the test that matters is mundane: edit the same image five times and see whether the fifth version still looks like the first.
