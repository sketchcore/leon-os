# Leon OS

This folder is Leon Lee's personal operating system: a set of plain text files that tell every AI working for him who he is, how his work is organised, where to put things, and what needs his approval.

**Version:** v0.7  
**Date:** 5 December 2026  
**Owner:** Leon Lee  
**Official copy (master):** the GitHub repository [sketchcore/leon-os](https://github.com/sketchcore/leon-os). sketchcore is Leon's personal GitHub account.  
**Drive copy:** a read-only mirror in thehongxuanlee@gmail.com Google Drive, updated after GitHub. If the two differ, GitHub wins.

## Why it exists

Leon uses many AI tools, including Grok Bot, Muse, Doubao and Claude, and those tools will change. These files are the lasting source of rules, so any new tool can read them and start correctly. They are plain Markdown, so the whole folder can be cloned, downloaded, or zipped and taken anywhere.

## What goes here

- [01 Leon OS - Core.md](01%20Leon%20OS%20-%20Core.md) is the main rules file. Read it first.
- [02 Leon OS - Quickstart.md](02%20Leon%20OS%20-%20Quickstart.md) is a short summary you can paste into a tool that cannot open this repository.
- [03 Change Log.md](03%20Change%20Log.md) is the history of changes to Leon OS itself.
- [areas/](areas/) has a home for Connective Labs (Leon's company), for projects, and for personal life.
- [roles/](roles/) holds one folder per role. The role page is `roles/<name>/README.md`. [roles/identity-register.md](roles/identity-register.md) lists Leon's accounts, roles versus platforms, and the signing rule for shared writes.
- [sops/](sops/) holds shared SOPs. A SOP that only one role uses lives in that role's folder.
- [skills/](skills/) holds shared skills. A skill that only one role uses lives in that role's folder.
- [meta/](meta/) has the storage map, the [folder layout](meta/folder-layout.md), and the [guide for writing instructions](meta/how-to-write-instructions.md).
- [inventory/](inventory/) is a pointer to the tech stack register in Notion. It does not hold the rows.
- [platforms/](platforms/) has one page per AI tool for rules that apply only on that platform. Kenji (Leon's CTO agent) owns this folder. Core still wins if anything conflicts.
- [inbox/](inbox/) is where Leon or any AI leaves short notes about lessons that must become lasting rules. Julie (Leon's information and storage agent) reviews it each week.
- [bots/](bots/) holds current Grok Bot role files (`bots/<name>.md`). Parked bots are in [bots/parked/](bots/parked/).
- [backup/](backup/) holds dated snapshots of earlier Grok Bot profile text, named by bot.
- [docs/](docs/) holds the 5 December 2026 fleet notes: [org.md](docs/org.md), [role-format.md](docs/role-format.md) and [changes.md](docs/changes.md).
- [secrets/](secrets/) is a pointer to the password manager. No passwords or keys are stored here.
- [00 README.md](00%20README.md) is a short pointer to this file, so the folder sorts clearly in Google Drive.


## Grok Bot descriptions and skills

Grok Bot descriptions and skills are the live copy. This repository is the backup, refreshed weekly.

## How to add or change something

Make the change in the GitHub repository first. Then update the Google Drive mirror to match. Do not add a new top-level file or folder without Leon's approval, or without asking Julie (Leon's information and storage agent). If you change Core, Quickstart, a role, a rule or a tool, add a line to [03 Change Log.md](03%20Change%20Log.md). Keep every file as plain Markdown. Do not convert them to Google Docs. Follow [meta/how-to-write-instructions.md](meta/how-to-write-instructions.md).

## Who looks after it

Julie (Leon's information and storage agent) looks after this folder and how it is written. Leon owns the decisions in it. Leon's other GitHub accounts, such as connectivehub, have collaborator access to the repository as a backup, in case the sketchcore account is ever blocked.

## How to read it

1. Start with [01 Leon OS - Core.md](01%20Leon%20OS%20-%20Core.md). That file is the authority.
2. If you cannot open this repository, paste [02 Leon OS - Quickstart.md](02%20Leon%20OS%20-%20Quickstart.md) into the tool. Core still wins.
3. Then open your role page at `roles/<name>/README.md` when it exists.
4. Until then, use the role list in Core and [roles/_role-template.md](roles/_role-template.md).
5. Read [roles/identity-register.md](roles/identity-register.md) for accounts and how to sign shared writes.
6. For where things live, read [meta/storage-map.md](meta/storage-map.md). For the folders, read [meta/folder-layout.md](meta/folder-layout.md).
7. For how to write a file, read [meta/how-to-write-instructions.md](meta/how-to-write-instructions.md).

## How to pack it up

Clone or download the GitHub repository, or copy the Drive mirror after it has been updated. Do not convert the `.md` files to Google Docs. They must stay as text. Do not pack secrets. The `secrets/` folder is a pointer only.

## Version

This is v0.7. Grok Bot role files are backed up in bots/, with a pre-change snapshot in backup/2026-12-05-before/. Role pages under roles/<name>/ are not filled in yet. The inventory is a pointer to Kenji's Notion tech stack register. Secrets are not stored here. Notion has not yet been updated to match this folder, except that Kenji is moving the Firecrawl and Kylon Radars rows into the register.