# Internal notes: Co-executors of a will in Alberta (Estate Options, December 2026)

Never upload this file to the client doc.

## Scope

Informational explainer on the pros and cons of naming two or more co-executors in an Alberta will: what co-executors are, the act-together default (unless the will says otherwise), pros, cons, a Calgary lawyer as co-executor alongside out-of-province family, co-executors vs alternates, questions to ask, and a 4-question FAQ as the last section. Fills the **December 2026** masterlist row: "Should You Name Co-Executors of a Will in Alberta? Pros, Cons & How It Works" (main keyword: co-executors of a will). Supports Executor Services.

- Draft: `clients/estate-options/blogs/2026/2026-12-co-executors-alberta.md`
- Word count: about 1,900 (body, headings, FAQ and disclaimer; excludes the SEO header block and image notes). Within the 1,200 to 2,000 cap.
- Drafted 2026-12-18.

**Plan mismatch to note:** `blog-plan-12mo-2026-11.md` (draft, 2026-11-24) has Dec 2026 as the holograph will post. The masterlist row for December is this co-executors topic, so we followed the masterlist. Confirm with Andrew that the plan file is stale for December.

## Image note

- The live blog template is text-led: the 2026-12-04 Lovable build brief says no stock photos or AI images. The three `[IMAGE: ...]` placements in the draft are optional. Use them only if Geraldine supplies real photos (for example her own kitchen-table meeting setup, or a photo of an estate home she has handled with permission). Never AI images, never stock that implies real clients.
- If no photos come in, drop the placements and publish text-only, matching the first post.
- Never name hospitals, care facilities or referral sources in captions or alt text.

## GBP post

Thinking about naming co-executors of a will? In Alberta, co-executors must act together unless the will says otherwise, so every decision and signature involves all of them. That can share the work and add a check, but it can also slow things down when family lives far apart. Our new article covers the pros and cons, when a Calgary-based co-executor helps, and what to ask before you choose. Geraldine Hampton offers home visits across Calgary to talk it through.

CTA button: Learn more → [BLOG URL]

## Social posts

**Facebook**
Naming two of your children as co-executors can feel like the fair choice, but in Alberta they must act together unless your will says otherwise. Our new article explains the pros, the cons and the questions to ask before you decide: [BLOG URL] #EstatePlanning #CalgaryWills

**Instagram**
Two executors or one? In Alberta, co-executors must make every decision and sign together unless the will says otherwise. Read the pros, cons and questions to ask before you choose (link in bio). #CalgaryWills #EstatePlanningAlberta #Executor

## Implementation notes

- **Slug:** `co-executors-of-a-will-alberta` → `https://www.estateoptions.ca/blog/co-executors-of-a-will-alberta`.
- **Title tag vs H1:** title tag is "Co-Executors of a Will in Alberta Explained | Estate Options" (60). The masterlist title is too long for a 60-character tag, so the H1 keeps the full masterlist title, same pattern as the approved first post (seoTitle differs from H1). No Calgary in title or H1, per blog-wide rule.
- **Categories:** primary Executors & Estate Administration (`executors-and-estate-administration`, first post in it, so the category page and sitemap entry will appear automatically); secondary Wills & Estate Planning.
- **Quick answer:** use as the post excerpt and the callout box (same as first post).
- **Schema:** BlogPosting + BreadcrumbList + FAQPage built from the 4 FAQs, via the existing post template (Lovable already outputs these from the post file). Confirm FAQPage shows on the live URL after publishing.
- **Internal links (absolute in the draft; Lovable stores them relative):** /executor-services ("professional executor services in Calgary"), /wills-estate-planning#making-a-will-in-calgary ("choosing an executor for your will", the H3 sits in that section), /blog/power-of-attorney-before-surgery, /estates-probate ("estate administration and probate in Calgary"), /contact ("send a message"). All five returned 200 on 2026-12-18; the anchor id was confirmed in the live HTML. Phone 403-483-2020 should be a `tel:` link with the site's call tracking.
- **External links (new tab, rel noopener):** 2, both CPLEA PDFs (see Sources).
- **Cannibalization:** live sitemap (2026-12-18) has one post (power of attorney before surgery); no overlap. The executor page FAQ "Can I name more than one executor?" covers the same question in 3 sentences. That's intended: this post expands it. **After publishing, add a link from that FAQ answer to this post** (for example "Read more about co-executors in Alberta"). The executor FAQ "Can someone who lives outside Alberta be an executor?" overlaps the distance point; the post handles it as a con and does not repeat it as an FAQ question. Secondary keywords (joint executors, co-executor alberta, two executors) don't appear as headings on any other page.
- **Kept out on purpose (per brief and her 2026-11-01 feedback):** no drafting advice on majority-rule or "act severally" clauses (the post only says the will can set a different arrangement and to discuss it with a lawyer); no fees or executor compensation; no trust companies; no hospitals or referral sources; no "specialist" or "peace of mind".
- **Publish:** after Geraldine approves. "Published" means the public URL loads logged out; log the permalink, then post the GBP update.
- **Review:** run the blog-review-prompt in a fresh chat before sending to Andrew.

## Items for Geraldine to confirm

1. **Act-together rule wording.** She said (Nov 10) co-executors MUST do everything together in Alberta. CPLEA says that is the default unless the will says they can act severally. The post says "In Alberta, co-executors must do everything together, unless the will gives them permission to act on their own" and repeats the "unless the will says otherwise" nuance in the Quick answer and FAQ. Confirm she's comfortable with the nuance being stated.
2. **Signatures.** "Bank forms, the application for a grant of probate to the Court of King's Bench, and documents for Land Titles generally need to be signed by all of the co-executors." This is our reading of the joint-action default; CPLEA doesn't list these documents specifically. Confirm.
3. **Out-of-province bond and tax.** From the CPLEA will checklist: a co-executor outside Alberta but within Canada "may have to post a bond"; one outside Canada may create tax consequences. Confirm she's happy to include this, or prefer the softer executor-page line ("can add steps, cost and delays").
4. **Renouncing.** FAQ says a named executor can renounce before taking any steps, but needs the court's permission once they've started (CPLEA guide p. 14). Confirm.
5. **Disagreements.** "Co-executors must agree on every decision unless the will or the court says otherwise"; can apply to court for advice or direction (CPLEA guide p. 28). Confirm wording and whether she wants a mention of her mediation work here (left out to keep scope tight).
6. **Lawyer as co-executor.** The post says Geraldine can be named as executor or as co-executor alongside a family member. The executor page supports a local lawyer as "executor or co-executor"; confirm she accepts co-executor appointments with family.
7. **Evening and weekend appointments** (taken from the approved first post). Confirm still current.

## Sources checked (2026-12-18)

- CPLEA, *Be a Personal Representative* (PDF): https://www.cplea.ca/wp-content/uploads/PAWE_BePersonalRep.pdf
  - p. 6: the will should say whether co-personal representatives act jointly or severally and jointly; if it says nothing, they must act jointly and do all things together. Alternates act in order, only if the first-named can no longer act.
  - p. 11: Court of King's Bench of Alberta issues grants for property in Alberta.
  - p. 14: can renounce before taking any steps; once acting, cannot renounce without the court allowing it.
  - p. 22 to 23: secure and maintain the home (appliances, lock doors, mow, shovel snow), keep the property insured.
  - p. 28: two or more co-personal representatives must act unanimously unless the will or the court says otherwise; follow the will's dispute process if any, otherwise can apply to court for advice or direction.
- CPLEA, *Make a Will Checklist* (PDF): https://www.cplea.ca/wp-content/uploads/PAWE_MakeWillChecklist.pdf
  - If the will doesn't say co-personal representatives can act severally, they must do all things jointly; not a good idea to name someone without asking first; name alternates; outside Alberta but in Canada may have to post a bond; outside Canada may have tax consequences.
- alberta.ca, Deceased persons' estates: https://www.alberta.ca/deceased-persons-estates (executor = personal representative; checked, not linked; page does not address multiple representatives).
- Live site, all 200 on 2026-12-18: https://www.estateoptions.ca/executor-services (FAQ "Can I name more than one executor?", out-of-Alberta executor FAQ, REALTOR® line, home visits), https://www.estateoptions.ca/wills-estate-planning (choosing an executor H3, #making-a-will-in-calgary), https://www.estateoptions.ca/estates-probate, https://www.estateoptions.ca/contact, https://www.estateoptions.ca/blog/power-of-attorney-before-surgery (tone model, evening/weekend line), https://www.estateoptions.ca/sitemap.xml.
