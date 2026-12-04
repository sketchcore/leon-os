# Role instruction template

This file is a blank template for writing the instructions of any role in Leon OS, in a shape that works in every AI tool.

## Why it exists

Roles move between tools. A standard shape means you can change the current tool field without rewriting the whole page, and any agent can find the same sections in the same order.

## What goes here

Do not write a real role into this file. Copy it to `roles/<name>/README.md`. Use the role's first name, in lowercase, for the folder name. Fill in the sections below.

## How to add or change something

If the template itself needs a new section, get Leon's approval, update this file, and add a line to [03 Change Log.md](../03%20Change%20Log.md). Then update any role pages that must match. Read [meta/how-to-write-instructions.md](../meta/how-to-write-instructions.md) for the writing rules. Make the change in the GitHub repository first, then update the Google Drive mirror to match.

## Who looks after it

Julie (Leon's information and storage agent) looks after the template. Hana (Leon's HR agent) looks after the content of each role page.

---

# Role: [Name]

**Status:** draft / active / retired  
**Version:**  
**Current tool:** (the platform running this role today; change this field when the tool changes, do not rewrite the whole page)

## Purpose

One or two sentences: what this role is for.

## Scope

What this role covers. What it does not cover.

## Reports to

Who this role reports to. Area (Connective Labs, Projects, Personal, or Meta).

## Projects

Which projects or areas this role touches.

## Current tool

Which tool runs this role today. Backup tools, if any.

## SOPs I run

List each SOP this role runs, with a link. For a shared SOP, link to `../../sops/<name>.md`. For a SOP that only this role uses, link to `sops/<name>.md` in this folder. If there are none yet, write "None yet".

## Skills I use

List each skill this role uses, with a link. For a shared skill, link to `../../skills/<name>/SKILL.md`. For a skill that only this role uses, link to `skills/<name>/SKILL.md` in this folder. If there are none yet, write "None yet".

## Where it reads

Which Leon OS files, Notion pages, Drive folders or other sources this role reads.

## Where it writes

Where work product goes. Always a project or area home, never a new top-level page, and never a location invented on the fly. If the place is unclear, stop and ask.

## What needs Leon's approval

List the actions that require Leon's explicit approval (for example sending messages or emails on his behalf, restructuring, or spending).

## Handoffs

Who this role hands work to, and when. How to leave a trail so another tool can pick up the same work.