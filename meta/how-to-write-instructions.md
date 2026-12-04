# How to write instructions

**Version:** v0.6  
**Date:** 4 December 2026

This file sets the rules for writing every file and page in Leon OS. Leon OS is Leon Lee's operating system for all the AI agents that work for him. Any agent on any platform follows these rules.

## Why it exists

Leon uses many agents on many platforms. Agents add files all the time. Without one rule set, files grow without limit, repeat each other, and contradict each other. These rules keep Leon OS short, clear, and correct.

## What goes here

This file holds the writing rules only. It does not hold role instructions or working data. For the shape of a role page, copy [roles/_role-template.md](../roles/_role-template.md). For the folders, read [folder-layout.md](folder-layout.md). For where information lives, read [storage-map.md](storage-map.md).

## How to add or change something

Do not change these rules without Leon's approval. Propose the change in a pull request. After Leon approves, merge it in GitHub first. Add one line to [03 Change Log.md](../03%20Change%20Log.md). Update the Quickstart if its text changes.

## Who looks after it

Leon owns these rules. Julie (Leon's information and storage agent) keeps them correct and checks that files follow them.

## Words used in this file

Each word has one meaning. Use the same word for the same thing everywhere.

| Word | Meaning |
|---|---|
| agent | An AI that does work for Leon. |
| role | A job with a name, such as Mira (Leon's Chief of Staff agent). One role can run on many platforms. |
| platform | The tool that runs an agent, such as Grok Bot, Muse, Claude, Doubao, or Notion AI. |
| instruction | Text that tells an agent how to act. |
| working data | Facts that change often: registers, lists, logs, and table rows. |
| register | A list of items with the same fields, kept as a table or database. |
| SOP | A recurring process with an owner and fixed steps. |
| skill | A reusable how-to that a role uses inside an SOP. |
| owner | The one agent or person who keeps a file correct. |
| level | The rank of an instruction, from 1 to 5. |
| retired | No longer in use. |
| repository | The GitHub repository sketchcore/leon-os. It is the master copy. |

## Rules for every file

1. Open every file with one or two sentences. Say what the file is and why it exists.
2. Add these sections in order: why it exists, what goes here, how to add or change, who looks after it.
3. Make the file clear to a cold reader. Do not open with a bare line such as "This is Kenji's area".
4. Introduce each agent with its role the first time it appears in a file. Example: "Kenji (Leon's CTO agent)".
5. Name the owner in the file.
6. Write in plain Markdown. Use no format that one platform alone can read.
7. Link to other files. Do not copy their text.

## Rules for sentences

1. Write one instruction in each sentence.
2. Keep each instruction to 20 words or fewer. Keep other sentences short.
3. Use the active voice and the imperative. Write "Split the table", not "The table should be split".
4. Use "must", "do", and "do not" for rules. Do not use "should", "may", "might", or "try to".
5. Use one word for one meaning. Use the words in the glossary above.
6. State the rule first. Add the reason after it, only if the reader needs it.
7. Do not use idioms, jokes, or unclear words such as "usually" and "as needed".

## Levels

1. Write each instruction at one level. The levels are:

| Level | Kind | Folder |
|---|---|---|
| 1 | Core | root |
| 2 | Role or area page | `roles/<name>/`, `areas/` |
| 3 | SOP | `sops/`, or `roles/<name>/sops/` if only one role uses it |
| 4 | Skill | `skills/`, or `roles/<name>/skills/` if only one role uses it |
| 5 | Platform note | `platforms/` |

2. If two instructions conflict, the one with the wider scope wins. Level 1 wins over level 2, and so on.
3. A skill must follow its SOP. A SOP must follow its role page.
4. Show the level in the folder and file name. Do not give a SOP or role page the name "Skill: ...".
5. Put a note in a platform file only if it changes how Leon OS applies on that platform.

## Role folders

1. Put each role in `roles/<name>/`. Use the role's first name, in lowercase.
2. Put the role page in `roles/<name>/README.md`. That page is the single entry point.
3. Put an SOP or skill that only this role uses in that folder, under `sops/` or `skills/`.
4. Put a shared SOP or skill in `sops/` or `skills/`.
5. List "SOPs I run" and "Skills I use" on the role page, with links.
6. If a second role starts to use a role-only SOP or skill, move it to the shared folder. Then update the links.

## Where information lives

1. Leon OS holds instructions only.
2. Keep working data in Notion. Keep files such as contracts and exports in Drive.
3. Link from Leon OS to the working data. Do not copy rows into Leon OS.
4. Keep each fact in exactly one place. If a second place needs the fact, link to the first.
5. If Notion and Leon OS conflict, the repository wins. Report the conflict to Julie.

## Size limits

1. Split a page when it passes about 150 lines.
2. Split a table, or move it to Notion, when it passes about 30 rows.
3. Add no other limits. Limits apply only to things that grow.

## Fields and columns

1. Add a fact, field, or column only if an agent would make a mistake without it.
2. Do not add a column with empty cells.
3. Do not add placeholder fields "for later". Add the field when it is needed.
4. Record owners and backup accounts only where an agent needs them to act.

## Retired items

1. Mark a retired item "Retired" with the date. Keep it on the live page.
2. Remove the item from the live page 30 days after the mark.
3. Do not keep history on the live page. Git and the Change Log keep it.

## Secrets

1. Never write a key, password, token, cookie, or card number in Leon OS.
2. Write the location of a secret only, such as "in the password manager".
3. If you find a secret in a file, stop. Tell Leon and Julie. Do not copy it.

## Where to write

1. Write only in the place the role page names.
2. If the place is missing or unclear, stop and ask Leon. Ask Julie if the question is about storage.
3. Do not invent a new location. Do not create top-level items without Leon's or Julie's approval.
4. Make every change in GitHub first. Update mirrors after.
5. Add one line to the [Change Log](../03%20Change%20Log.md) when you change a rule, role, SOP, skill, platform page, or folder layout.
6. When you add or change a role, tell Hana (Leon's HR agent).
7. Do not restructure, move, or delete material without Leon's approval.

## Signing

1. When you write to a shared place, sign "Role (Platform)". Example: "Kenji (Muse)".
2. A temporary session signs with the identity of its parent.
3. Use the account list in [roles/identity-register.md](../roles/identity-register.md).

## Tools that cannot open the repository

1. Paste [02 Leon OS - Quickstart.md](../02%20Leon%20OS%20-%20Quickstart.md) into the tool's system prompt.
2. Paste the role page, or a short extract, after it.
3. If the tool cannot write to GitHub, leave a note in [inbox/](../inbox/) or ask Leon to paste it.