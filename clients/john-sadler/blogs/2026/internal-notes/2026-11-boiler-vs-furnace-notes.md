# Internal notes: 2026-11-boiler-vs-furnace

Not client facing. Never paste into the Google Doc.

## Scope

> **EDITOR ONLY (remove before publishing):** This is a head-to-head comparison guide that helps a BC homeowner choose between a gas furnace and a boiler. It covers how each system heats, a comparison table, when each makes sense (including dual fuel heat pumps for ducted homes and ductless heat pumps or combi boilers for hydronic homes), switching between systems, the Navien hydro-furnace middle option, running costs and upkeep, then leads into furnace and boiler installation.
>
> **Masterlist slot:** proposed-topics row 2 ("Boiler vs. Furnace: Which Heating System Is Right for Your BC Home?"), assigned to the November 2026 #2 slot (assumption, PM to confirm). Drafted 2026-11-30.

## Image Note

*All images must be real John Sadler job photos. Never use AI-generated images.* Three placements: a new boiler install, a high-efficiency furnace with PVC venting, and a hydronic baseboard. Ask Tina for boiler-room and furnace install shots, or check the client's Instagram.

---

## GBP Post

Boiler or furnace? If your home has ducts, a new furnace can share them with a heat pump for cooling. If you have baseboards or radiant floors, a new boiler or combi boiler keeps what already works and can handle your hot water too. Our new guide compares both for Surrey, White Rock and Langley homes.

**Q: Can I get air conditioning if I have a boiler?** Yes. Most boiler homes add cooling with a ductless mini-split heat pump.

**Q: Does a combi boiler replace a hot water tank?** Yes. One wall-hung unit heats your home and your tap water.

**CTA button:** Learn more (link: [blog URL])

---

## Facebook Post

Boiler or furnace: which one makes sense for your home? Our new guide compares comfort, cooling options, hot water and upkeep, and explains when switching is worth it: [blog URL] #SurreyBC #HomeHeating

## Instagram Post

Ducts or baseboards? That one question decides most boiler vs furnace choices. Our new guide breaks down the rest. Link in bio. #SurreyBC #WhiteRock #Langley #HomeHeating

---

## Implementation Notes

- **Keyword data:** Google Ads Keyword Planner, Canada, pulled 2026-11-30. "boiler vs furnace" = 320/mo (close variant "furnace vs boiler"), peaking at 480 in October. The brief's 1,600 is not Canada Keyword Planner data (likely Semrush or another database); we used Keyword Planner because Semrush API units were exhausted on 2026-11-30.
- **People Also Ask:** no live PAA pull (Semrush `phrase_questions` returned "no API units" on 2026-11-30). FAQs were built from Keyword Planner question variants ("is a boiler better than a furnace", "difference between boiler and furnace", "boiler vs furnace cost") and common homeowner questions. Re-check with Semrush once units are restored.
- **Title:** shortened from the proposed "Boiler vs. Furnace: Which Heating System Is Right for Your BC Home?" (too long for a 50 to 60 character title tag). H1 matches the title tag minus the brand, same as Nov #1.
- **Cannibalisation check (2026-11-30, post sitemap, 90 posts):**
  - No existing post targets "boiler vs furnace".
  - /blog/furnace-boiler-repair-what-do-i-need/ explains how to tell which system you have. This post links to it in the intro and doesn't repeat the identification steps.
  - /blog/heating-with-heat-pump-or-furnace/ compares heat pump vs furnace (different comparison). /blog/right-boiler-system-for-me/ compares boiler types. /blog/having-a-furnace-may-save-you-money-heres-how/ (2018) touches on furnace benefits. None compete for this keyword.
  - Overlap with Dec #1 (new furnace cost): both mention the FortisBC dual fuel rebate. This post keeps it to one sentence plus an FAQ about boiler eligibility; the cost post holds the full requirements.
- **Schema:** FAQPage for the five FAQs, Article (BlogPosting) for the post.
- **Internal links (11 distinct pages, all returned 200 on 2026-11-30):** /blog/furnace-boiler-repair-what-do-i-need/, /fortisbc-rebates/, /services/heating-cooling/furnace-installation/, /services/plumbing/radiant-in-floor-heating/, /combi-boiler/, /services/heating-cooling/heat-pumps/ (lists ducted, ductless mini-split and dual fuel installs), /blog/afue-ratings-explained/, /blog/furnace-service-frequency/, /blog/annual-boiler-service/, /boiler-installs-replacement/, /contact-us/, plus the phone link.
- **External link (1), verified 2026-11-30:** Navien, "Hydro-furnace vs. gas furnace: what's the difference?" (navieninc.com). Supports: hydro-furnace heats water first, then air through a hydronic coil; combustion kept out of the airstream; 15% to 100% modulation. Open in a new tab with rel="noopener noreferrer".
- **Rebate facts (FortisBC dual fuel rebate page, checked 2026-11-30):** installs on or after October 15, 2026; existing gas furnace at least 15 years old and the primary heat; new central ducted air source heat pump plus new high-efficiency gas furnace. No dollar amounts quoted, per the brief.
- **Client page discrepancy to fix (not this post):** /fortisbc-rebates/ says the dual fuel system must switch to the furnace "at 2°C or lower". FortisBC's page says Lower Mainland and Vancouver Island systems must be set to 5°C or lower (2°C applies to the Southern Interior and northern BC). The page's FAQ also says heat pump rebates can be stacked, while FortisBC says the dual fuel rebate can't be combined with other FortisBC, provincial or federal programs. Flag to Andrew.
- **Placeholders (2):** whether they currently supply and install the Navien NPF hydro-furnace (their 2024 case study shows one install, outside the service area, so it isn't named here); typical days for a like-for-like replacement.
- **Colin to confirm:** the maintenance bullet (boiler pressure, pump and water quality checks); the comfort claims in the table (hydronic slower to warm up, quieter); "radiant in-floor heating only works with a hydronic or electric system".
- **Left out or not verified:** no prices, no lifespan figures (only source was the client's own post), no efficiency regulation dates, no claims about how common each system is locally.
- **Publish timing:** seasonal interest peaks October to January. Publish once approved.

## Review pass 1 changes (2026-11-30)

- Removed the "Which Should You Choose?" H2: it repeated the furnace/boiler sections and pushed H2s to 9. Folded its hot-water-tank point into the combi bullet.
- Rewrote two unverified local-prevalence claims ("many older homes have hot water baseboards and newer ones usually have forced air"; "Many boiler homes in Surrey run this way").
- Added a third image placement (hydronic baseboard) to meet 1 image per 400 to 500 words.
- Corrected the meta description count (154, not 155).

## Review pass 2 changes (2026-11-30)

- Fixed a repeated sentence in the combi boiler bullet.
- Changed "Someone in your home has allergies" to "You want filtered air" (avoids a health claim).
- Removed "homeowners ask us about" (unverified client-experience claim) from the table intro.
- Softened the absolute running-cost claim; made "Navien Certified Service Specialists" consistent; FAQ wording "No, not for this rebate"; "best fit" changed to "right fit".
- Final checks: 1,685 words, title 57, meta 154, "boiler vs furnace" 5 times, 8 H2s, 3 images, 0 em/en dashes, 11 internal + 1 external link.
- **Review:** run the blog-review-prompt in a fresh chat before sending to the editor.
