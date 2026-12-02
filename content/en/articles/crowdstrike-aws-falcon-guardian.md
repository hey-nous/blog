---
title: CrowdStrike and AWS bet billions on guarding AI agents
slug: crowdstrike-aws-falcon-guardian
locale: en
translationGroupId: crowdstrike-aws-falcon-guardian
translationStatus: original
dek: On December 1, 2026, CrowdStrike and Amazon Web Services expanded their partnership with a multi-billion-dollar commitment to secure AI adoption on AWS. The centerpiece is Falcon Guardian, an AI Detection and Response product for the agents now doing real work inside companies, with AWS as a design partner. Here is what was actually announced, and what was left out.
format: news
topics: [AI, security, enterprise]
author: hey.nous
publishedAt: 2026-12-02
updatedAt: 2026-12-02
readingMinutes: 4
cover:
  src: /assets/covers/cover-crowdstrike-aws-falcon-guardian.jpg
  alt: Abstract illustration of a shield guarding a network of glowing agent nodes, navy and orange on a cream background
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - On December 1, 2026, at AWS re:Invent, CrowdStrike and AWS announced an expanded strategic collaboration backed by a multi-billion-dollar relationship, with each side investing more in the other's platform.
  - Falcon Guardian is CrowdStrike's AI Detection and Response product for securing AI agents, with AWS as a design partner. It aims to stop attacks where agents execute, before they can spread across a business.
  - The two companies already collaborate through Project QuiltWorks, an industry coalition for frontier AI risk, with AWS supplying cloud infrastructure to harden the workloads where AI is built and run.
  - CrowdStrike says it has passed $5 billion in cumulative AWS Marketplace sales and won five 2026 AWS Partner Awards, and Amazon itself standardizes its cybersecurity protection on the Falcon platform.
  - The release names no dollar figure, no timeline, and no price for Falcon Guardian, so the financial scale of the deal is still unverifiable.
primarySources:
  - title: "CrowdStrike Expands AWS Collaboration to Secure AI at Global Scale (CrowdStrike)"
    url: https://www.crowdstrike.com/en-us/press-releases/crowdstrike-expands-aws-relationship-to-secure-ai/
    publishedAt: 2026-12-01
  - title: "CrowdStrike Expands Strategic Collaboration with AWS Through Multi-Billion-Dollar Commitment to Secure AI at Global Scale (Business Wire)"
    url: https://www.businesswire.com/news/home/20261130462009/en/
    publishedAt: 2026-12-01
  - title: "CrowdStrike Adds AI Agent Controls as Cloud Security ARR Passes $1 Billion (Hosting Journalist)"
    url: https://hostingjournalist.com/news/crowdstrike-adds-ai-agent-controls-as-cloud-security-arr-passes-1-billion
    publishedAt: 2026-12-01
relatedSlugs: [openai-gpt-6-cyber, anthropic-denies-claude-sabotage, signal-blocks-screenshots-ai-agents]
status: published
seo:
  title: CrowdStrike, AWS bet billions on AI agents | hey.nous
  description: CrowdStrike and AWS expanded their partnership with a multi-billion-dollar commitment to secure AI agents. Falcon Guardian, QuiltWorks, and what is still missing.
---

## What happened

On December 1, 2026, at AWS re:Invent in Las Vegas, CrowdStrike announced an expansion of its collaboration with Amazon Web Services, backed by what the companies call a strategic, multi-billion-dollar relationship. The deal aligns technology, investment, and joint sales efforts around one idea: security should be built into how AI is adopted, not bolted on after the agents are already running.

The arrangement is reciprocal. CrowdStrike will invest more in AWS cloud infrastructure, and AWS will invest more in the Falcon platform, while the two companies push AI-powered cybersecurity to more customers together. CrowdStrike framed the scale of the existing relationship in its release: it has passed $5 billion in cumulative AWS Marketplace sales, won five 2026 AWS Partner Awards including Global Security Technology Partner of the Year for the second consecutive year, and Amazon itself standardizes its cybersecurity protection on the Falcon platform.

## Falcon Guardian, in plain terms

The product at the center of the announcement is ==Falcon Guardian==, CrowdStrike's ==AI Detection and Response== (AIDR) solution for securing AI agents. Where classic security watches files and malware, AIDR watches agents: the software that reads data, calls tools, and takes actions on a company's behalf. AWS is a design partner on Guardian, helping shape how it stops attacks where agents execute, before they can spread across the business.

The same day, CrowdStrike announced that Guardian is expanding to cover agents running in cloud workloads, software-as-a-service environments, and virtualized infrastructure. Alongside it comes an extension of its Continuous Identity capability, which grants temporary privileges to people and AI agents across cloud environments and withdraws them when they are no longer needed. The idea is simple: an agent that only occasionally needs to change a setting should not hold that permission all the time.

:::info AI Detection and Response (AIDR)
AIDR is the agent-era cousin of endpoint detection and response. Instead of watching a laptop for malware, it watches what an AI agent does: which systems it touches, what data it reads, and whether its actions look like the task it was given. When something goes off script, it can stop the agent mid-task rather than cleaning up after the damage.
:::

## Project QuiltWorks: the coalition behind the deal

The partnership is not only commercial. CrowdStrike and AWS already collaborate through ==Project QuiltWorks==, CrowdStrike's industry coalition for securing frontier AI risk. AWS brings cloud infrastructure to the coalition, helping harden the workloads where AI is built and run against emerging AI risk. CrowdStrike's chief business officer, Daniel Bernard, put the pitch plainly: "AWS is where the world is building AI, and CrowdStrike is helping customers secure it." Amazon chief information security officer CJ Moses added that Amazon is "excited to extend our strategic collaboration to help customers secure the AI and agents they are running on AWS."

The timing is no accident. The announcement landed on the same day CrowdStrike said its cloud security business ended its fiscal third quarter with more than $1 billion in annual recurring revenue. Security vendors are racing to be the default guardrail for agent deployments, and the AWS deal gives CrowdStrike a distribution channel into the cloud where most enterprise agents run.

:::ringkasan
CrowdStrike and AWS deepened a partnership that was already large: $5 billion in cumulative Marketplace sales, five AWS Partner Awards this year, and Amazon itself running on Falcon. The new money and joint sales push are aimed at one thing, making security the default layer under AI agents on AWS, with Falcon Guardian as the product and QuiltWorks as the coalition behind it.
:::

## What it means for you

If your company runs AI agents on AWS, this is a signal about where the tooling is heading, not a product you can buy tomorrow with a price tag attached. The practical direction is clear: agents will get watched the way endpoints are watched today, with temporary permissions instead of standing access, and with a kill switch when an agent goes off script. If you are evaluating agent deployments, the questions to ask your vendor are the same ones this announcement raises: who sees what an agent does, how fast can it be stopped, and how long do its permissions last.

For everyone else, the deal is a useful marker of how the AI security market is consolidating. The biggest cloud and one of the biggest security vendors are aligning their roadmaps, their spending, and their sales teams around agents. That makes agent security a platform decision, not a side project.

:::peringatan
"Multi-billion-dollar" is the companies' own description, and the release publishes no exact figure, no timeline, and no per-year split, so the financial scale cannot be verified from the announcement alone. CrowdStrike also cautioned that some of the announced capabilities are still in development and subject to change, so base purchasing decisions on features that are currently available, not on the roadmap.
:::

## What is still unclear

Whether the commitment translates into new revenue for either company, and how fast, is unknowable from a press release. The release gives no price or per-agent metering for Falcon Guardian, no membership roster for QuiltWorks beyond AWS and CrowdStrike, and no timetable for the individual features. The test will be customer deployments: whether Guardian can tie an agent's actions to the task that prompted them, and whether temporary access works in practice without breaking the workflows it is meant to protect.
