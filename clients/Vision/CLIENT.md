# Vision Plumbing Heating Cooling: client profile

> **Status:** DRAFT v0.1, 2026-10-06. Pending review by Francis.
> **Sources:** Slack (#vision-plumbing C052P7H4FUG, read in full 2025-10-06 to 2026-10-06 incl. threads; #gbp-post-approvals; #thinkprofits-ppc-team; DMs), Drive (Vision_Keyword_Tracking_Review_Aug2026, Vision AC Page Review July 2026, Vision_SEO_Priorities_June2026, Vision Mechanical Success Track 2023, Vision - PPC Monthlies), Semrush (domain overview CA), GSC (90 days), live site, repo.
> **Not checked:** Gmail (connector broken), BrightLocal (tool error, one attempt), Semrush Position Tracking (API returned "unable to charge units" on 2026-10-06, so the latest ranks are the 2026-08-28 export).
> **Related files:** [keywords.md](keywords.md), [vision-blog-faq-schema-handoff.md](vision-blog-faq-schema-handoff.md), `memory/gbp-brain-body-split.md`, `gbp-handoffs/week-of-*/gbp-handoff__vision_kelowna__*`.
> Facts marked *confirm* are unverified. Don't use them client-facing until checked.

## 1. Client overview

**Business**
- Family-owned plumbing, heating, cooling and gas company in Kelowna, BC. **Founded 1986, so 2026 is the 40th anniversary** (40th promos ran Jan–Nov 2026).
- Formerly **Vision Mechanical**. People still search the old name ("vision mechanical kelowna" is the #2 GSC query), and old Vision Mechanical listings caused the Apple Maps problem (section 12).
- Website: https://visionplumbingandheating.com
- Address: 2600 Acland Rd Unit 8, Kelowna, BC V1X 7J3 (old Leckie Road and Enterprise Way locations are closed; see section 12)
- Main phone: 250-470-9552 (use this in all content; CallRail swaps it dynamically). Email: info@visionplumbingandheating.com
- Office hours: **Mon–Fri 8–5** (Francis, 2026-12-04: "Vision closes at 5 p.m."; replaces the 2023 Success Track 8–4). Site advertises 24/7 emergency service. GBP Kelowna main hours still show 24/7 (Grok read-only check, 2026-12-04); fix pending.
- Slogan: "We see your solution." Use it where it fits.
- Reputation: 4.9 stars, 707 Google reviews (homepage widget, 2026-10-06). Best of Kelowna: gold for Best Plumber 2019–2021, 2023, 2024; silver 2025. Best HVAC: silver 2021–2024, bronze 2025. BBB A+.
- Timezone: Pacific

**Relationship**
- Long-standing client ("our client for years", Andrew, 2026-05-09). ThinkProfits built the current site (footer credit); the website programme dates to 2023 (Success Track 2023). Exact start date *confirm*.
- Slack channel purpose: "Plumbing Bundle".

**Client contacts**
- **Jean:** co-owner (with her husband). *Confirm current role in approvals.*
- **Brandi:** client lead and main day-to-day contact (brandi@visionplumbingandheating.com per the 2023 Success Track; *confirm still current*).
- **Brent:** reviews/approves blog content (Slack 2026-04-01, "brent was on vacation"). *Confirm role.*
- **HVAC manager** (name not captured): fact-checks HVAC content (Slack 2026-04-24).

**ThinkProfits team**
- Andrew Silbernagel: TP lead, account manager and PPC lead. Reviews every blog before it goes to the client.
- Francis Marc Uy: SEO lead
- Clarissa: admin and page builds
- Shawn Moore: cc'd on quality escalations (2026-05-09)

**Stack**
- WordPress on Kinsta (staging at `stg-visionplumbing-staging.kinsta.cloud`)
- **Elementor 4.2.4 + Elementor Pro**, Essential Addons, Mega Elements; Gravity Forms + reCAPTCHA; Google reviews widgets
- **WP Rocket 3.23.4**, set up 2026-10-03 (PageSpeed ~40 → 93). Watch for broken visuals, tracking or forms after updates.
- Theme: Rishi (Pro/Companion mentioned 2024-06). *Confirm.*
- CallRail (call tracking), Podium (reviews/messaging), ServiceM8 (CRM, from June 2024, *confirm*), Financeit (financing)
- Blog pipeline: Make.com scenario `6209699` "Vision Blog Draft Publisher [TEST - INACTIVE]" (Google Doc → WordPress draft). Inactive test clone; the FAQPage schema update is blocked (see handoff file).

## 2. Services: what they do and don't do

**What they do** (residential and commercial)
- **Heating:** furnace installation, repair, maintenance and rejuvenation packages; emergency furnace repair; boilers (repair and install); hydronic/radiant in-floor heating; gas fireplace service and repair
- **Cooling:** AC installation, repair and maintenance; central AC; ductless mini-splits (all heat pumps; the difference is form factor); heat pump installation, repair and maintenance. Bryant dealer; AirEase products (buy-back promo March 2026).
- **Plumbing:** general plumbing service and repairs, emergency plumbing (24/7), clogged drains and sewer line services (hydro-jetting, drain camera inspections, conventional sewer line repair), toilets and faucets, hot water tanks, tankless water heaters
- **Water lines and repiping:** trenchless water main / water line replacement ("line pull"), Poly-B and Kitec replacement, general repipes (~15% of the business, 2023)
- **Leak detection and flood prevention:** Sedna/Sinope smart shut-off valves ("biggest dealer in Canada for Sedna by Sinope", 2023)
- **Water treatment:** softeners, filtration, UV (added 2024)
- **Indoor air quality:** expanding in 2026 to Dynamic Air whole-home systems (UV, electrostatic filters, optional HEPA); IAQ monitors used on in-home visits (Slack 2026-08-18)
- **Gas fitting:** gas lines (BBQ/patio lines blogged), licensed gas fitters
- **Commercial:** plumbing service, emergency plumbing, HVAC installation and maintenance, rooftop units; hotels, apartments, strata, restaurants, offices, property managers
- Programmes: **Vision Elite Membership** (replaced the Elite Service Plan, 2026-01-30): 10% off, priority scheduling, no dispatch fees. Senior discount (65+). Financing up to $100,000.

**What they don't do**
- **Trenchless sewer** repair (trenchless *water* only; conventional sewer work is fine) (2026-04-15, 2026-08-18)
- **Ventilation** (2026-04-15; commercial ventilation excluded since 2023). HRV terms were proposed in Aug 2026 and must stay out.
- **Ductwork / duct cleaning** (2025-11-08, 2025-12-20)
- **PTAC / through-the-wall units:** no longer installed, no repairs; they replace PTACs with ductless splits (2026-08-21/22)
- **Generators** (2026-05-30)
- **Sprinkler winterizing / blow-outs** (2025-12-11)
- **Blower door tests**; Manual J calcs only in rare cases (2026-04-24)
- **Free estimates or free consultations** ("no free estimates", 2023; "book a free consultation" CTAs banned, 2026-05-30)
- **Rebate paperwork** (they don't handle it; John Sadler does) (2026-07-17)
- **More Rewards program:** Vision left it 2026-07-07. Scrub any remaining mentions (past-dated blogs can stay).
- **Deprioritised, not dropped:** sump pumps (not profitable), thermostats (not a focus), leaky faucets, fireplace installs, garbage disposals, bathroom fans (2025-11 to 2026-08). Pages still exist (sump pump installers, thermostat solutions, toilet & faucet leak repair).

**Regulatory**
- TSBC gas licence: **LGA0003114** (live footer, "TSBC Licence #LGA0003114"). Plumbing licence number not found; *confirm*.
- BC requires the gas contractor licence number on gas advertising. Show it in any ad, GBP offer or landing page that promotes gas work (furnaces, boilers, fireplaces, gas lines, tankless). *Confirm the licence appears in the Google Ads assets.*
- R-410A is phased out of new equipment in Canada (since 2025-01-01); new systems use R-454B or R-32 (Andrew, 2026-05-30).

## 3. Target market and geography

**Who they serve:** residential homeowners (age ~35–75), strata, building and property managers, restoration companies, commercial properties (Success Track 2023). Tone: professional.

**Service areas** (live site, 2026-10-06): Kelowna, West Kelowna, Penticton, Vernon, Lake Country, Big White, Peachland, Summerland.

**Current priority (2026)**
1. **Kelowna** (main; has the main GBP)
2. **West Kelowna** (main #2)
3. Lake Country and surrounding Central Okanagan *confirm order*

**Water main / trenchless (from 2026-10-20):** Brent's email ("Dominate Underground Water Main & Trenchless Replacement Searches Throughout the Okanagan") names Kelowna, West Kelowna, Penticton, Vernon, Summerland, Peachland and Lake Country as target markets for this service. For water line work, this supersedes the Penticton deprioritisation below and settles the open question of whether Penticton and Summerland are still served. Plan: [water-main-roadmap-2026-10-27.md](water-main-roadmap-2026-10-27.md).

**Vernon expansion (from 2026-10-14):** Brent and Brandi want Vernon market share across all services (an HVAC tech and a plumber live there; about 80k people). Kelowna stays #1; don't rework the whole site or pull effort from Kelowna (client meeting 2026-10-14, scrum 2026-10-15). Audit: [vernon-audit-2026-10-27.md](vernon-audit-2026-10-27.md). This replaces the 2026-08-18 "don't prioritise Vernon" note.

**Deprioritised**
- **Penticton:** "they don't care to prioritize ... vernon and penticton right now" (Andrew, 2026-08-18). Still holds for general services; Penticton is a water main market only (above). Penticton has a page.
- **PPC (2026-08-20):** Penticton and Summerland added as negatives ("can remove if service resumes later"); Peachland and a radius around it removed (spend with no conversions, wildfires). *These now conflict with Brent's water main markets. Andrew to decide whether to lift them for water line campaigns only or across the account.*

**Tracked market:** one Semrush location, Kelowna. Vision's keyword sheet is single-location, not 3-location (see [keywords.md](keywords.md), section 1).

## 4. Competitors

**Main competitors** (Slack and Semrush, 2025-12 to 2026-09)
- **comforttech.ca:** "the main competitor taking the top spots" (2025-12-20); massively outranks Vision on AC and HVAC heads. Gained visibility in July 2026 while Vision fell.
- **trufinity.ca:** replaced CE Plumbing as a tracked competitor (2025-12-12). Strong on boilers and water heaters; posts address-specific "work done" updates on GBP (Andrew wants to copy this, 2026-07-24).
- **blairmechanical.com:** tracked in the Aug 2026 campaign.
- **acekelowna.ca:** strong on AC installation terms (gap analysis).
- **borderplumbing.com:** appears on AC repair near-me terms.
- Older list (2023): Fox Plumbing & Heating, CE Plumbing & Heating, Air Tech, Bee's Knees Plumbing Heating & Electrical.

**Never recommend or praise competitors in content.** An April 2026 draft listed Comfort Tech and TruFinity as top choices; it was pulled (Andrew, 2026-05-09).

**Visibility:** Kelowna tracked visibility was 12.70% in July 2026 (-3.09 pts MoM; automated report, 2026-08-08). Current competitor visibility not pulled (Semrush tracking API unavailable 2026-10-06).

## 5. Current SEO status

**GSC, last 90 days** (`https://visionplumbingandheating.com/`, 2026-07-08 to 2026-10-06)
- 1,518 clicks, 476,939 impressions, CTR 0.32%, avg position 24.5
- Clicks are mostly brand ("vision plumbing heating cooling", "vision mechanical kelowna", "vision plumbing"). Top non-brand: hvac kelowna (pos 22.7), plumbing kelowna (10.1), quietest air conditioner (4.4), plumbing companies kelowna (7.1).
- Position improved through September (daily average ~17–22 vs ~25–28 in July/August).

**Top pages (90 days)**

| Page | Clicks | Impressions | Avg pos. |
|---|---|---|---|
| / (GBP-tagged URL) | 346 | 21,970 | 3.8 |
| / | 240 | 17,546 | 15.8 |
| /quietest-air-conditioners-2026/ | 215 | 27,993 | 8.3 |
| /is-high-efficiency-furnace-worth-it/ | 54 | 5,217 | 6.4 |
| /understanding-home-water-pressure-guide/ | 36 | 5,830 | 8.6 |
| /ac-repair-kelowna/ | **22** | **82,516** | **28.6** |
| /trenchless-water-main-service/ | 24 | 6,335 | 20.8 |
| /residential/heating-cooling/gas-fireplace-service-kelowna/ | 25 | 5,555 | 28.2 |

**/ac-repair-kelowna/ is the biggest leak.** It had 82.5K impressions and a 0.03% CTR, which suggests it's surfacing for broad non-local "ac repair" queries. It was flagged URGENT in the client's own June GSC report and rewritten by Andrew on 2026-07-14. It also ranks for terms it shouldn't own (furnace repair near me, hvac service, ac maintenance near me), so there's cannibalisation with the maintenance and furnace pages (keywords.md, section 3).

**Monthly reports** (automated report reviews in Slack)
- **June 2026:** organic sessions -57.6% YoY, GSC clicks +57.1% YoY, GBP call clicks -32% YoY.
- **July 2026:** GA4 organic +15% MoM; GSC clicks +13% MoM (+66% YoY); tracked visibility 12.70% (-3.09). 21 keywords fell out of the top 3. GA4 vs GSC YoY conflict flagged.
- **August 2026** (posted 2026-09-09): GSC clicks -13.9% MoM (+60.7% YoY); 73 tracked keywords down vs 54 up; GBP Kelowna impressions +134.4% YoY. **0 new reviews on both GBPs in August.**
- **October 2026** (November report): Kelowna visibility 15.50% (-6.08); 112 keywords down vs 62 up, 57 out of the top 10 and 64 out of the top 20; blairmechanical.com +8.36. GSC clicks 447 (-2.4% MoM, -3.9% YoY), impressions +53.2% YoY, CTR 0.3%. GA4 sessions -39.1% MoM. Kelowna GBP 735 reviews (28 new). Reply posted 2026-11-21.

**Semrush domain overview (CA, 2026-10-06):** 1,178 organic keywords, ~1,541 estimated monthly organic visits, ~$10.4K estimated traffic value. (Semrush estimates.)

**Known technical history**
- The boiler page wouldn't index; Andrew moved it to /kelowna-boiler-services/ (410 then 301), and it indexed in 24h (2026-02-20).
- Check GSC indexing monthly and refresh stuck posts (2025-11-29).
- Poly-B cannibalisation: 3 pages compete (/poly-b-piping-or-kitec-piping/, /residential/poly-b-plumbing-kelowna/, /poly-b-replacement-kelowna-insurance-risk/) (June 2026 report).
- The site briefly went down on 2026-09-15; it came back within minutes.
- It went down again on 2026-10-13 (504, about 23:22–23:31 UTC) while two Claude sessions were editing through the `wp-vision` MCP at once. Cause, site checks and fixes: [mcp-outage-investigation-2026-11-12.md](mcp-outage-investigation-2026-11-12.md). Rule: one MCP session per site at a time, and pace Elementor writes.
- Elementor FAQ accordions must have **"Enable FAQ Schema"** turned on (2025-11-27, 2025-12-20).

### Keywords

Full detail is in [keywords.md](keywords.md) (2026-10-06).

**What's tracked:** Semrush project 11470309, one Kelowna campaign. The Aug 2026 review (Andrew's FINAL LIST, data 2026-08-28) holds **207 keywords**: 193 in the top 100, 129 in the top 10, 34 in the top 3. *Confirm in the Semrush UI that the tracker was updated to this list; the API was unavailable today.*

| Group | Tracked | Top 10 | Top 3 |
|---|---|---|---|
| AC and cooling | 32 | 24 | 0 |
| Furnaces, boilers, hydronic | 33 | 20 | 11 |
| Plumbing (general, emergency, commercial) | 35 | 23 | 6 |
| Trenchless, repipe, Poly-B, Kitec | 20 | 19 | 11 |
| Hot water | 20 | 10 | 2 |
| HVAC general | 19 | 6 | 0 |
| Leak, water treatment, IAQ | 18 | 10 | 1 |
| Heat pumps / mini-splits | 13 | 11 | 1 |
| Drains and sewer | 12 | 3 | 0 |
| Gas fitting | 5 | 3 | 2 |

**Headlines**
- **Strongest:** trenchless water line / water main (#1 across the cluster), Kitec, emergency furnace, boiler installation.
- **Weakest money terms:** plumber kelowna (#21, 390/mo), plumbers kelowna bc (#24, 590/mo), furnace repair kelowna (#22, 210/mo), hvac kelowna (#29, down 27), ac repair kelowna (#16), furnace replacement (#37, down 21).
- **Zero AC terms in the top 3**, and Comfort Tech is #1–2 on most of them.

**Review history:** Andrew asked for keyword refreshes on 2026-04-15 and 2026-08-18. Francis sent a list on 2026-08-19 (Drive `1QiJaSctYhxMBJOuQ7AZ4Ju-s-alofTDn`). Andrew expanded it into **Vision_Keyword_Tracking_Review_Aug2026** (`1wldjAsTudm_KWKUf2F83iGPFf-tuXBzXIUQ-MvbHl08`), adding GSC, GBP, Gap Analysis and IAQ tabs. That sheet is **"Vision's sheet"**, the model Andrew pointed to for John Sadler's 3-location sheet (Slack #johnsadler, 2026-09-04). Its structure is captured in keywords.md, section 1.

## 6. Current marketing programme and scope

**Recurring work**
- **Blogs: 4 per month.** Andrew reviews, then the client approves. Every blog ships with a **GBP post and social media snippets** (required for Vision). The client schedules its own social posts after the blog goes live.
- **Topic planning:** approved twice a year in batches (July–Dec 2026 approved 2026-07-23, with September shifted from heat pumps to furnaces). Masterlist: `1XGPlGjBIF8TTzsYLBiWui_PBVMld7j19IBsFRVwZmJw` (Vision tab). Topics need data behind them (keyword research, GSC, competitor gaps), not just AI ideas (2025-12-20).
- **Service page rewrites:** AC repair, AC maintenance and AC installation (July 2026); furnace installation and furnace repair (Andrew, 2026-09-16); IAQ page rewrite drafted (Drive `1CoSW4eUDAkFmK2tXAMoK-eFUIFsgewATILKWNMV1n4g`, 2026-08-24). All service pages should use the heat-pump-repair layout (header paragraph, support-local banner, Why Choose section, FAQs).
- **GBP:** Mon/Thu posts through the #gbp-post-approvals pipeline (`vision_kelowna`; the only client with a fallback photo in the automation). Each blog also gets a GBP post plus 1–3 FAQ Q&As on the GBP. Promos go on GBP as posts, offers or events.
- **Reporting:** monthly PDF report; automated Slack review around the 7th–9th, and staff must reply to confirm.
- **Monthly SEO checklist:** Drive `17axpOcYw-sWD4HkeHJq-WrZfBEFhIdylioYGEIKopBY` (last edited 2026-09-15).
- **Listings:** Apple Business Connect (claimed Feb 2026 via the clientcare@ account), Bing Places, BrightLocal (rank tracker stalled since July 2025, per Andrew 2026-02-21).
- Internal links on old posts can be added without approval; wording changes and new FAQs get posted in #vision-plumbing for Andrew to check (2025-11-29).

**Pricing:** retainer not found. SEO hours are tracked monthly in Teamwork. *Confirm.*

## 7. PPC overview

**Google Ads** (PPC Monthlies sheet, Aug 2026 tab)
- Budget: **~$7,500/month (~$246/day) plus separate FortisBC Dual Fuel campaigns**. 6 PPC hours/month.
- Campaigns: TP - Plumbing, TP - Hot Water, TP - Remarketing, TP - Leak Detection & Flood Prevention, TP - Repiping, TP - Heating, TP - FortisBC Dual Fuel Search, TP - FortisBC Dual Fuel Display. Reports also name TP-Cooling, TP-Gas & Air and TP-General.
- **August 2026:** spend CA$7.79K (+27.6% MoM); conversions -29.1%; cost per conversion **CA$241.94 (+80%)**. Remarketing and Leak Detection had zero conversions. Hot Water Install, AC Maintenance and Poly B ad groups spiked. Plumbing Repair and General Piping & Repipes were efficient.
- **July 2026:** TP-Cooling cost per conversion +116%, TP-Gas & Air +274%. A third of CallRail calls are unscored.
- **2026-08-20 changes:** removed Peachland targeting; Penticton and Summerland added as negatives; remarketing excluded converters; appealed repeated false policy flags on the team photo.
- CPA goal: under $100 (sheet); currently well above it.

**LSA:** July conversions +43% and cost per conversion -8%; August cost -23.7%, conversions -27.2%.

**Other**
- Daily bot placement exclusions on #thinkprofits-ppc-team.
- **Promos are added to ads, GBP and site together:** 40th anniversary WestJet contest (expired 2026-02-15), 5x More Rewards (Feb 2026, now ended), AirEase buy-back (March 2026), and the furnace-maintenance whole-home purifier draw (2026-10-01 to 11-30).
- **Gas ads need the TSBC licence** (section 2).
- Any budget figures shared with the client should be presented as ranges with assumptions, not commitments.

## 8. Content guidelines

**Approval flow:** Francis drafts, then Andrew edits, then Vision approves. **Never publish without client approval.** Drafts go in the client's Drive (Vision > Jobs > SEO > Blogs (year)) before being linked in the masterlist.

**Andrew's standing rules** (2025-11 to 2026-09)
- **Local first:** Kelowna, West Kelowna and Okanagan specifics. No US programmes, regulators or sources (use NRCan, not DOE). This is the #1 rule.
- **Length:** 5 Google Docs pages maximum plus the GBP post (about 1,600 to 1,750 words). Superseded the older "3–5 pages" rule on 2026-10-30.
- **One Quick Answer block**, at the top, in the established style (match /septic-safe-plumbing-west-kelowna-westside-road-casa-loma/).
- **FAQs:** factual and unbiased. No brand mentions or internal links in answers. H2 "Frequently Asked Questions" with H3 questions (the Make pipeline depends on this).
- **CTAs:** "contact us" or "get a quote". **No "book an in-home assessment"** (dropped 2026-10-30), **no "free consultation/estimate"**, no "no upsells, no pressure", no "We see your solution" tagline, and no phone numbers or addresses in blog closings or GBP posts.
- **Rebates:** genericise to "available rebates" with a link to /financing-rebates/ in most blogs. Name FortisBC/CleanBC only where it's the point. Don't say Vision handles rebate paperwork.
- **Accuracy:** mini-splits are heat pumps; R-454B/R-32 for new systems; furnace/HVAC filters are not standalone air filters; Vision doesn't do generators or ducts.
- **Never contradict annual maintenance** messaging.
- **Don't publish full step-by-step checklists** (e.g. the 26-point AC checklist) unless Vision confirms they do every step.
- **No competitor promotion.**
- **Tone:** professional; no informal AI tells ("given up on life", one-line "Hold on.") and **no em dashes anywhere in new content** (service pages or blogs; "screams AI", feedback 2026-10-14).
- **Links:** verify every internal URL against the sitemap and live-check government URLs (2026-09-17). Anchor text must match the target page.
- **Phone:** use 250-470-9552 (`tel:2504709552`), never a tracking number. CallRail swaps the main number for visitors automatically, and a hard-coded tracking number breaks the swap and skews call metrics (2026-10-14). Known tracking numbers that turned up hard-coded: 778-760-1221, 778-946-6884, 778-402-9661.
- **Page additions (UX):** fold new content into the existing section on that topic (e.g. new mini-split copy goes in the existing mini-split section) and drop near-duplicates. Never add a second install-process section. Keep "Why Choose" high on the page. New copy must not contradict facts already on the page: heat pump installs are **1 to 3 days** (feedback on the heat pump page, 2026-10-14).
- **Images:** **no AI images** (credibility risk; one had a Gemini logo). Use the media library, Vision's Drive folders or GBP photos, or ask Vision. Setting the featured image already displays it, so don't add it again in the body.
- **Table styling:** brand colours, black on orange, with legible contrast.
- **Process:** check the site's past blogs for tone, service areas and cannibalisation before writing; fact-check; re-prompt AI for a review until it stops finding errors; read it yourself before sending (2026-05-09).
- PTAC FAQ wording to use: "Do you install PTAC units? No, and they often can't be repaired either. We instead offer upgrades to ductless split systems." (2026-08-22)

**Blog review feedback, 2026-10-30** (boiler repair vs. replacement, boiler installation cost, signs you need repiping, sewer camera inspection; reviewed, edited and sent for approval)
- **No placeholders.** Never ship `[VISION TO CONFIRM]` gaps. Use real BC benchmarks or averages and state the assumption in the copy ("These ranges reflect current BC market pricing for…"). Vision corrects figures in review. Check Vision's own pages first (the repipe cost range was already on the Poly-B page).
- **Fact-check Vision's own pages too.** Don't copy claims from Vision's site or competitors without a primary source. Known corrections:
  - Kelowna is one of seven BC local governments that issue their own gas permits (the draft's TSBC link pointed to the wrong page).
  - Poly-B was installed from about 1978 into the late 1990s. Vision's Poly-B page has this wrong (open item, section 12).
  - Don't tie Orangeburg pipe to the Okanagan; no source supports it.
  - The drain service page promises a "complete assessment", not a "written assessment". Match the page's wording.
  - A Department of Energy page that no longer exists was linked. Live-check every URL before delivery.
- **External sources:** Canadian first (NRCan, Health Canada, TSBC, IBC) or Vision's manufacturers (e.g. Navien). US only if no Canadian source exists. Link out only to back a specific statistic or regulation; common safety advice (e.g. CO alarms) needs no citation.
- **Internal links:** about 10 to 14 per 1,700-word post, at most one per paragraph, each URL once. Prioritise service pages, closely related posts, financing and rebates; cut tangential links. Vernon anchors must include "Vernon" in a descriptive phrase (e.g. "plumbing services in Vernon"); Kelowna and Vernon links can share a sentence. Emergency links go to the main Kelowna emergency page. Every post mentions Kelowna, West Kelowna, Vernon and/or the Okanagan and includes one commercial service link. Check the sitemap for cannibalisation and cross-link sibling posts (e.g. repair vs. replacement and installation cost).
- **House rules:** Canadian spelling (aluminum, neutralizer, colour). No image placement notes in the copy. Don't imply services Vision doesn't do as standard (e.g. heat loss or load calculations). FAQs short and neutral, in sentence case, with no links or Vision mentions.
- **Style:** read 2 or 3 recent published Vision blogs first and match them: direct and confident, specific numbers, no hedging ("about", "roughly"), terms explained in brackets on first use. Plain words over trade jargon ("tap water", not "domestic hot water"); explain concepts like combi vs. heat-only boilers. Quick Answer is a paragraph, not bullets. Bullets over tables, as in Vision's published cost guides. Watch for clunky source attributions.
- **Structure:** one H1, sections as H2, subsections and FAQ questions as H3. Every H1, H2 and H3 carries a target or secondary keyword. Meta block holds only the title tag, meta description, URL slug and target keyword.
- **GBP post:** 900 to 1,300 characters, scannable label-and-text format, mentions Kelowna, West Kelowna, Vernon and the surrounding Okanagan, and ends with "Read the full guide, then contact us for a quote."
- **Depth:** cover the "why" behind the decisions homeowners face (e.g. outgrowing a boiler through household growth or new fixtures) and the upgrade options (in-floor heating, combi boilers). Position specialty products accurately: Sedna is ongoing leak protection, not just a stopgap before a repipe.

**Topics to avoid:** trenchless sewer, ventilation/HRV, ductwork, sump pumps, thermostats, generators, sprinkler winterizing, garbage disposals, bathroom fans, DIY guides that push readers away from hiring Vision.

## 9. Key priorities and strategic notes

**Seasonal rule:** AC is the summer priority; flip to heating, furnaces and boilers in winter (Andrew, 2026-07-08). October through February = furnace, boiler and heat pump heating.

**Open workstreams**
1. **Keyword tracker:** confirm Andrew's 207-keyword FINAL LIST is live in Semrush (section 5).
2. **AC pages:** recover AC rankings before next cooling season; /ac-repair-kelowna/ CTR and cannibalisation.
3. **Furnace pages:** furnace repair kelowna (#22) and furnace replacement (#37) during peak heating season.
4. **IAQ page:** Dynamic Air expansion, comparison table, pricing ranges (Vision to correct), IAQ monitor section.
5. **Why Choose section** on every service page (outstanding since 2025).
6. **Promo:** furnace maintenance / whole-home purifier draw (2026-10-01 to 11-30), covering the blog post, GBP post plus event, and header button link (2026-10-03).
7. **Reviews:** zero new reviews in August on both GBPs; check that review requests are still going out.
8. **Commercial:** Vision ranks #1–5 on many commercial plumbing terms; protect them.

**Strategic read**
- GSC traffic is growing YoY, but tracked local visibility is sliding and Comfort Tech is gaining. The gap is on high-volume AC and HVAC head terms and the core "plumber kelowna" family.
- Trenchless water lines, Kitec/Poly-B and emergency furnace are clear strengths. They're good lead-gen angles with weaker competition.
- PPC efficiency is the bigger short-term risk (CPA ~2.4x goal in August).

## 10. Social profiles and other channels

- Facebook, X/Twitter, Instagram, YouTube and LinkedIn are linked in the site footer. *Confirm handles.*
- **Social is managed by the client.** We supply snippets with each blog, and they schedule them.
- **GBPs:** Kelowna (main, automation key `vision_kelowna`) and **Vernon** (opened 2024; tiny volumes; -26.5% impressions YoY in July). The Vernon GBP isn't in the GBP posting automation, yet its public listing shows the same Kelowna-worded posts as the Kelowna GBP (Oct 13, 2026), so someone is cross-posting. *Confirm who, and switch to Vernon-specific posts.* Vernon GBP facts (2026-10-27): 25 Midland Dr, Coldstream V1B 3B7; (236) 599-6737; 5.0 from 2 reviews; website link goes to the homepage with `utm_campaign=gmb_vernon`. See [vernon-audit-2026-10-27.md](vernon-audit-2026-10-27.md).
- Apple Maps: claimed Feb 2026; the old Leckie Road listing was marked closed.
- Home shows have worked for them (ask about Kelowna home shows in December, per 2023 notes).

## 11. Working rules and tool IDs

**Approvals**
- Content: Andrew reviews, then Vision approves.
- GBP: 👍 in #gbp-post-approvals.
- Page edits: Andrew checks wording/FAQ changes in #vision-plumbing. Internal links need no approval.

**Standing rules**
- No AI imagery
- No free consultations or estimates
- No competitor promotion
- Local BC/Okanagan sources only
- Main phone number only
- FAQ schema toggle on
- TSBC gas licence on gas ads
- No trenchless sewer, ventilation, ducts, PTAC installs or generators

**Tool IDs**

| Tool | ID |
|---|---|
| Semrush | Project **11470309**. Campaign `11470309_996566` (Aug 2026 export) and `11470309_4672343` (July 2026 export). *Confirm which is current; the API returned no targets 2026-10-06.* |
| GSC | `https://visionplumbingandheating.com/` (URL prefix; works). `sc-domain:` returns 403. |
| GA4 | Property `363625322` (account 263235460, "Vision Plumbing Heating Cooling - GA4"); works through the ga4 MCP. CallRail calls arrive as `first_time_phone_call` / `repeat_phone_call` key events. Property `289902360` (account "Vision Mechanical", also named visionplumbingandheating.com) records no data; don't report from it. (2026-10-27) |
| Slack | #vision-plumbing C052P7H4FUG. GBP source of truth: #gbp-post-approvals. |
| GBP automation key | `vision_kelowna` |
| Make.com | Scenario `6209699` (test, inactive), team 2871706; blog sheet `1pn-1J7PENZD3ZYIwn_s9qZAdfBK2yS9ZcqTJg8bGqU0` (tab "Vision") |
| Scheduled tasks | blog-masterlist-planning-run, blog-masterlist-draft-check, seo-report-roadmap |

**Drive**

| File | ID |
|---|---|
| Vision_Keyword_Tracking_Review_Aug2026 ("Vision's sheet") | `1wldjAsTudm_KWKUf2F83iGPFf-tuXBzXIUQ-MvbHl08` |
| Francis's keyword list (2026-08-19) | `1QiJaSctYhxMBJOuQ7AZ4Ju-s-alofTDn` |
| Vision AC Page Review & Optimization Data, July 2026 | `1rlAIKCnzQRd8lJGv1cXvVAjOPPhBMfJ5bIzDTETzNZM` |
| Vision_SEO_Priorities_June2026 (client's GSC report) | `1yYk4wLW2GyFiINZ83g7vbX8ziO0zQ8Kolw_XjGINuwk` |
| Vision Mechanical Success Track 2023 | `1iqARQy5b1PTOPQyj8x1jhSAFjn_BYYvS1Ay1CAfU-_0` |
| Vision - PPC Monthlies | `1fh4W7R-0xuALRVzmEiWHYJDaKEnSLkK3WhMRWql9Ecc` |
| Monthly SEO Checklist | `17axpOcYw-sWD4HkeHJq-WrZfBEFhIdylioYGEIKopBY` |
| Website Audit (2024; drain research tab) | `1hg0r60ltvJXPLYnlUebNNTbCC0K1xlxGnEBGmAXh69g` |
| On Page SEO Tracker & Keyword Research (2024–25) | `1sfyRpEhau9nGLR18w2j6ROIy1h2XMrEXbl_FOsMQm-U` |
| Keywords 2023-04-27 (client-reviewed) | `1QsrpzTSxiC7ebMo0OXi69FcE11zKQCpb` |
| IAQ page rewrite draft | `1CoSW4eUDAkFmK2tXAMoK-eFUIFsgewATILKWNMV1n4g` |
| BLOG Masterlist 2024–2026 | `1XGPlGjBIF8TTzsYLBiWui_PBVMld7j19IBsFRVwZmJw` |
| Image folders | `1HdWyL2ZK3-NwGCAWALlCcDmZDU1tJXmI`, `1WTvNiV_dUa0rW82lQKgGIubWxq0NN9B0` |

## 12. Open items

**Sitewide fix list (2026-10-14):** [sitewide-fixes-2026-10-14.md](sitewide-fixes-2026-10-14.md) covers tracking numbers, rebate paperwork, free consultations, em dashes and duplicate sections across all 257 URLs. It replaces the rebate-paperwork and More Rewards items below where they overlap.

**Unanswered Slack threads** (Andrew's bot has followed up repeatedly, as late as 2026-09-29)
- [ ] Aug 2026 keyword review: confirm Andrew's FINAL LIST (207) is live in Semrush and reply in thread (2026-08-18).
- [ ] August blogs approved 2026-08-21: confirm they're published plus GBP posts, and reply.
- [ ] PTAC: remove any "PTAC install" mentions sitewide and add the PTAC FAQ (2026-08-21/22).
- [ ] Reply to the July and August automated report review threads (2026-08-07, 2026-09-09).

**Live site**
- [ ] **Promo widget bug:** the homepage purifier promo says "This promo is now over" while showing "valid until 2026-11-30". Fix the countdown.
- [ ] Oct 3 promo tasks: blog post with schema, GBP post plus event (Oct 1 – Nov 30), header button link. Status unknown.
- [ ] FortisBC "Gas Appliance Service Rebate, up to $150" on the homepage. The program ran June 2024 – June 2025 (Slack #seo, 2024-06-22). *Confirm it's still live.*
- [ ] Homepage copy says "#1 Kelowna Plumber" and "The Best Plumber Kelowna Offers". These are award-backed but unqualified superlatives; flag for client review.
- [x] Penticton and Summerland service status: still served. Brent's 2026-10-20 email names both as water main markets (see section 3). PPC negatives still to be reviewed by Andrew.
- [ ] Poly-B page: installation dates are wrong. Correct to about 1978 into the late 1990s (blog review, 2026-10-30).
- [ ] AC installation page "Why Choose" table lists "Rebate paperwork handled", but Vision doesn't handle rebate paperwork (2026-07-17). Fix.
- [ ] /ac-repair-kelowna/ ranks for furnace repair, HVAC service and AC maintenance terms. Sort out page targeting.
- [ ] Poly-B cannibalisation: now 7 pages (GSC, 2026-10-27; table in [water-main-research-2026-10-27.md](water-main-research-2026-10-27.md) section 2).
- [ ] Add the Why Choose section to remaining service pages.
- [ ] Scrub More Rewards mentions (left the program 2026-07-07).
- [ ] Watch WP Rocket for side effects (forms, tracking, visuals).

**Listings and tracking**
- [ ] Apple Maps still showed the old Enterprise and Leckie Road locations (2026-06-10). Confirm they're removed.
- [ ] BrightLocal: rank tracker not updating (Feb 2026); the MCP still errors. Fix setup.
- [ ] Decide when to cancel the old Kelowna GBP CallRail number kept during the Feb 2026 swap.
- [ ] Zero new reviews in August on both GBPs. Check Podium/review requests.
- [ ] GA4 vs GSC YoY mismatch (July report). Verify the GA4 property and filters. Live property is 363625322; check the July report wasn't pulled from the empty 289902360 (2026-10-27).
- [ ] Make.com FAQPage schema update to scenario 6209699 is blocked on connector permissions (handoff file).

**Ops**
- [ ] Get the IAQ page draft reviewed by Andrew; Vision to supply comparison-table details.
- [ ] Teamwork subtask "unwanted supplier/supply rankings" (2025-10-17). Status unknown.
- [ ] Confirm the current retainer and SEO hours.
- [ ] **Security:** a theme plugin licence key (Rishi Pro) was posted in plain text in #vision-plumbing on 2024-06-25. Move it to the password manager and delete or redact the message. *Not copied here.*

## 13. Gaps and conflicts

**Gaps**
- Gmail not checked.
- Semrush Position Tracking unavailable on 2026-10-06 ("unable to charge units"), so ranks are from the 2026-08-28 sheet export. No live competitor visibility.
- BrightLocal: no data.
- Vernon GBP performance and GBP Insights not pulled directly.
- Current retainer, contract start date and plumbing licence number not found.
- No 2026 client overview or brief doc found in Drive; the newest profile doc is the 2023 Success Track.
- Live Google Ads keyword lists not read; only the PPC Monthlies checklist.

**Conflicts**
- **Penticton/Summerland:** served per the site; negatived in PPC (2026-08-20); deprioritised for SEO (2026-08-18).
- ~~**Vernon:** "growing, more important than Penticton" (2023) vs "don't prioritise" (2026-08-18).~~ Resolved 2026-10-14: Vernon is an expansion market (section 3).
- **Rebate paperwork:** Andrew says Vision doesn't handle it (2026-07-17), but his own AC install page edit lists "Rebate paperwork handled".
- **Sump pump:** the client said to drop it (2026-04-15), but Francis's Aug add-list proposed "sump pump installation kelowna". Andrew's final list correctly omits it.
- **HRV/ventilation:** excluded (2026-04-15), but Francis's add-list proposed "hrv installation kelowna". Andrew's final list omits it.
- **Semrush campaign ID:** `11470309_4672343` (July export) vs `11470309_996566` (Aug export).
- **Hours:** office Mon–Fri 8–5 (Francis, 2026-12-04) vs "24/7 emergency service" sitewide. Confirm the after-hours scope before writing emergency claims.
