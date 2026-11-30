# Internal notes: 2026-11-wildfire-evacuation-planning

Not client facing. Never paste into the Google Doc.

## Scope

Planning guide (how-to) for operators of large properties and remote operations in BC (camps, industrial sites, resorts, ranches, remote communities) on building a wildfire evacuation plan: official BC evacuation stages and site triggers, egress routes, headcount and WorkSafeBC duties, communications, shutdown and protecting structures left behind, and testing the plan. It does not repeat the homeowner evacuation-alert checklist or the drills post. Fills BLOG Masterlist, Spiedr tab, Nov 2026 (row 32). Drafted 2026-10-23; internal sections moved here 2026-11-30.

## Image Note

Use real SPIEDR photos from the media library (or a client site photo with permission) only. Never use AI-generated images, and no images with overlaid text.

---

## GBP Post

Wildfire evacuation planning looks very different on a large or remote site. A camp at the end of a forestry road, a resort full of guests or a ranch with livestock can take hours to empty, often with one way out and no cell service.

A solid plan sets your own triggers well ahead of official evacuation alerts and orders, maps at least two routes out, keeps a live headcount of every worker, contractor and guest, and uses radios or satellite communication when the towers go down. For employers, WorkSafeBC's OHS Regulation also requires a risk assessment, written evacuation procedures where needed and an emergency drill at least once a year.

The last step before you leave is protecting what stays behind. SPIEDR's structure protection units and sprinkler systems are designed to run without anyone on site, so the crew can leave first. Our new guide walks through each step for BC sites.

CTA button: **Learn more** → [blog URL]

*(Approx. 900 characters. Image: real SPIEDR photo of a sprinkler trailer or SPU deployed at a remote site, at least 400x300 px.)*

## LinkedIn / Facebook Post

If your site has one access road, no cell service and dozens of people on it, a household evacuation checklist won't cut it. Our new guide covers wildfire evacuation planning for camps, resorts, ranches and industrial sites in BC: earlier triggers, backup routes, headcounts, WorkSafeBC duties and protecting the buildings you leave behind. [blog URL]

#WildfireEvacuation #EmergencyPlanning #BCWildfire

## Instagram Post

How long would it take to get everyone off your site with one road out? Our new guide covers wildfire evacuation planning for remote BC operations. Link in bio.

#WildfireEvacuation #BCWildfire #WildfirePreparedness #WetFuelWontBurn

---

## Implementation Notes

- **Schema:** FAQPage via the Easy Accordion plugin with schema switched on (Andrew's standing rule). Article schema via Yoast default. HowTo schema isn't recommended here because the steps aren't a single linear procedure. No JSON-LD in this draft.
- **Publishing:** set author to the client admin account, add categories (wildfire preparedness, Wildfire Management), build the Quick Answer as the one-cell table used on /blog/wildfire-protection-critical-infrastructure/ (post 8921; CLIENT.md publishing checklist, 2026-10-28). FAQ: create an Easy Accordion group "FAQ for Wildfire Evacuation Planning for Large Properties and Remote Operations" (Schema Markup on), then `<h2>Frequently Asked Questions: Wildfire Evacuation Planning</h2>` + `[sp_easyaccordion id="…"]`; never ship native `<details>` markup. Unwrap google.com/url links after pasting from Docs, and remove empty headings. Set the Yoast focus keyphrase to "wildfire evacuation planning". Masterlist slot is Nov 2026. Search interest in evacuation terms is near zero in fall and peaks July-August, so publishing now gives it time to index before the 2027 season.
- **Cannibalization check (post sitemap, 2026-10-23):** evacuation is already crowded on spiedr.com. Six live posts overlap:
  - /blog/what-to-do-in-a-wildfire-evacuation/ (Aug 2025): homeowner/property-owner actions under an alert. Linked in the intro; this draft doesn't repeat its checklist.
  - /blog/preparing-for-wildfire-evacuation/ (Mar 2022) and /blog/prepare-for-evacuation/ (Aug 2020): household prep, packing and pets. Not linked, to avoid sending commercial readers to homeowner content. **Recommend consolidating these two into /blog/what-to-do-in-a-wildfire-evacuation/ with 301s** (same household intent, three URLs).
  - /blog/emergency-evacuation-planning-pet-owners/: pets only. No overlap.
  - /blog/wildfire-emergency-response-plan-business/ (Apr 2024): general business emergency plan with a short evacuation section. This draft goes deeper on evacuation for large and remote sites and links to it as the umbrella plan.
  - /blog/wildfire-readiness-drills-business/ (Sep 2026): drills, already cites OHS sections 4.13-4.16. This draft keeps testing to one short section and links to it.
  - Differentiator: this is the only post targeting site-scale evacuation (triggers, egress, headcount, comms, shutdown) for remote and large properties.
- **Internal links (8 distinct):** /blog/what-to-do-in-a-wildfire-evacuation/, /blog/wildfire-protection-farms-ranches-bc/, /structural-protection-unit/, /sprinkler-trailers/1-km-wetline/, /blog/wildfire-readiness-drills-business/, /blog/wildfire-emergency-response-plan-business/, /services/wildfire-consulting/, /contact-us/. The Oct consultant post went live 2026-10-28 at /blog/what-to-look-for-when-hiring-a-wildfire-mitigation-consultant/ (not the /blog/hiring-wildfire-mitigation-consultant/ slug in the draft, which 404s). Optional: link it from the closing section when this post is published. All 8 internal URLs rechecked 2026-11-30: 200.
- **External links (3), all opened and checked 2026-10-23:**
  - BC Wildfire Service, How do evacuation orders and alerts work? (2022-08-08): https://blog.gov.bc.ca/bcwildfire/how-do-evacuation-orders-and-alerts-work/
  - PreparedBC, Emergency evacuee guidance for the public: https://www2.gov.bc.ca/gov/content/safety/emergency-management/preparedbc/evacuation-recovery/evacuee-guidance (stage definitions, tactical evacuation, warning about staying under an order)
  - WorkSafeBC, OHS Regulation Part 4: https://www.worksafebc.com/en/law-policy/occupational-health-safety/searchable-ohs-regulation/ohs-regulation/part-04-general-conditions (s. 4.13 risk assessment and written procedures; s. 4.14 annual drills with records; s. 4.16 instruction)
  - Three is one over the skill's 1-2 target. Kept because Andrew's rule is that every factual claim links to its exact source page. Open in a new tab with rel="noopener noreferrer". All three reopened 2026-11-30 and still say what the draft cites. EmergencyInfoBC is named but not linked (it's a live-status site, not a source for a claim). Add a link to https://www.emergencyinfobc.gov.bc.ca/ if Andrew wants it.
- **Claims left out:** no evacuation timing statistics, insurance figures or "protects X homes" product claims. The fridge-magnet and 60-guest examples are illustrative, not data. The draft says sprinklers improve odds and never promises a building will survive.
- **Checked but not used:** PreparedBC's advice to keep your fuel tank at least half full appears in a search summary, but it wasn't on the evacuee guidance page itself, so the draft says "vehicles fuelled" without a figure.
- **Competitors:** none named or linked.
- **Open questions for Andrew / client:**
  1. Does SPIEDR help clients write evacuation plans as part of consulting (the consulting page lists "Create Fire Plans & Operating Procedures")? If yes, the CTA can say so directly.
  2. Confirm the SPU, roof sprinkler and 1 KM WETLINE™ descriptions ("run without anyone on site") match how SPIEDR wants these products positioned. The Aug 2025 post says "most systems are designed to be self-operating once activated."
  3. Confirm phone 604-812-3473 for the CTA (see the note in the Oct draft about the 1-800 number on the Aug 2025 post).
- **Keyword data:** Semrush returned "no API units" on 2026-10-23, so no Semrush volumes or PAA (phrase_questions) pull. Volumes above are Google Ads Keyword Planner, Canada, 12-month average. The FAQ is built from Keyword Planner question variants ("what is an evacuation alert", "evacuation alert meaning") and the evacuation-order cluster, not a PAA pull. Rerun phrase_questions when units are available.

### Review pass log (2026-11-30)

**Review pass 1 changes**
- Moved everything internal out of the client-facing file into this notes file, per the client-facing-blog-drafts standard: the EDITOR ONLY scope line, the image-sourcing note, the GBP post, the LinkedIn/Facebook and Instagram posts and the implementation notes. The client file now holds only title tag, meta, slug, keywords/intent and the post.
- "Evacuation Rescinded" bullet said "some sites may still face road closures or restricted access", which isn't on the PreparedBC page it sits under. Reworded as our own planning advice (plan the return, check buildings, fuel and equipment first).
- "Many camps, ranches and resorts in the BC Interior rely on one road" (unsourced generalisation) softened to "often rely on one road".
- Removed an invented timing claim ("a five-minute task ... not an hour-long scramble") and added `[SPIEDR TO CONFIRM: that structure protection units, roof sprinklers and the 1 KM WETLINE™ can be positioned as running unattended once started.]` (open question 2 below).
- FAQ heading renamed to "Frequently Asked Questions: Wildfire Evacuation Planning" to match the Easy Accordion publishing format.
- Updated the publishing note: Quick Answer reference is now post 8921 (critical infrastructure), plus the Easy Accordion and Docs-link steps from CLIENT.md.

**Review pass 2 changes**
- Reopened all three external sources (BCWS evacuation blog 2022-08-08, PreparedBC evacuee guidance, WorkSafeBC OHS Part 4): stage definitions, tactical evacuation (typically RCMP or local police), the warning about staying under an order, and OHS 4.13/4.14/4.16 all match the draft. No changes needed.
- Checked: 0 em/en dashes; title 56 and meta 153 characters; primary keyword 5 times in the post; ~1,890 words including FAQ; all 8 internal URLs 200; no competitors; BC sources only; no outcome guarantees (sprinkler line says no system guarantees a structure will survive).
- Left as is, for Andrew: the post has 9 H2s (7 sections + close + FAQ), one over the skill's 4 to 8. Merging two sections would be a structural rewrite, so it wasn't done in a conservative pass.
- Social: CLIENT.md lists Facebook and LinkedIn but no Instagram account. The Instagram post was kept from the original draft; drop it if SPIEDR has no Instagram.
- GBP post line "structure protection units and sprinkler systems are designed to run without anyone on site" carries the same client confirmation as open question 2.
