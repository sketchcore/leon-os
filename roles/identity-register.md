# Identity register

This file lists Leon Lee's main accounts, explains how roles differ from platforms, and sets the signing rule for anything an AI writes to a shared place. It does not hold passwords, keys, tokens, or bank codes.

## Why it exists

Agents need to know which Google or GitHub identity owns which folder, and how to sign work so Leon can see who spoke on which tool. Without a single register, side chats invent identities and accounts get mixed up.

## What goes here

Three topics: Leon's accounts (table), agents versus platforms (definitions and examples), and the signing rule for shared writes. Individual role instruction files still live beside this file in [roles/](README.md); each role page should list which platforms it uses.

## How to add or change something

Leon confirms or fills in account rows, especially gaps marked “to be filled in”. Hana (Leon's HR agent) updates the agents-and-platforms wording and keeps role pages aligned with this register. When an account or signing rule changes, update this file, check [01 Leon OS - Core.md](../01%20Leon%20OS%20-%20Core.md) still matches, add a line to [03 Change Log.md](../03%20Change%20Log.md), and ask Kenji (Leon's CTO agent) to align matching rows in [inventory/README.md](../inventory/README.md). Make the change in the GitHub repository first, then update the Google Drive mirror to match.

## Who looks after it

Hana (Leon's HR agent) keeps the roles and platforms sections accurate. Leon confirms the accounts section. Kenji (Leon's CTO agent) keeps matching tool and account entries in [inventory/](../inventory/README.md).

---

## Leon's accounts

| Account | Type | What it's for | What it owns or is used for |
| --- | --- | --- | --- |
| thehongxuanlee@gmail.com | Google (personal) | Leon's personal Google account | Owns the Leon OS Drive mirror folder; Leon's personal Drive; signs in to GitHub sketchcore via Google |
| leon@connective-labs.com | Google Workspace (work) | Leon's main work identity at Connective Labs | Notion workspace login; work email |
| connectivehub.hq@gmail.com | Google (company) | Company admin account for Connective Labs | Owns the Connective Labs HQ Drive folder |
| sketchcore | GitHub (personal) | Leon's personal GitHub account | Owns the master copy of Leon OS ([sketchcore/leon-os](https://github.com/sketchcore/leon-os)) |
| connectivehub | GitHub (company) | Connective Labs' GitHub account | Company repos, e.g. connectivehub/celestia; planned backup collaborator on leon-os |
| (to be filled in) | Google (side gigs) | Leon's side-gigs Gmail | Leon to confirm address and what it owns |
| Bank/finance logins | — | — | Never listed here; credentials live in the vault |

Leon has four Gmail accounts in total: personal, work, company admin, and side gigs. Any account not yet named in the table should be filled in by Leon. Do not add passwords or tokens to this file.

## Agents and platforms

A **role** is a job with a scope, usually carried by a named agent. For example, Mira is Leon's Chief of Staff agent; Julie is Leon's information and storage agent; Hana is Leon's HR agent; Kenji is Leon's CTO agent. Role instruction pages live in this folder when written.

A **platform** is a tool where AI work happens: Grok Bot, Muse, Doubao, Notion AI, Claude, and others listed under [platforms/](../platforms/). Platform pages hold rules that apply only on that tool.

One role can run on several platforms. The Daily Time Log (DTL) is an example: it may run on Doubao when Leon is in China (for Chinese), on Notion AI (longest context, fastest search), on Grok Bot when actions are needed, or on Muse when other usage runs low. Each role's instruction page should list its platforms.

Temporary sessions, side chats, and sub-agents have no identity of their own. They act under the role or person that started them.

## Signing rule

Anything an AI writes to a shared place (Notion, GitHub, Drive) is signed **Role (Platform)**.

Examples: `Mira (Grok Bot)`, `DTL (Doubao)`.

An ad-hoc side chat with no role signs **Leon's assistant (Platform)**.