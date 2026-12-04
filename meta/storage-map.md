# Storage map

This file is the map of where Leon's information lives, and the rules for where an AI must write.

## Why it exists

Leon keeps files in a GitHub repository, in more than one Google account, and also in Notion. Without a map, agents create pages and folders in the wrong place, or invent a new location.

## What goes here

The official copy of Leon OS, where the Drive and Notion copies live, where Connective Labs company files live, and the write rules. It also points to [roles/identity-register.md](../roles/identity-register.md) (accounts, roles vs platforms, signing rule), [roles/](../roles/) (one folder per role), [sops/](../sops/) (shared SOPs), [platforms/](../platforms/) (per-tool pages), [inbox/](../inbox/) (notes for weekly review), [inventory/](../inventory/) (pointer to the Notion register), skills, and the secrets pointer.

- The official copy (master) of Leon OS is the GitHub repository [sketchcore/leon-os](https://github.com/sketchcore/leon-os). sketchcore is Leon's personal GitHub account. Leon's other GitHub accounts, such as connectivehub, have collaborator access as a backup, in case the sketchcore account is ever blocked.
- The Google Drive folder in thehongxuanlee@gmail.com is a read-only mirror, updated after GitHub. If the two differ, GitHub wins.
- Notion is a readable copy for Leon and for Notion AI, and the place for live databases such as logs and the tech stack register. Notion must never hold information that conflicts with these files. The Notion page now called CEO's Office is Notion AI's own instructions. It is not the top layer. It will later be told to follow Leon OS first.
- The Workspace Index is a Notion page that maps Leon's Notion workspace: https://app.notion.com/p/3fc0bad7c75e815d9806ed949a93efa3
- Connective Labs HQ, the company's business files, lives in the Google Drive of connectivehub.hq@gmail.com. It is not inside Leon OS, and not in Leon's personal Drive.

## How to add or change something

Do not move, rename, or add a new top-level location without Leon's approval, or without asking Julie (Leon's information and storage agent) if the question is about storage. If the map changes, update this file, check that [01 Leon OS - Core.md](../01%20Leon%20OS%20-%20Core.md) still matches, and add a line to [03 Change Log.md](../03%20Change%20Log.md). Make the change in the GitHub repository first, then update the Google Drive mirror to match.

## Who looks after it

Julie (Leon's information and storage agent) looks after this map.

## Write rules

- File work by project or area, not by which agent did it.
- Every shared page or file must name its owner, what others are allowed to add, and in what format. For example, the Daily Time Log has been edited by Grok Bot, Muse and Doubao. It must state who owns it and what others are allowed to add.
- Do not create anything new at the top level of the GitHub repository, of Notion, or of Drive without Julie's or Leon's approval.
- Do not restructure, move or delete existing material without Leon's approval.
- If you cannot find where to write, stop and ask. Never invent a location.
- Sign shared AI writes as Role (Platform). Full rule and account list: [roles/identity-register.md](../roles/identity-register.md).
- Leon OS holds instructions only. Keep working data in Notion. Keep files such as contracts and exports in Drive. Keep each fact in exactly one place. Link. Do not copy.

## Roles, SOPs, platforms and inbox

- Each role lives in `roles/<name>/`. The role page is `roles/<name>/README.md`. A SOP or skill that only that role uses lives in that folder.
- [sops/](../sops/) holds shared SOPs. [skills/](../skills/) holds shared skills.
- [platforms/](../platforms/) holds one Markdown file per AI tool. Kenji (Leon's CTO agent) owns this folder. Core wins if a platform page contradicts Core.
- [inbox/](../inbox/) is the drop folder for lessons that must become lasting rules. Julie (Leon's information and storage agent) reviews it weekly with Grok Bot memories and proposes a pull request. Leon approves before merge. Processed notes are deleted in that PR.

## Inventory, skills and secrets

- The tech stack register lives in Notion, under Kenji (Leon's CTO agent). [inventory/README.md](../inventory/README.md) is a pointer only. It does not hold the rows.
- Shared skills live in the [skills/](../skills/) folder, as a folder with a `SKILL.md` file.
- Secrets are not stored here. See [secrets/README.md](../secrets/README.md). Do not store raw secrets in Notion or in this folder.