---
name: offload-to-other-agents
description: >-
  Use when work should go to Muse, Hark, Doubao or Notion AI instead of Grok
  Bot: usage limits, bulk or repetitive work, long context, China, or a tool
  only another agent has. Never for sends, payments or secrets.
---
# Offload to other agents

Grok Bot cannot reliably open Muse, Hark, or Doubao on its own. There is no installed connector for any of them. Until a verified inbound route exists, the working path is: write a handoff in Notion, give the owner a paste-ready brief, and collect the result in Notion or back in this chat.

Do not call a model API (Meta Model API, Volcengine Ark, DeepSeek, Claude) and treat that as talking to the owner's Muse, Hark, or Doubao. Those APIs run a model. They do not reach the owner's agent memory, computer, or connectors.

## When to offload

Offload, or recommend offloading, when one of these is true:

- Grok Bot is at or near a usage limit, or the owner asks to save Grok Bot usage.
- The work is bulk or repetitive (many similar rows, outreach logs, scheduled small tasks) and another agent already has the thread or tools.
- The job is long-context reading or search across existing Notion pages. Prefer Notion AI.
- The owner is in mainland China, or the task needs strong Chinese. Prefer Doubao.
- The needed tool only exists on another agent's computer (for example Firecrawl on Muse's computer).

Do the work in Grok Bot when it needs this bot's connectors or actions (calendar, Gmail, Notion edits this bot can already make, approved sends). Offload the part you cannot do; do not dump the whole job.

## Which agent for which job

Use the owner's stated split. Confirm if it may be stale.

| Agent | Use for | Do not use for |
| --- | --- | --- |
| **Grok Bot** | Serious work and actions that need this bot's connectors | Burning usage on long personal processing or bulk chores another agent already runs |
| **Muse** (Meta Muse, [muse.ai](https://muse.ai)) | Daily scheduling, small ad hoc tasks, low-usage fallback, work that already lives on Muse (outreach threads, Muse's computer) | Mainland China (Muse is not available there). Anything that must be sent or paid without the owner's approval |
| **Hark** (Hark Pro, [hark.com](https://hark.com)) | Daily scheduling and ad hoc tasks when the owner prefers Hark and usage remains | Same sensitive actions. Do not assume usage is available; check first |
| **Doubao** (ByteDance 豆包) | When the owner is in China, or the task is mainly in Chinese | Treating the Volcengine Ark model API as the owner's Doubao agent |
| **Notion AI** | Long context, search, and writing into Notion when that saves Grok Bot usage | External actions Notion AI cannot take |
| **Claude Team** | The team's work (not a default personal offload) | Personal usage-limit overflow unless the owner says so |
| **OpenBot** | Only if the owner confirms it is still a live backup | Do not treat as adopted until confirmed |

**UNVERIFIED — Hark usage:** As of 17 Nov 2026 the owner preferred Hark for daily scheduling but said its usage limits were up until 7 Dec 2026. Status after that date is unknown. Ask before offloading to Hark.

**UNVERIFIED — OpenBot:** The owner still described OpenBot as a usage-runout backup on 4 Dec 2026 (DeepSeek and Claude API). A 17 Nov 2026 lab note marked the trial ended and not adopted. Do not offload there until the owner or Kenji confirms.

## How to hand off (default path that works today)

This is the path that already works in practice: the owner pastes a brief into the other agent, and results come back in Notion or in chat.

### 1. Write the handoff

Prefer a Notion page named **Agent Handoffs**. **UNVERIFIED — that page does not exist yet.** Until Julie creates it with the owner's approval, put the brief in this chat. If a durable record is needed, ask Julie to create the page, or (with the owner's OK) add a clearly titled entry on a page already used for this kind of work. Do not create new Notion structure yourself.

Each handoff should include:

- From (which Grok Bot)
- To (Muse, Hark, Doubao, or Notion AI)
- Why (usage limit, bulk, long context, China, or a tool only that agent has)
- The task, in enough detail to run without this chat
- Constraints, and what needs the owner's OK
- Links to Notion or Drive sources (never secrets, keys, or vault contents)
- Where to write the result, and by when
- How the other agent should sign the result (for example `Done (Muse)`)

### 2. Give the owner a paste bundle

Also put a self-contained block in chat that the owner can paste into Muse, Hark, or Doubao. Include the task, constraints, links, and where to write back. Say clearly: paste this into [agent], then tell me when the result is in [place].

### 3. Collect the result

Preferred: the other agent writes to the agreed Notion page and signs the entry. The Daily Time Log already works this way across Grok Bot, Muse, and Doubao.

Alternative: the owner pastes the result back into this chat.

Do not expect a private GitHub inbox to work. Muse and Doubao often cannot open GitHub.

If you will need the result to continue, say what you are waiting on and stop. Do not invent a completion.

## Exact routes per agent

### Muse

**What it is:** Meta's personal AI agent at muse.ai. It has its own cloud computer (Secure VM), connectors, and (optionally) an `@muse.ai` email address.

**Route that works today:** Notion handoff + paste bundle, as above. This is how Muse has already been given work (the owner pastes a prepared note).

**Optional email-in — official, but setup is UNVERIFIED:**

Muse can have its own `@muse.ai` address. The owner can verify an email they own; mail from that address can carry instructions or forwarded tasks. Muse may ask the owner to approve actions, and it may refuse sensitive requests over email (financial information, health information, credentials).

Until the owner confirms the Muse address and which sending address is verified, do not email Muse. If they confirm it, draft the email and ask them to send it, or send only after they approve that specific message. Sending limits apply; the address is not for bulk campaigns.

**Do not use as a standard path:**

- No official public API or webhook starts a task in the owner's Muse.
- Meta Model API and Muse Code are not the owner's Muse.
- No Grok Bot connector is installed. A saved muse.ai login in another bot is not a connector.
- Do not drive a signed-in Muse session in the box browser, and do not log in.
- WhatsApp access to Muse in this region is UNVERIFIED. Do not message Muse on WhatsApp unless the owner confirms the contact and approves the send.
- Third-party relays exist unofficially. None are set up here. Do not deploy one without the owner and Kenji.

**Costs (public list, plan UNVERIFIED):** free with a usage cap; paid Power about $20/month and Maximum about $100/month, with higher weekly token allowances. Availability and exact caps can vary by region.

**China:** Muse is not available in mainland China. Use Doubao.

**Tooling note:** Self-hosted Firecrawl is recorded as exploring, running only on Muse's computer. To use it, hand the crawl to Muse; do not look for a Grok Bot endpoint.

### Hark

**What it is:** Hark Pro, the personal assistant at hark.com, with a cloud computer (Handoff), projects, and scheduled tasks.

**Route that works today:** Notion handoff + paste bundle. Ask first if Hark usage is available.

**Do not use as a standard path:**

- No official public API or inbound MCP was found for *sending work into* Hark. Hark can connect outward to Google Workspace, Microsoft 365, and MCP tools; that is the opposite direction.
- Do not confuse Hark Pro (hark.com) with unrelated products that also use the name Hark.
- Unofficial write-ups of email-in or task APIs are unverified. Official docs describe connecting the owner's own email so Hark can help them, not so other agents can file tasks.
- The box browser was once used to read a signed-in Hark project. Current sign-in is UNVERIFIED. Do not treat browser automation as a reliable path, and do not log in.

**Costs (public list, plan UNVERIFIED):** free with a usage cap; Hark Pro² about $20/month (2× usage); Hark Pro³ about $100/month (10×). Optional auto top-up exists.

**China:** Access is UNVERIFIED and likely poor. Prefer Doubao when the owner is in China.

### Doubao

**What it is:** ByteDance's consumer assistant 豆包 (Doubao app / doubao.com), used especially when the owner is in China.

**Route that works today:** Notion handoff + paste bundle. Doubao has already written back to shared Notion (for example the Daily Time Log). If Notion is blocked or unusable in China, give only the paste bundle and ask the owner where to put the result.

**Do not use as a standard path:**

- Volcengine Ark (`ark.cn-beijing.volces.com`) is a model API, not the owner's Doubao agent. Do not call it as a stand-in. Do not fetch or paste API keys.
- Doubao's open platform MCP is for Doubao to call out to plugins, not for Grok Bot to push tasks in.
- No Grok Bot connector is installed. Consumer email-in is not confirmed.

**Costs:** Consumer free and paid tiers exist. The owner's plan is UNVERIFIED. Ask Kenji or Fiona rather than guessing.

**China:** This is the default agent when the owner is in mainland China. Muse is unavailable. Grok Bot, Hark, and Notion may be degraded or blocked; if a tool fails, do not invent a workaround that needs a new login or key.

### Notion AI

Use for long-context reading, search, and drafting in Notion. This bot already has Notion tools, so first do any Notion work you can do directly. If the pass is too long for this session, give the owner a paste-ready prompt for Notion AI and a link to the page, and say where the result should land.

## What never to offload

Never hand another agent work that includes, or would cause, any of the following:

- Sending or posting (email, Slack, WhatsApp, social posts, outreach). Drafts are fine. The owner approves and sends, or approves a specific send in this chat.
- Payments, purchases, checkouts, or bookings that spend money.
- Secrets, API keys, passwords, tokens, vault contents, or “paste this key into the other agent.”
- Anything the owner must approve (legal, pricing, hiring, irreversible changes).
- A live lead or thread another bot already owns, if that could cause a double-send or conflicting outreach.

If the other agent will need a login or a key, say so to the owner. Do not carry the secret in the handoff.

## If a better route appears later

If the owner later confirms email-in, a connector, or another inbound path, use that confirmed route and still keep a Notion record of the handoff. Do not be first to set up a new bridge, key, or login.
