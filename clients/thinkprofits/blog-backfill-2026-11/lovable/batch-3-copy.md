=============== POST: 06-google-ads-ga4-crm-leads.md ===============

**Title tag:** Google Ads vs GA4 Conversions: Why Your Lead Counts Differ (58 characters)

**Meta description:** Google Ads vs GA4 conversions rarely match your CRM. See the settings behind each gap, which number to trust for what, and a monthly routine to reconcile them. (159 characters)

**Slug:** `/digital-news/google-ads-ga4-crm-leads/`

**Primary keyword:** google ads vs ga4 conversions

**Secondary keywords:** google ads conversion tracking, ga4 key events, google ads attribution model, data-driven attribution, import ga4 conversions to google ads, google ads conversion tracking ga4, offline conversion tracking google ads, enhanced conversions for leads, crm lead tracking

**Search intent:** Informational and diagnostic. A business owner or in-house marketer sees different form lead totals in Google Ads, GA4 and their CRM and wants to know which causes are normal, which are errors, and how to reconcile the three.

**Category:** Analytics

---

# Why Google Ads, GA4 and Your CRM Disagree on Form Leads

> **Quick answer:** Google Ads vs GA4 conversions almost never match, and neither will match your CRM, because each system counts a different thing on a different date with different rules. Learn which setting causes each gap, remove the genuine errors (duplicate tags, spam, missing imports) and reconcile the three on a fixed monthly routine.

[IMAGE: ThinkProfits branded placeholder | alt: Google Ads, GA4 and CRM lead counts compared side by side in a monthly report | file: /images/blog/wp/tp-branded-placeholder.jpg]

Here is a version of a month-end report we see often: Google Ads says 48 form leads, GA4 says 41, the CRM has 33 new contacts, and the sales team says only 20 of them were real enquiries. Someone asks which number is right.

All three can be accurate. Google Ads, GA4 and a CRM are answering different questions, and most of the gap between Google Ads vs GA4 conversions comes from settings rather than broken tracking. This guide explains the settings that move each number, what the CRM adds on top, and the monthly routine we use in our [PPC advertising](/ppc-advertising/) work to tell normal differences from real errors. It draws on current Google Ads Help and Analytics Help documentation. The example numbers above are illustrative, not client data.

## Each system is answering a different question

Before comparing totals, be clear about what each tool is built to count. Google's own Analytics Help page on [conversions vs key events](https://support.google.com/analytics/answer/13965727?hl=en) describes conversions as built for advertising measurement, while key events are built for analysing traffic and user behaviour on your site.

| System | The question it answers | What it usually counts for a form lead |
|---|---|---|
| Google Ads | Which ad interactions led to a conversion? | Conversions it can tie to an ad click (or view), including modelled ones |
| GA4 | What did visitors do, and which channel gets credit? | Key events from every channel, credited by your attribution settings |
| CRM | Which people became real leads and customers? | Contact records, usually after deduplication and some manual cleanup |

## The settings that move Google Ads vs GA4 conversions

Most of the gap comes from five settings. The first two usually explain the biggest swings.

### Attribution and creditable channels

Data-driven attribution is now the default for most conversion actions in Google Ads, and Google has retired the old first click, linear, time decay and position-based models. The model is not the main difference, though. GA4's own reports default to crediting paid and organic channels, so a form lead can be credited to organic search, email or a direct visit. Google Ads reports conversions it can connect to an ad interaction, so a person who clicked an ad on Monday and came back through organic search on Thursday can show as a Google Ads conversion and an organic key event at the same time.

### Conversion date

Google Ads reports the Conversions column by the time of the ad click, not the time of the conversion. GA4 records the key event when it happens. A click on March 28 that converts on April 3 counts in March in Google Ads and in April in GA4. Google Ads also offers "by conv. time" columns, which are the better choice when you compare against GA4 or your CRM.

### Counting method

Google's [conversion counting guidance](https://support.google.com/google-ads/answer/3438531) recommends counting "One" conversion per ad click for leads, and our [primary vs secondary conversions checklist](/digital-news/primary-vs-secondary-conversions-google-ads/) covers how to set it. The cross-tool problem is that GA4 key events count "Once per event" by default, so a visitor who submits the same form twice is two key events. With Google Ads on "One" and GA4 on its default, a repeat submission inflates GA4 and not Google Ads.

### Conversion windows

A new Google Ads conversion action uses a 30-day click-through window unless you change it, and the window can be set as long as 90 days. GA4's key event lookback window defaults to 90 days for most key events, with 30 and 60 days as options. For service businesses with long decision cycles, our guide to [GA4 custom conversion windows](/digital-news/ga4-custom-conversion-windows-long-sales-cycles/) covers how to choose them.

### Modelled and view-through conversions

Google Ads reports both modelled and observed conversions in the Conversions column. It models conversions it cannot observe directly, for example when browsers limit cookies, when consent is declined, or when the click and the form happen on different devices. View-through conversions appear in All conv., not in Conversions. GA4 does not show Google Ads conversions in its standard Reports or Explore sections, so neither appears in the key event totals you are comparing.

## Why the CRM number is different again

The CRM is closest to reality, and also the easiest to break. It sees people, not events.

- **Spam and junk submissions:** bots and sales pitches fire the same thank-you event as a real enquiry, so they count in Google Ads and GA4. They only get removed in the CRM, and only if someone marks them.
- **Duplicates and repeat contacts:** the CRM usually merges a returning customer into an existing record. Both analytics tools may count that same person as a new conversion.
- **Leads that never touched the form:** phone calls, walk-ins and email enquiries land in the CRM with no web event at all. They lower the gap in one direction while spam raises it in the other.
- **Date logic:** CRM records are dated when they are created or imported, which can be hours or days after the form, and is never the ad click date.
- **Source fields:** if hidden UTM or click ID fields are not captured on the form, the CRM cannot say which leads came from ads. Our post on [UTM parameters in local SEO reporting](/digital-news/utm-parameters-canonicals-local-seo-reporting/) explains the tagging side.

Feeding CRM quality signals back into Google Ads is a separate build, covered in our [Google Ads lead quality loop](/digital-news/google-ads-lead-quality-loop/) guide.

## A monthly reconciliation routine

Reconciling once a month, on a closed period, gives you a stable comparison without chasing daily noise. This is the routine we use.

1. **Close the period first.** Wait at least a week after month end before comparing, so late conversions inside the window have time to arrive. Pull Google Ads using the "by conv. time" columns so the dates line up with GA4 and the CRM.
2. **List the tracked actions in each tool.** Write down every Google Ads conversion action and GA4 key event that represents a form lead, with its counting method and window, so you know which settings explain the gap. If Google Ads itself is counting one lead twice, fix that first using the [primary vs secondary conversions checklist](/digital-news/primary-vs-secondary-conversions-google-ads/).
3. **Compare like with like.** In GA4, filter to Google Ads traffic before comparing against Google Ads. In the CRM, filter to leads with a paid search source or a captured click ID. Comparing GA4's all-channel total to Google Ads is a common reporting mistake.
4. **Clean the CRM side.** Mark spam, duplicates and test submissions, and note how many there were. That count is a finding in itself, because it tells you how much of the ad platform's number is noise.
5. **Record ratios as well as totals.** Track Google Ads to GA4 (paid) and GA4 (paid) to qualified CRM leads month over month. A stable ratio is normal. A sudden change usually means a tag, form or setting changed, and a [weekly Google Ads change log](/digital-news/weekly-google-ads-change-log/) is the fastest way to find which one.
6. **Write one line of explanation.** Each month's report should say what the gap was and why, in plain language. In our [digital marketing reporting](/digital-marketing-reporting/), this line sits next to the numbers so nobody relitigates it in the meeting.

## Which number to use for which decision

Use each system for the decision it was designed to support, and say so in the report.

- **Bidding and campaign optimization:** use Google Ads conversions, because Smart Bidding learns from them. Clean primary actions matter more here than matching GA4.
- **Channel mix and site behaviour:** use GA4, because it is the only one of the three that compares paid, organic, referral and email on the same rules.
- **Budget, cost per qualified lead and revenue:** use the CRM, because it is the only place where junk is removed and real outcomes are recorded.

The goal is a gap you can explain and that stays roughly stable from month to month. A tidy routine will not make the three numbers identical. Modelled conversions are estimates by design, and offline leads sit outside web analytics unless you import them. Profitability is a separate question; reconciliation only tells you whether your measurement is trustworthy enough to answer it.

## Frequently asked questions

### Why does Google Ads show more conversions than GA4?

Usually because Google Ads includes conversions GA4 does not see in its standard reports: modelled conversions, cross-device conversions and ad-assisted leads that GA4 credits to another channel. Dates also differ, since Google Ads reports by click time by default. Check for a duplicate conversion action before assuming any of these, because that is a frequent real error.

### Should I import GA4 key events into Google Ads or use the Google Ads tag?

Google supports both. The Google Ads tag measures directly in Google Ads, while imported GA4 key events keep both tools working from one event definition, which makes month-end comparisons easier to explain. Either way, only one of them should be primary for a given form.

### How big a gap between Google Ads and GA4 is normal?

Google does not publish a single acceptable range. In practice, we look for a gap that is explained by the settings above and stays roughly stable from month to month. A gap that jumps after a site change, a new form or a consent banner update is worth investigating that week.

### Why are there fewer leads in my CRM than in Google Ads?

The CRM removes what the ad platform cannot: spam, duplicates, test submissions and returning customers merged into existing records. Missing form integrations can also drop leads before they reach the CRM. Count the removed records during each reconciliation so you can see how much of the gap is noise and how much is lost data.

## Not sure which of your numbers to believe?

If your Google Ads, GA4 and CRM totals tell three different stories, we can walk through your conversion actions, key events and form setup with you and show where each gap comes from. Book a free 30-minute consultation and bring last month's numbers. There is no guarantee the totals will ever match exactly, but you should leave knowing which one to use for each decision.

**[Book My Free Consultation](/contact/)**


=============== POST: 07-internal-linking-qa-checklist.md ===============

**Title tag:** Internal Linking Checklist: Pre-Publish QA | ThinkProfits (57 characters)

**Meta description:** Use this internal linking checklist before a post goes live: orphan checks, anchor text, links to service pages and redirect clean-up, in about 15 minutes. (155 characters)

**Slug:** `/digital-news/internal-linking-qa-checklist/`

**Primary keyword:** internal linking checklist

**Secondary keywords:** internal linking, internal links SEO, orphan pages, anchor text SEO, broken internal links, internal link audit, internal linking best practices, SEO checklist

**Search intent:** Informational with a practical, do-it-now angle. The reader is a marketer, owner or writer who is about to publish a post and wants a short QA routine, not a full site audit.

**Category:** SEO

---

# Internal Linking Checklist: QA Before a Post Goes Live

[IMAGE: ThinkProfits branded hero placeholder | alt: Internal linking checklist for reviewing a blog post before it goes live | file: /images/blog/wp/tp-branded-placeholder.jpg]

> **Quick answer:** An internal linking checklist is a short QA pass you run before publishing. Confirm that existing pages link to the new post, that the post links to the service page it supports, that every anchor describes its destination, and that no link is broken or pointing at a redirect. On a typical post it takes us 10 to 15 minutes.

Most internal linking advice is written for site-wide audits. That work has its place, but the cheapest moment to get links right is just before a post goes live, while you still remember why you wrote it and nobody has shared the URL yet. This internal linking checklist is the pre-publish QA we run on blog posts for our own site and for client sites, whether they run on WordPress, Lovable or a headless setup. It covers links pointing into the new page, links out to the pages that bring in enquiries, anchor text, broken and redirecting links, and the difference between navigation links and links in the body copy. It will not guarantee rankings. It does make sure search engines and readers can find the post and leave it for somewhere useful.

## The pre-publish internal linking checklist

The whole routine fits in one table, and each row gets its own section below.

| Check | What a pass looks like | Common failure |
|---|---|---|
| Links in | At least two existing, related pages link to the new post in their body copy | Only the blog index and the sitemap point to it |
| Links out to service pages | The post links to the service page its topic supports | It links only to other blog posts, or to nothing |
| Anchor text | Each anchor describes the destination and makes sense read on its own | "Click here", "this post", or the same exact-match keyword every time |
| Status | Every internal link goes straight to a live page | Links to old URLs that redirect, or to a deleted post |
| Link format | Links are real `<a href>` elements in the rendered HTML | A button or div with a click handler and no URL |
| Placement | Links sit in sentences that explain why the reader would click | Everything piled into a list at the bottom |
| Repeats | No page linked more than twice from the same post | The same service page linked five times |

We keep this table in the publishing doc and tick it off for every post, because a check that lives in someone's head gets skipped on deadline week.

## Orphan check: give the new post links pointing in

A new post needs at least one link from another page on your site, and ideally a few from closely related content. Google's own [link best practices](https://developers.google.com/search/docs/crawling-indexing/links-crawlable) put it plainly: every page you care about should have a link from at least one other page on your site. A post with no internal links pointing at it (an orphan page) depends on the blog index, the XML sitemap and whatever gets shared on social.

The fix takes a few minutes if you do it before publishing:

1. **Find two to four related pages.** Search your own site for the post's main topic and pick older posts or service pages that a reader of those pages would genuinely want to read next. For this post, that meant our pieces on [sitemap hygiene during a rebuild](/digital-news/sitemap-hygiene-website-rebuild/) and [content consolidation](/digital-news/content-consolidation-without-traffic-loss/).
2. **Add a contextual link on each.** Edit a sentence on the older page so the link reads naturally, rather than bolting a "Related reading" line on the end, and note each edit in your publishing log.
3. **Confirm the post appears in its category listing.** This is a backup route in, not a replacement for body links.

Search Console's Links report shows which pages link to a given URL, but Google describes it as a sample of links it has already found, so it helps with older pages rather than a post going live today.

## Link out to the pages that bring in enquiries

Every blog post should link to at least one page where a reader can act on what they just read. For most service businesses that is a service page, and blog posts that only link to other blog posts send readers in circles.

Ask one question of each draft: if this reader decides they want help, which page should they land on? A post about map pack rankings should point to [local SEO](/seo-services/local-seo/). A post about technical clean-up belongs next to an [SEO audit](/seo-audit/). Our guide to [service pages, location pages and blog posts](/digital-news/service-page-location-page-blog-post/) covers how those three page types split the work, and the blog's job is usually to answer the question and hand off.

One link to the right service page, placed where the post mentions that service, beats three links stuffed into the closing paragraph. If a post has no natural service page to link to, either the topic is drifting from what you sell or you are missing a page.

## Anchor text that describes the destination

Anchor text should tell the reader, and Google, what is on the other side of the link. Google's guidance asks for anchor text that is descriptive, reasonably concise and relevant to both pages, and it calls out generic text like "click here" as unhelpful.

A quick test we use: read only the linked words, out of context. "Our [content writing services](/content-writing-services/)" passes. "Learn more here" fails, because "here" could be anything. Three habits keep anchors clean:

- **Describe, don't repeat.** Vary the wording naturally across the site rather than using one exact-match keyword for every link to a page, which reads as forced and edges toward the keyword stuffing that Google's spam policies prohibit.
- **Keep it short.** A few words is usually enough, since linking a whole sentence makes the destination harder to guess.
- **Match the promise.** If the anchor says "pricing", the destination should show pricing. A mismatch costs trust the first time a reader clicks.

Image links follow the same logic. When an image is the link, Google uses its alt text as the anchor, so a blank alt attribute on a linked image is a link with no label.

## Broken, redirecting and non-crawlable links

Every internal link should resolve directly to a live page, with no 404 and no redirect in between. This check fails most often on rebuilt or consolidated sites, where old URLs live on inside older posts.

Redirects do work, so a link to an old URL is not a disaster. Google's documentation notes that its crawlers follow up to 10 redirect hops, but its [site move guidance](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes) still recommends updating internal links to the new URLs and avoiding redirect chains. Linking straight to the final URL is faster for the reader and removes a dependency on a redirect rule someone might delete next year.

How we run this check before publishing:

1. **Click every link in the preview.** Watch the address bar: if the URL changes after the page loads, you linked to a redirect.
2. **Check trailing slashes and case.** On many sites `/seo-audit` and `/seo-audit/` are different URLs, and one redirects to the other. Copy URLs from the live address bar rather than typing them.
3. **Inspect the rendered HTML on JavaScript sites.** On Lovable and other React builds, confirm each link is a standard `<a href>` element in the rendered page. Google says it can't reliably extract URLs from elements without an `href`, so a styled button with only a click handler may be invisible to crawlers.

For site-wide sweeps, a crawler such as Semrush Site Audit flags broken and redirected internal links in bulk. Our [free SEO audit tool](/free-seo-audit-tool/) gives a quick first look at a single page if you want a second opinion before launch.

## Navigation links vs contextual links

Navigation, footer and sidebar links appear on every page. Contextual links sit inside the body copy and carry meaning from the sentences around them, and a healthy post needs them because navigation is identical everywhere.

Google's guidance notes that the words before and after a link matter, and it advises against stacking links right next to each other. In practice that means:

- **Link inside the sentence that explains the destination.** "If your city pages compete with each other, see how we [diagnose city landing page cannibalization](/digital-news/city-landing-page-cannibalization-search-console/)" gives the reader a reason to click.
- **Don't treat the menu as your internal linking.** A service page linked from the header on every page still benefits from a body link in a post that discusses that service, because the body link says why it is relevant.
- **Cap repeats at two.** Linking the same page over and over in one post adds noise, not signal, and readers start ignoring the underlines.

We would rather ship five strong links than pad a post to eight weak ones.

## FAQ

### What is an orphan page?

An orphan page is a page with no internal links pointing to it from elsewhere on your site. Search engines may still find it through your XML sitemap, but readers can't reach it by browsing, and it carries no context from related pages. New blog posts become orphans by default unless you add links to them from older content.

### How many internal links should a blog post have?

Google does not publish a target number. We use five or more distinct, relevant destinations on posts over 1,200 words, including at least one service page, and we never link the same page more than twice in one post. If a post can't reach five useful links, that usually means the site needs more supporting pages, not weaker links.

### Should internal links open in a new tab?

We keep internal links in the same tab, because readers expect to move around one site in one window and can use the back button. External links to sources are different, and we open those in a new tab so readers keep their place.

### Is it bad to link to a URL that redirects?

It won't usually break anything, since Google follows redirects, but Google's own guidance is to update internal links to the final URL and avoid chains. Each extra hop slows the page for the reader, and an internal link that depends on a redirect fails the day someone tidies up the redirect list.

**Want a second set of eyes on your next launch?**

An internal linking check is easy to skip and tedious to fix later. If you want help building it into your publishing routine, or a review of how your blog supports your [SEO services](/seo-services/) pages, we are happy to talk it through. For a quick first look at one page, run our [free SEO audit tool](/free-seo-audit-tool/).

**[Book My Free Consultation](/contact/)**
