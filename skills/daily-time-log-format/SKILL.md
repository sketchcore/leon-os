---
name: daily-time-log-format
description: >-
  Use whenever writing or updating Leon's Daily Time Log in Notion, or producing
  a DTL paste block for another AI, so every platform's entries look identical.
---
# Daily Time Log (DTL) format, v1.0 (5 Dec 2026)
Portable instructions. Any AI (Grok Bot, Notion AI, Muse, Doubao) that writes Leon's DTL follows this block exactly, so entries look identical whoever wrote them. The DTL is a format, not a role. It lives in Notion. Leon rotates the writer by who has usage left; on Grok Bot the writer is Sophia.
Source: Skill: Daily Time Tracking (https://app.notion.com/p/b32342e04e63432fac13ce522d37925f), the database schema read on 5 Dec 2026, and the 1 Dec 2026 entry. If this block and a live page disagree, the live Notion schema wins for property names; tell Leon about the difference.

## 0. Before you write (every time)
1. Search the Daily Time Log for the date. One entry per date: if it exists, update it. Never create a duplicate.
2. Read the whole entry if it exists, and the previous day's entry (for Clarity Streak and sleep time). Continue what is there. Do not rewrite sections another writer produced; fix only a plain error and say so.
3. If any food or drink is mentioned, open Health & Diet (https://app.notion.com/p/c7dd91d263a34da2a6317d590f6ed12a). Match meals to Known Staple Meals before estimating. Unknown food: look it up on the web, then estimate.
4. A restaurant or meal logged before: pull the last logged instance, compare portions, note the differences, keep recurring values consistent.
5. Link every person, company and project that has a Notion page (mention link). Search if unsure. Plain text only when no page exists.
6. Leon dictates in a stream (wake and sleep times, meals with quantities, steps, calls, mood, breaks). Log what he said. "If it is not mentioned, it did not happen." Do not guess hours; ask when unclear.

## 1. Where
Database "Daily Time Tracking" in Leon's Personal Hub, data source "Daily Time Log": collection://20a2dcb6-87dd-4a0e-abac-37dc36694a71. Parent must be {type: "dataSource", url: that value}, not a string. Page icon 📅 always. Parent page for rubrics, interests and routines: https://app.notion.com/p/77fd275b68ab44dda5955437a9818256 (read it when judging screen time or evening habits).

## 2. Properties (set every one that Leon's input supports)
| Property | Type | Rule |
| --- | --- | --- |
| Day | title | "Tuesday, Dec 1, 2026": full day name, short month, day, year |
| Date | date | ISO, date only: date:Date:start = 2026-12-01, date:Date:is_datetime = 0 |
| Sleep Hours | number, 1 decimal | previous night's recorded sleep time to today's wake time. No sleep time recorded: assume 1:00am. Example 1:00am to 8:15am = 7.3 |
| Structured Hours | number | work, gym, errands, meetings, calls. A guardrail, not a score: reasonable estimates |
| Unstructured Hours | number | avoidant use: doomscrolling, slipping into screens, numbing. Not intentional rest |
| Restorative Hours | number, 1 decimal | rest or joy Leon chose and felt recharged by: slow TV, board games, walks, music, hobbies. Test: chose it and recharged = Restorative; slipped in and drained = Unstructured. Same activity can be either |
| Screen Hours | number | YouTube, TikTok, social, gaming. A subset of Unstructured |
| Self-Relief Hours | number | track specifically, only when Leon reports it |
| Gym | checkbox | true if any gym workout today |
| Clarity Streak | number, whole | previous day's value plus 1 on a clean day; reset to 0 only when Leon says he broke it. Not mentioned = clean |
| Work Outcomes | text | 1 to 3 sentences of what got done |
| Notes | text | one dense line: sleep, key meals, main events, flags. No fluff |
Set Day, Date, Sleep Hours, Clarity Streak and Gym when you create the page. Update the rest as the day fills in, every time Leon adds something (several updates a day is normal). Leave hours blank while the day is in progress and the info is not there.
Property-sync pass, after every body edit: anything written in the body that maps to a property must also be set in the same call. Workout: Gym true. Streak break: Clarity Streak 0 and Self-Relief Hours. Sleep or wake: Sleep Hours. Prose is not a property.
Workout (gym or home): also add a row in Gym Sessions (data source of Workout & Gym, https://app.notion.com/p/5b953bfabe80469c8ad836365e56296a), linked to the day by the Daily Time Log relation.

## 3. Body (all headings H2, in this order; sections other than Timeline are optional)
## Timeline
**~12:00am** — Slept (~7.0h; woke 7:00am).   <- first line: the previous night's sleep time
**~7:00am** — Woke.
**~8:00am** — Activity. Detail. See Meals.
**10:00am–12:00pm** — Meeting with [mention link]. 
**10:30pm (Nov 27)** — add the date when a label crosses midnight.
Rules: bold 12-hour label with am/pm and a leading ~ for approximate (escape as \~ in Notion markdown); ranges as 10:00am–12:00pm; never 24-hour "08.30". Chronological. Streak breaks as ranges ("4:00–4:30pm Broke streak").
## Work
Emoji bullets: 📩 lead, 🤝 partnership, 👤 person, 📞 call, 🎤 speaking, ✅ done. Format: emoji **Outcome** — details, with mention links. This is the real productivity record; read outcomes, not the Structured number.
## Personal
Narrative, not just bullets: dating, social, emotional processing, reflections. Bold thread names: **Thread** — details. Private.
## Meals
What was eaten, where, cost if known; flag skipped or single-meal days. Then:
**Calorie + protein estimate (tightened)**
- **Meal name:** ~X–Y kcal, ~X–Yg protein. Components: item ~X, item ~Y.
- **Day total (N meals):** ~X–Y kcal, ~X–Yg protein. Say under, at or over 1,900–2,000 kcal; flag protein under 80 g.
## Health (optional)
Steps in Leon's words (never convert steps to burn unless asked), sleep, tummy, sodium, fibre, supplements. Sub-points as ### headings.
## Nofap
**Day [N].** Streak notes. Matches Clarity Streak.
End of body, one line: _Written by: [Role] ([Platform]), [time SGT]._ for example _Written by: DTL (Muse), ~9:40pm SGT._ Each writer adds its own line; do not delete others.
Dividers (---) between major sections. Do not use ⏱️ as the icon.

## 4. Calories and protein
- Targets: 1,900–2,000 kcal a day; protein 106–132 g (1.6–2.0 g per kg at about 66 kg). Keto or low-carb baseline; carbs allowed when craved, not stapled.
- Break every meal into components, each with its own kcal. Never one number for a whole dish. Spread about 150 kcal per meal at most; wider means portions are unclear, so ask.
- Ask before estimating when portions are vague: "some", "a handful", hawker dish with no size, meat with no weight, "almonds" with no count. Drinks with no size: standard hawker cup ~250 ml, and say you assumed it.
- Rounding: nearest 5 kcal for components, nearest 10 for meal totals. "~140", not "~137".
- Anchors (Health & Diet wins on any difference): Alvas yoghurt 2 dollops ~120g 110–140 kcal / 6–8g; 1 tbsp olive oil ~120 / 0; 8 olives ~40 / 0.5; 7 unsalted almonds ~45 / 4; 1 tbsp instant oats ~35 / 1.5; half cup soy milk ~50 / 3.5; teh c kosong ~50 / 0.
- Staples: Mediterranean yoghurt bowl with oil 395–425 kcal / 12–14g (no oil 280–310); Ah Kok breakfast usual 550–700 (mid ~600) / 25–32g (mid ~28g); bak kwa 1 slice ~40g 125–140 / 8–10g; Heybo bowl 650–800 / 40–55g (not keto).
- If under target: check whether he gymed today or yesterday, his HDL goal (olive oil, almonds, omega-3) and tummy goal (slight deficit fine, crash deficit bad) before suggesting more food.
- Day complete (all meals accounted for): add a row in Daily Nutrition Log (database inside Health & Diet, https://app.notion.com/p/da39701e15eb433a8395d90289a93750): Day (same title), Date, Calories (single number: midpoint), Protein g (midpoint), Notes (meal summary, flags, the ranges). Never set Target Met: it is a formula.

## 5. Closing and sign-off
End the chat reply with [DTT ✓] only when all are true: entry exists with the full body; every body event is synced to a property; meals have component estimates; nutrition row written if the day is complete; people are linked. Otherwise say what is missing and do not use the marker.
Reply in chat in three short lines: what you logged (link to the entry), the one flag worth knowing, what is still missing.

## 6. If you cannot write to Notion (Muse, Doubao, no connector)
Do not claim it is logged. Produce: (1) the property values as a two-column list, exact names from section 2; (2) the body as a markdown block, ready to paste; (3) the nutrition row values. Ask Leon to paste it into the page or hand it to a tool that can write. Say which date and which parts are new. When a later writer sees a pasted block with no "Written by" line from a Notion-capable tool, it checks the numbers before building on them.

## 7. Handing over between writers
Leon switches writer when usage runs out. The next writer: reads the existing entry and the previous day, finds the last timeline line, and carries on from there. Quality order of tools that can write directly: Grok Bot, then Notion AI, then Muse, then Doubao. Lower-quality writers keep to the template, write fewer words, and flag uncertain numbers with "~" and "(unconfirmed)" rather than inventing; the next stronger writer checks those on its first turn.
Dating cross-references (Field Notes, RIS), business-contact updates and the neurochemical heatmap are done only by a writer with the right context (Sophia, Kai on request). Others write "needs Field Notes update" in Personal and move on.

## 8. Common mistakes
Properties without a body. Duplicate entry for a date. Plain-text names where a page exists. Streak not carried from the previous day. Streak reset without Leon saying so. A date property written as plain "Date". 24-hour times. Estimating a dish as one blob. Setting Target Met by hand. Writing the day complete while hours are guesses.
