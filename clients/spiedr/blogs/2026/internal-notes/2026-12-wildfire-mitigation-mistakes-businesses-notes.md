# Internal notes: 2026-12-wildfire-mitigation-mistakes-businesses

Not client facing. Never paste into the Google Doc.

## Scope

Listicle-style explainer for BC businesses, municipalities and property managers covering six common wildfire mitigation mistakes made before fire season (late start, the 1.5 m Immediate Zone, equipment not matched to water supply, untested systems, high risk activity rules for their own work, one-and-done assessments and plans), each with the fix. Fills BLOG Masterlist, Spiedr tab, December 2026 (approved). Drafted 2026-11-30 with the `agency-blog-writer` skill.

## Image Note

Use real SPIEDR photos from the client's media library only (or a client site photo with permission). Never AI-generated images, no overlaid text. Three placements in the draft (cluttered yard, cleared gravel perimeter, spring test run). If no pallet-against-wall photo exists, swap image 1 for any SPIEDR sprinkler kit staged at a commercial building. GBP image must be at least 400x300 px (`sprinkler-tower.jpg` fails at 384x336).

---

## GBP Post

Before the 2027 fire season, check your site for the wildfire mitigation mistakes that catch BC businesses most often. Pallets, bins and mulch piled within 1.5 metres of a building give embers somewhere to land, which is why FireSmart BC recommends keeping that zone non-combustible. Sprinkler kits and roof systems only help if the water source, pump and hoses can actually feed them, and equipment that has sat in storage since fall needs a full test run with water flowing, not a quick look.

Your own work counts too. In BC, grinding, spark-producing tools and mechanical land clearing near forest or grassland are high risk activities from March 1, with fire danger checks and fire watches required as ratings rise.

Our new guide walks through six common gaps on commercial and municipal sites and how to fix each one in the off-season. No system guarantees a building will survive a wildfire, but good preparation improves the odds.

CTA button: **Learn more** → [blog URL]

*(Approx. 1,000 characters. Image: real SPIEDR photo of a sprinkler kit or SPU staged at a commercial building, at least 400x300 px.)*

---

## Facebook Post

Is your site really ready for next fire season? Our new guide covers the wildfire mitigation mistakes BC businesses make most often, from pallets stacked against walls to sprinklers that haven't run since last summer, and how to fix each one before spring. [blog URL]

#WildfirePreparedness #FireSmartBC #WetFuelWontBurn

## LinkedIn Post

Site managers, facilities leads and municipal staff: winter is the best time to close wildfire gaps. Our new guide covers six common mitigation mistakes on BC commercial sites, including the 1.5-metre building perimeter, matching sprinklers to your water supply and the high risk activity rules that apply to your own work from March 1. [blog URL]

#WildfireMitigation #EmergencyPlanning #BCWildfire

(CLIENT.md lists Facebook and LinkedIn; no Instagram account on file, so no Instagram post.)

---

## Implementation Notes

- **Publishing:** author = client admin account; categories (wildfire preparedness / Wildfire Management, match the Sept 2026 posts); Quick Answer as the one-cell table styled like /blog/wildfire-protection-critical-infrastructure/ (post 8921); FAQ through a new Easy Accordion group "FAQ for Common Wildfire Mitigation Mistakes Businesses Make Before Fire Season" with Schema Markup on, then `<h2>Frequently Asked Questions: Wildfire Mitigation Mistakes</h2>` + `[sp_easyaccordion id="…"]` (a person must create the group in wp-admin). Unwrap any google.com/url links after pasting from Docs. Yoast focus keyphrase: "wildfire mitigation mistakes". Remove empty headings.
- **Schema:** FAQPage via Easy Accordion (schema on). Article via Yoast default. No HowTo (not one linear procedure). No JSON-LD in the draft.
- **Timing:** publish in December as scheduled. "wildfire mitigation" holds steady year round (40/mo); FireSmart terms climb from March, so the post has time to index before spring.
- **Client placeholder:** `[SPIEDR TO CONFIRM: whether SPIEDR offers pre-season inspections or test runs of systems it has supplied.]` in the closing section. If yes, add one sentence; if no, delete the placeholder.
- **Phone:** 604-812-3473 is in the site header and schema. The Aug 2025 evacuation post shows 1-800-555-2739 (looks like a placeholder); confirm the CTA number with the client as for the Oct and Nov posts.
- **Not claimed:** "FireSmart/FIREWISE accredited" (on the consulting page but flagged *confirm* in CLIENT.md), "98% of trailers", "protects 50 homes", any ember ignition percentage (FireSmart materials cite one, but it wasn't on the page we link, so it was left out), any outcome guarantee.

### Cannibalization check (post sitemap, 96 URLs, fetched 2026-11-30)

No existing post targets "wildfire mitigation mistakes" or a mistakes/common-errors angle. Closest overlaps, all linked rather than repeated:
- /blog/wildfire-risk-assessment-annual-review/ (Feb 2026): annual review checklist. Linked in the intro; Mistake 6 only says to review, doesn't repeat its audit steps.
- /blog/wildfire-readiness-drills-business/ (Sep 2026): drills, OHS 4.13 to 4.16. Mistake 6 links to it in one line; this post doesn't cite OHS.
- /blog/what-to-look-for-when-hiring-a-wildfire-mitigation-consultant/ (live 2026-10-28): linked from Mistake 3.
- /blog/firesmart-your-property-with-wildfire-mitigation/ (Jun 2025): FireSmart plus SPIEDR systems. Linked from Mistake 2. Note: that post still uses "30 metres" defensible-space language and old zone names; the Home Ignition Zone was remodelled (Immediate 0 to 1.5 m, Intermediate 1.5 to 10 m, Extended 10 to 30 m, old Zone 3 dropped). Worth a refresh.
- /blog/wildfire-preparedness-in-winter/ (Nov 2025) and /blog/winter-wildfire-safety-british-columbia/ (Dec 2025): off-season prep. The first is linked from Mistake 1; this post keeps the calendar to one paragraph.
- /blog/maintenance-tips-for-wildfire-protection-equipment-in-british-columbia-canada/ (Oct 2024): linked from Mistake 4; this post doesn't repeat cleaning or storage steps.
- /blog/defensible-space/ (Jan 2024): uses US-style feet zones (0 to 5 ft, 5 to 30 ft, 30 to 100 ft). Not linked because it conflicts with FireSmart BC metric zones. **Recommend updating it to FireSmart BC zones.**
- Not yet live: the Nov 2026 evacuation post. Once it is, add a link from Mistake 6's last paragraph ("leaving when an evacuation order is issued").

### Links

- **Internal (12 distinct, all returned 200 on 2026-11-30):** /blog/wildfire-risk-assessment-annual-review/, /blog/wildfire-preparedness-in-winter/, /blog/firesmart-your-property-with-wildfire-mitigation/, /sprinkler-kits/, /roof-sprinkler-system/, /spiedr-fire-pump-protection-systems/, /blog/what-to-look-for-when-hiring-a-wildfire-mitigation-consultant/, /blog/maintenance-tips-for-wildfire-protection-equipment-in-british-columbia-canada/, /wildfire-fighting-training/, /blog/wildfire-readiness-drills-business/, /services/wildfire-consulting/, /contact-us/. Above the 5 to 7 target, but each sits where the reader needs it; Andrew can trim. Three point at product pages that support the Phase 1 linking work.
- **External (2), opened and checked 2026-11-30, open in new tab with rel="noopener noreferrer":**
  - FireSmart BC, "The Home Ignition Zone, Remodelled": https://firesmartbc.ca/the-home-ignition-zone-remodelled/ (Immediate 0 to 1.5 m, no woody debris or mulch; Intermediate 1.5 to 10 m, fire-resistant plants, remove combustibles; Extended 10 to 30 m, branches removed to 2 m, thin crowns). Page shows no publish date.
  - Province of BC, High risk activities (last updated 2026-02-25): https://www2.gov.bc.ca/gov/content/safety/wildfire-status/prevention/for-industry-commercial-operators/high-risk-activities (300 m of forest/grass land; March 1 to before November 1 unless snow covered; determine Fire Danger Class; Class III one-hour fire watch; Class IV two-hour fire watch; work stoppage after sustained IV/V). Linked twice (Mistake 1 and Mistake 5); counts once.

### Keyword data

- Google Ads Keyword Planner, Canada, 12-month average to Oct 2026: wildfire mitigation mistakes 0 (no reported volume, like the Oct and Nov primaries; AEO/long-tail target from the approved masterlist title), wildfire mitigation 40, wildfire prevention 110, firesmart 720, firesmart bc 720, firesmart canada 590, wildfire preparedness 50, wildfire sprinkler system 50, firesmart assessment 30, defensible space 30, home ignition zone 30, wildfire risk assessment 20, wildfire mitigation plan 10.
- **Semrush:** returned "no API units" on 2026-11-30, so no Semrush volumes and no PAA (phrase_questions) pull. FAQs are built from the timing, FireSmart-for-commercial and sprinkler-guarantee questions implied by the Keyword Planner cluster. Rerun phrase_questions for "wildfire mitigation" and "firesmart" when units return and check the FAQ against it.

### Review pass log

**Review pass 1 changes**
- Meta description was 145 characters; rewritten to 155.
- Removed invented client experience: intro said "the mistakes we see most often" and FAQ 4 opened "In our experience". Both rewritten without first-person claims; FAQ 4 now asks for the quickest fix rather than the "most commonly missed" step.
- Moved the primary keyword into the intro's first sentence (it was past word 100).
- Softened "The biggest mistake is timing" (unsourced superlative).
- Fixed a borderline anthropomorphism ("embers don't care whether...").
- High risk activities sentence reworded to match the source exactly (rules for work near forest or grassland apply from March 1).
- Replaced the keys/radio-channel examples in Mistake 6 because the drills post already uses them; dropped the duplicate emergency-response-plan link (13 to 12 internal links).
- Cut an invented specific in FAQ 4 ("a loader can clear it in a day or two").
- Quick Answer ending changed to avoid repeating the "July" line used in the conclusion.

**Review pass 2 changes**
- Softened remaining unsourced absolutes: "Most businesses" to "Many businesses", "matters more than the forest" to "deserves as much attention as", "One of the costliest mistakes" to "The first mistake".
- Rewrote the no-guarantee paragraph in Mistake 6: the "which is why people always leave first" logic didn't follow; now says preparation never replaces leaving under an evacuation order.
- Conclusion kept the keyword but scoped it to "the mistakes in this guide" instead of a blanket "most mistakes".
- Removed a repeated "usually" in FAQ 4.
- Rechecked: 0 em/en dashes, title 56, meta 155, 8 H2s (6 mistakes + close + FAQ), keyword 5 times (H1, Quick Answer, intro, close, FAQ heading), ~1,700 words including FAQ, every internal URL 200, both external pages reopened and the figures matched, no competitors named or linked, only services on the live site (consulting, sprinkler kits, roof sprinklers, pumps, training via Firestorm), BC/Canadian sources only.
