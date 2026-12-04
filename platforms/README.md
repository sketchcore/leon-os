# Platforms

This folder holds one page per AI tool Leon uses. Each page explains how Leon OS applies on that platform when the steps are not the same on every platform.

## Why it exists

[01 Leon OS - Core.md](../01%20Leon%20OS%20-%20Core.md) holds the rules that every AI must follow on every platform: areas, roles, where to write, and what needs Leon's approval. Some choices only make sense on one tool (which model to pick, how that tool's memory works, how to attach or paste these files). Those belong here, not in Core.

## What goes here

- [platforms/README.md](README.md) (this file) explains how platform pages relate to Core.
- One Markdown file per tool, named `platforms/<tool>.md` (for example [grok-bot.md](grok-bot.md), [muse.md](muse.md)).

A platform page holds only the rules that apply on that platform. It must not contradict Core. If a platform page and Core disagree, Core wins.

## How to add or change something

Do not add a new platform file without Leon's approval. Ask Kenji (Leon's CTO agent) if the question is about models, APIs, or cost. Ask Julie (Leon's information and storage agent) if the question is about file shape. When you add or change a platform page, read Core first, then update the page. If the change is lasting policy, add a line to [03 Change Log.md](../03%20Change%20Log.md). Tool-specific facts that are not yet ready for Core can go in [inbox/](../inbox/) until Julie folds them into a pull request. Make the change in the GitHub repository first, then update the Google Drive mirror to match.

## Who looks after it

Kenji (Leon's CTO agent) owns this folder and the content of each platform page. Julie (Leon's information and storage agent) checks that the files are in the right shape and the right place.