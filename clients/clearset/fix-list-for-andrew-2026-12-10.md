# Clearset: full fix list for Andrew (2026-12-10)

> Internal. Consolidated from the city-page audit (`audit-new-city-pages-2026-12-10.md`), the page/blog review (`review-sean-new-pages-and-blog-2026-12-10.md`) and the blog fact-check. **No fixes have been made.** Andrew drafts the reply to Sean; the email draft in the review file is optional reference only.
> Pages: Langley (/septic-tank-service-langley/, ID 2329), Maple Ridge & Pitt Meadows (/septic-tank-service-maple-ridge-pitt-meadows/, ID 2330), Coquitlam (/septic-tank-service-coquitlam/, ID 2331). Blogs: "How Often Should You Pump Your Septic Tank?" (post 2373), "How High Can a Vacuum Truck Really Lift?" (post 2347).
> "Owner" = who is best placed to do it: **Sean** (needs his knowledge or photos), **TP** (technical/SEO), **Either**.

## A. All three city pages

| # | Priority | Fix | Where | Why | Owner |
|---|---|---|---|---|---|
| A1 | Critical | Raise unique content from 34–37% to 60%+ per page | Whole page | Two-thirds of each page is word-for-word the same as the other new city pages; Google may treat them as copies. GSC already shows the Maple Ridge & PM page appearing for Coquitlam searches. | TP + Sean |
| A2 | Critical | Replace the 9 identical service cards (~430 words) with a compact linked grid, one city-specific line each | "Choose the Vacuum Truck Services You Need…" section | Biggest single block of duplicate text, identical on all 10 city pages | TP |
| A3 | Critical | Add one real local job per page: photo, the problem, what Clearset did | New section after the intro | First-hand proof; the one thing that can't be copied. Langley: acreage hose run; MR & PM: farm holding tank; Coquitlam: strata catch basin or Burke Mountain hydrovac | Sean (story + photo), TP (write-up) |
| A4 | Critical | Rewrite the "5 Signs" list per city | "5 Signs Your [City] Property Needs Septic Service Now" | Bullets are identical on all three pages | TP |
| A5 | Critical | Make the FAQ schema match the visible FAQ: "What is included with a septic pump-out?" is in the schema but not on the page. Switch to the accordion auto-schema script the blogs use. | FAQ section / page JSON-LD | Google requires structured data to match visible content | TP |
| A6 | Important | Change "every 2 to 3 years" to "every 2 to 5 years (HealthLink BC)" and link the "How often" blog | "How often … depends on" paragraph | Contradicts the blog and our rule (no BC-mandated interval; use HealthLink's 2–5) | TP |
| A7 | Important | Add alt text to the top 3 images | Hero area + second section (Clearset-septic-tank-service.jpg ×2 and the second-section photo) | Currently `alt=""`; accessibility and image search | TP |
| A8 | Important | Use a different, city-relevant main photo per page | Hero/intro image | All three use the same Clearset-septic-tank-service.jpg | Sean (photos), TP |
| A9 | Important | Compress images to WebP, ≤150 KB | All content images | Current JPEGs are 300–450 KB | TP |
| A10 | Important | Preload the hero background image (or switch it to an `<img>` with high fetch priority) | Hero section | CSS background loads late, which slows the largest paint | TP |
| A11 | Important | Mobile hero: reduce H1 to ~34 px and move "Contact Us For a Free Consultation" above the intro box | Hero, mobile | Hero is 1,325 px tall on a phone; first CTA is two screens down | TP |
| A12 | Important | Link the "How high can a vacuum truck lift" blog | Langley and MR & PM, where long driveways/acreages are mentioned | Supports the claim; internal linking | TP |
| A13 | Quick win | Fix typo "Septic **andVac** Truck Clients" to "Septic and Vac Truck Clients" | Reviews H2 | Typo on all 3 pages | Either |
| A14 | Quick win | Change testimonial snippets "Highly, highly recommend" and "These guys were awesome" from H3 to paragraph text (or swap for city-specific reviews) | Reviews section | Not headings; repeat on every city page | TP |
| A15 | Quick win | Title-case "Frequently asked questions about our [City] services" | FAQ H2 | Match the other H2s | Either |
| A16 | Quick win | Change hero button links `/contact-us` to `/contact-us/` | Two hero buttons | Causes a redirect | Either |
| A17 | Quick win | Set a page-specific share image (`og:image`) in Yoast | Yoast social tab | Shares currently show the logo | Either |
| A18 | Quick win | Enlarge tap targets on the bottom city list | Bottom city links | 17 links under 24 px tall on mobile | TP |

## B. Page-specific

### Langley (2329)
| # | Priority | Fix | Why | Owner |
|---|---|---|---|---|
| B1 | Important | Work "septic tank cleaning langley" (30/mo) into one H2 or the intro | Second-biggest Langley term, not on the page | TP |
| B2 | Optional | Add a FAQ "Can you find my septic tank lid?" **only if Clearset locates tanks** | GSC shows "septic locating langley" at position 11 | Sean (confirm) |
| B3 | Note | The page now competes with septictankcleaninglangleybc.ca, the lead-gen site Clearset also pays for (it shows at #16 and #20 for "septic tank pumping langley") | Two Clearset-funded properties chasing the same ~50 searches/month | Andrew (client conversation) |

### Maple Ridge & Pitt Meadows (2330)
| # | Priority | Fix | Why | Owner |
|---|---|---|---|---|
| B4 | Important | Add Pitt Meadows to at least two of: "Do You Need Septic Pumping in Maple Ridge?", "5 Signs Your Maple Ridge Property…", "Contact Clearset … in Maple Ridge!", and the FAQ "How often should a Maple Ridge septic tank be pumped?" | Pitt Meadows already ranks better (positions 3–5) than Maple Ridge (8–12) despite being missing from headings; it's also a tracked Semrush market | TP |
| B5 | Important | Title: "Septic Tank Service Maple Ridge & Pitt Meadows \| Clearset" (57 chars) | GSC shows "septic tank service/cleaning + city" queries performing | TP |
| B6 | Quick win | Meta description: add "visual inspection" back: "Septic and holding tank pumping in Maple Ridge and Pitt Meadows. Free visual inspection and filter cleaning with every pump-out. (778) 825-1032." (151) | Drops the approved selling point | Either |

### Coquitlam (2331)
| # | Priority | Fix | Why | Owner |
|---|---|---|---|---|
| B7 | Important | Keep septic up front: title "Septic Tank Cleaning & Vac Truck Services Coquitlam \| Clearset" (60); first H2 "Septic Pumping, Hydrovac and Catch Basin Cleaning in Coquitlam" instead of "…Based Next Door in Port Coquitlam" | GSC: the page's best rankings are septic queries ("septic tank service near me" 6.5, "coquitlam septic tank cleaning" 7). "Vac truck coquitlam" has no measurable volume. | TP |
| B8 | Important | Make the "5 Signs" list cover catch basins, grease traps and septic (the intro promises all three; the list is septic/drain field only) | Internal contradiction | TP |
| B9 | Optional | Main photo: use a hydrovac or catch basin job photo instead of the septic-truck-at-home photo | Matches the page's broader angle | Sean (photo) |

## C. Blog: "How Often Should You Pump Your Septic Tank?" (post 2373)

| # | Priority | Fix | Why | Owner |
|---|---|---|---|---|
| C1 | Critical | "our **leach field repair** and septic system maintenance services can help" to "our leach field **rejuvenation** and septic system maintenance services" | Client rule: no repairs; they rejuvenate and refer repairs out | Either |
| C2 | Important | FAQ 5: soften "system maintenance must be carried out by an Authorized Person" to "maintenance plans and repairs are handled by an Authorized Person" | Sources (FVRD, HealthLink) say only an AP may install or repair; pumping is done by contractors (as the post itself says) | TP |
| C3 | Important | Replace FAQ 1 "How often should a septic tank be pumped?" (repeats the H2) with a People Also Ask question, e.g. "How do I know my septic tank is full?" | Our standard: never repeat a heading question in the FAQ | TP |
| C4 | Important | Confirm the HealthLink BC passage on pooling water / "get advice from an Authorized Person" by opening the page manually | HealthLink blocks automated readers; this one claim couldn't be verified | TP |
| C5 | Important | Clarify who does the "sludge level check" (mentioned 4 times) | If Clearset measures sludge depth, say so (selling point); if not, point to an Authorized Person | Sean (confirm) |
| C6 | Important | Link the city pages where cities are named (intro and closing section) | Internal links to the new pages | TP |
| C7 | Quick win | Shorten title (61 chars): "How Often to Pump a Septic Tank in BC \| Clearset" (48) | May truncate | Either |
| C8 | Optional | Author: show Sean as the named author (or an Organization) instead of a Person named "Clearset" | E-E-A-T | Andrew/Sean (decide) |
| C9 | Optional | Cite FVRD for the drain-field and as-built drawing tips | Both are supported by the FVRD brochure but uncited | TP |

## D. Blog: "How High Can a Vacuum Truck Really Lift?" (post 2347)

| # | Priority | Fix | Why | Owner |
|---|---|---|---|---|
| D1 | Important | "suction lift falls by roughly **2 feet** for every 1,000 feet of elevation" to "roughly **1 foot**", with a source link | NWCG and Engineering Toolbox give ~1 ft per 1,000 ft. (We let this through in our November revision.) | TP |
| D2 | Important | Link the city pages named in the closing section (Coquitlam, Port Moody, Pitt Meadows, Langley, Surrey, Maple Ridge) | Only Port Coquitlam is linked now | TP |
| D3 | Important | Cross-link with the "How often" post | Topic cluster | TP |
| D4 | Quick win | Add a caption/title to the video | Accessibility | Either |
| D5 | Optional | Swap FAQ "What is the 34-foot rule for vacuum trucks?" (near-repeat of an H2) for "How deep can a vacuum truck pump from?" | Our FAQ rule | TP |
| D6 | Optional | Link a source for the 20–25 ft real-world lift figure (Pumps & Systems or Engineering Toolbox) | Supported but uncited | TP |

## E. Sitewide (TP side, not Sean's)

| # | Priority | Fix | Why |
|---|---|---|---|
| E1 | Critical | Consolidate LocalBusiness schema: one entity, stable `@id`, phone (778) 825-1032. The sitewide block currently hard-codes CallRail pool number (778) 907-9875 and conflicts with each city page's own LocalBusiness. | Phone rule (Andrew, 2025-11-22 / 2026-11-10); conflicting entities |
| E2 | Important | Link the city names in the homepage "Our Service Areas" section (Langley, Coquitlam, Maple Ridge, Pitt Meadows, etc. are plain text) | Best single internal-link fix available |
| E3 | Important | Add links to the new city pages from Services, About and the older city pages (Surrey, Burnaby, Richmond, Port Moody, Port Coquitlam); none link to them in content now | Only the nav, footer and septic service page link in |
| E4 | Important | Remove `maximum-scale=1.0, user-scalable=0` from the viewport tag (Divi Theme Options) | Blocks pinch-zoom on phones; accessibility fail on every page |
| E5 | Check | Confirm the OpenAI tracking pixel (`bzr.openai.com`) is intentional and covered by the privacy policy | Unexpected third-party script, sitewide |
| E6 | Check | Run PageSpeed Insights (mobile) on the three pages in the PSI web UI | Today's API quota was exhausted; speed findings so far are structural only |
| E7 | Already open | Services page still has two stock photo cards (quick-and-professional, image-2) and a stock hero | From the Dec 9 fixes |
| E8 | Already open | Homepage H3 "Leach Field Repair" wording | Same no-repairs rule (CLIENT.md open item) |

## F. Questions to put to Sean

1. **Job story + photo per city (A1/A3), narrowed after an Instagram check (2026-12-10):** the 12 public posts (Oct 26 to Dec 7, 2026) name only **Port Coquitlam** (septic backup 11-18; catch basins 10-26, 12-02, 12-07) and **Anmore** (emergency septic reel 11-09). None are tagged Langley, Maple Ridge, Pitt Meadows or Coquitlam; the rest say "Lower Mainland". So the ask to Sean is shorter:
   - Where were these unlocated jobs? If any were in Coquitlam, Langley, Maple Ridge or Pitt Meadows, we can use them as-is: [lift station night callout 11-30](https://www.instagram.com/p/DgXy0tDkstV/), [hydrovac under a building 11-25](https://www.instagram.com/p/DgMa5JIEpFc/), [septic filter pump-out 11-23](https://www.instagram.com/p/DgFxKuIko7M/), [grease trap + floor drain 11-11](https://www.instagram.com/p/DfoXjzmk6oo/), [hydrovac utility dig 11-02](https://www.instagram.com/p/DfPsbuIgUHD/), [catch basin 11-16](https://www.instagram.com/p/DfzvaQ3E-Le/).
   - Otherwise, one photo plus two lines (where, what the problem was, what they did) from a recent job in each city. The older ~115 posts are behind Instagram's login, so Sean may already have some posted.
   - Don't attribute any post to a city without Sean confirming it. The Port Coquitlam and Anmore posts suit the Port Coquitlam page and a future Anmore/Belcarra page, not these three.
2. Does Clearset **locate septic tanks/lids**? (B2)
3. Does a pump-out include a **sludge-depth reading**? (C5)
4. Are these accurate: "vacuum trucks staged across the Lower Mainland", "our crews pump septic systems across Langley every week", "Highway 1 corridor business parks with catch basins and grease traps"?
5. Is he happy being the **named author** on blogs? (C8)
6. Going forward: save new pages/posts as **drafts** for our optimization pass before publishing?

## Already done (for Andrew's reply)

- Item 1 (review heading): fixed via the global Divi section; live on all 11 pages (2026-12-10).
- Item 2 (city page typos + stock photos): typos fixed on Services, Port Moody, Richmond, Burnaby, Surrey, Port Coquitlam; 9 stock card photos swapped for real job photos with alt text on 5 city pages.
- Item 3 (inspection wording): noted; "free visual inspection and filter cleaning" is the approved wording.
