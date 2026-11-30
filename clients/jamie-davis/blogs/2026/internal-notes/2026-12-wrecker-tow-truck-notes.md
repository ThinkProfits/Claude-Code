# Internal notes: What Is a Wrecker Truck and When Is One Called? (Dec 2026)

Client-facing draft: `../2026-12-wrecker-tow-truck.md` (and `.docx`). Never upload this file to the client doc.

**Scope line:** Informational explainer on what a wrecker tow truck is versus a carrier/flatbed, the four types (light, medium, heavy, rotator), the scenarios that need one (rollovers, jackknifed semis, off-road extractions, accident scenes, load shifts), how air cushion recovery works, why not every tow company runs heavy wreckers, what to tell dispatch, and a CTA built on Jamie Davis Towing's heavy recovery and air cushion capability. Fills BLOG Masterlist, Jamie Davis tab, December 2026 ("Wrecker Truck explainer", approved per brief). Cluster: Vehicle Recovery. Drafted 2026-11-30.

**Image note:** Real Jamie Davis Towing photos only, never AI or stock (CLIENT.md section 8: use the client's own site images until new photos arrive). Placement 1 (heavy wrecker, boom raised): ask the client, or reuse a show-era recovery photo they approve. Placement 2: existing site photo `Jamie-Davis-Heavy-Duty-Crane.jpg` (media ID 3637). Placement 3 (air cushions under an overturned trailer): this needs a real client photo; if none exists, drop the placement rather than use stock. Fresh fleet photos are still outstanding.

---

## GBP Post

**Post type:** Standard. **Suggested CTA button:** Call now (1-877-869-8440), or "Learn more" linking to the blog once it's published.

What is a wrecker tow truck, and when do you need one? A wrecker is built to recover vehicles, not just carry them: it uses a boom and winches to upright rollovers, straighten jackknifed semis and pull vehicles back up from embankments. Jamie Davis Towing runs heavy duty recovery 24/7 across BC, including air cushion recovery for overturned trucks and trailers. Call 1-877-869-8440.

**Image:** `Jamie-Davis-Heavy-Duty-Crane.jpg` (media ID 3637) or a fresh heavy wrecker photo from the client.

---

## Facebook Post

What's the difference between a wrecker and a regular tow truck? Our new guide explains the light, medium, heavy and rotator wreckers, when each one gets called, and how air cushion recovery is used to upright an overturned trailer. Read it here: [BLOG URL] #HeavyRecovery #BCHighways

---

## Instagram Post

A wrecker doesn't just tow. It lifts, winches and uprights vehicles a regular truck can't reach. Our new guide covers the types, when one gets called and how air cushion recovery works. Link in bio. #HeavyRecovery #WreckerLife #HighwayThruHell #JamieDavisTowing

---

## Implementation Notes

- **Status:** Draft for Andrew's review, then client approval. Don't publish without client sign-off.
- **Placeholder to resolve before sending to the client:** `[JAMIE DAVIS TO CONFIRM: number of rotators, boom capacity and which yards they run from]` in the CTA section. The live site never says Jamie Davis Towing owns a rotator (only the cost post mentions rotators generically), and CLIENT.md marks the heavy equipment list "confirm" ("rotators, cranes, air-cushion recovery, heavy lift up to 130 tons"). The audit found a branded query "does jamie davis still have a rotator" (87), so a confirmed answer here also has AEO value. If the client doesn't confirm, delete the sentence; the rest of the CTA stands on confirmed services.
- **Confirmed client capabilities used (live `/heavy-duty-towing-services/`, fetched 2026-11-30):** 24/7 heavy-duty wrecker team; services listed include rollover and jackknife recovery, crane and lifting services, load shift correction and cargo transfers, off-road and steep terrain recovery, air cushion recovery, and train derailment and rail wreckers; the page says they "bring in specialized equipment such as cranes and air cushion recovery systems to lift and upright heavy vehicles". Official BCAA contractor and direct-to-BCAA billing: same page. Commercial page: semis, school buses, dump trucks; light, medium and heavy-duty tow trucks. Location list (Hope, Chilliwack, Langley, Golden) matches the approved October post; Calgary left out per the Calgary rule.
- **Keywords:** primary "wrecker tow truck" 320/mo (Google Ads Keyword Planner, Canada, 2026-11-30; brief's masterlist figure was 260, KD 12). Used 5 times including two H2s (title tag, Quick Answer, intro, Types H2, CTA, FAQ H2 by substring). Secondary: wrecker service 50, towing and recovery 90 (brief: 170), accident towing 70, heavy wrecker 260, rotator tow truck 170, types of tow trucks 110, what is a wrecker 30, wrecker tow truck near me 10 (brief: 110), air cushion recovery 10 (brief: 20). "Wrecker tow truck near me" isn't used verbatim: it reads unnaturally in an explainer and is a local-pack term better served by the heavy-duty page. Keyword Planner groups "wrecker truck" (18,100) with "tow truck"/"truck towing near me", so treat that figure as a close-variant cluster, not a real "wrecker" volume.
- **PAA / questions:** Semrush `phrase_questions` couldn't run (account out of Semrush API units on 2026-11-30). FAQ questions come from Keyword Planner question-style queries ("what is a wrecker", "what is a rotator tow truck") and the brief's AEO angle (air cushion recovery), plus "who pays" (ICBC/BCAA/private-pay rule) and "how long". Re-check with `phrase_questions` (database `ca`) when units are back.
- **Cannibalization check (2026-11-30):** post sitemap has 3 live posts (tow-truck-cost-bc, flatbed-vs-regular-tow-truck, blog-car-stuck-in-snow) and the page sitemap has 3 blog-style pages (motorcycle towing, breakdown safety, winter tire law). None targets "wrecker". The flatbed post covers flatbed vs wheel-lift; this post links to it and doesn't repeat it. `/heavy-duty-towing-services/` uses "wrecker services" commercially; this post is informational and links to it as the conversion page. `/train-derailment-recovery-services/` owns "railway wrecker" (GSC pos 2.6); this post mentions rail wreckers in one sentence and links there, so it shouldn't compete. Watch item: the proposed Jan to Apr 2027 "heavy duty recovery / rotator tow truck" topic overlaps this post's rotator section. Re-angle it (e.g. semi truck recovery on BC passes) or drop "rotator tow truck" as its primary.
- **Internal links (7 distinct, all HTTP 200 on 2026-11-30):** homepage (company name in intro), `/blog/flatbed-vs-regular-tow-truck/`, `/towing-services/`, `/train-derailment-recovery-services/`, `/heavy-duty-towing-services/`, `/blog/tow-truck-cost-bc/`, `/commercial-towing-services/`. No links to unpublished posts.
- **External link (1):** ICBC "Towing & Storage Rate Payment Schedule: Heavy Duty", effective December 15, 2025 (`https://www.partners.icbc.com/assets/7DJyqLyQn20gfRA8Pc4JRO/heavy-duty-towing-storage-rate-payment-schedule-dec2025.pdf`, fetched and read 2026-11-30). It supports: heavy duty Category 3 = 6,301 to 9,072 kg GVWR, Category 4 = 9,073 kg GVWR and above; Category 4 hydraulic trucks have tandem drive rear axles, a hydraulic extendable boom and a hydraulic under-lift or wheel-lift; Heavy Duty Rotator = tandem drive rear axles, rotating hydraulic extendable boom with a minimum 35-ton lifting capacity, hydraulic under-lift or wheel lift; Recovery rate covers winching from a ditch or embankment before hook-up and winch-line extensions; Recovery Scene Coordinator applies to complex recoveries that meet WorkSafeBC requirements (scene assessment and safety plan). ICBC uses "tons"; kept as written. Re-check the PDF is still current at publish.
- **Facts written as general industry description (no statistic, no source needed):** wrecker vs carrier definitions, light/medium vehicle examples, how air cushion recovery works (low-pressure cushions inflated in stages, load spread over a wide area, wrecker lines controlling the far side). No numbers were used for air cushions because no BC or manufacturer source was verified. Left out: light/medium ICBC weight bands (the light/medium schedule PDF didn't download), any rotator capacity for Jamie Davis's own fleet, response times, recovery durations in hours beyond "several hours", crash statistics.
- **Rules applied:** no em or en dashes; BC sources only; no competitors; no "best"/"industry-leading"; no promised arrival times; 911 first when anyone is hurt or lanes are blocked; ICBC, BCAA and private-pay all covered in the "who pays" FAQ; toll-free number only; company name linked to the homepage; FAQ is the last section with H3 questions and no heading question repeated.
- **Schema (at implementation, not in the draft):** FAQPage via the Elementor Toggle widget with FAQ schema enabled (FAQ titles as H3). BlogPosting via Yoast.
- **WordPress build:** duplicate `/blog/tow-truck-cost-bc/` (Andrew's format), set the post title field, author Jamie Davis, pick a category (closest existing: "Roadside Assistance & Auto Towing"; Andrew may want a new "Heavy Recovery" category), Quick Answer block near the top.
- **Title tag vs H1:** H1 is the masterlist title. The title tag leads with the primary keyword. Meta is 152 characters (inside both the skill's 150 to 160 and Andrew's under-155 rule).

## Review pass 1 changes (2026-11-30)

- **Cut length:** first draft ran about 2,110 words (over the 2,000 cap). Trimmed the intro, the rail paragraph, the dispatch section and the CTA to about 1,960.
- **Removed an unverifiable claim:** the intro said Jamie Davis Towing had worked "since well before *Highway Thru Hell*"; the founding date is unresolved (2002 vs 2005 in CLIENT.md), so it now just says the post is based on the kind of recoveries the company handles and that viewers first saw on the show.
- **"Bases in Hope, Chilliwack, Langley and Golden" changed to "serving"**: only Hope and Golden have street addresses on the site; Chilliwack and Langley are service areas with phone numbers.
- **FAQ repeated body topics:** "Is a wrecker the same as a tow truck?" mirrored the first H2, and "What is air cushion recovery?" mirrored the air cushion H2. Replaced them with "Do I need a wrecker or a flatbed for my car?" and "Does Jamie Davis Towing offer air cushion recovery?" (a branded AEO answer, confirmed on the live heavy duty page).
- **"Who pays" FAQ rewritten** to cover ICBC claims, private pay or the owner's insurer/roadside plan, and BCAA direct billing, replacing a vague line about fleet insurers.
- **CTA rebuilt** to lead with confirmed services from the live heavy duty page, with the rotator claim isolated in one `[JAMIE DAVIS TO CONFIRM]` placeholder. Removed a "long-distance transport" promise from the commercial link sentence.
- **ICBC wording tightened** to match the PDF: "recovery" billed separately from the tow, rotator boom "can lift at least 35 tons".
- Meta description shortened from 160 to 152 characters so it also meets Andrew's under-155 rule.

## Review pass 2 changes (2026-11-30)

- **Quick Answer cut from four sentences to three** (skill: 2 to 3 sentences), keeping the primary keyword.
- **Intro:** replaced "a dead battery or a flat" (those are roadside calls, not tows) with "a car that won't start in a parking lot". Intro is 127 words with the primary keyword in the first 100.
- **Reduced stacked lists:** the "boom, winches and underlift" triple appeared three times; reworded the H2 version, and the rotator FAQ no longer repeats the body sentence word for word.
- **Accuracy:** "motorhomes" under medium duty became "smaller motorhomes" (large motorhomes are heavy units); "mean the same thing" became "often mean"; split the long ICBC sentence in two so the GVWR bands read clearly as towed-vehicle weights.
- **Client file cleanup:** moved the media ID/source note out of the second image placement into this file.
- **Final checks (script):** title tag 60 characters, meta 152, body about 1,935 words (H1 through FAQ, headings included, image notes excluded), primary keyword 5 times, zero em or en dashes, 8 H2s, 5 FAQs, 7 internal links and 1 external link all returning 200, Canadian spelling (kilometre).
