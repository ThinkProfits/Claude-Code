---
name: grok-status-2026-12-08
description: Work status from The Man's digests covering 2026-12-01 to 2026-12-08 - token-saving rules, Shawn's Project Ops setup, Vision/Clear Set/MySaskFarm drafts held, GBP post-queue routine bug, open approvals; Claude-checked items marked.
metadata:
  node_type: memory
  type: project
  modified: 2026-12-09
---

Snapshot as of 2026-12-08 06:00 PHT, merged on 2026-12-09 from `from-the-man/merged/` (digests 12-02, 12-03, 12-04, 12-05, 12-07, 12-08 and memory notes 12-02 token-saving rules, 12-03 project ops setup). Replaces [Grok status 2026-12-01](grok-status-2026-12-01.md) for current open items. Anything not under "Checked by Claude" is Grok's report, unverified.

**Checked by Claude (2026-12-09):**
- Clear Set: two blog posts are live on clearsetvactruck.ca ("How Often Should You Pump Your Septic Tank?" and "How High Can a Vacuum Truck Really Lift?"), matching Andrew's 12-03 scrum note.
- **Wrong again:** the digests say Francis's PC was offline (12-01, 12-04/05, 12-07). This repo has auto-sync commits from that PC on 12-03 22:21, 12-06 18:57 and 12-08 20:38 PHT. Read it as Grok Bot not reaching the PC.
- Vision homepage schema hours: not confirmed (no openingHours found in the fetched HTML).

**Rule changes (Francis approved, 12-02 02:37 PHT, "Do all three"):** see [Grok Bot team](grok-bot-team.md) for the QA two-round cap, client STATE.md files and short handoffs.

**Project Ops setup (Shawn, 12-02):** see [Project Ops setup](project-ops-setup.md).

**Client facts confirmed by Francis:**
- Vision closes at 5 p.m. (Francis, 12-04 01:54 PHT): office hours Mon-Fri 8-5. Recorded in Vision CLIENT.md.
- Clear Set: say "visual inspection", never "certified septic inspection"; every pump-out includes a free visual inspection and filter cleaning; no certified septic inspections or repairs (Andrew, 12-04 scrum; Francis approved). Recorded in Clear Set CLIENT.md.

**Drafted and held (QA round 2 PASS, The Man cleared; waiting on Francis to send to Andrew):**
- TT-260 Vision schema hours fix: openingHoursSpecification Mon-Fri 08:00-17:00, keep the 24/7 line in page text; applies to all 51 Elementor HTML widgets plus the blog block. Grok notes its nap_canonical.json still says 16:00.
- TT-234 MySaskFarm fix list: 301s for `/category/buying/` and `/category/selling/` first, then internal links (cause already confirmed by Claude 12-02).
- Clear Set FAQ and septic wording (10 items) plus Instagram content pull (11 items). Francis: "Hold the Clear Set draft".

**Vision GBP (read-only check by GBP Manager, 12-04):** Kelowna (2600 Acland Rd Unit 8) main hours still 24/7, a Dec 3 special-hours entry says 8-4, Mon-Fri 8-5 sits in a separate "Access" hours set; primary phone (778) 760-2926 is not in our files. Coldstream (25 Midland Dr) open 24/7. An unverified West Kelowna profile exists at 3346 Chelsea Ct. Who fixes the hours (Andrew, or GBP Manager with Francis's OK) is open.

**Other reported work:**
- 12-02: Francis wants to try Google's gen-AI attribution guidance from the borjafat video ("I think its worth it to try"); skip the Distribb plugin (bypasses QA). The LSS follow-up waits on his yes.
- Token research: the 11-24/25 setup was ~96% of the month's usage; bot-to-bot QA loops were the biggest driver (one page took 13 QA passes).
- Grok built 17 client STATE.md files on its own box. Its client list includes powerup-electric and splits vision-plumbing (Vision Vernon is a location); it left out On Guard (status unknown) and Waywest (dropped 11-25).
- Grok Review with Shawn and Andrew was Sat 12-05 01:00 PHT (Teams). Outcomes not recorded yet. Grok's question list includes conflicting TP site facts (30 days' notice vs cancel anytime; 1,600+ vs 3,500+ businesses served; free audit tool AI-citations claim vs its FAQ) and whether ThinkProfits is an active Google Partner.
- Andrew: no Semrush AI tracker until a client is on AEO Silver. Vision uses House Call Pro booking; its service lists need an audit.

**Bug:** the `thinkprofits-gbp-post-queue` routine (Mon/Wed/Fri 22:00 PHT) checks GBP Manager's chat for Francis's OK, but The Man doesn't own that bot and can't read it, so every run stops there (P9 on 12-04 and P14 on 12-07 not posted). Proposed fix: check The Man's chat for a note of Francis's OK. Not changed yet. See [ThinkProfits own GBP](thinkprofits-own-gbp.md).

**Open as of 12-08:**
- Francis: OK for the 24 TP GBP posts (P1-P4, P9, P14 not live); send TT-260, TT-234 and the Clear Set draft to Andrew; Vision GBP hours fix and whether Coldstream matches; owners for TT-244 to TT-252 (held pending the new Projects board); whether to delete raw client .txt dumps on Grok's box (they contain logins; see [logins handling](logins-handling.md)); TT-222 client GBP drafts.
- Shawn: TT-233 Power Up Electric contract end date and final billing.
- Clear Set questions for Andrew: is the visual inspection offered standalone, is the annual plan real, can grease trap repairs/installs and holding tank installs go on the site; homepage line "septic tank pumping services, maintenance, and inspections" needs rewriting.
- Desk bots: PPC, Client Web Support and AI Search Visibility Desks still not visible to The Man; reachable ones not yet onboarded.
- Vision GSC indexing log row #4 (11-26 17:34).
- Questions Board at 12-07: 35 open for Francis, 6 for Shawn.
