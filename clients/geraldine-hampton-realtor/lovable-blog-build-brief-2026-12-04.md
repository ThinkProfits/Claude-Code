Add a blog to this site and publish the first approved post. Geraldine has approved the post below. Use its text exactly as written (headings, wording, links, FAQ). Do not rewrite, shorten or add copy beyond the page chrome described here.

## 1. Blog structure (reusable: every future post is added the same way)

- Store posts as typed content, one file per post (e.g. `src/content/blog/posts/<slug>.ts`) plus an index that registers them. Each post has: slug, title (H1), seoTitle, metaDescription, excerpt (use the Quick answer text), datePublished, dateModified, author ("Geraldine Hampton, REALTOR®"), primaryCategory, secondaryCategories, quickAnswer, body (structured blocks: h2, h3, paragraph with inline bold/links, bullet list, numbered list), faqs (question/answer pairs). Adding a post later should mean adding one file and registering it, nothing else. Write a short note at the top of the index file explaining how to add a post.
- Routes:
  - `/blog`: blog index. H1 "Blog". Short intro: "Practical guides for selling a home in Calgary." Post cards (category label, title, excerpt, date, "Read the article" link), newest first.
  - `/blog/$slug`: the post page.
  - `/blog/category/$category`: category archive page. Own H1 (the category name), short one-sentence description, and the posts in that category (primary or secondary). Its own title tag, meta description and canonical.
- Categories (fixed list, defined once in a categories file with slug, name and one-sentence description):
  - Selling Your Home (`selling-your-home`): Preparing, pricing and timing the sale of your Calgary home.
  - Calgary Real Estate Market (`calgary-real-estate-market`): What Calgary's market numbers mean for sellers.
  - Home Value & Pricing (`home-value-and-pricing`): How Calgary home values are estimated and set.
  - Downsizing & Estate Sales (`downsizing-and-estate-sales`): Selling a long-held home, downsizing, or selling a parent's or estate home.
  - Calgary Neighbourhoods (`calgary-neighbourhoods`): What sets Calgary's established communities apart.
- Only categories that have at least one published post get a page, a filter button and a sitemap entry. A category with no posts returns the normal 404. When later posts are added, their categories appear automatically.
- Filtering: on `/blog`, show a row of category filter links ("All" plus each category that has posts) above the cards. Each filter is a real `<a href>` to its category page, so it works without JavaScript and is crawlable. Mark the current one (aria-current). Repeat the same filter row on each category page.
- Post page layout: breadcrumb (Home > Blog > [primary category] > title), category label(s) linking to their category pages, H1, "By Geraldine Hampton, REALTOR®" and the published date, the Quick answer shown as a highlighted callout box at the top, then the body, then the FAQ section (use the site's existing FAQ accordion style; answers must be in the HTML at load, not fetched on open). End with the site's existing free home evaluation CTA block, then "Related articles" (same category, hidden when there are none). No stock photos or AI images: text-led design using the site's existing navy/gold styling, fonts and spacing.
- Navigation: add "Blog" to the main header nav (after About) and mobile menu, and to the footer. Add the blog index and each post and category to the HTML site map page (`/site-map`).
- Internal links in post bodies are relative (`/selling`, `/#evaluation`, `/estate-transition-sales`). External links (CREB, alberta.ca etc.) open in a new tab with `rel="noopener"`.

## 2. SEO

- Each post uses its own seoTitle and metaDescription, a self-referencing canonical on https://www.geraldinehampton.com, and Open Graph/Twitter tags (og:type article; use the existing site OG image).
- JSON-LD on post pages: BlogPosting (headline, description, datePublished, dateModified, author Person "Geraldine Hampton", publisher, mainEntityOfPage, url), BreadcrumbList, and FAQPage built from the post's FAQs (same text as shown on the page). Blog index and category pages: CollectionPage + BreadcrumbList.
- XML sitemap (`/sitemap.xml`): this is the important part. Dynamic `$slug` routes are skipped by the current static route inventory, so extend `sitemap[.]xml.ts` to append, from the post index: `/blog`, every published post (`/blog/<slug>`, lastmod = dateModified), and every category page that has posts (lastmod = newest post in it). Set `sitemap: true` on the `/blog` route; the `$slug` and category routes add their URLs through the post index, so a new post appears in the sitemap automatically with no other edit. Add a test that every post and every non-empty category is in the sitemap output and no empty category is.
- Keep existing tests passing (including the site rules tests: REALTOR® with ®, no banned words).

## 3. First post

- Slug: `best-time-to-sell-a-house-in-calgary` (URL `/blog/best-time-to-sell-a-house-in-calgary`)
- seoTitle: Best Time to Sell a House in Calgary | Geraldine Hampton, REALTOR®
- metaDescription: Thinking of selling in the new year? See how Calgary's market shifts through the year and why listing in January or February can work in your favour.
- Primary category: Selling Your Home. Secondary: Calgary Real Estate Market.
- datePublished and dateModified: 2026-12-04
- Also: in the seasonal banner ("Thinking of selling in the new year? ..."), keep the current wording and the evaluation link, and do NOT change it. Do not edit the /selling page copy.

[POST TEXT FOLLOWS, verbatim from the approved Google Doc]
