---
name: grok-status-2026-12-01
description: Work status from The Man's digests covering 2026-11-26 to 2026-12-01 - finished items, Francis's decisions, open blockers, and which claims Claude checked on 2026-12-02.
metadata:
  node_type: memory
  type: project
  modified: 2026-12-02
---

Snapshot as of 2026-12-01 06:00 PHT, from `from-the-man/merged/2026-11-29_0600_daily-digest.md` and `from-the-man/merged/2026-12-01_0600_daily-digest.md`. Anything not under "Checked by Claude" is Grok's report, unverified.

**Outage:** Grok Bot usage ran out on 2026-11-27 and 28. Every routine failed (GBP post queue, Vision indexing retry, 06:00 digests, Questions Board reminder, Saturday drafting check; Task Tracker missed 6 sweeps). The Man is holding new delegations until Francis picks which to start (token cut, TT-242).

**Checked by Claude (2026-12-02):**
- MySaskFarm (TT-234): `/category/buying/` and `/category/selling/` return 404 after redirecting to the non-www host. `/blog/category/buying/` and `/blog/category/selling/` return 200. This fits Grok's diagnosis (no redirects after the 11-21 blog URL change); its write-up was on QA hold.
- Adaptive: beadaptive.ca loads `GTM-MTCXWSP`, matching the [tracking handoff](../clients/adaptive/HANDOFF-gtm-tracking-2026-11-18.md). Francis asked for access in #adaptive on 11-26 07:02. Whether access has arrived was not checked.
- geraldinehampton.com and estateoptions.ca both load (200).
- **Wrong:** both digests say Francis's PC was offline from about 11-26 07:30. This repo has commits from that PC on 11-26 17:17 and 12-01 09:00 PHT. Read it as Grok Bot not reaching the PC.

**Geraldine Hampton (both sites):** QA found them technically clean but put them on HOLD for unsourced claims (review badges, licence years, About details, "7%/3% standard commission"). Andrew or Geraldine to confirm. Note: 7% / 3% is the fee Geraldine herself supplied ([feedback 11-01](../clients/geraldine-hampton-realtor/client-feedback-2026-11-01.md)). Search Console is set up on both; the estateoptions.ca homepage indexing request was accepted, 5 other URLs pending on quota.

**Finished (none reported live):**
- Vision Vernon GBP products/services v5 (passed QA and The Man): waits on Francis's OK in GBP Manager's chat, Andrew's answers on 8 holds, and Vision on sump pumps.
- Shawn's prompt-set plan (TT-216, passed QA and The Man): bots only draft; review replies stay manual; at most one live GBP listing edit per week.
- ThinkProfits AI-visibility plan (TT-208) and blog catch-up plan (TT-215): passed QA and The Man, due to go to Francis.
- Web 2.0 pilot: 5 articles passed QA and The Man.

**Vision:** the ranking drop came in two steps (homepage 11-03/04; then homepage, emergency and Vernon pages from 11-18, during the November core update). Map pack held; Grok ruled out its drafts and the indexing work. A Slack question to Andrew was drafted for Francis. Indexing request #4 confirmed 11-26; #11-22 pending on Google quota, routine paused.

**Francis's decisions (2026-11-26, PHT):** Vernon Local Services lead is "Vision"; the domain Sean asked Andrew to claim: "Not ours, drop it"; Geraldine indexing: "Yes, request them"; Blogger account is the one under their thinkprofits.com login; Web 2.0 pilot: "Start with Blogger only".

**Other:** Power Up Electric non-renewal (TT-233): terms are 30 days' written notice; end date and final billing to be checked against the signed Estimate in QuickBooks; Shawn handles the client. Mujo bullets DMed to Andrew 11-26 18:25.

**Open as of 12-01:**
- Francis: approval of ThinkProfits GBP posts in GBP Manager's chat ([own GBP](thinkprofits-own-gbp.md)).
- Francis: reactions on client GBP drafts in #gbp-post-approvals (TT-222). None of the 8 for Mon 11-30 had a thumbs-up, so none went out; they can still go if Francis reacts on the 11-28 batch. The firm should confirm the intestacy wording in the Munro & Crawford draft for Thu 12-03 before it posts.
- Francis: which new items to start (Adaptive keyword feedback and FAQ doc, Vision indexing #11-22, ThinkProfits Soft 404, Mujo spam filter and curriculum pages); the two non-roster Merchant Center accounts in Vision's files (quarantined); confirm the 11-16/19 and 11-23/26 posts went out.
- Questions Board at 11-30: 27 for Francis, 5 for Shawn, 2 for Andrew. Most urgent: Vision Vernon GBP OK, the ThinkProfits service-area plan, Shawn's TP-9 inputs and the cancellation-terms conflict.
- Andrew: Adaptive GTM/GA4 access, Google Partner status, Geraldine claims, John Sadler meeting outcome (overdue 11-27).
- Overdue: TT-1, TT-58, TT-159, TT-170, TT-82 (Vision reindex, 11-28), TT-140 (MVP fax re-check, 11-28).
- New: TT-237 (Nov/Dec blog posts, client not identified by Grok; blog drafts for six clients were committed to this repo on 11-30, possibly the same work), TT-241 (Andrew's access to the bots), TT-243 (Shawn's GitHub connector login; do not overwrite this repo).

See [Grok Bot team](grok-bot-team.md).
