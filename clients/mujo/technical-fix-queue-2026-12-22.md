# Mujo: technical fix queue (2026-12-22)

Scope set by Francis on 2026-12-22: technical fixes only. No content work, and no title or description rewrites for low click rate. A title or description is only in scope if it is actually wrong.

**Status: 12 website changes applied and checked live on 2026-12-22 (Francis approved); Search Console cleanup done.** `wp-mujo` works again with a valid key. Open: Trustindex, WP Rocket exclusion, blog Article schema, campaign pages, Andrew/Kinsta items.

**How this was checked:** Search Console URL inspection (30 URLs) and about 20 pages opened in the browser on 2026-12-22. This is a sample, not a full crawl: Mujo's bot protection returns 403 to scripts, and Semrush Site Audit has no API units.

## Done: website changes (2026-12-22)

| Page (ID) | Change | Previous value |
|---|---|---|
| `/thank-enquiring-mujo-learning-systems/` (22901) | noindex | index |
| `/contact-us/thank-enquiring-mujo-learning-systems/` (22906) | noindex | index |
| `/contact-us/thank-you-acte/` (30541) | noindex | index |
| `/contact-us/thank-you-texas/` (30384) | noindex | index |
| `/scrollsequence/teacher-training-cloud/` (20920) | noindex | index |
| `/higher-education-curriculum/` (25736) | SEO title set to `Higher Education Curriculum & Textbooks %sep% %sitename%` | empty (used the page title, which contains "- 1 Page Sales") |
| `/higher-education/digital-marketing-curriculum/` (5910) | stray `"` removed from the end of the description; WebPage schema added | no schema |
| `/high-school/digital-marketing-curriculum/` (21689) | WebPage schema added | no schema |
| `/higher-education/applied-ai-for-business-curriculum/` (24788) | WebPage schema added | no schema |
| Influencer Marketing Fundamentals, HE (19093) | WebPage schema added | no schema |
| Digital Marketing Fundamentals product (27207) | schema SKUs now `DMF-Teacher-Manual` and `DMF-Student-Book` | same values with a space; WooCommerce SKUs unchanged |

Google will pick these up on its next crawl. The SKU warning is not yet confirmed as cleared.

## Still open

1. **Turn off Trustindex rich snippet output.** Its schema marks the company as a `Product` rated 5 stars from 23 reviews, with the staging address `mujolearningsystem.kinsta.cloud` as its URL. Seen on the homepage, both hub pages, all three curriculum pages checked, Influencer Marketing (HE) and AI for Business (HS). Open since October (handoff, section 3). Keep the visible review widget. The site is registered in the connected Trustindex account under the name `mujolearningsystem.kinsta.cloud`, so the fix is probably in that account, not in WordPress. Needs a Trustindex sign-in.
2. **Campaign pages, still indexed.** Check with Brittni or Andrew before setting noindex: `/decaemailrequest/`, `/schedule-call-matt/`, `/request-learning-outcome/`.
3. **Article schema on older blog posts.** `/teacher-blog/creative-lesson-planning-marketing/` has breadcrumbs only. Two other posts checked have hand-coded Article schema. Find the posts without it, then fix those only, to avoid duplicates.
4. **Product `sku`, other products.** Prompt Engineering and LLMs also has spaces in its WooCommerce SKUs; check its schema.
5. **WP Rocket:** exclude `/wp-json/easy-mcp-ai/(.*)` from cache. The MCP ability `wp_ability_wp_rocket_set_option` is switched off (Easy MCP AI > Tools), or add it by hand under "Never Cache URL(s)".
6. **Rank Math "Facebook secret" field** holds a value although no Facebook app ID is set. It looks like a browser-autofilled password. Francis to check, change it if it is a real password, and clear the field.

**For Brittni:** `/higher-education-curriculum/` and `/higher-education/` now have the same title. Decide whether both pages should exist.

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
