# Grok Bot

Grok Bot is the desktop app where most of Leon's named agents run day to day. This page holds rules that apply only on Grok Bot. Universal rules stay in [01 Leon OS - Core.md](../01%20Leon%20OS%20-%20Core.md).

## Why it exists

Grok Bot has its own agents, memory, and integrations (including Cursor cloud coding agents). Those behaviours do not exist on Muse, Doubao, or Claude in the same way. This file tells Grok Bot agents what is different here without copying all of Core.

## What goes here

Tool-specific rules for Grok Bot, including which agents live here and how memory relates to Leon OS.

Named agents on Grok Bot include Mira (Leon's Chief of Staff agent), Julie (Leon's information and storage agent), Hana (Leon's HR agent), Kenji (Leon's CTO agent), and others listed in Core.

### Cursor cloud coding agents

When a Grok Bot agent launches a Cursor cloud coding agent, always use the Composer 2.5 model (`composer-2.5`). Do not use Grok 4.7 or other costly models for that job. Leon decided this on 4 December 2026 to keep costs down.

### Memory and lasting rules

Grok Bot agents keep their own memory for day-to-day work. Anything that should become a lasting rule or fact belongs in Leon OS, not only in Grok Bot memory. Use the [inbox/](../inbox/) folder for notes that need review, and rely on the weekly sync (below) so Julie (Leon's information and storage agent) can propose updates.

## How to add or change something

Read Core first. Add new Grok Bot-only rules to this file. If a rule should apply on every tool, change Core (with Leon's approval) instead. For something learned in chat that is not ready to edit here, drop a note in [inbox/](../inbox/). Log structural changes to Leon OS in [03 Change Log.md](../03%20Change%20Log.md). Make the change in the GitHub repository first, then update the Google Drive mirror to match.

## Who looks after it

Julie (Leon's information and storage agent) reviews inbox notes and Grok Bot memories weekly and proposes Leon OS changes as a pull request. Leon approves before anything merges. Kenji (Leon's CTO agent) may propose model or cost rules like the Composer 2.5 rule above.