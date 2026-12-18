Add a new service page, Testamentary Trusts, at `/testamentary-trusts`, and point the Wills page to it. Use the copy below exactly as written. Do not rewrite, shorten or add copy beyond page chrome. Do not publish or deploy: this is for review first.

Target keyword: testamentary trust (Calgary 90/mo, Alberta 170/mo, Google Keyword Planner, Dec 2025 to Nov 2026). Search intent: informational / commercial.

## 1. Build

- Follow the existing service-page pattern exactly: copy in a new `src/content/trusts.ts` typed as `ContentPage`, a route `src/routes/testamentary-trusts.tsx` that renders `ServicePage` with `siteHead(...)` and `servicePageSchema(...)`, and `staticData: { sitemap: true }` so it appears in /sitemap.xml and the HTML /sitemap automatically.
- Use the same blocks the Wills page uses (intro, clarifier, sections with titled blocks, FAQs, CTA). Use the site's existing styling only. No images.
- Navigation: do not add it to the main header. Add "Testamentary Trusts" to the footer wherever the service pages are listed, if the footer lists them. It must appear in the HTML site map page.
- FAQ review notes: attach the review notes shown below to their FAQs using the existing optional FAQ review-note field (rendered through the shared ReviewNote and SHOW_REVIEW_NOTES; never in FAQ schema).
- External links (alberta.ca) open in a new tab with `rel="noopener"`.
- Keep every existing test passing (approved fact check, site-wide feedback, review rules incl. the banned-words test, FAQ schema equals on-page FAQs, route discovery). Update a test only where it asserts the exact Wills-page text changed in section 3 below.

## 2. Page copy (`src/content/trusts.ts`)

- title: Testamentary Trusts in Calgary | Estate Options
- description: Set up a trust in your will for minor children, a family member with a disability, a spouse or the family cabin. Calgary wills lawyer Geraldine Hampton.
- h1: Testamentary Trusts in Calgary: Setting Up a Trust in Your Will
- faqHeading: FAQs About Testamentary Trusts in Calgary
- heroMeetingLabel: Contact Estate Options
- meetingLabel: Ask about a trust in your will
- intro: A testamentary trust is a trust you set up in your will. It starts after your death and lets a trustee you choose manage part of your estate for someone, instead of it being paid to them all at once. Geraldine Hampton, a Calgary wills lawyer who has practised wills and estates exclusively since 2010, sets up these trusts as part of your will.
- clarifier: title "A note on trusts" / text: Estate Options sets up trusts in wills only. It doesn't set up living trusts (trusts created during your lifetime) or family trusts, and doesn't provide tax planning. Geraldine is happy to work alongside your accountant or tax lawyer.

### Section: What is a testamentary trust?
Paragraphs:
1. In your will, you name a trustee, the person the trust is for (the beneficiary), and the rules the trustee follows: what the money can be used for, when payments are made and when the trust ends.
2. The trust only takes effect once your will does. Until then, you can change it whenever you update your will. Your executor and your trustee can be the same person, or different people.

### Section: Types of trusts Geraldine sets up in wills
Blocks (each with its own title):
- **Trusts for minor children**: Children under 18 can't manage an inheritance themselves. Without a trust in your will, money left to a minor is generally held by Alberta's Public Trustee and paid out when they turn 18. A trust lets you choose who manages it, what it can be used for (school, housing, everyday costs) and the age your children receive it, such as 25, or in stages. Source link after the text: label "Assets of a minor (Government of Alberta)", href https://www.alberta.ca/assets-of-a-minor
- **Trusts for a family member with a disability (Henson trusts)**: A Henson trust is a discretionary trust: the trustee decides if and when to make payments, so the beneficiary doesn't have a fixed right to the money. Families often use one to provide for someone who receives, or may one day need, AISH or other disability benefits. AISH currently lists a trust as an exempt asset, while income paid out of a trust is partly counted. Benefit rules can change, so Geraldine reviews them with you when you plan. Source link: label "AISH eligibility (Government of Alberta)", href https://www.alberta.ca/aish-eligibility
- **Trusts for adult children**: An adult child may not be ready for a lump sum, or you may prefer that money is paid out over time. A trust in your will can set the timing and the purpose of payments.
- **Spousal trusts**: A spousal trust provides for your spouse or adult interdependent partner during their lifetime, then passes what's left to the people you choose, such as your children. It's often used in blended families.
- **Cabin or cottage trusts**: A cabin trust holds the family cabin so it can stay in the family, with rules for who can use it, who pays for upkeep and what happens if someone wants out.
- **Residence trusts**: A residence trust lets someone, often a spouse or an adult child, keep living in your home for a set time or for life, before the home passes to your other beneficiaries.

### Section: Choosing a trustee
Text: Your trustee manages the trust, keeps records and follows the rules you set, sometimes for many years. Choose someone you trust with money who is organized and willing to take it on, and name an alternate in case they can't act.

### Section: Setting up a trust in your will with Estate Options
Text: A trust is part of your will, so it's planned in the same meeting. Geraldine meets with you, often at your kitchen table, talks through the people you want to provide for, and drafts the trust into your will. You review everything with her before you sign.
Link: label "About wills and estate planning", href /wills-estate-planning

### FAQs (in this order)
1. Q: What is a testamentary trust?
   A: A trust you set up in your will. It takes effect after your death and lets a trustee you choose manage part of your estate for a beneficiary, under the rules you write into your will.
2. Q: What's the difference between a trust in a will and a living trust?
   A: A trust in a will (a testamentary trust) only starts after your death. A living trust (an inter vivos trust) is set up and funded during your lifetime. Estate Options sets up trusts in wills; it doesn't set up living trusts.
3. Q: What kinds of trusts can be set up in a will?
   A: Geraldine sets up trusts for minor children, adult children and a disabled or special needs person, as well as cabin or cottage trusts, residence trusts and spousal trusts. She doesn't set up living trusts or provide tax planning, and is happy to work alongside your accountant or tax lawyer.
4. Q: Why put a trust in my will for my children?
   A: So someone you choose, rather than the Public Trustee, manages what your children inherit, and so you decide what the money can be used for and the age they receive it.
5. Q: At what age can a child receive an inheritance in Alberta?
   A: Without a trust, money left to a minor is generally held by the Public Trustee and paid out when the child turns 18. With a trust in your will, you can choose a later age or have the money paid out in stages.
   Review note: Geraldine to confirm wording (Public Trustee rule has exceptions, e.g. amounts under $25,000).
6. Q: What is a Henson trust?
   A: A discretionary trust for a person with a disability. The trustee decides whether and when to make payments, so the beneficiary has no fixed right to the money. In Alberta, families often use one when the beneficiary receives, or may need, AISH.
   Review note: Geraldine to confirm the AISH wording on this page before launch.
7. Q: Can I leave the family cabin in a trust?
   A: Yes. A cabin trust in your will can hold the cabin for your family, and set out who can use it, who pays for upkeep and what happens if someone wants to sell.
8. Q: Who should I choose as trustee?
   A: Someone you trust with money, who is organized and willing to manage the trust for as long as it lasts. Many people choose a family member, and you should name an alternate. Your trustee can also be your executor.
9. Q: Does Estate Options set up family trusts or provide tax planning?
   A: No. Family trusts and other lifetime trusts are usually part of tax planning, which Estate Options doesn't provide. Geraldine is happy to work alongside your accountant or tax lawyer.

### CTA
- title: Thinking about a trust in your will?
- label: Request a will-planning meeting
- text: Call Geraldine or send a message, and she'll arrange a time to meet, at your home or wherever suits you.

## 3. Wills page changes (`src/content/wills.ts`)

- In the "Trusts in your will" block: keep the title. Replace the text, bullets and closing with this text, and add a link:
  - text: A trust in your will lets you choose a trustee who will manage part of your estate for someone, instead of the funds being paid to them outright. Geraldine sets up trusts for minor children, adult children and a disabled or special needs person, as well as cabin or cottage trusts, residence trusts and spousal trusts. She doesn't set up living trusts or provide tax planning.
  - link: label "About testamentary trusts", href /testamentary-trusts
- Remove the FAQ "What kinds of trusts can be set up in a will?" from the Wills page (it moves to the new page, FAQ 3, same wording).
- Change nothing else on the Wills page or any other page.
