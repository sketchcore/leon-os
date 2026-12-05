# Skills

This folder is the home for shared skills: reusable how-to guides that more than one role uses. Any of Leon's AI tools must be able to load and follow them.

## Why it exists

The same how-to is often needed in more than one role and more than one tool. A shared format means a skill can move with Leon OS, instead of living only inside Claude or only inside Grok Bot.

## What goes here

Each shared skill is its own folder under `skills/`, containing a `SKILL.md` file, plus any extra files the skill needs. Name the folder in lowercase with hyphens. The `SKILL.md` format is plain Markdown with a short header at the top. Claude and Grok Bot already use this format, so they can load the folder directly. Notion has no real skills feature. For Notion AI, paste the text of `SKILL.md` into its instructions.

If only one role uses the skill, put it in `roles/<name>/skills/<skill-name>/SKILL.md` instead. If a second role starts to use that skill, move it here and update the links on both role pages.

These shared Grok Bot skills are backed up here. Grok Bot is the live copy; this folder is the backup, refreshed weekly:

- [engineering-routing](engineering-routing/SKILL.md)
- [offload-to-other-agents](offload-to-other-agents/SKILL.md)
- [daily-time-log-format](daily-time-log-format/SKILL.md)

Example of the format (this is an illustration, not a real skill):

```
skills/
  example-skill/
    SKILL.md
    (optional extra files the skill needs)
```

`SKILL.md` starts with a short header, then the instructions:

```markdown
---
name: example-skill
description: Use when you need a one-line illustration of the skill format.
---

# Example skill

Do the task in plain steps. Keep this file portable: no markup that only one tool can read.
```

The `name` and `description` in the header tell a tool when to use the skill. Write the body so it works on any platform. Follow [meta/how-to-write-instructions.md](../meta/how-to-write-instructions.md).

## How to add or change something

Do not add a skill folder until Leon asks, or until an existing skill is being moved here. When you do add one, create a folder with a `SKILL.md` file in the format above, link it from every role page that uses it, and add a line to [03 Change Log.md](../03%20Change%20Log.md). Make the change in the GitHub repository first, then update the Google Drive mirror to match.

## Who looks after it

Julie (Leon's information and storage agent) looks after the format and where skills live. Kenji (Leon's CTO agent) helps when a skill is tied to a specific tool.