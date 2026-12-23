---
name: wp-mcp-fixes-2026-12-23
description: Results of the 2026-12-23 WordPress fixes for Jamie Davis, Munro & Crawford and Vision. Vision and Jamie Davis are done, Munro's FAQ rebuild is blocked, and other clients' slug and link problems are listed but unchanged.
metadata:
  type: project
---

Francis approved the live edits on 2026-12-23 ("Yes, all three"). Original brief: [`from-the-man/merged/2026-12-23_0156_wp-mcp-fixes-brief.md`](from-the-man/merged/2026-12-23_0156_wp-mcp-fixes-brief.md). Reports: `E:\GrokBot\tasks\review\2026-12-23__*__claude-report-wp-fixes.md`.

**Done and checked live:**
- **Vision:** FAQ schema on for posts 37932, 37939, 37943 and 37947 (4, 3, 4 and 4 questions).
- **Jamie Davis, post 4164:** AI image removed from the post and as featured image, link spacing fixed, FAQ rebuilt as an Elementor Toggle with schema, slug now `/blog/driving-coquihalla-in-winter/` with a 301. Two real photos added later that day: truck fleet as the featured image (2936) and a crane recovery in the body (3636). Report: `E:\GrokBot\tasks\review\2026-12-23__jamie-davis__claude-report-nov-blog-photos.md`.
- **Jamie Davis, post 4123 (October):** slug now `/blog/car-stuck-in-snow/` with a 301, link spacing fixed, and the 2 ChatGPT-tagged links pointed at the right guides, and FAQ rebuilt as an Elementor Toggle with schema (5 questions, revision 4225). The old duplicate page 4110 is a draft and redirects to `/blog/highway-breakdown-safety-bc/`.
- **Munro, post 14514:** Archives/Categories widgets removed, categories set, slug now `/blog/power-of-attorney-vs-representation-agreement-bc/` with a 301.

**Blocked:** Munro FAQ schema on 7 blogs and 4 service pages. The connector cannot open Easy Accordion groups. Grok Bot says it can build them once Francis approves and signs in. They get built in wp-admin from `clients/munro-crawford/reports/faq-rebuild-paste-ready-2026-12-23.md`, then Claude can swap in the shortcodes.

**Reported, not changed (each needs Francis's OK):**
- SPIEDR posts 9103 and 9089: same title and near-identical length, both Uncategorized. The 9103 URL redirects to 9089, so 9103 looks like a duplicate.
- Links with underlined spaces on Vision, SPIEDR, Munro, AANMC, Aloha Life Massage and others. Counts are in the Munro report.

**How to apply:** publishing rules now live in item 13 of [[blog-fact-check-standard]] and in the Munro and Jamie Davis CLIENT.md files. Vision edit rules: [[vision-wp-mcp-elementor-edits]].
