---
title: Four AI giants want your agents to share context
slug: interoperable-context-ai-agents
locale: en
translationGroupId: interoperable-context-ai-agents
translationStatus: original
dek: On December 7, 2026, OpenAI, Microsoft, Nvidia, and Notion published a joint letter launching an Interoperable Context working group. The pledge: the instructions, skills, and documents you build inside one AI agent should work in any agent you choose next.
format: news
topics: [AI, agents, standards]
author: hey.nous
publishedAt: 2026-12-08
updatedAt: 2026-12-08
readingMinutes: 4
cover:
  src: /assets/covers/cover-interoperable-context-ai-agents.jpg
  alt: Abstract illustration of four glowing puzzle pieces sharing one flowing ribbon of light, navy and orange on a cream background
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - On December 7, 2026, OpenAI, Microsoft, Nvidia, and Notion published a joint letter launching an Interoperable Context working group, first reported by Bloomberg and covered by Reuters the same day.
  - The letter defines interoperable context as the knowledge bases, plugins, skills, instructions, and documents you build inside one agent, made reusable in any agent through common formats and protocols.
  - The four companies commit to expanding support for interoperability standards, adopting and extending existing ones such as MCP, AGENTS.md, Agent Skills, and Agent Plugins, and building new ones together where none exist.
  - Conversation histories, memories, personalization, and internal model states are explicitly allowed to stay private inside each agent or platform, so the pledge does not cover everything you might expect to carry over.
  - The letter names no new specification, no timeline, and no governing body, and invites other companies to join the working group by emailing join@interoperable-context.org.
primarySources:
  - title: "Interoperable Context (joint letter, OpenAI, Microsoft, Nvidia, Notion)"
    url: https://interoperable-context.org/letter
    publishedAt: 2026-12-07
  - title: "Nvidia, OpenAI, Microsoft to form consortium to make AI agents interoperable, Bloomberg News reports (Reuters)"
    url: https://www.reuters.com/business/nvidia-openai-microsoft-form-consortium-make-ai-agents-interoperable-bloomberg-2026-12-07/
    publishedAt: 2026-12-07
  - title: "Tech Giants Team Up to Make AI Data Portable (PYMNTS)"
    url: https://www.pymnts.com/news/artificial-intelligence/2026/tech-giants-team-up-to-make-ai-data-portable/
    publishedAt: 2026-12-07
relatedSlugs: [signal-blocks-screenshots-ai-agents, california-sues-openai-rogue-agents, openai-chatgpt-wallet]
status: published
seo:
  title: Four AI giants back portable agent context | hey.nous
  description: OpenAI, Microsoft, Nvidia, and Notion launched an Interoperable Context working group on December 7. What the letter promises, and what it leaves out.
---

## What happened

On December 7, 2026, four companies that rarely sign the same letter did exactly that. OpenAI, Microsoft, Nvidia, and Notion published a joint letter launching an ==Interoperable Context== working group, a pledge to make the context you build inside one AI agent usable in any agent you choose next. Bloomberg reported the plan first, and Reuters covered it the same day.

The letter starts from a simple observation: as agents learn how you think and work, switching tools should not mean starting over. For agents, the letter says, "context" is what makes intelligence useful: your habits and preferences, the sources you trust, how you work, what a good email looks like. Without it, even the most capable agent cannot do its best work.

So the four companies define interoperable context as the parts of that knowledge that should travel: a knowledge base shared across many agents, plugins and skills built once and reused from a single source in any agent, and documents and artifacts that one agent creates and another can pick up and keep working on. Their commitment, in the letter's words: "Where standards already exist, we will adopt and extend them. Where they don't, we will develop them together as AI evolves."

:::ringkasan
Four of the biggest names in AI signed one letter on December 7 promising that the instructions, skills, and documents you build in one agent should work in others. It is a pledge about direction, not a product: no new format ships today, but the group commits to building on existing standards and creating new ones together.
:::

## Built on standards that already exist

The letter does not start from zero. It names four existing standards as the foundation: MCP, the Model Context Protocol that Anthropic open-sourced in November 2024 and that now sits under the Linux Foundation's Agentic AI Foundation; AGENTS.md, OpenAI's instruction file for coding agents; Agent Skills, Anthropic's format for packaged instructions; and Agent Plugins, a format for add-ons agents can install. The signatories call these "just the start."

That framing matters because the pieces are already in use. MCP connects agents to outside tools and data, AGENTS.md tells a coding agent how a project works, and Agent Skills let an agent load a packaged set of instructions on demand. What the letter adds is a promise from four vendors at once to keep those formats compatible instead of letting each platform grow its own locked-in version.

The executives put it in ownership terms. Charles Lamanna, Microsoft's executive vice president for Copilot, Agents and Platform, wrote on X that "customers should own and control the data that powers their agents and be able to use it across the AI tools they choose." Notion co-founder and CEO Ivan Zhao wrote that "customers' context belongs to customers, and it should work across every model and every agent."

Zhao also told Bloomberg that Notion crossed a milestone last month: its AI agents produced more data than its human users. Microsoft, Bloomberg reported, expects to reach the same point by the end of the decade. That is the pressure behind the letter. When agents generate more of the work than people do, the instructions and knowledge inside them become the asset, and losing them on every switch gets expensive.

## What it means for you

If you use more than one AI tool, the practical promise is straightforward. An engineering team could adopt a new coding agent that already knows how to work with the codebase, because the instructions live in a shared format rather than inside one vendor's product. A marketing or support team could run several agents from the same knowledge base, using the same skills. An individual could try a new agent while bringing along their documents, instructions, and skills.

None of that works today as a single smooth flow, and the letter does not claim otherwise. It is a statement of intent with an open invitation: other companies can join the working group by emailing join@interoperable-context.org. As of the evening of December 7, the collaborator list on the group's site showed exactly the four founding logos.

:::peringatan
Do not read this as a promise that everything moves with you. The letter explicitly says conversation histories, memories, personalization, and other internal states may reasonably stay private inside an agent or host platform, and providers may protect proprietary model and system information. If you were hoping your agent's memory of you would follow you to a rival, that is not what was promised.
:::

What is still unclear: there is no first specification, no timeline, no governing body, and no enforcement mechanism in the letter. It does not say how the working group will decide anything, or whether "interoperable" will ever extend to memories. Until a specification appears, interoperable context is a direction the four companies agreed on in public, and the test will be whether the next versions of their products actually share the same formats instead of each shipping its own.
