# On-page and technical audit: new city pages (2026-12-10)

> Internal. Pages built by Sean (Clearset), created 2026-11-27, last edited 2026-12-05. Companion to `review-sean-new-pages-and-blog-2026-12-10.md` (that file has the client email draft).
> **Data sources:** live rendered HTML fetched in the in-app browser (logged out); mobile check at 375×812; GSC URL Inspection and Search Analytics (2026-11-26 to 12-10); Google Ads Keyword Planner (CA); a live google.ca results check localised to Langley, BC (2026-12-10). **Not available:** Semrush (API units exhausted) and PageSpeed Insights (daily API quota exhausted). Speed findings are structural checks, not lab scores; run PSI in the UI before acting on speed.

| Page | URL | ID | Primary keyword (CA volume) | Search intent |
|---|---|---|---|---|
| Langley | /septic-tank-service-langley/ | 2329 | septic tank pumping langley (50/mo); septic tank cleaning langley (30) | Local transactional |
| Maple Ridge & Pitt Meadows | /septic-tank-service-maple-ridge-pitt-meadows/ | 2330 | septic tank service pitt meadows / maple ridge (below Keyword Planner threshold) | Local transactional |
| Coquitlam | /septic-tank-service-coquitlam/ | 2331 | septic tank cleaning coquitlam (10); vac truck / hydrovac coquitlam (below threshold) | Local transactional |

## Scorecard

| Area | Langley | Maple Ridge & PM | Coquitlam | Notes |
|---|---|---|---|---|
| Indexing and crawlability | 10 | 10 | 10 | Indexed, in sitemap, self-canonical, index/follow |
| Title tag | 9 | 8 | 7 | All 48–52 characters |
| Meta description | 9 | 7 | 8 | 153–155 characters, all have a CTA and the phone |
| Headings | 6 | 5 | 5 | One H1 each; template H3s, typo, city weighting |
| Content uniqueness | 3 | 3 | 3 | **Only 34–37% unique** |
| Local relevance / E-E-A-T | 7 | 7 | 8 | Real neighbourhoods; no real local job or photo |
| Keyword targeting | 7 | 5 | 6 | |
| Internal links (out) | 9 | 9 | 9 | 20 working links, all city pages |
| Internal links (in) | 4 | 4 | 4 | Only the nav, the footer and the septic service page |
| Images | 5 | 5 | 5 | Card alts good; top 3 images no alt; 300–450 KB JPEGs |
| Schema | 5 | 5 | 5 | Good Service + FAQ; conflicting LocalBusiness; FAQ mismatch |
| Mobile / UX | 6 | 6 | 6 | No overflow; hero is 1,325 px tall, CTA below fold |
| **Overall (avg)** | **6.7** | **6.2** | **6.3** | Solid base; uniqueness is the blocker |

## 1. Indexing and technical (all pass)

- HTTP 200, `index, follow`, self-referencing canonical, no `X-Robots-Tag`, all three in `page-sitemap.xml`, robots.txt doesn't block them.
- GSC URL Inspection: all "Submitted and indexed", crawled 2026-12-07 to 12-09, rich results valid (Breadcrumbs, Review snippets).
- Breadcrumb schema present. `lang="en-US"`: the whole site uses en-US; en-CA would match the market, but it's low priority and sitewide.
- **Sitewide (not Sean's):** the viewport tag sets `maximum-scale=1.0, user-scalable=0`, which blocks pinch-zoom, an accessibility fail on every page. Remove both settings in Divi Theme Options.

## 2. Early performance (GSC, first 14 days)

| Page | Impressions | Clicks | Best rankings |
|---|---|---|---|
| Langley | 14 | 0 | "septic tank pumping langley" pos 10.3 (3 impr); "septic pumping" pos 10; "septic locating langley" pos 11 |
| Maple Ridge & PM | 14 | 0 | "septic cleaning services pitt meadows" pos 3; "pitt meadows septic tank service" pos 5; "septic service in pitt meadows" pos 5; "maple ridge septic tank service" pos 8 |
| Coquitlam | 13 | 0 | "septic tank service near me" pos 6.5; "nearby septic cleaners" pos 6; "coquitlam septic tank cleaning" pos 7 |

What this tells us:
- **Pitt Meadows ranks better than Maple Ridge**, despite being underweighted in the headings. Give it equal billing and it should climb further.
- **Coquitlam searchers do look for septic** (contrary to the "Coquitlam is all city sewer" assumption, and that page's best rankings are septic queries). Keep septic prominent there; *add* hydrovac/catch basin depth rather than replacing septic.
- **The pages compete with each other:** Maple Ridge & PM shows for "septic cleaning services coquitlam" (pos 51) and "septic tank cleaning coquitlam" (pos 17). That's the duplication problem showing up in the data: Google isn't sure which city page is for which city.
- **Google results, live check for "septic tank pumping langley"** (google.ca localised to Langley, 2026-12-10): map pack = Valley Septic (5.0, 282 reviews), Ace Tank Services (4.8, 225), B&B Septic (5.0, 120). Organic page 1 is weak: an Abbotsford excavator, Instagram, Yellow Pages, Facebook, Mr. Rooter, MapQuest. Clearset isn't in the visible top 20 yet (GSC average 10.3 is from 3 impressions, so it's volatile). septictankcleaninglangleybc.ca appears at #16 and #20. **A weak page 1 means the organic spot is winnable** once the page is more unique; the map pack is unlikely without a Langley address.

## 3. Title tags and meta descriptions

| Page | Title (chars) | Verdict | Recommended |
|---|---|---|---|
| Langley | Septic Tank Pumping Langley BC \| Clearset VAC Truck (51) | Good: keyword at front | Keep |
| MR & PM | Septic Pumping Maple Ridge & Pitt Meadows \| Clearset (52) | OK; GSC shows "septic tank service/cleaning" variants performing | "Septic Tank Service Maple Ridge & Pitt Meadows \| Clearset" (57) |
| Coquitlam | Vac Truck & Septic Services Coquitlam \| Clearset (48) | Leads with "Vac Truck", which has no measurable volume; septic queries are what's ranking | "Septic Tank Cleaning & Vac Truck Services Coquitlam \| Clearset" (60) |

Meta descriptions are all within 153–155 characters, specific and with a phone CTA. Maple Ridge & PM says "Free filter cleaning" but drops "visual inspection" (the approved selling point). Add it back: "Septic and holding tank pumping in Maple Ridge and Pitt Meadows. Free visual inspection and filter cleaning with every pump-out. (778) 825-1032." (151)

Open Graph: all three use the logo as `og:image`. Set the hero photo per page in Yoast so shares on Facebook/text show a truck, not a logo.

## 4. Headings

All three use the same skeleton: H1, 4 intro H2s, "Choose the Vacuum Truck Services…" H2, **9 template H3s** (identical across all 10 city pages), reviews H2 with **typo "Septic andVac"**, **2 testimonial H3s** ("Highly, highly recommend", "These guys were awesome"), contact H2, FAQ H2, closing H2.

| Fix | Langley | MR & PM | Coquitlam |
|---|---|---|---|
| Reviews H2 typo "andVac" | ✗ | ✗ | ✗ |
| Testimonial snippets marked up as H3 (make `<p>`) | ✗ | ✗ | ✗ |
| H1 | ✓ "Septic Pumping and Vac Truck Services in Langley, BC" | ✓ | ✓ |
| City balance | ✓ | ✗ H2 "Do You Need Septic Pumping in Maple Ridge?", "5 Signs Your Maple Ridge Property…", "Contact … in Maple Ridge!": add Pitt Meadows to at least two | ✓ |
| Intro H2 says "Based Next Door in Port Coquitlam" | n/a | n/a | Fine (true) but it's the page's first H2; lead with the service instead: "Septic Pumping, Hydrovac and Catch Basin Cleaning in Coquitlam" |
| "Frequently asked questions about our X services" lowercase H2 | Title-case it to match the other H2s | same | same |

## 5. Content uniqueness (the main issue)

Measured with 8-word shingles, city and neighbourhood names masked:

| Page | Unique to this page | Shared with the other 2 new pages | Shared with older city pages (Surrey, Burnaby, Richmond, Port Moody) |
|---|---|---|---|
| Langley (1,316 words) | **37%** | 60–61% | 35–37% |
| MR & PM (1,246 words) | **35%** | 62–64% | 37–39% |
| Coquitlam (1,230 words) | **34%** | 63–65% | 38–39% |

*(This corrects the "40–50% shared" estimate in the review file: it's closer to two-thirds shared between the new pages.)*

Where the shared text sits: 9 service cards (~430 words, identical sitewide), "5 Signs" list (identical bullets), "how often depends on" list, review block, contact paragraph ("We keep vacuum trucks staged…"), FAQ "What is included with a septic pump-out?"

**Recommended changes (in impact order):**
1. Replace the 9 service cards with a compact linked grid (service name + one-line, city-specific hook). Cuts ~350 shared words per page.
2. One **real local job** per page (Sean to supply): photo, problem, what Clearset did. Langley: long acreage hose run; MR & PM: farm holding tank; Coquitlam: strata catch basin or Burke Mountain hydrovac.
3. Rewrite the "5 Signs" list per city (Langley: acreage/high water table; Coquitlam: strata catch basins pooling; MR & PM: drain fields in wet clay soils, phrased generally, nothing invented).
4. Unique FAQ answers per page (some already are, which is good).
5. City-specific local info that is verifiable: e.g. which areas are on septic vs sewer, linking to the municipality's own page. Source it; don't guess.

Target: 60%+ unique per page.

## 6. Local relevance, accuracy and E-E-A-T

Strong: real neighbourhoods (Aldergrove, Brookswood, Fort Langley, Murrayville, Walnut Grove, Willoughby, Glen Valley, Campbell Valley; Albion, Hammond, Silver Valley, Thornhill, Webster's Corners, Whonnock, Ruskin; Burke Mountain, Westwood Plateau, Maillardville, Austin Heights, Ranch Park, Town Centre), real address, "based in Port Coquitlam, serving X" framing (client rule), approved inspection wording, "non-potable".

Gaps:
- **No first-hand proof on the page:** no job photo from that city, no named crew, no review from a customer in that city. The two testimonial snippets are generic and repeat sitewide. If any Google reviews mention Langley/Maple Ridge/Coquitlam, quote those.
- **Pumping interval "2 to 3 years"** conflicts with the blog and our rule (HealthLink BC: 2–5 years). Align and link the blog.
- **Claims to confirm with Sean** (all plausible, unverified): "vacuum trucks staged across the Lower Mainland", "our crews pump septic systems across Langley every week", "24-hour emergency line" (the site advertises 24/7, per CLIENT.md), "Highway 1 corridor business parks with catch basins and grease traps".

## 7. Keyword targeting

- **Langley:** primary in title, H1 (as "Septic Pumping"), first paragraph and meta. Missing "septic tank cleaning langley" (30/mo); add it to one H2 or the intro. GSC also shows "septic locating langley" at pos 11: one FAQ ("Can you find my septic tank lid?") would catch it, but **only if Clearset locates tanks**; confirm first.
- **MR & PM:** the queries ranking are "septic tank service/cleaning + city". Use "septic tank service" in the title (above) and name Pitt Meadows in H2s.
- **Coquitlam:** GSC says septic converts to rankings here; title and first H2 should lead with septic tank cleaning, with hydrovac/catch basin as the second focus.

## 8. Internal links

Outbound (all 200): all 13 services, About, Contact, and all 9 other city pages. One minor: `/contact-us` (no trailing slash) 301-redirects to `/contact-us/`; update the two hero buttons.

Missing outbound: the "how often" blog (supports the interval line) and, on Langley and MR & PM, the "how high can a vacuum truck lift" blog (supports the long-driveway/acreage claim).

Inbound links (checked 11 key pages): only the **septic tank cleaning service page** links to all three in its content. The **homepage "Our Service Areas" section lists Langley, Coquitlam, Maple Ridge, Pitt Meadows as plain text with no links**, which is the single best internal-link fix available. Also missing from: Services, About, the other city pages' content (Surrey, Burnaby, Richmond, Port Moody, Port Coquitlam), both blogs. Nav and footer do link them (good).

## 9. Images

| Issue | Detail |
|---|---|
| Missing alt | Top 3 content images on each page have `alt=""` (hero repeat Clearset-septic-tank-service.jpg ×2, plus the second-section photo). Card images all have good alts. Stars images: decorative, fine. |
| Same photo on every city page | Clearset-septic-tank-service.jpg (1440×1440) on all three; the Coquitlam page uses a septic-truck-at-home photo despite its hydrovac angle |
| File size | 300–450 KB JPEGs (hero bg Clearset-septic-truck-at-acreage-hero.jpg 318 KB; Clearset-septic-truck-at-home.jpg 453 KB). Serve WebP and compress to ≤150 KB. Check whether an image optimisation plugin is active. |
| Hero is a CSS background | Not preloaded, so the browser discovers it late (affects LCP). Add a preload or use an `<img>` with `fetchpriority="high"`. |
| Filenames | Descriptive. Good. |

## 10. Schema

| Item | Status |
|---|---|
| Page-specific Service schema with `areaServed` neighbourhoods | ✓ well built |
| FAQPage schema (hand-coded) | ⚠ includes "What is included with a septic pump-out?", which isn't in the visible FAQ on any of the three. Visible FAQ and schema must match. The blogs use the auto-generating accordion script; switch these pages to it too so they can't drift. |
| LocalBusiness | ✗ **two conflicting entities on each page**: the sitewide block (no `@id`, phone (778) 907-9875, a CallRail pool number, against the phone rule) and the page block (`@id …#local`, phone 825-1032). Consolidate to one sitewide entity with a stable `@id` and 825-1032, and reference it from the Service schema. TP fix, sitewide. |
| Review snippets | Detected by GSC. Self-serving review markup on your own LocalBusiness isn't eligible for stars in Google; harmless. |

## 11. Mobile and conversion

- 375 px: no horizontal overflow, body text ≥14 px, header shows the click-to-call number (CallRail swaps it correctly).
- **Hero is 1,325 px tall on mobile** (H1 at 50 px over 4 lines plus the subhead and intro box), so the first CTA button sits below two full screens. Reduce the mobile H1 to ~34 px and move "Contact Us For a Free Consultation" above the intro box.
- 17 links per page under 24 px tall (mostly the bottom city list and inline links); give the city list larger tap targets.
- No form on the page; CTA goes to /contact-us/. Consider the footer form being visible or a short quote form under the hero for the acreage audience.
- Third-party scripts: GTM, GA4, Google Ads, CallRail, Meta pixel, reCAPTCHA and an OpenAI pixel (`bzr.openai.com`). Confirm the OpenAI one is intentional (ChatGPT ads conversion tracking?) and covered by the privacy policy. Sitewide.

## Priority fix list

**Critical (do first)**
1. Raise uniqueness to 60%+ per page (section 5, items 1–3). Needs Sean's local jobs.
2. Consolidate LocalBusiness schema and remove the pool phone number from it (sitewide).
3. FAQ schema: match the visible FAQ (switch to the accordion auto-schema).

**Important**
4. Link the city names in the homepage "Our Service Areas" section; add links from Services, About, older city pages and both blogs.
5. Pitt Meadows in MR & PM headings; Coquitlam title/first H2 lead with septic.
6. Alt text on top 3 images; a city-specific photo per page; compress to WebP.
7. Mobile hero: smaller H1, CTA above the fold.
8. Align the pumping interval to 2–5 years and link the blog.

**Quick wins (under 30 minutes total)**
9. "andVac" typo (×3), testimonial H3s to `<p>`, title-case FAQ H2.
10. `/contact-us` to `/contact-us/` on hero buttons.
11. MR & PM meta description: add "visual inspection".
12. Set `og:image` per page.
13. Sitewide: remove `user-scalable=0` from the viewport.

**Confirm with Sean before writing:** tank locating service, "staged trucks", "every week" claims, and whether he can send one job photo + story per city.

## What to measure

Re-check GSC 28 days after changes for: impressions per page, "septic tank pumping langley" average position (now ~10, volatile), and whether the cross-city query overlap (MR & PM ranking for Coquitlam terms) disappears. No ranking outcome is guaranteed; these are the signals to watch.
