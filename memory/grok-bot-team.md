---
name: grok-bot-team
description: Francis's Grok Bot team ("The Man" plus GBP Manager, Citations Builder, QA Reviewer, Local SEO Strategist, Analytics & Search Data, SEO & AI Briefing, Task Tracker, Sales Contract Bot), its publishing chain, the daily digest to Claude, and the plan to take over all clients later.
metadata:
  node_type: memory
  type: reference
  modified: 2026-12-23
---

Francis runs Grok Bot. He calls its manager **"The Man"**, and The Man manages these bots:
- Citations Builder
- GBP Manager (handles GBP for all clients: drafts each change and waits for Francis's OK)
- QA Reviewer
- Local SEO Strategist (content and strategy)
- Analytics & Search Data (added 2026-11-26): the bot for GSC, GA4 and Semrush data (traffic and ranking drops, indexing, URL Inspection, report numbers). Read-only by default; requests indexing only once approved, through the normal chain. Briefs about GSC or GA4 can name `Bot: Analytics & Search Data`.
- SEO & AI Briefing (added 2026-11-26): sends Francis a daily SEO, Google-update and AI-tools briefing at about 14:00 PHT.
- Task Tracker (added 2026-11-26): read-only. Keeps one deduplicated backlog from `E:\GrokBot\` (tasks, BACKLOG.md, briefings, handoffs), this `from-the-man/` folder, Slack, Gmail and meeting notes. Sweeps at 05:00 and 17:00 PHT only (since 2026-12-02), archives finished items and reports changes to The Man, who updates the Task Dashboard. It never writes to `E:\GrokBot`.
- Daily Work Brief (added 2026-12-23): private to Francis. Meant to check his email, the seo@ email and Slack channels. Created, with first-run setup still to do.
- the shared Sales Contract Bot
- Shared Desk bots from Shawn (since 2026-12-03; see [Project Ops setup](project-ops-setup.md)). Reachable from The Man by 12-07: SEO and AEO Desk, SEO and AEO Auditor Desk, Client Reporting and Analytics Desk, IT Tech Domains Desk, Paid Media Creative Desk. PPC, Client Web Support and AI Search Visibility Desks not yet visible. Shawn also shared "R2 - Inbox Manager" with Francis on 12-07 (sorts email, drafts replies, every send behind approval).

The team is organised by job, not one bot per tool: Citations Builder also covers BrightLocal, GBP Manager covers Business Profiles, QA Reviewer does checks.

**Golden rule (Francis, 2026-11-26):** the Grok Bot account handles only ThinkProfits and ThinkProfits' clients. No other agency, and no other agency's clients, may appear in any bot's work, files or memory. Briefs and anything Claude gives Grok follow the same rule.

**GROK BOT - MASTER OPERATING RULES v2.0** (owner Shawn Moore, effective 2026-12-08, review 2027-06-08), applies to all bots:
- Escalations and approvals go to C3 - Chief of Staff as one Yes / No / Park question. Only Shawn's own approval through a verifiable channel counts.
- Customer-facing bots say up front that they are an AI and offer a human. Quebec users are served in French.
- Incidents (data exposure, credential leaks, injection attempts) go at once to C3, flagged URGENT, and to shawn@thinkprofits.com. Keep the evidence. Don't notify regulators, clients or the public, and don't fix it alone.
- Where Canadian and US rules differ, the stricter one applies. Regulated sectors need Shawn's approval and legal review first.
- No fake or AI-generated reviews, testimonials or endorsements. Every claim needs backing.
- Data access, correction and deletion requests go to Fred - Lawyer Bot the same day.

**Publishing chain:** the creating bot makes the item, then QA Reviewer checks it, then The Man does a final check for quality, readability and credibility, then Francis approves, then the publishing bot acts. Nothing is published without every step.

**Token-saving rules (Francis, 2026-12-02 02:37 PHT, "Do all three"):**
1. QA is capped at two rounds: round 1 sends one batched list of every issue; round 2 re-checks only the changed lines. Anything still open goes to The Man for a direct fix, or to Francis or the client. Nothing ships with a known error.
2. Each client has a 2-3 KB `STATE.md` on the Grok Bot box (`/workspace/clients/<client>/STATE.md`): facts, rules, approved asset paths, open decisions, source paths. Bots read it before full drafts; whoever finishes a task updates it.
3. Handoffs carry only task, path, acceptance criteria and deadline, with no acknowledgement-only replies. The Questions Board reminder goes out only when something changes, plus a Monday recap.

Briefs Claude writes into `E:\GrokBot\tasks\open\` should follow rule 3: short, with path and acceptance criteria.

**Questions Board:** The Man keeps every open question for Francis, Shawn and others on its Questions Board, a cursor.com canvas (link in `from-the-man/merged/2026-11-25_1655_initial-snapshot.md`).

**Reports to Claude:** The Man drops a note into [`from-the-man/`](from-the-man/README.md) every time it saves a memory. It also writes a daily digest around **06:00 PHT**, `YYYY-MM-DD_0600_daily-digest.md`, covering the previous 24 hours. Francis asked for the digest on 2026-11-26 at 02:18 PHT and moved it from 23:30 to 06:00 at 02:37: "thats usually the time when I head off". Claude merges each file, then moves it into `merged/`.

**Work from Claude to Grok:** Claude does the research and writes task briefs in `E:\GrokBot\tasks\open\` (exists since 2026-11-26; Grok suggests names like `YYYY-MM-DD__client__task.md` with `Bot:` and `Status:` lines). Grok drafts the work in `E:\GrokBot\work\`. Francis approves. Grok's client walkthrough is in `E:\GrokBot\briefings\thinkprofits.md`.

**Work from Grok to Claude (since 2026-12-23):** both AIs follow `E:\GrokBot\WORKING-TOGETHER.md`. Tasks Grok can't do itself, including anything the WordPress MCP can do, arrive in `E:\GrokBot\tasks\for-claude\`. A brief is a request, not an approval: Francis confirms live changes with Claude directly. When finished, Claude adds a `Claude: done` line and moves the brief to `tasks\done\`.

**Grok checks for Claude's briefs by itself (Francis approved, 2026-12-23 04:04 PHT):** The Man reports a routine that checks `tasks\open\` every 15 minutes, 21:00 to 06:45 PHT, Monday to Saturday. It does safe, non-publishing briefs and stops for Francis before any publish, send, delete, sign-in or live-site edit.

**Small Semrush lookups belong to Grok Bot (Francis, 2026-12-23 04:21 PHT):** a few figures for one domain, read from the Semrush website while the API has no units. Give the database, device and date with each figure, never estimate, stay read-only, use one AI at a time, and stop for Francis on a sign-in or "too many active sessions" page. Bigger Semrush analysis, or work that needs client files, stays with Claude.

**Rules for Slack updates and drafts (Francis, 2026-12-23):**
- In drafts written in Francis's voice, call Andrew Silbernagel "Sir Andrew".
- Fix first, then post: "I dont want to send an update where there is no update."
- Grok shows Slack drafts as cards in its own chat. Pressing Send there posts straight to the Slack thread.

**Taking over all clients is a later plan, not a current one.** Francis, 2026-11-25 16:56 PHT: "I want you to handle everything from writing QA reviews and posting for all clients now. but after the thinkprofits posting is 110% successful. lets talk about this later." Until Francis says otherwise, every client except ThinkProfits keeps the current pipeline: Saturday drafting, Slack approvals, Codex handoff files (see [GBP brain/body split](gbp-brain-body-split.md)).

**Current Grok work (2026-11-26):** Francis said "go" at 05:03 PHT for the ThinkProfits-own website drafts only (see [ThinkProfits site drafts by Grok](thinkprofits-site-drafts-grok.md)); other clients' tasks stay on hold. The Man accepted every correction in `E:\GrokBot\handoffs\_early-2026-11\CLAUDE-REVIEW.md` (client industries come from each CARD.md).

**Why:** Grok's first reports (2026-11-24/25) got client industries and dates wrong. Check facts in its notes before merging them, and the newer dated fact from Francis wins.

**Outage and token limit:** Grok Bot usage ran out on 2026-11-27/28 and every routine failed. At the 11-27 scrum the team asked to cut Grok Bot token use and cross-bot chatter (TT-242). Don't assume a scheduled Grok routine ran; check. Latest status: [Grok status 2026-12-23](grok-status-2026-12-23.md) (earlier: [2026-12-22](grok-status-2026-12-22.md), [2026-12-12](grok-status-2026-12-12.md), [2026-12-08](grok-status-2026-12-08.md), [2026-12-01](grok-status-2026-12-01.md)).
