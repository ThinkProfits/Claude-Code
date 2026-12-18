# Internal notes: What Are Managed IT Services? (Adaptive, December 2026)

Not for the client doc. Draft: [../2026-12-what-are-managed-it-services.md](../2026-12-what-are-managed-it-services.md)

## Scope

**Scope line:** Informational explainer (content refresh) that defines managed IT services, compares it with break-fix, and sets out Adaptive's all-in pricing and inclusions (FAQ #1), what Adaptive doesn't handle (FAQ #2), who clients deal with (FAQ #3), and the 10-seat minimum and who it fits (FAQ #9), ending in a Vancouver/Burnaby/Fraser Valley section and six neutral FAQs.

**Masterlist row:** Adaptive | December 2026 | What Are Managed IT Services? What's Included, What It Costs and Who It Fits | Main: what are managed it services; secondary: managed it | REFRESH of /latest/what-are-managed-it-services/ | Not a video topic | GSC: 2,635 impressions, average position 26.5.

**Length:** about 1,970 words including the byline and FAQ (within the 1,200 to 2,000 cap).

**Title tag vs H1:** the H1 is the masterlist title (75 characters, too long for a title tag), so the title tag is a shortened version: "What Are Managed IT Services? Scope, Cost, Fit | Adaptive" (57). Rank Math title and H1 will differ on purpose.

## What changed vs the live post (Aug 26 2025, modified Sep 28 2026)

- **Kept:** URL/slug, byline, the plumbing (break-fix) and force-field (insurance) analogies, the "2013 technology" line, the link to the in-house cost post and the questions-to-ask post. All are Ian's own wording, lightly tightened.
- **Removed:**
  - "In Canada it typically runs between $100 and $250 per user." Uncited market figure, and the brief says no prices beyond Ian's FAQ.
  - "Microsoft or Google licensing." Now "Microsoft licensing" only (no Google Workspace, per Ian).
  - "Generally, it's businesses between 10 and 200 staff." Now 10 to 50 people, per FAQ #9.
  - "Onboarding usually takes about 30 days for a smaller client." Now about 90 days, per FAQ #4 and Ian's requested site-wide fix.
  - The co-managed "$35 per seat off" figure. It isn't in the FAQ doc, so the co-managed FAQ now has no price.
- **Added:**
  - Quick answer.
  - A full "what's included" list from FAQ #1: after-hours and weekends, site visits, projects (server replacement, moving off GoDaddy into your own M365 tenant), antivirus, patching, Huntress EDR, M365 backup, AI use policy and strategy from FAQ #6.
  - The three exclusions, including the Datto appliance at about $180 a month at cost.
  - No onboarding fee.
  - What a seat is (FAQ #10).
  - The "doesn't handle" list (FAQ #2).
  - The "who you deal with" section (FAQ #3).
  - A size-fit section (FAQ #9).
  - A Canadian Centre for Cyber Security source.
  - A local section with links to the four industry pages.
  - Six neutral FAQs with no links.
  - The CTA, now "Ask us a question" plus a tel: link.
- **Dropped from the old FAQ:** the "What happens when I phone in?" question, because it's now covered in the "Who You Deal With When You Call" H2.
- **Video embed:** the live post embeds "Why Most Small Businesses Should Switch to Managed IT" (5:27) and links the YouTube channel. The brief says this isn't a video topic, so the draft doesn't reference the video. Ask Andrew whether to keep the embed. It's Ian's own video, but its title uses "Small Businesses", which the brand guide avoids in copy.

## Image note

- Use real Adaptive photos only (office, team, technicians on site, founders). No AI-generated images and no generic stock of "hackers" (no fear-mongering, per Ian).
- Three placements are marked in the draft:
  - a support desk technician on a call
  - a technician at a client's network rack
  - Ian and Stefan at the Burnaby office
- If team photos aren't available, a screenshot of the pricing calculator works as an alternative for the cost section. Before using it, check that the calculator no longer shows Google Workspace.

## GBP post

> What are managed IT services, and what should the monthly fee actually cover? Our updated guide explains it in plain English: what a provider does, what's included in our $165 to $200 per user fee (after-hours work, site visits and projects included), what we don't handle, and who you'll talk to when you call. Read the guide, or ask us a question at 604-357-3456.

- **Button:** Learn more, linking to the post URL.
- **Price check:** the post states a price. Ian has to approve the price on GBP. The setup checklist says "no prices" on the GBP description. If he says no, remove the figure and use: "what's included in the monthly fee (after-hours work, site visits and projects included)".

## Social posts

Platforms: LinkedIn (company page confirmed in the live post's schema) and Facebook. The Facebook page URL is still `[NEEDS]` in citations-plan-2026-11.md, so confirm it's active. Instagram isn't confirmed for Adaptive, so the caption below is optional. No emoji, per the brand guide.

**LinkedIn:**
> "Is that all-in?" is the question I hear most from business owners shopping for managed IT. I've updated our plain-English guide to managed IT services: what's in the fee, what we don't handle (copiers, cameras, SAP), who picks up when you call, and the 10-seat minimum. [BLOG URL] #ManagedIT #ITSupport #BusinessOwners

**Facebook:**
> What are managed IT services, and what should the monthly fee include? Our refreshed guide covers what a provider does, what's in our fee, what isn't, and which businesses it fits. [BLOG URL] #ManagedIT

**Instagram (optional, only if Adaptive has an active account):**
> Managed IT, explained without the jargon: what's included, what it costs, and who you'll talk to when something breaks. Link in bio. #ManagedIT #ITSupport

## Implementation notes

- **Keep the URL.** Update the existing post (ID 1295), don't create a new one. Update the modified date, and the published date if Ian wants it to read as December 2026. No redirect needed.
- **Schema:**
  - FAQPage on the six FAQs, using the site's schema-aware accordion. Confirm the live page outputs it, per the fact-check standard #11.
  - Article/BlogPosting with Ian as author is already output by Rank Math. Check that dateModified updates.
- **Quick answer:** style it like the cyber insurance post (italic callout at the top).
- **Contact link:** "Ask us a question" links to https://www.beadaptive.ca/contact/. The cyber insurance post and the site buttons use the same link, but /contact/ isn't a WordPress page; it appears to resolve to or redirect to the homepage form. Check that it lands on a working form.
- **Phone link:** the tel: link uses +16043573456, which matches the cyber insurance post and the NAP phone (604-357-3456). Don't use Ian's direct lines.
- **Cannibalization:**
  - This post targets "what are managed it services" (informational). /managed-it-services-vancouver/ owns the local commercial terms, so the H1 and title stay national. Vancouver, Burnaby and the Fraser Valley appear only in the local section.
  - The pricing section overlaps /latest/how-much-does-an-msp-cost/ by design. It's kept short and links there for the detail.
  - The "managed it" secondary term isn't targeted by another post in post-sitemap.xml (checked against the 2026-12-02 overlap list).
- **Internal links (10 distinct, all checked through the WP REST API on 2026-12-18 as published):**
  - /managed-it-services-vancouver/
  - /tools/managed-it-pricing-calculator/ (linked twice)
  - /latest/how-much-does-an-msp-cost/
  - /latest/what-questions-should-you-ask-before-hiring-an-msp/
  - /latest/in-house-it-or-outsource/
  - /managed-it-for-legal/
  - /managed-it-for-accounting/
  - /managed-it-for-healthcare/
  - /managed-it-for-nonprofits/
  - /contact/
- **External link:** 1, to the Canadian Centre for Cyber Security's ITSAP.10.035. Open it in a new tab with rel="noopener noreferrer".
- **Price consistency on the site:**
  - FAQ #1 says a second location adds about $100 a month. /latest/how-much-does-an-msp-cost/ says each office beyond the first adds 5%. I left second-location pricing out of this post. Ian should pick one so the calculator, the cost post and the FAQ agree.
  - The nonprofits and LTC pages stay price-free. This post only links to them.
- **Approval:** Ian approves all new copy and any stated price (Client Overview). This is new copy with prices, so it needs Ian's sign-off before publishing. Run it past Andrew first.
- **After publishing:** check the public URL logged out, then post to GBP.
- **Review:** run the blog-review-prompt in a fresh chat before sending this to Andrew.

## [IAN TO CONFIRM]

1. **Price:** "$165 to $200 per user per month, as of December 2026", plus the Datto appliance at "about $180 a month" passed through at cost. Both are from FAQ #1. Confirm both are still current and OK to publish, and OK on GBP.
2. **37 seconds:** the post says "Our average response time is 37 seconds" (FAQ #3, phone context). The Vancouver page says "37 seconds average reply on the contact form" and the cyber insurance post says "a person from our team picks up in 37 seconds". Which is it: phone pickup, contact form reply, or both?
3. **87%:** "the support desk fixes about 87% of tickets without passing them on" (FAQ #3). The old post said "87% solved remotely". These are different claims, so confirm the FAQ wording.
4. **Team size:** "We're 26 people" (FAQ #9). Confirm it's still accurate.
5. **Planning and policy as an inclusion:** the post lists "strategy sessions with leadership, and writing your AI use policy" as part of the managed agreement (FAQ #6). Confirm strategy is included for every managed client.
6. **Co-managed:** the co-managed FAQ now gives no price. Is co-managed still offered, and should the $35-per-onsite-tech discount appear here?
7. **Site visits:** "Site visits anywhere in Greater Vancouver, including Abbotsford, are included" (FAQ #8). The post also says "Greater Vancouver and the Fraser Valley". Confirm the Fraser Valley wording beyond Abbotsford (for example Chilliwack).
8. **Second location:** about $100 a month (FAQ #1) or 5% (cost post)? This is left out of the post for now.
9. **Names:** mentioning Stefan Neuberg by name and the "basement in 2006" line (FAQ #3 and #11). Confirm Stefan is happy to be named.
10. **Video embed:** keep or remove the existing embed (see above).

## Sources checked (2026-12-18)

**Client and agency sources:**
- Ian's FAQ doc "Most Common Questions Callers/Clients Ask" (Drive, read in full): #1, #2, #3, #4, #6, #8, #9, #10, #11.
- clients/adaptive/CARD.md, andrew-instructions-verbatim.md (brand voice rules), blog-topics-2026-12-02.md, research-2026-11-17-initial.md.
- memory/blog-fact-check-standard.md, memory/client-facing-blog-drafts.md, The Man digest 2026-12-18 (approval rules).

**Live site (read through the WP REST API, because Cloudflare blocks direct HTML fetches):**
- /latest/what-are-managed-it-services/: the existing post and its current copy.
- /latest/cyber-insurance-requirements-in-canada-5-controls-insurers-check-and-how-to-answer-the-application-questionnaire/: the style model (quick answer, local section, CTA format, FAQ style).
- /managed-it-services-vancouver/
- /latest/how-much-does-an-msp-cost/
- /tools/managed-it-pricing-calculator/: the URL is confirmed from the live post links and the REST API.

**External source:**
- Canadian Centre for Cyber Security, ITSAP.10.035, "Top measures to enhance cyber security for small and medium organizations" (February 2024). The page lists the incident response plan, patching, strong authentication, and backup and encryption as the first four measures, which matches the sentence in the post.

**Not available:**
- The brand guide PDF (Shared drive > Adaptive) wasn't opened. The rules applied are the ones quoted in the Client Overview.
- Semrush wasn't used.
