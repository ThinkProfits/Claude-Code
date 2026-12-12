---
name: vision-wp-revision-history
description: Vision Plumbing WP revision/audit facts (timezone UTC, Simple History 60-day purge, user IDs) and the Dec 12 2026 revision report
metadata:
  type: project
---

Facts confirmed read-only via `wp-vision` on 2026-12-12 (brief from The Man, note `2026-12-12_0845_vision-wp-revisions-brief.md`):

- **Timezone:** the site timezone is blank, so WordPress revision dates and Simple History times are **UTC**. Convert to Pacific yourself.
- **Users:** user 66 = `thinkprofits` (ThinkProfits agency login). User 73 = `francis-TP`.
- **Page IDs:** Home = 7, `/residential/emergency-plumber-kelowna/` = 27842, `/vernon-plumbing-hvac/` = 29642.
- **Simple History:**
  - It purges events older than **60 days**.
  - Page edits log only "Custom fields added: N", with no field names or content diffs.
  - For content changes, read the WP revisions. Elementor makes 3 revisions per save; the newest ID in each triplet is the saved state.
- **Yoast fields:** Yoast post meta is not exposed over REST. Use `/yoast/v1/get_head` via `wp_rest_read` to see the live canonical, title and meta.
- **Homepage revisions:** rev **37476** (2026-11-03 22:37 UTC) is the last homepage version with the old H1 ("HVAC Experts & The Best Plumber Kelowna Offers, Serving The Okanagan") and the old H2 "Local Kelowna Plumbing Company & Family-Owned Since 1986".
  - The H1 and the "Contact…" H2 changed in rev 37507 (Nov 4 21:49 UTC).
  - The "Local…" H2 was deleted in rev 37553 (Nov 4 23:20 UTC).
- **Vernon canonical loop:** current state is correct (self-canonical). Who fixed it is **not logged**. The only nearby event is a bulk plugin update (Yoast, Redirection, WP Rocket) by `thinkprofits` on 2026-11-26 22:31 UTC.
- **Full report:** `E:\GrokBot\tasks\open\2026-12-12__vision__claude-report-wp-revisions.md`.

**Why:** the Nov 2026 ranking-drop diagnosis depends on these exact revision IDs and times. Simple History will lose the Nov 3–4 events around Jan 2–3, 2027.

**How to apply:** for any Vision restore, start from these revision IDs. Restores need Francis's and Andrew's approval. See [[vision-wp-mcp-elementor-edits]] for how to edit.
