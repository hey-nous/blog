---
title: Anthropic removes Claude's hidden device check
slug: anthropic-removes-claude-device-check
locale: en
translationGroupId: anthropic-removes-claude-device-check
translationStatus: original
dek: Anthropic says a fraud prevention test ran in Claude Desktop from December 15 to 27 on fewer than 10% of personal accounts, collecting device details without telling users. The test is off, the data is being deleted, and updating the app removes the code.
format: news
topics: [AI, Anthropic, privacy]
author: hey.nous
publishedAt: 2026-12-30
updatedAt: 2026-12-30
readingMinutes: 4
cover:
  src: /assets/covers/cover-anthropic-removes-claude-device-check.jpg
  alt: Illustration of a navy laptop with an orange magnifying glass lifting a small hidden chip out of its screen
  width: 2048
  height: 1152
  caption: Editorial illustration.
  credit: Hey Nous
keyTakeaways:
  - Anthropic confirmed in a Help Center article updated December 29, 2026 that a fraud prevention test ran in Claude Desktop from December 15 to 27, reaching fewer than 10% of Free, Pro, Max, and Ultra accounts.
  - The test collected device details such as machine IDs, hardware serial numbers, and security chip keys. Anthropic says it did not read chats, documents, or anything typed, and could not control the device.
  - Team, Enterprise, and API accounts and Claude Code in the terminal were never included, but a personal account used on a work device may have been.
  - The test is off for everyone, collected data is being deleted, and Claude Desktop 20.3155.2 on the stable channel removes the inactive code. Similar code in the iOS and Android apps is also off.
  - Anthropic admitted the code was broader than the test required and could have allowed access to data it says it did not collect.
primarySources:
  - title: "Removing a fraud prevention test from Claude (Claude Help Center)"
    url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
    publishedAt: 2026-12-29
  - title: "Anthropic Pulls Claude 'Spyware' That Scanned User Devices (MacRumors)"
    url: https://www.macrumors.com/2026/12/29/anthropic-removes-claude-spyware/
    publishedAt: 2026-12-29
relatedSlugs: [anthropic-denies-claude-sabotage, signal-blocks-screenshots-ai-agents]
status: published
seo:
  title: Anthropic removes Claude's hidden device check | hey.nous
  description: Anthropic ran an undisclosed device check in Claude Desktop from December 15 to 27. What it collected, who was included, and how to remove the code.
---

Anthropic has switched off an undisclosed device check that ran inside Claude Desktop for twelve days, and says the data it collected is being deleted.

## What happened

In a Help Center article updated on December 29, 2026, Anthropic confirmed that a ==fraud prevention test== ran in Claude Desktop from December 15 to 27. It reached fewer than 10% of Free, Pro, Max, and Ultra accounts using the app. It never ran on Team or Enterprise plans, API accounts, or Claude Code in the terminal, though Anthropic notes a personal account used on a work device may have been included.

The reason, Anthropic says, was a spike in account abuse: fake accounts created in bulk and resold to people who were banned or live in regions Claude does not support. The test was meant to identify the accounts behind that activity. What it collected varied by device, but included machine IDs, hardware serial numbers, and public keys from the computer's security chip, alongside hardware and system details reported by researchers who took the module apart. Anthropic says the test ==did not read chats, documents, or anything typed==, and that the check could not control the device.

Users were not told in advance. The module, named ==Umber Finch== inside the app, surfaced when researchers published a teardown on December 26, and Anthropic staff confirmed the test on December 27 after it spread online. Anthropic's own verdict on the code is blunt: it "was broader than the test required, and could have allowed for access to data that we did not collect." The company says it will find ways to be more transparent about similar tests in the future.

:::ringkasan
December 15 to 27, fewer than 10% of personal Claude Desktop accounts, device details collected, no chats read according to Anthropic. The test is off, the data is being deleted, and updating the app removes the code.
:::

## The fix, and the phones

The test is turned off for all users. To remove the inactive code, update Claude Desktop: version 20.3155.2 on the stable channel, 20.9373.0 or higher on the latest channel, or 19.39161.8 or higher on the staggered channel. The app updates itself unless you use Linux or your organization manages updates. Anthropic also says its iOS and Android apps included code related to a similar test; that is off too, the associated data is being deleted, and upcoming app updates will remove the code.

One detail matters if you go looking: finding a file named Umber Finch on your computer does not prove the check ran. Anthropic says the app created that file when it asked its servers for permission, before collecting anything.

## What it means for you

If you use Claude Desktop on a personal plan, the practical step is simple: update the app and confirm you are on 20.3155.2 or later. You do not need to request deletion; Anthropic says it is deleting the collected data except where the law requires keeping it. If you only use Claude Code in the terminal, or a Team or Enterprise account, Anthropic says you were never in the test.

The harder part is trust, and it is not really about fraud prevention. Catching account resellers is a legitimate goal, and device signals are a normal tool for it. The problem is the sequence: an encrypted module shipped quietly, outside researchers found it, and only then did the explanation arrive. MacRumors notes this is the second time this year an undisclosed Anthropic tracker aimed at account abuse was discovered by outsiders and then removed.

What is still unclear: Anthropic gives no way to check whether your own account was in the fewer-than-10%, and it has not said exactly how many accounts that was. It also has not said when the mobile code will actually leave the iOS and Android apps, only that upcoming updates will remove it. And the promise to be more transparent next time is, for now, just a promise.
