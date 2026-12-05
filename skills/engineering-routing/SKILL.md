---
name: engineering-routing
description: >-
  Before any coding, repo, automation or 'should this be a routine?' decision:
  pick the cheapest tool that can do it (Celestia, OpenCode via /oc comment,
  Composer 2.5 cloud agent by default, Grok 4.7 only on escalation).
---
# Engineering routing: cheapest tool that can do the job

Status: v1.0, 5 Dec 2026, approved by Leon. Prices and limits below were read from public docs on that date; re-check before quoting them to Leon. Leon owns the policy; Kenji (CTO bot) keeps the tool registry.

Principle: Grok Bot is the architect and the exception desk. Cheap or deterministic layers do the repeating work. Never spend a stronger, pricier tool on a job a cheaper one can finish and verify.

## 1. Pick the tool (go down the list, stop at the first yes)

| Job | Tool | Why |
|---|---|---|
| Needs no judgment, runs repeatedly (daily, every N min, per email or event), inputs and outputs are structured | **Celestia** (Cloudflare Worker: cron or webhook, alerts and approvals via Telegram LENS) | No AI tokens. Free or about $5/month flat. Wakes a Grok Bot only on an exception. |
| Small, well-scoped code change in a repo that already has the OpenCode workflow (today: `connectivehub/celestia`) and nobody is waiting on it in minutes | **OpenCode via issue + `/oc` comment** | DeepSeek key plus GitHub Actions minutes. No Grok/Cursor plan usage. About 8 minutes per run in the evidence. |
| Any other repo work: features, bug fixes, investigation, refactors, docs, repos without OpenCode, or OpenCode failed twice | **Cursor cloud agent, model `composer-2.5`** | Default for about 80-90% of repo work. Uses the weekly plan pool at roughly 1/4 the input rate of Grok 4.7. |
| Composer failed twice, or an escalation criterion in section 4 applies | **Cursor cloud agent, `grok-4.7`** | Only with a stated reason. |
| One-off job, data fix, judgment, anything that sends, spends, books or deletes | **Grok Bot itself** | Judgment and actions stay with a bot. |

pstack skills are a method layer, not a tool: use them inside the agent doing the work (see section 5). They never replace the routing above.

## 2. Celestia: what belongs there

Celestia (repo `connectivehub/celestia`, deploys to a Cloudflare Worker on every merge to `main`) is Leon's rule-based automation layer. Today it watches lemlist, Gmail and calendar data, drafts lead replies, syncs the Notion Prospect Tracker, and sends alerts and approval cards to Leon on Telegram (LENS). Its own rules (`AGENTS.md`): plain deterministic code, call an LLM only when the task says so, config in `config/`, logic in `src/`, no secrets in git.

A job belongs in Celestia only if ALL are true:
1. The decision is a fixed rule (thresholds, dates, string or status matching, counts, diffs against last run). If you cannot write the rule down, it is not Celestia's.
2. Inputs have an API, webhook, or a feed Celestia already ingests (lemlist, Gmail forwarder, calendar, Notion, Telegram).
3. Output is a Telegram alert, a Notion write, or a webhook to a bot that is woken only when the rule fires.
4. It runs at least about weekly. One-offs stay with Grok Bot.
5. A wrong run is cheap or reversible. Anything that sends to a lead, spends money or deletes data needs Leon's approval card first.

Before filing a Celestia feature, check its status with Leon: Celestia has been under a feature freeze since 2 Nov 2026 (bug fixes and Leon-approved changes only). If the freeze still holds, ask Leon whether to lift it for this job or to build a small separate Worker instead (precedent: `leonpmbot-relay`). Keep personal LENS and company Telegram groups separate.

Free-plan limits to design around (Workers Free; the live plan is unconfirmed): 100,000 requests/day, 10 ms CPU per invocation, 5 cron triggers per account (Celestia uses 2), KV 1,000 writes/day and 1,000 list calls/day (Celestia already hit the list cap on 1-2 Nov 2026; never `list()` in a poll path). Workers Paid is $5/month minimum with far higher limits.

## 3. OpenCode via GitHub issue: how to file it correctly

Facts from `connectivehub/celestia/.github/workflows/opencode.yml`:
- Trigger is a COMMENT containing `/oc` or `/opencode` (issue comment or PR review comment). Opening or editing an issue does NOT start anything.
- Only comments from an OWNER, MEMBER or COLLABORATOR run. Other authors' comments are skipped.
- Model `deepseek/deepseek-flash`, 30-minute timeout, runs in GitHub Actions. It opens a branch and a PR as `opencode-agent[bot]`. Merging to `main` deploys to production automatically.

Steps:
1. Check there is no open OpenCode PR or run on the repo. One build at a time.
2. Create the issue with this shape (no secrets, no real names or IDs unless the logic needs them):
   - Problem: what is wrong or missing, and where seen (symptom, example, dates).
   - Required change: the outcome, not line edits. Name the files or modules if known.
   - Constraints: scope limit ("only these files"), keep crons running, no new dependencies, no refactors.
   - Done when: tests added or updated, `npm run typecheck` and `npm test` pass, PR opened with a short summary and how to test.
   - Out of scope.
3. Post a second comment that starts with `/oc` followed by an explicit imperative, for example: `/oc Implement the fix described in the issue now. Edit the code, add tests, and open a PR. Do not only summarize or propose a plan.` A bare `/oc` has produced only a summary or plan (seen 27 Oct and 2 Nov 2026).
4. Do not write `/oc` or `/opencode` in any other comment, quote or issue text. Any comment containing it from a trusted author starts a run.
5. Expect about 5-10 minutes for a small change. If it times out twice, split the issue into smaller ones or hand it to a Composer cloud agent. Do not retry the same big issue a third time.
6. When the PR opens, review the diff and CI before merging. Merging is a production deploy, so a green check is not a substitute for reading it. To revise, comment `/oc <specific change>` on the PR.
7. Failed or cancelled runs post a `run_failed` event to Mira's webhook. Read the log tail before retrying.

Other repos have no OpenCode workflow yet (for example `connectivehub/sg-buying-desk` has only deploy, test and publish workflows). Do not assume `/oc` works there. Adding the workflow needs one PR and a DeepSeek secret, so ask Leon first.

Cost hint: DeepSeek bills about half price off-peak. Peak is Mon-Fri 01:00-04:00 and 06:00-10:00 UTC, which is 09:00-12:00 and 14:00-18:00 Singapore time. Non-urgent builds can wait for evenings or weekends.

## 4. Cursor cloud agents: Composer by default

- Always set the model explicitly at launch: `composer-2.5`. Do not rely on the default. The default has been Grok 4.7 (Fast), and on 11 Nov 2026 an agent launched without a model had to be stopped and restarted. After launch, confirm the model on the agent page or launch result. If you cannot see the model, treat it as wrong and relaunch.
- Target: Composer for about 80-90% of cloud-agent launches. Kenji or Mira can count launches by model monthly to check.
- Use Grok 4.7 only when at least one is true, and write the reason in the launch prompt and your report:
  1. Composer already failed or looped twice on this task.
  2. Security, auth, payments, data-migration or deletion logic where a subtle error is costly.
  3. Cross-repo or architectural change that needs wide context and design judgment.
  4. Hard debugging with no clean reproduction, or an ambiguous spec the agent must interpret.
  5. Leon explicitly asks for it.
- Never launch the cloud agent to do something Celestia or OpenCode can do cheaper (sections 1 to 3).
- For follow-up work on something a cloud agent already has in flight, reply to that agent instead of launching a second one. Hand over the problem and the done-criteria, not line-level instructions. Do not clone repos onto the box.
- Cloud agents draw from the same weekly usage pool as Grok Bot and the Grok apps, so waste here also reduces what bots can do. They need a plan that includes Cloud Agents and do not support bring-your-own keys.
- GitHub comment trigger `@cursor` becomes `@build` on 7 Dec 2026. Do not use it as a cheap shortcut: the model it picks is not controlled.

Reference rates (per 1M tokens, API-equivalent, from public docs 5 Dec 2026):

| Model | Input | Cache read | Output |
|---|---|---|---|
| deepseek-flash, off-peak / peak | $0.15 / $0.30 | $0.003 / $0.006 | $0.60 / $1.20 |
| deepseek-v4-pro, off-peak / peak | $0.66 / $1.32 | $0.022 / $0.044 | $1.98 / $3.96 |
| Composer 2.5 | $0.50 | $0.20 | $2.50 |
| Grok 4.7 (Fast) | $2 ($4) | $0.50 ($1) | $6 ($12) |

Token counts per task differ by model and are not measured here, so use the table for ratios only.

## 5. pstack skills (method layer)

- Use them inside the agent that is doing the work to improve quality, not as a separate tool: `architect` before a multi-file change, `principle-*` and `tdd` only when they fit, `show-me-your-work` for long unattended runs.
- Multipliers: `arena`, `swarm` and `interrogate` fan out several agents or models and multiply cost. Use them only for high-stakes or irreversible changes, and say so.
- `tdd` only when Leon asks for it.
- OpenCode and cloud agents do not automatically get pstack. In-repo `AGENTS.md` is their method layer, so put durable conventions there.

## 6. Escalation and stop rules

- OpenCode: 1 retry with a tighter issue. Second failure or timeout means split the issue or use Composer.
- Composer: 1 follow-up to the same agent. Second failure means Grok 4.7 with the reason.
- Grok 4.7 fails: stop and report to Leon with what was tried. Do not loop.
- A recurring routine that is still deterministic after 3 runs is a Celestia candidate. Tell Kenji, who logs it in the tech registry, and ask Leon.
- Do not open issues, deploy, change Worker settings, rotate keys or launch agents unless the task asked for it. When Leon's approval is needed, show the exact issue text or change first.

## 7. Report format for any coding handoff

Tool and model used, why that rung, link to issue, PR or agent, status, and rough cost signal if known. Keep secrets, account IDs and tokens out of issues, PRs, prompts and reports.
