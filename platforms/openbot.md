# OpenBot

OpenBot is Leon's backup bot: it runs on DeepSeek and Claude API when Leon needs a fallback path separate from the main Grok Bot or Team Claude setup.

## Why it exists

Backup tooling has its own providers and limits. This page records how OpenBot should follow Leon OS and where OpenBot-specific rules will live.

## What goes here

How OpenBot loads Leon OS, and any OpenBot-only rules.

**Loading Leon OS:** At the start of a session, paste or attach [01 Leon OS - Core.md](../01%20Leon%20OS%20-%20Core.md) and [02 Leon OS - Quickstart.md](../02%20Leon%20OS%20-%20Quickstart.md). Core wins if anything conflicts.

**Tool-specific rules:** No tool-specific rules yet.

## How to add or change something

Add OpenBot-only rules here after Leon's approval (for example which API to prefer). Inventory-style facts about providers may eventually belong in [inventory/README.md](../inventory/README.md) as well; Kenji (Leon's CTO agent) keeps that list. Use [inbox/](../inbox/) for session notes. Update [03 Change Log.md](../03%20Change%20Log.md) when Leon OS structure changes. Make the change in the GitHub repository first, then update the Google Drive mirror to match.

## Who looks after it

Kenji (Leon's CTO agent) may own backup-bot technical rules. Julie (Leon's information and storage agent) keeps files in the right place and runs the weekly inbox review.