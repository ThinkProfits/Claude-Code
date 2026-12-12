---
name: grok-status-2026-12-12
description: Work status from The Man's digests covering 2026-12-08 to 2026-12-12, plus the Clear Set audit and fix brief. Covers Grok Rules v2.0, the W4 pilot drafts, CTR research, Clear Set fixes applied by Claude, Vision/Clear Set audits in flight, and open approvals. Items Claude checked are marked.
metadata:
  node_type: memory
  type: project
  modified: 2026-12-12
---

Snapshot as of 2026-12-12 07:56 PHT. Merged on 2026-12-12 from `from-the-man/merged/`:
- digests 12-09, 12-10, 12-11 and 12-12
- `2026-12-12_0725_clearset-site-audit-full.md`
- `2026-12-12_0725_clearset-wp-fix-brief.md`
- `2026-12-12_0756_clearset-remaining-items-for-claude.md`

This note replaces [Grok status 2026-12-08](grok-status-2026-12-08.md) for current open items. Anything not under "Checked by Claude" is Grok's report and is unverified.

**Checked by Claude (2026-12-12):**
- **Clear Set audit claims:** Claude confirmed these on the live site and in WordPress before fixing them:
  - the 5 broken homepage links
  - the 22 pages with doubled-quote JSON-LD, plus the extra `}` on Richmond
  - the typo list
  - `custom_html-4`, Hermes's mobile bar with the 778-907-9875 fallback and the 10% badge
- **Clear Set fixes:** Claude applied items 1 and 3 live, with Francis's OK. The full log is in `clients/clearset/site-changes-2026-12-12-wp-fixes.md`. Grok got a report brief at `E:\GrokBot\tasks\open\2026-12-12__clearset__claude-report-wp-fixes-done.md`.
- **Sean's four typos:** Grok found none of "Maintainance", "WaterTruck", "Hydro getting" or "wase". Claude had already fixed them on 12-09 (`clients/clearset/site-changes-2026-12-09-sean-email-fixes.md`).
- **"PC offline" claims (12-10, 12-11, 12-12 at 06:00):** the repo shows auto-sync commits on 12-09 19:40 and 12-10 15:48 only, so these can't be confirmed either way.

**Clear Set items still held (Grok's 07:56 handover, checked by Claude on the live site 2026-12-12):** Francis asked Grok to hand these to Claude. All of them wait on Sean or Andrew, and none has been changed.
- **Quoted prices, all confirmed live:**
  - septic tank cleaning: $530, but the same page also says $250-$500, plus the `$30,0000` typo
  - portable toilets: $165/month (the client file says $140)
  - hydrovac: $225 per hour
  - water hauling: $329
  - trailers/RV: $130
  - storm drains: $388
  - grease trap: $317, plus an unsourced "$2 million" Metro Vancouver figure
- **"Health Canada" claims:** confirmed on Port Coquitlam, Surrey, Burnaby, Richmond, Port Moody and `/services/septic-tank-cleaning/`.
- **"#1" claims:** on Port Moody and Richmond. Grok missed one: the Surrey hero also says "#1 Choice".
- **"100% satisfaction":** on Port Coquitlam. About says "100% customer satisfaction".
- **"Smallest carbon impact in the industry":** on the grease trap page and also on the hydrovac page, which Grok missed.
- **"4 locations" / "dispatch locations":** confirmed on the homepage and About.
- **ChatGPT-generated images:** confirmed on `/services/` and the IBC page.
- **Not recounted:** Grok's figure of 48 content images without alt text. Claude's per-page counts include the header and footer images, so the two can't be compared.
- **Clear Set GBP (Grok's report, not checked):**
  - Batch 1 is ready: remove 179 off-topic services (301 down to 122) and clear 8 price fields. It waits for Francis's OK in GBP Manager's chat.
  - Francis said not to touch the 880 Lougheed Hwy address visibility or the "Open 24 hours" hours yet.
- **Security:** Grok found plain-text Clear Set directory passwords in the "GMB & Citations - Clearset" Google Sheet (Sheet4 and Sheet5) and in `/workspace/clearset.txt` on Grok's box. That breaks [logins handling](logins-handling.md). Grok's incident email to shawn@ waits on Francis in The Man's chat.

**Rule change: GROK BOT MASTER OPERATING RULES v2.0** (owner Shawn, effective 2026-12-08). See [Grok Bot team](grok-bot-team.md).

**Clear Set (Sean's email, 12-09 06:18 PHT, to Andrew):**
- Septic inspections are no longer sold on their own. Every pump-out includes a free visual inspection and a free filter cleaning.
- Sean is fine with the existing pages linking to the new Langley, Maple Ridge/Pitt Meadows and Coquitlam pages, which went live on 12-05.
- Still waiting on Sean or Andrew:
  - **Answered from our own notes (2026-12-12):** 778-907-9875 is one of CallRail's website pool numbers (clients/clearset/CLIENT.md). Andrew's rule (2025-11-22) is that the site, schema and citations use only the main number, (778) 825-1032. The sitewide head schema still says 907-9875 and needs a wp-admin edit. Sean's mobile bar keeps 907-9875: Andrew's 12-12 instruction is to leave the bar "in place" and only report conflicts, so Claude reverted its own same-day change. The pool number in the bar is raised with Andrew as a conflict.
  - Is the "SAVE 10%" consultation offer real, and what are its terms?
  - The prices on 7 service pages. `/services/septic-tank-cleaning/` says both $530 and $250-$500.
  - "4 locations" / "dispatch locations" vs one address.
  - The founding year: 2013 vs "20+ years".
  - Leach-field "repair", the 12-month guarantee, and the dewatering/locating services.
  - The AI-generated IBC images.

**ThinkProfits own work (Grok's report):**
- **W4 pilot** (the week of 12-21): the prompt 9 (keyword gap) and prompt 12 (positions 11-20 sprint) drafts passed QA round 2 on 12-09. Nothing is live.
  - Search Console was used in place of Semrush (0 units).
  - Francis must decide before Andrew edits anything in Lovable:
    1. the "(CAD)" label and the audit-price currency
    2. the Surrey meta wording
    3. the suburb set
    4. whether TP sells social media management and ecommerce SEO
    5. no Google Partner claims (TT-30) and no "no long-term contracts" wording
- **CTR/bounce research** (12-10, from a Facebook reel):
  - Search Console 9 Sep to 7 Dec: 320 clicks from 281,239 impressions, 0.11% CTR, average position 28.
  - The city PPC pages rank 4-11 with 0 clicks. Their metas are a template, and they still say "Google Partner" and "no contracts".
  - The ecommerce page shows "$4,999" with no currency.
  - GA4 bounce is skewed by about 13.5k junk Direct sessions.
  - Main lesson: low rankings, not wording, are the main CTR problem.
  - Francis to pick which fixes to draft.
- **Blog:** no TP posts from 9-22 to 11-24. Batch 1 went live 11-25. Batches 2 and 3 have not gone to Lovable (TT-22).
- **Indexing:** Shawn's 12-11 email asks which pages are still "Crawled - currently not indexed". Grok spot-checked 4 of 309: an old COVID post is not indexed, and `/aeo-services/hvac/` is a soft 404. A full check waits on Francis's OK.
- **Google Ads** for seo@ was paused on 12-11 for advertiser verification. It was resolved the same night.

**In flight from the 12-12 scrum** (read-only; QA, then The Man, then Francis):
- Clear Set GBP audit
- Vision Vernon GBP products/services draft (to match Kelowna)
- Vision competitor research on The Plumbinators

Not started yet: the Adaptive GA4 audit, Estate Options trust page research, and the all-client ranking-drop review.

**Open issues:**
- **Slack 2FA:** two-factor authentication was turned off on Francis's ThinkProfits Slack account (Slack's email, 12-09 15:13 PHT). Francis hasn't replied. If it wasn't him, Rules v2.0 say to report it to C3 and shawn@.
- **GBP post queue:** the routine still can't read GBP Manager's chat, so P6 (12-09) and P7 (12-11) were skipped. The 24 TP GBP posts still need Francis's OK in GBP Manager's chat.
- **Task Tracker:** the sweep log has gaps on 12-09 and 12-10.
- **Digest routine:** the proposed fix (write to `/workspace/claude-digests-pending/`, then The Man moves the file) waits on Francis.
- **Web 2.0:** 4 posts passed QA but aren't published. Francis to approve them, pick the signup email and sign in to Google Sites.
- **Citations:** Francis allowed the francis@ logins for BizToBiz and BizBangBoom on 2026-12-12 (see [logins handling](logins-handling.md)). Logins come from the vault only. The TP directory rows still need his confirmation in Citations Builder's chat.
- **Held until Francis says go:** TT-260 (Vision schema) and TT-234 (MySaskFarm fix list).
- **Unassigned owners:** TT-244 to TT-252, TT-222 and TT-233.
- **Questions Board:** about 40 items for Francis (12-10).
