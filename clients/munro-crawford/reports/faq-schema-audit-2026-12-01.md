# Munro & Crawford: FAQ schema audit (2026-12-01)

Andrew's ask (Slack #munrocrawford, 2026-12-01): add proper FAQ schema to every blog from /blog/avoiding-probate-bc/ onward, check the service pages, and resubmit the changed URLs to GSC.

Method: fetched every published post (50) and page (28) from the public REST API, then parsed every `application/ld+json` block on the live HTML with a strict JSON parser. Logged-out, no cache bypass.

## Root cause: square brackets are stripped from hand-coded JSON-LD

Every hand-coded JSON-LD block pasted into page or post content loses every `[ ... ]` array on output. For example, `"mainEntity": [ ... ]` renders as `"mainEntity": ` with nothing after it. WordPress treats bracketed text in content as shortcodes, and the theme or page builder strips it. The result is **invalid JSON, so Google ignores the whole block**. This is the mechanism behind the CLIENT.md note "page builder breaks custom code".

- Yoast's own schema graph is unaffected and valid on every page.
- Easy Accordion's schema is unaffected and valid wherever it is used, because the plugin outputs it outside the content.
- **Never hand-code JSON-LD in Munro page or post content.** Use Easy Accordion with schema on. For non-FAQ schema, use a header-injection method (Yoast filter, WPCode header snippet, or similar), never the content area.

## Blogs

| Post | Published | FAQ on page | FAQ schema status | Fix |
|---|---|---|---|---|
| /blog/joint-tenancy-risks-bc/ | 2026-11-09 | Yes (5 core `<details>` blocks) | **None** | Rebuild FAQ in Easy Accordion, schema on |
| /blog/notary-vs-lawyer-will-bc/ | 2026-11-06 | Yes (5 `<details>`) | **None** | Same |
| /blog/property-transfer-tax-exemption-bc/ | 2026-11-05 | Yes (5 `<details>`) | **None** | Same |
| /blog/business-succession-planning/ | 2026-07-27 | Yes (H3 questions) | **Broken**: hand-coded FAQPage, empty `mainEntity`. ImageObject block also broken | Remove hand-coded block, rebuild FAQ in Easy Accordion |
| /blog/how-to-contest-will-bc/ | 2026-07-21 | Yes (H3 questions) | **Broken** (same) | Same |
| /blog/avoiding-probate-bc/ | 2026-07-18 | Yes (5 H3 questions) | **Broken** (same) | Same |
| /blog/separation-agreement-bc/ | 2026-05-15 | Yes | Valid, Easy Accordion (4 Q) | None |
| /blog/joint-tenants-vs-tenants-in-common-bc/ | 2026-05-04 | Yes | Valid, Easy Accordion (6 Q) | None |
| /blog/inheritance-tax-canada-terminal-return/ | 2026-02-24 | Yes | Valid (6 Q) | None |
| /blog/will-override-common-law-marriage-bc/ | 2026-02-24 | Yes | Valid (6 Q) | None |
| /blog/estate-planning-for-common-law-partners-bc/ | 2026-01-14 | Yes | Valid (11 Q) | None |
| /blog/what-happens-if-you-die-without-a-will-bc/ | 2026-01-14 | Yes | Valid (10 Q) | None |
| /blog/include-digital-assets-estate-plan/ | 2025-11-19 | Yes | Valid (5 Q) | None |

Posts from 2025-11-17 and earlier (37 posts) have no FAQ schema and no detected FAQ heading. They are outside Andrew's scope.

Correction to the 2026-12-01 Slack note: the May 2026 posts (separation agreement, joint tenants vs tenants in common) **do** have valid schema. The gap starts with the July posts.

**Blogs to fix: 6.** Three have broken hand-coded schema and three have plain `<details>` FAQs with no schema.

## Service and core pages

| Page | FAQ on page | FAQ schema status | Fix |
|---|---|---|---|
| /probate-estate-admin/probate-lawyer-vancouver/ | Yes | Valid (6 Q). Hand-coded LegalService block broken | Move LegalService to header |
| /wills-and-estate-planning/trusts/living-trust-lawyers/ | Yes | Valid (5 Q). Another hand-coded block broken | Same |
| /wills-and-estate-planning/trusts/ | Yes ("FAQs" H2) | **Broken** hand-coded FAQPage | Easy Accordion |
| /wills-and-estate-planning/ | Yes | **Broken** hand-coded FAQPage | Easy Accordion |
| /probate-estate-admin/ | Yes (4 Q) | **Broken** hand-coded block (FAQPage plus PostalAddress) | Easy Accordion |
| /legal-services/real-estate/ | Yes ("FAQs" H2) | **None** valid (hand-coded block broken) | Easy Accordion |
| /faqs/ | Yes (22 Q) | Valid Easy Accordion FAQPage, plus a second hand-coded block that is broken | Remove the broken hand-coded block |
| / (homepage) | Yes | Valid (4 Q). Hand-coded LegalService block broken (CLIENT.md already flags two LegalService blocks) | Remove or move to header |

**Other pages with a broken hand-coded block** (no FAQ involved, but the schema they were meant to carry is not being read):

- Landing pages: /professional-executor-vancouver/, /estate-lawyers-vancouver/, /trust-lawyers-vancouver/, /estate-litigators-vancouver/
- Wills and estate planning: /wills-and-estate-planning/incapacity-planning/, /why-a-will/, /tax-concerns/
- Probate and estate admin: /probate-estate-admin/how-we-help/, /after-a-death/
- Legal services: /legal-services/, /legal-services/elder-care/, /legal-services/business-law/
- Other pages: /about/, /our-team/, /testimonials/, /contact/, /blog/

The /our-team/ page shows 6 `"Person"` mentions in its HTML, but its hand-coded block is invalid. **The Person schema recorded as "live" in CLIENT.md is probably not readable by Google.** Confirm in the Rich Results Test.

## Side finding

/faqs/ answers mention "personal injury consultations". Confirm the firm still offers personal injury before leaving that wording up (Munro is wills and estates, real estate, business and elder law).

## Fix plan

1. For each of the 6 blogs and the 4 service pages that need FAQ schema, create an Easy Accordion group (duplicate an existing one with schema on, such as ID 14399). Paste the existing questions and answers word for word. Replace the `<details>` blocks or H3 questions with the shortcode. Delete the hand-coded FAQPage block.
2. Remove every other hand-coded JSON-LD block from content. Re-add only what Yoast doesn't already cover (LegalService, Person) through a header snippet, one per page and not duplicated.
3. Check each URL in the Rich Results Test: FAQ detected, no parse errors.
4. Request indexing in GSC for every changed URL.

**Access:** there is no Munro WordPress MCP connection, so all of this needs wp-admin access.
