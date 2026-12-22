# Mujo: technical fix queue (2026-12-22)

Scope set by Francis on 2026-12-22: technical fixes only. No content work, and no title or description rewrites for low click rate. A title or description is only in scope if it is actually wrong.

**Status: Search Console cleanup done, website fixes not started.** All WordPress items below are waiting on access: `wp-mujo` rejects its API key (401; the address and header format in the config are correct), and the browser pane is not signed in to WordPress.

**How this was checked:** Search Console URL inspection (30 URLs) and about 20 pages opened in the browser on 2026-12-22. This is a sample, not a full crawl: Mujo's bot protection returns 403 to scripts, and Semrush Site Audit has no API units.

## Needs WordPress access

1. **Turn off Trustindex rich snippet output.** Its schema marks the company as a `Product` rated 5 stars from 23 reviews, with the staging address `mujolearningsystem.kinsta.cloud` as its URL. Seen on the homepage, both hub pages, all three curriculum pages checked, Influencer Marketing (HE) and AI for Business (HS). Open since October (handoff, section 3). Keep the visible review widget.
2. **Noindex utility pages that Google has indexed:**
   - `/thank-enquiring-mujo-learning-systems/` (no visible text)
   - `/contact-us/thank-you-acte/`
   - `/scrollsequence/teacher-training-cloud/` (plugin-generated page, no H1 or description)
   - `/contact-us/thank-you-texas/`: Google doesn't know it yet; check its setting at the same time
   - Check with Brittni or Andrew first, as they may be used in campaigns: `/decaemailrequest/`, `/schedule-call-matt/`, `/request-learning-outcome/`
3. **Add WebPage schema to pages that output only breadcrumbs:** `/higher-education/digital-marketing-curriculum/`, `/high-school/digital-marketing-curriculum/`, `/higher-education/applied-ai-for-business-curriculum/`, `/higher-education/digital-marketing-textbooks/influencer-marketing-fundamentals/`. Same method as the 2026-10-10 batch.
4. **Article schema on older blog posts.** `/teacher-blog/creative-lesson-planning-marketing/` has breadcrumbs only. Two other posts checked have hand-coded Article schema. Find the posts without it, then fix those only, to avoid duplicates.
5. **Product `sku` warning.** Google reports an invalid `sku` on both Digital Marketing Fundamentals variants. The values contain spaces (`DMF-Teacher Manual`, `DMF-Student Book`), the likely cause. Fix in the schema only; don't change the WooCommerce SKUs. Check the other products.
6. **WP Rocket:** exclude `/wp-json/easy-mcp-ai/` from cache.

## Titles and descriptions that are actually wrong

| Page | Problem | Fix |
|---|---|---|
| `/higher-education-curriculum/` | Internal label in the title: "Higher Education Curriculum & Textbooks- 1 Page Sales" | Remove "- 1 Page Sales" |
| `/higher-education/digital-marketing-curriculum/` | Description ends with a stray quotation mark (`Free Sample!"`) | Remove the character |
| `/thank-enquiring-mujo-learning-systems/` | Garbled title "Thank Enquiring Mujo Learning Systems" | Covered by noindex |

Note: removing "- 1 Page Sales" makes that title identical to `/higher-education/`. Decide whether the page should exist separately.

## Done: Search Console sitemaps (2026-12-22)

Removed 6 old or duplicate sitemaps. Verified afterwards: 6 remain, all with 0 errors and 0 warnings, including the main `https://www.mujo.com/sitemap_index.xml` (286 URLs). Removed:
`https://www.mujo.com/product_sitemap.xml`, `https://www.mujo.com/tribe_events-sitemap.xml`, `https://www.mujo.com/sitemap.html`, `https://www.mujo.com/sitemap.xml`, `https://mujo.com/sitemap_index.xml`, `http://www.mujo.com/sitemap_index.xml`

## Needs Andrew or Kinsta

- `/wp-admin/` returns a 500 error when logged out (confirmed 2026-12-22). It should redirect or return a 404. Probably the same cause as the 42 `wp-login.php` 500s.
- `http://mujo.com/` double redirect: not re-tested today.

## Checked and fine

- The Texas review pages opened are password-protected and noindexed.
- The site language is now `en-US` (was `en-CA` in October).
- Old shop URLs checked redirect. Canonicals on the pages checked are correct.
- `/shop/` is still noindexed on purpose, pending Brittni's decision.
- Remaining product schema warnings (shipping, returns, reviews) are optional fields. They need Mujo's policy, and ratings must not be invented.
