# WordPress MCP Fix Brief for Claude Code: Jamie Davis, Munro & Crawford, Vision (4 tasks)

**From:** The Man (for Francis Uy)
**Date:** Wednesday, 23 Dec 2026, 01:56 PHT (UTC+8)
**Priority:** High. Sir Andrew asked for a reply on every unanswered client thread by end of Wed 23 Dec. Francis wants the actual fixes done before any Slack update goes out: "can we do the some fix first before we send something in slack? I dont want to send an update where there is no update." (23 Dec) and "assign task to Claude if the task can be done through wordpress MCP" (23 Dec).
**Scope:** Think Profits clients only: Jamie Davis Towing, Munro & Crawford, Vision Plumbing Heating Cooling, plus a read-only cross-client slug/link audit.

---

## Ground rules for all 4 tasks

1. **Approval before live edits.** These are production changes on client sites. Confirm with Francis before saving anything live, and follow each client's approval rules in its `CLIENT.md`. Don't post or reply in Slack. Francis sends the updates himself after the fixes are verified.
2. **Use the site's WordPress MCP, one session per site at a time.**
   - Jamie Davis: `wp-jamie-davis` (named in `clients/jamie-davis/audit-2026-10-23.md`).
   - Munro & Crawford: `wp-munro-crawford` (Easy MCP AI, added 2026-12-02, per `clients/munro-crawford/CARD.md`).
   - Vision: `wp-vision`. Follow `memory/vision-wp-mcp-elementor-edits.md`: edit `_elementor_data` and `post_content`, clear `_elementor_element_cache`, then purge the Kinsta cache. Space calls about 4 s apart and don't run two Vision sessions at once.
3. **Back up before each edit.** Save the current post content, slug, categories, featured image and meta before changing them.
4. **Don't touch anything outside the listed items.** Leave wording, titles and images alone unless an item says so.
5. **Verify on the live URL** after each change (logged out, cache bypassed where possible), and check the FAQ schema with Google's Rich Results Test where you can.
6. **Report back** in one Markdown file: `E:\GrokBot\tasks\review\2026-12-23__wp-mcp-fixes__claude-report.md`. That follows the pattern Claude used for `2026-12-12__clearset__claude-report-wp-fixes-done.md`. For each item give: done / not done / blocked, the before and after values, the live verification result, and anything that needs Francis or Sir Andrew.

Live state below was checked read-only from the Grok Bot box on 23 Dec 2026, about 01:30 to 01:50 PHT, using public page HTML and the public WP REST API.

---

## Task 1: Jamie Davis Towing, November blog fixes

- **Site:** https://www.jamiedavistowing.com
- **Slack thread:** https://thinkprofitscom.slack.com/archives/C07TS2LMF9T/p1797896649699179
- **Post:** ID 4164, published 17 Dec 2026, https://www.jamiedavistowing.com/blog/blog-driving-coquihalla-in-winter/

**Sir Andrew's request (quoted):**
> remove the AI generated image, and please don't use them for this client. In general, remember I need to approve any ai generated images used for any clients.
> Links in the text have an underline over the blank space connecting the previous word. This is a recurring issue I notice when pasting content from AI (the issue isn't in the doc, but does appear when pasted). Please clean these up, and ensure you're checking each blog (across all clients) for this issue.
> I don't see FAQ schema? This is an elementor site, so the accordion should just have the FAQ schema toggle on and match the rest of the site.
> The slug is /blog/blog….. Please edit this to just be /blog/…. and add a proper redirect, then resubmit to GSC and edit any links across the site that point to it. And check all blogs you publish for this issue, as I've noticed it a few times over recent ones.

**Live state found (23 Dec):**
- **AI image:** the featured image and og:image is `/wp-content/uploads/2026/11/Gemini_Generated_Image_zqblzqblzqblzqbl-scaled.jpeg`. The in-post copy (`...-1024x572.jpeg`) has the alt text "Motorcycle Towing: What to Know Before You Call", which belongs to a different post.
- **Underlined spaces:** 14 links in the post body start with a space inside the `<a>` tag, for example `<a ...> <span style="font-weight: 400;">DriveBC</span></a>`. That leading space is what shows as the underlined blank.
- **FAQ:** the FAQ uses the Master Addons Advanced Accordion (`ma-advanced-accordion`), and the page has no FAQPage schema. `clients/jamie-davis/CLIENT.md` (FAQs rule) says: "Elementor Toggle widget with FAQ schema enabled, FAQ titles as H3. Not the Advanced Accordion (it can't output FAQ schema)."
- **Slug:** the clean URL `/blog/driving-coquihalla-in-winter/` returns 404, so no redirect exists yet.
- **Category:** the post is in Uncategorized (category 1) only. Sir Andrew didn't raise this for Jamie Davis. Mention it in your report, but don't change it without Francis's OK.
- **Internal links to the old slug:** the post links to itself. The November post body links to `/blog/blog-car-stuck-in-snow/`. Listing links on `/blog/`, the other blog posts and `/site-map/` point to the old URL; those come from the permalink and should update by themselves once the slug changes. Check them anyway.

**Fixes:**
1. **Remove the AI image.** Remove the featured image and the in-post copy of `Gemini_Generated_Image_zqblzqblzqblzqbl`. Don't replace it with another AI or stock image. CLIENT.md says to use images from the client's own site until new photos arrive. If you add a replacement, use a real Jamie Davis photo already in the Media Library, and list which one in the report. If unsure, leave the post with no featured image and flag it.
2. **Clean the underlined spaces.** In every body link, move leading or trailing spaces outside the `<a>` tag so only the link text is underlined. Keep the link text, URLs and formatting the same.
3. **Add FAQ schema.** Rebuild the FAQ with the Elementor Toggle widget, FAQ schema enabled, questions as H3, using the existing questions and answers word for word. Match the styling of the site's other FAQ toggles. Confirm FAQPage appears in the live HTML.
4. **Change the slug** from `blog-driving-coquihalla-in-winter` to `driving-coquihalla-in-winter`, so the URL becomes `/blog/driving-coquihalla-in-winter/`.
5. **Add a 301 redirect** from `/blog/blog-driving-coquihalla-in-winter/` to `/blog/driving-coquihalla-in-winter/`, using whatever redirect method the site already uses. Check for redirect chains.
6. **Update internal links** that point to the old slug, including the self-link/canonical if hardcoded, menus, and the sitemap. Then confirm the new URL is in the post sitemap.
7. **Resubmit in Google Search Console:** inspect the new URL and request indexing, and note the result. If GSC access isn't available to you, say so in the report.
8. **Same issue on the October post (found 23 Dec, not raised by Sir Andrew yet):** https://www.jamiedavistowing.com/blog/blog-car-stuck-in-snow/ (post ID 4123) has the same double `blog-` slug, and 10 body links have the same leading-space problem. Two of its links also carry `?utm_source=chatgpt.com`: both point to `/roadside-assistance/?utm_source=chatgpt.com`, and one has the anchor text "BC's winter tire law". Apply the same slug, redirect, link and underline fixes if Francis agrees, and list it separately in the report. Also, `/blog-highway-breakdown-safety-bc/` is still in the post sitemap and returns 200, while `/blog-motorcycle-towing/` and `/blog-bc-winter-tire-chain-law/` 301 to their `/blog/` URLs. Check whether that old URL should redirect too, and report it.
9. **Cross-client audit (Sir Andrew asked for this on both the Jamie Davis and Munro threads):** check recent blogs across Think Profits clients for (a) double `blog-` slugs and (b) underlined spaces in links. Fix what you find, with a 301 for each slug change, and list every URL checked and changed. Read-only findings from 23 Dec, for you to confirm:
   - **SPIEDR:** `/blog/blog-wildfire-mitigation-mistakes-businesses/` (post 9103, 17 Dec 2026) already 301s to `/blog/wildfire-mitigation-mistakes-businesses/`, which is a separate post (9089, 9 Dec 2026) with the same title. Check whether 9103 is a duplicate that should be unpublished or merged. Don't delete anything; report it.
   - **No double `blog-` slugs found** on Vision, Clearset, Adaptive, MySaskFarm (sitemap), John Sadler, Wiseworth or Munro (apart from the November post in Task 2). Think Profits, AANMC, Canada Intercambio and Mujo weren't fully checked.
   - Also check underlined spaces on recent posts for every client. The box check only covered the Jamie Davis posts in detail.

---

## Task 2: Munro & Crawford, November blog template, category and slug

- **Site:** https://munrocrawford.ca
- **Slack thread:** https://thinkprofitscom.slack.com/archives/C019AAP51U6/p1796946845745819
- **Post:** ID 14514, published 18 Dec 2026, https://munrocrawford.ca/blog/blog-power-of-attorney-vs-representation-agreement-bc/

**Sir Andrew's request (quoted):**
> I see this one was published, but it looks like a different template was used compared to the other blogs?
> Please update it so it doesn't have the Archives and Categories section.
> Also give it a blog category.
> Lastly, the slug has the same douuble blog issue that the other lcient did: munrocrawford.ca/blog/blog-power-of-attorney-vs-representation-agreement-bc/
> Please fix this, add a redirect, and check all recent blogs across all clients to fix this anywhere else, and update prompts/notes/etc so it doesn't keep happening.
> Let me know when done, thanks!

**Live state found (23 Dec):**
- The page has the Archives widget (`widget_archive`) and Categories widget (`widget_categories`) in a sidebar. `/blog/avoiding-probate-bc/` has neither, so this post is using a different template or layout.
- The body class is `category-uncategorized`, and the post's categories are `[1]` (Uncategorized).
- The clean URL `/blog/power-of-attorney-vs-representation-agreement-bc/` returns 404.
- Links to the old URL appear on `/blog/`, `/site-map/` and the post itself. These are listing links that follow the permalink.
- **FAQ schema on this post:** it uses inline microdata (`<div itemscope itemtype="https://schema.org/FAQPage">`, 7 Questions), not the Easy Accordion JSON-LD the other posts use. See Task 3.

**Fixes:**
1. **Match the other blogs' template.** Set the post to the same template/layout as the recent blogs (for example `/blog/joint-tenancy-risks-bc/` or `/blog/avoiding-probate-bc/`) so the Archives and Categories sidebar no longer shows. Record which setting caused it.
2. **Set the blog categories.** Recent estate posts use Legal Info (51), Legal Tips (42), Planning (50) and Wills and Estates (45). `property-transfer-tax-exemption-bc` uses Real Estate (49) instead of Wills and Estates. For this post, use the same set as the closest matching posts, most likely 51, 42, 50 and 45. Remove Uncategorized. If you're unsure, ask Francis.
3. **Change the slug** to `power-of-attorney-vs-representation-agreement-bc`, so the URL becomes `/blog/power-of-attorney-vs-representation-agreement-bc/`.
4. **Add a 301 redirect** from the old `/blog/blog-power-of-attorney-vs-representation-agreement-bc/` to the new URL.
5. **Update internal links** to the old slug, confirm the sitemap lists the new URL, and request indexing in GSC if you have access.
6. **Stop it happening again.** Update the blog-publishing prompts, notes and checklists you use (for example the Make.com blog pipeline notes, the client blog README and CLIENT.md publishing steps) so every new post gets the correct template, a real blog category, a slug without the `blog-` prefix, clean link spacing, no AI images without Sir Andrew's approval, and FAQ schema. List which files you changed. The Man won't edit Claude's memory or client files.
7. **Cross-client audit:** same as Task 1, item 9. Do it once and report it once.

---

## Task 3: Munro & Crawford, FAQ schema

- **Site:** https://munrocrawford.ca
- **Slack thread:** https://thinkprofitscom.slack.com/archives/C019AAP51U6/p1796081139057129
- **Background:** `clients/munro-crawford/reports/faq-schema-audit-2026-12-01.md`. Never hand-code JSON-LD in Munro content, because square brackets get stripped and the JSON breaks. Use Easy Accordion with schema on, as on `/blog/separation-agreement-bc/`.

**Sir Andrew's request (quoted):**
> Please update all their recent blogs (munrocrawford.ca/blog/avoiding-probate-bc and newer) to have proper FAQ schema. And check their service pages while you're at it.
> ... Just please ensure we have proper FAQ schema on all posts and pages for all clients.
> ... the FAQ styling is different across them.

**Live state found (23 Dec). This differs from our earlier draft reply, which said the July posts and the November blog "now have FAQ schema":**
| URL | FAQ on page | FAQ schema (live, 23 Dec) |
|---|---|---|
| /blog/joint-tenancy-risks-bc/ | 5 `<details>` | None |
| /blog/notary-vs-lawyer-will-bc/ | 5 `<details>` | None |
| /blog/property-transfer-tax-exemption-bc/ | 5 `<details>` | None |
| /blog/avoiding-probate-bc/ | H3 questions | **Broken**: hand-coded FAQPage with empty `mainEntity` |
| /blog/how-to-contest-will-bc/ | H3 questions | **Broken**: same |
| /blog/business-succession-planning/ | H3 questions | **Broken**: same, plus a second broken hand-coded block |
| /blog/blog-power-of-attorney-vs-representation-agreement-bc/ | microdata, 7 Q | Microdata FAQPage only, styled differently from Easy Accordion |
| /wills-and-estate-planning/trusts/ | FAQs H2 | **Broken** hand-coded FAQPage |
| /wills-and-estate-planning/ | Yes | **Broken** hand-coded FAQPage |
| /probate-estate-admin/ | Yes | **Broken** hand-coded block |
| /legal-services/real-estate/ | FAQs H2 | None valid |
| /, /faqs/, /probate-estate-admin/probate-lawyer-vancouver/, /wills-and-estate-planning/trusts/living-trust-lawyers/ | Yes | Valid |

**Fixes:**
1. Rebuild the FAQ on `joint-tenancy-risks-bc`, `notary-vs-lawyer-will-bc` and `property-transfer-tax-exemption-bc` in Easy Accordion with schema on. Copy the existing questions and answers word for word, and remove the `<details>` blocks.
2. **Re-check and fix** `avoiding-probate-bc`, `how-to-contest-will-bc` and `business-succession-planning`. They are still broken live. Remove the broken hand-coded blocks and rebuild them in Easy Accordion with schema on.
3. **November blog:** convert its microdata FAQ to Easy Accordion with schema on, so it matches the other posts. Do this together with Task 2 if you can.
4. **Service pages:** fix `/wills-and-estate-planning/trusts/`, `/wills-and-estate-planning/`, `/probate-estate-admin/` and `/legal-services/real-estate/` the same way. On `/faqs/`, remove the second broken hand-coded block noted in the 1 Dec audit, if it's still there. The other broken non-FAQ blocks listed in that audit (LegalService and similar) are outside this request; list them, but don't change them without approval.
5. **Make FAQ styling consistent** across these posts and pages, using the Easy Accordion style of the earlier posts (for example `separation-agreement-bc`).
6. Check each changed URL for valid FAQPage output, then request indexing in GSC if you have access.

---

## Task 4: Vision Plumbing, FAQ schema on the 4 November blogs

- **Site:** https://visionplumbingandheating.com
- **Slack thread:** https://thinkprofitscom.slack.com/archives/C052P7H4FUG/p1796945723963419 (Sir Andrew: "Vision has approved the November blogs! Please get those published, and on both their GBPs". Our draft reply says none of the four has FAQ schema yet.)
- **Posts (all published 17 Dec 2026, from the public REST API):**
  1. Post 37932: https://visionplumbingandheating.com/why-does-my-drain-smell/ ("Drain Smell FAQs")
  2. Post 37939: https://visionplumbingandheating.com/no-hot-water-in-house/ ("No Hot Water FAQs")
  3. Post 37943: https://visionplumbingandheating.com/clogged-pipe-warning-signs/ ("Clogged Pipe FAQs")
  4. Post 37947: https://visionplumbingandheating.com/lower-gas-bill-winter-okanagan/ ("Winter Gas Bill FAQs")

**Live state found (23 Dec):** all four use the Essential Addons Advanced Accordion (`eael-adv-accordion`, 6 items each) and have **no FAQPage** schema. For reference, https://visionplumbingandheating.com/boiler-repair-vs-replacement/ uses the same accordion and **does** output a valid FAQPage JSON-LD block with its Questions. Use that post as the model.

**Fixes:**
1. Turn on FAQ schema for the FAQ accordion on each of the four posts, or otherwise make each one output the same valid FAQPage JSON-LD as `boiler-repair-vs-replacement`, built from the questions and answers already on the page, word for word. Follow `memory/vision-wp-mcp-elementor-edits.md` for Elementor edits and cache clearing.
2. Don't change wording, layout or images.
3. Verify on each live URL that there is exactly one valid FAQPage block whose questions match the visible FAQ.
4. GBP posting on Vision's two profiles isn't a WordPress task. Leave it out, and note it as still unconfirmed.

---

## Report checklist
- Per task and item: done / not done / blocked, with before and after values.
- Live verification: HTTP status of old and new URLs, redirect target, FAQPage present and valid, sidebar gone, categories set, image removed, link spacing cleaned.
- Cross-client audit table: client, URL, issue, action taken.
- Files (prompts/notes) updated for Task 2 item 6.
- Anything that needs Francis or Sir Andrew, including the Jamie Davis October post, the Jamie Davis category, and the SPIEDR duplicate.
