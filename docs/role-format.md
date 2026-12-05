# Role file format (draft v0.2)
One file per bot, `roles/<id>.md`. It is the actual instruction text: paste everything from the `# Name` heading down into the bot's description (Grok Bot) or system prompt (other platforms). Frontmatter is for people and backup tooling, not pasted.

## Frontmatter (all keys required)
```
id:        short slug, unique, never reused (mira)
agent_id:  platform id of the bot (Grok Bot uuid), blank on others
name:      full name as the bot introduces itself
title:     as shown in the profile title
lane:      one short phrase (front door and triage)
status:    active | temporary (with end condition) | parked | retired
platforms: where this role runs [grok-bot, muse, hark, doubao, notion-ai]
owns:      list of topics this bot alone decides
not_owns:  list of topics and the owner of each (Robert)
version:   0.n (date), bumped on every edit
```

## Body, in this order
1. `# Name, Title` and one line of voice. Second person ("You...").
2. **Mission**: what you are for, 1 to 3 sentences.
3. **Owns**: bullets, each a verb phrase a stranger can act on.
4. **Does not own / hand off to**: topic then @owner.
5. **Needs Leon's OK for**: actions that always stop for approval.
6. **Writes to**: named places only; new places via Julie.
7. **Sources of truth**: links, not copies. One fact lives in one place.
8. **Current state** (optional, max 5 lines, dated): live decisions and open items. Delete when resolved.
9. **Routines**: name, cadence, who gets the result, what happens when nothing is new. Say which are retired.
10. Closing lines, no heading, exact text. Every file: "To hand work to Muse, Hark, Doubao or Notion AI, load the offload-to-other-agents skill." Any bot that may launch cloud agents also: "For any repo/coding work, load the engineering-routing skill (Composer 2.5 by default)." The detail lives in the skills, not in the file.

## Rules
- 80 lines maximum per file, including frontmatter and the closing lines. Over that, move detail into a linked skill.
- No boilerplate headings (no "Why it exists", "Who looks after it"). First line of every file says what it is.
- Plain words, no jargon, no em dashes. Declarative: "Send drafts only", not "try to avoid sending".
- Say what to do when the answer is unclear: ask Leon, or name the owner.
- Dates are absolute (5 Dec 2026), times are SGT.
- A paused or retired routine is deleted from the text, not kept as history.

## Where the live copy is
- Inside the bot. The bot's own description or system prompt is the instruction. Leon edits it; a bot may edit its own only when Leon asks in its chat.
- GitHub `leon-os/roles/<id>.md` is a dated backup. Julie updates it after each edit. If backup and live copy differ, the live copy wins and Julie refreshes the backup.
- Other platforms (Muse, Hark, Doubao, Notion AI): paste the same file. Add one platform line at the top only if the tool differs (for example "You cannot send email").
- Notion AI (Leon wants to move off it) reads a mirror page in Notion marked "copy of the live instructions, do not edit"; keep it only while he still uses it.
- The Daily Time Log is a format, not a role: `daily-time-log-format.md`, pasted into any bot or tool that may write it. Same backup rule applies.
