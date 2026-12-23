# Munro & Crawford: FAQ text for the Easy Accordion rebuild

Copied word for word from the live pages on 2026-12-23. Nothing on these pages has been changed yet.

**For each page:** in wp-admin, duplicate Easy Accordion group 14399, name it "FAQ for <page title>", keep Schema Markup on, replace the items with the questions and answers below, and publish. Then replace the old FAQ block on the page with `[sp_easyaccordion id="NEW_ID"]` and delete the old hand-coded schema block. Confirm the live page has one valid FAQPage.

Three blogs (avoiding-probate, how-to-contest-will, business-succession-planning) have an italic closing line and a contact button after the last answer. Those are not FAQ content: leave them on the page, below the accordion.

## https://munrocrawford.ca/blog/joint-tenancy-risks-bc/

5 questions

**1. Can I add my adult child to my house title in BC?**

```html
<p>Yes. A homeowner can transfer part of their interest in a home to an adult child, usually as joint tenants with right of survivorship, by registering a transfer with the Land Title and Survey Authority of BC. The transfer can have capital gains, property transfer tax, creditor and estate consequences for both parent and child, so legal and tax advice before registering is recommended.</p>
```

**2. Does adding a child to the title avoid probate in BC?**

```html
<p>It can, but not always. Right of survivorship passes the property to the surviving joint tenant outside the estate. However, under the Supreme Court of Canada’s decision in Pecore v. Pecore, a transfer to an adult child for no payment is presumed to be held in trust for the parent unless the child can prove the parent intended a gift. If that presumption is not rebutted, the property can form part of the estate and be subject to probate.</p>
```

**3. Do you pay property transfer tax when adding a child to title in BC?**

```html
<p>Possibly. BC property transfer tax applies to the fair market value of the interest transferred unless an exemption applies. A transfer of a principal residence to a related individual, such as a child, can be exempt if the home was the principal residence of the parent or child for at least six months immediately before the transfer, the child is a Canadian citizen or permanent resident, and the property meets the size and use conditions.</p>
```

**4. Will my child pay capital gains tax on their share of my house?**

```html
<p>Possibly. A child’s share is generally only covered by the principal residence exemption for the years the home qualifies as the child’s own principal residence. If the child owns and lives in a different home, the growth in value of their share may be taxable when the property is sold. The result can differ if the child holds the share in trust for the parent rather than owning it outright.</p>
```

**5. Can I remove my child from my property title later in BC?**

```html
<p>Not on your own. Removing a registered owner normally requires their signature on a transfer back, or a court order. A joint tenant can sever the joint tenancy without the other owner’s consent, which changes it to a tenancy in common and ends the right of survivorship, but the child remains on title as a co-owner.</p>
```

## https://munrocrawford.ca/blog/notary-vs-lawyer-will-bc/

5 questions

**1. Can a notary do a will in BC?**

```html
<p>Yes, but only within strict limits. The Notaries Act restricts BC notaries to wills that distribute an estate immediately and outright to named beneficiaries, with no trusts or life estates. They are prohibited from drafting wills where assets vest in a beneficiary after age 25, and they are not authorized to advise on probate or contested estates. Most estates require provisions that fall outside these restrictions.</p>
```

**2. Does a notary or a lawyer charge more for a will in BC?**

```html
<p>A notary typically charges less for a will, but that lower fee reflects the significant restrictions on what a notary is permitted to draft. A wills and estates lawyer charges more because the engagement is broader: it covers a legal assessment of the full estate, not only document preparation. For any estate beyond a bare-minimum outright distribution, the lawyer’s fee is the cost of having the will prepared by someone actually authorized to handle it.</p>
```

**3. Can a notary public in BC do a will for a blended family?**

```html
<p>No. Blended-family estates, where a current spouse and children from a prior relationship have competing interests, require conditional or trust-based provisions. The Notaries Act prohibits a notary from drafting wills with those provisions. A wills and estate planning lawyer in Vancouver is required.</p>
```

**4. Can a notary public in BC advise me if my will is contested?**

```html
<p>No. Notaries are prohibited from providing legal advice on obtaining probate or on disputes related to an estate. If there is any prospect of a contest, whether due to a blended family, an estranged beneficiary, or an unequal distribution, a wills lawyer is required from the drafting stage. Engaging one after a challenge has arisen is a more difficult and costly position to be in.</p>
```

**5. Do I need a wills lawyer for a power of attorney in BC, or can a notary prepare it?**

```html
<p>A notary public is authorized to prepare a standalone power of attorney or representation agreement in BC, and those documents are not subject to the same restrictions that apply to wills. If your will requires a lawyer but your power of attorney does not, the two documents can be handled by different professionals. That said, consolidating both with a wills lawyer ensures your full estate plan is reviewed as a whole.</p>
```

## https://munrocrawford.ca/blog/property-transfer-tax-exemption-bc/

5 questions

**1. Does the BC property transfer tax exemption mean I owe no tax at all on a family transfer?**

```html
<p>No. The related individual exemption only removes BC&#8217;s property transfer tax. Capital gains tax is a separate federal tax that applies to the increase in the property&#8217;s value since you acquired it, regardless of whether PTT is exempt. A transfer can be 100% PTT-exempt and still trigger a significant capital gains bill.</p>
```

**2. Do siblings qualify for the BC property transfer tax exemption?**

```html
<p>No. Siblings are not included in the legal definition of &#8220;related individual&#8221; under the Property Transfer Tax Act. A transfer between siblings is taxed at the standard PTT rate, regardless of how close the relationship is. The exemption applies only to spouses, parents, children, grandparents, grandchildren, great-grandparents, great-grandchildren, and their in-law equivalents.</p>
```

**3. If a property was always my principal residence, is the capital gain on a gift automatically exempt in BC?**

```html
<p>Often largely or fully, but not automatically in every case. If any portion of the home was rented out or used for business, or you owned another property during the same period, the exempt portion must be calculated rather than assumed. A property that was always and exclusively your principal residence with no other ownership complicating things will generally be fully sheltered, but the calculation still needs to be done.</p>
```

**4. Does gifting property to a child avoid BC probate fees?**

```html
<p>Yes. Property transferred during your lifetime is no longer part of your estate at death, so BC probate fees do not apply to it. This is a real and calculable saving. It does not reduce or eliminate any capital gains tax owed at the time of the transfer, which is a separate federal obligation.</p>
```

**5. Do you need a lawyer to claim the BC property transfer tax exemption?**

```html
<p>The exemption is claimed on the property transfer tax return filed at the Land Title Office, and it can technically be self-filed. In practice, most families in Vancouver and the Lower Mainland work with a real estate lawyer because eligibility errors (wrong relationship category, non-qualifying residency status, incorrect principal-residence designation) can trigger a provincial reassessment after the transfer is complete, which is far more disruptive to fix than getting it right the first time.</p>
```

## https://munrocrawford.ca/blog/avoiding-probate-bc/

5 questions

**1. How much are probate fees in BC?**

```html
<p>There is no fee on the first $25,000 of the estate, then $6 per $1,000 (0.6%) on the value between $25,000 and $50,000, and $14 per $1,000 (1.4%) on everything above $50,000, plus a roughly $200 court filing fee for most estates over $25,000. On a $1 million estate that works out to approximately $13,450 in probate fees before the filing fee.</p>
```

**2. Does naming a beneficiary avoid probate?**

```html
<p>Yes. Assets such as RRSPs, RRIFs, TFSAs, and life insurance that have a named beneficiary generally pass directly to that person outside the estate and outside probate. The income tax consequences, however, may still apply on your final return.</p>
```

**3. Is putting my child on the title of my home a good way to avoid probate?**

```html
<p>It can avoid probate on that asset, but it carries real risks — including exposure to your child&#8217;s creditors or divorce, a possible capital gain on transfer, and disputes about whether you intended a gift. It should only be done with legal advice.</p>
```

**4. Can business owners reduce probate fees on their company shares?**

```html
<p>Yes. A multiple-wills strategy can separate private company shares — which typically do not require probate — from assets that do, removing the share value from the probate fee calculation. The wills must be drafted carefully by an experienced lawyer to work correctly together.</p>
```

**5. How else can I reduce estate taxes in BC?**

```html
<p>Probate fees are separate from estate taxes, and reducing one doesn&#8217;t automatically reduce the other. A comprehensive plan may also consider life insurance to cover final tax liabilities, charitable giving, and income-splitting strategies.</p>
```

## https://munrocrawford.ca/blog/how-to-contest-will-bc/

5 questions

**1. How long do I have to contest a will in BC?**

```html
<p>It depends on the type of challenge. For a wills variation claim, you must file within 180 days of the grant of probate and serve the executor within 30 days after that. For a validity challenge, the standard two-year limitation period under the BC Limitation Act applies, running from when you knew or ought to have known of the grounds, though acting before probate is granted is always preferable.</p>
```

**2. Who is allowed to contest a will in British Columbia?**

```html
<p>A wills variation claim can be brought only by a spouse or child of the deceased, including adult children and a marriage-like partner of at least two years. A validity challenge can be brought more broadly by anyone with a sufficient interest in the estate, such as a beneficiary under an earlier will.</p>
```

**3. What are the grounds to challenge a will’s validity?**

```html
<p>The main grounds are lack of testamentary capacity, undue influence, improper execution, and fraud or forgery. Each requires evidence, which is why medical records, earlier wills, and correspondence are often central to these cases.</p>
```

**4. What is the difference between a validity challenge and a wills variation claim?**

```html
<p>A validity challenge argues the will is not legally valid and should be set aside entirely. A wills variation claim accepts that the will is valid but asks the court to change the distribution because it did not adequately provide for a spouse or child. The two claims have different eligibility rules, different grounds, and different deadlines.</p>
```

**5. How much does it cost to contest a will in BC?**

```html
<p>There is no fixed cost — it depends on the complexity of the claim and whether the matter settles or goes to trial. Claimants generally pay their own legal fees upfront. If successful, costs may be recoverable from the estate; if unsuccessful, a court may order you to contribute to the other side&#8217;s costs. Many disputes resolve through negotiation or mediation before trial, which is typically less costly than a full court proceeding.</p>
```

## https://munrocrawford.ca/blog/business-succession-planning/

5 questions

**1. What is the deemed disposition rule for a business owner?**

```html
<p>When you die, the Income Tax Act treats you as having sold your capital property, including your business shares, at fair market value just before death. Any resulting capital gain is reported on your final return and the tax is payable by your estate, even though no actual sale happened.</p>
```

**2. How much is the Lifetime Capital Gains Exemption in 2026?**

```html
<p>The exemption is $1,275,000 for 2026 on qualifying small business corporation shares and qualifying farm or fishing property, reflecting the annual inflation indexation of the $1.25 million base amount that took effect June 25, 2024. The shares must meet specific tests to qualify, which often requires planning in advance.</p>
```

**3. Can I transfer my business to my children without a large tax bill?**

```html
<p>Potentially, yes. The intergenerational transfer rules in force since January 1, 2024 let a genuine transfer to a corporation controlled by your child or grandchild be treated like an arm&#8217;s length sale, which can preserve the capital gains exemption. The transfer must meet conditions about control and active involvement.</p>
```

**4. How early should I start succession planning?**

```html
<p>Most planning tools take years to put in place, so starting five to ten years before you intend to step back is sensible. Beginning early also protects the business if illness or another event forces an earlier exit than you planned.</p>
```

**5. Do I need a lawyer to do succession planning in BC?**

```html
<p>You will almost certainly need both a lawyer and an accountant working together. The tax structuring — qualifying for the LCGE, completing an estate freeze, or meeting the intergenerational transfer conditions — requires careful legal documentation, and getting the share structure wrong can be costly to unwind. A lawyer ensures the corporate transactions are properly executed and that your overall estate plan reflects your intentions.</p>
```

## https://munrocrawford.ca/wills-and-estate-planning/trusts/

3 questions

**1. Can I save taxes if I set up a trust?**

```html
<p>Yes, you will likely save taxes, but you will also have transactional costs that might be more than the savings. Each trust needs to be carefully reviewed to determine whether there is any real benefit to creating the trust.</p>
```

**2. Is the transfer of property to a trust a taxable transaction?**

```html
<p>In many cases the Canada Revenue Agency treats the transfer of property to a trust as a ‘taxable disposition’, that will trigger capital gains and other taxes. There are some exceptions to these rules, however.</p>
```

**3. I am in receipt of disability benefits and I am about to receive an inheritance. I’m worried that my benefits will be cut off. Is a trust the answer?**

```html
<p>Many disability programs are asset-tested. That means that if you own more than a certain amount of assets your benefits will be cut off. To avoid this, in certain circumstances you are able to transfer assets to a trust to reduce your assets below the limit. When dealing with an inheritance, you typically have a short timeline – as little as 90 days – to create the trust and transfer assets to it in order to avoid losing your benefits. If this applies to you, please contact our office as soon as possible.</p>
```

## https://munrocrawford.ca/wills-and-estate-planning/

7 questions

**1. What documents form most estate plans, and what do they do?**

```html
<p>A good estate plan prepares for two matters: planning for death, and <a href="https://munrocrawford.ca/wills-and-estate-planning/incapacity-planning/">incapacity planning</a>. A Will is essentially a set of instructions for what to do when you pass away, and who is responsible for doing them. Accordingly, most estate plans will start with creating a Will.<br /> Your Will doesn’t do anything until you actually pass away. So, in the event that you become mentally incompetent, what then? In order to <a href="https://munrocrawford.ca/wills-and-estate-planning/incapacity-planning/">plan for incapacity</a>, you typically want two documents: An Enduring Power of Attorney that covers legal and financial affairs, and a Representation Agreement that covers healthcare, personal care and living arrangements.</p>
```

**2. Does everyone need a will?**

```html
<p>Most people should have Wills, but there are exceptions. If you pass away without a Will, your assets will be transferred according to fixed rules. It might not make sense for you to make a Will if you aren’t going to change what would happen to your assets under the fixed rules.<br /> For example: you are married but have no children. You want to make sure that everything you own will go to your spouse if you die. This is what would happen under the fixed rules. Therefore, making a Will confirming this isn’t going to change anything, and may not be a good use of your money.<br /> The full answer to this question can be quite complicated. If you are uncertain whether you should have a Will, please call and book an appointment with one of our lawyers. We will listen to your circumstances and advise if making a Will is right for you.</p>
```

**3. Can my executor and the guardian for my minor children be the same person?**

```html
<p>Yes, they can be the same person. However, many people are concerned that their children’s guardian will be reckless with the inheritance that is supposed to be for your children’s benefit. This is particularly so in high-value estates. In these circumstances, it usually makes sense for your guardian and your executor to be different people. The guardian will be responsible for raising your children, and the executor will be responsible for managing their inheritance until they’re old enough to receive it. Your executor can always transfer money to the children’s guardian if they are satisfied that it’s in the child’s best interests. For example, if the money is to be used for the child’s education or healthcare.</p>
```

**4. My child has always had a difficulty in managing their money. I’m afraid they’ll mismanage their inheritance, or be taken advantage of when I’m no longer here. Can I do something to prevent this?**

```html
<p>Yes, we can create a trust in your Will where the inheritance will be professionally managed for the benefit of your child. The terms of the trust are flexible, and you can decide what the money can be used for (eg. education, housing, healthcare, transport, spending money, etc.).</p>
```

**5. How often should I redo my will?**

```html
<p>It’s a good idea to review your Will with your lawyer at least every five years to make sure its provisions are appropriate for your current life circumstances. Also, any time there is a major change in your life circumstances it’s important to have your Will reviewed (eg. a change in marital status). Sometimes, if changes are minor, your Will can be properly updated by making a modification to it using a ‘Codicil’. Often times a Codicil can be created during the course of a one-hour meeting with one of our lawyers to review your Will.</p>
```

**6. I’ve heard I can save my estate money if I add my child as a joint owner of my home and bank accounts. Is this true?**

```html
<p>Assets that are jointly-owned do not pass according to what you say in your Will. Instead, they pass by the right of survivorship to the surviving joint owners. In practice, this means that jointly-owned assets do not need to go through the probate process, and your estate does not need to pay probate fees on the value of jointly owned assets.<br /> It isn’t all positives, however. Adding joint owners to assets can be very risky. It will often trigger capital gains taxes, and the assets will be available to the creditors of the new joint owners. Would you really want to risk losing your home if your child doesn’t pay their taxes or gets divorced?</p>
```

**7. Is making a will enough?**

```html
<p>Making a Will is a good first-step, but it is only part of a proper estate plan. Your Will won’t work to transfer any assets that are owned jointly, or have a named designated beneficiary. Common examples are RRSP/RRIF, life insurance policies and pensions. When you are making your Will, you should review your financial assets and confirm whether any of your beneficiary designations require updating, or if ownership of accounts and land should be altered to match your intended distribution of your assets when you pass away.</p>
```

## https://munrocrawford.ca/probate-estate-admin/

2 questions

**1. How do I get the will from the deceased’s safety deposit box?**

```html
<p>If you suspect that the deceased had a safety deposit box, and want to know what’s in it, you can typically make an appointment to inventory the box by bringing in a Death Certificate to the bank. An officer of the bank will then complete an inventory of the safety deposit box with you. If an original Will is in the safety deposit box, and it names you as an Executor, the bank should give it to you. The rest of the contents of the box will remain locked away until the probate process is completed.</p>
```

**2. I’m acting as an executor and I’m overwhelmed. Can you help?**

```html
<p><a href="https://munrocrawford.ca/professional-executor-vancouver/">Yes, we can help with most aspects of acting as an executor.</a> We know that being an executor is a difficult task. Your responsibilities are numerous, and include things most people don’t even think about. Administering an estate is often a team approach, and <strong>beyond our <a href="https://munrocrawford.ca/legal-services/" target="_blank" rel="noopener noreferrer">legal services</a>,</strong> we have an entire suite of professionals in our network.<br /> Did the deceased omit to pre-plan their funeral or celebration of life? We have a team of experienced event planners and florists who can help. Was the deceased a hoarder? We have a moving/storage company and a cleaning company who will help itemize the deceased’s home contents and prepare the home for sale. Did the deceased own a lot of esoteric items? We have appraisers from almost every field who can quickly discern the value of items including coin and stamp collections, art and precious metals. We also have a number of accountants who are able to assist with complex tax matters that each executor must deal with when administering an estate.</p>
```

## https://munrocrawford.ca/legal-services/real-estate/

1 question

**1. When should I see my lawyer when I want to buy or sell my property?**

```html
<p>When buying a property, it’s a good idea to have a lawyer examine the legal title before you enter a binding agreement to purchase the property. For example, if the reason you like a particular property is that it has a large backyard and you want to build a swimming pool, your lawyer will be able to check if there are any restrictions on swimming pools contained in ‘restrictive covenants’ or ‘easements’ registered on title. If you sign the contract to buy the property before checking title, and find out later on that you can’t build a swimming pool, you may not be able to get out of the contract.<br /> When selling a property, it’s a good idea to have a lawyer examine legal title to your home at the time you sign your listing agreement with your realtor. Mortgages are not automatically discharged from title when they are paid off, and we occasionally find that a mortgage that was paid off over a decade ago will still be registered on title. It can be difficult to get these old mortgages discharged from title if the lender has died or cannot be found. Your lawyer will need time to address these types of issues, and finding them out at the last minute can cause a deal to collapse.</p>
```

## https://munrocrawford.ca/blog/power-of-attorney-vs-representation-agreement-bc/

7 questions

**1. What is the difference between a power of attorney and a representation agreement in BC?**

```html
<p>An enduring power of attorney authorizes someone to manage your financial and legal affairs, including property, and continues if you become mentally incapable. A representation agreement authorizes someone to make, or help you make, personal care and health care decisions, and a section 7 agreement can also cover routine financial matters. Because their scope differs, a complete incapacity plan generally includes both.</p>
```

**2. Can a power of attorney make health care decisions in BC?**

```html
<p>No. An enduring power of attorney in BC covers financial and legal affairs only. To name someone in advance to make health care and personal care decisions, you need a representation agreement made under the Representation Agreement Act.</p>
```

**3. What is the difference between a section 7 and section 9 representation agreement?**

```html
<p>A section 7 agreement covers personal care, health care, routine finances and legal matters, and it can be made by someone whose capacity has declined. A section 9 agreement gives broader personal and health care powers, including refusing health care necessary to preserve life if the agreement gives the representative authority over health care decisions. A section 9 agreement requires that you understand its nature and consequences, and it does not cover finances.</p>
```

**4. What does capacity mean in BC?**

```html
<p>Capacity is a person&#8217;s ability to understand a specific decision and its consequences. In BC, capacity is assessed for a particular decision or document rather than for a person as a whole, so someone may be capable of making one decision but not another. Every adult is presumed to be capable until the contrary is demonstrated, and the way a person communicates is not, by itself, grounds for finding them incapable.</p>
```

**5. What level of capacity do you need to make a power of attorney or representation agreement in BC?**

```html
<p>The level of capacity required depends on the document. An enduring power of attorney and a section 9 representation agreement both require that you understand the nature and consequences of the document. For an enduring power of attorney, this includes understanding the property you have and its approximate value, your obligations to your dependents, and that your attorney could misuse their authority. A section 7 representation agreement has a lower threshold; it can be made even if you cannot make a contract or manage your own affairs, based on factors such as whether you can communicate that you want a representative and whether you have a relationship of trust with that person.</p>
```

**6. Do I need a lawyer to make a representation agreement in BC?**

```html
<p>A lawyer is not required. BC provides standard forms, and Nidus offers forms and guidance. A lawyer is helpful when your family situation is complex, when you want terms the standard forms do not include, or when there may be questions later about your capacity or the choice of representative.</p>
```

**7. Who makes medical decisions for me in BC if I do not have a representation agreement?**

```html
<p>If you have no representative or court-appointed personal guardian, a health care provider must choose a temporary substitute decision maker in a set order. The order is your spouse, then your child, parent, sibling, grandparent, grandchild, anyone else related to you by birth or adoption, a close friend, or a person immediately related to you by marriage. The person must be at least 19, have been in contact with you in the past 12 months, have no dispute with you, be capable of making the decision, and be willing to carry out the duties the law sets out.</p>
```
