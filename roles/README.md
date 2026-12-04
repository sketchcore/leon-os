# Roles

This folder holds the instruction file for each of Leon's roles, so any AI can find what a role does, who it reports to, and where it may write.

## Why it exists

If a role's instructions only live inside one tool, they get lost when the tool changes. This folder is the shared home for those instructions.

## What goes here

One file per role, written from [_role-template.md](_role-template.md). Until those files are written, use the role list in [01 Leon OS - Core.md](../01%20Leon%20OS%20-%20Core.md). [identity-register.md](identity-register.md) lists Leon's accounts, explains roles versus platforms, and sets the signing rule for shared writes. Nothing else belongs here.

Roles to be written (no individual files yet):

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

Copy [_role-template.md](_role-template.md), fill it in, and save the new file in this folder. Do not put a role's official instructions only in Notion or only in one tool. Read [meta/how-to-write-instructions.md](../meta/how-to-write-instructions.md) before you write. When you add or change a role, tell Hana (Leon's HR agent) and add a line to [03 Change Log.md](../03%20Change%20Log.md). Make the change in the GitHub repository first, then update the Google Drive mirror to match.

## Who looks after it

Hana (Leon's HR agent) keeps the list and the role files accurate. Julie (Leon's information and storage agent) keeps the template and the file locations consistent.