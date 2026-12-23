---
name: grok-status-2026-12-22
description: Work status from The Man's digests covering 2026-12-13 to 2026-12-22. Vision, industry-page audit and rule A, Adaptive approval rules, Kinsta archive security flag, Mujo confirmed client, open approvals. Items Claude checked are marked.
metadata:
  type: project
---

Snapshot as of 2026-12-22 06:00 PHT. Merged on 2026-12-23 from the digests 12-13 to 12-22 in `from-the-man/merged/`. Replaces [Grok status 2026-12-12](grok-status-2026-12-12.md) for current open items. This is Grok's report and is unverified unless listed under "Checked by Claude".

**Checked by Claude (2026-12-23):** `https://thinkprofits.com/assets/our-mission.mp4` returns 404, and `/about/` schema has `"uploadDate":"2025-01-15"` (no time or timezone). Nothing else was checked.

**Security (act first):** the Kinsta staging full backup of thinkprofits (exported 12-18, Drive folder `ThinkProfits Kinsta Archive (2026-12-18)`) contains two unexplained files dated 12-15 23:30: `wp-content/pkg-b89a481be68b.php` and `.b64`. Do not import the backup before removing them. Escalation to Shawn, restricting Drive sharing (the database holds user accounts and form entries) and confirming the exports with Andrew before cancelling Kinsta are all still open.

**Rules and decisions:**
- **Industry-page audit, rule A approved (Francis, 12-17):** a page counts as ranking only if relevant queries at position 20 or better total at least 10 Search Console impressions in the 3 or 16 month window; below that it is HOLD. Rules B and C were not approved. Base rule (Scrum 12-16): pages that rank or get AI citations stay; only non-performing pages merge into `/industries/<slug>/`, which must be built first. Merges await Francis, industry by industry. The 12-15 cannibalization audit conflicts with it.
- **Vision:** nothing about the Vernon GBP goes to Andrew or the client for now (Francis, 12-15).
- **Adaptive approval rules:** Ian approves all drafts by default. Safe without him: his explicit fixes, FAQs from his approved `Most Common Questions` doc or existing site copy, and non-visible technical fixes (log in `#adaptive`). Protect Burnaby rankings. Brand guide: "business owners" (not "SMB"), "no locked-in term, 90 days' notice", "Ask us a question", no em dashes, no invented stats, LTC and nonprofit pages price-free.
- **Mujo is a ThinkProfits client** (Francis, 12-22). The separate "Mujo Education" site is out of scope.

**Vision (12-15):** emergency pages fell from average position 19.4 to 35.9; the slide began before the 11-24 rewrite, so the November core update is the likely main driver (not proven). Slack draft and briefing page went to Andrew. Homepage heading restore and page fixes still need approval. TT-319: directory NAP cleanup assigned to Francis (check CallRail first, do not touch GBP).

**Google updates reported by Grok:** December 2026 core update ran 12-02 to 12-18; a January 2027 core update is pre-announced. Check the Search Status Dashboard before quoting.

**Open items (12-22):**
- Kinsta Staging PHP: see [Kinsta Staging PHP runbook](kinsta-staging-php-runbook.md).
- Teamwork hours audit (Nov and Dec, SEO/AEO only): Teamwork MCP returns 403 until an admin enables it under Settings → AI.
- GBP: client drafts for 12-21 and 12-24 had no reaction; 24 ThinkProfits GBP posts still unapproved.
- thinkprofits.com: video schema (TT-317), 3 soft 404s (`/aeo-services/dermatology/`, `/aeo-services/hvac/`, `/ppc-advertising/ppc-for-electrician/`), law-firms and `/pcc-agency-abbotsford/` 404s, reply to Shawn on indexing.
- Clear Set: 20 pages carry duplicate aggregate ratings (Search Console error, needs Francis's OK; Claude could not re-check), plus TT-312 and TT-315 (Andrew's site fixes).
- Power Up Electric Google Ads security request and new admin user (TT-314); seo@ Local Services Ads account paused for overdue balance (TT-300, Shawn's approval).
- SPIEDR GBP appeal (TT-294), Adaptive next steps, ChatGPT Business Hub listing (TT-295), November blog publishing (TT-305), Mujo PDF upload limit reply to Brittni.
