# Skills

This folder is the home for reusable how-to guides (called skills) that any of Leon's AI tools should be able to load and follow.

## Why it exists

The same how-to is often needed in more than one role and more than one tool. A shared format means a skill can move with Leon OS, instead of living only inside Claude or only inside Grok Bot.

## What goes here

Each skill is its own folder under `skills/`, containing a `SKILL.md` file, plus any extra files the skill needs. The `SKILL.md` format is plain Markdown with a short header at the top. Claude and Grok Bot already use this format, so they can load the folder directly. Notion has no real skills feature. For Notion AI, paste the text of `SKILL.md` into its instructions.

There are no skill folders here yet.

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

The `name` and `description` in the header tell a tool when to use the skill. Write the body so it works on any platform.

## How to add or change something

Do not add a skill folder until Leon asks, or until an existing skill is being moved here. When you do add one, create a folder with a `SKILL.md` file in the format above, and add a line to [03 Change Log.md](../03%20Change%20Log.md). Make the change in the GitHub repository first, then update the Google Drive mirror to match.

## Who looks after it

Julie (Leon's information and storage agent) looks after the format and where skills live. Kenji (Leon's CTO agent) may help when a skill is tied to a specific tool.