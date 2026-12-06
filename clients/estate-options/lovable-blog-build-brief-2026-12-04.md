Turn the placeholder /blog into a working blog and publish the first approved post. Geraldine has approved the post below. Use its text exactly as written (headings, wording, links, FAQ). Do not rewrite, shorten or add copy beyond the page chrome described here.

## 1. Blog structure (reusable: every future post is added the same way)

- Store posts as typed content, one file per post (e.g. `src/content/blog/posts/<slug>.ts`) plus an index that registers them. Each post has: slug, title (H1), seoTitle, metaDescription, excerpt (use the Quick answer text), datePublished, dateModified, author ("Geraldine Hampton"), primaryCategory, secondaryCategories, quickAnswer, body (structured blocks: h2, h3, paragraph with inline bold/links, bullet list, numbered list), faqs (question/answer pairs). Adding a post later should mean adding one file and registering it, nothing else. Write a short note at the top of the index file explaining how to add a post.
- Routes:
  - `/blog` (existing route): keep the H1 "Blog", title and description in `src/content/blog.ts`, and the intro "Notes on wills, estates and executor services in Alberta." Remove the empty-state message and the ReviewNote ("Please provide the articles...") from the live page. Show post cards (category label, title, excerpt, date, "Read the article" link), newest first.
  - `/blog/$slug`: the post page.
  - `/blog/category/$category`: category archive page. Own H1 (the category name), one-sentence description, and the posts in that category (primary or secondary). Its own title tag, meta description and canonical.
- Categories (fixed list, defined once in a categories file with slug, name and one-sentence description):
  - Wills & Estate Planning (`wills-and-estate-planning`): Making, updating and preparing for your will in Alberta.
  - Powers of Attorney & Personal Directives (`powers-of-attorney-and-personal-directives`): Who acts for you if you can't, and how to put it in writing.
  - Estates & Probate (`estates-and-probate`): What happens after a death in Alberta, from the grant to distribution.
  - Executors & Estate Administration (`executors-and-estate-administration`): Choosing an executor and what the role involves.
- Only categories that have at least one published post get a page, a filter link and a sitemap entry. A category with no posts returns the normal 404. When later posts are added, their categories appear automatically.
- Filtering: on `/blog`, show a row of category filter links ("All" plus each category that has posts) above the cards. Each filter is a real `<a href>` to its category page, so it works without JavaScript and is crawlable. Mark the current one (aria-current). Repeat the same filter row on each category page.
- Post page layout: breadcrumb (Home > Blog > [primary category] > title), category label(s) linking to their category pages, H1, "By Geraldine Hampton" and the published date, the Quick answer shown as a highlighted callout box at the top, then the body, then the FAQ section (use the site's existing FAQ accordion style; answers must be in the HTML at load). End with the site's existing contact / request-a-meeting CTA block, then "Related articles" (same category, hidden when there are none). No stock photos or AI images: text-led design using the site's existing styling (Oswald/Inter, blue/red/black accents, RedTick).
- Navigation: add "Blog" to the main header nav (after Executor Services) and mobile menu, and to the footer. Add the blog index, each post and each category page to the HTML site map page (`/sitemap`).
- Internal links in post bodies are relative (`/wills-estate-planning`, `/executor-services`, `/contact`). External links (alberta.ca, myhealth.alberta.ca) open in a new tab with `rel="noopener"`. Make the phone number a `tel:` link using the site's existing call tracking.

## 2. SEO

- Each post uses its own seoTitle and metaDescription, a self-referencing canonical on https://www.estateoptions.ca, and Open Graph/Twitter tags (og:type article; use the existing site OG image).
- JSON-LD on post pages: BlogPosting (headline, description, datePublished, dateModified, author Person "Geraldine Hampton", publisher Estate Options, mainEntityOfPage, url), BreadcrumbList, and FAQPage built from the post's FAQs (same text as shown). Blog index and category pages: CollectionPage + BreadcrumbList. Reuse `src/content/schema.ts` patterns.
- XML sitemap (`/sitemap.xml`): this is the important part. Change `/blog` to `staticData: { sitemap: true }`. Dynamic `$slug` routes are skipped by the static route inventory, so extend `sitemap[.]xml.ts` to append, from the post index, every published post (`/blog/<slug>`, lastmod = dateModified) and every category page that has posts (lastmod = newest post in it). A new post must appear in the sitemap automatically with no other edit. Add a test that every post and every non-empty category is in the sitemap output and no empty category is.
- Keep existing tests passing (approved fact check, site-wide feedback, review rules).

## 3. First post

- Slug: `power-of-attorney-before-surgery` (URL `/blog/power-of-attorney-before-surgery`)
- seoTitle: Power of Attorney Before Surgery in Calgary | Estate Options
- metaDescription: Going into hospital or having surgery? Learn which documents your family needs, why timing matters and how to get them in place in Calgary.
- Primary category: Powers of Attorney & Personal Directives. Secondary: Wills & Estate Planning.
- datePublished and dateModified: 2026-12-04
- Do not edit any existing page copy.

[POST TEXT FOLLOWS, verbatim from the approved Google Doc]
