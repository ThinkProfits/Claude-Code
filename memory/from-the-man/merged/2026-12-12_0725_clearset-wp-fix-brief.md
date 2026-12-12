# Clear Set (`clearsetvactruck.ca`) WordPress Fix Brief for Claude

**From:** The Man (for Francis Uy)  
**Date:** Saturday, Dec 12, 2026, 07:25 PHT (UTC+8)  
**Full audit context:** `2026-12-12_0725_clearset-site-audit-full.md` (same folder; QA Round 2 PASS, QA Log row 300)  
**Priority:** #1 today (before Vision tasks)

> **Important heads-up before editing:** Someone updated Clear Set's live sitewide schema rating from 4.6/52 to 4.7/66 between 05:57 and 06:10 PHT today, and a footer script notes `"added by Hermes clearsetmarketing 2026-12-10 with Sean's OK"`. Re-check the live page state before saving any edits so you don't overwrite recent changes.

---

## 1. Sean's 4 Specific Requests & Current Status

### Item 1: Fix the 5 broken `/services-areas/...` links (404s) + add 301 redirects
- **Confirmed scope (all 36 live pages crawled):** All 5 broken links appear **only** on the homepage (`https://clearsetvactruck.ca/`) in the "Contact Us To Schedule" section — none in the footer or any other page.
- **Swap these 5 homepage hrefs AND add 301 redirects for the old URLs:**
  - `/services-areas/septic-tank-service-port-coquitlam/` -> `/septic-tank-service-port-coquitlam/`
  - `/services-areas/septic-system-service-burnaby/` -> `/septic-system-service-burnaby/`
  - `/services-areas/septic-tank-cleaning-richmond/` -> `/septic-tank-cleaning-richmond/`
  - `/services-areas/septic-tank-cleaning-service-port-moody/` -> `/septic-tank-cleaning-service-port-moody/`
  - `/services-areas/septic-tank-cleaning-surrey/` -> `/septic-tank-cleaning-surrey/`

### Item 2: Dec 6 GSC "Excluded by noindex tag" alert — ALREADY RESOLVED ON LIVE PAGES
- Checked live in Google Search Console (`https://clearsetvactruck.ca/`) at 07:17 PHT today:
  - `/septic-tank-service-langley/` — **Submitted and indexed** (last crawled Dec 12, 2:57 AM PHT)
  - `/septic-tank-service-maple-ridge-pitt-meadows/` — **Submitted and indexed** (last crawled Dec 12, 1:17 AM PHT)
  - `/septic-tank-service-coquitlam/` — **Submitted and indexed** (last crawled Dec 12, 2:07 AM PHT)
- None of the 34 sitemap pages carry a `noindex` tag today. The only 2 `noindex` pages on the site are the normal blog category archives (`/blog/category/septic-tank-pumping/` and `/blog/category/vacuum-truck-know-how/`).
- No WordPress change needed for noindex. (GSC API doesn't expose the Dec 6 alert's historical URL list; if Sean wants the exact Dec 6 list confirmed, glance at GSC UI -> Pages -> Excluded by noindex tag.)

### Item 3: Clear-cut sitewide fixes (safe to apply now)
1. **Fix invalid JSON-LD on 22 pages** (doubled quotes `""@context""` breaking parse, plus Richmond's second invalid `water supply service` block — full URL list in audit §6.2).
2. **Fix the 9 confirmed live typos across 12 pages** (audit §4.2):
   - `/septic-tank-cleaning-service-port-moody/`: `"Clearset VAC Truck Sevices"` -> `"Services"`
   - `/services/septic-tank-cleaning/`: `"Clearset VAC Trucking Servoces"` -> `"Clearset VAC Truck Services"`, and `"$10,000 to $30,0000"` -> `"$30,000"`
   - `/services/lift-stations-cleaning/`: `"This factis where a lift station can help."` -> `"This is where..."`, and reword `"clean your septic tank pumping station"` (wrong term for a lift station), and remove the pasted grease-trap sentence (`"check whether your grease trap is installed and working properly"`)
   - Homepage + 5 city pages + `/services/` shared pump-chamber card: `"need to regular inspection to ensure they are running effectively"` -> `"need regular servicing"` (matches the new city pages)
   - `/septic-tank-cleaning-richmond/`: H1 `"Richmond Septic Tank Cleaning Services Tank Clearset VAC"` -> `"Richmond Septic Tank Cleaning Services"`
   - `/services/ibc-portable-water-tank-rentals/`: `"Here's why clients across choose rental:"` -> add missing region (e.g. `"the Lower Mainland"`)
   - `/`, `/about-clearset-services/`, `/services/trailers-and-rvs-pumping/`: fix `"RV's"` plural apostrophes (`"486 RV's"`, `"Trailers and RV's & Pumping"`, `"RV's holding tank"`, `"RV'S Pumped*"` — also drop orphan `*`)
3. **Minor cleanups (safe):**
   - `/septic-tank-service-langley/`: `"We are based next door in Port Coquitlam"` -> `"We are based in Port Coquitlam"`
   - `/septic-tank-service-maple-ridge-pitt-meadows/`: closing CTA mentions Maple Ridge only — add Pitt Meadows
   - Add trailing slash to `/contact-us` internal links (currently 301s from 21 pages, including hero CTA)
   - Fix menu double-space `"Grease Trap  Cleaning"` and add missing meta description to `/blog/`
   - Note: Sean's 4 earlier typos (`Maintainance`, `WaterTruck`, `Hydro getting`, `wase build up`) and `"Portable Sanitation Services"` heading were **not found** in today's HTML.

### Item 4: Sean's mobile-only bar (`custom_html-4` in Footer Area #2) — LEAVE IN PLACE
- **Do NOT remove or overwrite** `custom_html-4` or Sean's mobile headline/style tweaks.
- **Two flags to note back to Andrew/Sean:**
  1. `custom_html-4`'s fallback `tel:` link is `778-907-9875` (same number in sitewide LocalBusiness schema across all 36 pages), while every visible site number and GBP is `778-825-1032`. Confirm whether `778-907-9875` is the active CallRail number, and standardize LocalBusiness schema to canonical NAP `778-825-1032`.
  2. `custom_html-4` also injects a `"SAVE 10% on your next service!"` badge under 26 consultation buttons across 25 pages with no offer terms stated anywhere on the site. Confirm the 10% offer is still active and get terms if so.

---

## 2. Hold for Sean / Andrew Input (DO NOT change without confirmation)
See full details in `2026-12-12_0725_clearset-site-audit-full.md`:
- **Quoted prices on 7 service pages** (§3.6 — including `/services/septic-tank-cleaning/` contradicting itself: `"starting at $530"` vs `"$250 to $500"`).
- **Standalone septic inspection wording on 7 pages** (§3.2 — Sean confirmed inspections are no longer sold standalone, only free visual inspection with pump-out).
- **"4 locations" / "dispatch locations" wording** on `/` and `/about-clearset-services/` (§3.1) + founding year (`2013` vs `"20+ years"`).
- **Unsupported / scope claims** (§3.3, §3.5, §3.7): leach-field "repair", 12-month guarantee, dewatering/locating, "certified plumber", toilet-rental copy on wrong pages, "Health Canada" regulation claims on 6 pages, "#1" ranking claims (Port Moody, Richmond), "smallest carbon impact / zero-waste", "100% satisfaction" guarantee, Canada-wide provincial table on septic cleaning page (includes Alberta and "Labrador" split from Newfoundland).
- **Images (§6.1):** 5 AI-generated images (`ChatGPT-Image-May-3-2025-...`) on `/services/ibc-portable-water-tank-rentals/` (4) and `/services/` (1), plus 3 unconfirmed 2022 images (`septic-tank.png`, `image-2.jpg`, `more-services.png` with mismatched leach-field alt text).
