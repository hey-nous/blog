---
title: Google's Gemini agent now runs Claude, OpenAI next
slug: google-gemini-agent-claude-openai
locale: en
translationGroupId: google-gemini-agent-claude-openai
translationStatus: original
dek: Google's business agent is rolling out worldwide, and it will happily run its rivals' models. Claude is available now, OpenAI follows in preview next week, and new coworker agents called minis handle the repeatable work.
format: news
topics: [AI, agents, Google]
author: hey.nous
publishedAt: 2026-12-11
updatedAt: 2026-12-11
readingMinutes: 4
cover:
  src: /assets/covers/cover-google-gemini-agent-claude-openai.jpg
  alt: Abstract soft-3D editorial illustration of one navy agent hub connected to three glowing model orbs on a cream background
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Google began the global rollout of its Gemini agent for business on December 9, 2026, after a private preview for select customers that started in October.
  - Administrators can now opt in to Anthropic's Claude Opus 5.5 and Claude Sonnet 5.5 inside the same agent, and OpenAI models arrive in preview next week.
  - New "minis" in preview are specialized coworker agents for repeatable work. Team minis get their own Workspace account and identity, with zero default access to private email, chats, or files.
  - The agent is built into Google Workspace, connects to Jira, Microsoft 365, Salesforce, ServiceNow, and Slack, and can query Databricks and Snowflake in plain language in preview.
primarySources:
  - title: "Gemini agent for business expands globally (Google Blog)"
    url: https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/
    publishedAt: 2026-12-09
  - title: "What's new with the Gemini agent (Google Cloud Blog)"
    url: https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent
    publishedAt: 2026-12-09
  - title: "Google Challenges Enterprise Software Rivals With Global AI Agent Rollout (PYMNTS)"
    url: https://www.pymnts.com/news/artificial-intelligence/2026/google-challenges-enterprise-software-rivals-with-global-ai-agent-rollout/
    publishedAt: 2026-12-09
relatedSlugs: [google-gemini-4-neon, openai-models-google-cloud, google-gemini-4-live-translate]
status: published
seo:
  title: Google's Gemini agent now runs Claude | hey.nous
  description: Google's Gemini agent for business goes global with Claude Opus 5.5 and Sonnet 5.5 inside, OpenAI models in preview next week, and new minis for repeatable work.
---

## What happened

Google rolled out its ==Gemini agent== for business worldwide on December 9, 2026, and the headline is who now runs inside it. The agent, introduced in October to select enterprise customers, is a single universal agent for work: one prompt box that answers questions, handles knowledge work, creates images and media, and writes and runs code, drawing on a company's business context. From today, administrators can opt in to Anthropic's Claude Opus 5.5 and Claude Sonnet 5.5 next to Google's own Gemini 4 models, with OpenAI models rolling out inside the agent in preview next week.

The rollout is phased, across web and mobile first, with a desktop app coming later. The agent now sits directly inside Google Workspace, including Gmail's AI Inbox, where one click hands multi-step work to Gemini, like drafting replies, pulling data into Sheets, or coordinating schedules with the user's permission. It also connects directly to Jira, Microsoft 365, Salesforce, ServiceNow, Slack, and more, and Google is adding over 20 open-standard partner integrations, including Salesforce Data 360, Slack, and Tableau.

## Minis: coworkers with their own inbox

The second half of the announcement is ==minis==, specialized coworker agents for the repeatable work that stalls in handoffs between people and systems: onboarding, weekly pipeline reports, launch readiness. They are in preview now and roll out over the next 10 days.

There are two kinds. Personal minis act as private extensions of your own workflow, running on your behalf and seeing only the systems and data you grant them. Team minis handle continuous coordination across a group, and they get their own verified corporate identity: a dedicated email address and Workspace account, with zero default access to private emails, chats, or files, seeing only the folders, threads, and Chat spaces explicitly shared with them. Both kinds carry a visible agent badge, a designated human owner, and scoped least-privilege access, and their actions are fully auditable.

:::ringkasan
Google's business agent is now available worldwide after two months in private preview. The two things to remember: it runs Claude today and OpenAI next week inside Google's own security perimeter, and it adds minis, small specialist agents that take on repeatable team work with their own identity.
:::

## One agent, three model families

The model choice is the part Google is selling hardest. The agent is optimized for Gemini 4 Neon, with dynamic routing across Gemini 4 Argon and Gemini 4 Hydrogen for simpler or cheaper steps. But Google's own framing is that no single model fits every job, so the admin console now lets organizations opt in to rival models instead of signing a separate contract for each one. Once the OpenAI models are live, Google says Google Cloud will be the only hyperscaler offering all three leading closed-source frontier model families inside a single enterprise platform and security boundary.

That claim is Google's own framing, not an outside audit finding, and it is worth reading that way. Microsoft and AWS both resell third-party models too. What is new here is the shape: the rival models run inside Google's agent, under Google's admin console and governance, rather than as a separate product on the same cloud.

The agent is also grounded in company data where it lives. In preview, teams can query Databricks and Snowflake in plain language without copying tables, and a Knowledge Catalog layer supplies business definitions and enforces access to authorized records only. Google's own benchmarks claim agents grounded this way are nearly four times more accurate, with up to 33 percent lower latency and up to 75 percent fewer tokens. Those are Google's numbers, not independent results.

## What it means for you

If your team already lives in Google Workspace, the practical change is that the agent stops being a separate tab and starts being part of the inbox, the doc, and the chat. One click in Gmail can hand a thread to Gemini to pull a timeline from Drive and stage a reply for approval. In Chat, you can ask it to set up a client visit, and it drafts the outreach, pauses for approval before sending, tracks replies, and finds a time. In Docs, you can highlight text and ask a team mini to propose edits in the margin under a verified identity tracked in version history.

:::info Minis
A mini is a small, specialized agent built on top of the Gemini agent for one repeatable job, like onboarding a new hire or reconciling a weekly pipeline. You direct it in plain language and it keeps running on a standing responsibility, rather than waiting for a fresh prompt each time.
:::

For small teams, the pitch is that none of this needs an IT migration. New Workspace Business customers get the agent built into Workspace apps with no separate deployment, and self-serve Team Standard and Team Premium plans start with a 30-day free trial for up to five seats. VentureBeat reports the agent is bundled into existing Workspace Business plans at no added cost. Google has not published a separate price for the third-party models inside the agent, so do not assume Claude or OpenAI usage is included until your account team confirms it.

What is still unclear: the rollout is phased, so many administrators will not see the new controls today, and Google has not said exactly when the OpenAI preview lands beyond "next week", or which plans it reaches first. The personal agent experience for consumers is also still only "coming soon", with no date. And the big open question is the one Google's claim invites: whether running rivals inside its agent makes Google the neutral platform for enterprise AI, or simply the most convenient place to buy all three.
