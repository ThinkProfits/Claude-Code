# Slack draft: 2026-12-12 site fixes and open questions (to Andrew, #clearset)

- Channel: #clearset (C04BXUMV0ES). Post as a new message, or in the thread for Sean's 12-09 email if that's where Andrew is following Clear Set.
- Source files: `site-changes-2026-12-12-wp-fixes.md`, and the audit and the remaining-items note in `memory/from-the-man/merged/2026-12-12_*`.
- **Not posted. Needs Francis's OK before posting.**

---

Hi sir @Andrew Silbernagel, here's a Clear Set site update. Everything below is live and checked on the site. Questions for you and Sean are at the bottom.

_Done today_
• *Broken homepage links:* the 5 "Contact Us To Schedule" city links went to old `/services-areas/` URLs that 404. They now go to the live city pages. I also added 301 redirects for the old URLs and pointed the 3 old `/near/` redirects straight to their city pages.
• *Schema fixed on 22 pages:* the old business and FAQ code blocks had broken formatting, so Google was ignoring them. They now read cleanly on every page.
• *Typos and wrong copy:*
  – "Sevices" and "Servoces" are now "Services".
  – The Lift Stations page had a sentence pasted in from the grease trap page. It's removed.
  – "This factis" is now "This is".
  – The Richmond heading is cleaned up.
  – The IBC page said "clients across choose rental". It now says "clients across the Lower Mainland".
  – "RV's" is now "RVs" sitewide.
  – The pump chamber card had "need to regular inspection". It now says "need regular servicing", in line with the visual-inspection wording.
• *Small fixes:*
  – Langley no longer says "next door".
  – The Maple Ridge closing heading now includes Pitt Meadows.
  – 52 contact links now go straight to `/contact-us/`, so visitors skip an extra redirect.
  – The double space in the "Grease Trap Cleaning" menu item is gone.
  – The blog page now has a meta description.

_Noindex alert (your item 2)_
• Nothing we want indexed is excluded. I checked all 34 pages in the sitemap in Search Console's URL Inspection, including Langley, Maple Ridge & Pitt Meadows and Coquitlam. All 34 show "Submitted and indexed", and the 3 new pages were last crawled Dec 11. None of them has a noindex tag on the live site either.
• Sean's guess is most likely right. The alert would have come from the 3 new pages while they were password-protected until Dec 5, or from pages WordPress/Yoast hides on purpose (tag, author and attachment pages). Neither needs a fix. The API doesn't show which URLs the Dec 6 alert listed. If you want to confirm, they're under Pages › "Excluded by noindex tag" in Search Console.

_Sean's mobile bar (your item 4)_
• Left in place, with no changes. One conflict to flag: the bar's backup phone link is hard-coded to 907-9875. CallRail only swaps the main number (825-1032), so that pool number never gets swapped, and calls from it may be credited to the wrong visitor or ad. If you and Sean agree, we'd switch it to 825-1032 so CallRail handles it like the rest of the site. The bar's own tap-time number swap stays as is.
• Second conflict: the "SAVE 10%" badge the bar adds has no terms anywhere on the site (see question 2).
• The mobile headline and style tweaks don't clash with anything.

_Schema phone number (fixed)_
• A sitewide schema block in the page `<head>` (WPCode › Header & Footer) listed CallRail pool number 907-9875 as the business phone. CallRail can't swap numbers in schema, so Google was reading the pool number. It now lists the main number, 825-1032. I checked it on the homepage, Surrey and Services, and the block still reads cleanly. Sean's mobile bar wasn't touched.

_Questions for Sean_
1. *Prices.* 7 service pages show "starting at" prices:
   – Septic tank cleaning: $530
   – Portable toilets: $165/month
   – Hydrovac: $225/hr
   – Water hauling: $329
   – RV pumping: $130
   – Storm drains: $388
   – Grease trap: $317

   Are these current? The septic page also says pumping "typically ranges from $250 to $500", which clashes with the $530. It also has a typo, "$10,000 to $30,0000". Should we update the prices, or take them off?
2. *"SAVE 10% on your next service"* now shows under the consultation buttons on about 25 pages. Is that a live offer, and what are the terms (new customers only, expiry date, one per household)? Right now there are no terms anywhere on the site.
3. *Claims we can't back up:*
   – "Health Canada" regulations are mentioned on 6 pages. Septic rules in BC sit with the province and local health authorities, so this is likely inaccurate.
   – "#1 Choice" appears on Surrey, Port Moody and Richmond.
   – "100% satisfaction" appears on Port Coquitlam and About.
   – "Smallest carbon impact in the industry" appears on the grease trap and hydrovac pages.
   – Grease removal "exceeds $2 million in Metro Vancouver" has no source.

   Are we OK to soften or remove these, unless Sean has a source?
4. *"4 locations" / "dispatch locations"* (homepage and About): does Clear Set have more than the one address? If not, should we change it to "serving the Lower Mainland"?
5. *Founding year:* the site says "since 2013" in some places and "20+ years" in others. Which is right?
6. *Services:* can we keep the leach-field "repair" wording, the 12-month guarantee, and the dewatering and locating services? We understood repairs get referred out.
7. *Images:* 5 AI-generated images are on the IBC and Services pages. Does Sean have real photos to swap in?

_Heads-up_
• The septic tank cleaning page still has a Canada-wide table of pumping frequency by province, including Alberta and Newfoundland. Should we cut it to BC only?
