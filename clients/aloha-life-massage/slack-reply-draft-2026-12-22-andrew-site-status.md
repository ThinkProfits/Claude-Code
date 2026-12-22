# Slack reply draft: Aloha new-site status for Andrew (2026-12-22)

- Channel: #aloha-life-massage (C04DKPZSRUH), reply in thread 1797901159.132709
- Andrew asked two things: the status of the Lovable site, and whether we can use what we learned from Geraldine's two sites.
- **Not posted. Needs Francis's OK.**

---

Hi Andrew, here's where the Aloha site stands.

*Status:* The pages are built, but the site isn't ready to launch and isn't published. The newest fixes (Dec 22) are in a Lovable draft that still needs review before we merge it.

*What's been done*
• Apr 28 to May 2: first build, including the homepage, services, About/team, VIP, Retreats, careers and blog layout
• July: old branding and contact details removed, and local area pages added (9 remain after we dropped the areas Dani doesn't serve)
• September: unique titles, descriptions, social tags and schema on every page, plus a sitemap
• October, mostly from Shawn's call: 7 massage pages and 4 facial pages, prices matched to Acuity with booking links, a What to Expect page, new menu, footer and logo, and couples massage removed
• November: full SEO audit, keyword research, a redirect map for about 45 current URLs, and fixes to wording, titles, schema and internal links
• December (in the draft, not merged): GTM with booking, phone and email click tracking, Contact and Privacy Policy pages, all 15 full blog posts with Dani's byline, and the 4 non-working forms replaced with email and call buttons

*What's left before launch*
• Make page content readable to Google without JavaScript
• Review and merge the December draft, and confirm clicks show up in GA4
• Decide whether email and call buttons are enough, or if we want real forms
• Set up the domain and 301 redirects
• Edit blog lines that mention couples or evening appointments, which Dani doesn't offer
• Finalize waxing prices and retreat dates, and replace the sunset hero photo

*What we can reuse from Geraldine's sites*
• Page setup: her sites send full page content to Google, with working redirects and 404s. I'd like to scope moving Aloha to the same setup first, since it affects most of the technical list.
• Forms: reuse her email setup, Slack alerts and weekly form summary if we go with real forms, then test each one before launch
• Tracking: hers was added around launch. Aloha's is already in the draft, so we can test it beforehand.
• Indexing: Google picked up a "noindex" tag on the Estate Options homepage at launch. We'll check for that on launch day, then submit the sitemap and request indexing for the key pages.
• Blog: reuse her blog structure, where each new post is one file and the sitemap updates itself

Apart from the tracking draft, these are planned for Aloha, not built yet.

*What we need:* Shawn's and Dani's decisions on the domain/business name, hosting, couples wording, waxing and retreats, plus daytime photos and facial details from Dani. I have the decision list ready for Shawn.

---

## Notes for Francis (not part of the reply)

1. **Hours:** no logged total found in Slack or the repo. Teamwork (project 1133313) wasn't checked because we have no access to it from here. Andrew didn't ask for a number, so the reply doesn't mention one.
2. **Shawn's list:** `shawn-decisions-draft-2026-11-26.md` is marked not sent and no trace of it was found in Slack. If you did send it, change the last line.
3. **Who did what:** Lovable's history doesn't name the editor, and CLIENT.md credits Shawn with the original build. The reply says what was done, not who did it.
4. **Channel:** if Dani can read this channel, consider sending it to Andrew by DM, since it names another client.

## Other Aloha work, May to December (not in the reply)

- Prenatal/babymoon and scuba blogs: approved by Andrew Jun 23; author, category and Quick Answer edits confirmed done Aug 6
- Jul 3: reviewed Shawn's meeting notes with Dani
- Early September: tested the Make.com blog automation on Aloha (reported to Andrew Sep 9)
- Monthly reports: September and October reviews acknowledged Oct 21; November skipped; December reply drafted, not posted
- Dec 18-19: PHP check, live site on 8.5.14; staging still on 8.2

## Sources

- Aloha: Lovable edit history (project f52a47a4) and requests read 2026-12-22, including draft `drft_01maf3e1bdf5vvd9gasn045z9c`, `new-site-seo-audit-2026-11-25.md`
- Geraldine: both live sites checked 2026-12-22 (titles and H1s in the served HTML, 301s and GTM on both; an unknown URL returns a real 404 on both). Estate Options package.json shows TanStack Start; its edit history shows forms, email, Slack alerts and tracking set up Nov 18-20 (Pacific). The noindex finding is from `../estate-options/report-baseline-2026-11.md`.
