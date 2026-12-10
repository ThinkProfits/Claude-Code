# Slack draft: fix list for Sean's new pages (to Andrew, #clearset)

- Channel: #clearset (C04BXUMV0ES). Post as a reply in the thread where Andrew asked for findings ("Shoot me your findings/thoughts here…").
- Source files: `fix-list-for-andrew-2026-12-10.md` (full list), `audit-new-city-pages-2026-12-10.md`, `review-sean-new-pages-and-blog-2026-12-10.md`.
- **Not posted. Needs Francis's OK before posting.**

---

Hi sir @Andrew Silbernagel, here's the full review of Sean's new pages, plus the blogs. I haven't changed anything on the site, so you can decide what goes to Sean.

_Already done from Sean's email_
• *Item 1, review heading:* fixed. It's a global Divi section, so it now shows on all 11 pages, including his 3 new ones.
• *Item 2, typos and stock photos:* typos fixed on Services, Port Moody, Richmond, Burnaby, Surrey and Port Coquitlam ("Maintance" included). 9 stock card photos swapped for real job photos, with alt text, on 5 city pages. The Services page still has 2 stock cards.
• *Item 3, inspection wording:* noted. We use "free visual inspection and filter cleaning with every pump-out".

_Overall_
Honestly good first drafts. Real neighbourhoods (Burke Mountain, Glen Valley, Whonnock, Pitt Meadows farm tanks), the client rules followed without being told, and all 3 pages are already indexed. They score 6.2–6.7/10. The gap is the stuff that needs data and tools, which makes a good case for him writing first drafts and us doing the optimization pass.

_Early numbers (first 14 days, GSC)_
• Langley: "septic tank pumping langley" around position 10. That's the only one of the 3 cities with real search volume (50/mo + 30/mo for "septic tank cleaning langley").
• Maple Ridge & Pitt Meadows: Pitt Meadows queries at positions 3–5, Maple Ridge at 8–12.
• Coquitlam: its best rankings are *septic* queries ("septic tank service near me" 6.5), so septic should stay up front there.

_Critical_
1. *Duplicate content.* Only 34–37% of each page is unique; about two-thirds is word-for-word the same as the other new city pages (service cards, "5 signs" list, contact text). GSC already shows the Maple Ridge page appearing for Coquitlam searches. Fix: swap the 9 service cards for a short link grid, rewrite the "5 signs" per city, add one real local job per page.
2. *FAQ schema doesn't match the page.* It includes "What is included with a septic pump-out?", which isn't in the visible FAQ.
3. *Schema conflict, sitewide (our side):* two business entries on every page, one with CallRail pool number 907-9875. Needs consolidating to one entry with 825-1032.
4. *Blog says "leach field repair"* ("How often" post). Should be "rejuvenation", since repairs get referred out.

_Important_
• Pumping interval: city pages say every 2–3 years, the blog says 2–5 (HealthLink BC). Align to 2–5 and link the blog.
• Maple Ridge & Pitt Meadows: add Pitt Meadows to the headings (it's ranking better despite being left out). Title: "Septic Tank Service Maple Ridge & Pitt Meadows | Clearset".
• Coquitlam: title and first heading lead with septic tank cleaning, with hydrovac/catch basins second. The "5 signs" list should cover catch basins and grease traps too.
• Langley: add "septic tank cleaning langley" to the page.
• Internal links: the homepage "Our Service Areas" section lists the cities as plain text with no links. The older city pages, Services, About and both blogs don't link to the new pages either.
• Images: top 3 images on each page have no alt text, all 3 pages use the same main photo, and files are 300–450 KB (should be WebP, ~150 KB).
• Mobile: the hero is about 1,300 px tall on a phone, so the contact button is two screens down.
• "How often" blog: soften the "must be carried out by an Authorized Person" FAQ answer, replace FAQ 1 (it repeats a heading), and link the city pages.
• Vacuum truck blog: the altitude figure should be about 1 ft per 1,000 ft, not 2 (we missed that in our November revision). Also link the city pages it names.

_Quick wins_
• "Septic andVac" typo in the reviews heading on all 3 pages.
• Testimonial snippets marked up as headings.
• `/contact-us` links without the trailing slash.
• Share images show the logo.
• Maple Ridge & Pitt Meadows meta description dropped "visual inspection".
• Sitewide: the viewport tag blocks pinch-zoom on phones.

_Questions for Sean_
1. Local job stories. Instagram only tags Port Coquitlam and Anmore, so none fit these 3 pages yet. Were any of his "Lower Mainland" posts (lift station callout, hydrovac under a building, filter pump-out, grease trap, hydrovac dig, catch basin) in Coquitlam, Langley, Maple Ridge or Pitt Meadows? If not, one photo plus two lines per city would do it.
2. Do they locate septic tanks/lids? ("septic locating langley" is already getting impressions.)
3. Does a pump-out include a sludge-depth reading? The "How often" blog tells people to get it checked yearly.
4. Are these accurate: "trucks staged across the Lower Mainland", "crews in Langley every week", "Highway 1 business parks"?
5. Is he OK being the named author on blogs?
6. Going forward, could he save new pages as drafts so we can do the optimization pass before they go live?

_Heads-up_
The Langley page now competes with septictankcleaninglangleybc.ca, the lead-gen site Clearset also pays for. It shows at #16 and #20 for "septic tank pumping langley".
Also checking: there's an OpenAI tracking pixel on the site (`bzr.openai.com`). Is that intentional?

I have the full audit with every item, where it goes and who should do it. Happy to turn it into a Google Doc if that's easier to share or work from.

---

## Notes for Francis (not part of the message)

1. **Blog authorship:** I first reviewed "How often" as Sean's blog, but Andrew's Dec 3 message announced both posts as "first two blogs", and "How often" was topic #1 on our list. The message above avoids crediting Sean with it. Confirm who wrote it before Andrew replies to Sean. If it's ours, the "leach field repair" and interval issues are our misses too.
2. **Not verified:** speed (PageSpeed quota used up; structural checks only) and one HealthLink BC passage (site blocks automated readers).
3. **Length:** this is long for Slack. Trim to the Critical and Questions sections plus a link to a Google Doc of the full list if you prefer.
