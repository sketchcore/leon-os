# Leon OS

This folder is Leon Lee's personal operating system: a set of plain text files that tell every AI working for him who he is, how his work is organised, where to put things, and what needs his approval.

**Version:** v0.5 DRAFT  
**Date:** 4 December 2026  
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
- [roles/](roles/) holds one instruction file per role (template only so far) and [roles/identity-register.md](roles/identity-register.md) for Leon's accounts, roles versus platforms, and signing shared writes.
- [meta/](meta/) has the storage map and the guide for writing instructions.
- [inventory/](inventory/) is the list of tools, subscriptions, cloud services, code repositories, devices and API keys.
- [skills/](skills/) is for reusable how-to guides that any tool can load.
- [platforms/](platforms/) has one page per AI tool for rules that apply only on that platform. Core still wins if anything conflicts.
- [inbox/](inbox/) is where Leon or any AI leaves short notes about learns that should become lasting rules; Julie (Leon's information and storage agent) reviews weekly.
- [secrets/](secrets/) is an empty placeholder. No passwords or keys are stored here yet.
- [00 README.md](00%20README.md) is a short pointer to this file, so the folder sorts clearly in Google Drive.

## How to add or change something

Make the change in the GitHub repository first. Then update the Google Drive mirror to match. Do not add a new top-level file or folder without Leon's approval, or without asking Julie (Leon's information and storage agent). If you change Core, Quickstart, a role, a rule or a tool, add a line to [03 Change Log.md](03%20Change%20Log.md). Keep every file as plain Markdown. Do not convert them to Google Docs.

## Who looks after it

Julie (Leon's information and storage agent) looks after this folder and how it is written. Leon owns the decisions in it. Leon's other GitHub accounts, such as connectivehub, have collaborator access to the repository as a backup, in case the sketchcore account is ever blocked.

## How to read it

1. Start with [01 Leon OS - Core.md](01%20Leon%20OS%20-%20Core.md). That file is the authority.
2. If you cannot open this repository, use [02 Leon OS - Quickstart.md](02%20Leon%20OS%20-%20Quickstart.md). Paste it into the tool's instructions. Quickstart is a short summary. Core still wins.
3. Then open the file for your role in [roles/](roles/) when it exists. Until then, use the role list in Core and the template in [roles/_role-template.md](roles/_role-template.md). Read [roles/identity-register.md](roles/identity-register.md) for accounts and how to sign shared writes.
4. For where things live, read [meta/storage-map.md](meta/storage-map.md).
5. For how to write or update a role's instructions, read [meta/how-to-write-instructions.md](meta/how-to-write-instructions.md).

## How to pack it up

Clone or download the GitHub repository, or copy the Drive mirror after it has been updated. Do not convert the `.md` files to Google Docs. They must stay as text. Do not pack secrets. The `secrets/` folder is empty on purpose until Leon chooses a password manager.

## Version

This is v0.5 DRAFT, pending Leon's review. The identity register is new in v0.5. Role instruction pages are not filled in yet. The inventory has empty tables waiting to be filled. Secrets are not stored here yet. Notion has not been updated to match this folder.