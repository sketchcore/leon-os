# Change Log

This file is the history of changes to Leon OS: who changed a role, a tool, a rule, or a file, and when.

## Why it exists

Many people and AI tools will edit these files. A single log makes it possible to see what changed, and which version of the rules a tool is following.

## What goes here

One line per change, with the date in Asia/Singapore time, who made the change, what changed, and the version number. Do not log ordinary project work here. Only log changes to Leon OS itself.

## How to add or change something

Add a new row at the top of the table (just under the header) when you change Core, Quickstart, a role, a tool, a rule, or the structure of this folder. Do not edit or delete old rows. Make the change in the GitHub repository first, then update the Google Drive mirror to match.

## Who looks after it

Julie (Leon's information and storage agent) makes sure changes are logged. Anyone who edits Leon OS must add their own line.

| Date (SGT) | Who | What | Version |
| --- | --- | --- | --- |
| 5 Dec 2026 | dr eggbot v2 (Grok Bot) | Backed up Grok Bot descriptions and skills. Added bots/ (current role files and parked descriptions), backup/2026-12-05-before/ (profile snapshots from before the swap), docs/org.md, docs/role-format.md and docs/changes.md, and skills/engineering-routing, skills/offload-to-other-agents and skills/daily-time-log-format. Grok Bot remains the live copy; this repository is the backup, refreshed weekly. | v0.7 |
| 4 Dec 2026 | Cursor (Cloud Agent) | inventory/README.md: linked the Notion Tech Stack Register and stated that it is the single place for tools, subscriptions, connectors, APIs, libraries, repos, hosting, devices, and API key locations. | v0.6 |
| 4 Dec 2026 | Julie (Grok Bot) | v0.6: rewrote the writing rules in Simplified Technical English, with size limits, a field test, and a 30-day rule for retired items. Added meta/folder-layout.md and sops/. Role pages now live in roles/<name>/README.md. Role-only SOPs and skills live in that folder. Shared SOPs and skills stay in sops/ and skills/. Inventory is now a pointer to Kenji's Notion tech stack register; Kenji is moving the Firecrawl and Kylon Radars rows there. Kenji owns platforms/. Updated Core, Quickstart, README, the storage map, and the related READMEs and template. | v0.6 |
| 4 Dec 2026 | Kenji (Leon's CTO agent) | inventory/README.md: aligned all registers on Status (Exploring, Adopted, Deprecated, Removed), Where it runs, Who can use it / how to reach, Owner, and Backup account; added Firecrawl (self-hosted, Exploring, Muse's computer) and Kylon Radars OSS module (Exploring). | v0.5 DRAFT |
| 4 Dec 2026 | Julie (Leon's information and storage agent) | Added roles/identity-register.md: Leon's accounts table, agents vs platforms, signing rule Role (Platform). Updated README, Core, storage map, roles README. Bumped to v0.5 DRAFT. | v0.5 DRAFT |
| 4 Dec 2026 | Julie (Leon's information and storage agent) | Added platforms/ with README and starter pages (Grok Bot, Muse, Doubao, Claude, Hark, OpenBot). Grok Bot: Composer 2.5 for Cursor cloud agents. Added inbox/ for learns pending weekly review and PR approval. Bumped Core and README to v0.4 DRAFT. | v0.4 DRAFT |
| 4 Dec 2026 | Julie (Leon's information and storage agent) | Set the GitHub repository sketchcore/leon-os as the official copy (master). The Google Drive folder is now a read-only mirror, updated after GitHub. If they differ, GitHub wins. Added a top-level README.md as the main entry point (00 README.md is now a pointer). Noted that Leon's other GitHub accounts, such as connectivehub, get collaborator access as a backup. Bumped to v0.3 DRAFT. | v0.3 DRAFT |
| 4 Dec 2026 | Julie (Leon's information and storage agent) | Rewrote every file so each one explains what it is, why it exists, what goes here, how to change it, and who looks after it, before any other content. Inventory now has empty starter tables. Bumped to v0.2 DRAFT. | v0.2 DRAFT |
| 4 Dec 2026 | Julie (Leon's information and storage agent) | Created the Leon OS folder shell in thehongxuanlee@gmail.com Drive: Core, Quickstart, Change Log, area READMEs, role template, meta pages, inventory, skills and secrets placeholders. All marked v0.1 DRAFT. No role pages filled in. Secrets deferred. Notion not touched. | v0.1 DRAFT |