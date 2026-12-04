# Folder layout

**Version:** v0.6  
**Date:** 4 December 2026

This file lists every folder in Leon OS and says what each one holds. Leon OS is Leon Lee's operating system for all the AI agents that work for him. The layout tells an agent where to put a new file, and where not to.

## Why it exists

Agents add files to Leon OS all the time. Without a fixed layout, they put files in the wrong folder or create new folders. This file stops both.

## What goes here

This file holds one table: one row for each folder. It does not hold the rules for writing files. Those are in [how-to-write-instructions.md](how-to-write-instructions.md). Levels (1 to 5) are defined there too.

## How to add or change something

Do not add, rename, move, or remove a folder without Leon's approval. Propose the change in a pull request. After Leon approves, merge it in GitHub first. Then update this table and add one line to [03 Change Log.md](../03%20Change%20Log.md). Update Core if its text changes.

## Who looks after it

Leon owns the layout. Julie (Leon's information and storage agent) keeps this file correct and puts new files in the right folder.

## The layout

| Folder | Level | Contains | Does not contain | Owner |
|---|---|---|---|---|
| Root | 1 | `README.md`, `01 Leon OS - Core.md`, `02 Leon OS - Quickstart.md`, `03 Change Log.md` | Any other file. Do not add files to root. | Leon |
| `meta/` | 1 | The writing rules, this layout, and the [storage map](storage-map.md) | Role pages, SOPs, skills, working data | Julie |
| `roles/` | 2 | One folder per role, named in lowercase. Each folder holds `README.md` (the role page) plus any SOP or skill only that role uses. Also `org-chart.md` (kept by Hana), `identity-register.md`, and the role template. | Shared SOPs and skills. Working data. | Hana (Leon's HR agent) |
| `areas/` | 2 | One short page for each area, with links to the Notion pages for that area | Working data, copies of Notion content | Julie |
| `sops/` | 3 | One file for each shared SOP, named for the process | Role-only SOPs, skills, role descriptions, run logs | The role that owns the SOP |
| `skills/` | 4 | One folder for each shared skill, with a `SKILL.md` file | Role-only skills, SOPs, role pages, tool-only hacks | Julie |
| `platforms/` | 5 | One file for each platform. It says how Leon OS applies on that platform. | Rules that conflict with Core, role instructions, costs and prices | Kenji (Leon's CTO agent) |
| `inbox/` | none | One note for each lesson that waits for review | Finished rules, secrets | Julie |
| `inventory/` | none | `README.md` only. It links to the tech stack register in Notion. | The register itself, rows, keys | Kenji |
| `secrets/` | none | `README.md` only. It names the password manager that holds secrets. | Any secret. See the Secrets rules. | Leon |

## Rules for the folders

1. Put a new file in the folder whose level matches the file's kind.
2. If no folder fits, stop and ask Julie. Do not create a folder.
3. Put a role-only SOP in `roles/<name>/sops/`. Put a role-only skill in `roles/<name>/skills/<skill-name>/SKILL.md`.
4. If a second role starts to use that SOP or skill, move it to the shared folder. Then update the links.
5. Keep the register in Kenji's tech stack register in Notion. Do not move it into Leon OS.
6. Keep the names of `org-chart.md` and `identity-register.md` fixed. Hana updates `org-chart.md` when a role changes.
7. Add a note to `inbox/` when a platform cannot write to GitHub. Julie reviews `inbox/` each week.
8. Julie opens a pull request for the reviewed notes. Leon approves it. The pull request deletes the processed notes.
9. Name inbox notes `YYYY-MM-DD-platform-topic.md`.
10. Name each skill folder for the skill. Write the skill name in lowercase with hyphens.
11. Name each SOP file for the process, in lowercase with hyphens, and end it with `.md`.