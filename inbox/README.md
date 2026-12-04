# Inbox

The inbox is a drop folder inside Leon OS where anyone (Leon or any AI) can leave a short note about something learned that should become a lasting rule or fact in the repository.

## Why it exists

Many tools cannot edit GitHub directly, including Muse and Doubao side chats. Grok Bot agents also keep day-to-day memory that should not be the only copy of an important rule. The inbox captures those learns in one place until they are reviewed and merged into the right file.

## What goes here

One Markdown note per item, not long essays. Each note describes what was learned, where it came from, when, and which Leon OS file it probably belongs in.

**File name format:** `YYYY-MM-DD-<tool>-<short-topic>.md`  
Example: `2026-12-04-muse-kayapost-folder.md`

Leon can paste a note from a side chat. An agent with repo access can add the file directly. Do not put secrets, passwords, or API keys in inbox notes.

### Note template

Copy this into a new file and fill it in:

```markdown
# Inbox note: [short title]

## What was learned

(One or two short paragraphs: the fact or rule that should last.)

## Where

- Tool:
- Agent or role name (if any):

## When

(Date and timezone, e.g. 4 Dec 2026 SGT)

## Probably belongs in

(For example: Core, platforms/grok-bot.md, roles/sheryl.md, inventory/README.md)
```

## How to add or change something

Create a new file in this folder; do not edit someone else's unprocessed note except to fix an obvious typo. Once a week, Julie (Leon's information and storage agent) reviews the inbox and Grok Bot agents' memories, then proposes changes to Leon OS as a pull request. Leon approves before anything merges. Processed notes are deleted in that same pull request. Do not delete inbox files ad hoc outside that review.

## Who looks after it

Julie (Leon's information and storage agent) runs the weekly review and opens the pull request. Leon approves merges. Anyone who learns something lasting should add a note or ask Leon to paste one.