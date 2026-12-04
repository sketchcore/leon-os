# How to write instructions

This file is a guide for writing or updating a role's instructions so they work in any AI tool, not just one.

## Why it exists

Leon uses many tools, and a new agent may need to write or update its own instructions. Without a shared method, instructions end up in different shapes and in the wrong places.

## What goes here

The writing rules, and a note on what to do when a tool cannot open the GitHub repository or this folder. The standard shape to copy is [roles/_role-template.md](../roles/_role-template.md). Finished role files belong in the [roles/](../roles/) folder.

## How to add or change something

Do not change these rules without Leon's approval. If a change is approved, update this file and add a line to [03 Change Log.md](../03%20Change%20Log.md). Make the change in the GitHub repository first, then update the Google Drive mirror to match.

## Who looks after it

Julie (Leon's information and storage agent) looks after this guide.

## Rules

1. Write in plain Markdown. Do not use a format that only one tool can read. The same file should work in Grok Bot, Claude, Muse, Doubao, Notion AI, or a future desktop agent.
2. Follow the template sections: purpose, scope, reports to, projects, current tool, where it reads, where it writes, what needs Leon's approval, and handoffs.
3. Keep "current tool" as a field you can change. Do not put the tool's name into every paragraph.
4. Tell the role to follow Leon OS: Core first. A tool's own instructions come last.
5. Say where the role may write. Say that if the place is missing, the agent must stop and ask.
6. Do not put keys, passwords or tokens in instruction files.
7. Keep the file short enough to use. Link to other files instead of pasting long manuals.
8. When you add or change a role, tell Hana (Leon's HR agent) so the scope and reporting line stay accurate, and add a line to [03 Change Log.md](../03%20Change%20Log.md). Julie checks that the file is in the right place and the right shape.
9. For a reusable how-to that many roles might need, write a skill in the [skills/](../skills/) folder (a folder with a `SKILL.md` file), not a one-off paragraph inside a role file.

## For tools that cannot open this folder

Paste [02 Leon OS - Quickstart.md](../02%20Leon%20OS%20-%20Quickstart.md) into the tool's system prompt or custom instructions. Then paste the role file, or a short extract, after it. Quickstart must quote the version number from Core.