# Review: Sean's new city pages and blog (2026-12-10)

> Internal: for Andrew. The email draft at the bottom is client-facing and ready to send (Andrew sends it; nothing has been sent).
> Reviewed live on 2026-12-10 through browser fetch of the rendered pages, the wp-clearset MCP, GSC URL Inspection and Google Ads Keyword Planner (CA). Semrush API units are exhausted, so keyword volumes come from Keyword Planner.

## What was reviewed

| Page | URL | ID | Words |
|---|---|---|---|
| Langley | /septic-tank-service-langley/ | 2329 | ~1,320 |
| Maple Ridge & Pitt Meadows | /septic-tank-service-maple-ridge-pitt-meadows/ | 2330 | ~1,285 |
| Coquitlam | /septic-tank-service-coquitlam/ | 2331 | ~1,245 |
| Blog: How Often Should You Pump Your Septic Tank? | /blog/how-often-pump-septic-tank-bc/ | post 2373 | ~1,600 |

**Authorship not confirmed (corrected 2026-12-10):** Andrew's #clearset message of 2026-12-03 announced both posts together as "First two blogs are live for Clearset", and "How often" was topic #1 on our November topic list. So the "blog Sean wrote" may be the vacuum truck post (his draft, revised by us), and "How often" may be ours. Check with Andrew before crediting Sean with post 2373; the email draft below credits him and must be adjusted if not.

All four URLs are **indexed** (GSC, last crawled 2026-12-07 to 12-09) with no rich result errors.

## Verdict

These are strong first drafts, honestly better than most agency drafts. Sean knows the work, the neighbourhoods and the customers, and it shows. He also followed the client rules without being told (free *visual* inspection, non-potable water, "based in Port Coquitlam, serving X").

What's missing is the part that needs data and tools he doesn't have: duplicate-content control, keyword targeting, schema that agrees with itself, and consistency with the rest of the site. That's exactly the case for "keep writing first drafts, let us do the optimization pass".

## What Sean did well

- **Real local detail.** Burke Mountain new builds, Maillardville stratas, Austin Ave restaurants, Glen Valley and Campbell Valley acreages, Whonnock/Ruskin septic, Pitt Meadows farm holding tanks. You can't fake this, and it's what separates a city page from a doorway page.
- **Broader angle on Coquitlam.** He covered hydrovac, catch basins and grease traps as well as septic, which suits the city. (Early GSC data shows septic queries still drive its rankings, so septic should stay up front: see item 7.)
- **Rules followed.** "Free visual inspection and filter cleaning" wording (per the 2026-12-04 scrum), "non-potable" on water delivery, no prices, no Alberta, real photos.
- **Structure.** Title tags and meta descriptions written, 5 FAQs per page, Service + FAQPage schema with neighbourhoods in `areaServed`, links to every service and every city page.
- **The blog is excellent.** Quick answer up top (great for AI answers), cites HealthLink BC and the FVRD, uses the 2–5 year range (our rule: there is no BC-mandated interval), and draws the line between an Authorized Person/ROWP doing inspections and Clearset doing the pumping ("That's our job"). Real photos with descriptive alt text, FAQ accordion, 5 internal links. It targets the biggest informational cluster we found: "how often should a septic tank be pumped" (210/mo CA) + "how often to pump septic tank" (210/mo CA), both low competition, both trending up through October.

## What we'd optimize, and why

### High priority

1. **Duplicate content across city pages (doorway-page risk).** Only about a third of each page is unique: roughly two-thirds is word-for-word shared with the other new city pages (measured; see audit-new-city-pages-2026-12-10.md): the 9 service cards (~430 words), the "5 Signs" list, the "how often depends on" list and the contact boilerplate. With 10 city pages now, Google can treat near-identical pages as doorway pages and rank none of them. Fix: shorten the shared service cards to a one-line link grid, rewrite the "5 Signs" per city (Langley: farm/acreage signs; Coquitlam: strata catch basin signs) and add one real local job per page (Sean's best asset).
2. **Blog promises a service Clearset doesn't offer.** "If the field itself is struggling, our **leach field repair** and septic system maintenance services can help." Client rule: no septic or drain field repairs; they do rejuvenation and refer repairs out. Change to "our leach field rejuvenation and septic system maintenance services can help". (Same issue still open on the homepage H3, CLIENT.md open item.)
3. **Pumping interval contradicts across the site.** Blog says 2–5 years (HealthLink BC, our rule). All three city pages say "every 2 to 3 years". Pick one. Recommendation: "every 2 to 5 years depending on tank size and household, per HealthLink BC", and link to the blog from each city page (it's also the natural internal link the blog needs).
4. **FAQ schema doesn't match the page.** Each page's FAQPage schema includes "What is included with a septic pump-out?", but that question isn't visible on the page. Google's guidelines require structured data to match visible content. Fix: add the question to the visible FAQ or drop it from the schema.

### Medium priority

5. **Two conflicting LocalBusiness entities per page.** A sitewide schema block (not Sean's) declares LocalBusiness with phone **(778) 907-9875**, a CallRail pool number. That breaks the phone rule (only 825-1032 in source). Sean's page schema declares a second LocalBusiness with 825-1032. Fix on our side: one LocalBusiness with a single `@id` and 825-1032; the city pages reference it. This is a TP fix, not Sean's.
6. **Maple Ridge & Pitt Meadows underweights Pitt Meadows.** H2s, the contact heading and one FAQ name only Maple Ridge ("Do You Need Septic Pumping in Maple Ridge?", "5 Signs Your Maple Ridge Property…", "Contact Clearset … in Maple Ridge!"). Pitt Meadows is one of the 4 tracked Semrush location campaigns, so it needs equal billing in at least the H2s.
7. **Coquitlam: keep septic up front.** GSC (first 14 days) shows the page ranking for septic queries ("septic tank service near me" pos 6.5, "coquitlam septic tank cleaning" pos 7), so the "Coquitlam is all sewer" assumption is wrong. Lead the title and first H2 with septic, keep hydrovac/catch basins as the second focus, and make the "5 Signs" list cover both. See the audit file.
8. **Images with no alt text.** The top 3 images on each page have empty alt text, and the same hero photo (Clearset-septic-tank-service.jpg) is on every city page. Add alt text; use a city-specific job photo where one exists.

### Quick fixes (5 minutes)

9. H2 typo on all 3 pages: "Read Reviews from Our Septic **andVac** Truck Clients", which needs a space.
10. Two static testimonial H3s ("Highly, highly recommend", "These guys were awesome") repeat on every city page: make them `<p>` or swap per city.

## Keyword reality check (Google Ads Keyword Planner, Canada, pulled 2026-12-10)

| Keyword | Avg monthly searches |
|---|---|
| septic tank pumping langley | 50 |
| septic tank cleaning langley | 30 |
| septic pumping langley | 10 |
| septic tank cleaning coquitlam | 10 |
| septic pumping / tank pumping maple ridge, pitt meadows, coquitlam | below Keyword Planner's reporting threshold |
| how often should a septic tank be pumped | 210 |
| how often to pump septic tank | 210 |

Takeaway: Langley is the one city page with real search demand; Maple Ridge, Pitt Meadows and Coquitlam are mostly captured by "near me" and map-pack searches, so those pages earn their keep through local relevance and conversions rather than exact-match volume.

## Internal-only flags for Andrew (not for Sean)

- **The Langley page now competes with septictankcleaninglangleybc.ca**, the lead-gen site Clearset also pays for (CLIENT.md, 2026-01-21). Worth a heads-up: two of their own properties chasing the same 50 searches/month.
- **We had Coquitlam and Pitt Meadows drafts ready since 2026-09-04** that were never published. Sean built his own. Our drafts can be retired; Sean's local detail is better, but the optimization points above still apply.
- **Approval question:** do we make the fixes ourselves (items 1–10, about 2–3 hours including rewrites), or send Sean the list? Recommendation: we do 2–10, and Sean supplies one real job story per city for item 1.

---

## Email draft (Andrew to Sean)

**Subject:** Re: Website updates: done, plus notes on your new pages

Hi Sean,

Quick update on your list, plus some notes on the new pages.

**1. Review heading:** Done. The reviews section is a shared block, so the fix now shows on all 11 pages that use it, including the three new city pages.

**2. City page typos and photos:** Done. We fixed the typos (including "Maintance") on the Services page and the Port Moody, Richmond, Burnaby, Surrey and Port Coquitlam pages, and swapped the old stock photos for your real job photos on Port Moody, Richmond, Burnaby, Surrey and Port Coquitlam, with matching alt text. The Services page still has two stock cards; we'll swap those next.

**3. Inspection wording:** Noted. Everything we write uses "free visual inspection and filter cleaning with every pump-out", never "septic inspection".

**4. Your new pages and blog**

First, thank you. Langley, Maple Ridge & Pitt Meadows, Coquitlam and the "How Often Should You Pump Your Septic Tank?" blog are genuinely good first drafts. The local detail (Burke Mountain builds, Glen Valley acreages, Pitt Meadows farm tanks) is the stuff we can't make up, and the blog's line between inspections and pumping is spot on. All four pages are already indexed by Google.

Here's what our optimization pass adds on top, and why it matters:

- **Duplicate content.** About two-thirds of each new city page is the same wording as the other city pages (the service cards and the "5 signs" list). With 10 city pages, Google may treat them as copies and rank fewer of them. We'll trim the shared parts and make each page more unique.
- **One promise we need to change.** The blog mentions "leach field repair". Since repairs get referred out, we'll change that to "rejuvenation".
- **Consistent numbers.** The blog says 2–5 years between pump-outs (HealthLink BC's guidance); the city pages say 2–3. We'll line them up and link the city pages to the blog.
- **Behind-the-scenes code.** The schema (the code that tells Google and AI tools who you are) has a few conflicts, including an old tracking phone number. We'll clean that up.
- **Pitt Meadows deserves its own headings,** and on Coquitlam we'll keep septic up front (that's what people there are already finding it for in Google) while building out the hydrovac and catch basin side.
- **Small stuff:** image descriptions for Google, and an "andVac" typo in the reviews heading.

None of this is a knock on the writing. It's the part that needs search data and testing tools, which is what you've got us for.

So please keep the first drafts coming. They speed things up a lot. Best workflow from here: you write it, send it over (or save it as a draft rather than publishing), and we'll do the optimization pass and get it live, usually within a few days. And if you have a real job story from each of those three cities (a tricky acreage pump-out in Langley, a strata catch basin in Coquitlam), send it our way. That's the single best thing we can add to those pages.

Thanks again, Sean. Nice work.

Andrew

---

## Blog review: both live posts (fact-check standard, `memory/blog-fact-check-standard.md`)

Run 2026-12-10 on the two live blogs. Both are live (HTTP 200, logged out), indexed, and in the "Septic Tank Pumping & Maintenance" category.

### Post 2373: How Often Should You Pump Your Septic Tank? (Dec 2)

**Target keyword:** how often should a septic tank be pumped (210/mo CA) + how often to pump septic tank (210/mo CA). **Intent:** informational. **Early GSC (Nov 30–Dec 10):** 7 impressions, 0 clicks; "how often should you pump out septic tank" pos 6, "septic pumping" pos 2.

**Source check**
| Claim | Source | Result |
|---|---|---|
| Tanks usually need servicing every 2–5 years | HealthLink BC File 21 | Supported ("usually every 2 to 5 years"). Page blocks automated readers (403); confirmed via search index copy of the March 2025 PDF. |
| Don't install a garburator unless system capacity is increased | HealthLink BC | Supported (same route) |
| Pump at one-third full of solids; check solids yearly | FVRD Septic Sense brochure | Supported, read in full ("pumped out when the tank is 1/3 full of solids", "solid levels checked... annually") |
| Keep vehicles off the drain field; grass not deep roots | FVRD (not cited for this) | Supported. Could cite FVRD here too. |
| Keep the as-built drawing | FVRD (via Fraser Health) | Supported, but the post doesn't cite it |
| Pooling over the drain field: get advice from an Authorized Person | HealthLink BC | Not confirmed: couldn't read the exact passage. Confirm manually before relying on it. |
| "System maintenance must be carried out by an Authorized Person" (FAQ 5) | HealthLink / regulation | Overstated. The sources say only an AP may install or *repair*, and owners of post-2005 systems follow the maintenance plan. Soften to "maintenance plans and repairs are handled by an Authorized Person". |

**Rule / quality issues**
1. **"our leach field repair and septic system maintenance services can help"**: client rule, no repairs. Change "repair" to "rejuvenation". (High)
2. **H2 question repeated in the FAQ**: H2 "How Often Should a Septic Tank Be Pumped in BC?" and FAQ 1 "How often should a septic tank be pumped?" (standard rule 6). Swap FAQ 1 for a PAA question such as "How do I know my septic tank is full?" or "Should I pump my septic tank before winter?"
3. **"Have the sludge level checked"** appears 4 times without saying who does it. Does Clearset measure sludge depth on a visual inspection? Ask Andrew/Sean; if yes, say so (it's a selling point); if no, point to an Authorized Person.
4. **Interval mismatch** with the city pages (2–3 years): covered above.
5. **No links to the new city pages.** The intro and the closing section name Langley, Maple Ridge, Pitt Meadows, Coquitlam: link them.
6. **Title is 61 characters**: may truncate. Option: "How Often to Pump a Septic Tank in BC | Clearset" (48).
7. **Author shows as a Person named "Clearset"** in Article schema. Use Sean as the named author (real expertise) or an Organization author.

Passes: quick-answer intro, sources linked on first mention, real photos with descriptive alt text, FAQ is the last section, FAQ schema (generated live from the Divi accordion), meta description 143 characters, 5 working internal links, phone matches the rule, no prices, no potable water.

### Post 2347: How High Can a Vacuum Truck Really Lift? (Dec 1)

Sean's draft, revised by TP in November and approved by Sean. **Target keyword:** how high can a vacuum truck lift / how far can a vac truck reach. **Intent:** informational. **Early GSC:** 7 impressions; "how far can a vac truck reach" pos 6.8 (5 impressions). That query is in the FAQ, so the topic is landing.

**Source check**
| Claim | Source | Result |
|---|---|---|
| 14.7 psi at sea level; perfect vacuum holds ~33.9 ft of water | Honda Pump Theory (linked) | Supported (page blocks automated readers; confirmed via search index copy) |
| 29.92 inHg perfect vacuum | Not linked | Standard figure; fine unlinked |
| 20% heavier material tops out ~28 ft | Arithmetic (33.9 ÷ 1.2 = 28.3) | Correct |
| Realistic lift 20–25 ft | Not linked | Consistent with Pumps & Systems (~25 ft) and Engineering Toolbox (22 ft practical). Could link one. |
| **"Suction lift falls by roughly 2 feet for every 1,000 feet of elevation"** | "pump manufacturers", not linked | **Likely wrong.** NWCG (US wildland fire pump guidance) gives 1 ft per 1,000 ft; Engineering Toolbox is similar. Change to "roughly 1 foot" and link the source. |
| Pumps over 40 ft elevation; 3 inline pumps in series plus air injection | Client (Sean's own draft, Instagram reel 2026-11-09) | Client-confirmed; OK |

**Rule / quality issues**
1. **Altitude figure** (above). (High: it's the only number in the post that's off.)
2. **FAQ "What is the 34-foot rule for vacuum trucks?" repeats the H2** "The 34-Foot Rule…". Minor; could swap for "How deep can a vacuum truck pump from?".
3. **Only one city link** (Port Coquitlam), but the post names Port Moody, Anmore, Belcarra, Coquitlam, Pitt Meadows, Langley, Surrey, Maple Ridge. Link the city pages that exist.
4. **Link to the new "How often" post**, and vice versa (the How-often post already links here).
5. **Video has no title/caption** for accessibility; add a short caption.

Passes: no prices, no repair or inspection promises, phone correct, FAQ last with live FAQ schema, real photo with descriptive alt, meta description 139 characters, title 60 characters, all internal links load.

### Fix list for both blogs (about 45 minutes)
- [ ] 2373: "leach field repair" changed to "rejuvenation"
- [ ] 2373: soften FAQ 5 ("must be carried out by an Authorized Person")
- [ ] 2373: replace FAQ 1 (duplicate of H2) with a PAA question
- [ ] 2373: confirm the HealthLink "pooling water / Authorized Person" passage manually
- [ ] 2373: shorten title tag; link the city pages; decide on author
- [ ] 2347: altitude figure 2 ft changed to about 1 ft per 1,000 ft, with source link
- [ ] 2347: link the city pages named in the closing section; caption the video
- [ ] Both: cross-link
- [ ] Open question for Sean: does a Clearset pump-out include a sludge-depth reading?

Sources: [HealthLink BC File 21](https://www.healthlinkbc.ca/healthlinkbc-files/maintenance-and-operation-onsite-sewage-systems), [FVRD Septic Sense](https://www.fvrd.ca/assets/Services/Documents/Engineering~and~Community~Services/Septic%20Sense%20Brochure_web.pdf), [Honda Pump Theory](https://direct.powerequipment.honda.com/pumps/pump-theory), [NWCG Drafting Guidelines](https://nwcg.gov/book/export/html/32021), [Pumps & Systems: 10 factors affecting suction lift](https://www.pumpsandsystems.com/10-factors-affect-suction-lift), [Engineering Toolbox: suction head vs altitude](https://engineeringtoolbox.com/suction-head-altitude-d_1343.html).
