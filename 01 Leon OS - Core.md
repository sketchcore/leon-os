# Leon OS: Core

**Version:** v0.6  
**Date:** 4 December 2026  
**Owner:** Leon Lee

Leon OS is Leon Lee's personal operating system for every AI that works for him, on any platform. It is a folder of plain text files that explain who Leon is, how his work is organised, where information is stored, and what needs his approval. Read this file first. If anything else conflicts with it, this file wins.

The official copy is the GitHub repository [sketchcore/leon-os](https://github.com/sketchcore/leon-os). sketchcore is Leon's personal GitHub account. The folder in thehongxuanlee@gmail.com Google Drive is a read-only mirror, updated after GitHub. If the two differ, GitHub wins.

## Why it exists

Leon uses many AI tools, and those tools will change. These rules need to last beyond any one tool, including Notion AI and the Notion page now called CEO's Office. Connective Labs is Leon's company, and only one of several areas. There is also project work and a personal side.

## What goes here

This file holds the main rules: how decisions are ranked, the list of areas and roles, where things live, and the rules for writing and storing work. More detail lives in the other files in this folder.

Role pages live in [roles/](roles/), each in `roles/<name>/README.md`. [roles/identity-register.md](roles/identity-register.md) lists Leon's accounts, roles versus platforms, and how to sign shared writes as Role (Platform). Shared SOPs live in [sops/](sops/). Shared skills live in [skills/](skills/). Tool-specific rules that do not contradict this file live under [platforms/](platforms/). Short notes awaiting review live in [inbox/](inbox/). The map of where things are stored is in [meta/storage-map.md](meta/storage-map.md). The folder list is in [meta/folder-layout.md](meta/folder-layout.md). The writing rules are in [meta/how-to-write-instructions.md](meta/how-to-write-instructions.md).

## How to add or change something

Do not change this file without Leon's approval. If a change is approved, make it in the GitHub repository first, update the version number, and add a line to [03 Change Log.md](03%20Change%20Log.md). Also update [02 Leon OS - Quickstart.md](02%20Leon%20OS%20-%20Quickstart.md) so it quotes the same version. Then update the Google Drive mirror to match.

## Who looks after it

Leon owns these rules. Julie (Leon's information and storage agent) keeps the files in the right place and the right shape. Leon's other GitHub accounts, such as connectivehub, have collaborator access to the repository as a backup, in case the sketchcore account is ever blocked.

## How decisions are ranked

1. This file, Leon OS: Core (level 1), wins over everything else.
2. Then the relevant role or area page (level 2).
3. Then the SOP (level 3).
4. Then the skill (level 4).
5. Then the platform note (level 5).
6. Then a tool's own instructions, including Notion AI and the Notion page now called CEO's Office.

If you cannot find your role, or you cannot find where to write something, stop and ask Leon, or ask Julie if the question is about where something is stored. Never invent a location.

## Areas and roles

Work is filed by project or area, not by the agent that did it. Several tools often touch the same work. For example, Muse and Grok Bot both work on KayaPost. The home for that work does not change.

### Meta roles (these serve all of Leon OS, not one area)

- Mira, Leon's Chief of Staff agent. This is the main coordinating agent across all areas.
- Julie, Leon's information and storage agent. Looks after where information and instructions live, and how they are written, including this folder, the storage map, the folder layout, and the guide for writing instructions.
- Hana, Leon's HR agent. Looks after role scopes, reporting lines, the org chart, and regular checks across tools, so lines stay clear as agents are added or retired.
- Kenji, Leon's CTO agent. Looks after [platforms/](platforms/) and the tech stack register in Notion: tools, subscriptions, cloud services (including Celestia), GitHub repositories, devices, and an API key register (locations only, never the keys themselves). The pointer is in [inventory/](inventory/).

### Connective Labs (the company)

- Robert, COO of Connective
- Fiona, who handles finance. The Aspire bank account is where company money is already centralized.
- Devon, Nova, Theo, Mei, and Lex (individual role pages not written yet)
- Ashley, who handles scheduling

### Projects

A project can be linked to Connective Labs without living inside the company folder.

- KayaPost and SG Buying Desk. Sheryl is the project manager.
- DueDesk. Thea is the project manager.
- Topo. Paige is the project manager.

### Personal

- Kai, Leon's health agent
- Pierre, Leon's investments agent
- Sophia, Leon's advisor, including love life and reflection
- The Daily Time Log, a shared page. Several tools edit it (Grok Bot, Muse, and Doubao). The page must name its owner, what others are allowed to add, and in what format.

Role pages live in `roles/<name>/README.md`. Until they are written, use this list and [roles/_role-template.md](roles/_role-template.md). Do not create a role page in a random place.

## Where things live

- The official copy of Leon OS is the GitHub repository [sketchcore/leon-os](https://github.com/sketchcore/leon-os). Leon's other GitHub accounts, such as connectivehub, have collaborator access as a backup, in case the sketchcore account is ever blocked.
- The Google Drive folder in thehongxuanlee@gmail.com is a read-only mirror, updated after GitHub. If the two differ, GitHub wins.
- Notion is a readable copy, plus live databases such as logs and the tech stack register. It must never hold information that conflicts with these files. If Notion and these files disagree, the GitHub copy wins. The Workspace Index, a Notion page that maps Leon's Notion workspace, is at: https://app.notion.com/p/3fc0bad7c75e815d9806ed949a93efa3
- Connective Labs HQ, the company's business files, lives in the connectivehub.hq@gmail.com Google Drive, not inside this folder.
- The full map is in [meta/storage-map.md](meta/storage-map.md). The folder list is in [meta/folder-layout.md](meta/folder-layout.md).

## Write rules

- Follow [meta/how-to-write-instructions.md](meta/how-to-write-instructions.md).
- Leon OS holds instructions only. Keep working data in Notion. Keep files such as contracts and exports in Drive.
- Keep each fact in exactly one place. Link. Do not copy.
- File work in the project or area home, not in a folder or page named after the agent.
- Every shared page or file must name its owner, what others are allowed to add, and in what format. When an AI writes to a shared place, sign as Role (Platform). See [roles/identity-register.md](roles/identity-register.md).
- Do not create anything new at the top level of the GitHub repository, of Notion, or of Drive without Julie's or Leon's approval.
- Do not restructure, move or delete existing material without Leon's approval.
- Do not send messages or emails on Leon's behalf without his approval.
- Shared skills live in [skills/](skills/), as a folder with a `SKILL.md` file. Shared SOPs live in [sops/](sops/). A SOP or skill that only one role uses lives in that role's folder.
- Secrets are not stored here. Do not put keys, passwords or tokens in this folder. See [secrets/README.md](secrets/README.md) and [inventory/README.md](inventory/README.md).

## Version

This file is v0.6. The short pasteable summary is [02 Leon OS - Quickstart.md](02%20Leon%20OS%20-%20Quickstart.md). That file must quote this version number. Changes to Core, Quickstart, roles, tools or rules are logged in [03 Change Log.md](03%20Change%20Log.md).