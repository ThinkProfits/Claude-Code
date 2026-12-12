# Clear Set live site changes: 2026-12-12 (Claude, via wp-clearset MCP)

Source: The Man's fix brief and full audit (`memory/from-the-man/merged/2026-12-12_0725_clearset-*.md`). Francis approved items 1 and 3 on 2026-12-12. Every change was re-checked on the live site afterwards: 29 pages fetched, all JSON-LD parses, no target strings remain.

## Links and redirects
- Homepage (page 13): the 5 `/services-areas/<slug>/` links now use absolute city URLs.
- Redirection plugin: new 301s (IDs 9-13) send `/services-areas/<slug>/` to `/<slug>/` for Port Coquitlam, Burnaby, Richmond, Port Moody and Surrey.
- Redirects 1-3 (`/near/burnaby|richmond|surrey/`) now point straight to the city pages. Before, they chained into the dead `/services-areas/` URLs.

## JSON-LD (22 pages)
- The CSV-style doubled-quote blocks are un-escaped on pages 15, 17, 21, 34, 36, 38, 40, 42, 44, 46, 48, 50, 901, 909, 915, 921, 927, 1133, 1504, 1564, 1638 and 1650. Empty Divi attributes (`=""`) were protected during the edit and restored.
- Richmond (909): removed one extra closing `}` in the older Service block.

## Copy fixes
- 901: "Sevices" is now "Services".
- 44 and Divi layout 877: "Clearset VAC Trucking Servoces" is now "Clearset VAC Truck Services".
- 40 (lift stations):
  - "This factis" is now "This is".
  - "clean your septic tank pumping station" is now "clean a lift station".
  - The grease-trap inspector sentences are removed.
- 17, 901, 909, 915, 921, 927: the pump-chamber card now reads "need regular servicing to ensure...".
- 909: the H1 is now "Richmond Septic Tank Cleaning Services".
- 1564: now reads "clients across the Lower Mainland choose rental".
- RV wording:
  - About (15) and global module 608: "Trailers and RVs Pumping".
  - About (15): "486 RVs".
  - Homepage (13) and About (15): "RVs Pumped This Year" (the `*` is removed).
  - 48: "Each trailer and RV holding tank", and the title is now "Trailer and RV Pumping".
- 2329 (Langley): "We are based in Port Coquitlam".
- 2330 (Maple Ridge): the closing H2 now adds "and Pitt Meadows".
- 34: the title double space is removed, which fixes the "Grease Trap Cleaning" menu labels.

## Link hygiene
- `/contact-us` is now `/contact-us/` (52 links, 21 pages, including the hero button).
- 38: fixed the `/services//lift-stations-cleaning/` double slash and the `/services/holding-tank-cleaning` missing slash.
- 15: the button now goes to `/services/`.

## SEO meta
- `/blog/` (991): Yoast meta description added. It also fixes og:description, which used to show raw shortcodes.

## Not changed (held for Sean, Andrew or Francis)
- Prices, including `$30,0000`.
- Inspection wording.
- "4 locations" / "dispatch locations".
- Founding year and counters.
- Guarantee, "#1", Health Canada and carbon claims.
- The provincial table.
- AI and 2022 images.
- `custom_html-4` (Sean's mobile bar, 778-907-9875 fallback, 10% badge).
- "Based next door" on Maple Ridge and Coquitlam.
- The "Tri-Cities" nav link.

## Phone number (later on 2026-12-12, Francis approved "Yes, fix both")
- `custom_html-4` (Sean's mobile call bar): the fallback was changed to `tel:7788251032` and then **reverted to `tel:7789079875` the same day**. Andrew's 12-12 #clearset message (item 4) says to leave Sean's bar "in place" and report conflicts, and that it uses the CallRail number on purpose. The widget is now exactly as Sean left it (checked live). The hard-coded pool number is flagged to Andrew as a conflict instead.
- **Done:** sitewide head LocalBusiness schema phone fixed. The block lives in WPCode's global **Code Snippets › Header & Footer › Header** box (option `ihaf_insert_header`), not in Head, Footer and Post Injections (`hefo` holds only the gtag snippet) or Divi Integration. Only change: `"telephone": "+1-778-907-9875"` became `"telephone": "+1-778-825-1032"`. Everything else is byte-for-byte the same (stored size unchanged at 3,262 bytes). The block already had `"@context": "https://schema.org"` (as its second-last property), so nothing was added. Francis made the edit in wp-admin, because the MCP refused the write: its approval page caps at 2,000 characters and the full option value is longer. Kinsta cache cleared afterwards.
- **Verified live (2026-12-12):** on `/`, `/septic-tank-cleaning-surrey/` and `/services/` (fetched with a cache buster), the head LocalBusiness block reads `+1-778-825-1032` and parses with `JSON.parse`. `907-9875` now appears on each page only as `tel:7789079875` in the `cs-call` link of Sean's `custom_html-4` bar, which is unchanged.
