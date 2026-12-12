# Clear Set (Clearset VAC Truck Services) full read-only site audit

Draft for QA, then The Man, then Francis. Nothing on the live site, in client files or in Slack was changed or sent. Andrew applies fixes only after Francis approves in his own words.

- **Site:** https://clearsetvactruck.ca/ (clearset.ca redirects to it, see §7)
- **Crawl:** Sat 12 Dec 2026, 05:56:30 to 05:57:03 PHT (UTC+8), read-only Python/requests crawl. Targeted follow-up checks (contexts, images, schema, redirects) ran 06:00 to 06:07 PHT. Raw data: `/workspace/clients/clearset/audit-raw/` (see §9).
- **Account used:** none signed in. Public pages only.
- **Live site changed during the audit:** the sitewide schema rating moved from 4.6 / 52 at crawl to 4.7 / 66 by 06:10 PHT (see §3.1 item 1.5). Re-check before Andrew starts.
- **Limits:** curl sees server HTML only. Anything painted by JavaScript (Instagram feed captions, the Trustindex widget refresh, the 10% badge, the call bar's number swap) was read from its source code, not seen rendered. `http://` (port 80) could not be reached from the box (curl code 000), so http to https redirects are unverified. Instagram links return a login redirect to bots, so those 13 links are unverified. Sean's four typos and the "Portable Sanitation Services" heading were **not found** in the HTML today, so I could not see them to fix them (see §3.4 and §5).

## 1. Summary (counts come from the crawl)

| Item | Count |
|---|---|
| Live pages crawled (HTTP 200, unique) | **36** (34 in the sitemaps + 2 noindex blog category archives) |
| URL records fetched in total | 47 (36 live + 5 x 404 + 6 variant URLs that redirect or duplicate) |
| Links checked | 3,249 link instances (2,978 http(s), 211 tel:, 60 mailto:); 68 unique http(s) targets (47 internal, 21 external) |
| **Broken internal links (404)** | **5 URLs, all on the homepage** (the "Contact Us To Schedule" section) |
| Other 404/5xx, sitemap errors | 0 (all 34 sitemap URLs return 200; no sitemap URL redirects) |
| Internal links that 301 first | 5 distinct targets (`/contact-us` from 21 pages; the other 4 from 1 to 2 pages each) |
| Typos / copy errors (confirmed on the live pages) | 9 distinct items on 12 pages (§4) |
| Wrong / outdated / unsupported service or claim items | 29 numbered items in §3 (the 7 quoted prices count as one; item numbers are local to each table) |
| "Portable Sanitation Services" heading | **0 pages** today (§3.4) |
| Sean's typos ("Maintainance", "WaterTruck", "Hydro getting", "wase build up") | **0 pages** today (§4.1) |
| Pages that still read like a septic inspection offer | 7 pages + a shared pump-chamber card on 5 more city pages (§3.2) |
| Wrong-city text on the 8 city pages | **0 found** (method in §3.9) |
| New pages (Langley, Maple Ridge/Pitt Meadows, Coquitlam) | all 200, in sitemap, nav and footer; 2 issues (§5) |
| Free-consultation button and mobile call bar | both work; 1 NAP conflict (§5) |
| Pages carrying AI-generated images | 2 (`/services/ibc-portable-water-tank-rentals/` and `/services/`) (§6) |

**Top five for Andrew:** (1) the five homepage city links 404 (§2); (2) the 778-907-9875 phone number is in the mobile call bar and in the sitewide schema while every visible number is 778-825-1032 (§5); (3) "4 locations" and "dispatch locations" copy conflicts with the one-address rule (§3.1); (4) the inspection wording on 7 pages was never updated after 4 Dec (§3.2); (5) prices on 7 service pages contradict "don't quote prices" and one page contradicts itself (§3.6).

## 2. P0: Broken links, 404s and redirects

### 2.1 Homepage "Contact Us To Schedule" section (what Sean found)

The section sits at the bottom of `https://clearsetvactruck.ca/`, before the footer. It reads: "Our friendly and responsive staff are ready to serve you anywhere in the Lower Mainland from our Port Coquitlam, Burnaby, Richmond, Port Moody, and Surrey dispatch locations." The five city names are links with **relative** URLs under a `/services-areas/` folder that does not exist. The header menu, the footer menu and the "Our service areas" grid use the correct absolute URLs and all return 200.

| # | Link text | Broken href (HTTP 404) | Working target (200, in sitemap, in nav and footer) |
|---|---|---|---|
| 1 | Port Coquitlam | `/services-areas/septic-tank-service-port-coquitlam/` | `https://clearsetvactruck.ca/septic-tank-service-port-coquitlam/` |
| 2 | Burnaby | `/services-areas/septic-system-service-burnaby/` | `https://clearsetvactruck.ca/septic-system-service-burnaby/` |
| 3 | Richmond | `/services-areas/septic-tank-cleaning-richmond/` | `https://clearsetvactruck.ca/septic-tank-cleaning-richmond/` |
| 4 | Port Moody | `/services-areas/septic-tank-cleaning-service-port-moody/` | `https://clearsetvactruck.ca/septic-tank-cleaning-service-port-moody/` |
| 5 | Surrey | `/services-areas/septic-tank-cleaning-surrey/` | `https://clearsetvactruck.ca/septic-tank-cleaning-surrey/` |

- These five are the only broken links on the whole site. The homepage is the only page that contains `/services-areas/`.
- `https://clearsetvactruck.ca/services-areas/` (the folder itself) also returns 404. No page exists there.
- **Fix A (in-page, the real fix):** edit the five hrefs in that homepage text block to the targets above. Use absolute URLs like the menus do.
- **Fix B (belt and braces, optional):** add one 301 rule so any old link, bookmark or cached copy still lands: `/services-areas/<slug>/` to `/<slug>/` for the five slugs above only. I could not check whether Google or other sites still point at the old URLs. Analytics & Search Data can check Search Console for `/services-areas/` URLs if Francis wants it confirmed first.
- **Wording note ([NEEDS: Andrew / Sean]):** the sentence calls these five places "dispatch locations", which implies five depots (§3.1). Draft replacement, not yet approved: "Our friendly and responsive staff serve you anywhere in the Lower Mainland from our Port Coquitlam base, including Burnaby, Richmond, Port Moody and Surrey." Coquitlam, Langley and Maple Ridge/Pitt Meadows could be added with links to their new pages.

### 2.2 Other redirect-chain links (all end at 200, low risk)

| Link in page | Where | Result | Fix |
|---|---|---|---|
| `/contact-us` (no trailing slash) | the "Free Consultation" buttons and footer links on 21 pages | 301 to `/contact-us/` | use `/contact-us/` |
| `/services//lift-stations-cleaning/` (double slash) | `/services/hydro-flushing/` | 301 to `/services/lift-stations-cleaning/` | fix the typo in the href |
| `/services/holding-tank-cleaning` (no slash) | `/services/hydro-flushing/` | 301 to `/services/holding-tank-cleaning/` | add the slash |
| `/services` (no slash) | `/about-clearset-services/` | 301 to `/services/` | add the slash |
| `https://clearsetvactruck.ca/blog/author/clearset/` | both blog category pages | 301 to the homepage | remove or repoint the author link |

### 2.3 Sitemap, robots and domain checks

- `robots.txt` (200) lists `Sitemap: https://clearsetvactruck.ca/sitemap_index.xml`. It blocks only `/?s=`, `/search/` and `/wp-json/`.
- Sitemap index has two children: `post-sitemap.xml` (2 posts) and `page-sitemap.xml` (32 pages, lastmod 2026-12-11 21:50 UTC = 12 Dec 05:50 PHT). All 34 URLs return 200 with no redirect. The three new city pages are in it. The 2 noindex category archives are correctly not in it.
- Every sitemap URL has at least one inbound internal link (no orphans).
- `https://clearset.ca/`, `https://www.clearset.ca/` and `https://www.clearsetvactruck.ca/` each 301 to `https://clearsetvactruck.ca/`. `https://clearset.ca/services/` 301 to `https://clearsetvactruck.ca/services/`. (clearset.ca returns 403 to plain curl, so the checks used a browser-style user agent.) No page links to the clearset.ca domain except the email address `info@clearset.ca` (60 mailto links), which is the client's email, not a web link.
- External links: 21 targets. Honda, HealthLink BC, FVRD, Google Maps, Trustindex and share.google return 200 (share.google passes through one 302 to Google). Facebook returns 200. The 13 Instagram links return a 302 to the Instagram login page for bots, so they are **unverified**.
- Dead `#` anchors: none broken. The only `href="#"` is the header search icon on every page. `#service-areas` exists on the homepage.

## 3. P1: Wrong, outdated or unsupported service mentions and claims

Rules used: STATE.md (read 12 Dec; last updated 4 Dec) and `/workspace/task-tracker/work/clearset-faq-instagram.md`. "Never write about services they don't offer", "No certified septic inspections and no septic repairs", "Every septic pump-out includes a free visual inspection and filter cleaning; call it a visual inspection", "Don't quote prices", "Chilliwack to Squamish only", "Do not invent a second public location", "Real photos only".

### 3.1 Locations and company history

| ID | URL | Exact text | Issue | Recommended fix |
|---|---|---|---|---|
| 1.1 | `/` | "...from our Port Coquitlam, Burnaby, Richmond, Port Moody, and Surrey dispatch locations." | Implies five depots. STATE: one address, 880 Lougheed Hwy. Source conflict: the Master Client Document lists these five as dispatch locations; the Info sheet and STATE.md list only Port Coquitlam (`nap_canonical.json` inconsistencies). Francis/Andrew to decide; the §2.1 draft wording waits on that answer. | Reword (§2.1). [NEEDS: Andrew / Sean] |
| 1.2 | `/about-clearset-services/` | "We have stationed service pump trucks in 4 different locations in British Columbia" and "We have a vacuum truck stationed in 4 locations in British Columbia." | Same conflict, and the same source conflict as 1.1 (Master Client Document vs Info sheet / STATE.md). Francis/Andrew to decide. | Replace with "trucks staged across the Lower Mainland" (the wording the new city pages already use). [NEEDS: Sean] |
| 1.3 | `/about-clearset-services/` | "Since 2013, Clearset has combined..." next to "For 20+ Years", "Up until now, over 20 years later", "20 years ago" | The page contradicts itself: 2013 is about 13 years. The "20 years" claim appears on 12 pages (homepage, About, services index, blog post, 5 city pages, 3 service pages). A third-party listing (akama.ca) also says founded 2013. | [NEEDS: Sean] confirm the real start year, then make every page match. Until then, treat "20+ years" as unsupported. |
| 1.4 | `/` and `/about-clearset-services/` | Counter "486 RV'S Pumped* This Year", "128,554 Gallons Pumped", "654 Happy Clients"; elsewhere "1,000+ RVs & trailers pumped per year" (homepage stats, homepage body, RV page) | Two RV numbers on one page (486 vs 1,000+). The asterisk has no footnote. The counters look stale. | [NEEDS: Sean] current figures and a date, or remove the counters. |
| 1.5 | `/`, schema | At crawl (05:56 PHT) the sitewide schema said 4.6 / 52 on 36 pages; by 06:10 to 06:12 PHT (QA live re-crawl) it said 4.7 / 66 on all 36 pages, matching the visible rating "4.7 Google rating (66 reviews)" and the 18 city/service blocks. | Resolved after the crawl (live site edited during the audit by an unknown party). | No action except GBP Manager confirming 4.7 / 66 against the live GBP. |

### 3.2 Inspection wording (Andrew's 4 Dec rule)

Status of the 10 items drafted on 4 Dec, checked against the live HTML on 12 Dec:

| Draft item | Page | Live status 12 Dec |
|---|---|---|
| 1 Homepage FAQ | `/` | **Applied** ("What's included with a septic pump-out?" with the free visual inspection + filter cleaning wording). |
| 2 Quality Control paragraph | `/` | **Applied** (no inspection claim now). |
| 3 Step 3 "Inspect the tank" | `/services/septic-tank-cleaning/` | **Not applied.** Still "Inspect the tank / We check baffles, inlet and outlet condition..." with no "visual, not certified" line. |
| 4 "annual inspection & maintenance plan" | `/services/septic-system-maintenance/` | **Partly changed.** Now "Ask about Clearset's annual maintenance plan". Whether the plan exists is still unconfirmed. [NEEDS: Andrew] |
| 5 FAQ "We'll advise after inspection" | `/services/septic-system-maintenance/` | Not applied (this one is about field rejuvenation, low risk). |
| 6 Services staff paragraph | `/services/` | **Not applied.** Still "Septic tank pumping, inspection, and maintenance services are only performed by fully qualified and trained personnel." |
| 7 About sentence | `/about-clearset-services/` | **Not applied.** Still "help clean, pump, inspect, and maintain your septic tanks." |
| 8 Holding tank bullet | `/services/holding-tank-cleaning/` | **Not applied.** Still "A thorough inspection by a legitimate, skilled inspector." (Ambiguous: reads as if Clearset provides it.) |
| 9 Pump chamber passages | `/services/pump-chambers/` | **Not applied.** Still "Include the pump chamber inspection with your next septic tank service..." and 4 more "inspect" passages. |
| 10 Shared pump-chamber card | `/services/` + 5 city pages (Port Coquitlam, Surrey, Burnaby, Richmond, Port Moody) | **Not applied.** Still "need to regular inspection" (also a typo, §4). |

Additional inspection-type wording not in the 4 Dec draft:

| ID | URL | Exact text | Issue |
|---|---|---|---|
| 2.1 | `/` | Homepage service list item "Excavation & Inspection Services" | Reads like a standalone inspection service. No page behind it. |
| 2.2 | `/services/septic-system-maintenance/` | "Realtors & buyers needing pre-purchase assurance" | Reads like a pre-purchase septic inspection, the offer Andrew said Clearset cannot give. |
| 2.3 | `/services/lift-stations-cleaning/` | "we have skilled inspectors and staff that can check whether your grease trap is installed and working properly" | Inspection claim, and it is about grease traps on the lift-station page. |
| 2.4 | `/services/septic-tank-cleaning/` | Province table and "the inspector notices any environmental pollution..." | General education copy. Not an offer, but see 3.7. |

**Compliant already:** the 3 new city pages, and the Langley/Maple Ridge/Coquitlam FAQs, use "free visual inspection of the tank and a free filter cleaning" with every pump-out. Note they don't add "not a certified inspection", which the 4 Dec draft did.

### 3.3 Services Clearset may not offer, or that conflict with STATE.md

| ID | URL | Exact text | Issue | Fix |
|---|---|---|---|---|
| 3.1 | `/`, nav on all 36 pages, `/services/septic-system-maintenance/`, `/services/septic-tank-cleaning/` card, homepage | "Leach Field Repair", "Leach Field Repair & Septic Rejuvenation" (menu label), "Our Septic Drain-Field Repair Service", page title "Leach Field Repair & Septic System Maintenance" | STATE.md says "no septic repairs". The page itself describes jetting, air agitation and bio-treatment (rejuvenation), not repair. | [NEEDS: Andrew] is "repair" an accurate word? If not, use "Drain Field Rejuvenation". |
| 3.2 | `/services/holding-tank-cleaning/` | "Professionals do routine repairs as soon as any problems start to show." | Same STATE conflict (flagged on 4 Dec, still live). | Reword as advice to call a qualified professional. |
| 3.3 | `/services/septic-system-maintenance/` | FAQ "Do you guarantee the work? Yes. If backups return within 12 months, we re-service at no labour charge." | A written guarantee with nothing in STATE.md backing it. | [NEEDS: Sean] confirm or remove. |
| 3.4 | `/` | Service list: "Dewatering Services", "Septic Tank Locating Services" | Not in STATE.md's service list and no page or text behind them. | [NEEDS: Andrew] confirm or remove. |
| 3.5 | `/services/hydro-flushing/` | "call a certified plumber from Clearset Vac Truck Services" and "A professional and certified Clearset tech" | Clearset is not a plumbing company; "certified" is unsupported. | Reword; remove "plumber". |
| 3.6 | `/services/` | "across the BC Lower Mainland, and beyond" | STATE: Chilliwack to Squamish only. | Remove "and beyond". |
| 3.7 | `/services/water-hauling/` (JSON-LD) | "Potable and non-potable water truck delivery" | STATE.md: never potable water; the page's own FAQ says non-potable only. | Change to "Non-potable water truck delivery" when the JSON-LD is rebuilt. |

### 3.4 "Portable Sanitation Services" (Sean, 9 Dec)

- Exact string "Portable Sanitation Services" (and "portable sanitation" in any case): **0 pages** in the HTML of all 36 pages today.
- The reviews heading is now "What Our Customers Say About Clearset VAC Truck Services" on **11 pages** (`/`, `/about-clearset-services/`, `/services/septic-tank-cleaning/`, `/services/hydro-flushing/`, `/services/storm-drains-catch-basins/`, `/services/septic-system-maintenance/`, `/services/sewer-camera-inspection-port-coquitlam/`, `/services/ibc-portable-water-tank-rentals/`, `/services/portable-toilet-rentals/`, `/services/hydrovac-excavation-and-hot-water-services/`, `/septic-system-service-burnaby/`). The Trustindex widget on those 11 pages shows the business name "Clearset VAC Truck Services", 66 Google reviews, place ID `ChIJNQle0vLVhVQR2fWOlPL32r8`. Its stylesheet carries a version stamp of 10 Dec 2026 02:09 PHT.
- Inference (not proven): the heading was probably already corrected between 9 and 12 Dec. I cannot see the earlier state. The 8 city pages have their own hard-coded headings ("Read Reviews from Our Septic and Vac Truck Clients", etc.), also fine.
- The nearest wording is "Who We Serve – Reliable Sanitation & Toilet Rentals for Every Setting" on `/services/portable-toilet-rentals/`, which is a toilet page and fine.
- **Ask Andrew:** hard-refresh the 11 pages in a browser to confirm the heading no longer shows. Because the widget can repaint from Trustindex after load, a browser check is the only way to be sure.

### 3.5 Wrong-service text copied onto the wrong page

| ID | URL | Exact text | Issue | Fix |
|---|---|---|---|---|
| 5.1 | `/services/septic-system-maintenance/` and `/services/sewer-camera-inspection-port-coquitlam/` | List heading "Book A Toilet Rental Today" | Toilet-rental copy on a field-rejuvenation page and a sewer-camera page. | Replace with the page's own CTA (e.g. "Book Your Service Today"). |
| 5.2 | `/services/ibc-portable-water-tank-rentals/` | "we make it easy to rent, maintain, and remove portable toilets with no stress" and "provide instant and immediate toilet rental services" | Toilets on the water-tank page. | Change "portable toilets" to "water tanks". |
| 5.3 | `/services/lift-stations-cleaning/` | "check whether your grease trap is installed and working properly" | Grease-trap copy on the lift-station page. | Remove the sentence. |
| 5.4 | `/services/grease-trap-cleaning/` and `/services/water-hauling/` | Link text "Vac truck and septic tank services in Burnaby" | These link to `/septic-system-service-burnaby/`. Low risk, but the sentence is generic and one-city only. | Optional: link to the services index instead. |

### 3.6 Prices on the site (STATE: "Don't quote prices; client still owes current prices")

| URL | Text | Note |
|---|---|---|
| `/services/septic-tank-cleaning/` | "Get Septic Tank Pumping & Cleaning Starting at $530" / "prices start at $530" **and** "typically ranges from $250 to $500 for a standard residential tank" | The same page gives two prices that cannot both be right. |
| `/services/portable-toilet-rentals/` | "Starting at $165/month" | |
| `/services/hydrovac-excavation-and-hot-water-services/` | "starting at $225 per hour" | |
| `/services/water-hauling/` | "Starting at $329" | |
| `/services/trailers-and-rvs-pumping/` | "prices start at $130" | |
| `/services/storm-drains-catch-basins/` | "prices start at $388" | |
| `/services/grease-trap-cleaning/` | "prices start at $317" | |

[NEEDS: Sean / Francis] Are these current and approved? If not, remove or replace. Also `/services/grease-trap-cleaning/`: "the expense of removing grease from sewers exceeds $2 million in Metro Vancouver" has no source.

### 3.7 Scope and unsupported claims

| ID | URL | Exact text | Issue |
|---|---|---|---|
| 7.1 | `/services/septic-tank-cleaning/` | Provincial frequency table (Alberta, Labrador, Manitoba, Ontario, Quebec...) | Alberta and the rest of Canada are outside the Chilliwack-to-Squamish scope. "Labrador" is listed separately from "Newfoundland", which is also wrong. Suggest removing the table. |
| 7.2 | `/septic-tank-cleaning-service-port-moody/` | H1 "#1 Septic Tank Cleaning Service Provider in Port Moody, BC"; body "the #1 choice in Port Moody" | Unsupported ranking claim. Also on `/septic-tank-cleaning-richmond/` ("the #1 choice"). |
| 7.3 | `/septic-tank-service-port-coquitlam/`, `/septic-tank-cleaning-surrey/`, `/septic-system-service-burnaby/`, `/septic-tank-cleaning-richmond/`, `/septic-tank-cleaning-service-port-moody/`, `/services/septic-tank-cleaning/` | "comply with the strict regulations of Health Canada" (Surrey), "follow all the regulations of Health Canada" (Richmond), "adhere to all Health Canada laws" (Port Moody), "Health Canada's guidelines" (Port Coquitlam, Burnaby) | I found no source for this; `/services/septic-tank-cleaning/` itself cites BC Ministry of Environment rules. Unverified regulatory claim; [NEEDS: Sean] source or remove. |
| 7.4 | `/septic-tank-service-port-coquitlam/` | "Our comprehensive strategies guarantee 100% satisfaction" | Guarantee claim. Also "100% customer satisfaction" on the About page. |
| 7.5 | `/services/grease-trap-cleaning/` | "smallest carbon impact in the industry", "zero-waste" | Unsupported claims. |
| 7.6 | `/services/portable-toilet-rentals/` | "Fully licensed, insured", "Decades of experience", delivery list includes Abbotsford and Mission; FAQ says "Do I need to pay a deposit? Yes" | STATE: toilet area and terms still to be confirmed. The three new city pages also sell "portable toilet rentals" in Langley, Maple Ridge/Pitt Meadows and Coquitlam. [NEEDS: Sean] |
| 7.7 | `/septic-tank-service-langley/` | "We are based next door in Port Coquitlam" | Langley is not "next door" to Port Coquitlam. The same words fit Coquitlam and Maple Ridge/Pitt Meadows. Suggest "We are based in Port Coquitlam". |
| 7.8 | `/` | "family-owned"; FAQ "typically respond to emergency calls the same day" | Not in client files. [NEEDS: Sean] confirm or remove. |

### 3.8 Not found (reported as a result, not a gap)

- No Lorem ipsum, template placeholders, or "[city]" text on any page.
- No "Google Partner" and no "no long-term contracts" wording on any page.
- No place outside Chilliwack to Squamish is named as a service area (the only out-of-area names are the provincial table in §3.7).
- "Anmore/Belcarra page" (STATE open item from 21 Nov): there is **no such page**; Anmore and Belcarra appear only as unlinked place names in the footer, the homepage grid and the toilet-delivery list.

### 3.9 Wrong-city check (method)

For each of the 8 city pages I removed header, footer, nav, area grid and review widget, then listed every line mentioning a different city. All hits are either the shared "Our Service Areas" link list (bare city names) or the correct statement that Clearset is based in Port Coquitlam. No page has another city's name pasted into its body copy (for example nothing about Surrey on Burnaby). Raw: `audit-raw/extra_checks.py` and `pages-text.json`.

## 4. P2: Typos and copy errors

### 4.1 Sean's four typos

Searched raw HTML (every attribute, script and schema included), case-insensitive, all 36 pages: "Maintainance" 0, "WaterTruck" 0, "Hydro getting" 0, "wase" 0. Variants checked: "maintenence", "maintanance", "maintainence", "watertruck", "hydro get*", "waste build". The site uses "water truck" (35 times), "Maintenance" and "maintenance" (191 times). They are probably fixed already or came from the Instagram feed or another source I cannot see. [NEEDS: Andrew] ask Sean for the page URL for each one if he still sees them.

### 4.2 Confirmed typos and copy errors on the live pages

| # | URL | Exact text | Fix |
|---|---|---|---|
| 1 | `/septic-tank-cleaning-service-port-moody/` | "Clearset VAC Truck Sevices" | "Services" |
| 2 | `/services/septic-tank-cleaning/` | "Clearset VAC Trucking Servoces" | "Services" (and "VAC Truck", the brand name) |
| 3 | `/services/lift-stations-cleaning/` | "This factis where a lift station can help." | "This is where" |
| 4 | `/` ... shared card on `/septic-tank-service-port-coquitlam/`, `/septic-tank-cleaning-surrey/`, `/septic-system-service-burnaby/`, `/septic-tank-cleaning-richmond/`, `/septic-tank-cleaning-service-port-moody/`, `/services/` | "need to regular inspection to ensure they are running effectively" | "need regular inspection" (also see §3.2 item 10). The new pages already say "need regular servicing". |
| 5 | `/septic-tank-cleaning-richmond/` | H1 "Richmond Septic Tank Cleaning Services Tank Clearset VAC" | Rewrite, e.g. "Richmond Septic Tank Cleaning Services" |
| 6 | `/services/septic-tank-cleaning/` | "$10,000 to $30,0000" | "$30,000" |
| 7 | `/services/ibc-portable-water-tank-rentals/` | "Here's why clients across choose rental:" | A word is missing (probably "the Lower Mainland") |
| 8 | `/about-clearset-services/`, `/services/trailers-and-rvs-pumping/`, `/` | "486 RV's", heading "Trailers and RV's & Pumping", "RV's holding tank", "RV'S Pumped*" | RVs (plural, no apostrophe); the orphan "*" has no footnote |
| 9 | `/services/lift-stations-cleaning/` | "clean your septic tank pumping station" | Wrong term for a lift station; reword |

**Not typos (checked and left out):** customer review text ("These guys where awesome"), the legal pages' standard terms ("that that user ID", "Contra Preferentum"), and the truncated Instagram captions I saw in my own crawl output (my script cut link text at 80 characters). Canadian spellings (odour, neighbourhood, fibre, metres) are correct for BC.

Spellcheck output for every page is in `audit-raw/spell-output.txt` for QA to compare.

## 5. P3: Recent pages and buttons

### 5.1 New city pages

| Page | URL | HTTP | In sitemap | Nav | Footer | Title (chars) | Meta (chars) | H1 | Words |
|---|---|---|---|---|---|---|---|---|---|
| Langley | `/septic-tank-service-langley/` | 200 | yes | yes | yes | Septic Tank Pumping Langley BC \| Clearset VAC Truck (51) | 155 | Septic Pumping and Vac Truck Services in Langley, BC | 1,609 |
| Maple Ridge / Pitt Meadows | `/septic-tank-service-maple-ridge-pitt-meadows/` | 200 | yes | yes ("Maple Ridge & Pitt Meadows") | yes (two links: Maple Ridge, Pitt Meadows, same URL) | Septic Pumping Maple Ridge & Pitt Meadows \| Clearset (52) | 155 | Septic Pumping in Maple Ridge & Pitt Meadows | 1,570 |
| Coquitlam | `/septic-tank-service-coquitlam/` | 200 | yes | yes | yes | Vac Truck & Septic Services Coquitlam \| Clearset (48) | 153 | Vac Truck, Septic and Hydrovac Services in Coquitlam, BC | 1,528 |

Checked and fine: one H1 each, no noindex, self-canonical, FAQPage schema with 5 questions each, address 880 Lougheed Hwy, hours, the free visual inspection wording, no wrong-city text. Issues:
- Phone conflict in schema (see 5.3).
- Coquitlam title is 48 characters (standard 50-60); Langley and Maple Ridge/Pitt Meadows metas are 155 characters (Andrew's rule: under 155). Trim by a word when the pages are next edited.
- "based next door" on Langley (§3.7 item 7.7); the Maple Ridge page's closing line says "Contact Clearset for Septic and Vac Truck Service in Maple Ridge!" and leaves out Pitt Meadows (minor).
- The nav item "The Tri-Cities" links to the Port Coquitlam page, not to the new Coquitlam page.
- All three sell "portable toilet rentals" in these cities (§3.7 item 7.6).
- No "not a certified septic inspection" line (the 4 Dec draft included it).

### 5.2 Homepage "Get a Free Consultation / Save 10%" button

- The hero button's HTML is `<a class="et_pb_button et_pb_button_0 et_pb_bg_layout_light" href="/contact-us">Get a Free Consultation</a>`. Its href has no trailing slash, so it 301s to `/contact-us/` (200). **It works.**
- A script in the footer custom-HTML widget (`#custom_html-4`, comment: "added by Hermes clearsetmarketing 2026-12-10 with Sean's OK") adds a badge "SAVE 10% on your next service!" under **every** `a.et_pb_button` whose text contains "consultation" (26 buttons on 25 pages, including the three new city pages), and renames "Contact us for a free consultation" to "Get a Free Consultation". The plain-link "Call (778) 825-1032 for a free consultation" on the hydrovac page is not a `.et_pb_button`, so it gets no badge. I read this from the script source; I did not see it rendered.
- Nothing on the site states the terms of the 10% offer (what it applies to, expiry, minimum). [NEEDS: Sean] confirm the offer is real and its terms; the Playbook treats unsupported claims as a rule break.

### 5.3 Mobile call/quote bar (CallRail)

- Markup (footer widget, shown only at screen widths up to 980px): `<a class="cs-call" href="tel:7789079875">Call Now 24/7 dispatch</a>` and `<a class="cs-quote" href="/contact-us/">Free Quote</a>`. It is on all 36 pages. The quote link returns 200 after the redirect.
- The script re-points the call link at tap time to the first other `tel:` link on the page (so CallRail's number swap applies), and also after 3 seconds. If that fails the bar falls back to **778-907-9875**.
- **Conflict:** every visible phone number on the site, the Google profile record in `nap_canonical.json`, and the other `tel:` links is **(778) 825-1032**. The number 778-907-9875 appears in the call bar fallback (38 links) and in the sitewide LocalBusiness schema `telephone` on all 36 pages (the city and service pages also carry a second LocalBusiness block with 778-825-1032). Public listings (akama.ca, reimers.ca) also show 778-907-9875 for Clearset, so it is a real number, but its status is not in any client file I can read. [NEEDS: Andrew / Sean] is 778-907-9875 a CallRail tracking number or an old number? Pick one NAP number for schema.
- Other tel: formats in use: `tel:7788251032` (154), `tel:+1-778-825-1032` (11), `tel:1-778-825-1032` (5), `tel:778-825-1032` (2), `tel:+17788251032` (1). All dial the same number. No malformed tel or mailto links.
- CallRail swap script loads from `cdn.callrail.com/companies/420039300/wp-0-5-3/swap.js`. I did not run it, so I cannot say what number it swaps in.

## 6. P4: Images and technical hygiene

### 6.1 Images and stock/placeholder photos

- 136 unique image URLs checked: 135 return 200, 1 returns 204 (the Bing tracking pixel, normal). No broken images.
- **AI-generated images (filename "ChatGPT-Image-May-3-2025-..."):** 4 on `/services/ibc-portable-water-tank-rentals/` (alts "water tote rentals", "Portable Water Tank For Rent", "IBC Totes for rent", "water tank rentals") and 1 on `/services/` (alt "Water tank rentals for agriculture and farmers, shown in front of a farm"). STATE says "Real photos only". The `/services/` image is a rendered IBC tote in front of a farm and is not a photo of Clearset's equipment.
- **City-page card photos:** the 8 city pages now use 9 "Clearset-...-card.jpg" photos uploaded 6 Dec 2026 (file dates 02:33 to 02:34 GMT = 10:33 PHT). I viewed four of them (septic pump-out, lift station, pump chamber, water delivery truck); they look like genuine job photos with the Clearset truck. I cannot prove where any photo came from. This is probably the "stock card photos" fix Sean asked for.
- **Older images still on `/` and `/services/`** (uploaded Dec 2022, no filename or alt that says stock): `septic-tank.png` shows a catch basin grate under the label "septic tank"; `image-2.jpg` shows a yellow vacuum tank trailer with no Clearset branding; `more-services.png` shows a worker by a truck but its alt text is "A leach field installed in gravel" (copied from `Leach-Field.jpg`). [NEEDS: Andrew] confirm these are Clearset's own photos.
- No filenames matching shutterstock, unsplash, istock, pexels or elementor-placeholder. The only placeholder is the Instagram plugin's default image on 3 pages.
- 48 content images have empty or missing alt text (mostly 2022 decorative card art on the city and service pages); the full list is in `imgs.json`.

### 6.2 SEO and technical hygiene

| Check | Result |
|---|---|
| Titles and meta descriptions | No duplicates. All 34 sitemap pages have both, except `/blog/` (no meta description). Title lengths 30-61 characters on sitemap pages. |
| H1 | Exactly one H1 on all 34 sitemap pages. The 2 category archives have none. |
| noindex | Only the 2 category archives (`/blog/category/septic-tank-pumping/`, `/blog/category/vacuum-truck-know-how/`), which is normal. No live page is noindexed by mistake. |
| Canonical | Self-referencing on all 34. The 2 archives have none. |
| JSON-LD | **Invalid JSON-LD on 22 pages.** 22 pages carry a Service/ContactPage block pasted with doubled quotes (`""@context""`), so it does not parse and search engines ignore it: `/about-clearset-services/`, `/contact-us/`, `/services/`, `/septic-tank-service-port-coquitlam/`, `/septic-system-service-burnaby/`, `/septic-tank-cleaning-richmond/`, `/septic-tank-cleaning-service-port-moody/`, `/septic-tank-cleaning-surrey/`, `/services/grease-trap-cleaning/`, `/services/holding-tank-cleaning/`, `/services/hydro-flushing/`, `/services/hydrovac-excavation-and-hot-water-services/`, `/services/ibc-portable-water-tank-rentals/`, `/services/lift-stations-cleaning/`, `/services/portable-toilet-rentals/`, `/services/pump-chambers/`, `/services/septic-system-maintenance/`, `/services/septic-tank-cleaning/`, `/services/sewer-camera-inspection-port-coquitlam/`, `/services/storm-drains-catch-basins/`, `/services/trailers-and-rvs-pumping/`, `/services/water-hauling/`. `/septic-tank-cleaning-richmond/` also has a second invalid block (parse error "Extra data" near the `water supply service` Service block). The remaining 14 pages parse. |
| Schema phone | 778-907-9875 vs 778-825-1032 (§5.3). Several pages use `+1-778-825-1032`, `1-778-825-1032`, `778-825-1032` and `+17788251032` for the same number. |
| Schema rating | At crawl 4.6 / 52 sitewide; 4.7 / 66 on all 36 pages by 06:10 to 06:12 PHT (QA re-crawl), see §3.1 item 1.5. The Surrey page also carries an old 2022 single review with publisher "Google Maps". |
| Duplicate content | The same two testimonials (Deborah Fowler, Steve Fogliato) are hard-coded on all 8 city pages. |
| Footer / menu spacing | Menu label "Grease Trap  Cleaning" has a double space (not visible to visitors). |
| Hours | Footer and schema say Mon-Fri 08:30-19:00, Sat 10:00-17:00, Sun "Call for after hours dispatch". I did not compare these with GBP (no dashboard access). |
| Tracking tags | GTM noscript, Facebook pixel (id 1139804248961491) and Bing UET (id 187304632) are present on the crawled pages. No action. |

## 7. Prioritized action plan for Andrew (after Francis approves)

| Priority | Action | Pages |
|---|---|---|
| 1 | Fix the five homepage city hrefs (§2.1); optionally add the five 301s | 1 |
| 2 | Decide the NAP phone: 778-907-9875 vs 778-825-1032; fix the call bar fallback and the schema | 36 |
| 3 | Remove the "4 locations" and "dispatch locations" wording; confirm the founding year and counters | `/`, `/about-clearset-services/` |
| 4 | Finish the 4 Dec inspection edits (items 3, 6, 7, 8, 9, 10) and the 3 extra items in §3.2 | 7 + 5 |
| 5 | Remove or confirm: leach-field "repair", the 12-month guarantee, dewatering and locating services, toilet-rental copy on the wrong pages, "certified plumber" | see §3.3, §3.5 |
| 6 | Confirm or remove the 7 quoted prices and the page that contradicts itself | 7 |
| 7 | Fix the 9 typos (§4.2) | 12 |
| 8 | Replace the 5 AI-generated images; confirm the 2022 photos; add alt text | 2 + others |
| 9 | Fix the doubled-quote JSON-LD on 22 pages and the Richmond JSON-LD; add `/blog/` meta; fix the 4 redirect-chain hrefs | |
| 10 | Log every change in #clearset | |

Suggested 301 redirect table (the only redirects needed):

| From | To |
|---|---|
| `/services-areas/septic-tank-service-port-coquitlam/` | `/septic-tank-service-port-coquitlam/` |
| `/services-areas/septic-system-service-burnaby/` | `/septic-system-service-burnaby/` |
| `/services-areas/septic-tank-cleaning-richmond/` | `/septic-tank-cleaning-richmond/` |
| `/services-areas/septic-tank-cleaning-service-port-moody/` | `/septic-tank-cleaning-service-port-moody/` |
| `/services-areas/septic-tank-cleaning-surrey/` | `/septic-tank-cleaning-surrey/` |

## 8. Open questions

For Andrew / Sean (via Andrew):
1. Is 778-907-9875 a CallRail tracking number, an old number, or an error? Which number should the schema carry?
2. "4 locations" (About) and "dispatch locations" (homepage): any real second site, or reword to one base?
3. Real founding year (About says "Since 2013" and "20+ years")? Current RV, gallons and client counters?
4. Is the free-consultation "save 10%" offer approved, and what are its terms?
5. Are the seven quoted prices current? Which price is right for septic pumping ($530 or $250-$500)?
6. Is "repair" accurate for the leach-field service? Is the 12-month guarantee real? Do dewatering and tank-locating services exist? Does an annual maintenance plan exist?
7. Toilet rentals: which cities are covered, and is a deposit required? Should the three new city pages mention them?
8. Please hard-refresh the 11 widget pages and tell us if "Portable Sanitation Services" or Sean's four typos still show anywhere (I could not find them in the HTML).
9. Are the 2022 photos and the AI-generated tote images acceptable, or should they be replaced with real photos?

For Francis (to go on the Questions Board via The Man): approve the 301s and the fixes above.

## 9. Reproduce

All in `/workspace/clients/clearset/audit-raw/`: `crawl.py` (crawl, link and image checks), `analyze.py` (page text, titles, H1s), `scan.py`, `spell.py` and `extra_checks.py` (counts quoted here), `redirect-checks.txt`, `sitemaps.json`, `pages.json`, `links.json`, `imgs.json`, `pages-text.json`, `crawl-meta.json`, `spell-output.txt`, `inspect-lines.txt`, `svc-lines.txt`, `extra_checks-output.txt`, `html/` (gzipped copy of each page as fetched). Run order: `python3 crawl.py && python3 analyze.py && python3 extra_checks.py`. The crawler uses the user agent `Mozilla/5.0 (compatible; ThinkProfitsAudit/1.0; read-only)`; only GET and HEAD requests, no logins, no form posts.
