---
type: card
client: Vision
updated: 2026-11-21
---

# Vision Plumbing Heating Cooling: card

**Status:** Active Plumbing Bundle (SEO + PPC, 4 blogs/month). A sitewide fix list from the heat pump page feedback started on 2026-10-14: the phone-number fixes (priority 1) are live, and priorities 2 to 6 are still open.

**Water main + Vernon plan (due 2026-10-28):** all drafts done 2026-10-27 (links below). Vernon audit merged into the roadmap as workstream B. Next: post the Slack draft for Andrew, add his Ads section, confirm prices with Shawn, then move the client draft to a Google Doc for Brent.

**HALO Water Systems (new, 2026-11-03):** Vision is now a certified partner and official dealer for HALO Water Systems. Andrew built [/residential/water-treatment-systems-kelowna/halo-water-systems/](https://visionplumbingandheating.com/residential/water-treatment-systems-kelowna/halo-water-systems/) and is still making a few edits. It's a niche brand page, expected to help mostly with AI answers and brand searches, not broad rankings. Open for Francis: add HALO products to the GBP (HALO 5, H2 Zero Ultimate, CK10, HALO Hybrid, HALO Mini 3) using the [HALO photo folder in Vision's Drive](https://drive.google.com/drive/folders/1Z57KbDzMCXGa9fqjeiUf-x4APSb2kwps), then tell Andrew in #vision-plumbing. **2026-11-04:** the parent water treatment page now links to the HALO page (one sentence added to the "Certified Novo Dealer" section, live, Elementor backup in session scratchpad). GBP product entries are drafted in [halo-gbp-products-2026-11-04.md](halo-gbp-products-2026-11-04.md). **2026-11-05: all 5 HALO products are live on the Kelowna GBP** (Products > category "HALO Water Systems", entered through the seo@thinkprofits.com account, `authuser=4` in Francis's Chrome). Each links to the HALO page, with no price. Photos, squared on white, are in [halo-gbp-photos/](halo-gbp-photos/). HALO 5 and HALO Hybrid use the HALO logos as placeholders: swap them for unit photos when Andrew gets them from his HALO contact. Still to do: tell Andrew in #vision-plumbing. Also flagged: the HALO page hard-codes tracking number 778-760-1221. Andrew has the HALO contact if more photos are needed.

**Water main + Vernon plan review:** Andrew hadn't reviewed it yet as of the 2026-11-03 scrum. He'll send comments.

**Schema cleanup (found 2026-11-26):** 24 posts and pages have hand-pasted JSON-LD with the closed Leckie Rd address, an unknown phone number (778-403-4749) and a `sameAs` list of about 256 spam and competitor URLs. **Removed 2026-11-26** with Francis's OK; details and checks are in [schema-spam-cleanup-2026-11-26.md](schema-spam-cleanup-2026-11-26.md). Still open: the Privacy Policy text still gives the old Leckie Rd mailing address (needs Vision's OK to change), and the 22 URLs still need reindexing requests in Search Console.

**Next step (sitewide fixes):** Get Andrew's approval on the wording fixes in the sitewide fix list (rebate paperwork, free consultation, install timeline, em dashes, plus the CTA rewording left from priority 1), then make them through the wp-vision MCP.

**Blocked on client:** IAQ comparison-table details and pricing-range corrections. (Penticton and Summerland are still served, per Brent's 2026-10-20 email.)

**November report reply:** posted 2026-11-21, SEO only ([thread reply](https://thinkprofitscom.slack.com/archives/C052P7H4FUG/p1795194086505199?thread_ts=1793988331.585869&cid=C052P7H4FUG)). Numbers in CLIENT.md "Monthly reports". Next per the reply: export the top-10/20 losers, group by service and refresh/internally link those pages (Nov-Dec); GSC indexing/cannibalisation check on the service pages that slipped (Nov).

**Last activity (2026-12-12):**
- **Phone text fixed (Francis approved):** "Call 778-760-2066" (a hard-coded tracking number in the visible text; the link already dialled the main number) changed to "Call 250-470-9552" on two pages.
  - `/residential/emergency-plumber-kelowna/`: element 5c48e13, revision 37904.
  - `/vernon-plumbing-hvac/`: element 2780d23, revision 37905.
  - Made with `wp_update_page_layout`, then an empty PATCH to purge the Kinsta cache. Verified live (cache MISS, no 778-760-2066 left).
  - Rule: [memory/callrail-phone-number-rule.md](../../memory/callrail-phone-number-rule.md).
- **Still open (wording, needs Andrew's OK):** both intros still end "to get your new furnace across the Okanagan", and the emergency page has a "Get Your Furnace Fixed" button.
- **Still open (ask Andrew):** the Vernon page's LocalBusiness schema uses `+1-236-599-6737`, the Vernon GBP number (likely CallRail). Should the Vernon location's schema keep its GBP number, or switch to 250-470-9552?
- **Revision history check** (who changed the homepage, emergency and Vernon pages, Oct 27 to Nov 25): see [memory/vision-wp-revision-history.md](../../memory/vision-wp-revision-history.md).

**Earlier:** Hard-coded tracking numbers replaced on 8 pages and posts (2026-10-14). GBP posts for 2026-10-12 and 2026-10-15 handed off (week-of-2026-10-12).

## Where things live

| What | Where |
|---|---|
| Full profile (rules, services, approvals, open items) | [CLIENT.md](CLIENT.md) |
| Keywords and tracking list | [keywords.md](keywords.md) |
| Sitewide fix list (2026-10-14) | [sitewide-fixes-2026-10-14.md](sitewide-fixes-2026-10-14.md) · [docx](Vision-sitewide-fixes-2026-10-14.docx) |
| Em dashes in blog posts (63 posts) | [em-dash-blog-list-2026-10-14.md](em-dash-blog-list-2026-10-14.md) · [docx](Vision-em-dash-blog-list-2026-10-14.docx) |
| Water main / trenchless research for Brent (2026-10-27, plan due 10-28) | [water-main-research-2026-10-27.md](water-main-research-2026-10-27.md) · roadmap [water-main-roadmap-2026-10-27.md](water-main-roadmap-2026-10-27.md) · tech checklist [water-line-job-capture-checklist.md](water-line-job-capture-checklist.md) · package split [water-main-package-split-2026-10-27.md](water-main-package-split-2026-10-27.md) · Ads inputs [water-main-ads-inputs-2026-10-27.md](water-main-ads-inputs-2026-10-27.md) · client draft [water-main-plan-for-brent-DRAFT.md](water-main-plan-for-brent-DRAFT.md) · Slack draft (not sent) [slack-draft-vision-plumbing-2026-10-27.md](slack-draft-vision-plumbing-2026-10-27.md) · trenchless page update doc [trenchless-page-update-2026-10-27.md](trenchless-page-update-2026-10-27.md) · [docx](Vision-trenchless-page-update-2026-10-27.docx) |
| Vernon site-wide audit (2026-10-27): site, GSC/GA4, Keyword Planner, Maps, GBP, citations, competitors, AI | [vernon-audit-2026-10-27.md](vernon-audit-2026-10-27.md) |
| Scrum 2026-10-15: Vernon push, drain cleaning, rankings | [scrum-2026-10-15.md](scrum-2026-10-15.md) |
| Blog FAQ schema handoff (Make scenario 6209699) | [vision-blog-faq-schema-handoff.md](vision-blog-faq-schema-handoff.md) |
| How to edit Elementor pages via wp-vision | [memory/vision-wp-mcp-elementor-edits.md](../../memory/vision-wp-mcp-elementor-edits.md) |
| GBP handoffs | `gbp-handoffs/week-of-*/gbp-handoff__vision_kelowna__*` |
| HALO Water Systems page (2026-11-03) | [live page](https://visionplumbingandheating.com/residential/water-treatment-systems-kelowna/halo-water-systems/) · GBP product entries [halo-gbp-products-2026-11-04.md](halo-gbp-products-2026-11-04.md) · [HALO product photos (Drive)](https://drive.google.com/drive/folders/1Z57KbDzMCXGa9fqjeiUf-x4APSb2kwps) · [halowater.com/products](https://halowater.com/products/) |
| Semrush | project 11470309 |
| Slack | #vision-plumbing · GBP approvals: #gbp-post-approvals |
| Drive | Main folder "Vision Mechanical" `1ZkoFOvQMkH-Nh2_pcKjX7vfkuQKovrka` (shared "anyone with the link can view"). Water main + Vernon plan docs (Google Docs copies of the repo files, 2026-10-27): [2026-10 Water Main + Vernon Plan](https://drive.google.com/drive/folders/1x4VCnSeOk_yyJUe4YtJRzCnt6zPTnnm6), under Jobs > Vison SEO Platinum 02: 2025. Keyword sheet `1wldjAsTudm_KWKUf2F83iGPFf-tuXBzXIUQ-MvbHl08` |

**Before any task, read CLIENT.md sections 8 (content guidelines) and 11 (working rules).** This card only gives status and pointers. It deliberately repeats no rules.
