=============== POST: 04-primary-vs-secondary-conversions-google-ads.md ===============

**Title tag:** Primary vs Secondary Conversions: Google Ads Checklist (54 characters)

**Meta description:** Primary vs secondary conversions decide what Google Ads bids on. Learn what each setting does, the lead-gen mistakes we see, and a checklist to fix them. (153 characters)

**Slug:** `/digital-news/primary-vs-secondary-conversions-google-ads/`

**Primary keyword:** primary vs secondary conversions

**Secondary keywords:** google ads primary vs secondary conversions, secondary conversion google ads, primary and secondary conversions, google ads conversion actions, conversion goals google ads, include in conversions google ads, google ads conversion tracking, google ads conversion settings

**Search intent:** Informational with practical setup intent. A business owner or in-house marketer wants to know what the primary/secondary setting does to bidding and reporting, and how to set it correctly for lead generation.

**Category:** PPC

---

# Primary vs Secondary Conversions in Google Ads: A Lead-Gen Checklist

> **Quick answer:** In Google Ads, primary vs secondary conversions is the difference between what bidding chases and what you only watch. Primary actions feed the "Conversions" column and Smart Bidding when the campaign uses their goal. Secondary actions are observation only and show in "All conv.", with one exception: custom goals.

[IMAGE: Hero placeholder | alt: Google Ads conversion goals summary showing primary and secondary actions for a lead generation account | file: /images/blog/wp/tp-branded-placeholder.jpg]

Most lead-gen accounts we inherit have a conversion list that grew one tag at a time: a form fill from 2021, a thank-you page from the last rebuild, a GA4 import nobody remembers adding. Each one carries a primary or secondary setting, and that setting quietly decides what Smart Bidding spends your budget chasing.

This post explains what primary vs secondary conversions actually control, the mistakes that inflate lead counts, and a governance checklist you can run in about half an hour. It is written for Vancouver and Canadian service businesses running Google Ads for calls and form leads, not ecommerce. It will not make a weak offer convert, but it can stop the account from learning the wrong lesson.

## What primary and secondary actually control

Primary is about bidding and the main reporting column; secondary is about observation. Almost every problem we see comes from forgetting one side of that.

According to [Google's help page on primary and secondary conversion actions](https://support.google.com/google-ads/answer/11461796?hl=en), a primary action is reported in the "Conversions" column and is used for bidding when the campaign optimizes toward the goal that action belongs to. A secondary action is for observation only. It is reported in the "All conv." column and does not drive bidding, even if its goal is used in a campaign.

| Setting | Shows in | Used for bidding? | Good for |
|---|---|---|---|
| Primary | "Conversions" and "All conv." | Yes, when the campaign uses its goal | The actions you want the account to buy more of |
| Secondary | "All conv." only | No (unless it sits in a custom goal) | Supporting signals you want to watch without paying for them |

Two details matter for lead-gen accounts:

- **Goals sit above actions.** Google groups conversion actions into goals by category, such as "Submit lead forms" or "Contacts". A campaign set to use account-default goals optimizes toward every goal marked account-default, so a stray primary action in one of those goals affects every campaign using them.
- **Custom goals override the label.** Google states that a secondary action placed in a custom goal is used for bidding once that custom goal is set on a campaign. If you use custom goals, "secondary" no longer means "safe to ignore."

## The common lead-gen mistakes

Most problems come from treating the conversion list as a reporting tool rather than as instructions to the bidding system. These are the patterns we find most often in audits.

1. **Page views or scroll events set as primary.** A "visited the contact page" action is cheap to get and has a weak link to actual leads. When it sits in a primary goal, bidding finds people who browse, and the conversion count rises while the phone stays quiet.
2. **The same form counted twice.** A form-submit event and a thank-you page view often track the same inquiry. If both are primary, one lead becomes two conversions, your cost per lead looks far lower than it really is, and bidding treats the duplicated signal as stronger than it is.
3. **A GA4 import duplicating a native tag.** Google notes that conversions created from Google Analytics are secondary by default and can only be promoted to primary inside Google Ads. Problems start when someone promotes the GA4 version while the Google Ads tag for the same action is still primary.
4. **"Every" counting on lead forms.** [Google's conversion counting guidance](https://support.google.com/google-ads/answer/3438531?hl=en) describes "One" as counting one conversion per ad click and says it suits leads, because usually only one unique lead per click adds value. "Every" is the default for website actions, so a lead form left on the default can count repeat submissions from the same person.
5. **Calls of every length counted the same.** A two-second misdial and a ten-minute booking call should not carry equal weight. If call conversions are primary, check the call length threshold before trusting the numbers.

None of these break the account visibly. They show up as a cost per lead that looks healthy in Google Ads and does not match what your intake team sees, the gap our post on [target CPA versus business CPA](/digital-news/target-cpa-vs-business-cpa-google-ads/) digs into.

## How to decide what should be primary

Make an action primary only if you would be happy for bidding to chase more of it at your current cost. That one test settles most debates.

For a typical service business, that usually means:

- **Primary:** completed lead form submissions (counted once per click), qualified phone calls above a sensible duration, and booked appointments if your booking tool reports them reliably. These are the actions that tend to turn into revenue.
- **Secondary:** contact page views, clicks on the email address, brochure downloads, and chat opens. They are useful for spotting landing page problems, but a rise in them does not mean the business got busier.
- **Neither, until it is clean:** any action that fires on page load, on every form step, or from a tag you cannot trace. Fix or remove these instead of parking them as secondary forever.

If your CRM can tell you which leads became customers, the stronger setup is to feed those outcomes back into Google Ads and treat raw inquiries as secondary. We cover the stages, ownership and reconciliation for that in our [Google Ads lead quality loop](/digital-news/google-ads-lead-quality-loop/) post, so we will not repeat it here.

## A conversion governance checklist

Run this before any bid strategy change, after any website rebuild, and at least once a quarter.

1. **Export the full conversion list.** Go to Goals, then Conversions, then Summary, and note each action's source, goal, status, count setting and whether it sits in a custom goal. This is your baseline.
2. **Map each action to a real business event.** Write one sentence for each: "fires when a visitor submits the quote form on /contact/." If nobody can write that sentence, the action is a candidate for removal, not promotion.
3. **Find duplicates.** Look for pairs that track the same moment, such as a form event and its thank-you page, or a Google Ads tag and its GA4 import. Keep one as primary and set the other to secondary or remove it.
4. **Check counting.** Lead forms and calls should normally count "One" per click. Google states that count changes only apply to future conversions, so note the date you changed them.
5. **Check which goals each campaign uses.** Confirm whether campaigns follow account-default goals or campaign-specific goals, and whether any custom goal pulls in secondary actions. A campaign-level override is easy to forget.
6. **Fire a test conversion for every primary action.** Submit the form and place a test call, then confirm each records once, not twice. Our [account handoff checklist](/digital-news/google-ads-account-handoff-checklist/) uses the same step when an account changes hands.
7. **Log the change and wait.** Record what changed and why in your [weekly Google Ads change log](/digital-news/weekly-google-ads-change-log/). Google advises giving the system one to two conversion cycles to adapt when goals change, so judge results after that window rather than the next morning.

## What to expect after you clean it up

Expect the reported conversion count to drop once duplicates and soft actions leave the primary column. The leads were never there; the account is simply reporting closer to the number your front desk already knows.

Cost per conversion will usually rise on paper for the same reason, and bidding may need time to settle. This is when people get nervous and ask to switch things back, so agree in advance which number you will judge success by, ideally qualified leads from your own records, shown in a [marketing report](/digital-marketing-reporting/) next to the Google Ads figures.

A cleaner conversion setup does not guarantee more leads. It makes sure that whatever the account learns, it learns from the actions that matter to your business. If volume is the real constraint rather than measurement, our piece on [budget-limited vs demand-limited Google Ads](/digital-news/budget-limited-vs-demand-limited-google-ads/) is the better next read.

## Frequently asked questions

### Do secondary conversions affect Smart Bidding?

Not in a standard setup. Google describes secondary actions as observation only. The exception is a custom goal: a secondary action inside a custom goal is used for bidding once that goal is set on a campaign.

### Why is my "All conv." number higher than "Conversions"?

"All conv." includes secondary actions as well as primary ones, so it is almost always the larger figure. A large gap is worth a look, because it often means useful actions are sitting as secondary or that soft actions such as page views are inflating the total.

### Should I count lead form conversions as "One" or "Every"?

For most lead forms, "One". Google's counting guidance says "One" counts a single conversion per ad click and suits leads, while "Every" suits sales. Changes only apply to future conversions, so past reports keep the old counting.

### Can I make a GA4 key event a primary conversion in Google Ads?

Yes. Google states that conversions imported from Google Analytics are secondary by default and can only be changed to primary inside Google Ads. Before promoting one, check that a native Google Ads tag is not already tracking the same action as primary.

### How long should I wait after changing primary actions?

Google suggests allowing one to two conversion cycles for the system to adapt to new goals. A conversion cycle is the usual gap between the ad click and the conversion, so it varies by business. If most leads arrive within a few days of the click, we still like at least two weeks of data before judging, because small accounts produce noisy numbers; if people take weeks to decide, wait longer.

## Want a second set of eyes on your conversion setup?

Primary and secondary settings take minutes to change and months to cost you if they are wrong. If you are not sure what your account is bidding toward, book a free 30-minute consultation and we will talk through how your conversions are set up, which questions to ask of your current setup and where we would start. You can also learn more about how we run [Google Ads management](/ppc-advertising/) for service businesses.

**[Book My Free Consultation](/contact/)**

=============== POST: 05-local-seo-competitor-analysis.md ===============

**Title tag:** Local SEO Competitor Analysis in Vancouver | ThinkProfits (57 characters)

**Meta description:** Local SEO competitor analysis for Vancouver businesses: find who really ranks for your money terms, then compare categories, reviews, pages and links to yours. (159 characters)

**Slug:** `local-seo-competitor-analysis`

**Primary keyword:** local seo competitor analysis

**Secondary keywords:** seo competitor analysis, local competitor analysis, local seo analysis, local seo audit, local pack ranking, google business profile categories, google business profile reviews, local citations, local seo vancouver

**Search intent:** Informational with a how-to slant. A business owner or in-house marketer in Vancouver wants a repeatable method to see why other local businesses outrank them in the map pack and organic results, and what to fix first.

**Category:** SEO

---

# Local SEO Competitor Analysis: A Vancouver Step-by-Step

> **Quick answer:** A local SEO competitor analysis starts with the businesses that actually appear for your money terms from your customers' locations, not the ones you think of as rivals. Compare their Google Business Profile categories, reviews, service pages, links and citations against yours, then fix the gaps you control, starting with the cheapest ones.

[IMAGE: Hero placeholder, ThinkProfits branded graphic | alt: Local SEO competitor analysis worksheet comparing Vancouver map pack results | file: /images/blog/wp/tp-branded-placeholder.jpg]

Most business owners can name their competitors. They are often wrong about which ones matter in search. The company across the street that you lose quotes to may never appear in the map pack for "emergency plumber Burnaby," while a two-person shop in New Westminster with a well-built profile shows up every time.

A local SEO competitor analysis fixes that blind spot. Instead of guessing, you record who Google shows for the searches that bring you revenue, then compare what those businesses have that you don't. This guide walks through a method you can repeat every quarter, step by step, with a worksheet layout you can copy. It will not tell you how to "beat" anyone overnight, and it will not guarantee a ranking. It will show you where the real gaps are, so you stop spending money on the wrong fixes.

## Step 1: Find the competitors Google actually shows

Your search competitors are whoever appears for your money terms, from the places your customers search. That list is often different from your sales competitors, and it changes by neighbourhood.

Start with five to ten "money terms", the searches that lead to calls, bookings or quote requests ("furnace repair North Vancouver," not "HVAC tips"). Record the top three map pack results and the top five organic results for each.

Location matters more than most people expect. Google's own help page on [how local ranking works](https://support.google.com/business/answer/7091) says local results are mainly based on relevance, distance and prominence. Distance means the map pack in Kerrisdale can look nothing like the map pack in Mount Pleasant for the same search.

A few ways to get a fairer view:

- **Search from where your customers are, not where you sit.** A rank tracker that checks results across a grid of points shows how visibility shifts across the city; we explain how to read one in our guide to [geo-grid reports for Vancouver](/digital-news/local-seo-geo-grid-report-vancouver/).
- **Separate map pack and organic results in your notes.** A business can lead the map pack while barely registering in organic results, and the fixes for each are different, so mixing them hides the pattern.
- **Count repeat appearances.** A business that shows up for seven of your ten money terms is a real search competitor; one that appears once is noise.

You should end up with three to five businesses that appear again and again. Those are the ones worth studying.

## Step 2: Compare Google Business Profile categories

Categories are the fastest comparison to make and often the most revealing. Google's help page on [managing your business category](https://support.google.com/business/answer/7249669) states plainly that the categories you select affect your local ranking.

Note each competitor's primary and additional categories, then compare against your own. Common findings:

- **A more specific primary category.** Google's own example is choosing "Nail salon" rather than the broader "Salon." If a competitor uses a more specific category for the work you both do, they may be a closer match for those searches. Google's guidance is to pick a specific category from its list that describes your core business.
- **A missing additional category.** If you offer a service that competitors list as a category and you don't, you may be leaving relevance on the table.
- **Category padding.** Some competitors list a dozen loosely related categories. Google's guidelines for representing your business ask owners to use as few categories as possible, so treat this as a risk on their side, not a tactic to copy.

One caution while you are in there: if a competitor has stuffed keywords or a city name into their business name, do not copy it. Google's guidelines say a business name should reflect the real-world name, and extra wording is not permitted.

## Step 3: Compare reviews on more than star rating

Reviews are a prominence signal, and Google's ranking help page says more reviews and positive ratings can help local ranking. Record more than the star rating, for each competitor and for yourself:

| What to record | Why it matters |
|---|---|
| Total review count | Shows the overall gap you are working against. |
| Reviews in the last 90 days | Steady recent reviews suggest an active business; a big total with nothing new tells a different story. |
| Average rating | Useful, but a 4.7 with 300 reviews and a 4.9 with 20 reviews are not the same position. |
| Owner reply rate | Google says helpful replies can help a business stand out; it also shows prospects someone is paying attention. |
| Services and places mentioned in reviews | Reviews that name the job and the neighbourhood reinforce what the business does and where. |

The last row holds most of the insight. If a competitor's reviews keep mentioning "same-day" and "Burnaby," and yours mostly say "great service," you have learned something about how customers describe them. We cover this in more depth in [reviews as local entity signals](/digital-news/reviews-local-entity-signals-vancouver/).

Never respond to a review gap with paid or incentivized reviews. Google's Maps user-contributed content policy prohibits them and says incentivized reviews will be removed, and Google can restrict account privileges for policy violations.

## Step 4: Compare service pages and location pages

Organic results, and to a degree the map pack, depend on what your website says. This is often where the biggest gap sits.

For each competitor, look at the page their profile links to and the page that ranks organically for your money terms. Note:

- **Does each core service have its own page?** A competitor with a dedicated "drain cleaning" page is often a closer match for that search than a business with one "services" page listing ten things in a sentence.
- **How much does the page actually explain?** Look for process, pricing approach, service area and proof such as photos or project examples.
- **Are location pages useful or templated?** Ten city pages with the same text and a swapped city name are a weakness. If you plan to build location pages yourself, read our post on [service pages, location pages and blog posts](/digital-news/service-page-location-page-blog-post/) first, and check for [city landing page cannibalization](/digital-news/city-landing-page-cannibalization-search-console/) once they are live.

Then review your own pages the same way. Often the fix is not new pages but stronger versions of the ones you have, which is why our [local SEO work](/seo-services/local-seo/) usually starts with existing core pages before anything new.

## Step 5: Compare links and citations

Links and citations feed prominence. Google's ranking help page lists how many websites link to a business among the signals behind prominence, so a link gap is worth measuring.

For links, a tool such as Semrush can list the referring domains for each competitor's site. Skip the raw totals and look for local sources: neighbourhood associations, local news, suppliers, trade associations, sponsorship pages and community event listings.

For citations, check whether each competitor appears with consistent details in the main directories and industry listings for your trade. Then check yourself. Inconsistent names, old phone numbers and former addresses are a common and fixable problem; our post on [local business entity consistency](/digital-news/local-business-entity-consistency-ai-search/) explains why they matter beyond Google Maps.

## Step 6: Turn the findings into a short action list

The analysis only pays off if it produces a ranked list of fixes. Put everything in one worksheet and sort gaps by effort and likely impact.

A simple order that works for most small businesses:

1. **Profile fixes first.** Category, service, hours, photo and description updates take an afternoon and cost nothing.
2. **Review process second.** Set up a consistent way to ask every happy customer for a review, with a direct link, and reply to every review within a few days. This builds slowly, so start early.
3. **Core page improvements third.** Rewrite or expand the service pages where competitors are clearly more thorough. This takes longer and can support both organic and map pack visibility.
4. **Links and citations last.** Clean up inconsistent listings, then pursue the local link sources your competitors have that you could reasonably earn.

Re-run the same searches from the same points every quarter, so you compare like with like. If you want a starting point on the website side, our [free SEO audit tool](/free-seo-audit-tool/) gives you a quick read on technical and on-page issues.

## What a competitor analysis cannot tell you

A competitor analysis shows gaps, not guarantees. Closing every gap you find will not promise a top-three map pack position, because distance is a factor you cannot change, and Google says there is no way to pay for a better local ranking.

What it does well is stop you from guessing, so effort goes to the gaps that are actually there.

## Frequently asked questions

### How do I find my local SEO competitors?

Search your five to ten most valuable service terms from the areas your customers are in, and record the map pack and organic results for each. The businesses that appear across most of those searches are your search competitors, even if you never compete with them for jobs.

### How often should I do a local SEO competitor analysis?

A full analysis once or twice a year is enough for most small businesses, with a lighter quarterly check of the same searches from the same points. Run a fresh one sooner if a new competitor suddenly appears in your map pack or your calls from Google drop noticeably.

### Why does a competitor with fewer reviews rank above me?

Reviews are only one part of prominence, and relevance and distance also count. The competitor may be closer to the searcher, use a more specific primary category, or have a stronger service page for that exact search. Check those three things before assuming you need more reviews.

### Should I copy a competitor's Google Business Profile categories?

Copy only the categories that genuinely describe your business. Google's guidance is to pick the most specific primary category that represents your core business and keep additional categories few. Adding categories for services you don't offer creates a mismatch customers may notice.

## Want a second set of eyes on your local competition?

If your competitor list keeps surprising you, or you can see the gaps but not which to fix first, we can help. Our [SEO audit](/seo-audit/) team works with Vancouver and Lower Mainland businesses, and we will tell you plainly what is worth doing and what isn't. Start with the [free SEO audit tool](/free-seo-audit-tool/) for a quick read on your website, or [Book My Free Consultation](/contact/) for a 30-minute conversation about your local search results.
