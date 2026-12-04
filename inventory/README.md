# Inventory

A register of every tool, subscription, cloud service, code repository, device, and API key location Leon uses, so any agent can see what exists, what state it is in, and where it runs without guessing.

## Why it exists

Leon uses many tools across work and personal life, and the set changes often. These tables are the single place to look up what exists, so a new agent does not have to guess, and so cost and overlap stay visible. Other Leon OS pages should link to a row here instead of repeating the same facts.

## What goes here

Concrete examples: Notion, Vercel, Supabase, Celestia, GitHub repositories (including [sketchcore/leon-os](https://github.com/sketchcore/leon-os)), Leon's iPhone, iPad and MacBook, paid subscriptions and AI tools (Grok Bot, Muse, Doubao, Claude, OpenBot), and a register of API keys (name and storage location only, never the secret).

### Columns (all tables)

Use these columns on every register. Keep any extra columns noted per table.

| Column | Meaning |
| --- | --- |
| **Name** | Short label agents can search for. |
| **What it is for** | One line on purpose; link official site or repo when useful. |
| **Status** | One of: **Exploring**, **Adopted**, **Deprecated**, **Removed**. |
| **Where it runs** | Host or surface (for example Leon's MacBook, Muse's computer, Celestia, `github.com/sketchcore`). |
| **Who can use it / how to reach** | Audience (all AIs, named agents, Leon only) plus how to access (URL, Room, local hostname, vault name for keys). Not full permission lists. |
| **Owner** | Account or person responsible, when known. |
| **Backup account** | Secondary account with access, when known (not a full ACL). |

Table-specific columns listed in each section stay alongside these.

## How to add or change something

Make the change in the GitHub repository first, then update the Google Drive mirror to match. Add or edit one row in the right table below. Do not invent entries. If you are unsure whether something belongs here, ask Leon. Never paste an API key, password, or token into this file. Log structural or policy changes to inventory in [03 Change Log.md](../03%20Change%20Log.md).

## Who looks after it

Kenji (Leon's CTO agent) keeps this up to date. Kenji also helps on [platforms/](../platforms/) when a rule touches models, APIs, or cost.

## Tools and subscriptions

Also includes self-hosted software and OSS modules Leon or an agent is evaluating or running.

Extra columns: **Cost**, **Who pays**.

| Name | What it is for | Cost | Who pays | Status | Where it runs | Who can use it / how to reach | Owner | Backup account |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Firecrawl (self-hosted) | Web scraping and crawling that turns pages into Markdown for LLMs. Official project: [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl). | | | Exploring | Muse's computer | Muse only; use Muse's local Firecrawl instance (endpoint not listed in Leon OS). | | |
| Kylon Radars (OSS module) | Read-only public-data radars (competitor digest, rising X posts in your category, new model releases) packaged as agent Skills and Automation templates. [KylonAI/self-driving-growth — `radars/`](https://github.com/KylonAI/self-driving-growth/tree/main/radars). | | | Exploring | Not deployed (OSS only) | Not assigned yet; install from GitHub via Kylon or another agent when adopted. | | |

## Cloud and hosting

Examples: Notion, Vercel, Supabase, Celestia.

No rows yet beyond the starter line below.

| Name | What it is for | Status | Where it runs | Who can use it / how to reach | Owner | Backup account |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |

## Code repos

GitHub (or other) repositories Leon's work depends on. Link to a tool row in the table above when the same project is both a running service and a repo; do not duplicate long descriptions.

Extra column: **Where it lives** (canonical clone URL or org/repo).

| Name | What it is for | Status | Where it lives | Where it runs | Who can use it / how to reach | Owner | Backup account |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |

## Devices

Hardware Leon or agents use.

Extra columns: **Type**, **Notes**.

| Name | Type | Status | Where it runs | Who can use it / how to reach | Owner | Backup account | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |

## API key register

Record that a secret exists, what it is for, and where it is stored (vault name or path, not the secret). Never paste the key.

Extra column: **Expiry** (if known).

| Name | What it is for | Status | Where stored | Who can use it / how to reach | Expiry | Owner | Backup account |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |