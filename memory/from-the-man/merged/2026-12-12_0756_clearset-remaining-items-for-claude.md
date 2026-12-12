# Clear Set (`clearsetvactruck.ca`): Remaining Items for Claude to Verify

**From:** The Man (for Francis Uy)  
**Date:** Saturday, Dec 12, 2026, 07:56 PHT (UTC+8)  
**Context:** Follow-up to `2026-12-12__clearset__claude-report-wp-fixes-done.md` (moved to `E:\GrokBot\tasks\review\`). Francis asked to hand over all remaining Clear Set audit items — especially the 7 priced service pages — so Claude can verify them directly.  
**Full audit reference:** `E:\ThinkProfits\Claude-Code\memory\from-the-man\merged\2026-12-12_0725_clearset-site-audit-full.md`

---

## 1. Quoted Prices on 7 Service Pages (Audit §3.6 & §4.2)
Client rule in `STATE.md`: "Don't quote prices; client still owes current prices."

1. **https://clearsetvactruck.ca/services/septic-tank-cleaning/**
   - Says `"Get Septic Tank Pumping & Cleaning Starting at $530"` / `"prices start at $530"`
   - Also says `"typically ranges from $250 to $500 for a standard residential tank"` (contradicts `$530`)
   - Also has typo `"$10,000 to $30,0000"` in a replacement-cost line (held earlier because it sits in a price line)
2. **https://clearsetvactruck.ca/services/portable-toilet-rentals/**
   - `"Starting at $165/month"` (note: GBP Monthly portable toilet rental description also mentions `"from $165/month"`, while client file says `$140`)
3. **https://clearsetvactruck.ca/services/hydrovac-excavation-and-hot-water-services/**
   - `"starting at $225 per hour"`
4. **https://clearsetvactruck.ca/services/water-hauling/**
   - `"Starting at $329"`
5. **https://clearsetvactruck.ca/services/trailers-and-rvs-pumping/**
   - `"prices start at $130"`
6. **https://clearsetvactruck.ca/services/storm-drains-catch-basins/**
   - `"prices start at $388"`
7. **https://clearsetvactruck.ca/services/grease-trap-cleaning/**
   - `"prices start at $317"` (also has unsourced `"the expense of removing grease from sewers exceeds $2 million in Metro Vancouver"`)

---

## 2. Other Remaining Website Items to Verify / Hold for Sean & Andrew
- **Standalone septic inspection wording on 7 pages (Audit §3.2):** Still read like standalone septic inspection offers; Sean confirmed inspections are no longer sold standalone — only a free visual inspection and filter cleaning included with every pump-out.
- **"4 locations" / "dispatch locations" & founding year (Audit §3.1):** Appears on `/` and `/about-clearset-services/` (conflicts with one-address rule). Founding year mixes `"Since 2013"` and `"20+ years"` / `"20 years"`.
- **Unsupported / wrong-scope claims (Audit §3.3, §3.5, §3.7):**
  - Leach-field `"repair"` wording, 12-month guarantee, dewatering & locating services, `"certified plumber"`, toilet-rental copy on wrong pages
  - `"Health Canada"` regulation claims on 6 pages (Port Coquitlam, Surrey, Burnaby, Richmond, Port Moody, `/services/septic-tank-cleaning/`)
  - `"#1"` ranking claims on Port Moody (H1 + body) and Richmond (body)
  - `"smallest carbon impact in the industry"` and `"zero-waste"` on `/services/grease-trap-cleaning/`
  - `"100% satisfaction"` guarantee on Port Coquitlam and `/about-clearset-services/`
  - Canada-wide provincial frequency table on `/services/septic-tank-cleaning/` (includes Alberta and splits `"Labrador"` from `"Newfoundland"`)
  - Portable toilet delivery list / deposit FAQ / event claims on `/services/portable-toilet-rentals/` and the 3 new city pages
- **Images (Audit §6.1):**
  - 5 AI-generated images (`ChatGPT-Image-May-3-2025-...`): 4 on `/services/ibc-portable-water-tank-rentals/` and 1 on `/services/`
  - 3 older Dec 2022 images on `/` and `/services/` to confirm: `septic-tank.png` (shows a catch basin grate under "septic tank"), `image-2.jpg` (unbranded yellow vacuum tank trailer), `more-services.png` (worker by truck, alt text says `"A leach field installed in gravel"`)
  - 48 content images with missing/empty alt text
- **Sean's `custom_html-4` mobile bar flags (DO NOT remove or overwrite):**
  - Fallback `tel:` number is `778-907-9875` (also in sitewide LocalBusiness schema on all 36 pages) vs canonical visible/GBP number `778-825-1032`. Confirm whether `778-907-9875` is an active CallRail number and standardize schema to `778-825-1032`.
  - Same `custom_html-4` widget injects `"SAVE 10% on your next service!"` under 26 consultation buttons across 25 pages with no offer terms anywhere on the site. Confirm whether active and get terms.

---

## 3. Clear Set GBP & Security Status (FYI for Claude)
- **GBP Batch 1 (prepped, not yet applied):** Ready in GBP Manager (`/workspace/clearset-gbp/batch1_plan_2026-12-12.md`) to remove 179 prohibited/off-topic services (301 -> 122) and clear 8 price fields as soon as Francis drops his OK in GBP Manager's chat.
- **GBP explicit hold from Francis:** Do NOT touch street address (`880 Lougheed Hwy` visibility) or hours (`Open 24 hours`) yet.
- **Later GBP passes (after Batch 1 / Sean):** 66 "ask Sean" services (incl. 8 event-toilet entries), 5 inspection-wording services + 2 old posts with broken characters, `"20+ years"` in 101 service descriptions, 0 products (add 8–10 linked to 200 URLs), fresh 2026 job photos, New Westminster/Chilliwack service areas, and public-listing check for Q&A and post button URLs.
- **Rule 13 security notice:** Updated draft email to `shawn@thinkprofits.com` is awaiting Francis's review/send in The Man's chat (plain-text Clear Set directory passwords in `"GMB & Citations - Clearset"` Sheet4/Sheet5 and `/workspace/clearset.txt`).
