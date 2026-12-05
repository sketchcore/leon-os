# Changes (draft v0.2, 5 Dec 2026). Nothing here has been applied.

## How changes get applied
- **Profile edit**: Leon edits the profile in the app, or says "apply the role file" in that bot's own chat and the bot edits its own description. UNVERIFIED: whether a bot may edit its own description on request (Mira asked bots to edit their title on 17 Oct). Test once with Mira.
- **Delete a routine**: only Leon, speaking in that bot's chat or from its routine list (Ashley refused Mira's relayed delete on 29 Nov). A bot can pause its own.
- **Connectors and live data** (Aspire, Cloudflare, Supabase): Leon must speak in that bot's chat (Fiona, 17 Nov).
- **Parking** = title prefix "[Parked]", one line "Parked: act only when Leon opens this chat", pause all routines. Nothing deleted.
- "L" below = Leon speaks in that bot's chat. Anything not marked L can be done by the bot or Julie.

## Before any paste
1. Create the two skills the role files point to: `offload-to-other-agents` (start from skill-offload-to-other-agents.draft.md: Muse, Hark, Doubao, Notion AI, when to hand off, note format) and `engineering-routing` (Composer 2.5 by default). Until they exist the pointer lines lead nowhere.
2. Put daily-time-log-format.md where each possible writer can read it: Sophia (paste or skill), Notion (replace the body of Skill: Daily Time Tracking, Julie, L), Muse and Doubao (paste at the start of a DTL chat).

## Per bot (files in this folder)
| Bot | Profile edit | Routines | L? |
|---|---|---|---|
| Mira | Replace with mira.md. Remove persona list and "Router" wording that implies relaying. | Replace "Morning bot check-in" with the weekday digest. Delete paused "Celestia escalations (Mira)". Confirm the hourly usage check is deleted. | Delete: L |
| Robert | Replace with robert.md. Drop "Sam Ng EOD scanner", food/sleep DTT rule, "Report to Mira". Adds lemlist follow-ups and RFQ outreach, and Hana's people work. | Retire "lemlist SG RFQ campaigns daily check". Delete paused "Warm CRM nudge". New Monday check (stale rows and lemlist replies), silent when empty. | L |
| Sheryl | Replace with sheryl.md. | Keep Telegram inbox trigger. Pause weekly AI mention check until 8 Jan. Delete paused daily analytics check. | Delete: L. Stopping the 7am KayaPost run and deleting re-created toner rows: L |
| Ashley | Replace with ashley.md. Calendar and meetings only: drop outreach, KayaPost, Celestia lead handling, lemlist follow-ups. | Delete paused "Daily outreach pass" and leftover KayaPost routines. Keep "Same-day hold clear", move it before Leon wakes. | Delete: L |
| Fiona | Replace with fiona.md. Fix wrong memory "Nov 2: leave Aspire disconnected". Add Theo's costing. | Keep spend check (1st, 15th). Delete her 25 Jan Claude reminder after Kenji logs the renewal. | Aspire reconnect: L |
| Devon | Replace with devon.md. Title becomes "Head of Positioning, Sales and Content". Remove DBR proof points from the pitch, "Report to Mira", Theo as costing contact. | None. | No |
| Lex | Replace with lex.md. Remove emotional-support drift. | None. | No |
| Kenji | Replace with kenji.md. Drops the OpenCode/DeepSeek default in favour of the engineering-routing skill: confirm with Leon. | None. | No |
| Julie | Replace with julie.md. Align leon-os Core wording to the new rule. | Weekly backup refresh (new, silent when unchanged). | L |
| Paige | Replace with paige.md (temporary, ends with engagement). | None. | No |
| Sophia | Replace with sophia.md. Adds the Daily Time Log on Grok Bot. | None. | No |
| Kai | Replace with kai.md. Stays a role. Stops writing the DTL by default. | None. | No |
| Pierre | Replace with pierre.md. | Keep the weekly exit-playbook check. | No |
| Mei | Replace with mei.md. Remove "renewals". Overflow only, 3-repeat rule. | Delete leftover routines. | Delete: L |
| Nova, Theo, Hana, Thea | Park. Copy their useful text first (Nova to Devon, Theo to Fiona, Hana to Robert). Thea: fix "Rhea". | Pause all, delete none. | No |
| Daily Time Log Committee, Connective Committee | Park; Leon stops using the rooms. | None. | Leon in the app |

## Fleet-wide
- Replace "Report to Mira" and "hand off to Mira" with "ask Leon in your own chat".
- Remove "All Personas" standing orders that point to the CEO's Office page. Keep: introduce yourself by name, cite sources, link people via Entity Resolution, draft outbound via Persuasion.
- leon-os repo: private, add `connectivehub` as collaborator (the audit found it public). Leon or Julie.
- Notion AI: no new work for it. If Leon moves off it, the DTL format and the Notion skills carry on elsewhere.

## Decisions taken on 5 Dec (Leon)
- The DTL is a format, not a role; it stays in Notion; the writer rotates with usage; Sophia writes it on Grok Bot. Kai stays a role.
- Ashley is calendar and meetings only. Robert owns lemlist follow-ups and RFQ outreach until that SOP is stable. Suggested trigger for a dedicated follow-up bot: the same steps ran cleanly for four weeks and Robert is the bottleneck.

## Open questions for Leon
1. Post-call work: I left the post-call recap and partner send with Ashley (it is meeting work) and sales follow-ups with Robert. Right?
2. "Tobal/Topal" in your note: I read it as Doubao. Which tool is it?
3. How can bots reach Hark and Doubao? Paste-note only until you confirm.
4. Kenji's coding default: drop OpenCode/DeepSeek for Composer 2.5, or keep OpenCode first?
5. KayaPost: stop the 7am run, delete the re-created toner rows, decide the S$99 feed (8 Jan test).
6. DTL "Written by" line at the end of each entry is new. Keep it?
