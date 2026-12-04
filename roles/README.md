# Roles

This folder holds the instruction page for each of Leon's roles, so any AI can find what a role does, who it reports to, and where it writes.

## Why it exists

If a role's instructions only live inside one tool, they get lost when the tool changes. This folder is the shared home for those instructions.

## What goes here

One folder per role, named with the role's first name in lowercase, for example `roles/robert/`. The role page is `README.md` inside that folder. That page is the single entry point. It lists "SOPs I run" and "Skills I use", with links. Write each role page from [_role-template.md](_role-template.md).

A SOP or skill that only one role uses lives in that role's folder, under `sops/` or `skills/`. Shared SOPs and skills stay in [sops/](../sops/) and [skills/](../skills/). If a second role starts to use a role-only SOP or skill, move it to the shared folder and update the links.

This folder also holds [identity-register.md](identity-register.md), which lists Leon's accounts, explains roles versus platforms, and sets the signing rule for shared writes. It will also hold `org-chart.md`, which Hana (Leon's HR agent) keeps. Until role pages are written, use the role list in [01 Leon OS - Core.md](../01%20Leon%20OS%20-%20Core.md).

Roles to be written (no individual folders yet):

Meta roles, which serve all of Leon OS:

- Mira, Leon's Chief of Staff agent
- Julie, Leon's information and storage agent
- Hana, Leon's HR agent
- Kenji, Leon's CTO agent

Connective Labs:

- Robert, COO of Connective
- Fiona, who handles finance
- Devon, Nova, Theo, Mei, Lex, and Ashley (scheduling)

Projects:

- Sheryl, project manager for KayaPost and SG Buying Desk
- Thea, project manager for DueDesk
- Paige, project manager for Topo

Personal:

- Kai, Leon's health agent
- Pierre, Leon's investments agent
- Sophia, Leon's advisor

## How to add or change something

Copy [_role-template.md](_role-template.md) into `roles/<name>/README.md`. Fill it in. Do not put a role's official instructions only in Notion or only in one tool. Read [meta/how-to-write-instructions.md](../meta/how-to-write-instructions.md) before you write. When you add or change a role, tell Hana (Leon's HR agent) and add a line to [03 Change Log.md](../03%20Change%20Log.md). Make the change in the GitHub repository first, then update the Google Drive mirror to match.

## Who looks after it

Hana (Leon's HR agent) keeps the list, the role folders, and `org-chart.md` accurate. Julie (Leon's information and storage agent) keeps the template and the file locations consistent.